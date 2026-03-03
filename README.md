# Azure Machine Configuration — Windows Authoring Environment

[![Test Configs](https://github.com/petarivanov-msft/azure-machine-config-windows/actions/workflows/test-configs.yml/badge.svg)](https://github.com/petarivanov-msft/azure-machine-config-windows/actions/workflows/test-configs.yml)

A practical toolkit for authoring custom **Azure Machine Configuration** (formerly Guest Configuration) policies for **Windows** VMs. Includes example DSC configurations, CI/CD pipeline with full audit→remediate→verify testing, and an optional Azure deployment workflow.

> **Looking for Linux?** See [azure-machine-config-linux](https://github.com/petarivanov-msft/azure-machine-config-linux) — includes a Docker-based authoring environment for the more complex Linux setup.

## Quick Start

### Prerequisites

- **Windows PowerShell 5.1** (built into Windows) — used for DSC compilation
- **PowerShell 7+** — used for GuestConfiguration packaging
- **Modules:**
  ```powershell
  Install-Module -Name PSDscResources -Force
  Install-Module -Name GuestConfiguration -Force
  ```

### Author → Compile → Package → Test

```powershell
# 1. Compile a configuration
. .\examples\WindowsFileCompliance.ps1
# → produces ./WindowsFileCompliance/localhost.mof

# 2. Rename MOF for packaging
Rename-Item './WindowsFileCompliance/localhost.mof' 'WindowsFileCompliance.mof'

# 3. Package for Azure
$pkg = New-GuestConfigurationPackage `
  -Name WindowsFileCompliance `
  -Configuration './WindowsFileCompliance/WindowsFileCompliance.mof' `
  -Path './output' `
  -Type AuditAndSet `
  -Force

# 4. Test locally with native DSC
Import-Module PSDscResources
Invoke-DscResource -Name File -ModuleName PSDscResources -Method Test -Property @{
    DestinationPath = 'C:\ProgramData\MachineConfig\compliance-marker.txt'
    Contents        = 'Managed by Azure Machine Configuration'
    Ensure          = 'Present'
    Type            = 'File'
}
```

## Examples

| Example | Description | DSC Resources |
|---------|-------------|---------------|
| `WindowsSecurityBaseline` | Registry hardening: disable SMBv1, require NLA for RDP, disable autorun, audit logon events, enforce NTLMv2 | Registry |
| `WindowsServerHardening` | Service management: firewall enabled, Print Spooler disabled (PrintNightmare), Windows Update enabled, Remote Registry disabled | Service |
| `WindowsFileCompliance` | File/directory compliance marker — ensures required directories and files exist with expected content | File |

## CI/CD Pipeline

Every push to `main` that touches `examples/` or the workflow triggers a **full lifecycle test** on a Windows Server 2022 runner:

```
Compile (WinPS 5.1) → Fix MOF refs → Package (pwsh 7) → Audit → Remediate → Verify
```

- **Compilation** uses Windows PowerShell 5.1 (native DSC v2 support)
- **MOF fixup** replaces `PSDesiredStateConfiguration` → `PSDscResources` (required by GuestConfiguration)
- **Packaging** creates Azure-ready `.zip` files via `New-GuestConfigurationPackage`
- **Testing** uses `Invoke-DscResource` natively — no MI/LCM dependency

### Manual Trigger

Go to **Actions** → **Test Machine Configuration Packages** → **Run workflow** to trigger on demand.

### Optional: Deploy to Azure

A separate **manual workflow** publishes packages to Azure Storage and assigns them as policies:

1. Create a service principal:
   ```bash
   az ad sp create-for-rbac --name "mc-github-deploy" \
     --role "Resource Policy Contributor" \
     --scopes /subscriptions/<subscription-id> \
     --sdk-auth
   ```

2. Add the JSON output as a GitHub secret named `AZURE_CREDENTIALS`

3. Create a storage account for package hosting (update `STORAGE_ACCOUNT` in the workflow)

4. Trigger from the Actions tab — pick config, mode (Audit/AuditAndSet), and target resource group

## Key Differences from Linux

| | Linux | Windows |
|---|---|---|
| **Authoring environment** | Docker container (complex OMI/libmi setup) | Native PowerShell (just install modules) |
| **Compilation** | pwsh 7 + PSDesiredStateConfiguration v3 | WinPS 5.1 (native DSC v2) |
| **DSC resources** | nxtools (nxFile, nxFileLine, nxService) | PSDscResources (File, Registry, Service) |
| **CI testing** | GuestConfiguration audit/remediate in container | Native `Invoke-DscResource` on runner |
| **Packaging** | Direct — modules match | Requires MOF fixup (PSDesiredStateConfiguration → PSDscResources) |

## Project Structure

```
├── examples/
│   ├── WindowsSecurityBaseline.ps1
│   ├── WindowsServerHardening.ps1
│   └── WindowsFileCompliance.ps1
├── .github/workflows/
│   ├── test-configs.yml          # CI: compile, package, test
│   └── deploy-azure.yml          # Optional: publish + assign to Azure
├── LICENSE
└── README.md
```

## License

MIT
