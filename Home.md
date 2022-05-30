To recreate AWS infra from scratch:

1. Add `github-oauth-token` Secret with Github OAuth token, and replicate to the dev-region
2. Add all tokens to bucket `ane-secrets`
3. Install all npm libraries
4. `cdk bootstrap`
5. `npm run build` && `cdk deploy`
6. Create Function URL for Lambda function
   6.1. Create Function URL, allow * Methods, * Headers, * Orgins, no IAM credentials
   6.2. Copy Function URL to Amplify env variables, build again
7. Replicate step 6 for the dev region

Then, deploy the Stack you want:

`cdk deploy PolySubStack`
or
`cdk deploy PolySubStack-dev`