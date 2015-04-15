[[Rules-Rule-Phases-and-Rule-Ordering]]
=== Rule Phases and Rule Ordering

==== Rule Lifecycle

Windup executes rules sequentially within rule phases. Rule phases provide a way for rule authors to control the rule lifecycle by specifying the phase in which the rule should execute. You can do this in one of the following ways.

* Add the `@RuleMetadata(phase = RulePhase)` annotation to the rule.
* Use the `setPhase(RulePhase)` method in the constructor of the rule.

You can provide more fine-grained control over the order of rule execution within a phase by specifying other rules that should be run before or after the rule. This is done in one of the following ways.

* Add the `@RuleMetadata(after = ..., before = ...)` annotation to the rule.
* Use the `addExecuteBefore(RuleProvider)` or `addExecuteAfter(RuleProvider)` methods in the constructor, specifying the rules that should precede or follow this rule.

The following is an example of a rule that overrides the rule phase and sets the ordering using the `@RuleMetaData` annotation.

[source,java]
----
@RuleMetadata(phase = DiscoveryPhase.class, after = MyOtherRuleProvider.class)
public class MyCustomRuleProvider {
    ...
}
----

The following is an example that provides the same result using methods the constructor.

[source,java]
----
public class MyCustomRuleProvider {
    public MyCustomRuleProvider() {
        super(MetadataBuilder.forProvider(MyCustomRuleProvider.class)
            .setPhase(DiscoveryPhase.class)
            .addExecuteBefore(MyOtherRuleProvider.class));
    }
----

For more information about what can be specified in the `@RuleMetadata` annotation, see the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/metadata/RuleMetadata.html[RuleMetadata] JavaDoc.

For more information about RuleProvider constructor MetadataBuilder methods, see the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/metadata/MetadataBuilder.html[MetadataBuilder] JavaDoc.

==== Rule Phases

Rule phases extend the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/RulePhase.html[RulePhase] abstract class and currently all are located in the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/package-frame.html[org.jboss.windup.config.phase] package. 

By default, rules run in the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/MigrationRulesPhase.html[MigrationRulesPhase].  However, a rule may require certain processing or actions to occur before it executes, such as the extraction of archives and scanning of java or XML files, so a rule can specify that it is run during another phase in the process. Use the setPhase() method in the rule constructor to override the rule phase for the rule.


http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DependentPhase.html[DependentPhase]:: 
A special phase. Execution order of the rules with this phase is driven by `@RuleMetadata(after = ..., before = ...)`, resp. to what is set by `addExecuteAfter()` and `addExecuteBefore()` methods in the constructor.


This is the list of regular rule phases in the order in which they are executed:

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/InitializationPhase.html[InitializationPhase]:: 
This is the first phase of Windup Execution. Initialization related tasks, such as copying configuration data to the graph, should occur during this phase. 

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DiscoveryPhase.html[DiscoveryPhase]:: 
This resource discovery phase immediately follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/InitializationPhase.html[InitializationPhase]. During this phase, input files are identified by the name, extension, location, and fully qualified Java class names. Typically, any rule that only puts data into the graph is executed during this phase.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ArchiveExtractionPhase.html[ArchiveExtractionPhase]::
This phase immediately follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DiscoveryPhase.html[DiscoveryPhase]. During this phase, input files such and EARs, WARs, JARs, and other zipped files are unzipped during this phase.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ArchiveMetadataExtractionPhase.html[ArchiveMetadataExtractionPhase]::
This phase occurs immediately after http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ArchiveExtractionPhase.html[ArchiveExtractionPhase]. It calculates checksums for archives and determines whether the archive is an EAR, WAR, JAR, or some other type of compressed file.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ClassifyFileTypesPhase.html[ClassifyFileTypesPhase]::
This phase follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ArchiveMetadataExtractionPhase.html[ArchiveMetadataExtractionPhase]. During this phase, files are scanned and metadata is created for them.For example, this phase may find all of the Java files in an application and mark them as Java, or it may find all of the bash scripts in an input and identify them appropriately. 

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DiscoverProjectStructurePhase.html[DiscoverProjectStructurePhase]::
This phase, which follows http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ClassifyFileTypesPhase.html[ClassifyFileTypesPhase], identifies the project structure of the input application. This includes identification of project files, any subprojects, and the type of project, for example Maven or Ant.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DecompilationPhase.html[DecompilationPhase]::
This phase follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DiscoverProjectStructurePhase.html[DiscoverProjectStructurePhase]. This phase is responsible for identifying and decompiling classes included in the input application.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/InitialAnalysisPhase.html[InitialAnalysisPhase]::
This phase follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/DecompilationPhase.html[DecompilationPhase] and is called to perform a basic analysis of file content.
It extracts all method names from class files and extracts metadata, such as the XML namespace and root element, from XML files.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/MigrationRulesPhase.html[MigrationRulesPhase]::
This phase, which follows the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/InitialAnalysisPhase.html[InitialAnalysisPhase], is the default phase for all rules unless it is specifically overridden. During this phase, migration rules attach data to the graph associated with migration. This can include hints to migrators for manual migration, automated migration of schemas or source segments, blacklists to indicate vendor specific APIs.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PostMigrationRulesPhase.html[PostMigrationRulesPhase]::
This phase occurs immediately after MigrationRulesPhase. This can be used to execute a rule that must follow all other migration rules. The primary use case at the moment involves unit tests. 

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PreReportGenerationPhase.html[PreReportGenerationPhase]::
This phase occurs after the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PostMigrationRulesPhase.html[PostMigrationRulesPhase] and immediately before the http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ReportGenerationPhase.html[ReportGenerationPhase]. It can be used for initialization tasks that will be needed by all reports during that phase.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ReportGenerationPhase.html[ReportGenerationPhase]::
During this phase, reporting visitors produce report data in the graph that is used later by the report rendering phase.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PostReportGenerationPhase.html[PostReportGenerationPhase]::
This phase occurs immediately after the main tasks of report generation. It can be used to generate reports that need data from all of the previously generated reports.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/ReportRenderingPhase.html[ReportRenderingPhase]::
This is the phase that renders the report.

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PostReportRenderingPhase.html[PostReportRenderingPhase]::
This phase occurs immediately after reports have been rendered. It can be used to render any reports that need to execute last. One possible use is to render all the entire contents of the graph itself. 

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/FinalizePhase.html[FinalizePhase]::
This phase is called to clean up resources and close streams. This phase occurs at the end of execution. Rules in this phase are responsible for any cleanup of resources and closing any streams that may have been opened. 

http://windup.github.io/windup/docs/latest/javadoc/org/jboss/windup/config/phase/PostFinalizePhase.html[PostFinalizePhase]::
This occurs immediately after the FinalizePhase. This is an ideal place to put Rules that would like to be the absolute last things to fire, for example reporting on the execution time of previous rules or reporting on all of the rules that have executed and which AbstractRuleProviders executed them.


==== Rule Execution Order


Within a rule phase, a rule may specify that one or more rules must be executed before it this rule is
run. All named rules will be fired in the order specified before executing the the current rule. A rule may also specify that one or more rules must be executed after it is run. In this case, all named rules will be fired in the order specified after executing the the current rule.

You can using annotations or constructor methods to name one or more `RuleProvider` classes or one or more rule IDs when specifying execution order. 

The following is an example using annotations.

[source,java]
----
@RuleMetadata(id = "MyCustomRuleProvider",
            phase = DependentPhase.class,
            after = { MyFirstRuleProvider.class, MySecondRuleProvider.class },
            before = { MyFinalRuleProvider1.class })
public class MyCustomRuleProvider extends AbstractRuleProvider
{
----

The following example provides the same results using constructor methods.

[source,java]
----
public MyCustomRuleProvider extends AbstractRuleProvider
{
    super(MetadataBuilder.forProvider(MyCustomRuleProvider.class)
                .setPhase(DiscoveryPhase.class)
                .addExecuteAfter({ MyFirstRuleProvider.class, MySecondRuleProvider.class }),
                .addExecuteBefore({MyLastRuleProvider.class}));
}
----


==== Additional Information

For a graphical overview of rule processing, see
https://docs.google.com/drawings/d/1IMnds3Qu8Wwcf7_mr7NJ9a3YgtcGJ7dejl09EhWl7Vc/edit[this
diagram].
