# AI log

This file is part of your submission from week 5. Add one entry for each time AI helped you in a way that mattered: it wrote code you kept, it explained something you were stuck on, or it gave you an answer that turned out to be wrong.

Your teacher grades this log for honesty and for what you noticed, not for its length. "AI wrote this and I fixed two bugs" is a good entry. If you didn't use AI for a week's work, write that under the week's heading.

Copy the five lines below for each entry, and fill them in.

## Week 5

Entry 1 is required this week. Step 8 of the handout tells you what to do.

### Entry 1: two solutions, compared

- **The prompt (or a summary of it):** Give me two different solutions for the body of sortEntries, using only dart:core, and for each tell me how steps grow from 10 to 100 to 1,000 entries and whether it changes the list it was given.
- **What the AI produced:** Solution 1: copy + built-in sort(), said to be O(n log n). Solution 2: copy + insertion sort by hand, said to be O(n squared).
- **What was wrong or missing, and how I found it:** Nothing was wrong. I tested each one with `flutter test test/entry_queries_test.dart` — both passed +7, so both were right. I checked the steps claim: sort is O(n log n), a loop inside a loop is O(n squared), so the code matched what the AI said.
- **What I changed:** I kept Solution 1 because it passes all seven tests, leaves the given list alone, and grows more slowly. I did not change its logic, I only put it under the TODO comment.
- **One thing I learned:** `sort` changes the list it is called on, so you must sort a copy `[...entries]` if the original must stay as it is.
## Week 6
Entry 1 is required this week. Steps 6 and 7 of the handout tell you what to 
do.

### Entry 1: a model class from JSON, checked with a test
- **The prompt (or a summary of it):** I asked AI to write the body of `Weather.fromJson` by hand, no packages, only temperature and unit, and to tell me what could make it throw.
- **What the AI produced:** Code that reads `current.temperature_2m` and `current_units.temperature_2m`, and said it could throw if the keys are missing or the types are wrong.
- **What was wrong or missing, and how I found it:** The first version used `as double`, which failed the test with `type 'int' is not a subtype of type 'double'` when the temperature was `20` without a decimal point. My own test with the real Lahore response `{"temperature_2m": 13.0}` then passed.
- **What I changed:** I changed the cast to `(current['temperature_2m'] as num).toDouble()` so both int and double work, and used the correct keys `current` and `current_units` instead of `current_weather`.
- **One thing I learned:** JSON numbers can be int or double, so cast to `num` first, then call `.toDouble()`.

### Entry 2: the switch in TODO 6
- **The prompt (or a summary of it):** I asked AI to write `weatherErrorMessage` with a switch on `DioExceptionType`, with a different message for no internet, timeout, bad response with the status code, and a default.
- **What the AI produced:** A switch with `connectionError`, `connectionTimeout` / `receiveTimeout`, `badResponse` using `error.response?.statusCode`, and `default`.
- **What was wrong or missing, and how I found it:** Nothing was wrong. I checked it against the comments in the file and ran `flutter test test/weather_api_test.dart` - the 500 test passed because the message contained `(500)`.
- **What I changed:** I kept AI's switch as it was, only made sure the messages matched the file exactly: `No internet connection.`, `The weather service is too slow.`, `The weather service has a problem ($statusCode).`, `Could not load the weather.`
- **One thing I learned:** A `switch` on `error.type` is clearer than many `if` / `else` checks, and `?.` is needed because `response` can be null.