## Welcome to Email Pro!

### Architecture

Email Pro's client-facing site is hosted on AWS out of S3 bucket and is accessible at [https://emailpro.email](https://emailpro.email). The backend consists of several Lambda functions, an API Gateway, and DynamoDB tables. 

The project also includes an email receiver for archive management, built with Amazon SES, SNS, and Lambda. 

