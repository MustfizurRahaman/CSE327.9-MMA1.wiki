# Software Requirements Specification
# For Online Medicine Service



**Prepared by:**
* Asif Arman Rahman
* Md. Hasnat Alam
* Ilmiat Farhana
* Mustafizur Rahaman  


**Department of Computer Science & Engineering,**
**North South University**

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

