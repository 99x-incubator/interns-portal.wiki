# Guide to deploy serverless in AWS with DyanamoDB

*  deploy serverless code using `````sls deploy`````
*  set Table access configurations by creating a policy in IAM service -> Roles -> create new role 
*  then add policy by permissions -> create role policy -> select custom policy
*  paste this code in empty field and remember to replace TABLE_NAME with the name of the table you created in dyanamoDB service and REGION where you hosted your DyanamoDB.
`````
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "dynamodb:DeleteItem",
                "dynamodb:GetItem",
                "dynamodb:PutItem",
                "dynamodb:Query",
                "dynamodb:Scan",
                "dynamodb:UpdateItem"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:dynamodb:REGION:*:table/TABLE_NAME"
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
`````
then click apply policy.

* Then go to Lambda services -> (your lambda function) -> configurations -> set Role(the role you created earlier choose from existing roles)

finally, you can test your end points :tada:  