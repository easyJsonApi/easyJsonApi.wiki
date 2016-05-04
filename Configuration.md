First of all, you need to add the maven dependency inside your pom.xml. If you don't already work with maven please read about this build manager for java projects on this link: [Maven](https://maven.apache.org/). But don't worry if you don't have got maven in your project, you always have the capacity to import jar inside for your project.  

This documentation only cover the maven configuration because today almost all projects have maven configured but if you will have some dolt the EasyJsonApi team or community certainty try to help you, please click on [Contacts & Team](https://github.com/easyJsonApi/easyJsonApi/wiki/Contacts-%26-Team). For maven it's easy to put the easyJsonApi dependency, you only need to add the follow lines inside your pom.xml file.

```xml
<dependency>
    <groupId>org.easyJsonApi</groupId>
    <artifactId>easyJsonApi</artifactId>
    <version>changeForEasyJsonApiVersion*</version>
</dependency>
```
'* Change for version you want, please go maven repository and choose the version
