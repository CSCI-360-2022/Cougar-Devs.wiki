# CharlestonEVENTS Operation Contracts

## Operation Contract #1 - Purchasing Tickets
Operation: opens()

Cross References: None

Preconditions: None			

Postconditions: First View Presents


Operation: login()

Cross References: Use Case: Not Defined

Preconditions: None 				

Postconditions: 
	
- A SalesLineItem instance was created (instance creation).

- The App associated with the current user (association formed)


Operation: searching()
  
Cross References:  Use Cases: Browsing 

Preconditions: logged In	
		
Postconditions: 

 - Event instance was created (instance creation)

 - Display certain amount of events (attribute modification).

 - Event was associated with a Event Details, based on itemID match (association formed).

 - A Payment instance p was created (instance creation).

 - p.amountTendered became amount (attribute modification). – p was associated with the current user formed).

 - The current Sale was associated with the event organizer (association formed)


Operation: purchasing()

Cross References:  Use Cases: Purchasing

Preconditions: User is browsing events
		
Postconditions: 

 - A Payment instance p was created (instance creation).

 - p.amountTendered became amount (attribute modification). – p was associated with the current user formed).

 - The current Sale was associated with the event organizer (association formed)


## Operation Contract #2 - Browsing Tickets

Operation: open()

Cross reference: none

Preconditions: none

Postconditions: none


Operation: login()

Cross reference: Use case not defined

Preconditions: The app has been opened

Postconditions: 

- Login Instance “LGI” has been created for login operation. 

- LGI has been associated with the User.


Operation: purchases()

Cross reference: Use case: Purchasing a ticket

Preconditions: User should be logged in

Postconditions:

- A payment instance “p” has been created

- p.TotalAmount became Total Amount 


Operation: retrieves()

Cross-reference: User case has not been created

Preconditions: User must be logged in

Postconditions: 

 - An instance events has been created

 - Events has been displayed in the app


Operation: updates()

Cross-reference: User case has not been defined

Preconditions: User must be logged in and Events needs to have modifications

Postconditions:

 - An update instance “upd” has been created

 - upd.TotalAmtTicketsLeft became Tickets amount

Operation: receipt()

Cross-reference: Use case has not been defined

Preconditions: User purchased a ticket

Postconditions:

 - A receipt instance “rcp” has been created

 - Rcp has been associated with the User


