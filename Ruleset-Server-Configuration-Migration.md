.DRAFT Intended as dev notes. User instructions to be added later.

Ruleset: Server Configuration Migration
=======================================

Migration of CLI commands/script
-------------------------
This is something the EAP team (Eduardo Martins) works on now.

Ondra suggested generic CLI commands migration rules like this:




Server recognizers
------------------

Classes implementing `ServerRecognizer` can:

1. Quickly tell if given directory contains a server of some vendor/modele
2. Recognize which version it is; could be quick - by looking at a specific file - or slower, by files comparison.
3. Compare the files in the given server directory and tell which files are missing, added or changed against the default distribution of that version.

Part 3. needs pre-created data distributed with/along Windup. It would be a list of files and hashes.
The recognizers would also specify masks of files to include/exclude in the comparison.
