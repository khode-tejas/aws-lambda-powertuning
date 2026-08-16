# CRUD Serverless Microservice + Power Tuning + Load Testing API

## Overview And High Level Design

High Level Design.
![High Level Design](./images/high-level-design.jpg)

This repository demonstrates a serverless microservice built using Amazon API Gateway, AWS Lambda, and Amazon DynamoDB. The API exposes a POST endpoint that invokes a Lambda function, and the Lambda function performs DynamoDB operations based on the request payload.

The project extends the basic serverless architecture by adding AWS Lambda Power Tuning and Postman load testing to analyze how Lambda memory configuration impacts compute power, latency, throughput, and cost.

The goal is not only to build a working serverless API, but also to measure and optimize its performance using real test results.

The POST method on the DynamoDBManager resource supports the following DynamoDB operations:

* Create, update, and delete an item.
* Read an item.
* Scan an item.

The request payload you send in the POST request identifies the DynamoDB operation and provides necessary data. For example:

The following is a sample request payload for a DynamoDB create item operation:

```json
{
    "operation": "create",
    "tableName": "lambda-apigateway",
    "payload": {
        "Item": {
            "id": "1",
            "name": "Bob"
        }
    }
}
```
The following is a sample request payload for a DynamoDB read item operation:
```json
{
    "operation": "read",
    "tableName": "lambda-apigateway",
    "payload": {
        "Key": {
            "id": "1"
        }
    }
}
```

## Setup

### Create Custom Policy 

Create a custom policy for least privilege

1. Open policies page in the IAM console
2. Click "Create policy" on top right corner
3. In the policy editor, click JSON, and paste the following 

![Create policy](./images/create-policy.jpg)

```json
{
    "Version": "2012-10-17",
    "Statement": [
    {
      "Sid": "Stmt1428341300017",
      "Action": [
        "dynamodb:DeleteItem",
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:UpdateItem"
      ],
      "Effect": "Allow",
      "Resource": "*"
    },
    {
      "Sid": "",
      "Resource": "*",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Effect": "Allow"
    }
    ]
    }
```
4. Give name "lambda-custom-policy", and click "Create policy" on bottom right

### Create Lambda IAM Role 

Create the execution role that gives your function permission to access AWS resources.

To create an execution role

1. Open the roles page in the IAM console.
2. Choose Create role.
3. Create a role with the following properties.
    * Trusted entity type – AWS service, then select Lambda from Use case
    * Permissions – In the Permissions policies page, in the search bar, type lambda-custom-policy. The newly created policy should show up. Select it, and click Next.

    ![Create IAM role](./images/create-lambda-role.jpg)

    * Role name – **lambda-apigateway-role**.
    * Click "Create role"



### Create Lambda Function

**To create the function**
1. Click "Create function" in AWS Lambda Console

![Create function](./images/create-lambda.jpg)

2. Select "Author from scratch". Use name **LambdaFunctionOverHttps** , select **Python 3.13** as Runtime. Under Permissions, click the arrow beside "Change default execution role", then "use an existing role" and select **lambda-apigateway-role** that we created, from the drop down

3. Click "Create function"

![Lambda basic information](./images/lambda-basic-info.jpg)

4. Replace the boilerplate coding with the following code snippet and click "Deploy"

**Example Python Code**
```python
from __future__ import print_function
import boto3
import json

print('Loading function')


def lambda_handler(event, context):
    '''Provide an event that contains the following keys:

      - operation: one of the operations in the operations dict below
      - tableName: required for operations that interact with DynamoDB
      - payload: a parameter to pass to the operation being performed
    '''
    #print("Received event: " + json.dumps(event, indent=2))

    operation = event['operation']

    if 'tableName' in event:
        dynamo = boto3.resource('dynamodb').Table(event['tableName'])

    operations = {
        'create': lambda x: dynamo.put_item(**x),
        'read': lambda x: dynamo.get_item(**x),
        'update': lambda x: dynamo.update_item(**x),
        'delete': lambda x: dynamo.delete_item(**x),
        'list': lambda x: dynamo.scan(**x),
        'echo': lambda x: x,
        'ping': lambda x: 'pong'
    }

    if operation in operations:
        return operations[operation](event.get('payload'))
    else:
        raise ValueError('Unrecognized operation "{}"'.format(operation))
```
![Lambda Code](./images/lambda-code-paste.jpg)

### Test Lambda Function

Let's test the newly created function. We haven't created DynamoDB and the API yet, so we'll do a sample echo operation. The function should output whatever input is passed.
1. Click the "Test" tab right beside "Code" tab

2. Give "Event name" as echotest

3. Paste the following JSON into the event. The field "operation" dictates what the lambda function will perform. In this case, it'd simply return the payload from input event as output. Click "Save" to save
```json
{
    "operation": "echo",
    "payload": {
        "somekey1": "somevalue1",
        "somekey2": "somevalue2"
    }
}
```
3. Click "Test", and it will execute the test event. You should see the output in the console

