# Software Design Document

# **Modern Cloud Based Academic Inventory System**
 
## Table of Contents

1. [Introduction](https://github.com/CS4560-4561/rfid/wiki/Software-Design-Document#1-introduction)

    - Purpose

    - Scope

    - Definitions

2. [Design Overview](https://github.com/CS4560-4561/rfid/wiki/Software-Design-Document#2-design-overview)
	
    - Description of Problem

    - Technologies Used

    - System Architecture  

    - System Operation  

3. [Diagrams of Software Features](https://github.com/CS4560-4561/rfid/wiki/Software-Design-Document#3-diagrams-of-software-features)

    - User Interface Diagrams and Wireframes

    - Storage Diagram

    - Camera Diagram

    - RFID Scanner Diagram

***  
***  
## Design

### 1. Introduction

#### Purpose 

The purpose of this document is to describe the implementation of the EECS Inventory Software described
in the Inventory Software Requirements Specification. This Software is designed to solve the problem of
performing equipment inventory for the EECS department at Russ College of Ohio University.

***
#### Scope
The EECS Inventory Software application will provide the EECS department with a modern cloud-based
inventory system. This system will involve placing RFID tags on inventoried items and using an RFID tag reader
to locate the items. The Software Application will connect to the RFID Tag Reader via Bluetooth and record
the time, date, serial number, and an image of the item and save this data in remote cloud storage. These
features will drastically improve on the current system. With the help of the RFID scanner, Application, and
Cloud database, the user will be able to efficiently locate items for inventorying and then update the items
location and information for the next time.  

***
#### Definitions

* Local: Local, as a location, refers to the cellular device itself, in this case, a Motorola Moto G (2nd Gen.)  
* Cloud: Cloud, as a location, refers to the internet, or more specifically, the internet-based storage service provider.  

*** 

### 2. Design Overview

#### Description of Problem

The Inventory Software should solve the inventory problem of the Ohio University Russ College of Engineering’s Department of Electrical Engineering and Computer Science. The department maintains a large inventory of equipment. By state law, the School is obliged to locate/demonstrate inventoried equipment when requested by state officials. Because of these legal responsibilities, the university maintains a list of inventoried equipment for each unit on campus and requires regular equipment audits.  

In particular, the university maintains two lists of items that have been tagged and inventoried, university owned equipment (green tagged) valued at over a fixed amount (e.g., $2500) and equipment owned by a sponsoring organization (red tagged) (e.g., the Federal Aviation Administration (FAA)) and located at Ohio University. The problem also includes the manual labor and time involved in this process, as well as the inefficiency of determining where an item is currently located.


***
#### Technologies Used

* Firebase  
We will be using Firebase as a cloud storage provider to store our database. It will use the built-in authentication provided by Firebase's backend services, SDKs, and UI libraries. 
* Java Language  
Java is the default programming language of Android.  
* Android Platform  
Android is a smartphone operating system developed by Google.  
* TSL 1128  
The TSL 1128 bluetooth UHF RFID reader was purchased by the EECS department for the purposes of this project. It is an RFID scanner and writer with a read range of 4 meters and an included SDK for Android.

_These technologies were chosen as the hardware already in possession and in use by the client made the choice clear and unambiguous. The mobile device to be used is an Android device and because of this the Android Software Development Kit was the obvious technology to use in such a case. In addition, the TSL 1128 bluetooth RFID reader was chosen by the client so any related technology (e.g. SDK) was integrated already in the technology stack decision._  
  
***
#### System Architecture
* User Interface - The windowed interface for viewing the EECS inventory. This provides option buttons to users to let them use the functions of the software.  
* Camera Usage - The inventory requires images and utilization of the device camera requires its own methods and integration.  
* RFID Scanning - The RFID Scanner receives data about the tagged item and transmits this via bluetooth to the application.   
* Cloud Data Storage - For the storage of the inventory database, we are going to use Firebase. Data is synced in realtime, and remains available when the app goes offline, as the Firebase Realtime Database is a cloud-hosted database, in which data is stored in JSON format.   

<p align="center"> <img src=images/mvp.jpg width="400"> </p>
<p align="center"> <i> System Architecture Diagram </i> </p>


***

#### System Operation

The product will exist on an Android-based device with Bluetooth v2.1 capabilities. This device will interface with a TSL 1128 Bluetooth UHF RFID Reader for RFID tag reading purposes, and also with the Internet through either WiFi or a mobile data connection. Then, a cloud storage platform will be used for storing the inventory database.

<p align="center"> <img src=images/SRS_diagram.png width="500"> </p>
<p align="center"> <i> Application Use Architecture Diagram </i> </p>


***  
  
  
### 3. Diagrams of Software Features

#### User Interface

- The UI will provide option buttons to users to let them use the functions of the software.   
- Booting functions after users press the button, like to log in/out, and finally show the information they need.  
- Let users log in/out, scan, check and update the item information, check history, and show the current location.
  
<p align="center"> <img src=images/ui.jpg width="500"> </p>
<p align="center"> <i> User Interface Class Diagram </i> </p>  

<p align="center"> - - - - </p>

<p align="center"> <img src=images/screenshots.jpg> </p>
<p align="center"> <i> User Interface Wireframes </i> </p>


****

  
#### Data Storage

- Database entries will be stored in the Firebase Realtime Database, with images or other files stored in the connected Firebase Storage.     
- Data previously stored will be updated when saved from the application. The user will provide the necessary entries in database if creating a new item or update the location and picture(if needed) if item already exists in database.

***


#### Camera

- The Camera Usage of the application is integral as this allows the data in the database to include images of the items to be found or added to the inventory.  

***

#### RFID Scanning

- The marquee feature of the product is to use the handheld scanner to read all RFID tags in a room. This is the highest priority.  
- The users connect scanner and the cellphone first. After starting the "scan" function on software, users can scan the tags on items, then, software will show the information of the items.  
* The cellphone OS and Bluetooth version must fit the requirements. If not, software will show warning about the unusable equipments.  
* All the users must log in initially with a Google sign-in authentication before using the software.

<p align="center"> <img src=images/RFID_diagram.jpg width="550"> </p>
<p align="center"> <i> RFID Bluetooth Scanner Class Diagram </i> </p>

***

### Use Cases and Diagram

<p align="center"> <img src=images/UseCaseDiagram.jpg width="450"> </p>
<p align="center"> <i> Registered User - Use Case Diagram </i> </p>

#### Use Case 1: View/Create Item from Scan  
* Description:  The User wishes to add an item to the database  
* Actors:  Registered User  
* Preconditions:  
	- RFID scanner is attached to system  
	- The user has a tagged item nearby  
* Main Flow:  
	- User decides to Scan the Area and taps the appropriate icon.  
	- The User uses the scanner to create a list of nearby items.  
	- The user chooses the desired tagged (but not logged) item and goes to the item view.  
* Alternate Flows:  The user cancels and returns to the previous screen  
* Exception Flows:  
	- If there are no tags in the scan (e.g. scanner was not properly aimed) then show an error message “No items found.”  
	- If an item is already in the database, then bring up the existing properties from the database (that is, the program should check if a scanned item is in the database)  
* Postconditions: User is at the item properties screen with a new item and an RFID tag.  

#### Use Case 2: Bulk Scan Items  
* Description:  The User wishes to scan many items and verify their location in the database  
* Actors: Registered User  
* Preconditions:  
	- RFID scanner is attached to system  
	- The user has a tagged item nearby  
* Main Flow:  
	- User decides to Scan the Area and taps the appropriate icon.  
	- The User uses the scanner to create a list of nearby items  
	- The user chooses “Update All” in the application.  
	- The application prompts the user for the current location.  
	- The application iterates through each item and updates the location and last seen date  
* Alternate Flows:  The user cancels from the list view and returns to the previous screen  
* Exception Flows:  If there are no tags in the scan (e.g. scanner was not properly aimed) then show an error message “No items found.”  
* Postconditions:  User is at the list view screen with all scanned items visible  

#### Use Case 3: Update/Create Item in Database    
* Description:  The User wishes to modify an existing item in the database  
* Actors:  Registered User  
* Preconditions:  The user is in the item properties view. The properties view may have blank fields (e.g. for new item creation) or filled or partially filled fields (for item editing). Both are considered an “update”  
* Main Flow:  
	- User modifies item properties using the phone touch screen and keyboard  
	- These properties include: Photograph, Date Seen, Date Purchased.  
	- User hits “ok” to save and “back” to exit  
	- If the item is not in the database, saving the item creates it.  
* Alternate Flows: If user hits “back” without saving, the program checks for changes and if necessary prompts them to save or cancel.  
* Exception Flows:  None  
* Postconditions:  The item as it exists in the database reflects the changes input by the user  

#### Use Case 4: Delete Item from Database  
* Description:  The User wishes to delete an existing item in the database through a scan.  
* Actors:  Registered User  
* Preconditions:  The user is in the item properties view. The properties view may have blank fields (e.g. for new item creation) or filled or partially filled fields (for item editing). Both are considered an “update”  
* Main Flow:  
	- User in the item view decides to press the “delete” button.  
	- The program asks for confirmation and then deletes the item permanently.  
* Alternate Flows:  If user hits “back” without saving, the program checks for changes and if necessary prompts them to save or cancel.  
* Exception Flows:  If the user is in the item view but the item is not in the database, the icon should be unavailable.  
* Postconditions:  The item shows as removed from inventory (still exists in the database).  

#### Use Case 5: Search for item in Database  
* Description:  The User wishes to find an item without scanning  
* Actors:  Registered User  
* Preconditions:  The database has some item entries  
* Main Flow:  
	- User decides to view the database itself and taps the appropriate button  
	- The user applies filters to find items that match criteria, e.g. “location” or “last seen” or “name”  
	- If no filters are applied then all items (batched) are pulled from the database and displayed on the screen.  
* Alternate Flows:  The user cancels filtering and returns to the previous screen  
* Exception Flows:  If there are no items in the database then show an error message “No items found.”  
* Postconditions:  The list of items pulled from the database are displayed on the screen  


***
***

<p align="center"> <img src=images/ReFrIeDlogoblock.jpg width="250"> </p>