# CharlestonEVENTS Operation Contracts

## Operation Contract #1 - Purchasing Tickets
Operation: OPENS

Cross References: NONE

Preconditions: none			

Postconditions:  FIRST VIEW PRESENTS

Operation: LOGIN

Cross References: USE CASE NOT DEFINED

Preconditions: NONE 				

Postconditions: 
	
- A SalesLineItem instance was created (instance creation).

- The App  associated with the current user (association formed)

Operation:Searching
  
Cross References:  Use Cases: Browsing 

Preconditions: logged In	
		
Postconditions: 

Event  instance was created (instance creation)

Display certain amount of events (attribute modification).

Event  was associated with a Event Details, based on itemID match (association formed).

A Payment instance p was created (instance creation).

p.amountTendered became amount (attribute modification). – p was associated with the current user formed).

The current Sale was associated with the event organizer (association formed)


Operation:PURCHASING 

Cross References:  Use Cases: PURCHASING 

Preconditions: BROWSING EVENT	
		
Postconditions: 

A Payment instance p was created (instance creation).

p.amountTendered became amount (attribute modification). – p was associated with the current user formed).

The current Sale was associated with the event organizer (association formed)

