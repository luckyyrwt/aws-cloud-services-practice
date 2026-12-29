# AWS S3 Operations Using AWS CLI

## 1. Create an IAM User
 
Before configuring AWS CLI, create an IAM user in AWS instead of using the root account.

### Steps:

1. Open AWS Management Console.
2. Search for IAM.
3. Open Users.
4. Click Create user.
5. Enter a username.
6. Create the user.

## 2. Give S3 Permissions to IAM User

1. Open the newly created IAM user.
2. Go to Permissions.
3. Click Add permissions.
4. Select Attach policies directly.
5. Search for `AmazonS3FullAccess`.
6. Select the policy.
7. Click Add permissions.

**Note:** AmazonS3FullAccess provides full access to S3. It is suitable for temporary learning practice but is broader than required for production environments.

## 3. Create Access Keys

1. Open the IAM user.
2. Go to Security credentials.
3. Find Access keys.
4. Click Create access key.
5. Select Command Line Interface (CLI).
6. Confirm the recommendation.
7. Create the access key.
8. Save the Access Key ID and Secret Access Key securely.

**Important:**
- Never use root account access keys for regular CLI practice.
- Never share your access keys.
- Never upload credentials to GitHub.

## 4. Install AWS CLI on Windows

Download AWS CLI for Windows from the official AWS website:

https://aws.amazon.com/cli/

Install AWS CLI and open Command Prompt.

Check the installed version:

```cmd
aws --version
```

This command displays the installed AWS CLI version.

## 5. Configure AWS CLI

```cmd
aws configure
```

This command connects AWS CLI with your AWS account credentials.

Enter the following details:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format

Example:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: ap-south-1
Default output format: json
```

**Note:** AWS CLI stores the default credentials in the local AWS credentials file. Never share this file.

## 6. List All S3 Buckets

```cmd
aws s3 ls
```

Displays all S3 buckets available in your AWS account.

## 7. Create an S3 Bucket

```cmd
aws s3 mb s3://bucket-name --region region-name
```

Creates a new S3 bucket in the specified AWS region.

Example:

```cmd
aws s3 mb s3://my-bucket-123 --region ap-south-1
```

- `mb` = Make Bucket.
- `--region` = Specifies AWS region.

## 8. List Objects Inside a Bucket

```cmd
aws s3 ls s3://bucket-name
```

Displays all objects stored inside the specified bucket.

## 9. Upload a File to S3

```cmd
aws s3 cp filename s3://bucket-name
```

Uploads a file from the local computer to an S3 bucket.

- `cp` = Copy.
- First argument = Source file.
- Second argument = Destination bucket.

## 10. Upload a File With Spaces in Its Name

```cmd
aws s3 cp "file name.txt" s3://bucket-name
```

Uploads a file whose name contains spaces.

Use double quotation marks around filenames containing spaces.

## 11. Upload a File Using Relative Path

```cmd
aws s3 cp ./filename s3://bucket-name
```

Uploads a file using its relative path from the current directory.

`./` represents the current directory.

## 12. Upload a Folder to S3

```cmd
aws s3 cp ./folder-name s3://bucket-name/folder-name --recursive
```

Uploads all files and subfolders from the local folder to the specified S3 prefix.

- `--recursive` = Copies all files and subfolders.

## 13. Upload Folder Contents to Bucket Root

```cmd
aws s3 cp ./folder-name s3://bucket-name --recursive
```

Uploads the contents of the local folder directly to the root of the S3 bucket.

## 14. Delete an Object From S3

```cmd
aws s3 rm s3://bucket-name/object-name
```

Deletes a specific object from the S3 bucket.

- `rm` = Remove.

**Warning:** This is a destructive operation.

## 15. Delete an Empty S3 Bucket

```cmd
aws s3 rb s3://bucket-name
```

Deletes an empty S3 bucket.

- `rb` = Remove Bucket.

## 16. Delete a Bucket With Its Objects

```cmd
aws s3 rb s3://bucket-name --force
```

Attempts to delete the bucket and its current objects.

**Note:** Versioned objects and other deletion restrictions may require additional cleanup.

## 17. Windows CMD Commands

### Display Files and Folders

```cmd
dir
```

Displays files and folders in the current directory.

### Change Directory

```cmd
cd folder-name
```

Moves into the specified folder.

### Move to Parent Directory

```cmd
cd ..
```

Moves one level back to the parent directory.

### View Command History

```cmd
doskey /history
```

Displays previously executed commands in the current CMD session.

## Important Notes

- AWS CLI allows users to manage AWS services through commands.
- IAM users provide separate identities and permissions.
- Access keys are used to authenticate AWS CLI requests.
- `ls` lists buckets and objects.
- `mb` creates an S3 bucket.
- `cp` uploads or copies files.
- `rm` deletes objects.
- `rb` removes buckets.
- Use `--recursive` when uploading folders.
- Never share AWS credentials or private keys.
- Always verify before performing deletion operations.
