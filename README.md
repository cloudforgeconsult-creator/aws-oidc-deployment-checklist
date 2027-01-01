# GitHub Actions to AWS: OIDC deployment checklist

OpenID Connect lets a workflow assume an AWS role without storing long-lived AWS access keys as GitHub secrets. Temporary credentials still carry the role's permissions. This checklist is a starting point, not a complete security review.

## 1. Define the deployment boundary
Choose the repository and the branch or GitHub environment that should be allowed to deploy. Protect the branch and, when using an environment, configure appropriate environment protection rules.

## 2. Configure trust in AWS
Add GitHub's OIDC identity provider to the AWS account if it is not already present. For the official AWS credentials action, use sts.amazonaws.com as the audience. Create a web identity role and restrict its trust policy using the audience and subject claims for the intended repository and deployment context. Confirm the subject format against GitHub's documentation for your workflow.

## 3. Limit permissions
Give the role only the AWS actions and resources needed for the deployment. In the workflow, grant id-token: write only to the job that needs an OIDC token; grant contents: read when checkout requires it. Review and pin third-party actions to verified full commit SHAs.

## 4. Configure the workflow
Use the AWS credentials action with the intended role ARN and region. Review the workflow triggers and ensure untrusted changes cannot use a privileged deployment path.

## 5. Validate and maintain
Test in a non-production account first. Verify the assumed identity and required access, and check that unintended contexts are denied. Review CloudTrail for role use. Do not print tokens or temporary credentials in logs. Revisit trust and permissions when repositories, branches, environments, or deployment needs change.

## Reference
GitHub Docs: Configuring OpenID Connect in Amazon Web Services
https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
