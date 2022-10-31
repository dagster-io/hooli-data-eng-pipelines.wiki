While this example runs locally with no dependencies, the branch and production deployments require Snowflake and S3.

Snowflake:
- All branch deployments hit the Snowflake Database: DEMO_DB2_BRANCH
- The code executes as the DEMO user, with creds stored as secrets in the hooli-user Kubernetes cluster 
- The code will create the necessary tables, but the schemas must exist: analytics, raw_data, forecasting
- Prod hits the Snowflake Database: DEMO_DB2

S3:
- Prod hits the bucket hooli-demo which lives inside the user-cloud sub-account
- Branch deployments hit the bucket hooli-demo-branch which lives inside the user-cloud sub-account
- S3 authentication happens in the Kubernetes cluster using secrets. Currently s3 requests execute as the hooli-demo user defined in the main elementl account, and the appropriate cross-account grants have been given to the s3 bucket and user permissions.

