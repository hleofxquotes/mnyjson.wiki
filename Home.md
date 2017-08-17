# mnyjson - JSON format for Microsoft Money export

This project documents the [JSON](http://www.json.org/) format for the export tool of the Sunriise project.

My hope is to provide a JSON format rich enough so that data from Microsoft Money can be exported without 
being subjected to some of the limitation due to the Microsoft Money QIF export tool:
  * Each account must be exported individually.
  * Long name truncation.
  * Transfer transaction might not match up properly.
  * Split might not be handled correctly.
  * etc ...

To get an [overview of the exported directory see this link](Directories)

The export tool is available [at Sunriise-export-tool](Sunriise-export-tool). A sample output is [available here](https://github.com/hleofxquotes/mnyjson/wiki/Sample-JSON-files).

This work would not have been possible without the prior work by
  * [Jackcess](http://jackcess.sourceforge.net/)
  * [Jackcess Encrypt](http://jackcessencrypt.sourceforge.net/)