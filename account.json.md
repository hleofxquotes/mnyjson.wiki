# account.json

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
	
* _id: account object id
* name: account name
* accountType:

	    public static EnumAccountType toAccountType(int mnyType) {
	        switch (mnyType) {
	        case 0:
	            return BANKING;
	        case 1:
	            return CREDIT_CARD;
	        case 2:
	            return CASH;
	        case 3:
	            return ASSET;
	        case 4:
	            return LIABILITY;
	        case 5:
	            return INVESTMENT;
	        case 6:
	            return LOAN;
	        default:
	            LOGGER.warn("Invalid mnyType=" + mnyType);
	            return UNKNOWN;
	        }
	    }
* closed: true, false
* creditCardAmountLimit: if credit, card amount limit
* currency:

	    "currency" : {
	      "_id" : 45,
	      "code" : "USD"
	    }
* currentBalance: current balance
* investmentSubType:

	    public static EnumInvestmentSubType toInvestmentSubType(int mnyType) {
	        switch (mnyType) {
	        case -1:
	            return NOT_APPLICABLE;
	        case 0:
	            return _403b;
	        case 1:
	            return _401k;
	        case 2:
	            return IRA;
	        case 3:
	            return KEOGH;
	        case 11:
	            return RETIREMENT;
	        default:
	            if (LOGGER.isDebugEnabled()) {
	                LOGGER.warn("Invalid mnyType=" + mnyType);
	            }
	            return UNKNOWN;
	        }
	    }
* relatedToAccount:
* retirement:
* securityHoldings:
* startingBalance:
* filteredTransactions:
* transactions:

	
	