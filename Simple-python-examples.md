* [Reading accounts.json](#reading-accountsjson)
* [Transaction](#transaction)
* [Traverse account directory](#traverse-account-directory)

### Reading accounts.json

* Sample input file: [accounts.json](https://raw.githubusercontent.com/hleofxquotes/mnyjson/master/json/sunsetSample/accounts.json)

```
# Save this file as transactions.py
import json

accounts = json.loads(open('accounts.json').read())

print '---'
print 'Number of accounts: ', len(accounts)
print '---'

for account in accounts:
  print '  ', account['name'], ',', account['id']
```

Output
```
$ python accounts.py 
---
Number of accounts:  23
---
   Woodgrove Investments , 2
   Woodgrove Investments (Cash) , 3
   Woodgrove Bond Account , 66
   Woodgrove Bond Account (Cash) , 67
   Woodgrove Bank Savings , 68
   Escrow Account , 69
   Charlie's 401(k) , 16
   Charlie's 401(k) (Contributions) , 17
   Home Loan , 18
   Primary Residence , 19
   Investments to Watch , 26
   Woodgrove Bank Credit Card , 39
   Woodgrove Bank Checking , 42
   Woodgrove Platinum Card , 63
   Charlie & May’s Joint Investment , 72
   Charlie & May’s Joint Inv (Cash) , 73
   Previous card (No longer used) , 74
   WoodGrove Finance Stock Options , 75
   WoodGrove Finance Stock Options (Cash) , 76
   Commodities , 77
   Commodities (Cash) , 78
   ETF Brokerage Account , 79
   ETF Brokerage Account (Cash) , 80
```

### Transaction

* Sample input file: [accounts/Woodgrove_Bank_Checking/transactions.json](https://github.com/hleofxquotes/mnyjson/blob/master/json/sunsetSample/accounts/Woodgrove_Bank_Checking/transactions.json?raw=true)

```
# Save this file as transactions.py
# Print transaction in accounts/Woodgrove_Bank_Checking/transactions.json
# with Payee has substring Gas

import json
import re

transactions = json.loads(open('accounts/Woodgrove_Bank_Checking/transactions.json').read())

print '---'
print 'Number of transactions: ', len(transactions)
print '---'

for transaction in transactions:
  payee = transaction['payee']
  matchObj = re.search( r'Gas', str(payee), re.M|re.I)
  if matchObj:
    date = transaction['date']
    amount = transaction['amount']
    print '  ', date, '\t', payee['name'], '\t', amount
```
Output
```
$ python transactions.py 
---
Number of transactions:  1716
---
   2003-07-01T07:00:00.000+0000 	The Gas Company 	-40.0
   2003-08-01T07:00:00.000+0000 	The Gas Company 	-40.0
   2003-09-01T07:00:00.000+0000 	The Gas Company 	-40.0
...
   2011-02-01T08:00:00.000+0000 	The Gas Company 	-45.0
   2011-03-01T08:00:00.000+0000 	The Gas Company 	-45.0
   2011-04-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-05-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-06-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-07-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-08-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-09-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-10-01T07:00:00.000+0000 	The Gas Company 	-45.0
   2011-11-01T07:00:00.000+0000 	The Gas Company 	-45.0
```

### Traverse account directory
```
# Example on how to read the top-level accounts.json
# Then traverse each account directory to get 
#  * Number of transaction
#  * Account Type
#  * Current balance

import json
import re
import os

accounts = json.loads(open('accounts.json').read())

print '---'
print 'Number of accounts: ', len(accounts)
print '---'

for account in accounts:
  safeName = account['safeName']
  fileName = os.path.join('accounts', safeName, 'account.json')
  details = json.loads(open(fileName).read())
  accountType = details['accountType'];
  currentBalance = details['currentBalance'];
  fileName = os.path.join('accounts', safeName, 'transactions.json')
  transactions = json.loads(open(fileName).read())
  print account['name'], '\t', accountType , '\t', len(transactions) , '\t', currentBalance
```
Output
```
$ python countTransactions.py 
---
Number of accounts:  23
---
Woodgrove Investments 	INVESTMENT 	44 	5755.42
Woodgrove Investments (Cash) 	BANKING 	44 	-1594.62
Woodgrove Bond Account 	INVESTMENT 	14 	4244.65
Woodgrove Bond Account (Cash) 	BANKING 	14 	-57916.2
Woodgrove Bank Savings 	BANKING 	176 	22946.3
Escrow Account 	ASSET 	114 	28100.0
Charlie's 401(k) 	INVESTMENT 	5 	38223.9
Charlie's 401(k) (Contributions) 	BANKING 	205 	13192.68
Home Loan 	LOAN 	240 	-149122.08
Primary Residence 	ASSET 	0 	355000.0
Investments to Watch 	INVESTMENT 	9 	3996.56
Woodgrove Bank Credit Card 	CREDIT_CARD 	270 	19305.74
Woodgrove Bank Checking 	BANKING 	1716 	22871.06
Woodgrove Platinum Card 	CREDIT_CARD 	0 	-836.0
Charlie & May’s Joint Investment 	INVESTMENT 	11 	19974.0
Charlie & May’s Joint Inv (Cash) 	BANKING 	6 	-10004.15
Previous card (No longer used) 	CREDIT_CARD 	0 	-984.25
WoodGrove Finance Stock Options 	INVESTMENT 	12 	0.0
WoodGrove Finance Stock Options (Cash) 	BANKING 	0 	0.0
Commodities 	INVESTMENT 	2 	9000.0
Commodities (Cash) 	BANKING 	3 	255.0
ETF Brokerage Account 	INVESTMENT 	6 	3350.0
ETF Brokerage Account (Cash) 	BANKING 	7 	2310.0
```