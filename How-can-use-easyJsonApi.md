# Indice
* [Instruction](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#instruction)
* [Annotations](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#annotations)
* [EasyJsonApiConfig](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#easyjsonapiconfig)
* [EasyJsonApi Rock and Roll](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#easyjsonapi---rock-and-roll)

### Instruction
The json api was created for you don't need to create the main objects related to the json api specification, it knows how to mapping all structure by using java reflection, although you must to use the annotations to define the resource objects described into the [jsonapi](http://jsonapi.org/format/#document-resource-objects). You should only annotate your classes and use the EasyJsonApi singleton to automaticaly create the json api object...you don't believe? The EasyJsonApi works hard for you, stop mapping the structure and go doing other thinks ;) 

Please remenber that project is open source and 'calls' for your help, the easyJsonApi team have the open mind to accept new ideas and implementations. The next steps below help you to start use the easyJsonApi.

### Annotations
As you know the json api follows rules and guidelines and EasyJsonApi allows you choose the correct object that you want to use inside the json structure.
In the specification you have the possibility of change some objects inside the json, in order to understand, please use the table to identify witch annotation you need to inject inside your classes:

| ObjectJson        | Annotations Java    | Objects EasyJsonApi |
|-------------------|---------------------|---------------------|
| attributes        | @Attributes         | Data                |
| relationships     | @Relationships      | Data                |
| meta              | @Meta               | Errors              |
| links             | @Links              | Errors & Data       |
PS: If you don't define any annotation the EasyJsonApi use the default configuration with is: 
```java
Map<String,String> defaultValue = new HashMap<String, String>();
```

### EasyJsonApiConfig
If you have already defined your classes annotation, then you must say to EasyJsonApi where you had put your resources objects (objects with annotations) because Java needs to save those classes, using reflection, for converting the json to the json api object and vice-versa, lately.

```java
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig("org.easyJsonApi.entities.test");
//or
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig();
easyJsonApiConfig.setPackagesToSearch("org.easyJsonApi.entities.test");
```

### EasyJsonApi - Rock and Roll
Don't you want to help improve the easyJsonApi? If your answer is "NO", you only need to know four or five things to allows construct your requests and responses inside your api.
First, the EasyJsonApi is a singleton, so you can use inside all of your application but you need to send the EasyJsonApiConfig after using the instance created by singleton.

How can you send the configuration to the EasyJsonApi object, it's simple:

```java
//Define configuration
EasyJsonApiConfig easyJsonApiConfig = new EasyJsonApiConfig();
easyJsonApiConfig.setPackagesToSearch("org.easyJsonApi.entities.test");


//Send the configuration
EasyJsonApi easyJsonApiInstance = EasyJsonApi.getInstance();
easyJsonApiInstance.setConfig(easyJsonApiConfig);
``` 
> It's possible for you to change the configuration calling again the setConfig(EasyJsonApiConfig config) method, when the EasyJsonApi object needs the configuration it will use the last one send. Don't forget if you don't configure any configuration it will use the default configuration mentioned in [annotations](https://github.com/easyJsonApi/easyJsonApi/wiki/How-can-use-easyJsonApi#annotations) section.

#### Convert using methods available in EasyJsonApi

The convertion of a json with json api format into a json api object and vice-versa is made clearly. You have two easy method for helps you to do the work. Those methods are:

```java
public JsonApi convertStringToJsonApi(String jsonMapping) throws EasyJsonApiException;

public JsonApi convertStringToJsonApi(String jsonMapping, Class<?>... classes) throws EasyJsonApiException;

public String convertJsonApiToString(JsonApi jsonApi);

public String convertJsonApiToString(JsonApi jsonApi, Class<?>... classes);
```
When you use the methods without Class<?>... parameter the EasyJsonApi use the default configuration and try to use Map<String, String> object to mapping the resources objects. Otherwise you need to say which classes he should use, this classes must be with annotation.