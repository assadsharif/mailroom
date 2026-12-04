# Predictions

Write each prediction before the run. Never change it afterwards.

## Step 0 · The base
Name and audience: Kettlebird Tea's Steep Club, for tea lovers.
Prediction:

## Step 1 · Count your subscribers
Total and per group:

- Total: 24
- tea-curious: 8
- gift-buyers: 8
- daily-drinkers: 8

Gave consent: 24

## Step 2 · Dates
Does 2026-10-21 count in the last 30 days? Yes. With the run date 2026-11-20 the window starts on 2026-10-21, so that day counts and 2026-10-20 does not. 7 subscribers fall inside it.
First Monday of December 2026 and the send after it: 2026-12-07, and the send after that is 2027-01-04.

## Step 3 · Reading an error
Will it crash? Last line of the error:

## Step 4 · Real tests
How many tests after the move, one per behavior: 14.

One for each behavior: 24 in total; 8 in each of the three groups; 7 joined in the last 30 days; 2026-10-21 counts and 2026-10-20 does not; the next send for 2026-11-20, 2026-12-07 and 2026-12-31; --since 2026-10-01 gives 12; the subscribers command; the next-send command; a bad row reported with its row number.

## Step 5 · Tests first
Expected answers for the six subject cases:

- "The Steep Club opens Monday": no problems.
- "Your Steep Club box ships on Monday with new teas." (exactly 50 characters): no problems.
- "Your Steep Club box ships on Monday with fresh teas" (51 characters): one problem, too long.
- "Subject:" with nothing after it: one problem, empty.
- "Subject:" followed by spaces only: one problem, empty.
- no Subject line at all: one problem, missing.

## Step 7 · The rest of the rules
My cases:
- `issues/issue-01.md`: no problems.
- a preview of 91 characters: one problem.
- no `{{first_name}}` in the body: one problem.
- two links: one problem. A link starting `http://` still counts as a link.
- no footer, and no greeting: two problems.

## How long is an emoji?
- A reader sees: 20 characters.
- Python's `len()` says: 21.

`👍🏽` looks like one character, but it is two code points: 👍 and the skin-tone modifier 🏽.

## Step 8 · Modules
My prediction: an import error, because the path changed.

The tests that import from the old module path fail with `ModuleNotFoundError` / `ImportError` before their assertions run. The test bodies do not change; only the import lines do.

## Step 9 · Types
Crash or wrong answer? Which is worse:

## Step 10 · Classes
What print(subscriber) shows:

## Step 11 · Schemas
Which of the 8 sign-up rows will the model accept:
Shape only — the meaning rules (must be @example.com, not a future date) are checked later, so a Gmail address or a future date can still pass shape.
Accepted, 4: Maria, Sara, Tom, Ines.
Rejected, 4: Omar (email is empty), Lena (consent is empty), Kofi ("Gift Buyers" is not one of the three names), Hana (the model cannot read 21/10/2026 as a date).

## Step 12 · What a schema lets through
Which two rules can live inside the model:
The @example.com rule could live inside the model: it needs only the text of the email field, nothing from outside the row.
The date rule cannot: it needs the run date, which is a fact about the run, not about the row. The same row is fine on one date and wrong on another, so the model would have to be given the date before it can judge — and a model that needs the run date stops being a shape check.
Both stay in meaning_problems. Shape asks "does this look like an email / a date?", our rules ask "is this email ours / is this date allowed for this run?"

## Step 13 · Errors as design
Stop everything, or report and carry on: no file, wrong columns, bad date, Gmail address, two links:
Stop everything: no file, wrong columns. The file itself is unusable — every row would fail for the same reason, so there is nothing useful to report row by row. One plain sentence, exit 2.
Report and carry on: a bad date in one row, a Gmail address, an issue with two links. Each is one row's or one rule's problem, and the person fixing them wants the whole list in one pass. Print every problem with its row or name, then exit 1.
The line between them: a problem that makes every row unreadable stops the run; a problem that is confined to a row or a rule is collected.

## Step 14 · JSON
How the run date looks in the file:

## Step 15 · One email
Status code and body for a good email:

## Step 16 · Failures
Status for: no subject, unknown id, server switched off:

## Step 17 · Async
Time for 24 emails one by one, and five at a time:

## Step 18 · SDK
Does the SDK retry, and how long does it wait:

## Step 19 · Pull requests
Files the report command will touch:

## Step 20 · Evidence
Tests, types, or a person catches the new rule:

## Step 21 · Checks that block
Will GitHub allow the merge of a 56-character subject:

## Step 22 · Review
Which rules can no test catch:

## Step 23 · Approvals
Which files could do real harm:

## Step 24 · After the merge
Why the http:// link gets through, and whose call the older test is:

## Step 25 · Guard
What the guard reads from the hook JSON:

## Step 26 · Studio
Who notices a 56-character subject first:
