1. [Reading accounts.json](#reading-accountsjson)
1. [Transaction](#transaction)
1. [Traverse account directory](#traverse-account-directory)
1. [Securities report](#securities-report)

### Reading accounts.json

Read a list of accounts, sort, iterate and print the account name and internal id.

* Code: [accounts.py](https://github.com/hleofxquotes/mnyjson/blob/master/python/accounts.py)
* Sample input file: [accounts.json](https://raw.githubusercontent.com/hleofxquotes/mnyjson/master/json/sunsetSample/accounts.json)
* Sample output file: [accounts-out.txt](https://github.com/hleofxquotes/mnyjson/blob/master/python/countTransactions-out.txt)

### Transaction

Read transactions.json file from Woodgrove_Bank_Checking account, filter and print out only transaction with payee matching regex Gas

* Code: [transactions.py](https://github.com/hleofxquotes/mnyjson/blob/master/python/transactions.py)
* Sample input file: [accounts/Woodgrove_Bank_Checking/transactions.json](https://github.com/hleofxquotes/mnyjson/blob/master/json/sunsetSample/accounts/Woodgrove_Bank_Checking/transactions.json?raw=true)
* Sample output file: [transactions-out.txt](https://github.com/hleofxquotes/mnyjson/blob/master/python/transactions-out.txt)

### Traverse account directory

Read the top-level accounts.json file; iterate through each account directory and print out the transaction count

* Code: [countTransactions.py](https://github.com/hleofxquotes/mnyjson/blob/master/python/countTransactions.py)
* Sample input file: [accounts.json](https://raw.githubusercontent.com/hleofxquotes/mnyjson/master/json/sunsetSample/accounts.json)
* Sample output file: [countTransactions-out.txt](https://github.com/hleofxquotes/mnyjson/blob/master/python/countTransactions-out.txt)

### Securities report

Print out a report of securities
  * In use: security that has transactions
  * Not in use: security that has NO transaction

Files:
* Code: [securities.py](https://github.com/hleofxquotes/mnyjson/blob/master/python/securities.py)
* Sample input file: [accounts.json](https://raw.githubusercontent.com/hleofxquotes/mnyjson/master/json/sunsetSample/accounts.json)
* Sample output file: [securities-out.txt](https://github.com/hleofxquotes/mnyjson/blob/master/python/securities-out.txt)

### Investment transactions report

Print out a report of Investment transactions
  * For each investment account, print list of transactions

Files:
* Code: [investmentTransactions.py](https://github.com/hleofxquotes/mnyjson/blob/master/python/investmentTransactions.py)
* Sample input file: [accounts.json](https://raw.githubusercontent.com/hleofxquotes/mnyjson/master/json/sunsetSample/accounts.json)
* Sample output file: [investmentTransactions-out.txt](https://github.com/hleofxquotes/mnyjson/blob/master/python/investmentTransactions-out.txt)
