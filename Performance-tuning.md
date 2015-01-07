.DRAFT

_Actually, this page should rather link to the Rulesets pages, namely their configuration sections._

# Performance tweaks

### General

#### Ignore Files
You can select file regexes that you want to ignore during the report. They have to be listed in a text file with the name convention `*windup-ignore.txt`.
Windup looks for these files in multiple locations:
  * `~/.windup/ignore` folder
  * `$WINDUP_HOME/ignore` folder
  * the folder/file specified by the --userIgnorePath option

**Example use case:** Imagine you want to ignore the library "ant.jar" everytime you run windup regardless of where exactly is your windup placed locally, then you would simply put a file "ignore-ant-windup-ignore.txt" having a line "ant.jar" (or "ant.*") in the `~/.windup/ignore` folder (this folder is shared for all the local windup instances). In case you would restrict this to only ignore when runing the given windup installation, put it in the `$WINDUP_HOME/ignore`. Both of these locations are scanned automatically, so you don't need to do anything else.

_(Developers: see also `UserIgnorePathOption` and `GatherIgnoredFileNamesRuleProvider`.)_


### Java 

`--packages` - TODO: Link to Ruleset: Java

