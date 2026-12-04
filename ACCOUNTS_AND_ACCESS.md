# Accounts and access

See [People and decisions](README.md#people-and-decisions) for the community roles.

Maintainers request the repository access their teams need. Any Owner can grant it.
An Owner can grant repository Admin access when a task needs it.
Maintainers with repository Admin access can invite outside collaborators to that repository.

The Steering Committee decides who gains or loses GitHub Owner access.
It also handles disputes and exceptions.

Owner access doesn't confer ownership of packages or copyright.
Anyone can contribute without joining the organisation.

## Keeping your account safe

Everyone with access **must**:

- Be the sole user of their GitHub account, enable 2FA, and follow the code of conduct.
- Store recovery codes safely and register a second 2FA method.
- Relinquish access they no longer need.
- Promptly tell an Owner about lost or compromised keys or tokens, or suspected account misuse, and revoke the affected credentials.

Everyone **should** use passkeys or security keys, sign commits with GPG or SSH, and share a reachable contact.
A personal email address needn't be public.

Owners and repository Maintainers **must** sign their commits and any release tags they create directly.  
Owners and repository Maintainers **must** be contactable on the Julia Language Slack.  
Owners **must** use passkeys on their GitHub account. Using a physical security key is **strongly encouraged**. A software passkey is acceptable if a physical key is unavailable.

## Organisation settings

- Keep at least two Owners able to recover the organisation and release services independently.
- Enforce 2FA, including for outside collaborators. Give notice and setup help.
- Limit bot permissions and review credentials, apps, and access when responsibilities change.
- Assess trust through relevant conduct, not reputation or affiliation.

## Signing

We **require** verified signatures on commits to protected branches and on release tags, including those created by bots.  
Unsigned PRs are welcome: merge with a signed commit that preserves credit and the PR link.  
GitHub's verified signatures are accepted.  
Check release workflows before enforcing these rules, and record any bypass.  
Signatures establish provenance, not correctness. Review and tests are still required.
