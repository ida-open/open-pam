# Open PAM

**English** | [Deutsch](README.de.md)

Open PAM is an open-source, embeddable framework for privileged access governance, currently in its specification
phase. It is meant to control privileged access by people and workloads to external resources: rights limited in time
and scope, the lifecycle of credentials, sessions and emergency access. The focus is on who may have privileged
access, for what purpose and for how long, not on storing secrets or brokering sessions itself. It is planned as a
library for Kotlin/JVM applications; the domain core needs no separate server.

Open PAM is part of IDA (Identity Driven Architecture).

> **Status: specification phase. There is no code and no release yet.** The requirements specification exists as a
> draft. The technical specification covers how adapters are integrated, updated and replaced and how passwords and
> keys are rotated, but not yet the other requirements. All capabilities below describe the goal. Project documents are
> written in German.

## Why Open PAM?

An administrator account shows what someone may do, but often not who approved it, for what purpose and for how long.
And once a right has been removed, a session may still be running or a credential may still be valid. Open PAM is meant
to close both gaps: every managed privileged permission goes back to a business decision, and a revocation counts as
complete only once all required measures have been verified.

## Core idea

1. **Approve:** a permission (AccessGrant) describes subject, resource, privileges, purpose, time window and conditions
   such as MFA or session recording. It is requested, then approved according to configurable rules.
2. **Derive:** valid permissions are turned into unambiguous policies for the target systems. The approval stays
   independent of the product in use.
3. **Apply:** interchangeable adapters provide rights, credentials and sessions through external systems. The limits
   are enforced there, not in Open PAM.
4. **Verify:** an approval or a successful API response does not prove effective access. Provisioning and revocation
   count only once they have been verified in the target system.

When in doubt, no new access is granted: if a target cannot be shown to enforce a required limit, such as a hard
expiry, the request is refused rather than weakened.

## What it is meant to do

- **Model:** identities, privileged accounts, resources, privileges and target bindings as typed, tenant-bound objects
- **Governance:** requests with approval, segregation of duties, revocation and recertification
- **Rules:** declarative, versioned customer rules; executable customer code is rejected
- **Just-in-time and just enough access:** rights only within the approved time window and scope
- **Credentials:** issuance, rotation and revocation through external credential services; Open PAM stores only
  references and non-secret metadata
- **Sessions:** authorisation, observation and, where the target demonstrably supports it, recording and termination
  through external brokers
- **Emergency access:** break-glass paths authorised in advance, with limited scope and an independent review afterwards
- **Revocation:** rights, credentials and sessions are treated separately; whatever has not been verifiably revoked is
  reported and escalated as remaining exposure
- **Inventory and drift:** detect deviations; report resources owned by others, never change them without authorisation
- **Audit and operations:** a traceable chain of decisions without secrets, safe resumption after a restore

Not included: a secret vault, an authentication service, an SSH or RDP proxy, storage for session recordings, and full
identity or network management. Open PAM cannot recall credentials that have already been copied. Scope and limits are
defined in the [requirements specification](spec/lastenheft.md).

## How it fits in

- **BLF (Business Logic Framework):** the domain-neutral foundation. Open PAM relies on its generic provisioning and
  does not build its own. Its contract is defined; a published artifact that fully implements it is still pending. Until
  then, Open PAM approves no target binding.
- **[Open IAM](https://github.com/ida-open/open-iam) and [Open NET](https://github.com/ida-open/open-net):** not
  dependencies. An application should be able to combine them with Open PAM, or use Open PAM on its own.
- **Target adapters:** developed in separate projects against public port contracts. Open PAM is meant to provide a
  test kit for this and to verify its own behaviour against simulated targets, but not to contain adapters for specific
  products.

## Project status

- The [requirements specification](spec/lastenheft.md) is a draft (version 0.1.0) and has not been accepted. Open
  points include the reference values for load tests and the retention periods.
- The [technical specification](spec/specification.md) works out two topics: how adapters are integrated, updated
  and replaced (`LH-FA-18`), and how passwords and keys of managed accounts are rotated (`LH-FA-07`). The other
  requirements are still missing there.
- The [architecture view](spec/architecture.md) describes components, layers, sequences and failure behaviour.
- The module structure exists as a [proposal](docs/plan/adr/0001-modulschnitt.md); no architecture decision has been
  accepted yet.
- The [roadmap](docs/plan/planning/in-progress/roadmap.md) is still a template to be filled in.
- `make gates` checks the required tools, the documents and the integrity of the bundled rules and templates for the
  development process (`.harness/baseline/`). There are no code gates yet.

## Contributing

You need Linux (x86_64 or arm64) with `bash` 4.0 or later, `git`, GNU `make`, `sha256sum`, `curl` and `tar`. The steps
below do not need Docker.

```bash
make dcheck-fetch    # fetches the documentation checker, needs network once
make hooks-install   # activates the commit-msg hook
make gates           # runs without network
```

Every commit message must name the requirement or architecture decision it relates to, for example `LH-FA-01` from the
requirements specification; the hook checks that an identifier is present. Rules and working practice are in
[`AGENTS.md`](AGENTS.md) and [`harness/README.md`](harness/README.md); `make help` lists all targets.

Both README versions have the same content and are changed together.

## License

[MIT](LICENSE)
