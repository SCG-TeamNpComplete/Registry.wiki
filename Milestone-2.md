Registry Milestone-2

Registry is used by all other Micro-services to log data. Registry has an API through which other Micro-services can log the data. Registry is not considered as Micro-service. Hence we are not running it inside in docker container.

**Registry API**:

**Endpoint**: 
Production URL server: http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:8080/gateway/message/saveData

Test URL Server : http://ec2-35-160-137-157.us-west-2.compute.amazonaws.com:8080/gateway/message/saveData

**HTTP Method**: POST

**Request Parameters**:
*userId: ID of the user logged in*

*reqID: request ID*

*Service ID: ID of Micro-service which invoked the API*


**Example Request Body**
````
    {
       "userId":"tajjjjnmay",
       "reqId":200,
       "serviceId":"Forecast",
    }
````
 
