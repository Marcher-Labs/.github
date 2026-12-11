# Security policy

Marcher is security software. We treat reports about it as our first priority.

## Report a vulnerability

Do not open a public issue, pull request or discussion.

Report through GitHub private vulnerability reporting on the affected repository. Open the repository, select **Security**, then **Report a vulnerability**. If the repository is private or you cannot find the button, report on [Marcher-Labs/.github](https://github.com/Marcher-Labs/.github/security/advisories/new).

Include:

- The affected repository, version or commit.
- What an attacker can do, and what they need first.
- Steps to reproduce, or a proof of concept.
- Your name or handle, if you want credit.

## What we do

1. We confirm receipt within 2 business days.
2. We give a first assessment within 5 business days.
3. We keep you informed until the fix ships.
4. We credit you in the advisory, unless you ask us not to.

## Scope

In scope:

- All public repositories in the Marcher-Labs organization.
- The Marcher hosted service, when it is live.
- Any way to make an agent act outside its constitution: escape a sandbox, pass the gate, reach a host the egress proxy should block, or use a credential outside its scope.

Out of scope:

- Findings from automated scanners with no proof of impact.
- Denial of service by volume.
- Social engineering of our team.
- Attacks on systems you do not own or have no permission to test.

## Safe harbor

If you act in good faith, follow this policy, and do not access or change data that is not yours, we will not take legal action against you for your research.
