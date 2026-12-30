# AWS Lambda — Basic Concepts

## 1. Introduction

Amazon Web Services (AWS) Lambda is a serverless compute service that allows us to run code without provisioning or managing servers.

AWS automatically handles server infrastructure, scaling, and maintenance.

We only need to write our code, configure the function, and define how it should be executed.

## 2. What is Serverless Computing?

Serverless computing is a cloud computing model in which the cloud provider manages the underlying servers.

Serverless does not mean that there are no servers. It means that developers do not have to manage them.

### Benefits of Serverless Computing

- No server provisioning required.
- Automatic scaling.
- Pay based on usage.
- Reduced infrastructure maintenance.
- Faster application development.

## 3. Why Do We Need AWS Lambda?

Suppose we want to execute a small Python script whenever a file is uploaded to an S3 bucket.

Without Lambda, we could use an EC2 instance, but we would need to:

- Launch and configure an EC2 instance.
- Install the required software.
- Maintain the operating system.
- Configure the application to detect new files.
- Pay for the instance while it is running, even when no files are uploaded.

With AWS Lambda, we can simply write the required code and configure S3 as the trigger.

Lambda executes the code when a file is uploaded and stops after completing the execution.

### Why Do We Use AWS Lambda?

**1. No Server Management**

We do not need to launch, configure, or maintain a dedicated server. AWS manages the underlying infrastructure.

**2. Cost Optimization**

Lambda charges primarily based on the number of requests and execution duration, along with allocated memory.

It can be more cost-effective for short and occasional workloads.

**3. Automatic Scaling**

Lambda automatically scales the number of execution environments according to incoming requests, subject to concurrency limits.

**4. Event-Driven Automation**

Lambda automatically executes code when a configured event occurs.

Examples:

- A file is uploaded to S3.
- An API request is received.
- A message arrives in an SQS queue.
- A scheduled event occurs.

**5. Reduced Maintenance**

AWS handles the underlying infrastructure, operating system maintenance, and execution environment.

**6. Faster Development**

Developers can focus on writing application code instead of configuring and maintaining servers.

**7. Easy AWS Service Integration**

Lambda integrates with many AWS services, such as S3, EC2 APIs, DynamoDB, RDS, SNS, and CloudWatch.

### Real-World Example

Suppose an application allows users to upload profile pictures.

Whenever a user uploads an image to S3, Lambda can automatically resize the image and store the processed image in another S3 bucket.

Workflow:

User Uploads Image → S3 Bucket → Lambda Function → Image Processing → Processed Image Stored in S3

This eliminates the need for a dedicated server for image processing.

## 4. What is an AWS Lambda Function?

A Lambda function is a block of code that performs a specific task.

For example:

- Processing images uploaded to S3.
- Sending notifications.
- Processing API requests.
- Automating scheduled tasks.
- Processing database records.

## 5. How AWS Lambda Works

1. An event occurs in an AWS service.
2. The event invokes the Lambda function.
3. Lambda prepares the execution environment if required.
4. Lambda executes the configured code.
5. The function processes the event.
6. The function returns a result or performs a specified action.
7. Execution logs can be stored in Amazon CloudWatch Logs.

### Example

S3 File Upload → Lambda Trigger → Code Execution → Processed File

## 6. Core Components of AWS Lambda

### 6.1 Function

The code that performs a particular task.

### 6.2 Runtime

The runtime provides the environment required to execute the function's code.

Commonly used runtimes include:

- Python
- Node.js
- Java
- .NET
- Ruby

### 6.3 Trigger

A trigger is a configured event source that invokes a Lambda function.

Common triggers include:

- Amazon S3
- Amazon API Gateway
- Amazon DynamoDB Streams
- Amazon SQS
- Amazon SNS
- Amazon EventBridge

### 6.4 Handler

The handler is the entry point of the Lambda function where code execution begins.

Example in Python:

```python
def lambda_handler(event, context):
    return "Hello from AWS Lambda"
```

- `event`: Contains the input data passed to the function.
- `context`: Contains information about the current execution.

### 6.5 Execution Role

An IAM execution role provides permissions to the Lambda function to access other AWS services.

For example, a Lambda function may require permission to:

- Read files from S3.
- Write records to DynamoDB.
- Write logs to CloudWatch.

### 6.6 Memory

Memory is the amount of RAM allocated to the Lambda function.

Increasing memory also increases the CPU capacity available to the function.

### 6.7 Timeout

Timeout defines the maximum duration for which a Lambda function can execute before AWS stops it.

- Default timeout: 3 seconds.
- Maximum timeout: 15 minutes.

### 6.8 Environment Variables

Environment variables allow us to provide configuration values to the function without hardcoding them into the source code.

Examples:

- Database host.
- Database name.
- S3 bucket name.

Sensitive credentials should preferably be stored in AWS Secrets Manager.

## 7. Features of AWS Lambda

- Serverless architecture.
- Automatic scaling.
- Event-driven execution.
- Multiple programming language support.
- Integration with AWS services.
- Monitoring through CloudWatch.
- Pay-per-use pricing.

## 8. AWS Lambda Pricing

AWS Lambda pricing is mainly based on:

- Number of requests.
- Function execution duration.
- Memory allocated to the function.

Additional charges may apply for other AWS services used by the function.

## 9. AWS Lambda vs Amazon EC2

| AWS Lambda | Amazon EC2 |
|---|---|
| Serverless compute service | Virtual server service |
| No server management | Server management required |
| Automatic scaling | Scaling can be configured |
| Maximum 15 minutes per invocation | Suitable for long-running workloads |
| Event-driven execution | Can run continuously |
| Request and duration-based billing | Instance usage-based billing |
| Suitable for short automation tasks | Suitable for continuously running applications |

## 10. Common Use Cases

- Serverless web applications.
- Image and file processing.
- Automated notifications.
- Scheduled automation.
- API backend development.
- Data processing.
- Cloud resource automation.
- Automatically stopping unused EC2 instances through scheduled automation.

## 11. Advantages of AWS Lambda

- Reduced infrastructure management.
- Automatic scaling.
- Lower operational overhead.
- Easy integration with AWS services.
- Cost-effective for suitable event-driven workloads.
- Faster development and deployment.

## 12. Limitations of AWS Lambda

- Maximum execution time of 15 minutes per invocation.
- Cold starts may increase response time.
- Not suitable for every long-running application.
- Requires proper IAM permissions.
- Temporary local storage is limited.

## 13. Important AWS Lambda Terms

- Function: Code that performs a task.
- Runtime: Environment used to execute the code.
- Trigger: Event source that invokes the function.
- Handler: Entry point of the function.
- Execution Role: IAM permissions used by the function.
- Timeout: Maximum execution duration.
- CloudWatch: Service used for logs and monitoring.
- Cold Start: Additional initialization time when Lambda prepares a new execution environment.

## 14. Conclusion

AWS Lambda is a serverless compute service that executes code without requiring developers to manage servers.

It is particularly useful for event-driven applications, automation, file processing, and short-running tasks.

Lambda reduces infrastructure management and allows developers to focus on application logic while AWS manages the underlying infrastructure.
