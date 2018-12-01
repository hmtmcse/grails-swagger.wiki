## Definition of a Basic API

**Domain** This is a example domain called Student. 
```groovy
class Student {

    Integer id
    Long nationalIdNumber
    String name
    String identification
    String email
    String uuid
    String password
    Date lastUpdated
    Date dateCreated

}
```

<br> <br>

## Let's see the Controller Actions:

1. **Controller Name Convention:** (ApiStudentV1Controller) start with **Api** (configurable) then will be the controller name
after that will be api version **(V1 / V2 / Vx)** then the regular controller name.
2. **Action Name:** It must be start with **(get / post / delete / put)** this specifying what type of **HTTP method** will accept
after that will be the action name. Example: **postList** this action will accept only the post request. will allow some of filter 
paginations and others.
3. **GsRestProcessor:** Every controller should have extend the **GsRestProcessor** Class, because this will allow to give access of
build-in engine. such as **count, delete, update, details, list, create**. see the Details
4. **GsApiActionDefinition:** This is main Part of this whole system, here we specify what types of parameter it will take in request,
what will be the response output. **```new GsApiActionDefinition<Student>(Student)```** this basically a generic implementation, os if we define
a API definition then we have to specify the domain name, actually it not mandatory. see details 



<br>

**In Controller** 
```groovy
class ApiStudentV1Controller extends GsRestProcessor {

    def postCreate(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.addRequestProperty("name")
        definition.addRequestProperty("email")
        definition.addRequestProperty("password")
        definition.addRequestProperty("identification")
        definition.addResponseProperty("uuid")
        definition.successResponseAsData()
        return create(definition)
    }


    def getList(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeAllPropertyToResponse()
        definition.addRelationalEntityResponse("department")
        definition.reResponseData().addResponseProperty("displayName")
        definition.reResponseData().addResponseProperty("uuid")
        definition.successResponseAsData()
        return list(definition)
    }


    def postList(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeAllPropertyToResponse()
        definition.addRelationalEntityResponse("department")
        definition.reResponseData().addResponseProperty("displayName")
        definition.reResponseData().addResponseProperty("uuid")
        definition.successResponseAsData()
        return list(definition)
    }

    def getDetails(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeInResponse(["name", "email", "id"])
        definition.addResponseProperty("identification")
        definition.addResponseProperty("uuid")
        definition.successResponseAsData()
        return details(definition)
    }

    def postDetails(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeInResponse(["name", "email", "id"])
        definition.addResponseProperty("identification")
        definition.addResponseProperty("uuid")
        definition.successResponseAsData()
        return details(definition)
    }


    def postUpdate(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.addRequestProperty("email")
        definition.addRequestProperty("name")
        definition.successResponseFormat = GsApiResponseData.successMessage("Successfully Updated")
        return update(definition)
    }


    def deleteDelete(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.successResponseFormat = GsApiResponseData.successMessage("Successfully Deleted")
        return delete(definition)
    }


    def getCount(){
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        return count(definition)
    }
}
```





<br> <br> <br>

**Output**: if you got to /swaggerUi/index url then will able to see the Swagger UI
![Grails Swagger Basic View](https://raw.githubusercontent.com/wiki/hmtmcse/grails-swagger/images/swagger-basic-view.png "Basic View")


