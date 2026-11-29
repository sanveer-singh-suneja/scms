# Fairness allocation and waitlist

The [fairness engine](../code/backend/app/services/fairness_engine.py) receives a slot in PENDING_ALLOCATION and reads its REQUESTED bookings. For each student it counts returned and returned-damaged transactions in the preceding seven days and finds the days since the latest return. A student with no history receives no recency penalty.

The score is the student's seven-day return count divided by the maximum of one and the largest count in the batch, plus a recency penalty. That penalty is the positive difference between the recency threshold and days since last return, multiplied by the recency weight. Lower scores rank first. Request creation time breaks a score tie. The configured daily usage cap applies when a student submits a booking through the [booking service](../code/backend/app/services/booking.py).

The batch confirms bookings up to available capacity and assigns one-based positions to the rest. It saves allocation timestamps and scores, adds the corresponding in-app notifications, and commits booking and slot changes. It closes an empty batch. Otherwise, it sets the slot to FULL when capacity is exhausted or OPEN when capacity remains.

When a confirmed booking releases capacity through an eligible cancellation or no-show, the first waitlisted booking can be promoted. Remaining queue positions are adjusted. [Activity diagram](Diagrams/activity/activity.svg) · [Fairness tests](../code/backend/tests/test_fairness.py)
