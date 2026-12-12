# Cloud Security Incident Response Runbook

## 1. Purpose and scope
This runbook handles suspected S3 public exposure and risky security-group ingress in a simulated AWS account. It follows the NIST incident response lifecycle: preparation, detection and analysis, containment, eradication, and recovery, with lessons learned after the incident.

## 2. Preparation
- Deploy `cloudformation/security-stack.yaml` in a dedicated test AWS account and region.
- Ensure an active AWS CloudTrail trail records management write events and delivers them to the default EventBridge event bus.
- Confirm EventBridge rules are enabled and Lambda execution roles have only the permissions required for this demo.
- If an email was supplied at deployment, confirm the SNS subscription.
- Never place personal, customer, or production data in the demo bucket.
- Record the stack name, region, bucket name, SNS topic ARN, and incident owner.

## 3. Detection
EventBridge watches CloudTrail management API events:
- S3: `PutBucketPolicy`, `PutBucketAcl`, `PutBucketPublicAccessBlock`, `DeletePublicAccessBlock`.
- EC2: `AuthorizeSecurityGroupIngress`.

The alert Lambda publishes the event name, source service, event time, source IP, identity details, and request parameters to SNS. CloudWatch Logs retain Lambda execution output.

## 4. Analysis
1. Open the SNS notification and identify the AWS account, region, event name, timestamp, principal, source IP, and affected resource.
2. Open CloudTrail Event history and locate the matching event.
3. Determine whether the action was approved, accidental, or unauthorized.
4. Check the affected bucket's public-access-block configuration and bucket policy, or inspect the security group's inbound rules.
5. Preserve relevant CloudTrail and CloudWatch Logs evidence. Do not delete logs or change unrelated resources.
6. Escalate suspected credential compromise to the account security owner.

## 5. Containment
### S3 exposure
- The S3 remediation Lambda restores all four S3 Block Public Access settings on the demo bucket.
- If automation fails, use the manual steps below.
- Restrict access to the affected resource while preserving evidence.

### Security group exposure
- The security-group remediation Lambda removes unrestricted IPv4/IPv6 ingress entries that expose SSH (22), RDP (3389), or all protocols.
- Confirm that legitimate administrative access remains available through an approved private network or managed access path.

## 6. Eradication
1. Identify and remove unauthorized bucket policies, ACL grants, or security-group rules after approval.
2. Review the IAM principal that made the change.
3. If credentials may be compromised, disable or rotate the affected access keys and revoke sessions using the organization's approved identity procedure.
4. Review related resources for the same misconfiguration.
5. Do not delete evidence or make destructive changes before the incident owner approves them.

## 7. Recovery
1. Verify S3 Block Public Access is enabled and the bucket policy/ACL is approved.
2. Verify security-group ingress contains only required, approved source ranges and ports.
3. Run application and access tests with the service owner.
4. Monitor CloudTrail, EventBridge, Lambda logs, and SNS notifications for repeat activity.
5. Document the recovery time, actions taken, and remaining risks.

## 8. Manual intervention if automation fails

### S3 manual containment
1. In AWS Console, open S3 and select the affected demo bucket.
2. Open **Permissions → Block public access (bucket settings)**.
3. Select **Edit**, enable all four Block Public Access options, and save.
4. Review **Bucket policy** and **Access control list (ACL)** for unapproved public grants.
5. Do not remove a policy until its owner and business purpose are confirmed.
6. Recheck the bucket configuration and record evidence.

Equivalent AWS CLI command (replace the placeholder with the stack output):
```bash
aws s3api put-public-access-block \
  --bucket YOUR_DEMO_BUCKET_NAME \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Security group manual containment
1. Open EC2 → Network & Security → Security Groups.
2. Select the affected security group identified in the CloudTrail event.
3. Review **Inbound rules**.
4. Remove only unauthorized unrestricted rules, especially SSH/RDP or all-protocol access from `0.0.0.0/0` or `::/0`.
5. Add an approved, narrow source range if remote administration is required.
6. Save and verify application connectivity with the owner.

## 9. Automation failure checklist
- Check Lambda **Monitor → View CloudWatch logs** for exceptions.
- Confirm the EventBridge rule is enabled and its event pattern matches the CloudTrail event.
- Confirm CloudTrail is active and management write events are being recorded.
- Check Lambda resource-based permissions allow `events.amazonaws.com` to invoke the function.
- Check the Lambda execution role for `AccessDenied` errors.
- Check SNS topic subscriptions and confirm email subscriptions.
- Apply manual containment if the incident is active; do not wait for automation to recover.

## 10. Testing and acceptance criteria
- Deploy stack successfully; all resources show `CREATE_COMPLETE`.
- Trigger an S3 public-access-block change on the demo bucket and confirm an SNS alert.
- Confirm the S3 remediation Lambda restores all four protections.
- In a separate disposable test security group, add an unrestricted SSH/RDP test ingress rule and confirm the Lambda removes that entry.
- Confirm approved non-sensitive rules are not removed.
- Save CloudTrail event details, Lambda logs, SNS notification, and before/after configuration screenshots.

## 11. Lessons learned
After each exercise, record the root cause, detection time, containment time, automation success/failure, false positives, and improvements. Review the runbook and IAM permissions regularly.

## Important limitations
- This template assumes CloudTrail management events are already enabled and delivered to EventBridge in the deployment region. CloudTrail is not created by this stack.
- The S3 remediation function intentionally acts only on the bucket created by this stack.
- The security-group remediation function processes only groups tagged `Project=CloudSecurityIncidentResponse`. Its EC2 IAM permissions are broad for demonstration; production deployments should further scope permissions and event matching to approved resources and use change approval.
- EventBridge and Lambda are asynchronous. They do not guarantee zero exposure time. Keep preventive controls enabled.
- Test only in an account and resources you own or are authorized to administer.
