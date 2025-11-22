# AWS S3 CLI Practice

## Steps Performed

1. Opened AWS CloudShell.

2. Created an S3 bucket:
```
aws s3 mb s3://elpatron-practice-bucket
```
4. Created a test file in CloudShell:
```
echo "This is my S3 practice file" > test.txt
```
5. Uploaded the file to S3:
```
aws s3 cp test.txt s3://elpatron-practice-bucket/
```
6. Verified the upload:
```
aws s3 ls s3://elpatron-practice-bucket/
```
7. Downloaded the file from S3:
```
aws s3 cp s3://elpatron-practice-bucket/test.txt .
```
8. Deleted the file from S3:
```
aws s3 rm s3://elpatron-practice-bucket/test.txt
```
9. Verified the bucket is empty:
```
aws s3 ls s3://elpatron-practice-bucket/
```
10. Deleted the S3 bucket:
```
aws s3 rb s3://elpatron-practice-bucket
```
