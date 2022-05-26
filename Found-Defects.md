1. Attempt to login with wrong username shows “Something went wrong” instead of asking user to create account
1. When creating an account, blank username and password are accepted on UI. User needs to click “Create account” to understand, that data is not correct. Should be validated on UI
1. Attempt to login with wrong password shows “Something went wrong” instead of asking user to reset password
1. When searching for an event request not trimmed, extra spaces are not deleted. For example, “Test” and “      Test   ” should be the same, as well as “Test event” and “Test      event”
1. Filter by multiple cities works incorrectly. Two or more cities count as “AND”, but not “OR”. For example, filter by “Lviv, Kyiv” will be treated as “Events which took place in Lviv and Kyiv at the same time”, which won’t return anything (as everything can be only at one place at a certain time).
1. When applying to an event user can leave data fields empty (or fill with spaces) and still can proceed with his application. Data should be validated
1. User isn’t able to add photo on profile page
1. Button “My Events” doesn’t work
