# Security Hub Compliance Scan Report

## Summary
- Total Checks: 1
- Passed: 0 (0%)
- Failed: 1 (100%)

## Failed Checks

### 1. AWS Config should be enabled and use the service-linked role for resource recording
- **Control ID:** Config.1  
- **Severity:** CRITICAL  
- **Status:** FAILED  
- **Region:** us-east-1  
- **Account ID:** 686699774218  

**Description:**  
This control checks whether AWS Config is enabled in your account in the current AWS Region, records all relevant resources, and uses the service-linked AWS Config role.

**Reason for Failure:**  
- AWS Config is not enabled  
- Configuration recorder is turned off  

**Compliance Standard:**  
- CIS AWS Foundations Benchmark v1.2.0 (2.5)  

---

## Remediation Plan

### Fix: Enable AWS Config with Proper Settings

**Steps:**

1. Go to AWS Console → AWS Config  
2. Click **Get started** (if not already enabled)  
3. Configure:
   - Resource recording: **Record all resources**
   - IAM Role: **Use service-linked role (recommended)**  
4. Enable the configuration recorder  
5. Set up an S3 bucket for configuration snapshots  
6. Save and start recording  

**CLI Alternative:**
```bash
aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::686699774218:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig \
  --recording-group allSupported=true,includeGlobalResourceTypes=true

aws configservice start-configuration-recorder \
  --configuration-recorder-name default

# Submit