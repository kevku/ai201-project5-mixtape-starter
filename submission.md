# MixTape
## AI Tool Usage

I used AI (Claude) mainly for three things: writing reproduction test cases,
understanding unfamiliar SQL/ORM behavior, and structuring my writeups once
I'd already identified the suspect code myself.

**Reproduction test cases:** After forming my own hypothesis for each bug, I
asked AI to help translate it into a pytest test matching my project's
existing fixture conventions (`app`/`seed_playlist` pattern, in-memory
SQLite, frozen `now` values). This saved time on fixture boilerplate for
Issues #1, #2, and #4.

**Understanding SQL/ORM behavior:** For Issue #3, I suspected the `outerjoin`
to `song_tags` was causing row fan-out (one row per tag). AI explained that
SQLAlchemy's ORM automatically deduplicates full-entity query results by
primary key, which is why the join fans out at the SQL level but never
surfaces as duplicates through `db.session.query(Song).all()`. I verified
this myself by re-running the same join selecting individual columns
instead of the full entity, which bypassed the deduplication and showed the
raw fan-out directly.

**Where I had to verify or correct course:**
- **Issue #3:** The join-fan-out theory was AI's first suggestion too,
  based on hints in the seed data and an existing test's comment — and it
  was wrong. Neither of us caught this until I tested it against the live
  API and got `count: 1`. The real root cause (no uniqueness check on
  `Song` title/artist) only surfaced after I manually inserted a duplicate
  and reproduced it myself.
- **Issue #4:** AI's first instinct was to suggest copying the notification
  call directly from `add_to_playlist`. The assignment's hint
  ("architectural, not a typo") pushed us to diff the two functions line by
  line instead, which revealed `rate_song` is an upsert — a naive copy
  would've fired the notification on every rating update, not just the
  first.

Most of what I asked was informational (what does this do, why does it behave this way) rather than "write my fix for me," and I verified conclusions by running real tests or hitting the live app rather than trusting explanations at face value — which is what caught the incorrect Issue #3 hypothesis before it was written in the final writeup.
![Git Oneline](./Screenshot%202026-07-05%20at%209.04.02 PM.png)

## App Structure

```
ai201-project5-mixtape-starter/
├── app.py                      # Flask app factory and DB setup
├── models.py                   # SQLAlchemy models for all entities
├── routes/
│   ├── songs.py                # Song sharing, search, and rating routes
│   ├── playlists.py            # Playlist creation and song management
│   ├── users.py                # User profiles, streaks, notifications
│   └── feed.py                 # Friends listening now, activity feed
├── services/
│   ├── streak_service.py       # Listening streak logic
│   ├── feed_service.py         # Friends listening now feed logic
│   ├── search_service.py       # Song search logic
│   ├── notification_service.py # Notification creation and retrieval
│   └── playlist_service.py     # Playlist retrieval logic
├── tests/
│   ├── test_streaks.py
│   ├── test_search.py
│   └── test_playlists.py
├── seed_data.py                # Populates DB with test data
├── requirements.txt
└── .gitignore
```

## Main Files

## feed.py
Handles the user’s social feed endpoints, including showing which friends are listening now and returning recent activity for a user.
## playlists.py
Manages playlist-related actions such as creating playlists, viewing playlist details, listing songs in a playlist, and adding songs to one.
## songs.py
Covers song interactions like searching for songs, fetching song details, rating songs, and recording when a user listens to a song.
## users.py
Handles user-facing account endpoints such as viewing user profiles, checking streaks, retrieving notifications, and marking notifications as read.

## Data Flow of Friends Listening Now
1. A client sends a request to /feed/<user_id>/listening-now.
2. The route in [routes/feed.py](routes/feed.py) receives the request and calls get_friends_listening_now(user_id).
3. The service in [services/feed_service.py](services/feed_service.py) looks up the user in the database.
4. If the user does not exist, it raises an error and the route returns a 404 response.
5. The service calculates a cutoff time for the last 24 hours.
6. It gathers the user’s friends from the User model relationship.
7. If the user has no friends, it returns an empty feed.
8. It queries recent ListeningEvent records for those friends that fall within the time window.
9. The results are sorted from newest to oldest.
10. The service keeps only the most recent event per friend so the feed is not repetitive.
11. For each selected event, it loads the related friend and song details.
12. It formats the data into a response object and returns it to the route.
13. The route sends the final JSON response back to the client.

