# Cloud Lab 5 — AWS Database Options

This folder contains screenshots documenting the setup of the AWS resources and application for the database options lab.

## 1. Security group

Created `aws-database-options-security-group` with inbound rules for SSH (port `22`) and Custom TCP ports `8000` and `5173`, along with its outbound rule.

![alt text](images/01-security-group.png)

## 2. EC2 instance

Launched `aws-database-options-lab-instance` and attached `aws-database-options-security-group`. The instance is shown in the *Running* state.

![Running EC2 instance](images/02-ec2-running.png)

## 3. S3 bucket

Created the `clab-imagestore-…` bucket. The screenshot shows its **Permissions** tab, including the public access settings and bucket policy.

![alt text](images/03-s3-bucket.png)

## 4. Amazon RDS database

Created the `aws-dbo-sql` RDS DB instance. It is shown in the *Available* state with its endpoint visible.

![RDS DB instance and endpoint](images/04-rds-sql.png)

## 5. Amazon Aurora cluster

Created the `aws-dbo-aurora` cluster. It is shown in the *Available* state with its writer and reader endpoints visible.

![Aurora cluster endpoints](images/05-aurora-cluster.png)

## 6. DynamoDB table

Created the `posts` DynamoDB table with `post_id` as its partition key. The table is shown in the *Active* state.

![DynamoDB posts table](images/06-dynamodb-table.png)

## 7. Start the application

Started the application on the EC2 instance with `npm start`.

![Application started in the EC2 terminal](images/07-app-start.png)

Opened the application in a browser at `http://<Public_IP_of_EC2>:5173`.

![Application in browser](images/08-app-browser.png)

## 8. Final infrastructure

This collage summarizes the EC2 instance, security group, RDS and Aurora databases, DynamoDB table, and S3 bucket used for the lab.

![Final infrastructure collage](images/09-final-infrastructure.png)

## 9. Application signup and post

The application screenshot shows the signup or login page and a sample post.

![Application signup or login and sample post](images/10-signup-post.png)
