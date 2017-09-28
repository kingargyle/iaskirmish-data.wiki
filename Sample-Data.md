Sample JSON format for specifying an inter change able format for Imperial Assault Skirmish Armies.
The idea is based on the XWIng XWS Specification which allows various tools and list builders to
exchange data.   This is a work in progress and is open for input on the data structure and format.

    {
      "deployments" :  {
	    "deployment" : {
	    	"iaspecName": "generalweiss"
		"faction" : "imperial | mercenary | rebel | neutral",
		"type" : "upgrade | attachment | deployment",
		"unique" : 1,
		"name" : "General Weiss",
		"subtitle" 
		"deploymentCost" : 18,
		"reenforcementCost" : 0,
		"restrictions" : [ "vehichle", "leader", "creature", "heavy"],
		"health" : 15,
		"speed" : 15,
		"defense" : ["white", "black"],
		"attack" : {
			"type" : "melee | range",
			"dice" " ["red" , "green", "blue", "yellow", "any"],
		},
		"abilities" : {
			"ability" : {
				"type" : "massive"
			},
			"ability" : {
				"type" : "double surge"
				"affect" : "blast",
				"affectAmount": 3,
			},
			"ability" : {
				"type" : "surge"
				"affect" : "pierce",
				"affectAmount": 2,
			},
			"ability" : {
				"type" : "surge"
				"affect" : "pierce",
				"affectAmount": 2,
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
		"limit" : 2,
	    }
       }
    }
