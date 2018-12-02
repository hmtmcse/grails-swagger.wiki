1. **includeInResponse:**  It will help to include by list
   * params: ```List<String>```
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeInResponse(["nationalIdNumber", "name", "email"])
       definition.successResponseAsData()
   ```
   
2. **excludeFromResponse:** It helpful if we want to exclude properties after add all properties in response
   * params: ```List<String>```
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeAllPropertyToResponse()
       definition.excludeFromResponse(["password", "id", "lastUpdated", "dateCreated"])
       definition.successResponseAsData()
   ```
 
3. **includeAllThenExcludeFromResponse:**
   * params: 
   * return:
   * example:
   
4. **includeAllPropertyToResponse:**
   * params: 
   * return:
5. **customResponseParamProcessor:**
   * params: 
   * return:
6. **successResponseAsData:**
   * params: 
   * return:

