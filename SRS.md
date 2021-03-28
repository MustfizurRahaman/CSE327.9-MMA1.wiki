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
2. Login/logout/ User search.
3. System search/delete.
4. Capturing Picture.
5. Uploading pictures from device memory.
6. Showing medicine description.
7. Detecting handwriting.
8. Payment option
9. Confirmation of Payment and Sending confirmation email.
10. Add/delete items in Cart.


### 2.4 Operating Environment
Operating environment for our web app is listed as below: 
* Distributed Database.
* Database: MySQL.
* Language: HTML, CSS, Python, JavaScript.
* Framework: Flask.
* Coding Environment: VScode, Notepad++.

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

**TITLE:** User image upload from storage

**DESCRIPTION:** User will have an option to upload his prescription. He will see a rectangle box with image upload option. Clicking that “Upload image” option, a window will open up, the storage directory. From there s/he has to browse throw the folder and select the image of his prescription. S/he will have the choice to upload an image with the file format of either a jpg or png file from his/her device. 

**DEPENDS:**
  Confirmation -
1. **Success:** The uploaded image will be shown in that rectangle box. 
   **"Image uploaded."**
2. **Failure:** Display massage-
  **“Your file format is not in jpg or png. Please upload a image with right format.”**
 

**TITLE:** Detecting Handwriting from prescription image.

**DESCRIPTION:** User’s uploaded picture of his medicine prescription will be analyzed through the system to detect the name of the prescribed medicines, for which we will be using datasets to detect the name of the medicine written in user’s prescription.

**DEPENDS:**
Confirmation -
1. **Success:** text from the image and available information would display. 
  **"The name of the medicines that are detected are …."**
2. **Failure:** Display massage-

   a. **"Your file format is not in jpg or png. Please upload the correct image."**

   b. **"Name of the medicine is not clear enough to detect. Please upload a clear image."**

3. **Warning:** Display message-
   **"Not all medicine names were detected."**


**TITLE:** Capturing Image via device camera.

**DESCRIPTION:** User’s will be able to take instant image of his prescription to upload as well. This option will ask his devices permission to use the camera, then once the permission is granted, he’ll be able to take picture of his prescription and it’ll be automatically selected to be uploaded.

**DEPENDS:**
 Confirmation - 
1. **Success:** The uploaded image will be shown in that rectangle box. 
   **"Image uploaded."**
2. **Failure:** Display massage-
 
   a. **"Camera use permission not granted."**

   b. **"System camera not working/not supported."** 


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