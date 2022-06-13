1. Create queue -> get URL and ARN
2. IAM policy: sqs:sendMessage -> Resource: sqs_arn
3. Create role for API Gateway, attach policy
4. Create API Gateway
  4.1. Create resource: enqueue -> Create Method: POST
5. Integrate API & SQS: POST method -> Integration type -> AWS service -> eu-central-1 -> SQS. HTTP Method: POST. Path override, add queue path: numbers/queue-name. Execution role -> role from step 3
6. Set integration: Integration request -> HTTP header -> Content-Type, "application/x-www-form-urlencoded". Mapping templates, request body, passthrough: never, add mapping template for application/json: `Action=SendMessage&MessageBody=$input.body`
7. Deploy API, give stage name: v1. URL will be: api_url/v1/enqueue