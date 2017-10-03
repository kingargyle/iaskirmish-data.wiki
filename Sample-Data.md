Sample JSON format for specifying an inter change able format for Imperial Assault Skirmish Armies.
The idea is based on the XWIng XWS Specification which allows various tools and list builders to
exchange data.   This is a work in progress and is open for input on the data structure and format.

    {
      "army" :  {
            "name" : "Test Army",
	    "deployment" : {
	    	"iaspecName": "generalweiss"
		"faction" : "imperial | mercenary | rebel | neutral",
                "elite" : 0,                
		"type" : "upgrade | attachment | deployment | companion",
		"unique" : 1,
		"name" : "General Weiss",
		"subtitle": "Bad Ass Mother!", 
		"deploymentCost" : 18,
		"reenforcementCost" : 0,
                "unitsInGroup" : 1,
		"restrictions" : [ "vehichle", "leader", "creature", "heavy"],
		"health" : 15,
		"speed" : 15,
                "shapeshifterForm" : "valid shap shifter forms",
                "defaultShapeShifterForm": "normal | .. ",
		"defense" : ["white", "black"],
		"attack" : {
			"type" : "melee | range | none",
			"dice" " ["red" , "green", "blue", "yellow", "any"],
		},
		"abilities" : {
			"ability" : {
                                "group" : {
				   "type" : "massive"
                                 },
			},
			"ability" : {
                                "group" : {
 				    "type" : "double surge"
				    "affect" : "blast",
				    "affectAmount": 3,
                                },
			},
			"ability" : {
                                "group" : {
 				   "type" : "surge"
				   "affect" : "pierce",
				   "affectAmount": 2,
                                },
			},
			"ability" : {
                                "group" : {
 				   "type" : "surge"
				   "affect" : "pierce",
				   "affectAmount": 2,
                                },
                                "group" : {
 				   "type" : "power"
				   "affect" : "damage",
				   "affectAmount": 1,
                                }
			}
		}
	} 
      },
      "commandCards" : {
	    "card" : {
		"type" : "any",
		"name" : "name",
		"cost" : 3,
		"limit" : 2,
	    }
 	    "card" : {
		"type" : "any",
		"name" : "name",
		"cost" : 3,
		"limit" : 2,
	    }
	    "card" : {
		"type" : "any",
		"name" : "name",
		"cost" : 3,
		"limit" : 1,
	    }
	    "card" : {
		"type" : "any",
		"name" : "name",
		"cost" : 3,
		"limit" : 2,
	    }
	    "card" : {
		"type" : "any",
		"name" : "name",
		"cost" : 3,
		"limit" : 2,
	    }
       }
    }
