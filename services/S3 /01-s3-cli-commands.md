# AWS S3 Bucket Creation Using AWS Console

## 1. Open AWS Management Console

- Log in to AWS Management Console.
- Search for Amazon S3.
- Open the S3 service.

## 2. Create an S3 Bucket

- Click on Create bucket.
- Enter a unique bucket name.
- Select AWS Region: Asia Pacific (Mumbai).
- Region code: ap-south-1.

## 3. Configure Bucket Settings

During bucket creation, configure the following settings:

- ACLs: Enabled.
- Object Ownership: Bucket owner preferred.
- Block Public Access: Unchecked (disabled).
- Bucket Versioning: Disabled.
- Default Encryption: Enabled.

**Note:** Disabling Block Public Access does not automatically make the bucket public. Public access also depends on bucket policies and ACL permissions.

## 4. Create the Bucket

- Review all the settings.
- Click Create bucket.
- The bucket will appear in the S3 bucket list.

## 5. Upload Files to S3

- Open the created bucket.
- Go to the Objects tab.
- Click Upload.
- Click Add files.
- Select files from your computer.
- Click Upload.

## 6. Make an Object Public Using ACL

- Open the S3 bucket.
- Go to the Objects tab.
- Select the uploaded object.
- Click Actions.
- Select Make public using ACL.
- Confirm the action.

The selected object can now be accessed publicly if the bucket settings and permissions allow it.

**Note:** Public access through ACL requires ACLs to be enabled and public access restrictions to allow it. Never make sensitive files public.

## 7. Delete an Object

- Select the object you want to delete.
- Click Delete.
- Confirm the deletion.

## 8. Delete the S3 Bucket

- First, delete all objects inside the bucket.
- Go back to the S3 bucket list.
- Select your bucket.
- Click Delete.
- Enter the bucket name to confirm deletion.

## Important Notes

- S3 is an object storage service provided by AWS.
- A bucket is used to store objects such as images, documents and files.
- Bucket names must be globally unique.
- ACLs are used to manage object and bucket access permissions.
- Block Public Access helps prevent unwanted public access.
- Never upload AWS access keys or private `.pem` files to a public bucket.
- Deleting objects and buckets is a destructive operation.
