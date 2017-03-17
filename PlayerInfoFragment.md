# Class Description:

  This view is where the points of each player are displayed. This is also where you can see the player's turn. There is only one component used in this view, and that is an expandable list.

## Expandable List:
 ### Data format that it expects?
   It expects a Pair<List\<String\>, List\<ScoreBoard\>>. The List<String> is just a list of Players' names and the List<ScoreBoard> is a list of each Player's score board. 

### Where is the data coming from?
   From the PlayersInfoPresenter class specifically from the function getListInfo()