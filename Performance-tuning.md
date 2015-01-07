.DRAFT

_Actually, this page should rather link to the Rulesets pages, namely their configuration sections._

# Performance tweaks

### General

#### Ignore Files
Windup may be configured to ignore files during scanning and report generation. Ignored files may be configured via a text file with the naming convention `*.windup-ignore.txt`.

Windup looks for these files in multiple locations:
  * `~/.windup/ignore/` folder
  * `$WINDUP_HOME/ignore/` folder
  * The folder/file specified by the `--userIgnorePath "/custom/ignore/folder/"` option

**Example use case:** Imagine you want to ignore the library "ant.jar". If you want to ignore this file globally (for example: every time you run windup regardless of where exactly is your windup installation is located), then you would simply create a file in the `~/.windup/ignore` folder (this folder is shared for all the local windup instances). The file would be named "ant.windup-ignore.txt", and should contain a single line: "ant.jar" (or "ant.*"). To ignore for only a single windup installation located in `$WINDUP_HOME`, the file should be created in the `$WINDUP_HOME/ignore/` directory. 

[source,text]
~/.windup/ignore/ant.windup-ignore.txt
----
ant.*
----

[TIP]
====
You can use this same approach to ignore files of any type, not just archives. For example, we can also use this same technique to ignore Java source files matching a certain pattern.

[source,text]
java.windup-ignore.txt
----
.*/org/example/.*/Example.*\.java
.*DTO\.java
----
====

_(Developers: see also `UserIgnorePathOption` and `GatherIgnoredFileNamesRuleProvider`.)_


### Ignore Java files: By package 

Java files may also be excluded by package: This is functionality specific to the Java rule-set, and you should consult the link:Ruleset-Java-Basic-Ruleset#configuration[`--packages`] user input option.