![Execute test event](./images/execute-test.jpg)

All set to create DynamoDB table and an API using lambda as backend!

### Create DynamoDB Table

Create the DynamoDB table that the Lambda function uses.

**To create a DynamoDB table**

1. Open the DynamoDB console.
2. Choose "tables" from left pane, then click "Create table" on top right.
3. Create a table with the following settings.
   * Table name – lambda-apigateway
   * Partition key – id (string)
4. Choose "Create table".

![create DynamoDB table](./images/create-dynamo-table.jpg)


### Create API

**To create the API**
1. Go to API Gateway console
2. Click Create API
3. Scroll down and select "Build" for REST API
4. Give the API name as "DynamoDBOperations", keep everything as is, click "Create API"

![Create REST API](./images/create-new-api.jpg)

5. Each API is collection of resources and methods that are integrated with backend HTTP endpoints, Lambda functions, or other AWS services. Typically, API resources are organized in a resource tree according to the application logic. At this time you only have the root resource, but let's add a resource next. Click "Create Resource"

6. Input "DynamoDBManager" in the Resource Name. Click "Create Resource"

![Create resource](./images/create-resource-name.jpg)

7. Let's create a POST Method for our API. With the "/dynamodbmanager" resource selected, click "Create Method". 

![Create resource method](./images/create-method-1.jpg)

8. Select "POST" from drop down.

9. Integration type should be pre-selected as "Lambda function". Select "LambdaFunctionOverHttps" function that was created earlier. As we start typing the name, the function name will show up. Select the function, scroll down and click "Create method". 

![Create lambda integration](./images/create-lambda-integration.jpg)

API-Lambda integration is done!

### Deploy the API

In this step, you deploy the API that you created to a stage called prod.

1. Click "Deploy API" on top right

2. Now it is going to ask about a stage. Select "[New Stage]" for "Stage". Give "Prod" as "Stage name". Click "Deploy"

![Deploy API to Prod Stage](./images/deploy-api-2.jpg)

3. We're all set to run our solution! To invoke our API endpoint, we need the endpoint url. In the "Stages" screen, expand the stage "Prod", keep expanding till we see "POST", select "POST" method, and copy the "Invoke URL" from screen

![Copy Invoke Url](./images/copy-invoke-url.jpg)


### Running solution

1. The Lambda function supports using the create operation to create an item in your DynamoDB table. To request this operation, use the following JSON:

```json
{
    "operation": "create",
    "tableName": "lambda-apigateway",
    "payload": {
        "Item": {
            "id": "1234ABCD",
            "number": 5
        }
    }
}
```
2. To execute API from local machine, we are going to use Postman and Curl command. You can choose either method based on your convenience and familiarity. 
    * To run this from Postman, select "POST" , paste the API invoke url. Then under "Body" select "raw" and paste the above JSON. Click "Send". API should execute and return "HTTPStatusCode" 200.

    ![Execute from Postman](./images/create-from-postman.jpg)

    * To run this from terminal using Curl, run the below
    ```
    $ curl -X POST -d "{\"operation\":\"create\",\"tableName\":\"lambda-apigateway\",\"payload\":{\"Item\":{\"id\":\"1\",\"name\":\"Bob\"}}}" https://$API.execute-api.$REGION.amazonaws.com/prod/DynamoDBManager
    ```   
3. To validate that the item is indeed inserted into DynamoDB table, go to Dynamo console, select "lambda-apigateway" table, select "Explore table items" button from top right, and the newly inserted item should be displayed.

![Dynamo Item](./images/dynamo-item.jpg)

![Dynamo Itemshow](./images/dynamo-show-item.jpg)

4. To get all the inserted items from the table, we can use the "list" operation of Lambda using the same API. Pass the following JSON to the API, and it will return all the items from the Dynamo table

```json
{
    "operation": "list",
    "tableName": "lambda-apigateway",
    "payload": {
    }
}
```
![List Dynamo Items](./images/dynamo-item-list.jpg)

We have successfully created a serverless API using API Gateway, Lambda, and DynamoDB!

## Lambda Power Tuning

AWS Lambda Power Tuning was used to evaluate different Lambda memory configurations and understand the trade-off between cost, speed, and balanced performance.

The tuning workflow was deployed from the AWS Serverless Application Repository and executed through AWS Step Functions. The function was tested with multiple memory values:

- 128 MB
- 256 MB
- 512 MB
- 1024 MB

The goal was to avoid guessing the best memory configuration and instead use execution data to make an evidence-based decision.

## Creating Lambda Power Tuning

To run memory benchmarks, I deployed **AWS Lambda Power Tuning** from the AWS Serverless Application Repository. After selecting `aws-lambda-power-tuning`, I acknowledged the required IAM role creation and deployed the application.

