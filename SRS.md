# Software Requirements Specification For Life Pharma



**Prepared by:**
* Asif Arman Rahman - 1712651642
* Ilmiat Farhana - 1712428642 
* Ayanty Devi - 1711564042
* Mustafizur Rahaman - 1712847642
* Md. Hasnat Alam - 1712610642



**Department of Computer Science & Engineering, North South University.**

**March 2021**

***

# Chapter 1

## Introduction

### 1.1 Purpose
Our project aims to provide an OCR (Optical Character Recognition) based medicine store service. There will be different features from where a user can take a picture of the medicine name. This website will give him/her the associate information about that medicine and the opportunity to purchase it. 

### 1.2 Intended Audience
This project has been implanted under to supervision of our course instructor. This project is an e commerce-based service. Any people interested in knowing about any medicine and want to buy that from home could use this web app. 

### 1.3 Intended Use
In Bangladesh, medicine is a common commodity. Most of the time, people know very little about their medicine and getting hassle to purchase them from the pharmacy. Using this web app, any old or child persons struggling to type in the phone could buy medicine online. They will take a photo of the medicine's name, and our web app will provide the information about that medicine and allow buying medicine from home.  This service will reduce the struggle to go to the pharmacy and make everyday life easier. 

### 1.4 Product Scope
In the project purpose, the main idea of the project is remaining. This project is an e-commerce based online medicine shop where anybody can search for their medicine by uploading the image of the medicine's name. This web app would be helpful for senior citizens and those who are not comfortable with typing. Besides this uncommon searching facility, the user will also be able to know about their searching medicine.  A user can also buy his/her necessary drug using this web app. The user must have an account in this system, and a virtual cart will be associate with the account to know the order update.  Users can make cashless payments using the online payment system. 

The benefit of our project: 
* An OCR-based searching system. 
* Getting the information about any drug in one platform 
* The facility to order necessary medicines without any hassle. 
* Getting home delivery of medicine and track the order. 
* Cashless payment via online payment. 
* Track the history of drug purchasing. 


### 1.5 Risk Definition
* Risk of having sensitive drug to the wrong hand. 
* Challenge of quality control. 
* Giving a smooth and correct prediction from the picture at every time. 



# Chapter 2

## Overall Description

### 2.1 Product Perspective
Our web app will is a modern and smart solution for all the patients who have been trying to find their prescribed medicine in their nearest medicine shops or online. Our online store will provide them the necessary medicines that they will be able to order from the comfort of their own home. Our system will also be a smart solution as it will find the medicine for the user itself by detecting the medicine name from the prescription of the user. 

### 2.2 User Classes and Characteristics
There are two user classes in our system- Admin, System, Customer.

**Admin:**
Admins will be maintaining the whole system. They will also have knowledge and control over the system. 
Admins will be able to: 
* Add/ Delete a drug
* Update drug stocks
* Delete a customer’s account

**System:** 
System will be finding the medicine for the customer. System will:
* Detect medicine mentioned in the prescription.
* Find the prescribed medicine.
* Display medicine information. 

**Customer:** 
Customers will be the main user of the system. They will able to-
* Take pictures of a prescription
* Upload pictures of prescription
* Search a medicine with or without a picture of the prescription
* Buy medicines 
* Pay for medicines using online payment system 


### 2.3 User Needs 
Here the need of the user is to find the drug/medicine they have been prescribed. Our system will help to find them those drugs and save their valuable time in that process. To help the user in the process we will implement things like: 

* User Friendly: We will make sure to design a user-friendly interface so that our webapp is easy and intuitive to use.   
* Seamless Experience: We will design our website to make sure that existing users can find their already prescribed and bought medicines with ease. We will also implement functions for user to find drugs in a simpler way. 
* Information: We will be providing necessary information of the medicine a user is going to buy. This will help the user make sure that they are buying the right medicine. 
* Features: How functions will be implemented. Our systems will have simple features so that customers can easily find and buy their prescribed medicines. Here is the list of features we will be implementing in our web app- 

