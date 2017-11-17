# AWS setup
1. Sign up for an [AWS](https://aws.amazon.com/) account
1. Go to [Glacier](https://aws.amazon.com/glacier) page, create a Vault and set a Vault Access or IAM policy
1. Install and configure [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/)
1. Test your configuration: `aws glacier describe-vault --account-id - --vault-name my-vault` This command should display information about the vault you created, using your default credentials an configuration (replace my-vault with the actual name of the vault).

# Iceberg setup
1. Install Java
1. Build this application
