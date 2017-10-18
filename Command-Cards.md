This page describes the data fields for the command card deck of a skirmish army.

Very basic sample data can be found at the following link: http://jsoneditoronline.org/?id=40487554162b23e61428ae525d27b906

# Command Card

**commandCards** is the starting section within in the overall army node.  It consists of an array of one or more **card** objects.

* **card** - object describing the command card and who it affects.
  * iaspecName - the canonical name for the card - **required**.
  * restrictions - The limitations of the card.  This indicates who can use the card.  This is an array.
    * any - any figure
    * brawler - only brawlers
    * leader - only leaders
    * force user - only force users
    * creature - creatures.
  * faction - indicates which faction, any, rebel, mercenary, imperial. **required**
  * deployment  - iaspecname for a particular deployment card that this can be used with. i.e darthvader
  * imageurl - url to the image for the card. 
  * name - The name of the card. - **required**
  * cost - how many command points the card costs - **required**
  * limit - the number of this particular card you can have in your deck.
