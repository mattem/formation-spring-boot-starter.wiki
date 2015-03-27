# Formation

**Enabling Formation in Spring Boot web applications**

To enable Formation in your Spring Boot project, add the following annotation to your configuration class:
```java
@EnableFormation
```

By default, Formation will start scanning your packages for suitable objects using the package of the class it was enabled on as it's base package. You can supply a list of base packages to get Formation to only scan the packages containing the objects you wish to build forms for.

```java
@EnableFormation(basePackages={"com.myfancyapp.domain", "com.myfancyapp.objects"})
```

This annotation will case Formation to scan ```com.myfancyapp.domain``` and ```com.myfancyapp.objects``` for suitable candidate objects.

You can also pass in a list of specific classes that you want Formation to analyse, this will disable package scanning and only build descriptions for the given classes.

```java
@EnableFormation(classes={Pojo.class, SimpleEnum.class})
```

Both of these options can be used together to enable you to easily pick classes that you want to include.