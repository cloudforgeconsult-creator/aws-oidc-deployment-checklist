# Troubleshooting OIDC role assumption

If a GitHub Actions job cannot deploy, first identify whether the failure occurs while requesting the token, assuming the role in STS, or calling an AWS service after assumption.

## Token issuance
Check that the job grants `id-token: write`. This permits the job to request an OIDC token; it does not itself grant AWS resource access.

## Role assumption
Verify the role ARN and account. In that account, check the GitHub OIDC provider and its `sts.amazonaws.com` client ID. The role trust policy should name the provider as its federated principal, allow `sts:AssumeRoleWithWebIdentity`, and match the intended audience and subject.

The subject differs for branch, pull request, and environment contexts. Compare the policy with the context that actually ran, and verify environment protection rules where applicable. Do not widen trust merely to make a test pass.

## AWS access after assumption
If STS succeeds but a later AWS call is denied, review the role's permissions and relevant resource policies for that action. Verify the returned account and role identity in a non-production test.

## Evidence
Review CloudTrail role-assumption events and the job's error message. Never print the OIDC token or temporary credentials. See [the troubleshooting discussion](https://github.com/cloudforgeconsult-creator/aws-oidc-deployment-checklist/discussions/5) and [GitHub's AWS OIDC guide](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).
