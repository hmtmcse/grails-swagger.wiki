1. **includeInResponse(```List<String> fields```):**  It will help to include by list
   * params: ```List<String>```
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeInResponse(["nationalIdNumber", "name", "email"])
       definition.successResponseAsData()
   ```
2. **includeAllPropertyToResponse():**
   * return:
    
3. **excludeFromResponse(```List<String> fields```) :** It helpful if we want to exclude properties after add all properties in response
   * params: ```List<String>```
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeAllPropertyToResponse()
       definition.excludeFromResponse(["password", "id", "lastUpdated", "dateCreated"])
       definition.successResponseAsData()
   ```
 
4. **includeAllThenExcludeFromResponse:** This function basically combination of **includeAllPropertyToResponse:** then **excludeFromResponse:**
   * params: 
   * return:
   * example:
   

5. **customResponseParamProcessor:**
   * params: 
   * return:
6. **successResponseAsData:**
   * params: 
   * return:

