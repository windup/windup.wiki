Draft.

## Windup configuration

### Forge commands and options
Some Forge-related parameters are handled in `Bootstrap`, like `--install` and `--remove`.


### Windup options
Other Options are implementations of [`WindupConfigurationOption`](http://windup.github.io/windup/docs/javadoc/2.0.0.Beta2/org/jboss/windup/config/WindupConfigurationOption.html).
  Check [Rules: Configuration](./Rules: Configuration) for more info.

### Windup core parameteres
* `org.jboss.windup.exec.configuration.options.InputPathOption`
* `org.jboss.windup.exec.configuration.options.OutputPathOption`

### Custom Windup rulesets parameters
Examples:
* `org.jboss.windup.rules.apps.java.config.ScanPackagesOption`
