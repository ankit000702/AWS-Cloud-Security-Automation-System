# Cloud Security Incident Response with Automated Alerting

A CloudFormation demo that creates:
- An S3 bucket with weakened Block Public Access settings (no public policy and no real data).
- An SNS topic for alerts.
- An EventBridge-to-Lambda alerting path for selected S3 and EC2 API events.
- An S3 remediation Lambda that restores all four public-access-block settings on the demo bucket.
- A security-group remediation Lambda that removes unrestricted ingress entries for SSH, RDP, or all protocols.

## Prerequisite
An active CloudTrail trail must record management write events and deliver them to the default EventBridge event bus in the deployment region. This stack does not create a CloudTrail trail.

## Deploy
1. Open AWS CloudFormation in your chosen region.
2. Choose **Create stack → With new resources (standard)**.
3. Upload `cloudformation/security-stack.yaml`.
4. Optionally enter an email address for SNS notifications.
5. Acknowledge that CloudFormation may create IAM resources, then create the stack.
6. Wait for `CREATE_COMPLETE`. If you entered an email, confirm the SNS subscription.
7. Open the stack **Outputs** tab and copy the demo bucket name.

## Test S3 alert and remediation
Use only the demo bucket output. The following command removes its bucket-level public-access-block configuration, causing a CloudTrail event; the Lambda should restore all four protections.

```bash
aws s3api delete-public-access-block --bucket YOUR_DEMO_BUCKET_NAME
```

Then inspect:
- SNS email (if subscribed).
- Lambda `CloudSecurity-Alert` CloudWatch Logs.
- Lambda `CloudSecurity-S3-Remediation` CloudWatch Logs.
- S3 → bucket → Permissions → Block public access.

## Test security-group remediation
Use a separate disposable test security group in a test VPC and add the tag `Project=CloudSecurityIncidentResponse`. The Lambda ignores groups without this exact tag. Do not test against a production group. Add a temporary unrestricted SSH/RDP ingress entry only if your lab instructions explicitly authorize it, then verify that the remediation Lambda removes that matching entry. Remove the tag or delete the test group afterward.

## Clean up
Delete the CloudFormation stack after testing. If deletion is blocked, inspect stack events and remove only resources that are safe to remove. Keep any evidence required for your assignment before cleanup.

See `documentation/incident-response-runbook.md` for lifecycle procedures, manual intervention, failure handling, and acceptance criteria.
