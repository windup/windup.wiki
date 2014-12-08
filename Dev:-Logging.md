.DRAFT

_This page shows how to log from the Java-based rules._

```java
private static final Logger LOG = Logging.get(MyClass.class);
```


IterationProgress

```java
        return ConfigurationBuilder.begin().addRule()
            .when(Query.find(ArchiveModel.class))
            .perform(UnzipArchiveToOutputFolder.unzip()
            .and(IterationProgress.monitoring("Unzipped archive: ", 1))
            .and(Commit.every(1))
            );
```