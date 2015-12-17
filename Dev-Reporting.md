# Reporting


## PreReportGenerationPhase
* CreateApplicationReportIndexRuleProvider
  * For each input path, creates an index that can be used to register reports related to each application on that input:
    * `WindupConfigurationModel.getInputPaths() -> FileModel#getProjectModel()`
      * -> attach `ApplicationReportIndexModel`
        * -> fill that with this `Project` and it's children `Project`s
* Resolve Links to Server Documentation

## ReportGenerationPhase
* CreateJavaApplicationOverviewReportRuleProvider

## ReportGenerationPhase
* CreateUnparsableFilesReportRuleProvider
* CreateJavaIgnoredFilesReportRuleProvider
* CreateStaticIPAddressReportRuleProvider
* CreateAboutWindupReportRuleProvider
* CreateFreeMarkerMethodReportRuleProvider - CreateWindupFreeMarkerFunctionReport
* CreateMigrationIssuesReportRuleProvider
* ExportCSVFileRuleProvider
* Create Spring Bean Report
* Create Remote Service Report
* Create Server Resources Report
* Create JBPM Report
* Create JPA Report
* Create Hibernate Report
* Create EJB Report

## PostReportGenerationPhase
* GenerateIndexPageRuleProvider
  * Creates the "Application List" page using `index.ftl`.
* CreateSourceReportRuleProvider
* AttachApplicationReportsToIndexRuleProvider

## ReportRenderingPhase
* CssJsResourceRenderingRuleProvider
* RenderReportRuleProvider
  * Renders `ReportModel`s with `ReportModel.TEMPLATE_TYPE == TemplateType.FREEMARKER`
  * Copies resources as per `ReportResourceFileModel`s

## PostFinalizePhase
* DeleteWorkDirsAtTheEndRuleProvider
* ExecutionTimeReportRuleProvider
* RenderRuleProviderReportRuleProvider