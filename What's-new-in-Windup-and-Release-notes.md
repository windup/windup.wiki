# What's new in Windup releases

## 2.6.0 [under development]

* **"Mavenization"** utility for quickly creating a stub Maven project structure with POMs and dependencies
* **Effort estimate corrections** to de-duplicate incident counts and story points for issues in shared libraries 
* **Victims plugin** which recognizes artefacts which contain known security vulnerabilities.

## 2.5.0.Final (2016-05-13)

### Highlights

* Significantly faster analysis for large applications
* New rules for JBoss EAP 6 to 7 upgrades
* Ability to override and disable existing rules
* Improved layouts and presentation for all reports
* Updated Maven plugin, showcased in a new quickstart


### Features

* [WINDUP-974](https://issues.jboss.org/browse/WINDUP-974) Javaclass condition should allow to search for Annotation property
* [WINDUP-893](https://issues.jboss.org/browse/WINDUP-893) Create new quickstart to present using windup embedded in maven project
* [WINDUP-885](https://issues.jboss.org/browse/WINDUP-885) Upgrade windup-maven-plugin to latest WindUp core version
* [WINDUP-821](https://issues.jboss.org/browse/WINDUP-821) Replace the pie chart with a bar chart
* [WINDUP-820](https://issues.jboss.org/browse/WINDUP-820) Tree view of files in the Application report
* [WINDUP-717](https://issues.jboss.org/browse/WINDUP-717) Add a "--discoverPackages" parameter to simply list the packages in an application
* [WINDUP-666](https://issues.jboss.org/browse/WINDUP-666) Add support for query on XML files by dtd namespace
* [WINDUP-665](https://issues.jboss.org/browse/WINDUP-665) A tree structurization of known tags
* [WINDUP-593](https://issues.jboss.org/browse/WINDUP-593) Report all unparsable XML file issues in one report
* [WINDUP-466](https://issues.jboss.org/browse/WINDUP-466) Allow windup-migrate-app to analyse libraries (JAR)
* [WINDUP-134](https://issues.jboss.org/browse/WINDUP-134) Support scanning multiple applications/servers in one run


### Bug fixes:

* [WINDUP-1018](https://issues.jboss.org/browse/WINDUP-1018) NullPointer when attempting to list targets
* [WINDUP-1013](https://issues.jboss.org/browse/WINDUP-1013) charts overlap with archive description table on app details
* [WINDUP-1006](https://issues.jboss.org/browse/WINDUP-1006) wrong URL to jquery-ui.css and missing its images
* [WINDUP-999](https://issues.jboss.org/browse/WINDUP-999) NPE on xsl:include
* [WINDUP-992](https://issues.jboss.org/browse/WINDUP-992) org.jboss-only archive always ignored, even if --packages org.jboss is specified
* [WINDUP-982](https://issues.jboss.org/browse/WINDUP-982) Maven coords of identified archives are not shown in reports
* [WINDUP-973](https://issues.jboss.org/browse/WINDUP-973) incomprehensible NPE when a XML rule is wrong
* [WINDUP-972](https://issues.jboss.org/browse/WINDUP-972) DiscoverJPAAnnotationsRuleProvider_JPAEntityBeanRule rule throws java.lang.NullPointerException
* [WINDUP-968](https://issues.jboss.org/browse/WINDUP-968) Broken sorting when the detail of an issue are displayed
* [WINDUP-967](https://issues.jboss.org/browse/WINDUP-967) Wrong sorting order in the migration issues report
* [WINDUP-966](https://issues.jboss.org/browse/WINDUP-966) The links in rules are not working
* [WINDUP-965](https://issues.jboss.org/browse/WINDUP-965) Windup will suggest loading CR versions of rules even if the installed version is a .Final version
* [WINDUP-960](https://issues.jboss.org/browse/WINDUP-960) Introduce a "potential" severity // Potential issues incidents on Report Index is incorrect
* [WINDUP-956](https://issues.jboss.org/browse/WINDUP-956) Inherited types are not extracted in cases where the binding is not available
* [WINDUP-952](https://issues.jboss.org/browse/WINDUP-952) Spring bean report is missing multi-application support
* [WINDUP-950](https://issues.jboss.org/browse/WINDUP-950) migration issues template error
* [WINDUP-937](https://issues.jboss.org/browse/WINDUP-937) The link to additional resources on the Migration Issues Report page doesn't work
* [WINDUP-930](https://issues.jboss.org/browse/WINDUP-930) Invalid source or target technologies are not reported to the user
* [WINDUP-925](https://issues.jboss.org/browse/WINDUP-925) Improve the performance of the migration-issues page on large pages
* [WINDUP-919](https://issues.jboss.org/browse/WINDUP-919) Wrong enum in one of the rules causes all of the rules to fail
* [WINDUP-913](https://issues.jboss.org/browse/WINDUP-913) Application Details Report: Collapse/Expand All links are not refreshed while toggling on some panels
* [WINDUP-912](https://issues.jboss.org/browse/WINDUP-912) migration-issues page: Links associated with a migration issue hint (or classification) are not being rendered
* [WINDUP-910](https://issues.jboss.org/browse/WINDUP-910) Rework report_index to put less information on each "row"
* [WINDUP-909](https://issues.jboss.org/browse/WINDUP-909) Replace level of effort description with the verbose versions
* [WINDUP-902](https://issues.jboss.org/browse/WINDUP-902) Report Index should use "incidents" in all places instead of "findings" or "issues"
* [WINDUP-899](https://issues.jboss.org/browse/WINDUP-899) Technology tags appear in a random order
* [WINDUP-894](https://issues.jboss.org/browse/WINDUP-894) Windup Distribution: Maven bom and submodule structure issues
* [WINDUP-892](https://issues.jboss.org/browse/WINDUP-892) Migration Issues Report: Column with string title for Level of Effort should be connected to the value
* [WINDUP-891](https://issues.jboss.org/browse/WINDUP-891) Migration Issues Report: Mandatory type issues should be first in the table
* [WINDUP-890](https://issues.jboss.org/browse/WINDUP-890) Report Index: graph bars are hovered while cursor points on them
* [WINDUP-887](https://issues.jboss.org/browse/WINDUP-887) Refactor XmlFile
* [WINDUP-883](https://issues.jboss.org/browse/WINDUP-883) Top menu bar hides page title when window narrowed
* [WINDUP-881](https://issues.jboss.org/browse/WINDUP-881) FreeMarker template error on an ejb-jar.xml that doesn't contain <session-type>
* [WINDUP-879](https://issues.jboss.org/browse/WINDUP-879) Top nav obscures the page heading if the browser window is too small
* [WINDUP-877](https://issues.jboss.org/browse/WINDUP-877) windup.sh doesn't deal with spaces in WINDUP_HOME properly
* [WINDUP-872](https://issues.jboss.org/browse/WINDUP-872) Multiple Applications: File Source report leaked combine links to all XSL transformations
* [WINDUP-871](https://issues.jboss.org/browse/WINDUP-871) Report description is not shown for Application List and Migration Issues Reports
* [WINDUP-867](https://issues.jboss.org/browse/WINDUP-867) Application Report Needs Memory of Expansion
* [WINDUP-866](https://issues.jboss.org/browse/WINDUP-866) Data Source Provider not Resolving All Session Factory Types
* [WINDUP-863](https://issues.jboss.org/browse/WINDUP-863) Adjust Static IP Address to Be More Targetted
* [WINDUP-861](https://issues.jboss.org/browse/WINDUP-861) Source Report Inline Hint CSS
* [WINDUP-858](https://issues.jboss.org/browse/WINDUP-858) Migration Issues report should be updated to match the style from Tobias
* [WINDUP-857](https://issues.jboss.org/browse/WINDUP-857) It is difficult to tell the difference between the global migration issues report (covering all apps) and the one for each app
* [WINDUP-856](https://issues.jboss.org/browse/WINDUP-856) Technology tag colors have a meaning, but this is not described to the user
* [WINDUP-855](https://issues.jboss.org/browse/WINDUP-855) Hover help is missing on the application list page and the migration issues page
* [WINDUP-854](https://issues.jboss.org/browse/WINDUP-854) Invalid value of the --target option doesn't cause an error
* [WINDUP-853](https://issues.jboss.org/browse/WINDUP-853) The --discoverPackages output seems wrong
* [WINDUP-844](https://issues.jboss.org/browse/WINDUP-844) Add readme.txt into distribution with usefull information about Windup
* [WINDUP-841](https://issues.jboss.org/browse/WINDUP-841) License should only generate a tech tag and not a classification
* [WINDUP-840](https://issues.jboss.org/browse/WINDUP-840) The first column (issue name) in the Migration Issues Report is not sortable
* [WINDUP-839](https://issues.jboss.org/browse/WINDUP-839) Send feedback links at the bottom of the application list and the top of the application overview page are broken
* [WINDUP-838](https://issues.jboss.org/browse/WINDUP-838) Clear up report names (overview vs application list)
* [WINDUP-834](https://issues.jboss.org/browse/WINDUP-834) Can't install an addon when I don't specify a version (ClassCastException)
* [WINDUP-828](https://issues.jboss.org/browse/WINDUP-828) The GreetingListener is never used
* [WINDUP-827](https://issues.jboss.org/browse/WINDUP-827) The --updateDistribution option is not recognized
* [WINDUP-824](https://issues.jboss.org/browse/WINDUP-824) Catchall report should be different than Application overview
* [WINDUP-823](https://issues.jboss.org/browse/WINDUP-823) Regression in java freemarker template
* [WINDUP-817](https://issues.jboss.org/browse/WINDUP-817) Update furnace version
* [WINDUP-815](https://issues.jboss.org/browse/WINDUP-815) Generated class(es) are on both Migration Issues and Compatible reports
* [WINDUP-809](https://issues.jboss.org/browse/WINDUP-809) Bootstrap doesn't process arguments properly
* [WINDUP-808](https://issues.jboss.org/browse/WINDUP-808) Improve static IP matching - remove matches with version and revision on same line
* [WINDUP-806](https://issues.jboss.org/browse/WINDUP-806) Windup Overview page doesn't show caught java files
* [WINDUP-793](https://issues.jboss.org/browse/WINDUP-793) "Duplicate" entries in Compatible report for both .class and .java
* [WINDUP-772](https://issues.jboss.org/browse/WINDUP-772) Non xml files are trying to be parsed
* [WINDUP-754](https://issues.jboss.org/browse/WINDUP-754) Repeated identical hint titles in the report overview
* [WINDUP-732](https://issues.jboss.org/browse/WINDUP-732) When scanning multiple applications placed in one folder, windup breaks
* [WINDUP-710](https://issues.jboss.org/browse/WINDUP-710) Create XSD for ruletest xml tests
* [WINDUP-703](https://issues.jboss.org/browse/WINDUP-703) ExportCSV is using too much memory

### Enhancements:
* [WINDUP-996](https://issues.jboss.org/browse/WINDUP-996) Switch FramedElement Element cache to a SoftReference for improved memory handling in low memory situations
* [WINDUP-979](https://issues.jboss.org/browse/WINDUP-979) Use @RuleMetadata instead of MetadataBuilder and toStringPerform
* [WINDUP-978](https://issues.jboss.org/browse/WINDUP-978) Convenience: ...Model m = GraphContext#create(Class<...Model> type);
* [WINDUP-969](https://issues.jboss.org/browse/WINDUP-969) Application Details Report: Project tree: EAR names repeated in subnodes
* [WINDUP-958](https://issues.jboss.org/browse/WINDUP-958) Windup Rules Test harness should take target Technology for testing rules.
* [WINDUP-935](https://issues.jboss.org/browse/WINDUP-935) "Requires Architectural Change" too long, squeezes the chart
* [WINDUP-934](https://issues.jboss.org/browse/WINDUP-934) Maven plugin quickstart: Add an example of running against app archive.
* [WINDUP-932](https://issues.jboss.org/browse/WINDUP-932) Maven plugin: Get rid of the Forge and Furnace version specification by the user.
* [WINDUP-926](https://issues.jboss.org/browse/WINDUP-926) Add favicon to reports
* [WINDUP-924](https://issues.jboss.org/browse/WINDUP-924) Change the contents of the incident count cell on the application_list to use mandatory vs optional
* [WINDUP-922](https://issues.jboss.org/browse/WINDUP-922) Make the package patterns work with .* suffix
* [WINDUP-918](https://issues.jboss.org/browse/WINDUP-918) Ruleset XSD: Reflect the enumerated attributes.
* [WINDUP-911](https://issues.jboss.org/browse/WINDUP-911) Slim down Windup-rulesets artifact
* [WINDUP-905](https://issues.jboss.org/browse/WINDUP-905) Rework the layout of the migration issues page
* [WINDUP-904](https://issues.jboss.org/browse/WINDUP-904) On the report index, the text inside the boxes does not line up perfectly with the page heading
* [WINDUP-903](https://issues.jboss.org/browse/WINDUP-903) Move hover help to an always visible box at the top of the page
* [WINDUP-901](https://issues.jboss.org/browse/WINDUP-901) The two report boxes at the top of the report_index are together with no spacing in between
* [WINDUP-900](https://issues.jboss.org/browse/WINDUP-900) The application list should display effort categories
* [WINDUP-896](https://issues.jboss.org/browse/WINDUP-896) Potential Issues Report: when no issues are caught there is empty space after heading panel
* [WINDUP-895](https://issues.jboss.org/browse/WINDUP-895) Migration Issues report: Hint text should be moved to more logical place
* [WINDUP-864](https://issues.jboss.org/browse/WINDUP-864) Panels are Inconsistent Styling on Application Report
* [WINDUP-859](https://issues.jboss.org/browse/WINDUP-859) Proposed changes to topnav
* [WINDUP-850](https://issues.jboss.org/browse/WINDUP-850) Responsive design in reports is broken if you change browser window size
* [WINDUP-849](https://issues.jboss.org/browse/WINDUP-849) Application name for multiple application list is not enough intuitive
* [WINDUP-848](https://issues.jboss.org/browse/WINDUP-848) Enhance Windup help usage for --packages option
* [WINDUP-847](https://issues.jboss.org/browse/WINDUP-847) Source and Target options are not clear how to use them
* [WINDUP-846](https://issues.jboss.org/browse/WINDUP-846) Windup bootstrap runs slow even for showing help usage
* [WINDUP-845](https://issues.jboss.org/browse/WINDUP-845) Update windup startup script to not show warnings for java 8 runtime
* [WINDUP-842](https://issues.jboss.org/browse/WINDUP-842) Remove breadcrumb trail
* [WINDUP-836](https://issues.jboss.org/browse/WINDUP-836) Remove 3D style for tag labels
* [WINDUP-835](https://issues.jboss.org/browse/WINDUP-835) Create an index/table of content as the default
* [WINDUP-829](https://issues.jboss.org/browse/WINDUP-829) Add expand all/collapse all option in Overview reportr
* [WINDUP-825](https://issues.jboss.org/browse/WINDUP-825) Make Tattletale and Compatible files report optional
* [WINDUP-822](https://issues.jboss.org/browse/WINDUP-822) Overview page should list projects with collapsable div
* [WINDUP-803](https://issues.jboss.org/browse/WINDUP-803) Note the number of occurences of hints in a file on the Migration Issues Report
* [WINDUP-795](https://issues.jboss.org/browse/WINDUP-795) Skip Tattletale's generation of the .png file
* [WINDUP-790](https://issues.jboss.org/browse/WINDUP-790) Top nav should indicate which report you are on
* [WINDUP-785](https://issues.jboss.org/browse/WINDUP-785) Need to add signature for VisualAge Generator to the generated files singature list
* [WINDUP-771](https://issues.jboss.org/browse/WINDUP-771) Reports should be usable/accessible when off-line
* [WINDUP-744](https://issues.jboss.org/browse/WINDUP-744) Migration Issue Report should group same category issues
* [WINDUP-720](https://issues.jboss.org/browse/WINDUP-720) Consider renaming <or> <and> to <any> <all>
* [WINDUP-691](https://issues.jboss.org/browse/WINDUP-691) JSF/HTML templates migration is not shown in reports
* [WINDUP-686](https://issues.jboss.org/browse/WINDUP-686) Windup Should Automatically Cleanup Graph & Archive Directories
* [WINDUP-604](https://issues.jboss.org/browse/WINDUP-604) Read JMS Pool Configurations from Vendor Specific EJB
* [WINDUP-540](https://issues.jboss.org/browse/WINDUP-540) Report improvements suggestions from the UX team

***

#### Jira "what's new" report replacement 

    (WINDUP-\d+)\s+\n\n(.*)
    <a href="https://issues.jboss.org/browse/$1">$1</a> $2
    [$1](https://issues.jboss.org/browse/$1) $2