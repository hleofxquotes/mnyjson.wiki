# Directory structure

Directory structure

```
accounts.json
accounts/
categories.json
currencies.json
payees.json
securities.json
```


### File accounts.json
Has a list of of all the accounts in directory accounts/

Sample account object in this file

	{
	  "_id" : 2,
	  "name" : "Woodgrove Investments",
	  "safeName" : "Woodgrove_Investments"
	}
	
For more information see: [about account object](About-Account)

### Directory accounts/
```
...
Charlie___May_s_Joint_Inv__Cash_
Charlie___May_s_Joint_Investment
Charlie_s_401_k_
Charlie_s_401_k___Contributions_
...
```

Each account has its own directory that has addtional JSON files about that account. For example for account Woodgrove\_Bank\_Checking

	account.json
	filteredTransactions.json
	transactions.json

For more information see: [about directory accounts/](Directory-accounts)

### File categories.json
List of categories.

	{
	  "_id" : 310,
	  "classificationId" : 0,
	  "level" : 1,
	  "name" : "Xfer from Deleted Account",
	  "parentId" : 130
	}

### File currencies.json
List of currencies.

	{
	  "_id" : 1,
	  "isoCode" : "ARS",
	  "name" : "Argentine peso"
	}

### File payees.json
List of payees.

	{
	  "_id" : 1,
	  "name" : "Mortgage Co",
	  "parent" : null
	}

### File securities.json
List of securities.

	{
	  "_id" : 18,
	  "name" : "Dow Jones Industrial Average",
	  "symbol" : "$INDU"
	}

