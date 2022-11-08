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

Sensor:
- One of the example sensors, watch_s3, watches the hooli-demo s3 bucket for a file called customers.txt. To touch this file and force a run, execute `jobs/touch_s3_file.py`. You should have a `user-cloud-admin` s3 profile configured for this to work. 
- To run the branch locally, you'll want to update the sensor resource to use this profile:

```
# remove 
# s3 = boto3.client('s3', region_name = self._region_name)
# replace with 
dev = boto3.session.Session(profile_name = 'user-cloud-admin')
s3 = dev.client('s3', region_name = self._region_name)
```

Branching Locally:
- To test the branch deployment locally, run `export DAGSTER_CLOUD_IS_BRANCH_DEPLOYMENT=1` prior to launching dagit. You can get secrets from the Kubernetes cluster following the instructions at: `github.com/dagster/internal/tree/master/python_modules/purina/README.md`. 

