## Request Property Mapping

1. **includeInResponse** : It will help to include by list
   * params: List<String>
   * return: GsApiActionDefinition
   * example:
   ```groovy
       GsApiActionDefinition definition = new GsApiActionDefinition<Student>(Student)
       definition.includeInResponse(["nationalIdNumber", "name", "email"])
       definition.successResponseAsData()
   ```
2. **excludeFromResponse** :
   * params: 
   * return:
3. **includeAllThenExcludeFromResponse** :
   * params: 
   * return:
4. **includeAllPropertyToResponse** :
   * params: 
   * return:
5. **customResponseParamProcessor** :
   * params: 
   * return:
6. **successResponseAsData** :
   * params: 
   * return:

