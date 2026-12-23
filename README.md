# School Trip Seat Booking

## About

School Trip Seat Booking checks whether a student can reserve a seat on the school trip bus and tracks parental consent holds so trips stay within the 45-seat limit and 3-day booking deadline.

## How to use it

1. Run the test suite with `pytest -v` in this folder to verify all seat-limit and consent-hold rules.

2. Call `can_book(booked_seats, days_before_trip)` in `rules.py` to get `"booked"`, `"waiting_list"`, or `"closed"`.

3. Call `booking_status(has_consent, hours_since_booking)` in `rules.py` to get `"confirmed"`, `"held"`, or `"cancelled"` based on the 48-hour parental consent rule.

## How to add a change

1. Create a new branch from `main` for your issue or fix (for example, `tests-hassan` or `fix-consent-hold`).

2. Make your change, run `pytest -v` to check all test cases, commit with a clear message, and open a pull request using `.github/pull_request_template.md`.

3. Review the pull request using labeled comments (`Must fix`, `Suggestion`, or `Question`), approve it once checks pass, and merge into `main`.

## Team

- Hassan Al-Ageeli — Product Owner (individual submission, Tuwaiq Academy)

- Hassan Al-Ageeli — Software Developer (individual submission, Tuwaiq Academy)

- Hassan Al-Ageeli — QA Tester (individual submission, Tuwaiq Academy)

- Hassan Al-Ageeli — QA Engineer (individual submission, Tuwaiq Academy)
