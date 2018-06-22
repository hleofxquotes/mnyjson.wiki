### Download
* File: [sunriise-export-0.0.1-SNAPSHOT-exec.zip](https://github.com/hung-le/sunriise2-misc/blob/master/out/sunriise-export-0.0.1-SNAPSHOT-exec.zip?raw=true)
* Unzip to get file sunriise-export-0.0.1-SNAPSHOT-exec.jar

### Prerequisite
* [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* If you are not using JDK 1.8 (or above), you will see error like this
```
$ java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar 
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/hungle/sunriise/export/ExportToJSON : Unsupported major.minor version 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:803)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
...
```

### Usage
```
$ java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar export.json
Usage: java com.hungle.sunriise.export.ExportToJSONCmd in.mny [password] outDir|mongoClientURI
```


### Export no password
* File: sunset01.mny
* Password: N/A
* Output: sunset01-json
```
Hung-Les-MBP:local hungle$ java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar export.json sunset01.mny sunset01-json
0 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:52) - dbFile=sunset01.mny
4 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:53) - outDir=sunset01-json
7 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.initThreadPool(AbstractExportToJSON.java:228) - ThreadPool is NOT enable.
11 [main] INFO  com.hungle.sunriise.io.MnyDb.openDb(MnyDb.java:405) - # Opening dbFile=/Users/hungle/git/mnyjson/local/sunset01.mny, readOnly=true, encrypted=true
185 [main] INFO  com.hungle.sunriise.export.ExportToJSON.startExportToDir(ExportToJSON.java:126) - > startExport, outDir=sunset01-json
577 [main] WARN  com.hungle.sunriise.util.BalanceUtil.getCashAccountValue(BalanceUtil.java:367) - getCashAccountValue - relatedToAccount is null. account=Investments to Watch
578 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 1/1 accountName=Investments to Watch
624 [main] INFO  com.hungle.sunriise.util.StopWatch.logTiming(StopWatch.java:103) - TIMING - (took 0 seconds) ms=434, > endExport, outDir=sunset01-json
624 [main] INFO  com.hungle.sunriise.io.MnyDb.close(MnyDb.java:212) - Closing dbFile=sunset01.mny
625 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:69) - < DONE
```
Export files are in directory sunset01-json
```
$ ls -1 sunset01-json
accounts
accounts.json
categories.json
currencies.json
payees.json
securities.json

```

### Export with password
* File: sunset-sample-pwd-6.mny
* Password: 12@ab!
* Output: sunset-sample-pwd-6-json
```
Hung-Les-MBP:local hungle$ java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar export.json ./sunset-sample-pwd-6.mny '12@ab!' ./sunset-sample-pwd-6-json
0 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:52) - dbFile=./sunset-sample-pwd-6.mny
2 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:53) - outDir=./sunset-sample-pwd-6-json
6 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.initThreadPool(AbstractExportToJSON.java:228) - ThreadPool is NOT enable.
10 [main] INFO  com.hungle.sunriise.io.MnyDb.openDb(MnyDb.java:405) - # Opening dbFile=/Users/hungle/git/mnyjson/local/./sunset-sample-pwd-6.mny, readOnly=true, encrypted=true
183 [main] INFO  com.hungle.sunriise.export.ExportToJSON.startExportToDir(ExportToJSON.java:126) - > startExport, outDir=./sunset-sample-pwd-6-json
773 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 1/23 accountName=Charlie & May’s Joint Inv (Cash)
850 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 2/23 accountName=Charlie & May’s Joint Investment
1030 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 3/23 accountName=Charlie's 401(k)
1052 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 4/23 accountName=Charlie's 401(k) (Contributions)
1210 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 5/23 accountName=Commodities
1225 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 6/23 accountName=Commodities (Cash)
1335 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 7/23 accountName=ETF Brokerage Account
1347 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 8/23 accountName=ETF Brokerage Account (Cash)
1410 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 9/23 accountName=Escrow Account
1556 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 10/23 accountName=Home Loan
1649 [main] WARN  com.hungle.sunriise.util.BalanceUtil.getCashAccountValue(BalanceUtil.java:367) - getCashAccountValue - relatedToAccount is null. account=Investments to Watch
1650 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 11/23 accountName=Investments to Watch
1717 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 12/23 accountName=Previous card (No longer used)
1721 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 13/23 accountName=Primary Residence
1859 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 14/23 accountName=WoodGrove Finance Stock Options
1867 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 15/23 accountName=WoodGrove Finance Stock Options (Cash)
2043 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 16/23 accountName=Woodgrove Bank Checking
2217 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 17/23 accountName=Woodgrove Bank Credit Card
2279 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 18/23 accountName=Woodgrove Bank Savings
2396 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 19/23 accountName=Woodgrove Bond Account
2405 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 20/23 accountName=Woodgrove Bond Account (Cash)
2520 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 21/23 accountName=Woodgrove Investments
2528 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 22/23 accountName=Woodgrove Investments (Cash)
2573 [main] INFO  com.hungle.sunriise.export.AbstractExportToJSON.visitAccount(AbstractExportToJSON.java:356) - > 23/23 accountName=Woodgrove Platinum Card
2580 [main] INFO  com.hungle.sunriise.util.StopWatch.logTiming(StopWatch.java:103) - TIMING - (took 2 seconds) ms=2393, > endExport, outDir=./sunset-sample-pwd-6-json
2580 [main] INFO  com.hungle.sunriise.io.MnyDb.close(MnyDb.java:212) - Closing dbFile=./sunset-sample-pwd-6.mny
2581 [main] INFO  com.hungle.sunriise.export.ExportToJSONDirCmd.export(ExportToJSONDirCmd.java:69) - < DONE```
Export files are in directory sunset-sample-pwd-6-json
```
$ ls -1 sunset-sample-pwd-6-json/
accounts
accounts.json
categories.json
currencies.json
payees.json
securities.json
```
### Parsing large file

Some number for parsing a large *.mny file
  * *.mny file size: 100M
  * Took 4m to export
  * Size of output JSON files: 142M
