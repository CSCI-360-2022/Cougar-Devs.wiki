# CharlestonEvents Supplementary Specs:

## Revision History:

Version:		Date:		Description: 			Author:
Inception Draft	      Sept 15, 2022	First Draft			Anil Chandler

## Introduction
This document is the repository of CharlestonEvents requirements which are not shown in use cases

## Functionality
	### General Use
Program should allow users to log in as well as browse shows, enter card information.
	### Logging
Program should be able to accurately log discrepancies found and report them to make the software maintenance process efficient.
	### Security
Program should be able to securely transfer sensitive data across servers. This includes data for important documents such as photo ID’s, passports, credit card and debit card numbers.


## Usability

### Human Factors
Customers will be able to see 
*Text should be easily visible from 1 meter
*Avoidance of colors which can be associated with color blindness

In a system which uses POS to transact tickets, it is important that the transaction is done quickly and efficiently.

## Reliability

### Recoverability
If there is an external issue with the system. There should be a safety net to complete the transaction from the local unit. In order to finalize a solution for this, we will do more planning here.

### Performance
The users should be able to use the application without much delay while buying tickets. A recommended time frame for the average user to use the application is around 5 minutes. This is from the moment the application is opened to the purchasing and closing of the app is completed.

## Supportability

### Configurability
This application will have a fairly standard look for the user interface. However, if there is extra time for this project; a light/dark mode will be implemented for the user to configure to their liking.

### Implementation Constraints
CharlestonEvents will be using React Native. By doing so, it should implement ease of development and make the generation of the final product feasible.

### Free Open Source Components
We will be using a majority of React Native libraries done on our own side of the project.
There might be some instances in which we need to check on certain aspects of implementation:
Database framework and construction

## Interfaces

### Noteworthy Hardware and Interfaces
Touch Screen Monitor

### Software Interfaces
Credit/Debit Card Verification
Receipt Confirmations
Signature Verification

### Application-Specific Domain (Business) Rules
These rules will be followed by pricing of events through the College of Charleston with the sourcing coming from their websites. This means that the same pricing rules apply.

### Legal Issues

If there are open sourced components being used, the creators of those ideas must not be restricted as copyright. The development of this software must follow all rules associated with this.
All tax rules must, by law, be applied during sales. These are usually stable and rarely change.

##Information in Domains of Interest

### Pricing
Products have an original price updated by the College of Charleston. Any changes to prices will be immediately reflected in the ticket price on the software. This includes markdowns and increases alike.

### Credit and Debit Payment Handling
The buyer must be responsible for having sufficient funds in these accounts when purchasing tickets. It is the job of the seller to track receiving funds from buyers on a day to day basis to confirm accuracies and discrepancies.

### Sales Tax
Sales tax calculations are able to change at the approval of governmental influence. Having a third-party application to calculate the sales tax might be more beneficial in the long run as these changes would be able to be caught faster and more accurately. Some items may be considered tax exempt depending on a certain buyer or certain recipient. 
