# AWS setup
0. Sign up for an [AWS](https://aws.amazon.com/) account
0. Go to [Glacier](https://aws.amazon.com/glacier) page, create a Vault and set a Vault Access or IAM policy
0. Install and configure [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/)
0. Test your configuration (replace **my-vault** with the actual name of the vault): `aws glacier describe-vault --account-id - --vault-name my-vault` This command should display information about the vault you created, using your default credentials an configuration.
0. **Important:** Iceberg doesn't store AWS account credentials, it depends on AWS CLI for that, so it is important to complete this step before moving on.

# Iceberg setup
0. Prerequisites: Java
0. Build this application
