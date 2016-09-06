# Guide to deploy serverless in AWS with DyanamoDB

1. deploy serverless code using `````sls deploy`````
2. set Table access configurations by creating a policy in IAM service -> Roles -> create new role 
3. then add policy by permissions -> create role policy -> select custom policy
4. there you should add this code to where TABLE_NAME should be the name of the table you created in dyanamoDB service and REGION where you hosted your DyanamoDB.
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

5. set your Role in AWS console Lambda function under the permission tab.

Lambda services -> (your lambda function) -> configurations -> set Role(the role you created earlier choose from existing roles)

finally, you can test your end points :tada:  