This created a Step Functions state machine that executed the Lambda function across multiple memory configurations such as 128 MB, 256 MB, 512 MB, and 1024 MB. The output helped compare execution time, cost, and performance trade-offs.

The workflow was executed using AWS Step Functions.

![Step Functions Execution Graph](./images/stepfunctions-execution-graph.png)

The tuning result showed that **512 MB** was the best configuration for both cost and execution time in this run.

![AWS Lambda Power Tuning Results](./images/lambda-power-tuning-results.png)

The execution output included the recommended memory value, estimated cost, execution duration, and visualization link.

![Power Tuning Input and Output](./images/power-tuning-input-output.png)

### Power Tuning Summary

| Metric | Result |
|---|---:|
| Best cost | 512 MB |
| Best time | 512 MB |
| Worst cost | 128 MB |
| Worst time | 128 MB |
| Strategy used | Cost |
| Memory values tested | 128, 256, 512, 1024 |

### Key Observation

The result shows that the lowest memory setting is not always the best option. In this test, 128 MB had the worst cost and worst time, while 512 MB provided the best balance for this workload.

This supports the main idea of the project: Lambda performance tuning should be based on real execution data, not guesswork.

## Postman Load Testing

Postman was used to load test the API Gateway endpoint before and after increasing the Lambda memory. The goal was to measure how memory allocation impacts API latency, throughput, and reliability.

### Test Setup

1. Open Postman and create a new collection.
2. Add a new request inside the collection.
3. Change the request method from `GET` to `POST`.
4. Paste the API Gateway Invoke URL.
5. Go to **Body → raw → JSON** and add the request payload.
6. Save the request.
7. Run the collection using **Performance** mode.
8. Select:
   - Load profile: `Ramp up`
   - Virtual users: `10`
   - Test duration: `2 minutes`
9. Run the same test before and after changing Lambda memory.

> **Note:** I used **10 virtual users** as a controlled starting point because it creates enough concurrent traffic to observe latency, throughput, and error behavior without overwhelming the test environment. This makes it easier to compare the 128 MB and 1024 MB Lambda configurations under the same repeatable load.

### Postman Request Payload

```json
{
  "operation": "list",
  "tableName": "lambda-apigateway",
  "payload": {}
}

```
### Baseline Test: Lambda at 128 MB

The first Postman load test was executed with the Lambda function configured at **128 MB** memory. This served as the baseline test to measure the initial performance of the API Gateway → Lambda → DynamoDB microservice before any memory optimization.

At this configuration, the API handled the requests successfully with **0% errors**, but the average response time was higher and the throughput was lower compared to the optimized run.

![Postman Load Test - 128 MB Lambda](./images/postman-before-128mb.png)

### Optimized Test: Lambda at 1024 MB

The second Postman load test was executed after increasing the Lambda function memory to **1024 MB**. This test used the same API endpoint, request payload, virtual users, and test duration as the baseline test.

After increasing the memory, the Lambda function had more compute power available, which helped the API process requests faster. The results showed lower response time.

![Postman Load Test - 1024 MB Lambda](./images/postman-after-1024mb.png)

### Postman Load Test Observation

| Metric | Baseline Test: 128 MB | Optimized Test: 1024 MB | Observation |
|---|---:|---:|---|
| Total requests | 2,671 | 9,403 | The API handled more than 3x requests after increasing memory. |
| Requests/second | 22.21 req/s | 78.14 req/s | Throughput improved significantly with higher Lambda memory. |
| Average response time | 322 ms | 86 ms | Average latency reduced by around 73%. |
| P90 response time | 372 ms | 99 ms | 90% of requests completed much faster after tuning. |
| P95 response time | 413 ms | 109 ms | High-percentile latency improved noticeably. |
| P99 response time | 582 ms | 162 ms | Worst-case response times were much lower at 1024 MB. |
| Error rate | 0.00% | 0.00% | Both tests completed successfully without errors. |
| Failure rate | 0.00% | 0.00% | No failed requests were observed in either test. |
| Peak CPU usage | 46.0% | 26.8% | CPU usage was lower during the optimized run. |
| Peak memory usage | 17.7% | 15.9% | Memory usage remained stable in both tests. |

### Summary

Increasing Lambda memory from **128 MB to 1024 MB** improved the average response time from **322 ms to 86 ms** and increased throughput from **22.21 req/s to 78.14 req/s**. The API handled more traffic while maintaining a **0% error rate**, showing that the higher memory configuration provided better performance and reliability for this workload.

## Cleanup

Let's clean up the resources we have created for this lab.


### Cleaning up DynamoDB

To delete the table, from DynamoDB console, select the table "lambda-apigateway", then on top right , click "Actions", then "Delete table"

To delete the Lambda, from the Lambda console, select lambda "LambdaFunctionOverHttps", click "Actions", then click Delete 

To delete the API we created, in API gateway console, under APIs, select "DynamoDBOperations" API, click "Delete"
