### How to know what `RuleProvider` provided a `Rule`

`Rule` implements `Context` which can keep metadata.
```java
WindupRuleProvider ruleProvider = 
     (WindupRuleProvider) context.get(RuleMetadata.RULE_PROVIDER);
```

### In-memory Frames

```java
GraphService<FooModel> fooModelService = context.getService(FooModel.class);
FooModel inMemoryModel = fooModelService.create();
```

### Performance measurement
```java
ExecutionStatistics.get().begin("Process-01");
// ... your code to be timed goes here
ExecutionStatistics.get().end("Process-01");
```
The results goes to `stats/detailed_stats.csv`.