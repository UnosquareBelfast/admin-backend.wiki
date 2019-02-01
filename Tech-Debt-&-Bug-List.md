# BACK END

### Feature Enhancement
- [ ] Add error messages for 403 responses. Currently impossible to distinguish between admin permission error and expired token error.
- [ ] Implement Public Holidays for future years
- [ ] Employees have the form to update holidays
- [ ] Add logging
- [ ] Refactor Event Controllers to use a single all-purpose controller
- [ ] Add functionality for cancelling and updating None holidays (wfh)
- [ ] Add other event types (sick day, Compassionate leave, travel etc)

### Tech Debt
- [ ] Remove password column from DB.
- [ ] Add unit tests/integration tests.
- [ ] Remove unused view models/dtos
- [ ] Remove total holidays from employee table.
- [ ] Use AsQueryable for Holiday Splitting Queries
- [ ] Remove new employee form, now handled by Azure.
- [ ] Updating employee sets total holidays to 0.
- [ ] Remove HalfDay from Event Root level so it only uses EventDate

### Bug Fixes
- [ ] Fix bug with authentication token expiring quickly.
- [ ] Fix inconsistency with admin privileges (Azure and app).
- [x] https://dev.unosquarebelfast.com/admin/holidays Returns all holidays not just employee holidays (Find out front end uses of Get /Holiday/
- [x] Updating approved holidays doesn't set it back to unapproved
- [ ] Validation needs added so employees can't have a contract for the same team twice in the same period.

# FRONT END
### Feature Enhancement
- [ ] Add FE capability to update employee details and promote/revoke admin privileges

### Bug Fixes
- [ ] Event Messages not populating in front end
- [ ] Display half days in the dashboard differently from full days
- [ ] Add Half days logic to front end in the view all holidays and employee holidays modals
- [ ] Fix FE bug whereby view all teams (admin function) throws an error if there are no teams. Should just show empty table.