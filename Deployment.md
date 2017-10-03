The IA Army specification is made up of one to many deployment cards.   This section will describe what the data that should be included in each section and which pieces are optional and required.

# Deployment

* **iaspecName** - The canonical name for the deployment card.  See the Canonical Names page for a list of valid names.  Use this name to cross reference data within your own meta data when importing this file.
* **faction** - One of imperial, mercenary, rebel, or neutral
* **elite** - Whether this deployment is elite or note, 0 for false, 1 for true.
* **type** - The type of deployment card it is, one of upgrade, attachment, deployment, or companion.
* **unique** - Whether is is a unique unit or not, 1 for true, 0 for false.
* **name** - Descriptive name, this is the Human Readable Name for the deployment.
* **subtitle** - the subtitle text for the card.
* **deploymentCost** - How much the card costs.
* **reenforcementCost** - The cost per unit to re-enforce.
* **unitsInGroup** - How many units make up this deployment.
* **restrictions** - The command card restrictions that apply to this figure.  One or more of the following:
  * vehicle
  * leader
  * create
  * heavy
  * trooper
* **health** - How much health a figure has.
* **speed** - Movement speed for the figure.
* **shapeshifterForm** - Optional field to indicate that this is a shape shifter and what forms it can take.
* **defaultShapeShifterform** - Optional field to indicate what is the default form the shape shifter is in.
* **defense** - An array that indicates the color of dice in the defense pool.
  * white
  * black
* Attack - Contains information on the attack pool.
  * **type**
    * melee
    * range
    * none
  * dice - an array of attack dice colors that make up the attack pool.
    * red
    * green
    * blue
    * yellow
    * any
* abilities - Abilities contains an array of different abilities that enhance defense or attacks.  They can also describe movement abilities as well or keyword features.
  * ability - An ability is made up of one or more groups.  That contain the information on the ability.
     * group 
       * type - keyword desribing the type of ability.  Can contain any of massive, mobile, double surge,.  See sample data.
       * affect - The type of affect applied.  Example, blast.
       * affectAmount - The amount of the affect.   
