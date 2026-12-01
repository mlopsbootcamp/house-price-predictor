# AWS state for legacy deployment access

The lab deploys the application from Git. The GitHub workflow needs Docker
Hub publishing credentials and its GitHub token. See the
[Helm deployment guide](../helm/README.md#kubernetes-the-hard-way-gitops-deployment).

This Terraform root retains the AWS account's GitHub OIDC provider when it
owns that provider. For existing state, applying the GitOps migration removes
the dedicated legacy role, its inline policy, and its SSM tunnel document.
Review the plan against the existing backend before applying.

## Run the Meshwork workflow

From the app repository root, use
[`meshwork/house-price-iam-workflow`](../../meshwork/house-price-iam-workflow).
It looks for the lab's Terraform state, AWS config, and Flux workflow in a
sibling `kubernetes-the-hard-way` checkout. Use `--lab-repo /path/to/lab`
for a different checkout.

1. Run `meshwork/house-price-iam-workflow bootstrap`, review the plan, and
   pass its saved path to `meshwork/house-price-iam-workflow bootstrap --apply`.
   If bootstrap has already verified the app role, continue to the cutover.
2. Merge the chart move into the app's `main` branch. Keep `make kube-tunnel`
   running from the lab repo, then run `meshwork/house-price-iam-workflow cutover`
   from the app repo.
3. Once the cutover passes and older CI jobs that use the legacy role are
   disabled, run `meshwork/house-price-iam-workflow app`. Review the cleanup
   plan and pass its saved path to `meshwork/house-price-iam-workflow app --apply`.

## Configure the AWS profile

The S3 backend and AWS provider use `house-price-provisioner`. For the lab,
follow **Add the house-price role to an existing lab** in the
`kubernetes-the-hard-way` repository's `infrastructure/terraform/README.md`.
Its `state-bucket` configuration creates the IAM role and grants access
to the app's state and lock in the shared S3 bucket.

For a sibling `kubernetes-the-hard-way` checkout, add this stanza to its
`infrastructure/terraform/project.awsconfig`. Replace `ACCOUNT_ID` with
the project account ID and set `region` to the project's AWS region.

```ini
[profile house-price-provisioner]
role_arn = arn:aws:iam::ACCOUNT_ID:role/house-price-provisioner
source_profile = kthw-management
region = us-east-1
```

If you use a different AWS config file, define the same profile there and
set `source_profile` to your existing AWS login profile.

## Initialize, plan, and apply

Install Terraform 1.10 or later, the AWS CLI, and Python 3. From the
repository root, select the profile and verify that the returned account
and assumed role match the target account and `house-price-provisioner`.

```sh
export AWS_CONFIG_FILE="$(realpath ../kubernetes-the-hard-way/infrastructure/terraform/project.awsconfig)"
export AWS_PROFILE=house-price-provisioner
aws --profile "$AWS_PROFILE" sts get-caller-identity
```

Use the backend file for the existing state bucket. If the GitHub OIDC
provider is managed by another Terraform state, preserve the existing
`github_oidc_provider_arn` input when creating the plan.

```sh
terraform -chdir=deployment/terraform init -reconfigure \
  -backend-config=../../../kubernetes-the-hard-way/infrastructure/terraform/lab.s3.tfbackend
terraform -chdir=deployment/terraform state list
```

For an existing deployment, confirm the state listing shows the expected
app resources before planning.

```sh
terraform -chdir=deployment/terraform plan -out=house-price.tfplan
terraform -chdir=deployment/terraform show house-price.tfplan
```

Review the plan and verify that GitOps deploys the app and any older CI
jobs that use the legacy deployment role are disabled. Then apply the
saved plan with the same profile.

```sh
terraform -chdir=deployment/terraform apply house-price.tfplan
```
