* File: accounts.json
* Type: Array of about account objects
* Object:

	    {
	      "_id" : 2,
	      "name" : "Woodgrove Investments",
	      "safeName" : "Woodgrove_Investments"
	    }

* Example: <https://github.com/hleofxquotes/mnyjson/blob/master/json/sunsetSample/accounts.json>

### Fields

* _id: Account object id
* name: Account name
* safeName: A modified account name that is filesytem safe. We will use this safeName to create a directory that holds addtional account info.

### Notes

This object is mainly use to facilitate parsing navigation. [For the actual account object, see this link](acccount.json)