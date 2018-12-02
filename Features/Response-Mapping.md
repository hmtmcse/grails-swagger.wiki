### includeInResponse(```List<String> fields```)
It will help to include by list
* **return**: GsApiActionDefinition
* **example**:
```groovy
   GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
   definition.includeInResponse(["nationalIdNumber", "name", "email"])
   definition.successResponseAsData()
```



<br><br>

1. **includeInResponse(```List<String> fields```):**  It will help to include by list
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeInResponse(["nationalIdNumber", "name", "email"])
       definition.successResponseAsData()
   ```
2. **includeAllPropertyToResponse():** It will add all of domain properties to response
   * return: GsApiActionDefinition
   * example
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeAllPropertyToResponse()
       definition.successResponseAsData()
   ```
    
3. **excludeFromResponse(```List<String> fields```) :** It helpful if we want to exclude properties after add all properties in response
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeAllPropertyToResponse()
       definition.excludeFromResponse(["password", "id", "lastUpdated", "dateCreated"])
       definition.successResponseAsData()
   ```
 
4. **includeAllThenExcludeFromResponse(```List<String> fields```):** This function basically combination of **includeAllPropertyToResponse:** then **excludeFromResponse:**
   * return: GsApiActionDefinition
   * example:
   ```groovy
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeAllThenExcludeFromResponse(["password", "id", "lastUpdated", "dateCreated"])
        definition.successResponseAsData()   
   ```
   
5. **customResponseParamProcessor:** It allow to perform custom operation for any of parameter. It basically a Interface which need to implement and set into **customResponseParamProcessor**, It act like a callback
   * params
     * String fieldName: The processed field 
     * Object domainRow: domain row which get from domain query
     * GsApiResponseProperty propertyDefinition: Definition of the property.
   * example:
   ```groovy
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeInResponse(["nationalIdNumber", "name", "email"])
        definition.addResponseProperty("dateCreated").customResponseParamProcessor = new CustomResponseParamProcessor() {
            @Override
            Object process(String fieldName, Object domainRow, GsApiResponseProperty propertyDefinition) {
                return domainRow[fieldName].format( 'M-d-yyyy' )
            }
        }
        definition.successResponseAsData()
   ```
 
   
6. **successResponseAsData(```def isMapOrList = [:], Integer code = null```):** It's specify what types of response will be, it could be map or List, and we may specify response codes also but it not http code 
   * return: GsApiActionDefinition
   * example:
   ```groovy
        GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
        definition.includeAllThenExcludeFromResponse(["password", "id", "lastUpdated", "dateCreated"])
        definition.successResponseAsData()
   ```

   
7. **addResponseProperty(```String name, String alias = null, String defaultValue = ""```):** We may add response property one after another by this method.
   * return: GsApiResponseProperty
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.addRequestProperty("name")
       definition.addRequestProperty("email")
       definition.addRequestProperty("password")
       definition.addRequestProperty("identification")
       definition.addResponseProperty("uuid")
       definition.successResponseAsData()
   ```

