Sample JSON format for specifying an inter change able format for Imperial Assault Skirmish Armies.
The idea is based on the XWIng XWS Specification which allows various tools and list builders to
exchange data.   This is a work in progress and is open for input on the data structure and format.

An interactive online version of the sample data can be found here:
 http://jsoneditoronline.org/?id=40487554162b23e61428ae525d27b906

A complete sample, with only the required fields is here.  Note that this is the bar minium necessary for interoperability, stats such as health, deployment cost, etc, are up to the importer to populate on their own end.  You can use the deployments.json and commandcards.json for this information, or your own backend data store.

Sample Army:
http://jsoneditoronline.org/?id=7ef325ff64f5205db68c39e15a4ac9ef


<pre>
{
  "iaspecversion": "0.5.0",
  "army": {
    "name": "Test Army",
    "deployments": [
      {
        "deployment": {
          "iaspecName": "generalweiss",
          "faction": "imperial | mercenary | rebel | any",
          "elite": 0,
          "type": "upgrade | attachment | deployment | companion",
          "unique": 1,
          "name": "General Weiss",
          "subtitle": "Bad Ass Mother!",
          "deploymentCost": 18,
          "reenforcementCost": 0,
          "unitsInGroup": 1,
          "restrictions": [
            "vehicle",
            "leader",
            "creature",
            "heavy"
          ],
          "health": 15,
          "speed": 15,
          "shapeshifterForm": "valid shap shifter forms",
          "defaultShapeShifterForm": "normal | .. ",
          "defense": [
            "white",
            "black"
          ],
          "attack": {
            "type": "melee | range | none",
            "dice": [
              "red",
              "green",
              "blue",
              "yellow",
              "any"
            ]
          },
          "abilities": [
            {
              "ability": {
                "group": {
                  "type": "massive"
                }
              }
            },
            {
              "ability": {
                "group": [
                  {
                    "type": "double surge",
                    "affect": "blast",
                    "affectAmount": 3
                  }
                ]
              }
            },
            {
              "ability": {
                "group": [
                  {
                    "type": "surge",
                    "affect": "blast",
                    "affectAmount": 3
                  }
                ]
              }
            },
            {
              "ability": {
                "group": [
                  {
                    "type": "surge",
                    "affect": "blast",
                    "affectAmount": 3
                  },
                  {
                    "type": "power",
                    "affect": "damage",
                    "affectAmount": 1
                  }
                ]
              }
            }
          ]
        }
      }
    ]
  },
  "commandCards": [
    {
      "card": {
        "faction": "any",
        "iaspecName": "canonicalname",
        "name": "name",
        "cost": 3,
        "limit": 2
      }
    }
  ]
}
</pre>