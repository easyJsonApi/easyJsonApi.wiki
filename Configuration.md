First of all, you need to add the maven dependency inside your pom.xml, if you don't work with maven already please see this link: [Maven](https://maven.apache.org/). But you need to simple add the follow line inside your file.

```xml
<dependency>
        <groupId>com.google.code.gson</groupId>
	<artifactId>gson</artifactId>
	<version>${gson.version}</version>
</dependency>
```
