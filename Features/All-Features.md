* GsApiActionDefinition
  * customProcessor   
  * successResponseAsData   
  * includeInResponse   
  * excludeFromResponse   
  * includeAllThenExcludeFromResponse   
  * includeAllPropertyToResponse
  * includeInRequest
  * addRequestProperty
  * excludeFromRequest
  * includeAllThenExcludeFromRequest
  * includeAllPropertyToRequest
  * addRelationalEntityResponse
    * includeInResponse   
    * excludeFromResponse   
    * includeAllThenExcludeFromResponse   
    * includeAllPropertyToResponse
    
    
* GsConfigHolder
  * hostnameWithPort
  * swaggerDefinitionUrl
  * defaultItemsPerPage
  * defaultSortColumn
  * defaultSortOrder
  * defaultResponseKey
  * controllerStartWithDefault
  * controllerCustomUrlRegexDefault
  * defaultFailedMessage
  * invalidRequestDefaultMessage
  * invalidRequestTypeDefaultMessage
  * multipleMatchInDetailsDefaultMessage
  * requiredFieldMissingDefaultMessage
  * invalidFieldDataDefaultMessage
  * requestedConditionEmptyDefaultMessage
  * javaToSwaggerDataType



* GsApiResponseData 
  * failed 
  * failedWithDetails 
  * successMessage 
  * successResponse 
  * successResponseWithTotal 
  * processAPIResponse 
  * toMap 



* GsApiRequestProperty
  * name
  * alias
  * dataType
  * example
  * description
  * defaultValue
  * customProcessor
  * relationalEntity


* GsApiResponseProperty  
  * name
  * alias
  * dataType
  * example
  * description
  * defaultValue
  * customProcessor
  * relationalEntity
  * isRequired
  * errorMessage
  * isTypeCast




* GsRestProcessor  
  * swaggerInit
  * list
  * details
  * create
  * update
  * delete
  * count
  * customProcessor
  * gsBulkUpdate
  * gsBulkDelete



* Conditions & Params  
  * offset
  * max
  * sort
  * order
    * asc
    * desc
  * select
  * count
  * where
  * equal
  * notEqual
  * lessThan
  * lessThanEqual
  * greaterThan
  * greaterThanEqual
  * inList
  * between
  * and
  * or
  * like
  * propertyName
  * orderProperty
  * propertyValue