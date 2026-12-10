# JIRA-0004 pipeline controls

This implementation extends the repository pipeline standard with a dedicated deployment workflow, immutable image publication, Bicep validation and `what-if`, GitHub Environments, smoke-test evidence, rollback, and guarded teardown.

## Control mapping

| Control | Implementation |
|---|---|
| Build once | ACR build produces one image tagged with the full Git SHA |
| No committed credentials | OIDC workload identity federation and repository secrets |
| Review infrastructure changes | Bicep compilation, validation, and `what-if` precede deployment |
| Environment history | Deployment jobs target `tracelight-dev` |
| Bounded blast radius | Workload resources share `rg-tracelight-dev-cac` |
| Verify release | Retried HTTPS `/health` smoke test with published response |
| Roll back safely | Previous healthy revision is retained and traffic restoration is attempted on failure |
| Control destructive actions | Separate manual workflow, exact confirmation phrase, expected-subscription check, protected GitHub Environment |
| Cost visibility | Monthly resource-group-filtered budget and short log retention |

Reference implementations remain:

- <https://github.com/microsoft/code-with-engineering-playbook>
