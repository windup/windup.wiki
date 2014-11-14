# Basic execution flow patterns for custom rules

## if( ... ){ operation(); }  - single conditional operation

Example: [CopyJavaConfigToGraphRuleProvider](rules-java/src/main/java/org/jboss/windup/rules/apps/java/config/CopyJavaConfigToGraphRuleProvider.java)

```java
        return ConfigurationBuilder.begin()
            .addRule()
            .perform(new GraphOperation(){
                @Override
                public void perform(GraphRewrite event, EvaluationContext context){
                    ...
                }
            });
```



## if( ... ){ for( ... ) } - conditional iteration
```java
        return ConfigurationBuilder.begin()
        .addRule()
        .when(
            new GraphCondition(){ ... }
        ).perform(
            Iteration.over(ArchiveModel.class)
                .perform( ... )
        )
```


## for( ... ){ if( ... ){ ... }; } - iteration with a condition
```java
        return ConfigurationBuilder.begin()
        .addRule()
        .when(
            // Stores all ArchiveModel's into variables stack, under that type.
            Query.find(ArchiveModel.class)
        ).perform(
            Iteration.over(ArchiveModel.class) // Picks up ArchiveModel's from the varstack.
                .when(new AbstractIterationFilter<ArchiveModel>(){
                    @Override
                    public boolean evaluate(GraphRewrite event, EvaluationContext context, ArchiveModel payload)
                    {
                        return payload.getProjectModel() == null;
                    }
                    @Override
                    public String toString()
                    {
                        return "ProjectModel == null";
                    }
                })
                .perform( ... ) 
```


## for( ... ){ for( ... ) { ... } } - nested iterations
```java

```



