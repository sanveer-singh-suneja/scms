# Equipment lending workflows

1. The student selects equipment and an open slot in Flutter. The API validates the booking and stores a REQUESTED record.
2. At cutoff, the scheduler starts batch allocation. An administrator can trigger the same engine manually. The student sees confirmation or a waitlist position and can view the matching notification.
3. At pickup, staff validate the student's identifier and the equipment. The issue endpoint checks the confirmed booking and matching available item before recording the loan and changing inventory.
4. Staff record the condition at return. The system updates transaction and equipment state, completes the booking and makes the result available to students and administrators.
5. Background jobs check overdue loans, send in-app reminders and detect no-shows. A released confirmed booking can allow the first eligible waitlisted request to move up.

[Local demonstration](local-demo.md) · [Sequence diagram](Diagrams/sequence/sequence.svg) · [Allocation policy](FAIRNESS_ALGORITHM.md)
