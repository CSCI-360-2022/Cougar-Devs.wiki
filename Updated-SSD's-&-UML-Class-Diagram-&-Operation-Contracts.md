
## UML Diagram

<img width="535" alt="Screen Shot 2022-10-20 at 4 41 51 PM" src="https://user-images.githubusercontent.com/112132451/197053864-4897ed64-c1f7-4a1b-b0d0-8c56444d5ba9.png">


## SSD's

<img width="459" alt="Screen Shot 2022-10-20 at 4 42 04 PM" src="https://user-images.githubusercontent.com/112132451/197053868-06969bf5-2976-4183-9fef-f8e3e47fdea5.png">




<img width="463" alt="Screen Shot 2022-10-20 at 4 42 11 PM" src="https://user-images.githubusercontent.com/112132451/197053872-b2ea0b9c-ad7f-44dc-8676-bcd4a082a914.png">



## Operation Contracts w/ Technical Analysis

	OPERATION CONTRACTS WITH TECHNICAL ANALYSIS
	**FOR BROWSING** 							
Operation: OPENS
Cross References: NONE
Preconditions: none			
Postconditions:  User has clicked on the application

Operation: SignUp
Cross References: NONE
 Preconditions: User Is not logged in			
Postconditions:  
SignUp instance “SU” has been created.
“SU” has been associated with SignUp.
User is matched with a string Username and Password

Operation: LOGIN
Cross References: USE CASE NOT DEFINED
Preconditions: NONE 				
Postconditions: 	
-A SalesLineItem instance was created (instance creation).
-The App associated with the current user (association formed)
-The App has the option to remember username and password for later use

Operation: Verifies()
Cross Reference: none
Precondition:  User tries to login
PostCondition: 
- Two Step Verification, “TSV” instance has been created for TwoStepVerification    operation.
- TSV.two step Verification has become the verification.
- System matches Username / Password to Phone # is system
- System receives phone number code confirmation from user

Operation:Searching  
Cross References:  Use Cases: Browsing 
Preconditions: logged In			
Postconditions: 
Event  instance was created (instance creation)
Display certain amount of events (attribute modification).
Event  was associated with a Event Details, based on itemID match (association formed).
- Payment instance p was created (instance creation).
- p.amountTendered became amount (attribute modification). 
– p was associated with the current user formed).
- The current Sale was associated with the event organizer (association formed)

**For Purchasing Tickets** 
Operation: open()
Cross reference: none
Preconditions: none
Postconditions: none

Operation: login()
Cross reference: Use case not defined
Preconditions: None
Postconditions: 
- Login Instance “LGI” has been created for login operation. 
- LGI has been associated with the User.
Operation: SpamCheck()
Cross Reference: none
Precondition: User has somany tickets in the basket
PostCondition: 
- Spam check, “SC” instance has been created for Spam Check operation.
- SC.spamCheck is associated with spamCheck operation.

Operation: Purchasing() 
Cross References:  Use Cases: PURCHASING 
Preconditions: BROWSING EVENT			
Postconditions: 
- A Payment instance p was created (instance creation).
- p.amountTendered became amount (attribute modification). – p was associated with the current user formed).
- The current Sale was associated with the event organizer (association formed)

Operation: receipt()
Cross-reference: Use case has not been defined
Preconditions: User purchased a ticket
Postconditions:
- A receipt instance “rcp” has been created
- Rcp has been associated with the User
- System sends an already generated email from admin to user using Email from purchase

Operation: retrieves()
Cross-reference: User case has not been created
Preconditions: User must be logged in
Postconditions: 
- An instance events has been created
- Events has been displayed in the app

Operation: updates()
Cross-reference: User case has not been defined
Preconditions: 
User must be logged in
Events needs to have modifications
Postconditions:
- An update instance “upd” has been created
- upd.TotalAmtTicketsLeft became Tickets amount
- Ticket counter is then subtracted from the total by number of tickets bought
- This number is shown when others are purchasing tickets to see how much is left

