# Plant-Watering-System-
The IoT rule already matches plants/+/moisture, so no backend changes are needed.

Troubleshooting
Problem	Check
No email arrives	Did you confirm the SNS subscription? Check spam.
No SMS arrives	SNS SMS requires an origination identity in many regions (e.g. 10DLC or toll-free in the US), and new accounts start in the SMS sandbox.
Device can't connect	Verify the endpoint, certificate pairing, and that the cert is attached to both the policy and the Thing.
Messages not reaching Lambda	Test the rule from the MQTT test client, then check CloudWatch Logs for the Lambda function.
Readings look wrong	Recalibrate RAW_DRY and RAW_WET.
Cost
For a single device reporting every 30 minutes (~1,500 messages per month), this stays within or very near the AWS Free Tier. SMS is the only meaningful cost; email is free.

Security Notes
Never commit device.pem.crt, private.pem.key, or your Wi-Fi credentials to GitHub. Add them to .gitignore.
The device policy limits each device to connecting as itself and publishing to its own topic.
The Lambda role has least-privilege access to one SNS topic and one DynamoDB table.
Cleanup
aws cloudformation delete-stack --stack-name plant-watering
Certificates created via the CLI are not part of the stack. Detach and delete them separately in the IoT Core console.

Ideas for Extension
Per-user topics or SNS filter policies for multiple owners
A web dashboard using API Gateway and Amazon Timestream
Temperature and humidity sensors for smarter thresholds
An automatic watering pump triggered from Lambda
