# SEC460_Module3_tfsec_example

This repository contains an example of a vulnerable Terraform configuration and demonstrates how to use `tfsec` to identify security vulnerabilities. This is part of the SEC460 Module 3 curriculum.

## Vulnerable Terraform Code

The `main.tf` file in this repository contains a deliberately vulnerable AWS Security Group configuration. Specifically, it allows unrestricted ingress (0.0.0.0/0) on port 22 (SSH), which is a critical security risk.

## How to use tfsec

### 1. Installation

`tfsec` can be installed in several ways. For Debian/Ubuntu-based systems, you can install it manually:

```bash
curl -L https://github.com/aquasecurity/tfsec/releases/latest/download/tfsec-linux-amd64 -o tfsec 
chmod +x tfsec
sudo mv tfsec /usr/local/bin/
```

For other installation methods, please refer to the [official tfsec documentation](https://aquasecurity.github.io/tfsec/v1.28.14/getting-started/#installation).

### 2. Running tfsec

Navigate to the root of this repository in your terminal and run `tfsec`:

```bash
tfsec .
```

### 3. Expected Output

You should see output similar to this, highlighting the critical vulnerability (public SSH access) and a low-severity issue (missing security group rule description):

```
======================================================
tfsec is joining the Trivy family

tfsec will continue to remain available 
for the time being, although our engineering 
attention will be directed at Trivy going forward.

You can read more here: 
https://github.com/aquasecurity/tfsec/discussions/1994
======================================================

Result #1 CRITICAL Security group rule allows ingress from public internet. 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  main.tf:10
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
    2    resource "aws_security_group" "bad_sg" {
    3      name        = "bad_sg"
    4      description = "A very bad security group"
    5    
    6      ingress {
    7        from_port   = 22
    8        to_port     = 22
    9        protocol    = "tcp"
   10  [     cidr_blocks = ["0.0.0.0/0"]
   ..  
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          ID aws-ec2-no-public-ingress-sgr
      Impact Your port exposed to the internet
  Resolution Set a more restrictive cidr range

  More Information
  - https://aquasecurity.github.io/tfsec/v1.28.14/checks/aws/ec2/no-public-ingress-sgr/
  - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule#cidr_blocks
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────


Result #2 LOW Security group rule does not have a description. 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  main.tf:6-11
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
    2    resource "aws_security_group" "bad_sg" {
    3      name        = "bad_sg"
    4      description = "A very bad security group"
    5    
    6  ┌   ingress {
    7  │     from_port   = 22
    8  │     to_port     = 22
    9  │     protocol    = "tcp"
   10  └     cidr_blocks = ["0.0.0.0/0"]
   ..  
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          ID aws-ec2-add-description-to-security-group-rule
      Impact Descriptions provide context for the firewall rule reasons
  Resolution Add descriptions for all security groups rules

  More Information
  - https://aquasecurity.github.io/tfsec/v1.28.14/checks/aws/ec2/add-description-to-security-group-rule/
  - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group
  - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────


  timings
  ──────────────────────────────────────────
  disk i/o             35.013672ms
  parsing              156.232µs
  adaptation           93.474µs
  checks               4.041517ms
  total                39.304895ms

  counts
  ──────────────────────────────────────────
  modules downloaded   0
  modules processed    1
  blocks processed     1
  files read           1

  results
  ──────────────────────────────────────────
  passed               1
  ignored              0
  critical             1
  high                 0
  medium               0
  low                  1

  1 passed, 2 potential problem(s) detected.
```

## Remediation

To remediate the critical vulnerability, you should restrict the `cidr_blocks` to a known, trusted IP address or range. For the low-severity vulnerability, add a `description` to your ingress rules for clarity.

Example of a remediated ingress rule:

```terraform
  ingress {
    description = "Allow SSH from bastion host"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.7/32"] # Restricted to a specific IP
  }
```

## No Sensitive Information

This repository is intended for educational purposes and is public. It does not contain any sensitive information, API keys, or credentials.
