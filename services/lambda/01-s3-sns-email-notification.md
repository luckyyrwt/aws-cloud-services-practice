# S3 to SNS Email Notification Using AWS Lambda

## 1. Project Overview

This project demonstrates how to build an automated email notification system using Amazon S3, AWS Lambda, and Amazon SNS.

Whenever a new file is uploaded to an S3 bucket, an event automatically triggers a Lambda function.

The Lambda function extracts the bucket name and uploaded file name, then publishes a notification to an SNS topic. Amazon SNS delivers the notification to the subscribed email address.

### Project Objective

To automate email notifications whenever a new object is uploaded to an Amazon S3 bucket without managing any servers.

## 2. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores uploaded files |
| AWS Lambda | Executes Python code when an S3 event occurs |
| Amazon SNS | Sends email notifications |
| AWS IAM | Manages permissions between AWS services |
| Amazon CloudWatch | Stores Lambda execution logs |

## 3. Project Architecture

```text
             User
               |
               | Uploads a file
               v
          Amazon S3
               |
               | Object Created Event
               v
          AWS Lambda
          (Python Code)
               |
               | Publish Message
               v
          Amazon SNS
               |
               | Email Notification
               v
          User's Email Inbox
```

## 4. Step 1: Create an SNS Topic

1. Open Amazon SNS from the AWS Management Console.
2. Navigate to Topics.
3. Click Create topic.
4. Select Standard as the topic type.
5. Enter the topic name:

```text
s3-upload-notification
```

6. Keep the remaining settings at their default values.
7. Click Create topic.

### SNS Topic ARN

After creating the topic, copy its ARN.

```text
arn:aws:sns:ap-south-1:311141523187:s3-upload-notification
```

This ARN is required in the Lambda Python code and IAM policy.

## 5. Step 2: Create an Email Subscription

1. Open the created SNS topic.
2. Click Create subscription.
3. Select Email as the protocol.
4. Enter your email address.
5. Click Create subscription.
6. Open the confirmation email.
7. Click Confirm subscription.

**Important:** The subscription status must be Confirmed to receive email notifications.

## 6. Step 3: Create an AWS Lambda Function

1. Open AWS Lambda.
2. Click Create function.
3. Select Author from scratch.
4. Enter the following configuration:

| Setting | Value |
|---|---|
| Function name | s3-upload-notifier |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Permissions | Create a new role with basic Lambda permissions |

5. Click Create function.

AWS automatically creates an IAM execution role for the Lambda function.

## 7. Step 4: Configure IAM Permissions

The Lambda function needs permission to publish messages to the SNS topic.

### Steps

1. Open the Lambda function.
2. Navigate to Configuration → Permissions.
3. Click the execution role name.
4. Open the IAM role.
5. Select Add permissions → Create inline policy.
6. Select the JSON editor.
7. Add the following policy:

### IAM Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:311141523187:s3-upload-notification"
        }
    ]
}
```

8. Click Next.
9. Enter the policy name:

```text
Lambda-SNS-Publish-Policy
```

10. Click Create policy.

**Purpose:** This policy allows the Lambda function to publish messages only to the specified SNS topic.

The Lambda execution role also requires basic CloudWatch Logs permissions to create log streams and write logs.

## 8. Step 5: Write Python Code in Lambda

Open the Lambda function and navigate to the Code tab.

Add the following Python code:

### Python Code

```python
import boto3
from urllib.parse import unquote_plus

sns = boto3.client("sns")

def lambda_handler(event, context):

    bucket = event["Records"][0]["s3"]["bucket"]["name"]

    file_name = unquote_plus(
        event["Records"][0]["s3"]["object"]["key"]
    )

    message = f"""
    New File Uploaded Successfully!

    Bucket Name: {bucket}
    File Name: {file_name}
    """

    sns.publish(
        TopicArn="arn:aws:sns:ap-south-1:311141523187:s3-upload-notification",
        Subject="S3 File Upload Notification",
        Message=message
    )

    return {
        "status": "Notification sent successfully"
    }
