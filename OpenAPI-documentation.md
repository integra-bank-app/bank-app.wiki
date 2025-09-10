# What is OpenAPI
OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs. An OpenAPI file allows you to describe your entire API. [link](https://swagger.io/docs/specification/v3_0/about/)

We are going to use [springdoc-openapi v2.8.13](https://springdoc.org/) for Gradle

<br>

## Where to find the docs
Documentation for each endpoint can be accessed after running the program at: 
 * [swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html#/) 
 * https://localhost:8080/swagger-ui/index.html 

_Should this be hosted somewhere other than localhost, please provide specific ip address._

<br>

## Download the docs
Should you want to have the documentation on your own system, one can download it from:
 * [v3/api-docs.yaml](http://localhost:8080/v3/api-docs.yaml)
 * http://localhost:8080/v3/api-docs.yaml

_Should this be hosted somewhere other than localhost, please provide specific ip address._

<br>

### Implementation ( Gradle specific )
in build.grade add:

```
plugins {
    id 'io.spring.dependency-management' version '1.1.7'
    id 'org.springdoc.openapi-gradle-plugin' version '1.9.0'
}

dependencies { 
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.8.13'
}
```

_Implementation done by following the [official docs](https://springdoc.org/)._