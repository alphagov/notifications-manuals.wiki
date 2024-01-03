**Overview**  
The Lambda function checks the percentage value from the DynamoDB table and routes traffic accordingly. The Terraform scripts are used to set up the DynamoDB table and insert initial values.

**Initial Traffic Percentage Configuration:**

The initial setup of the traffic percentage is done via the Terraform script (aws_dynamodb_table_item resource). Updating Traffic Percentages To update the traffic percentage:

**Edit Terraform Variable:**

Open the Terraform configuration file.
Locate the aws_dynamodb_table_item resource named ecs_traffic_percentage in the tfvars file.

Update the item attribute, specifically the "Percentage" value. 
Set it to the desired percentage (e.g., "0.5" for 0.5%). 
Apply Changes with Terraform using concourse, you will need to run the notify-infra and also document-download-infra if you change these.

Terraform will update the DynamoDB item with the new percentage. Verify in AWS Console:

Optionally, verify the update in the AWS DynamoDB console under the specified table. 

**Notes** 

The Lambda function reads the percentage value and refreshes it based on the interval defined in the script (default 30 seconds).

The percentage value is a float number between 0 and 100, where 0.1 represents 0.1% of the traffic. 

Ensure your AWS Lambda function has the necessary permissions to read from the DynamoDB table. Troubleshooting 

**Lambda Function Not Updating:**

Check CloudWatch logs for any errors. 
Ensure the Lambda function has the correct IAM role and permissions. 

**Traffic Not Routing as Expected:**
Verify the percentage value in DynamoDB. Check the Lambda function logic for handling the percentages.