# Security policy

## Report a vulnerability privately

Use [Report a vulnerability](https://github.com/tonyrosario/setpoint/security/advisories/new)
on the repository's [Security tab](https://github.com/tonyrosario/setpoint/security).
Please keep vulnerability details out of public issues, pull requests and discussions.

Include the following in your private report.

- The commit or release tag you tested.
- What happened, what you expected and who could be affected.
- Steps to reproduce the problem, ideally with a minimal manifest or command.

Remove tokens, credentials and private environment details from examples and logs.
If you spot a committed secret, report its location and commit without copying the
secret into the report.

## Scope and response

Setpoint is a learning project maintained by one person. Responses are best effort,
with no guaranteed timeline.

The Docker provider can create, change and remove real resources. Use only a
Docker daemon and resources you control when reproducing a problem.
