Update this whenever new functional requirements are added to the project. Create a new table for each backlog item that has been completed. New tables should be inserted in ID order (i.e ID 3 is between ID 2 and ID 4) and the final pass/fail column should be kept blank until the tests have been run. E.g.

## ID: Example - Example Testing Table

| Method | Description | Expected Outcome | Passed |
|--------|-------------|------------------|--------|
| Mark a task as complete | Create 4 jobs and mark 2 of them as complete | 2 of the tasks should be moved from the incomplete list to the complete list | |

## ID4: Auction Items

| Method | Description | Expected Outcome | Passed |
|--------|-------------|------------------|--------|
| Test for future start time | Create an auction with a start time in the past | The app should reject the auction with a validation error "Auction start time must be in the future." | |
| Test for scheduled auctions | Create an auction that is scheduled to start in more than 5 days | The app should reject the auction with a validation error "Auctions can only be scheduled up to 5 days in advance." | |
| Test auction minimum duration | Create an auction with a duration of less than 1 hour | The app should reject the auction with a validation error "Auctions must last for at least 1 hour." | |
| Test auction maximum duration | Create an auction with a duration of more than 5 days | The app should reject the auction with a validation error "Auction duration cannot be longer than 5 days." | |
| Test auction ends after it starts | Create an auction with a start date after the end date | The app should reject the auction with a validation error "Auction end must occur after auction start time." | |
| Test successful auction creation | Create an auction with all valid data | The auction should create the auction successfully with the message: "Auction created successfully!" | |
