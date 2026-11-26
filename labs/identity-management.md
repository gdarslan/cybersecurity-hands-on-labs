# Identity and access management

## Objective
Implement centralized identity in a Windows lab and verify domain membership.

## Implementation
Installed Active Directory Domain Services and DNS on Windows Server, promoted the server to a domain controller in a new forest, created a test user and required a password change at first sign-in. Joined a client workstation to the lab domain.

## Verification
The client displayed domain sign-in, successfully authenticated with a domain account and could access standard domain shares (NETLOGON and SYSVOL). The report describes a proposed role-based permission model for administrator and business roles.

## Lessons
Centralized identities simplify account lifecycle and policy administration, while least privilege and segmentation remain essential. The lab verified basic domain operation; it did not establish comprehensive Group Policy enforcement or production IAM security.

## Deployment and verification sequence

1. Install Active Directory Domain Services on the Windows Server VM, including DNS.
2. Promote the server into a new laboratory forest and verify the domain is available after restart.
3. Create a test account with a first-logon password change requirement.
4. Configure the workstation to join the lab domain and validate successful membership.
5. Verify domain sign-in and accessibility of standard domain shares.

The source contains screenshots from Server Manager, account creation, domain-join confirmation and the workstation's network view. This is evidence of baseline directory functionality, not of an independently audited policy or hardened domain.

## Access-control discussion

The accompanying exercise defined a conceptual organization with administrator and business roles. It separated maintenance privileges from ordinary read/write project access and emphasized protecting critical folders. These role descriptions were proposed policy rather than a fully verified access-control test matrix.

From an infrastructure perspective, this exercise connected DNS, directory services, authentication and client configuration. The next validation would test actual group memberships, allowed and denied resource access, account disablement behavior, policy application and privileged-account logging.

## Identity verification workflow

```mermaid
flowchart LR
    C["Lab workstation"] --> D["Domain controller"]
    D --> S["Centralized authentication"]
    S --> R["Domain membership verified"]
    D --> N["DNS for domain discovery"]
```

*Logical view of the Active Directory exercise. Domain and device names are intentionally omitted.*