```

Click Deploy to save the code.

### Code Explanation

- `boto3`: AWS SDK for Python used to interact with AWS services.
- `sns = boto3.client("sns")`: Creates an SNS client.
- `lambda_handler`: Entry point of the Lambda function.
- `event`: Contains information about the S3 event.
- `bucket`: Extracts the S3 bucket name.
- `file_name`: Extracts the uploaded object's name.
- `unquote_plus()`: Decodes URL-encoded characters in the object key.
- `sns.publish()`: Publishes a message to the SNS topic.
- `return`: Returns the execution result.

## 9. Step 6: Create an S3 Bucket

1. Open Amazon S3.
2. Click Create bucket.
3. Enter a globally unique bucket name:

```text
lucky-lambda-sns-2026-unique
```

4. Select the AWS Region:

```text
Asia Pacific (Mumbai) - ap-south-1
```

5. Keep Block Public Access enabled.
6. Keep default encryption enabled.
7. Click Create bucket.

The S3 bucket and Lambda function should be in the same AWS Region for this setup.

## 10. Step 7: Configure S3 Trigger in Lambda

1. Open the Lambda function.
2. Navigate to Function overview.
3. Click Add trigger.
4. Select S3 as the source.
5. Select the bucket:

```text
lucky-lambda-sns-2026-unique
```

6. Choose the event type:

```text
All object create events
```

7. Acknowledge the recursive invocation warning if displayed.
8. Click Add.

AWS automatically configures the required S3 invocation permission for the Lambda function.

**Note:** Do not configure this function to write processed files back into the same bucket with the same object-created trigger. That can cause recursive invocations.

## 11. Step 8: Test the Project

1. Open the S3 bucket.
2. Click Upload.
3. Select a file from your computer.
4. Click Upload.
5. Open your email inbox.

When a new file is uploaded:

1. S3 generates an object-created event.
2. Lambda receives the event.
3. Python code extracts the bucket name and file name.
4. Lambda publishes a message to SNS.
5. SNS sends an email notification.

### Actual Test Result

The following file was uploaded successfully:

```text
Bucket Name: lucky-lambda-sns-2026-unique
File Name: images.jpg
```

The email notification was successfully received in the subscribed email inbox.

### Email Notification Output

**Subject: S3 File Upload Notification**

```text
New File Uploaded Successfully!

Bucket Name: lucky-lambda-sns-2026-unique
File Name: images.jpg
```

<badge color="success">Successfully tested</badge>

The complete S3 → Lambda → SNS workflow worked successfully.

## 12. CloudWatch Monitoring

AWS Lambda integrates with Amazon CloudWatch for monitoring and logging.

To check execution logs:

1. Open the Lambda function.
2. Navigate to Monitor.
3. Click View CloudWatch logs.
4. Open the latest log stream.

CloudWatch helps identify:

- Successful function executions.
- Python errors.
- Permission-related issues.
- Execution duration.

## 13. Resource Cleanup Performed

After successfully testing the project, the following AWS resources were deleted:

| Resource | Name | Status |
|---|---|---|
| S3 Bucket | lucky-lambda-sns-2026-unique | Deleted |
| Lambda Function | s3-upload-notifier | Deleted |
| SNS Topic | s3-upload-notification | Deleted |
| Lambda Execution Role | s3-upload-notifier-role-g4jk37pa | Verify deletion in IAM |

The unused Lambda execution role should also be deleted if it is no longer attached to or used by another function.

**Important:** Other IAM roles belonging to EC2, RDS, Auto Scaling, and other AWS services were not part of this project and should not be deleted as part of its cleanup.

## 14. Key Learning Outcomes

Through this project, I learned:

- Creating and configuring an SNS topic.
- Setting up an email subscription.
- Creating a Lambda function using Python.
- Understanding Lambda event and context parameters.
- Using Boto3 to interact with AWS services.
- Configuring IAM execution roles and permissions.
- Connecting S3 events to Lambda.
- Sending automated email notifications using SNS.
- Monitoring Lambda execution through CloudWatch.
- Creating and cleaning up AWS resources.

## 15. Conclusion

This project demonstrates how AWS serverless services can work together to automate email notifications.

Amazon S3 generates an event when a file is uploaded, AWS Lambda processes the event using Python, and Amazon SNS delivers an email notification.

The solution eliminates the need to manage dedicated servers for this notification workflow.
