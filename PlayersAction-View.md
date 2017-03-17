# Class description:
This view is where the player goes to choose his/her starting destination cards. This is also where the player can draw a Train card when it is his turn. 

## There are 3 major components in the view:

### 1- Sliding Destination Cards
   - The set of destination cards that the player has.
### 2- Sliding Train Cards 
   - This is the set of 5 train cards that are presented to the player each turn.
### 3- Random Card
   -The random card is the deck of train cards that are facing down. When clicking the random card you draw a     train from the top of the deck

## Format of the data expected by the 3 major components in the view:

### 1- Sliding Destination Cards
   - Where does the view gets its data? 
        From the PlayerActionPresenter specifically in the function getDestinationCards();
   - What data format is the view expecting as input?
        This view is expecting data in the form of an: ArrayList<destCard>

### 2- Sliding Train Cards 
   - Where does the view gets its data? 
        From the PlayerActionPresenter specifically in the function getTrainCards();
   - What data format is the view expecting as input?
        This view is expecting data in the form of an: ArrayList<trainCard>

### 3- Random Card
   -This view doesn't require any data to be initialize.
   
