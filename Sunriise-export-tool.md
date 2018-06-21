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
$ /usr/lib/jvm/java-1.8.0/bin/java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar 
Usage: java com.hungle.sunriise.export.ExportToJSON in.mny [password] outDir
```

### Export no password
* File: sunset01.mny
* Password: N/A
* Output: sunset01-json
```
$ /usr/lib/jvm/java-1.8.0/bin/java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar sunset01.mny sunset01-json
0 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:444) - dbFile=sunset01.mny
2 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:445) - outDir=sunset01-json
7 [main] INFO  com.hungle.sunriise.io.MnyDb.openDb(MnyDb.java:394) - # Opening dbFile=/tmp/y/sunset01.mny, readOnly=true, encrypted=true
126 [main] INFO  com.hungle.sunriise.export.ExportToJSON.startExport(ExportToJSON.java:153) - > startExport, outDir=sunset01-json
398 [main] WARN  com.hungle.sunriise.util.BalanceUtil.getCashAccountValue(BalanceUtil.java:366) - getCashAccountValue - relatedToAccount is null. account=Investments to Watch
398 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Investments to Watch
435 [main] INFO  com.hungle.sunriise.util.StopWatch.logTiming(StopWatch.java:103) - TIMING - > endExport, outDir=sunset01-json (took 0 seconds) ms=305
435 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:454) - < DONE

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
$ /usr/lib/jvm/java-1.8.0/bin/java -jar sunriise-export-0.0.1-SNAPSHOT-exec.jar ./sunset-sample-pwd-6.mny '12@ab!' ./sunset-sample-pwd-6-json
0 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:444) - dbFile=./sunset-sample-pwd-6.mny
2 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:445) - outDir=./sunset-sample-pwd-6-json
6 [main] INFO  com.hungle.sunriise.io.MnyDb.openDb(MnyDb.java:394) - # Opening dbFile=/tmp/y/./sunset-sample-pwd-6.mny, readOnly=true, encrypted=true
128 [main] INFO  com.hungle.sunriise.export.ExportToJSON.startExport(ExportToJSON.java:153) - > startExport, outDir=./sunset-sample-pwd-6-json
577 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Investments
623 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Investments (Cash)
723 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Bond Account
735 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Bond Account (Cash)
800 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Bank Savings
861 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Escrow Account
958 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Charlie's 401(k)
971 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Charlie's 401(k) (Contributions)
1068 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Home Loan
1103 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Primary Residence
1161 [main] WARN  com.hungle.sunriise.util.BalanceUtil.getCashAccountValue(BalanceUtil.java:366) - getCashAccountValue - relatedToAccount is null. account=Investments to Watch
1162 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Investments to Watch
1211 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Bank Credit Card
1336 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Bank Checking
1420 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Woodgrove Platinum Card
1501 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Charlie & May’s Joint Investment
1508 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Charlie & May’s Joint Inv (Cash)
1547 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Previous card (No longer used)
1611 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=WoodGrove Finance Stock Options
1616 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=WoodGrove Finance Stock Options (Cash)
1695 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Commodities
1701 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=Commodities (Cash)
1776 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=ETF Brokerage Account
1780 [main] INFO  com.hungle.sunriise.export.ExportToJSON.visitAccount(ExportToJSON.java:272) - > accountName=ETF Brokerage Account (Cash)
1787 [main] INFO  com.hungle.sunriise.util.StopWatch.logTiming(StopWatch.java:103) - TIMING - > endExport, outDir=./sunset-sample-pwd-6-json (took 1 second) ms=1656
1788 [main] INFO  com.hungle.sunriise.export.ExportToJSON.main(ExportToJSON.java:454) - < DONE
```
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
