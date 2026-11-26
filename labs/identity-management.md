# Identity and access management

## Objective
Implement centralized identity in a Windows lab and verify domain membership.

## Implementation
Installed Active Directory Domain Services and DNS on Windows Server, promoted the server to a domain controller in a new forest, created a test user and required a password change at first sign-in. Joined a client workstation to the lab domain.

## Verification
The client displayed domain sign-in, successfully authenticated with a domain account and could access standard domain shares (NETLOGON and SYSVOL). The report describes a proposed role-based permission model for administrator and business roles.

## Lessons
Centralized identities simplify account lifecycle and policy administration, while least privilege and segmentation remain essential. The lab verified basic domain operation; it did not establish comprehensive Group Policy enforcement or production IAM security.
