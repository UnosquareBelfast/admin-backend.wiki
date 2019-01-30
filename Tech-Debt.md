* Remove password column from DB.
* Add unit tests/integration tests.
* Remove unused view models/dtos
* Remove total holidays from employee table.
* Add error messages for 403 responses. Currently impossible to distinguish between admin permission error and expired token error.
* Use AsQueryable for Holiday Splitting Queries
* Implement Public Holidays for future years
* Fix FE bug whereby view all teams (admin function) throws an error if there are no teams. Should just show empty table.
* Fix bug with authentication token expiring quickly.
* Fix inconsistency with admin privileges (Azure and app).
* Event messages not being added to DB when holiday rejected.
* Add FE capability to update employee details and promote/revoke admin privileges
* Remove new employee form, now handled by Azure.
* Updating employee sets total holidays to 0.
* Employees have the form to update holidays
* Display half days in the dashboard differently from full days
* Add Half days logic to front end in the view all holidays and employee holidays modals
* Updating already approved holidays goes back to pending