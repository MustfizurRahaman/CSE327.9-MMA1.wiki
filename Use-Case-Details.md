# Use Case Details 

### Use Case Name: User Login to the System 

**Actor:** User

**Scenario:** 

1. Input user name and password.

2. Check user name and password (user authentication).

3. Save name and password (cookies).

4. Remember password.

**Exception:**

1. Required page not found.

2. No database connection.

**Precondition:**

1. URL of login page from web browser.

2. User need to sign up/ register (create an account) first.

**Post Condition:**

1. Successful - Logging in to the system.

2. Unsuccessful - Stay in same page showing error message.

3. Exception - Stay in same page if possible.



### Use Case Name: Logging out

**Actor:** User

**Scenario:**  Clicking on log out button.

**Exception:**

1. Required “log out” button not found.

2. No directory.

**Precondition:**

1. Log out button on web page.

**Post Condition:**

1. Successful - Logged out from the system.

2. Unsuccessful - Couldn’t logged out successfully, showing error.

3. Exception: Stay in same page if possible. 



### Use Case Name: System Search/ Delete/ Add/ Update

**Actor:** User

**Scenario:**

1. User can view search, delete, add, update options in the web pages.

2. User can search, delete, add, update data.

**Exception:** 

1. Required options not found/ working.

2. No database connection.

**Precondition:**

1. URL of required pages from the web browser.

2. Search, delete, add, update buttons.

**Post Condition:**

1. Successful - Searching, deleting, adding, updating data successfully.

2. Unsuccessful - Couldn’t able to search, delete, add and update.

3. Exception - Stay in same page if possible.