1. User Registration.
2. Login/logout.
3. System search/delete.
4. Showing medicine description.
5. Capturing Picture.
6. Uploading pictures from device memory.
7. Detecting handwriting.
8. Payment option
9. Confirmation of Payment and Sending confirmation email.
10. Add/delete items in Cart.


### 2.4 Operating Environment
Operating environment for our web app is listed as below: 
* Language: Python, HTML, CSS, JavaScript, Bootstrap.
* Framework: Flask.
* Distributed Database.
* Database: Flask_SQLAlchemy.
* Coding Environment: Visual Studio Code, PyCharm, Notepad++.

### 2.5 Constraints
These might include: 
* The system should be developed using Python and MySQL(database) for back end. 
* The system should be developed using Flask as the framework.
* The system should be developed using technologies as HTML, CSS, JavaScript for front end. 
* The system has limitation for a customer who want to find and buy his medicines, they need to register and log in to our web app first to be able to find and buy medicine.
* User will need to upload or take a picture of the prescription to be able to find medicine in the web app.
* System won’t be able to backup all the photos a customer has uploaded due to limitation of the server storage. 
* Customer will need to enter valid credit card information to process the online payment system. 
* Admins can delete as user profile/account.


### 2.6 Assumption & Dependencies
The implementation of the medicine detection from prescription’s picture will depend on the proper implementation of the OCR model and API. The proper implementation of the project will also depend on the equal participation of all the members of the team.  



# Chapter 3

## Requirements

### 3.1 Functional Requirements

### 1)

**TITLE:** User Registration

**DESCRIPTION:** After a user clicked on registration option, then he/she should be able to
visit the registration from. The user must provide his/her name, email address and
password. Furthermore, the user must confirm their email address and password. If there have
may user names in one then create different user name manually. The register information is
stored on the database and in future the user will be logged in using these email address and
password.

**DEPENDS:** Index Page

**Confirmation:**
1. **Success:** registered account and refer to login page.

      a. **"Your registration successful"**

2. **Failure:** Display massage-

     a. **“Email address is already registered”**

     b. **“Your email address doesn’t match. Try again”**

     c. **“Your password doesn’t match. Try again”**

     d. **“You can’t give black information. Please fill up every information”**

     e. **“Password must be 6 character”**

### 2)

**TITLE:** User log in

**DESCRIPTION:** After successfully register a user should be able to log in to the system.
Ones a user logged in to the system next time he can log in automatically. If he/she try
from new browser he/she has to clicked in login menu and put their register email and
password. After login a user should see the upload photo option and his order history. He
could upload any photo and extract the text from that.

**DEPENDS:** User Registration

**Confirmation:**

1. **Success:** Valid user logged in and refer to home page.

     a. **“Remember me ” ticked- store cookie and automatic login next time.**

     b. **“Remember me” not ticked- force login next time.**

2. **Failure:** Display message-

     a. **“Incorrect email or password. Try again.”**

### 3)

**TITLE:** User image upload and search

**DESCRIPTION:** At home page user should see a rectangle box with upload option. After
click that option he/she could choose a JPG or PNG file from his/her device. After finish the
uploading he/ she has to click the search button bellow the box. Then the text from that
image(1 word) will be shown and related information regarding that word(medicine name)
will also be shown.

**DEPENDS:** User log in

**Confirmation:**
1. **Success:** Text from the image and available information would display.

    a. **“Your medicine name is ”**

2. **Failure:** Display massage-

    a. **“Your file format is not in JPG or PNG. Please upload the correct image.”**

    b. **“This medicine information is not available in our database.”**

### 4)

**TITLE:** Showing Medicine Description

**DESCRIPTION:** Customer can view this after clicking on the medicine details. This will show all the
information about the medicine. It will include information like – dosage, treatability, side effect,
medicine components etc. It will depend on the search result of the customer.

**DEPENDS:** Search

### 5)

**TITLE:** Add/Delete Items in Cart

**DESCRIPTION:** every customer will have a unique cart, where he/she will be able to add or delete items. It
will be a small size floating button showing the number of items in the cart and total expense only. This
will help customer to add more item to the cart. Customer can check out once his/her shopping is done
and then the system will give the user a detailed view of the cart with prices of the medicine and the
added total of the expense. It will also provide him the payment option.