## Bug #1: Streak resets to 1 every Sunday

### Summary
Users who listen on consecutive days lose their streak specifically when the
current day is a Sunday, even though they listened the day before. The streak
correctly increments Monday–Saturday, but incorrectly resets to 1 on Sundays.

### How I Reproduced It
I started by investigating `services/streak_service.py` and searched for
functions that write to `User.listening_streak` to find where streak logic
lives. This led to `update_listening_streak()`, which computes
`days_since_last` (the calendar-day difference between `now` and
`last_listened_at`) and branches on that value.

Reading through the branches, I noticed the increment condition was:

    elif days_since_last == 1 and today.weekday() != 6:

`weekday() == 6` corresponds to Sunday in Python, so this condition silently
excludes Sundays from the increment path, sending them to the `else` branch
instead (which resets the streak to 1) — regardless of whether the user
actually listened the day before.

To confirm this, I wrote a standalone script (`test_streak_repro.py`) that
imports the real `update_listening_streak` function directly (not a
reimplementation) and constructs a `User` in memory with:

- `listening_streak = 5`
- `last_listened_at` = a Saturday (`2026-07-04 12:00 UTC`)

I then called `update_listening_streak(user, now)` with `now` set to the
following day, `2026-07-05 09:00 UTC`, and asserted `now.weekday() == 6` to
confirm the date was in fact a Sunday.

```python
from models import User
from datetime import datetime, timezone
from services.streak_service import update_listening_streak

def test_sunday_streak_bug():
    user = User(
        username="testuser",
        email="test@example.com",
        listening_streak=5,
        last_listened_at=datetime(2026, 7, 4, 12, 0, tzinfo=timezone.utc),  # Saturday
    )

    now = datetime(2026, 7, 5, 9, 0, tzinfo=timezone.utc)  # confirmed Sunday
    assert now.weekday() == 6

    update_listening_streak(user, now)

    print("Resulting streak:", user.listening_streak)
    assert user.listening_streak == 6, (
        f"Expected listening_streak=6, got {user.listening_streak}"
    )

test_sunday_streak_bug()
```

