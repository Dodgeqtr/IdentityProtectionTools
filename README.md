# IdentityProtectionTools

PowerShell helper module for Azure AD / Microsoft Entra Identity Protection operations.

## Actual contents
- `src/modules/IdentityProtectionTools/IdentityProtectionTools.psd1`: module manifest and Microsoft Graph dependencies.
- `src/modules/IdentityProtectionTools/IdentityProtectionTools.psm1`: script module entrypoint.
- Three PowerShell scripts for querying risky users and confirming/dismissing user risk.

## Requirements and cautions
This is a **PowerShell/Graph module**, not a JOJO nucleus or a deployed five-slot business application. The repository does not demonstrate a working JOJO or OmniRoute integration.

Install compatible Microsoft Graph PowerShell dependencies, authenticate with appropriate least-privilege permissions, and validate operations in a test tenant. Confirming or dismissing identity risk changes security state; do not run either command as part of CI or without reviewing the target identity.

GitHub Actions validates PowerShell parsing, the module manifest and nested script file paths. It does **not** test authenticated Microsoft Graph operations.

Never commit credentials or tenant secrets.
