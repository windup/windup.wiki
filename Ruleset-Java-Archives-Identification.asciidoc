== Ruleset: Java Archives Identification

ArtifactId: rules-java-archives

==== Rules:
* ArchiveIdentificationConfigLoadingRuleProvider
* IgnoredArchivesConfigLoadingRuleProvider

==== Listeners:
* ArchiveIdentificationGraphChangedListener 
  When `ArchiveModel.ARCHIVE_NAME` changes, searches the library for it's SHA1. If found, adds `IdentifiedArchiveModel` type and appends `ArchiveCoordinateModel`.
*  

==== Models:
* IgnoredArchiveModel