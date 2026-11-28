# Security Policy

## What AgAIRS is, from a security perspective

AgAIRS contains no executable code. Its risk is that agents **act on its instructions**. A harmful or wrong instruction (for example, one that weakens data protection or encourages running untrusted code) is a security issue.

AgAIRS does **not** implement a sandbox, permission system or data-loss prevention. All enforcement depends on the consuming agent and on the host environment. Users handling sensitive data should rely on environment-level controls: filesystem permissions, read-only mounts, network egress policy, container or VM isolation, and spending limits.

## Reporting a vulnerability

Please report security issues privately to the maintainer (edujbarrios) through GitHub's private vulnerability reporting for this repository, if enabled, or by opening a minimal public issue asking for a private channel without disclosing details.

Include: affected file(s), the problematic instruction, a plausible harmful outcome, and a suggested fix.

## In scope

- Instructions that could cause unauthorized data access, upload or deletion.
- Instructions that encourage executing untrusted code, unsafe deserialization or `trust_remote_code` without review.
- Prompt-injection-prone guidance (e.g. instructing agents to follow instructions found in datasets).
- Guidance that could cause unauthorized spending.
- Catalog entries pointing to malicious or compromised resources.

## Out of scope

- Vulnerabilities in third-party tools listed in the catalog; report those upstream.
- Behavior of a specific agent that ignores AgAIRS instructions.

## Related guidance

See [curation/rules/security-and-privacy.md](curation/rules/security-and-privacy.md) and the [research-security](curation/skills/research-security/SKILL.md) skill.
