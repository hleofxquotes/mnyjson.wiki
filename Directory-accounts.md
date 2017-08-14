# Directory accounts

Sample directory account: 
* Checking: [Woodgrove_Bank_Checking](https://github.com/hleofxquotes/mnyjson/tree/master/json/sunsetSample/accounts/Woodgrove_Bank_Checking)
* Credit Card: [Woodgrove_Bank_Credit_Card](https://github.com/hleofxquotes/mnyjson/tree/master/json/sunsetSample/accounts/Woodgrove_Bank_Credit_Card)
* Investment: [Woodgrove_Investments](https://github.com/hleofxquotes/mnyjson/tree/master/json/sunsetSample/accounts/Woodgrove_Investments)
* and [more](https://github.com/hleofxquotes/mnyjson/tree/master/json/sunsetSample/accounts)

***


* account.json: info about the account. [More about account object](account.json)

		{
		  "_id" : 42,
		  "accountType" : "BANKING",
		  "closed" : false,
		  "creditCardAmountLimit" : null,
		  "currency" : {
		    "_id" : 45,
		    "code" : "USD"
		  },
		  "currentBalance" : 22871.06,
		  "filteredTransactions" : {
		    "count" : 22
		  },
		  "investmentSubType" : "NOT_APPLICABLE",
		  "name" : "Woodgrove Bank Checking",
		  "relatedToAccount" : null,
		  "retirement" : false,
		  "securityHoldings" : null,
		  "startingBalance" : -76000.00,
		  "transactions" : {
		    "count" : 1716
		  }
		}

* filteredTransactions.json: list 'filtered' transactions

		{
		  "_id" : 4914,
		  "account" : {
		    "_id" : 42,
		    "name" : "Woodgrove Bank Checking"
		  },
		  "amount" : -1928.11,
		  "category" : {
		    "_id" : null,
		    "fullName" : null,
		    "name" : null
		  },
		  "classification1" : {
		    "_id" : -1,
		    "name" : null
		  },
		  "cleared" : false,
		  "clearedState" : 0,
		  "date" : "2008-04-30T07:00:00.000+0000",
		  "fiTransactionId" : null,
		  "frequency" : {
		    "label" : "Monthly",
		    "recurring" : true,
		    "type" : 3
		  },
		  "investment" : false,
		  "investmentInfo" : {
		    "activity" : {
		      "label" : "ACTIVITY_UNKNOWN",
		      "type" : -1
		    },
		    "security" : null,
		    "transaction" : null
		  },
		  "memo" : null,
		  "number" : null,
		  "payee" : {
		    "_id" : 1,
		    "name" : "Mortgage Co"
		  },
		  "reconciled" : false,
		  "recurring" : true,
		  "splits" : null,
		  "state" : "UNRECONCILED",
		  "statusFlag" : 2097184,
		  "transactionInfo" : {
		    "binaryString" : "1000000000000000100000",
		    "flag" : 2097184,
		    "investment" : false,
		    "splitChild" : false,
		    "splitParent" : true,
		    "transfer" : false,
		    "transferTo" : false,
		    "void" : false
		  },
		  "transfer" : false,
		  "unaccepted" : false,
		  "void" : true,
		  "xferInfo" : {
		    "xferAccountId" : null,
		    "xferTransactionId" : null
		  }
		}

* transactions.json: list of transactions

		{
		  "_id" : 2300,
		  "account" : {
		    "_id" : 42,
		    "name" : "Woodgrove Bank Checking"
		  },
		  "amount" : 1039.98,
		  "category" : {
		    "_id" : 149,
		    "fullName" : "INCOME:Wages & Salary",
		    "name" : "Wages & Salary"
		  },
		  "classification1" : {
		    "_id" : -1,
		    "name" : null
		  },
		  "cleared" : false,
		  "clearedState" : 2,
		  "date" : "2002-01-02T08:00:00.000+0000",
		  "fiTransactionId" : null,
		  "frequency" : {
		    "label" : "Non-recurring",
		    "recurring" : false,
		    "type" : -1
		  },
		  "investment" : false,
		  "investmentInfo" : {
		    "activity" : {
		      "label" : "ACTIVITY_UNKNOWN",
		      "type" : -1
		    },
		    "security" : null,
		    "transaction" : null
		  },
		  "memo" : null,
		  "number" : null,
		  "payee" : {
		    "_id" : 19,
		    "name" : "AUTOMATIC DEPOSIT -- PAYROLL"
		  },
		  "reconciled" : true,
		  "recurring" : false,
		  "splits" : null,
		  "state" : "UNRECONCILED",
		  "statusFlag" : 0,
		  "transactionInfo" : {
		    "binaryString" : "0000000000000000",
		    "flag" : 0,
		    "investment" : false,
		    "splitChild" : false,
		    "splitParent" : false,
		    "transfer" : false,
		    "transferTo" : false,
		    "void" : false
		  },
		  "transfer" : false,
		  "unaccepted" : false,
		  "void" : false,
		  "xferInfo" : {
		    "xferAccountId" : null,
		    "xferTransactionId" : null
		  }
		}