**Expected result** (per the function's own docstring): since the user
listened exactly one calendar day before `now`, `listening_streak` should
increment from 5 → 6.

**Actual result:** the assertion failed — `listening_streak` was reset to
`1`.

This confirmed that the bug only manifests when `days_since_last == 1` *and*
`now` falls on a Sunday, which is why it wasn't obvious from casual use: it's
invisible every other day of the week and only triggers on a specific
day-of-week condition intersecting with a specific streak state.

### Root Cause
The `elif` branch responsible for incrementing the streak had an extra,
undocumented condition — `and today.weekday() != 6` — appended to the
day-count check. This has no basis in the documented streak rules, which
state only that consecutive-day listening should increment the streak.
Whenever `now` falls on a Sunday, this condition evaluates to `False` even
when `days_since_last == 1`, causing execution to fall through to the `else`
branch and incorrectly reset the streak to `1`.

### Fix
Removed the `and today.weekday() != 6` clause so the increment branch depends
only on `days_since_last == 1`, matching the documented behavior:

```python
elif days_since_last == 1:
    user.listening_streak += 1
```

### Verification
Reran the same reproduction script against the patched function. The
assertion `user.listening_streak == 6` passed. Kept the script as a
permanent regression test (`tests/test_streak.py`) to guard against this
condition being reintroduced.

## Bug #2: "Friends Listening Now" shows people from yesterday

### Summary
The "Friends Listening Now" feed is meant to show friends who are currently
(or very recently) listening to something. Instead, it surfaces listening
events from up to 24 hours ago, so friends who listened yesterday appear as
if they're listening right now.

### How I Reproduced It
I investigated the feed service and found the query that powers this
endpoint, which filters `ListeningEvent` rows using:

```python
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

where:

```python
RECENT_THRESHOLD = timedelta(hours=24)
```

This means any event within the last full day passes the `listened_at >=
cutoff` filter, regardless of how "recent" it actually is.

To confirm this against real data, I ran `seed_data.py` to populate the
database — which seeds several `ListeningEvent` rows deliberately at offsets
like `now - timedelta(hours=18)` to represent "older" activity — then started
the Flask server and hit the live endpoint for a seeded user Nova:
```GET http://127.0.0.1:5000/feed/b990cbe8-2d84-46c7-8aa8-e2577f2d2d0f/listening-now```
![Result](./Screenshot%202026-07-05%20at%206.44.28 PM.png)
**Expected result:** the response should only include friends who listened
within a genuinely "now" window (e.g. the last 30 minutes).

**Actual result:** the response included a friend's listening event
timestamped from the previous calendar day — clearly outside any reasonable
definition of "now" — because it fell within the 24-hour `RECENT_THRESHOLD`
window.

This confirmed the bug requires a specific data condition to reproduce: a
friend must have a `ListeningEvent` that is old enough to feel like "yesterday"
to a user, but still numerically within 24 hours of the current time (e.g.
12–23 hours ago). The seed data already creates this condition intentionally,
which made it straightforward to trigger without manually inserting rows.

### Root Cause
`RECENT_THRESHOLD` is set to `timedelta(hours=24)`, which is far too wide for
a feature intended to represent live/real-time activity. Any event up to 24
hours old passes the recency filter, so a friend who listened once, nearly a
full day ago, is indistinguishable from a friend listening in the last few
minutes.

### Fix
Reduce `RECENT_THRESHOLD` to a value that actually reflects "now" (e.g. 30
minutes), so only genuinely recent listening activity appears in the feed:

```python
RECENT_THRESHOLD = timedelta(minutes=30)
```

### Verification
Re-ran the same reproduction steps (seeded DB + live endpoint call) after
updating the constant. The friend's 18-hour-old event no longer appeared in
the `/feed/<user_id>/listening-now` response, while events seeded within the
last 10–15 minutes still appeared correctly.

## Bug #3: The same song shows up twice in search

### Summary
Songs with duplicate `title`/`artist` values appear multiple times in search
results. Initial investigation suspected the query in `search_service.py`,
but the actual root cause lies upstream, in whatever logic creates `Song`
rows — there is no check preventing the same song from being inserted more
than once.

### How I Reproduced It
I first investigated `search_songs()` in `search_service.py`:

```python
results = (
    db.session.query(Song)
    .outerjoin(song_tags, Song.id == song_tags.c.song_id)
    .filter(
        db.or_(
            Song.title.ilike(f"%{query}%"),
            Song.artist.ilike(f"%{query}%"),
        )
    )
    .all()
)
```

Given the seed data's own comment — *"Songs with 3+ tags — these are the
ones that expose Issue #3"* — I initially hypothesized that the `outerjoin`
to the `song_tags` association table was fanning out one row per matching
tag (i.e., a song with 3 tags producing 3 joined rows, since there's no
`.distinct()` or `.group_by()`). This matched an existing test's inline
comment (`# Should be 1, bug causes it to be 3`).

I tested this against the running app by hitting the live search endpoint
for two of the seeded 3-tag songs:
```
GET /search?q=Crown
GET /search?q=Harlem
```
Both returned `"count": 1`, with all tags correctly nested under a single
result. This disproved the join-fan-out theory — the query's join/dedup
behavior is actually correct.

I then tested an alternative theory: that duplicate **rows** in the `Song`
table (not duplicate joined rows) were the actual cause. I confirmed that
no song in `seed_data.py` shares a title/artist with another, so this
condition isn't present by default — I had to construct it manually. I
wrote a standalone script to insert a second `Song` row with the same
`title`, `artist`, `genre`, and tags as an existing seeded song
("Crown Heights Anthem"), then re-queried the search endpoint:
```
GET /search?q=Crown
```
This returned `"count": 2`, with two entries sharing identical
title/artist/genre/tags but **different `id` and `shared_at` values** —
confirming these are two genuinely distinct `Song` rows, not an artifact
of the join.

### Root Cause
The duplication is not a query bug. `search_songs()` correctly returns one
row per matching `Song` record. The actual problem is that nothing in the
codebase prevents two separate `Song` rows from being created with
identical `title`/`artist` — there is no uniqueness constraint on the
`Song` model, and (pending confirmation) the "share/add song" logic
appears to insert unconditionally without checking for an existing
matching song first.

**Condition that triggers the duplicate:** a song with a given title/artist
must be added more than once — e.g. duplicate/retried request of adding a song. This is a data-history condition, not a deterministic input to
search, which is why the bug appears "inconsistent" — most seeded songs are
shared only once and never trigger it.

**Note on the existing test:** `test_search_no_duplicates_multi_tag_song`
never failed because it was written under the join-fan-out hypothesis,
which this investigation disproved. It does not construct the actual
triggering condition (a duplicate `Song` row), so it cannot catch this bug
as currently written.

### Fix
*(Pending: locate the "share/add song" function.)* The fix should include:
1. A check before inserting a new `Song` — query for an existing row with
   matching `title`/`artist` (case-insensitive) and reuse or reject the
   duplicate instead of inserting unconditionally.
2. A `UniqueConstraint` on `(title, artist)` at the model/DB level, so
   duplicates are prevented even under concurrent/racing requests that an
   application-level check alone could miss.

### Verification
*(Pending fix.)* Once implemented: re-run the manual reproduction (insert
attempt for a duplicate title/artist) and confirm it's rejected or merged
rather than creating a second row. Add/update a test that actually
constructs two `Song` rows with matching title/artist (not relying on tag
count) and asserts search returns exactly one result.

### Note
The `outerjoin` to `song_tags` does cause row fan-out at the SQL level, but because `search_songs()` selects the full `Song` entity via SQLAlchemy's ORM `Query` interface, the ORM automatically deduplicates rows by primary key before returning results. This is standard SQLAlchemy ORM behavior, not something specific to the SQLite version. It's the reason the join-based hypothesis was disproven: the join fans out, but the ORM layer silently collapses it back down.

## Bug #4: No notification when a friend rates your song

### Summary
Users receive a notification when a friend adds their shared song to a
playlist, but not when a friend rates it. The root cause is architectural,
not a missing line of code copy-pasted incorrectly — `rate_song()` has no
single, unambiguous "this is a new event" moment the way `add_to_playlist()`
does, because rating a song is an upsert (create-or-update), not a
guaranteed one-time action.

### How I Reproduced It
I compared the working notification pattern (`add_to_playlist`) against the
rating logic (`rate_song`) line by line, per the investigation prompt's
hint that the bug is architectural.

`add_to_playlist` has a clean trigger point — the notification fires
immediately after the song is added to the playlist, unconditionally (aside
from checking the sharer isn't the same as the adder):

```python
if song not in playlist.songs:
    playlist.songs.append(song)
    db.session.commit()

if song.shared_by != added_by_user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_added_to_playlist",
        body=f"{adder.username} added your song '{song.title}' to the playlist '{playlist.name}'.",
    )
```

`rate_song`, by contrast, branches on whether a `Rating` already exists for
that user/song pair:

```python
existing = db.session.query(Rating).filter_by(
    user_id=user_id, song_id=song_id
).first()

if existing:
    existing.score = score
    rating = existing
else:
    rating = Rating(user_id=user_id, song_id=song_id, score=score)
    db.session.add(rating)
```

There is no `create_notification(...)` call anywhere in this function — not
missing from one branch, but entirely absent. I confirmed this by writing
two tests against a self-contained in-memory DB fixture, mirroring the
existing `seed_playlist`/`app` fixture pattern used elsewhere in the test
suite:

```python
def test_first_time_rating_creates_notification(app, seed_song_and_users):
    with app.app_context():
        sharer = seed_song_and_users["sharer"]
        rater = seed_song_and_users["rater"]
        song = seed_song_and_users["song"]

        notif_count_before = db.session.query(Notification).filter_by(
            user_id=sharer.id
        ).count()

        rate_song(user_id=rater.id, song_id=song.id, score=5)

        notif_count_after = db.session.query(Notification).filter_by(
            user_id=sharer.id
        ).count()

        assert notif_count_after == notif_count_before + 1


def test_updating_existing_rating_does_not_create_duplicate_notification(app, seed_song_and_users):
    with app.app_context():
        sharer = seed_song_and_users["sharer"]
        rater = seed_song_and_users["rater"]
        song = seed_song_and_users["song"]

        rate_song(user_id=rater.id, song_id=song.id, score=3)

        notif_count_after_first = db.session.query(Notification).filter_by(
            user_id=sharer.id
        ).count()

        rate_song(user_id=rater.id, song_id=song.id, score=5)

        notif_count_after_update = db.session.query(Notification).filter_by(
            user_id=sharer.id
        ).count()

        assert notif_count_after_update == notif_count_after_first
```

**Result against the unmodified code:**
```
bug_recreation.py::test_first_time_rating_creates_notification FAILED
bug_recreation.py::test_updating_existing_rating_does_not_create_duplicate_notification PASSED
FAILED bug_recreation.py::test_first_time_rating_creates_notification
```
The first test failed as expected — no notification was created on a first
rating (`0 == 0 + 1`). The second test passed, but not meaningfully: both
counts were `0`, since no notification is ever created in either branch.
This test only becomes a real check once the fix is applied — before that,
it passes for the trivial reason that nothing happens at all, not because
the "no duplicate notification" behavior is actually correct.

### Root Cause
`add_to_playlist` represents a genuinely one-shot event — a song is either
newly added to a playlist or it isn't, so there's exactly one natural place
to fire a notification. `rate_song` conflates two different events (first
rating vs. updating an existing rating) into the same function via an
upsert pattern (`if existing: ... else: ...`), with no notification call in
either branch. This isn't a missing line that can simply be copy-pasted
from the playlist pattern — naively adding the notification call outside
the `if/else` would fire it on every rating change, including repeated
updates to the same rating, which doesn't match the "notify on a new event"
semantics the playlist pattern establishes.

### Fix
Added the `create_notification` call inside the `else` branch only — the
branch that runs exclusively when a `Rating` is being created for the first
time — so the notification fires once per genuinely new rating event,
mirroring the "new event" semantics of `add_to_playlist`:

```python
if existing:
    existing.score = score
    rating = existing
else:
    rating = Rating(user_id=user_id, song_id=song_id, score=score)
    db.session.add(rating)

    if song.shared_by != user_id:
        create_notification(
            user_id=song.shared_by,
            notification_type="song_rated",
            body=f"{rater.username} rated your song '{song.title}' {score}/5.",
        )

db.session.commit()
```

### Verification
Re-ran both tests against the patched code:
```
bug_recreation.py::test_first_time_rating_creates_notification PASSED      [ 50%]
bug_recreation.py::test_updating_existing_rating_does_not_create_duplicate_notification PASSED [100%]
```
Both now pass meaningfully: the first test confirms a notification is
created on the initial rating (count goes from 0 → 1), and the second
confirms that updating the same rating does not create an additional
notification (count stays at 1 rather than incrementing again).

## Bug #5: The last song in a playlist never shows up

### Summary
`get_playlist_songs()` always omits the last song in a playlist, regardless
of playlist size or content. The function's own docstring states "This
function returns all songs in the playlist," directly contradicting its
actual behavior.

### How I Reproduced It
The existing test suite already reproduces this bug without modification.
Running the pre-existing tests against the unmodified code:

```python
def test_playlist_returns_all_songs(app, seed_playlist):
    with app.app_context():
        playlist_id = seed_playlist["playlist"].id
        songs = get_playlist_songs(playlist_id)
        assert len(songs) == 5  # Bug causes this to return 4
```

fails with `assert 4 == 5`, and `test_playlist_returns_songs_in_order` fails
similarly, missing `"Track 5"` from the returned titles — in a 5-song
seeded playlist, exactly one song (the last, by position) is missing in
both cases.

Reading `get_playlist_songs()` directly confirmed the cause:

```python
songs = (
    db.session.query(Song)
    .join(playlist_entries, Song.id == playlist_entries.c.song_id)
    .filter(playlist_entries.c.playlist_id == playlist_id)
    .order_by(asc(playlist_entries.c.position))
    .all()
)

return [song.to_dict() for song in songs[:-1]]
```

The query itself is correct — songs are properly ordered ascending by
`position`. The bug is isolated to the return statement: `songs[:-1]`
slices off the final element of the list unconditionally, regardless of
playlist length, so the last song by position is always dropped.

### Root Cause
`songs[:-1]` is an incorrect slice on the final return line. There is no
data condition or edge case involved — unlike Issues #1–#4, this bug fires
identically on every call, for every playlist, regardless of size, order,
or content. The function's own docstring ("This function returns all songs
in the playlist") confirms the slice is unintentional, not a deliberate
exclusion of some sentinel or placeholder entry.

### Fix
Removed the slice so all songs are returned:

```python
return [song.to_dict() for song in songs]
```

### Verification
Re-ran the existing test suite against the patched function:
- `test_playlist_returns_all_songs` — passes (`len(songs) == 5`)
- `test_playlist_returns_songs_in_order` — passes (all 5 titles present, in order)
- `test_empty_playlist_returns_empty_list` — still passes (unaffected by the fix)