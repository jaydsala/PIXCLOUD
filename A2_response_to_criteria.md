# Assignment 2 - Cloud Services Exercises - Response to Criteria

Instructions
------------------------------------------------
- Keep this file named A2_response_to_criteria.md, do not change the name
- Upload this file along with your code in the root directory of your project
- Upload this file in the current Markdown format (.md extension)
- Do not delete or rearrange sections. If you did not attempt a criterion, leave it blank
- Text inside [ ] like [eg. S3 ] are examples and should be removed

Overview
------------------------------------------------

- **Name:** Jayda Salama  
- **Student number:** n12550914  
- **Partner name:** Anton Schlager  
- **Partner student number:** n12538779  
- **Application name:** PixCloud

We implemented this image processing app.  
EC2 instance: i-0476638302323129e

------------------------------------------------

### Core - First data persistence service

- **AWS service name:**  S3
- **What data is being stored?:** Uploaded images and processed image files 
- **Why is this service suited to this data?:** S3 is ideal for storing large, unstructured file data such as images, supporting high durability and easy retrieval.
- **Why is are the other services used not suitable for this data?:**Other services like DynamoDB or RDS are more suited to structured data and not for storing large binary files.
- **Bucket/instance/table name:** a2-group44bucket
- **Video timestamp:** 00:21

- **Relevant files:**
    - aws_services.py

### Core - Second data persistence service

- **AWS service name:**  DynamoDB
- **What data is being stored?:** For user data and image metadata
- **Why is this service suited to this data?:**DynamoDB is ideal for fast, scalable key-value access to metadata.
- **Why is are the other services used not suitable for this data?:**S3 is not good for querying structured data.
- **Bucket/instance/table name:** n12538779-kitties

- **Video timestamp:** 01:15

- **Relevant files:**
    - aws_services.py

### Third data service

- **AWS service name:**  
- **What data is being stored?:** 
- **Why is this service suited to this data?:** 
- **Why is are the other services used not suitable for this data?:** 
- **Bucket/instance/table name:**
- **Video timestamp:**
- **Relevant files:**
    -

### S3 Pre-signed URLs

- **S3 Bucket names:** a2-group44bucket
- **Video timestamp:** 01:59

- **Relevant files:**
    - aws_services.py

### Core - Statelessness

- **What data is stored within your application that is not stored in cloud data services?:** Temporary image files during processing
- **Why is this data not considered persistent state?:** Temporary files are deleted after processing and can be recreated from the original images in S3.
- **How does your application ensure data consistency if the app suddenly stops?:** All persistent data is stored in S3 or the database. Any in-progress processing jobs are restarted from scratch on reboot.
- **Relevant files:**
    - aws_services.py

### Graceful handling of persistent connections

- **Type of persistent connection and use:** 
- **Method for handling lost connections:** 
- **Relevant files:**
    -

### Core - Authentication with Cognito

- **User pool name:** janton-pixcloud
- **How are authentication tokens handled by the client?:** Response to login request sets a cookie containing the token

- **Video timestamp:** 03:11

- **Relevant files:**
    - auth_service.py

### Cognito multi-factor authentication

- **What factors are used for authentication:** 
- **Video timestamp:**
- **Relevant files:**
    -

### Cognito federated identities

- **Identity providers used:**
- **Video timestamp:**
- **Relevant files:**
    -

### Cognito groups

- **How are groups used to set permissions?:** 'admin' users are the only group allowed to delete images 
- **Video timestamp:** 03:48

- **Relevant files:**
    - auth_service.py

### Core - DNS with Route53

- **Subdomain**: a2janton.cab432.com
- **Video timestamp:** 04:17

### Parameter store

- **Parameter names:** /n12550914/pixcloud_aws_access_key_id & /n12550914/pixcloud_aws_secret_access_key
- **Video timestamp:** 04:40

- **Relevant files:**
    - aws_services.py

### Secrets manager

- **Secrets names:** a2/janton
- **Video timestamp:** 05:06

- **Relevant files:**
    - aws_services.py

### Infrastructure as code

- **Technology used:**
- **Services deployed:**
- **Video timestamp:**
- **Relevant files:**
    -

### Other (with prior approval only)

- **Description:**
- **Video timestamp:**
- **Relevant files:**
    -

### Other (with prior permission only)

- **Description:**
- **Video timestamp:**
- **Relevant files:**
    -