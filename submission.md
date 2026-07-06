# MixTape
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