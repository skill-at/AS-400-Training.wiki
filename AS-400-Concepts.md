![image](https://user-images.githubusercontent.com/112269988/187042131-00c6e3fc-f2db-482f-a0e9-e50e84061e62.png)

# Introduction to AS/400
***
* The Application system/400 was the result of the “Silver Lake project” at IBM’ - on 21st June 1988
* Renamed as I-series in 2000 and in 2008 System P or Power System 
* Was to replace the aging S/36 and S/38 systems. 
* The AS/400 is a mid-range application system from IBM which has a unique position in the market due to its strong features of security, availability and ease of operation.
* It is multi user and multi tasking system
* It is very secure system hence used for the industries which requires sensitive data to be stored and processed
* Any user can be limited to access/process only particular information on the system.

# System Architecture
***
* Fully integrated hardware and software components provided in the system.
* There are three categories of software on the AS/400: 

	* Application Software 
  	* Operating System Software 
  	* System Licensed Internal Code (SLIC) 
	
USER -- Application S/W -- OS S/W -- SLIC --- Hardware

### Application Software – 
* This is the top layer of software that performs user tasks and acts as the primary interface between the user and the AS/400. 
* This includes system-supplied functions like PDM (Program Development Manager), purchased software. 
* This software can also execute or call the OS programs.

### Operating System Software : 
* Manages the system resources. It includes common OS functions like copying and deleting files, which can be invoked by application programs through CL (Control Language) commands. 

### SLIC (System Licensed Internal Code): 
* The deepest layer of software, is an IBM-supplied set of programs that provide the database, security, communications, and other essential functions. Users never interact directly with the SLIC, and it cannot be tampered by programmers or system operators.
* This layer insulates the applications from changing hardware characteristics 

# Features of Mid-range Machines:
***
* These are generally medium sized computers and are between microcomputers and mainframe computers in terms of processing speed, storage capacity and * the number of users that can be supported at once.
* Microcomputers may not provide speed and storage capacity to the required extent. 
* The no. of users supported is also less. 
* Mainframes, inspite of having all the above facilities are very costly and require specialized personnel for their set-up and maintenance and also occupy a lot of space with special environmental conditions.

* The machine comes with an in-built operating system – OS/400 an Every AS/400 has DB2/400 as pre-installed.

# Industry uses 
***
* Manufacturing 
* Distribution 
* Retail 
* Entertainment 
* Construction 
* Banking 
* Pharmaceutical 
* Telecom 
* Medical 
* Automotive 
* Education

# OS/400:
***
* Controls all of your interactions with the AS/400 system.

> * From your work station, the OS/400 system allows you to: 
>   
> * Sign on and sign off 
> * Interact with the displays 
> * Use the online help information 
> * Enter control commands and procedures 
> * Respond to messages 
> * Manage files 
> * Run utilities and programs.

# Client Access Software:
***
* Enable communication between client and server.
* IBM Personal Communication 
* RENEX 
* MOCHA SOFT (TN5250)
* RUMBA/400 

# Utilities
***

* IBM has provided some utilities along with system that help developer while building application. 
* They are called as Application Development Tool Set (ADTS).

* > `SEU `– Source Entry Utility – used to code the programs, structure of database files etc. 
* > `DFU `– Data File Utility – used to make data entry directly in to the database files.
* > `SDA `– Screen Design Aid – used to create User Interface, i.e., the screens used in interactive programs.
* > `RLU `– Report Layout Utility – used to design the layouts of the reports that are going to be used in the programs.
* > `PDM `– Program Development Manager – an in-built utility for the user to navigate through various source physical files etc.

# ASP: Auxiliary Storage Pool
***

* The logical partition on AS/400 is called as Auxiliary Storage Pool (ASP). The ASP is like C drive D drive etc on Personal Computers except that the ASPs on AS/400 are numbered. 
* Within ASP are what are called as Libraries. 
