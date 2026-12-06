> **Status: Parked / Retired**
> This repository is parked/retired per [avd-ops decision 0034](https://avd-ops.dev/docs/decisions/0034-consolidate-control-planes-and-park-layers.html). Use [avd-ops/avd-current-state](https://github.com/avd-ops/avd-current-state), [avd-ops/avd-assess](https://github.com/avd-ops/avd-assess), and [avd-ops/avd-landing-zone](https://github.com/avd-ops/avd-landing-zone) instead.

# avd-migrate â€” Single-Pool AVD Target-State Baseline Designer

Part of [avd-ops](https://avd-ops.dev/), the open toolkit for Azure Virtual Desktop.

> [!WARNING]
> **Community research project. Use at your own risk. No warranty.**
>
> - This is my own personal project, built on my own time **for research and learning**. It is **not affiliated with, endorsed by or supported by my employer, Liquidware or Microsoft**, and it does not represent their views, products or guidance. It is not an official Microsoft product, and it is not a certified or supported tool.
> - Test it first in a dedicated lab subscription and tenant before using it in production; you are responsible for reviewing the code and validating it for your environment.
> - It is provided **"as is", without warranty of any kind**, under the [MIT License](LICENSE). You use it at your own risk and own the Azure charges it incurs.
> - **Contributions and forks are welcome and encouraged.**

`avd-migrate` (`https://migrate.avd-ops.dev`) is the open-source, single-pool baseline target-state designer for the [avd-ops](https://avd-ops.dev) family. It reads pseudonymous single-tenant Azure outputs from [`avd-current-state`](https://github.com/avd-ops/avd-current-state) and [`avd-assess`](https://github.com/avd-ops/avd-assess):

- **`C11` (`avd-current-state-facts/v1`)** â€” pseudonymous current-state facts exported by `avd_current_state_facts.ps1`.
- **`C19` (`avd-estate-intake/v1`)** â€” operator intake answers exported by `assess.avd-ops.dev`.
- **`C27` (`avd-measured-usage/v1`, optional)** â€” 28-day host-pool and user-cohort percentiles exported by `Export-AvdInsightsUsage.ps1`.

And emits a schema-valid **`C14` (`avd-target-state/v1`)** manifest (`manifest.json`) plus **`avd-target-approval/v1`** (`manifest.approval.json`) ready for [`avd-landing-zone/scripts/ConvertFrom-AvdTargetState.ps1`](https://github.com/avd-ops/avd-landing-zone#readme).

## How it connects

| Direction | Repo | Relationship |
|---|---|---|
| Front door | [avd-ops](https://github.com/avd-ops/avd-ops#readme) | Overview, [repo page](https://avd-ops.dev/docs/repos/avd-migrate.html), and [portal](https://avd-ops.app/migrate/) |
| Upstream | [avd-current-state](https://github.com/avd-ops/avd-current-state#readme) | Supplies `C11` (`avd-current-state-facts/v1`) |
| Upstream | [avd-assess](https://github.com/avd-ops/avd-assess#readme) | Supplies `C19` intake and `C27` measured usage schemas |
| Downstream | [avd-landing-zone](https://github.com/avd-ops/avd-landing-zone#readme) | Consumes `C14` (`manifest.json`) via `ConvertFrom-AvdTargetState.ps1` |
| Downstream | [avd-azure](https://github.com/avd-ops/avd-azure#readme) | Target Azure Bicep infrastructure for the sized baseline pool |

## Single-Pool Baseline Scope

`avd-migrate` intentionally sizes a **single baseline pooled desktop pool (`tp-01`)** inside a single Azure cloud landing-zone stamp:

- **1 target host pool (`tp-01`, `Pooled`, `Desktop`)** â€” if `C11` contains multiple source host pools or mixed delivery types (`Personal`, `RemoteApp`, `Gpu`), `avd-migrate` merges all source user counts and concurrency into `tp-01` and records transparent `boundaryNotices` describing what was flattened.
- **Up to 180 session hosts and 1,000 concurrent sessions** â€” capped at the single-pool landing-zone ceiling (`1` subscription, `1` Azure Files Premium profile share).
- **Basic Tenant-to-Tenant (`T2T`) mode (`-MigrationMode BasicTenantToTenant` / `basic-t2t`)** â€” sizes a single clean-slate `EntraOnly` target pool (`tp-01`) in a destination Entra directory and emits `t2t-checklist.json` (`avd-t2t-basic-checklist/v1`) covering manual user/group provisioning, fresh FSLogix profile creation (or OneDrive Known Folder Move), and destination-tenant `.bicepparam` binding.
- **100% client-side / offline execution** â€” the browser portal (`site/portal/`) enforces `connect-src 'none'` and never transmits uploaded files over the network. The companion PowerShell CLI (`ConvertTo-AvdTargetState.ps1`) runs completely offline.

## Quick Start (PowerShell 7.2+)

```powershell
./ConvertTo-AvdTargetState.ps1 `
    -CurrentStatePath ./current-state-facts.json `
    -IntakePath ./intake.json `
    -MeasuredUsagePath ./measured-usage.json `
    -OutputDirectory ./out
```

Then render the `.bicepparam` file in [`avd-landing-zone`](https://github.com/avd-ops/avd-landing-zone):

```powershell
../avd-landing-zone/scripts/ConvertFrom-AvdTargetState.ps1 `
    -ManifestPath ./out/manifest.json `
    -ApprovalPath ./out/manifest.approval.json `
    -SubscriptionId $SubscriptionId `
    -AvdUsersGroupObjectId $AvdUsersGroupObjectId `
    -AvdAdminsGroupObjectId $AvdAdminsGroupObjectId `
    -OutputPath ./avd.bicepparam
```

## Optional Microsoft AVD LZA Export & Post-Deploy Day-2 Loop

For hybrid AD DS or brownfield estates targeting Microsoft's [Azure Virtual Desktop Landing Zone Accelerator (`Azure/avdaccelerator`)](https://github.com/Azure/avdaccelerator) instead of `avd-landing-zone`, pass `-ExportLzaBicepparam` (or use **Download `lza.starter.bicepparam` (Optional LZA)** in the portal):

```powershell
./ConvertTo-AvdTargetState.ps1 `
    -CurrentStatePath ./current-state-facts.json `
    -IntakePath ./intake.json `
    -OutputDirectory ./out `
    -ExportLzaBicepparam
```

This emits `./out/lza.starter.bicepparam` targeting `workload/bicep/deploy-baseline.bicep` with an explicit boundary notice (AD DS prerequisites, existing hub/subnet IDs, and LZA teardown stay owned by `Azure/avdaccelerator`). Once deployed—whether via LZA or another brownfield path—the rest of the `avd-ops` stack layers on top through redacted `C11` contracts:

1. **Collect (`avd-current-state`):** Run `avd_current_state_collector.ps1` (with `-Planes` scoped to the planes you have read access to) to emit redacted `C11` facts.
2. **Remember & reason (`avd-second-brain`):** Feed the `C11` snapshot into `avd-second-brain` (and keep unredacted estate context in your private vault).
3. **Triage & operate (`avd-remediate` / `avd-swarm`):** Run read-only diagnostics and propose human-approved `C24` / `C9` remediation plans on top of the LZA or brownfield estate.

## Verification Checks

```bash
pwsh -NoProfile -Command "Invoke-ScriptAnalyzer -Path ./ConvertTo-AvdTargetState.ps1 -Settings ./PSScriptAnalyzerSettings.psd1 -EnableExit"
pwsh -NoProfile -Command "Invoke-Pester -Path ./tests -CI"
node --test "tests/portal/*.test.mjs"
```

## License

MIT License â€” see [LICENSE](LICENSE).
