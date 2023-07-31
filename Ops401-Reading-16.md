# What were the three commands used for the attack?
* http://169.254.169.254/iam/security-credentials command
* http://169.254.169.254/iam/security-credentials/*****-WAF-Role
* $ aws s3 ls and then $ aws s3 sync s3://somebucket
# What misconfiguration of AWS components allowed the attacker to access sensitive data?
* The firewall
# What are two of the AWS Governance practices that could have prevented such an attack?
* Review all access paths and permissions from human identities or non-human identities (e.g., ec2 machine) to data storages (e.g., S3 buckets).
* Use Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data. 
# Citation:
* https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf