# List All EC2 Instances and Update Tags

This script iterates through all AWS regions, finds EC2 instances with a specific tag (`Owner=arun.sanna`), and updates their tags to include an `ExpirationDate` set to 10 days from the current date.

## Prerequisites

- AWS CLI installed and configured with appropriate permissions.
- Bash shell.

## Usage

1. Make the script executable:

```bash
chmod +x list_all_ec2.sh
```

2. Run the script:

```bash
./list_all_ec2.sh
```

## Script Details

- The script uses the AWS CLI to describe regions and instances.
- It filters instances based on the `Owner` tag.
- It updates the `ExpirationDate` tag for each instance to 10 days from the current date.

## Example Output

```
updated tags for i-1234567890abcdef0 in us-east-1
updated tags for i-0abcdef1234567890 in us-west-2
...
```
