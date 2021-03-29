
# Use Case Details 

### Use Case Name: Create an Account

**Actor:**  User 

**Scenario:**
1. Users can view the registration window. 
2. Users give username, email Id , password and confirmation password in the appropriate box. 
3. Users click the “Register” button.  
4. Store one user account in the database. 

**Exception:** 
1. Email Id is not valid 
2. Password and confirmation password doesn't match.
3. Page not found. 
4. No Database connection. 

**Precondition:** 
1. User has a device with internet connection. 
2. URL of  Create  Account page. 

**Post Condition :**
1. Successful : Create a User account successfully.
2. Unsuccessful : Don’t create a User account and stay at the same page and stay at the same page with an error message.  
3. Exception: Stay on the same page. 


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



### Use Case Name: Upload an Image 
**Actor:** User

**Scenario:** 
1. User can view the Upload button at the home page. 
2. User click the upload button and two buttons will appear “Capture Image” and “Browse”. 
3. User clicks the “Browse” button and the user will view his/her file directory. 
4. User will select just one “png” or “jpg” file and click the select button. 
5. User will view the file name in the uploading  box. 

**Exception:** 
1.File format is not “jpg” or “png”. 
2.No Database connection. 
3.Device has no file directory.

**Precondition:** 
1. Users have a registered account. 
2. User has a device with internet connection.
3. Users have the URL of the web app. 

**Post Condition:** 
1. Successful: Show the file name in the uploading image box. 
2. Unsuccessful: show the message file format doesn't match.
3. Exception: Stay at the same page if possible. 

### Use Case Name: Detect Handwritten word 

**Actor:** User

**Scenario:** 
1. User will click the detect the name option after upload or capture the pictures. 
2. System will call the API of OCR. 
3. The predicted word will be shown below the upload image box. 

**Exception:** 
1. No internet Connection. 
2. Blank image. 
3. User doesn’t give any image. 

**Precondition:** 
1. User must have a registered account. 
2. User upload a proper image of one word. 
3. Users have the URL of the web app. 
 
**Post Condition:** 
1. Successful: Show the predicted medicine name below the uploading box. 
2. Unsuccessful: show the message file format doesn't match.
3. Exception: Stay at the same page if possible. 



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



### Use Case Name: Most Recent Search

**Actor:**  User

**Scenario:**
1.	User is logged in.
2.	User clicks on the textbox related to the search.
3.	The textbox expands like a floating window, adding 5 rows below the textbox.
4.	In those rows, the top 5 things that are searched by the users will be shown.

**Exception:**
1.	Not logged in.
2.	No records of search before this user.
3.	No Database connection. 

**Precondition:**
1.	User has a device with internet connection.
2.	 User is logged in and in homepage.

**Postcondition:**
1.	Successful: User is able to see the most recent searches.
2.	Unsuccessful: Show nothing but the textbox for user to type in.  
3.	Exception: Stay on the same page. 



### Use Case Name: Capturing Image

**Actor:**  User 

**Scenario:**
1.	User can view the “Capture Image” button at the left side of the “Upload” button. 
2.	User clicks the “Capture Image” button and the OS the user is using will ask permission to use the devices camera. 
3.	User will then capture image through the device camera.
4.	The captured will then be shown in the uploading box. 

**Exception:**
1.	Device does not have camera. 
2.	User not giving permission to use his camera. 

**Precondition:**
1.	User has a device with internet connection.
2.	User device has a working camera. 

**Post Condition:**
1.	Successful: Show the file name in the uploading image box. 
2.	Unsuccessful: Picture was not captured.
3.	Exception: Stay at the same page if possible. 


###  Use Case Name:  Payment Option

**Actor:** User

**Scenario:** User will be able to pay through online payment service. Here we will build paypal payment system. It is easier to pay through paypal. User will be able to redirected to his paypal account and buy things from cart. He will receive a confirmation message and after accepting it the bill will be paid from his account.

**Exception:**
1. “ Wrong- password”
2.  “Not enough balance.”

**Precondition:** User have to have the paypal account.

**Post Condition:**

Success: 
1. Payment is done.
2. Current balance will be shown.


### Use Case Name: Confirmation of payment

**Actor:** User, Web App

**Scenario:** When the payment is done, user will get a confirmation mail link. After clicking in the link he will be redirected to paypal account. There he will see the cart and the “payment through paypal” option. After clicking it, the payment will be done and he will also get an email that payment is done through his account.

**Exception:**
 “You do not have sufficient balance.”

**Precondition:**  Paypal should be linked with his email. 

**Post Condition:**

Success:  

1. Payment confirmation.

2. Payment is processing.

3. Payment done.

