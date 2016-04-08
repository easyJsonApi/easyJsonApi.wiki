### Instruction
The json api was created for you don't need to create the main objects related to the json api specifications, it knows how to mapping all structure by using java reflection, although you need to use the annotations to define the resource objects described into the [jsonapi](http://jsonapi.org/format/#document-resource-objects) specification. You need to simple annotate your classes and use the EasyJsonApi class to automaticaly create the json api object...you don't believe? The EasyJsonApi works hard for you, stop mapping the structure and go see your best movie ;) 

Please remenber that project is open source and 'calls' for your help, the easyJsonApi team has the open mind to accept new ideas and implementations. The steps below helps you to start use the easyJsonApi.

### Annotations
You know the json api follow rules and specification and EasyJsonApi allows you to choose the correct object you want to use inside the json structure.
In the specification you have the possability change some objects inside the json, for this, please use the table to identify the annotation you need to inject inside your classes:

| ObjectJson        | Annotations Java    |
|-------------------|---------------------|
| attributes        | @Attributes         |
| relationships     | @Relationships      |
| meta              | @Meta               |
PS: If you don't define any annotation the EasyJsonApi use the default configution and configure the object to: ```java
 Map<String,String>