**DEPENDS:** User Registration

**Confirmation:**

**1.** If a user add item to the cart –

   a. **“Item added successfully!”.**

**2.** If a user deletes an item from the cart –

   a. **“Item removed”.**

**3.** If a user delete all items from the cart –

   a. **“The cart is empty.”**

### 6)

**TITLE:** User image upload from storage

**DESCRIPTION:** User will have an option to upload his prescription. He will see a rectangle box with image upload option. Clicking that “Upload image” option, a window will open up, the storage directory. From there s/he has to browse throw the folder and select the image of his prescription. S/he will have the choice to upload an image with the file format of either a JPG or PNG file from his/her device. 

**DEPENDS:** Home page

**Confirmation:**
1. **Success:** The uploaded image will be shown in that rectangle box. 
   **"Image uploaded."**
2. **Failure:** Display massage-
  **“Your file format is not in JPG or PNG. Please upload a image with right format.”**
 
### 7)

**TITLE:** Detecting Handwriting from prescription image.

**DESCRIPTION:** User’s uploaded picture of his medicine prescription will be analyzed through the system to detect the name of the prescribed medicines, for which we will be using datasets to detect the name of the medicine written in user’s prescription.

**DEPENDS:** User image upload from storage, Capturing Image via device camera.

**Confirmation:**
1. **Success:** text from the image and available information would display. 
  **"The name of the medicines that are detected are …."**
2. **Failure:** Display message-

   a. **"Your file format is not in JPG or PNG. Please upload the correct image."**

   b. **"Name of the medicine is not clear enough to detect. Please upload a clear image."**

3. **Warning:** Display message-
   **"Not all medicine names were detected."**

### 8)

**TITLE:** Capturing Image via device camera.

**DESCRIPTION:** User’s will be able to take instant image of his prescription to upload as well. This option will ask his devices permission to use the camera, then once the permission is granted, he’ll be able to take picture of his prescription and it’ll be automatically selected to be uploaded.

**DEPENDS:** Home page

 **Confirmation:**
1. **Success:** The uploaded image will be shown in that rectangle box. 
   **"Image uploaded."**
2. **Failure:** Display message-
 
   a. **"Camera use permission not granted."**

   b. **"System camera not working/not supported."** 

### 9)

**TITLE:** Payment Option

**DESCRIPTION:** User will be able to pay through online payment service. Here we will build paypal payment system. It is easier to pay through paypal. User will be able to redirected to his paypal account and buy things from cart. He will receive a confirmation message and after accepting it the bill will be paid from his account.

**DEPENDS:** User have to have the paypal account.

**Confirmation:**
1. **Success:** Payment is done.

    a. **Current balance will be shown.**

2. **Failure:** Display message-

    a. **“Wrong password”**

    b. **“Not enough balance”**

### 10)

**TITLE:** Confirmation of payment

**DESCRIPTION:** When the payment is done, user will get a confirmation mail link. After clicking in the link he will be redirected to paypal account. There he will see the cart and the “payment through paypal” option. After clicking it, the payment will be done and he will also get an email that payment is done through his account.

**DEPENDS:** Paypal should be linked with his Gmail.
 
**Confirmation:**

1. **Success:** 

   a. **Payment confirmation.**

   b. **Payment is processing.**

   c. **Payment done.**    
  
2. **Failure:** Display message- **“You do not have sufficient balance.”**


### 3.2 Non Functional Requirements
**Performance Requirements:**
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must not take too long to appear on the screen.

**Security Requirements:**
* System will use secure database.
* Normal users can just read or write information but they cannot edit or modify existing information.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users.


# Appendix A

## Glossary

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**PNG:** Portable Network Graphics(PNG) is a raster-graphics file format that supports lossless data compression. PNG was developed as an improved, non-patented replacement for Graphics Interchange Format (GIF).

**JPG:** JPEG or JPG is a commonly used method of lossy compression for digital images, particularly for those images produced by digital photography. The degree of compression can be adjusted, allowing a selectable trade-off between storage size and image quality.