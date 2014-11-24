.DRAFT

_This is an example page. Content serves for design decision. These pages could be generated automatically in the future._

Purpose of this ruleset.

## Metadata
**ID:** myRuleset  
**Graph prefix:** myRuleset

## Rule providers

_A definition list (dl/dt/dd) of RuleProviders of given Ruleset with brief descriptions._

_Template hint: Subclasses of [`WindupRuleProvider`](http://windup.github.io/windup/docs/javadoc/latest/index.html?org/jboss/windup/graph/model/WindupVertexFrame.html)._

* **JDKconfigRuleProvider** - Targetted towards the classes distributed with JDK, like `java.lang.*`, `java.security.*`, `org.xml.*`, etc.
* **AnalyzeJavaFilesRuleProvider** - 
* **AttachApplicationReportsToIndexRuleProvider** - 
* **BaseConfig** - 
* **Config** - 
* **CopyJavaConfigToGraphRuleProvider** - 
* **CreateApplicationReportIndexRuleProvider** - 
* **CreateJavaApplicationOverviewReportRuleProvider** - 
* **CreateJavaNonClassifiedFileReportRuleProvider** - 
* **CreateSourceReportRuleProvider** - 
* **CssJsResourceRenderingRuleProvider** - 
* **DecompileArchivesRuleProvider** - 
* **DiscoverArchiveTypesRuleProvider** - 
* **DiscoverFileTypesRuleProvider** - 
* **DiscoverJavaFilesRuleProvider** - 
* **DiscoverMavenHierarchyRuleProvider** - 
* **DiscoverMavenProjectsRuleProvider** - 
* **DiscoverNonMavenArchiveProjectsRuleProvider** - 
* **DiscoverNonMavenSourceProjectsRuleProvider** - 
* **DiscoverXmlFilesRuleProvider** - 
* **EjbConfig** - 
* **EjbConfig** - 
* **IndexClassFilesRuleProvider** - 
* **IteratingRuleProvider** - 
* **JBossConfig** - 
* **JBossEsbConfig** - 
* **JBossJBPMConfig** - 
* **JDKConfig** - 
* **JPPConfig** - 
* **PersistenceConfig** - 
* **RenderGraphRuleProvider** - 
* **RenderOverviewPageRuleProvider** - 
* **RenderReportRuleProvider** - 
* **RenderRuleProviderReportRuleProvider** - 
* **RuleExecutionTimeReportRuleProvider** - 
* **SeamToCDI** - 
* **SonicESBConfig** - 
* **UnzipArchivesToOutputRuleProvider** - 
* **WebLogicConfig** - 
* **WebServiceConfig** - 
* **WebsphereConfig** - 
* **WindupRuleProviderBuilder** - 
* **XmlBaseConfig** - 
* **XmlGlassfishConfig** - 
* **XmlJbossConfig** - 
* **XmlJbossEsbConfig** - 
* **XmlJonasConfig** - 
* **XmlJppConfig** - 
* **XmlJrunConfig** - 
* **XmlKnowHowConfig** - 
* **XmlOrionConfig** - 
* **XmlPersistanceConfig** - 
* **XmlResinConfig** - 
* **XmlSoa5Config** - 
* **XmlSonicEsbConfig** - 
* **XmlSpringConfig** - 
* **XmlWeblogicConfig** - 
* **XmlWebserviceConfig** - 
* **XmlWebsphereConfig** -


## Models

_Subclasses of `WindupVertexFrame`.

* AmbiguousJavaClassModel
* AmbiguousReferenceModel<REFERENCETYPE>
* ApplicationArchiveModel
* ApplicationModel
* ApplicationReportIndexModel
* ApplicationReportModel
* ArchiveModel
* ClassificationModel
* DoctypeMetaModel
* EarArchiveModel
* EjbBeanBaseModel
* EjbDeploymentDescriptorModel
* EjbEntityBeanModel
* EjbMessageDrivenModel
* EjbSessionBeanModel
* EnvironmentReferenceModel
* FileLocationModel
* FileModel
* FileReferenceModel
* FreeMarkerSourceReportModel
* HibernateConfigurationFileModel
* HibernateEntityModel
* HibernateMappingFileModel
* HibernateSessionFactoryModel
* InlineHintModel
* JarArchiveModel
* JarManifestModel
* JavaClassFileModel
* JavaClassModel
* JavaMethodModel
* JavaParameterModel
* JavaSourceFileModel
* JavaTypeReferenceModel
* LinkModel
* MavenProjectModel
* NamespaceMetaModel
* PackageModel
* ProjectDependencyModel
* ProjectModel
* PropertiesModel
* ReportFileModel
* ReportModel
* ResourceModel
* RulePhaseExecutionStatisticsModel
* RuleProviderExecutionStatisticsModel
* SourceFileModel
* SourceReportModel
* SpringBeanModel
* SpringConfigurationFileModel
* TechnologyTagModel
* WarArchiveModel
* WebXmlModel
* WindupConfigurationModel
* WindupJavaConfigurationModel
* WindupVertexListModel
* XmlFileModel
* XmlTypeReferenceModel
* XsltTransformationModel

## Configuration

_Subclasses of `link:http://windup.github.io/windup/docs/javadoc/2.0.0.Beta2/org/jboss/windup/config/WindupConfigurationOption.html[WindupConfigurationOption]`

## Reports

_Report files or report parts created by this ruleset._