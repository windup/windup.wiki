# Reporting


## PreReportGenerationPhase
* CreateApplicationReportIndexRuleProvider - CreateApplicationReportIndexRuleProvider_1
  * For each input path, creates an index that can be used to register reports related to each application on that input:
    * `WindupConfigurationModel.getInputPaths() -> FileModel#getProjectModel()`
      * -> attach `ApplicationReportIndexModel`
        * -> fill that with this `Project` and it's children `Project`s
* Resolve Links to Server Documentation - Resolve Links to Server Documentation_1

## ReportGenerationPhase
* CreateJavaApplicationOverviewReportRuleProvider - CreateJavaApplicationOverviewReportRuleProvider_1

## ReportGenerationPhase
* CreateUnparsableFilesReportRuleProvider - CreateUnparsableFilesReportRuleProvider_1
* CreateJavaIgnoredFilesReportRuleProvider - CreateJavaIgnoredFilesReportRuleProvider_1
* CreateStaticIPAddressReportRuleProvider - CreateStaticIPAddressReportRuleProvider_1
* CreateAboutWindupReportRuleProvider - CreateAboutWindupReportRuleProvider_1
* CreateFreeMarkerMethodReportRuleProvider - CreateWindupFreeMarkerFunctionReport
* CreateMigrationIssuesReportRuleProvider - CreateMigrationIssuesReportRuleProvider_1
* ExportCSVFileRuleProvider - ExportCSVFileRuleProvider_1
* Create Spring Bean Report - Create Spring Bean Report_1
* Create Remote Service Report - Create Remote Service Report_1
* Create Server Resources Report - Create Server Resources Report_1
* Create JBPM Report - Create JBPM Report_1
* Create JPA Report - Create JPA Report_1
* Create Hibernate Report - Create Hibernate Report_1
* Create EJB Report - Create EJB Report_1

## PostReportGenerationPhase
* GenerateIndexPageRuleProvider - GenerateIndexPageRuleProvider_1
  * Creates the "Application List" page using `index.ftl`.
* CreateSourceReportRuleProvider - CreateSourceReportRuleProvider_1
* AttachApplicationReportsToIndexRuleProvider - AttachApplicationReportsToIndexRuleProvider_1

## ReportRenderingPhase - CssJsResourceRenderingRuleProvider - CssJsResourceRenderingRuleProvider_1
* RenderReportRuleProvider - RenderReportRuleProvider_1
  * Renders `ReportModel`s with `ReportModel.TEMPLATE_TYPE == TemplateType.FREEMARKER`
RenderReportRuleProvider - RenderReportRuleProvider_2
  * Copies resources as per `ReportResourceFileModel`s

## PostFinalizePhase - DeleteWorkDirsAtTheEndRuleProvider - DeleteWorkDirsAtTheEndRuleProvider_1
* DeleteWorkDirsAtTheEndRuleProvider - DeleteWorkDirsAtTheEndRuleProvider_2
* ExecutionTimeReportRuleProvider - ExecutionTimeReportRuleProvider_1
* RenderRuleProviderReportRuleProvider - RenderRuleProviderReportRuleProvider_1
