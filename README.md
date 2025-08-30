# Lambda Drift Detection Infrastructure

A comprehensive AWS solution for automatically detecting and remediating CloudFormation stack drift, specifically designed to maintain compliance for IAM roles and Security Groups.

## Overview

This project provides an automated drift detection and remediation system for AWS CloudFormation stacks. It uses AWS Lambda functions to continuously monitor your infrastructure for configuration drift and automatically restore resources to their expected state when deviations are detected.

## Features

- **Automated Drift Detection**: Monitors CloudFormation stacks for configuration drift
- **Security Group Remediation**: Automatically restores security group rules to approved configurations
- **IAM Instance Profile Management**: Ensures EC2 instances maintain approved IAM instance profiles
- **Real-time Monitoring**: Uses CloudWatch Events to trigger drift detection
- **Comprehensive Logging**: Detailed logging for audit trails and troubleshooting

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   CloudWatch    │───▶│   Lambda         │───▶│  CloudFormation │
│   Events        │    │   Function       │    │  Stack          │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌──────────────────┐
                       │   AWS Services   │
                       │   (IAM, EC2)     │
                       └──────────────────┘
```

## Prerequisites

- AWS CLI configured with appropriate permissions
- Python 3.8 or higher
- AWS CloudFormation stack deployed
- IAM roles with necessary permissions for:
  - CloudFormation drift detection
  - EC2 security group management
  - IAM instance profile management

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "Lambda Drift Detection Infrastructure"
   ```

2. **Deploy the CloudFormation stack**:
   ```bash
   aws cloudformation deploy \
     --template-file infrastrcuture/sample-cloudformation.yaml \
     --stack-name your-stack-name \
     --parameter-overrides VpcId=vpc-xxxxxxxxx InstanceType=t2.small
   ```

3. **Configure the Lambda function**:
   - Update the `STACK_NAME` variable in `runtime/detected_drift.py`
   - Set the `role_name` environment variable in your Lambda function

## Configuration

### Environment Variables

- `role_name`: The IAM role name to use for drift detection operations

### Lambda Function Settings

- **Runtime**: Python 3.8+
- **Timeout**: 5 minutes (recommended)
- **Memory**: 128 MB (minimum)

### Supported Resource Types

Currently, the system supports drift detection and remediation for:

1. **AWS::EC2::SecurityGroup**
   - Restores approved ingress rules (SSH on port 22, HTTP on port 80)
   - Removes unauthorized security group rules

2. **AWS::EC2::Instance** (IAM Instance Profile)
   - Ensures EC2 instances maintain approved IAM instance profiles
   - Automatically associates/disassociates instance profiles as needed

## Usage

### Manual Drift Detection

You can manually trigger drift detection by invoking the Lambda function:

```bash
aws lambda invoke \
  --function-name your-drift-detection-function \
  --payload '{}' \
  response.json
```

### Automated Monitoring

Set up CloudWatch Events to automatically trigger drift detection:

```yaml
# CloudWatch Events Rule
{
  "source": ["aws.cloudformation"],
  "detail-type": ["CloudFormation Stack Status Change"],
  "detail": {
    "stack-name": ["your-stack-name"],
    "status-details": ["UPDATE_COMPLETE", "CREATE_COMPLETE"]
  }
}
```

## Security Considerations

### IAM Permissions

The Lambda function requires the following IAM permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudformation:DetectStackDrift",
        "cloudformation:DescribeStackDriftDetectionStatus",
        "cloudformation:DescribeStackResourceDrifts"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSecurityGroups",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:DescribeIamInstanceProfileAssociations",
        "ec2:AssociateIamInstanceProfile",
        "ec2:DisassociateIamInstanceProfile"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:ListInstanceProfiles"
      ],
      "Resource": "*"
    }
  ]
}
```

### Security Best Practices

1. **Principle of Least Privilege**: Grant only necessary permissions
2. **Encryption**: Use AWS KMS for sensitive data encryption
3. **VPC Configuration**: Deploy Lambda in private subnets when possible
4. **Logging**: Enable CloudTrail for audit trails

## Monitoring and Logging

### CloudWatch Logs

The Lambda function provides detailed logging for:

- Drift detection initiation and completion
- Resource-specific remediation actions
- Error handling and exceptions
- Configuration changes made

### Key Metrics to Monitor

- Drift detection frequency
- Remediation success rate
- Lambda function execution time
- Error rates and types

## Troubleshooting

### Common Issues

1. **Drift Detection Timeout**
   - Increase Lambda timeout to 5 minutes
   - Check CloudFormation API throttling

2. **Permission Denied Errors**
   - Verify IAM role permissions
   - Check resource-specific access rights

3. **Security Group Update Failures**
   - Ensure security group rules are valid
   - Check for conflicting rules

### Debug Mode

Enable debug logging by modifying the log level:

```python
logger.setLevel(logging.DEBUG)
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues and questions:

1. Check the troubleshooting section
2. Review CloudWatch logs
3. Open an issue in the repository

## Roadmap

- [ ] Support for additional resource types (RDS, S3, etc.)
- [ ] Web-based dashboard for drift monitoring
- [ ] Integration with AWS Config
- [ ] Custom remediation policies
- [ ] Multi-region support

---

**Note**: This solution is designed for educational and demonstration purposes. Always test in a non-production environment before deploying to production.
