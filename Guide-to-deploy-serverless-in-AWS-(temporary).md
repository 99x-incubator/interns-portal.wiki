# Guide to deploy serverless in AWS (temporary)

1. deploy serverless code using `sls deploy`
2. set your Role in AWS console Lambda function under the permission tab.
 Lambda -> your function -> configurations -> set Role 
3. set Table access configurations by creating a policy in IAM -> Roles -> create new role -> then add policy by permissions -> create role policy    