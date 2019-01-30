# BACK END
* Remove password column from DB.
* Add unit tests/integration tests.
* Remove unused view models/dtos
* Remove total holidays from employee table.
* Add error messages for 403 responses. Currently impossible to distinguish between admin permission error and expired token error.
* Use AsQueryable for Holiday Splitting Queries
* Implement Public Holidays for future years
* Fix bug with authentication token expiring quickly.
* Fix inconsistency with admin privileges (Azure and app).
* Remove new employee form, now handled by Azure.
* Updating employee sets total holidays to 0.
* Employees have the form to update holidays
* Updating already approved holidays should go back to pending
* Add logging
* https://dev.unosquarebelfast.com/admin/holidays Returns all holidays not just employee holidays
* Add functionality for cancelling and updating None holidays (wfh)
* Add other event types (sick day, Compassionate leave, travel etc)

# FRONT END
* Event Messages not populating in front end
* Display half days in the dashboard differently from full days
* Add Half days logic to front end in the view all holidays and employee holidays modals
* Add FE capability to update employee details and promote/revoke admin privileges
* Fix FE bug whereby view all teams (admin function) throws an error if there are no teams. Should just show empty table.