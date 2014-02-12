This page collects rule-of-thumb directives to harmonize log messages in JEMMA (*tentative release to complete the harmonization:* **v0.2**).

## Logging framework

JEMMA adopts [OPS4J Pax Logging](https://ops4j1.jira.com/wiki/display/paxlogging/Pax+Logging). It supports several logging backends, but in JEMMA [SLF4j](http://www.slf4j.org/) should be used whereas possible. 

**(To be confirmed by the community)**

## Client code example

*SLF4J-style Example from the [OPS4J Pax Logging documentation](https://ops4j1.jira.com/wiki/display/paxlogging/How+to+use+Pax+Logging+in+my+bundles)*

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass
{
    private static final Logger LOG = LogFactory.getLogger( MyClass.class );
 
    private void treatment()
    {
	if( LOG.isDebugEnabled() )
	{
	     LOG.debug( "This is a debug message" );
	}
    }
}
```

Inside your *maven-bundle-plugin* configuration in your bundle's pom.xml 

```xml
<Import-Package> org.slf4j,
...
</Import-Package>
```

Dependencies in your bundle's pom.xml 

```xml
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-api</artifactId>
	<version>${org.slf4j.version}</version>
</dependency>
```

## Logging conventions and guidelines

Logging levels have been adapted from [here](http://www.slf4j.org/api/org/apache/log4j/Level.html)

### Overall rules

- Exceptions shall be logged as in the following example
    - ```LOG.error("Exception occurred creating OSGi service", e);```

### FATAL

The FATAL level designates very severe error events that will presumably lead the full application to abort.
No bundles shall use this level in JEMMA (as these errors are normally delegated to the OSGi runtime).

### ERROR

The ERROR level designates error events that might still allow the application to continue running. In JEMMA this case covers error situation e.g. which prevent a bundle to start correctly.

#### Examples

- Port address in use for a bundle hosting a web-service (e.g. ??)

### WARNING

The WARN level designates potentially harmful or unexpected situations. In JEMMA this case, ... **TBD**. If you are not sure if a message should be error or warning, use warning. 

#### Examples
**TBD**: concrete examples in JEMMA code.

### INFO

  The INFO level designates informational messages that highlight the progress of the application at coarse-grained level. In JEMMA this case, ... **TBD**.

#### Examples

- start/stop events in BundleActivator, e.g. 
    - ```LOG.info("Bundle jemma.osgi.javagal starting");```

### DEBUG

The DEBUG Level designates fine-grained informational events that are most useful to debug an application. In JEMMA this case, ... **TBD**.

#### Examples
- Important method calls (e.g. belonging to a public Interface implemented by the current class)

### TRACE

The TRACE Level designates finer-grained informational events than the DEBUG. In JEMMA this case, ... **TBD**.

#### Examples
**TBD**: concrete examples in JEMMA code.






