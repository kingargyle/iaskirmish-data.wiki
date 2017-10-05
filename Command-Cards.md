This page describes the data fields for the command card deck of a skirmish army.

Very basic sample data can be found at the following link: http://jsoneditoronline.org/?id=40487554162b23e61428ae525d27b906

# Command Card

**commandCards** is the starting section within in the overall army node.  It consists of an array of one or more **card** objects.

* **card** - object describing the command card and who it affects.
  * iaspecName - the canonical name for the card
  * type - The type of card.  This indicates who can use the card.
    * any - any figure
    * brawler - only brawlers
    * leader - only leaders
    * force user - only force users
    * creature - creatures.
  * name - The name of the card.
  * cost - how many command points the card costs
  * limit - the number of this particular card you can have in your deck.
