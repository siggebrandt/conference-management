# Project 2: Conference Management

An academic conference needs an application to keep track of submitted articles, their status, reviewers, reviews and comments. We interviewed the chair of the conference. This is the result.

Three types of users work with the application: **admin** (the application admin, not the database admin), **reviewer** and **author**. Every user logs in (authors with e-mail and password, reviewers with id number and password). A simple text menu is enough, and it must be possible to switch user without restarting the program.

## Rules

- Each year the conference receives articles during one submission period (start date – end date) defined by the admin.
- An article has one of these statuses: submitted, under review, accepted, rejected or withdrawn.
- The application's current date is today's date unless the admin has set another date (CM-A9). All date-dependent rules use this date.
- Each article is reviewed by exactly two different reviewers. The status stays under review until both have decided. If both accept, the article is accepted; if at least one rejects, it is rejected.
- Reviewer names are never shown to authors.

## Admin

- **CM-A1** Add the submission period (start date and end date) for a year. There is at most one period per year.
- **CM-A2** Close the current submission period early (the end date becomes the current date).
- CM-A3 Add a reviewer: id number, full name, phone number, affiliation and research area.
- CM-A4 Remove a reviewer. A reviewer who has been assigned articles cannot be removed; the application explains why.
- CM-A5 When the submission period has ended: see the submitted articles of the current year and assign two different reviewers to each article. The status changes to under review.
  - reviewer may not be assigned an article if any of its authors has the same affiliation as the reviewer (conflict of interest).
  - A reviewer can have at most five articles per year. The number of assigned articles is shown when assigning.
- CM-A6 See all articles of a chosen year with details, status and average review score.
- CM-A7 Search for articles by title, author name, year, article type and status. Searches accept parts of words.
- CM-A8 See statistics per year and article type: number of submitted, accepted and rejected articles and the acceptance rate in percent.
- CM-A9 Set the application's current date (and reset it to today).

## Author

- CM-AU1 Sign up with first name, last name, affiliation, e-mail and phone number. An author can only register once.
- CM-AU2 See the current year's submission period. If it is closed, an informative message is shown.
- CM-AU3 Submit one or more articles during the submission period: article type (short article, full article or poster), title, 1–4 keywords (comma-separated; a keyword may contain several words) and the text of the article (no fixed upper limit; choose a suitable data type). The status becomes submitted.
- CM-AU4 Add 0–5 co-authors to an article (name, e-mail, affiliation). The submitting author is the responsible author.
- CM-AU5 See his/her articles of the current year with status. The reviewers' comments are shown when the article is accepted or rejected.
- CM-AU6 Withdraw an article as long as its status is submitted.

## Reviewer

- CM-R1 See a list of all articles assigned to him/her in the current year and whether he/she has reviewed them.
- CM-R2 Search among the assigned articles that he/she has not reviewed yet.
- CM-R3 Review an assigned article once: decision (accept or reject), score 1–5 and a comment.
- CM-R4 When both reviewers have decided, the article status changes automatically (see Rules).

## Design decisions you must be able to explain at the examination

- How authors, co-authors and articles are related.
- How you guarantee exactly two different reviewers per article, the conflict-of-interest rule and the workload limit.
- How the article status is updated after the reviews (trigger, function or application code).
- What happens to reviews and statistics if an article is withdrawn.

Optional (VG): log every status change of an article with date and time in a separate table, using a trigger.
