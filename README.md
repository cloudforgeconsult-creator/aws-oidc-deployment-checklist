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

## Validation scenarios

In a non-production account, run from the intended branch or environment and verify the returned AWS account and role identity. Exercise the minimum deployment actions and confirm an unrelated action is denied.

For a negative test, try an unintended branch or environment and confirm role assumption is denied. Do not broaden the trust policy just to make a test pass.

If assumption fails, check the role ARN, audience and subject conditions. A job using a GitHub environment has a different subject format from a branch-based job; verify the expected format and environment protection rules against the reference below. Check that the job has id-token: write permission.

Review CloudTrail role-assumption events during testing. Never print the OIDC token or temporary credentials in logs.

## Reference
GitHub Docs: Configuring OpenID Connect in Amazon Web Services
https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws

## Further reading

[Troubleshooting role assumption](docs/oidc-troubleshooting.md) — identify token, STS, and AWS access failures.

[OIDC trust claims](https://github.com/cloudforgeconsult-creator/aws-oidc-deployment-checklist/discussions/2): constrain the audience and subject to the intended repository and deployment context. Environment-based jobs use a different subject format from branch-based jobs.

[`id-token: write`](https://github.com/cloudforgeconsult-creator/aws-oidc-deployment-checklist/discussions/3) lets the job request an OIDC token; it does not itself grant AWS permissions. The role trust and permission policies still control access.

[Test the trust boundary](https://github.com/cloudforgeconsult-creator/aws-oidc-deployment-checklist/discussions/4) in a non-production account with both an intended context and an unintended one. Verify the assumed identity, expected permissions, and denial of the unintended context.
