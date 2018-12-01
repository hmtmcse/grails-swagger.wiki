## Definition of a Basic UI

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

<br>

**In Controller** 
```groovy
class ApiStudentV2Controller extends GsRestProcessor {

    StudentApiDefinitionService studentApiDefinitionService


    def postCreate(){
        return create(studentApiDefinitionService.createStudent())
    }

    def getList(){
        return list(studentApiDefinitionService.list())
    }


    def postList(){
        return list(studentApiDefinitionService.list())
    }

    def getDetails(){
        return details(studentApiDefinitionService.details())
    }

    def postDetails(){
        return details(studentApiDefinitionService.details())
    }


    def postUpdate(){
        return update(studentApiDefinitionService.update())
    }


    def deleteDelete(){
        return delete(studentApiDefinitionService.delete())
    }

    def getSaveCustomData(){
        return customProcessor(studentApiDefinitionService.custom())
    }

    def getCount(){
        return count(studentApiDefinitionService.count())
    }
}
```
