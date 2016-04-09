# Indice
* [Instruction](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#instruction)
* [Annotations](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#annotations)
* [EasyJsonApiConfig](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#easyjsonapiconfig)
* [EasyJsonApi Rock and Roll](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#easyjsonapi---rock-and-roll)

### Instruction
The json api was created for you don't need to create the main objects related to the json api specifications, it knows how to mapping all structure by using java reflection, although you need to use the annotations to define the resource objects described into the [jsonapi](http://jsonapi.org/format/#document-resource-objects) specification. You need to only annotate your classes and use the EasyJsonApi class to automaticaly create the json api object...you don't believe? The EasyJsonApi works hard for you, stop mapping the structure and go doing other thinks ;) 

Please remenber that project is open source and 'calls' for your help, the easyJsonApi team have the open mind to accept new ideas and implementations. The next steps below help you to start use the easyJsonApi.

### Annotations
You know the json api follow rules and guidelines and EasyJsonApi allows you to choose the correct object you want to use inside the json structure.
In the specification you have the possibility change some objects inside the json, to understand this, please use the table to identify the annotation you need to inject inside your classes:

| ObjectJson        | Annotations Java    |
|-------------------|---------------------|
| attributes        | @Attributes         |
| relationships     | @Relationships      |
| meta              | @Meta               |
PS: If you don't define any annotation the EasyJsonApi use the default configution and configure the object to: 
```java
Map<String,String> defaultValue = new HashMap<String, String>();
```

### EasyJsonApiConfig
If you already defined your classes annotation, next you need to say to easyJsonApi where you put your resources objects (objects annotated) because java need to save those classes, using reflection, for to late convert the json to the json api object and vice-versa.

```java
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig("org.easyJsonApi.entities.test");
//or
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig();
easyJsonApiConfig.setPackagesToSearch("org.easyJsonApi.entities.test");
```

### EasyJsonApi - Rock and Roll
Don't you want to help improve the easyJsonApi? If your answer is "NO", you only need know four or five thinks to allows construct your requests and responses inside your api.
First, the EasyJsonApi is a singleton you can use inside all of your application but you need to send the EasyJsonApiConfig after use the instance created by singleton.

How can send the configuration to the EasyJsonApi object, it's simple:

```java
//Define configuration
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig();
easyJsonApiConfig.setPackagesToSearch("org.easyJsonApi.entities.test");


//Send the configuration
EasyJsonApi easyJsonApiInstance = EasyJsonApi.getInstance();
easyJsonApiInstance.setConfig(easyJsonApiConfig);
``` 
> It's possible you change the configuration calling again the setConfig(EasyJsonApiConfig config) method, when the EasyJsonApi object needs the configuration it will use the last configuration sent. Don't forget if you don't configure any configuration it will use the default configuration mentioned in [annotations](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#annotations) section.

#### Convert methods available in EasyJsonApi

It is clearly to convert one json than use json api format into json api object and vice-versa. You have two easy methods help you to do the work. Those methods is:

```java
public JsonApi convertStringToJsonApi(String jsonMapping) throws EasyJsonApiException;

public JsonApi convertStringToJsonApi(String jsonMapping, Class<?>... classes) throws EasyJsonApiException;

public String convertJsonApiToString(JsonApi jsonApi);

public String convertJsonApiToString(JsonApi jsonApi, Class<?>... classes);
```
When you use the methods without Class<?>... parameter the EasyJsonApi use the default configuration and try to use Map<String, String> object to mapping the resources objects. Otherwise you need to say what classes he should use.
