# CharlestonEvents Java Class Implementation

## Tickets - Least Coupled Java Class

public class Tickets {

    private int price;
    private boolean owned;

    // Setters //
    private void setPrice(int price) {
        this.price = price;
    }

    private void setOwnership(boolean owned) {
        this.owned = owned;
    }

    // Getters //

    public int getPrice() {
        return this.price;
    }

    private in getOwnership(){
        return this.ownership;
    }
}


## Users

public class Users<string> {
    public static <string> void main(String args) {
        System.out.print("This is the User Class!");
    }
    
    private string password;
    private string userID;

    private void search() {
        System.out.print("Search Method: ");
    }


    // Getters //
    private void setsserID(string uID) {
        this.userID = uID;
    }
    
    private string getuserID() { 
        return this.userID;
    }

    // Setters //
    
    private void setPassword(string pass) {
        this.password = pass;

    }
    private string getPassword() { 
        return this.password;
    }
   
}


## Events

```
public class Events {
   private int numTickets;
   private int price;
  
  public void setNumTickets(int ticketsNumber){ //set number of tickets available
       this.numTickets = ticketsNumber;
   }
 
   public void setPrice(int amount){ //set price of tickets available
       this.price = amount;
   }
 
   public int getPrice(){ //get the price of the ticket
       return this.price;
   }
 
   public int getNumTickets(){ //get the number of tickets available
       return this.numTickets;
   }
}
```


## Basket

public class Basket {
  
   private int numberOfTickets;
   private int numCard;
 
   public static int accountTotal() {
       System.out.print("calculates Total: ");
       return -1; //temporary
   }
 
   private void payment(){
       System.out.print("receive payment: ");
       //receive payment
   }
 
   // Getters //
   public void setNumOfTickets(int nt ) {
       this.numberOfTickets = nt;
   }
 
     private void setnumCard(int nc ) {
       this.nc = nc;
   }
 
   // Setters //
  
   private int getNumOfTickets(int numberOfTickets) {
      return this.numberOfTickets = numCard;
 
   }
   private int gettnumCard(int numCard) {
       return this.numCard = numCard;
   }
 
 
   public static <string> void main(String args) {
       //object
       //create objects form other calsses
       MusUser Misuser = new MusUser();
       //object from Abuser class
       AbUser Abuser = new AbUser();
       //object from Tickets class
       Tickets Tickets = new Tickets();
       //object from Users class
       Users Users = new Users();
 
 
 
       System.out.print("This is the Basket Class!");
   }
}

