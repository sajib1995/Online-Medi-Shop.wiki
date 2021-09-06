[SRS PDF](https://drive.google.com/drive/u/2/my-drive)

# Software Requirements Specification For  Online Medi-Shop



## Prepared By

Amin Bin Taher – 1722245642 

Mohammad Sajibul Bari - 1520207642

S.M. Atiqur Rahman - 1831307042 

Radone Hossain - 1812912642 

Md. Hasibul Hasan - 1722351642  




_North South University_

_Software Engineering (CSE-327)_

_12 July 2021_



# Revision History


|Revision| Date| Author(s)| Description|
|--------|-----|----------|------------|
|1.0| 09.07.2021|Amin Bin Taher|
|2.0| 10.07.2021| Mohammad Sajibul Bari|
|3.0| 11.07.2021| S.M. Atiqur Rahman|
|4.0| 11.07.2021| Radone Hossain|
|5.0| 12.07.2021| Md. Hasibul Hasan|




## Chapter 1


## Introduction

Nowadays many of the people of the world are suffering from Covid-19. Since independence Bangladesh achieved much progress in the basic needs domain, but this virus can extract major services from the basic needs system. So, for this reason, we have to make a new system where anyone can find his/her needs during this pandemic situation.



### 1.1 Purpose

In this pandemic situation, WHO declared us for staying at home. But, for continuing our regular life, people have to get out of the house to complete their basics needs. 
So that our vision is that people need not go out from home for completing their basic needs. People can complete their basic needs like Food, Treatment, and 
Accommodation in one platform.


### 1.2	Intended Audience

This Software Requirements document is intended for:
* Developers
* Project tester
* End users


### 1.3	Intended Use

### Developers:
Developers are responsible for the design and maintenance of software programs for any operating systems or applications, such as word processing or database management systems. Developers create software programs customized for a specific organization or software that is suitable for a wide variety of consumers or business users.


### Testers: 
Testing is a critical part of the development process. Test programs to ensure that they meet the requirements of the specification and that they are free of errors, known as bugs. Developers test the programs by entering data and trying out all program functions. They may also ask users to try test versions of programs to ensure that they are easy to use.



### Users:
At last users, they can use this application and give their valuable feedback to us.



### 1.4: Product scope:


This project is being undertaken in order for customers to receive decent service from this place at an affordable cost. Our project's major goal is to please our consumers while also reducing Covid-19 infection.

Benefits of this web application:

  1. Due to the difficulty for them to go to a local medical shop, online pharmacies provide a   convenient way to buy medicine for the elderly, physically disabled, and working professionals.
  2. It helps to save time by eliminating the need to travel to your local pharmacy and wait in line for medication.
  3. Because the medicine in an online pharmacy originates directly from the company, there is no need for a third party, the cost of medicine obtained from an E-pharmacy is less than that of a local medical shop.
  4. User can buy oxygen cylinder easily.
  5. User can get the medicine at any time in anywhere.
  6. The user will be safe from covid19 infection
  7. For online payment users security will be maintained.
  8. The product quality will be best.

Objective of our web application is to:

1. Give online medicine service during covid situation.
2. Give online medical equipment during covid situation.

Goals:

1. Our goal is to ensure that, no-one would risk his/her life during this situation.
2. we are providing online service so that user can take instant medicine & equipment without hesitation.


### 1.5	: Risk Definition


Our website has a risk. Market prices fluctuate, as we all know. As a result, maintaining a steady price for consumers will be extremely difficult for the administrator. Due to server issues, registration may fail at times. The delivery man may encounter difficulties due to the users' incorrect addresses.






## Chapter 2

## Overall Description

We are going to build a web based application that will provide very useful medical e-commerce services to the users who are basically buy medical equipment from this application. This project has some specific goals such as decreasing the suffering of common people and give them proper service. Here users can get all their basic needs services from our project. Users can search product, buy products which are their basic needs in this pandemic situation.

### 2.1 User Classes and Characteristics
This web based application helps people to buy medical equipment and medicine staying at home by ordering from this application. This application is user friendly so anyone can use this application for their needed.
In this application, there are four types of users. They are:
* Buyer
* Seller
* Admin
* Developer

 **Buyer**: Buyer has the full right to take any kind of decision. According to his decision admin and developer can update the system.

**Seller**: The seller also has the full right to take any kind of decision as a buyer. According to his decision, admin and developer can update the system.

**Admin**: Admin has full access to the system which means admin is able to manage any activity with regard to the system. The admin can change any information stored in the database system. He can add, delete, edit, and update any information. He is the highest privileged user who can access to the system.

**Developer**: Developer has the right to change or update any feature. He can also change the user interface and can introduce a new design for the system.
In our system, we have some wanted user. They are:
* User can be any sick people
* User can be a Pharmacy shop
* User can be a Medicine Company

### 2.2 User Needs

Any sick people will be using this application for their emergency situation. If they need medical equipment like oxygen tank, First Aid kit, Inhaler, Pulse oximeter and medicine they will find this services from using this software staying at home in this pandemic situation.

### 2.3 Operating Environment 

* Operating environment for the Online Medi-shop help service is as listed below:
* Operating system: Any kind of OS which supports browsing
* Database: MongoDB.
* Platform: JavaScript(NodeJS), Django Framework.

### 2.4 Constraints

* We have to develop the application in JavaScript(NodeJS) language.
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months


### 2.5 Assumptions

* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.




## Chapter 3

## Requirements

### 3.1 Functional Requirements

**1. as a user**

  **I want** to search a medicine shop at my nearest places. In this covid situation, we can’t get outside our home. So, in this emergency situation, whenever we need medicine we can search the nearest medicine shop. 

   Confirmation
* User has to answer some questions regarding Covid-19 medicine.
* he/she can order online medicine at home .

**2. as a user**

  **I can** search the medicine at any time. Whenever we need to search our desirable medicine we can do that.  

Confirmation
* User has to search medicine at any time.
* User should be able to search medicine generic name. 


**3. as a user**

  **I can** see the medicine price. Because when we buy a medicine we need to know the actual price of medicine. 


Confirmation
* User should be able to check medicine price.
 

**4. as a user**

  **I can** buy medicine at our nearest medicine shop through online without any hesitation. At the same time I don’t have to maintain any queue for medicine. I can buy medicine at my own house to maintain safety.

Confirmation
* User can see the nearest medicine shop.

**5. as a user**

  **I can** purchase medicine and pay my bill through online. Or if we don’t feel safe to online, we can select Cash on Delivery and get my desired medicine. 

Confirmation
* User should be able to get the payment procedure through online.
* User also able to pay the bill with cash on delivery. 

**6. as a user**

  **I want** to search similar medicine so that, I can get alternative medicine if prescribed one is not found.

Confirmation
* User should be able to check similar medicine of other company if the same medicine will  not found which is prescribed.

**7. as a multi-vendor**

Any medicine shopkeeper can use this platform to sell this medicine without any hesitation.
* Vendor can see their medicine list that shown the website.
* Vendor can see the buyer information.
* Vendor can see their dashboard to maintain his sell. 
* Vendor can create his own admin panel

Confirmation

* User have to put the medicine generic name to search for similar medicine brands.
* User can also search by medicine name.
* User can view the medicine indication.
* User can view the medicine price.

**8. as a user**

  **I can** create my own profile for future purchasing. And I can also update my profile as I wish.

Confirmation

* User can control his/her profile as their wish.


**9. as a vendor**

  **I can** see my order history.  

Confirmation
* Vendor can control their profile.
* Vendor can see his income and calculate.
* Vendor can check his expenditure. 






## 3.2 Non Functional Requirements

### Performance Requirements:

  * The system must not accumulate high numbers of users without any fault.
  * Response to any kind of interaction must take no longer than 3 seconds to appear on the   screen.

## Security Requirements:

  1. System will use secure database.
  2. Normal users can just read or write information but they can’t edit or modify existing
      information.

## Error Handling:

 * OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

## Safety Requirements:

*  System use must not cause any harm to human users.


# Appendices



# Appendix A


# Glossary


SRS: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.


[SLACK](https://app.slack.com/client/T027GTXR7LZ/C027GADGBM4)
