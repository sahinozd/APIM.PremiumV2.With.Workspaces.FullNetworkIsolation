# Sealing the Gateway, minimal working sample

[![Ko-fi](https://img.shields.io/badge/Support%20me%20on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/sahinozd)

A self-contained, deployable extraction of the Bicep behind ["Sealing the Gateway"](https://sahinozdemir.nl) (part 2 of the Azure API Management v2 series, following [part 1](https://sahinozdemir.nl/deploying-azure-api-management-v2-with-vnet-injection-workspaces-and-a-workspace-gateway-the-parts-nobody-documented/)):

- API Management v2 (PremiumV2), **main gateway in Internal mode**, no public inbound of its own
- A **workspace gateway**, also Internal, serving two sample workspaces
- **Application Gateway (WAF_v2)** as the only public entry point, routing to both the main gateway and the workspace gateway
- The pipeline validation and DNS-discovery scripts that make the above actually reachable, since VNet injection has no supported API to read its own private IP

This folder is pruned down from the full Hybrid Integration Platform repo to *only* what this pattern needs. Read [What was removed and why](#what-was-removed-and-why) before you go looking for Service Bus, alerting, or auth, they're deliberately not here.

## Architecture

```
Internet
   |  443 / HTTPS
   v
Application Gateway (WAF_v2, OWASP 3.2, Prevention)      [sn-*-agw, public, undelegated]
   |
   |--> APIM main gateway (PremiumV2, Internal)           [sn-*-apim, Internal]
   |
   `--> Workspace gateway "main" (WorkspaceGatewayPremium) [sn-*-apim-gw-main, Internal]
            |
            `-- serves workspaces: sample-workspace-a, sample-workspace-b

All of the above lives in one VNet (vnet-{org}-core-{env}), deployed by the
network template. No workload VNet, no peering, single resource group per tier.
```

## File map

```
README.md

network/pipeline/
  pipeline.yml                          Azure DevOps pipeline entry point for the network deployment

core/pipeline/
  pipeline.yml                          Azure DevOps pipeline entry point for the core deployment

network/deployment/
  templates/platform.network.resources.bicep      entry point: builds the VNet + APIM private DNS zone
  parameters/platform.network.resources.parameters.bicepparam   #{token}# values for the pipeline path

core/deployment/
  templates/platform.core.resources.bicep         entry point: builds APIM + workspace gateway + Application Gateway
  parameters/platform.core.resources.parameters.bicepparam      #{token}# values for the pipeline path

devops/bicep/templates/
  platform.network.bicep               orchestration: VNet, private DNS zone, VNet link
  platform.core.bicep                  orchestration: subnets, NSGs, APIM module, App Gateway module
  modules/
    virtual.network.bicep              creates the VNet
    private.dns.zone.bicep             creates a private DNS zone (+ optional A record)
    private.dns.vnet.link.bicep        links a private DNS zone to a VNet
    subnet.bicep                       creates one subnet + associates its NSG
    network.security.group.bicep       creates one NSG from a flattened rule list
    api.management.bicep               APIM service, workspaces, workspace gateways, configConnections
    application.gateway.bicep          WAF policy + Application Gateway + per-gateway backend routing
  types/
    generic.types.bicep                integrationType and its sub-types
    module.types.bicep                 apiManagementConfigurationType, applicationGatewayConfigurationType
    platform.core.types.bicep          mainCoreConfigurationType (core entry point's input contract)
    platform.network.types.bicep       mainNetworkConfigurationType (network entry point's input contract)

devops/pipelines/
  scripts/
    az.group.create.ps1                                    idempotent resource group creation
    az.deployment.group.create.ps1                          thin az deployment group create wrapper
    validate.apim.applicationgateway.prerequisites.ps1       fail-fast config gate, run before deploying
    set.apim.internal.dns.record.ps1                         finds the main gateway's VIP, writes the DNS record
  templates/
    pipeline.core.template.yml / pipeline.network.template.yml    sourceRoot + stage template wiring
    stages/stages.core.yml / stages.network.yml                    the "Ontwikkel" (dev) deploy stage
    jobs/jobs.deploy.platform.core.infra.yml / ...network...        Azure DevOps deployment-job wrapper
    steps/deploy/platform.core.infra.yml / ...network...            the actual step sequence (validate, deploy, set DNS)
```

Deployment is driven entirely by two Azure DevOps pipelines that run the Bicep above: `network/pipeline/pipeline.yml` builds the VNet + private DNS zone, `core/pipeline/pipeline.yml` builds APIM + workspace gateway + Application Gateway. Both are documented below, along with the variable group they read their values from.

## Prerequisites

- An Azure subscription, with **PremiumV2 API Management available in your target region**, check [Microsoft's regional availability list](https://learn.microsoft.com/en-us/azure/api-management/v2-service-tiers-overview) before picking a region; not every region has it.
- An Azure DevOps project with this repository added as a source (import the GitHub repo, or push it into an Azure Repos project, either works), and the `qetza.replacetokens` extension installed from the Marketplace, the pipeline steps depend on it.
- An Azure Resource Manager service connection scoped to the target subscription, with Contributor rights on it (or at minimum on the resource groups the pipelines create), see step 2 in **Deploy via Azure DevOps pipeline** below for how to set it up.
- A TLS certificate as a base64-encoded PFX for the Application Gateway listener. Self-signed is fine for trying this out:

  ```powershell
  $cert = New-SelfSignedCertificate -DnsName "agw-demo.example.com" -CertStoreLocation "cert:\CurrentUser\My" -KeyExportPolicy Exportable -KeySpec KeyExchange
  $pwd  = ConvertTo-SecureString -String "ChangeMe123!" -Force -AsPlainText
  Export-PfxCertificate -Cert $cert -FilePath ".\agw-demo.pfx" -Password $pwd
  $b64  = [Convert]::ToBase64String([IO.File]::ReadAllBytes(".\agw-demo.pfx"))
  $b64 | Out-File ".\agw-demo.pfx.b64" -NoNewline
  ```

  Browsers will flag a self-signed cert; that's expected for a local test. Use a real certificate for anything beyond a smoke test. The base64 content goes into `hip_apimanagement_agw_ssl_certificate_data` in the variable group below.

## Azure DevOps variable library

Both pipelines (`core/pipeline/pipeline.yml` and `network/pipeline/pipeline.yml`) pull their values from a **variable group** (the platform calls it `HybridIntegrationPlatform-{env}`, see `stages.core.yml` / `stages.network.yml`), and the `core`/`network` entry points read theirs through a `*.bicepparam` file using `#{token}#` placeholders that Azure DevOps' `qetza.replacetokens` task substitutes at build time. Both `.bicepparam` files are included in this sample (`core/deployment/parameters/` and `network/deployment/parameters/`), already using the tokens below, so defining the variable group is all that's left to make the pipeline path work.

**`network/deployment/parameters/platform.network.resources.parameters.bicepparam`** (backs `network/deployment/templates/platform.network.resources.bicep`):

| Bicep parameter | `#{token}#` |
|---|---|
| `AddressSpaceVirtualNetwork` | `#{hip_vnet_addressspace}#` |
| `WorkloadName` | `#{hip_workload_name}#` |
| `WorkloadShortName` | `#{hip_workload_shortname}#` |
| `EnvironmentLetter` | `#{hip_do_environmentletter}#` |
| `OrganizationName` | `#{hip_organization_name}#` |
| `OrganizationShortName` | `#{hip_organization_shortname}#` |

The full platform's version of this file also carries `AddressSpaceCoreVirtualNetwork` (`#{hip_vnet_core_addressspace}#`) and `CoreSubscriptionId` (`#{hip_core_subscription_id}#`) for the workload/core VNet split this sample doesn't have; leave those out.

**`core/deployment/parameters/platform.core.resources.parameters.bicepparam`** (backs `core/deployment/templates/platform.core.resources.bicep`):

| Bicep parameter | `#{token}#` |
|---|---|
| `AddressSpaceCoreApimanagementInternal` | `#{hip_subnet_core_apimanagement_internal}#` |
| `AddressSpaceCoreApimanagementGatewayMain` | `#{hip_subnet_core_apimanagement_gateway_main}#` |
| `ApiManagementGatewayMainVirtualNetworkType` | `#{hip_apimanagement_gateway_main_virtual_network_type}#` |
| `AddressSpaceCoreApplicationGateway` | `#{hip_subnet_core_applicationgateway}#` |
| `ApplicationGatewaySslCertificateData` | `#{hip_apimanagement_agw_ssl_certificate_data}#` |
| `ApplicationGatewaySslCertificatePassword` | `#{hip_apimanagement_agw_ssl_certificate_password}#` |
| `ApiManagementPublisherEmail` | `#{hip_apimanagement_publisher_email}#` |
| `ApiManagementPublisherName` | `#{hip_apimanagement_publisher_name}#` |
| `ApiManagementSku` | `#{hip_apimanagement_sku}#` |
| `WorkloadName` | `#{hip_workload_name}#` |
| `WorkloadShortName` | `#{hip_workload_shortname}#` |
| `EnvironmentLetter` | `#{hip_do_environmentletter}#` |
| `OrganizationName` | `#{hip_organization_name}#` |
| `OrganizationShortName` | `#{hip_organization_shortname}#` |

The full platform's version of this file also carries `AddressSpaceCoreServicebusBackend`, `AlertEmailAddress`, `AreAlertsEnabled`, `SkuServiceBus`, `TenantId`, and `TenantName`, all removed here along with Service Bus, alerting, and the Entra app registration, see [What was removed and why](#what-was-removed-and-why).

One variable is used directly as a pipeline `$(...)` variable rather than as a bicepparam token: **`hip_workload_location`**, the `-Location` argument passed to `az group create` in both `platform.core.infra.yml` and `platform.network.infra.yml`.

**Secret variables**: `hip_apimanagement_agw_ssl_certificate_data` and `hip_apimanagement_agw_ssl_certificate_password` need to be marked *secret* in the variable group, secret variables aren't automatically exposed to the replace-tokens task the way plain ones are, so confirm your pipeline step maps them explicitly (an `env:` block, or an equivalent) if substitution doesn't pick them up.

## Deploy via Azure DevOps pipeline

1. **Create the variable group.** Project settings → Pipelines → Library → *+ Variable group*, name it `HybridIntegrationPlatform-o` (the `-o` suffix matches `EnvironmentLetter: "o"` in `stages.core.yml`/`stages.network.yml`; use a different suffix and a matching stage if you want a different environment letter). Add every variable from the two tables above, plus `hip_workload_location`. Mark `hip_apimanagement_agw_ssl_certificate_data` and `hip_apimanagement_agw_ssl_certificate_password` as secret (the padlock icon next to the value).

2. **Create a service connection.** Project settings → Service connections → *New service connection* → Azure Resource Manager, scoped to the subscription you're deploying into. Name it to match the pipelines' `serviceConnectionBase` default plus the environment suffix the stage templates append, e.g. a connection named `Azure ARM - apim-full-isolation-sample - Ontwikkel` matches `core/pipeline/pipeline.yml`'s default unchanged. Either name it exactly that, or override `serviceConnectionBase` when you create the pipeline in the next step.

3. **Create the two pipelines.** Pipelines → *New pipeline* → point it at this repo → "Existing Azure Pipelines YAML file" → `/network/pipeline/pipeline.yml`. Repeat for `/core/pipeline/pipeline.yml`. Name them so it's obvious which is which, e.g. "network-infra" and "core-infra".

4. **Run network first, then core.** `platform.core.bicep` looks up the VNet built by the network deployment as an *existing* resource, so the network pipeline has to succeed at least once before the core pipeline can. After that, re-running either independently is safe.

5. **The core pipeline's DNS step still needs the Application Gateway to exist first.** It's the "Set API Management internal DNS record" step, running automatically as the last step of the core pipeline's single job, conditioned on both `hip_subnet_core_apimanagement_internal` and `hip_subnet_core_applicationgateway` being set in the variable group. Leave either blank to skip Internal-mode APIM or Application Gateway entirely.

## Verify

Once the core pipeline succeeds, read `applicationGatewayFqdn` from its run's deployment output in the Azure DevOps UI (or fetch it yourself: `az deployment group show -g "rg-<hip_organization_name>-core-<hip_do_environmentletter>" -n "core-core-template" --query "properties.outputs.applicationGatewayFqdn.value" -o tsv`), then:

```bash
curl -k "https://<applicationGatewayFqdn>/status-0123456789abcdef"
```

A `200 OK` with an empty body means Application Gateway can reach the injected APIM main gateway over its private path. `-k` is needed only if you used the self-signed certificate from Prerequisites.

## What was removed and why

The full platform repo bundles this pattern together with several unrelated concerns. All of it was stripped out here so the sample only carries what's needed to stand up private APIM + workspace gateway + WAF Application Gateway:

| Removed | Was for | Where it lived |
|---|---|---|
| Service Bus namespace + subnet + private endpoint | Messaging backbone for the wider integration platform | `platform.core.bicep`, `platform.core.types.bicep` |
| Action group, resource-health alerts | Ops alerting on APIM/Application Gateway health | `platform.core.bicep`, `api.management.bicep`, `application.gateway.bicep`, both type files |
| Log Analytics workspace, diagnostic settings | Raw log/metric export | Same files as above |
| Application Insights, APIM request-level logger | Per-API tracing/correlation | `platform.core.bicep`, `api.management.bicep` |
| Entra app registration for APIM's OAuth2 audience | Auth on published APIs | `platform.core.bicep` (`entraApiManagementAppRegistration` module, not included) |
| Workload VNet + VNet peering | Backend reachability from a separate application VNet | `platform.network.bicep`, `platform.network.types.bicep` |
| `privatelink.*` DNS zones for Key Vault, Storage, App Service, Service Bus | Private endpoint resolution for those services | `platform.network.bicep` |

None of these are hard to add back, they follow the same module pattern as everything that's here, but they'd have padded this sample with resources and parameters that don't touch the isolation pattern the two blog posts are actually about.

## Known gotchas

- **The `apim-v2-` naming.** `platform.core.bicep` names the service `apim-v2-{org}-core-{env}` (there's a `// TODO: change back to apim- without v2` comment right above it in the source). Match this exactly in the DNS script's `-ApiManagementName` and `-PrivateDnsZoneName` arguments, it's easy to typo out the `v2` and have the script silently target a resource that doesn't exist.
- **The Azure Portal will show a "De service is onderbroken" ("the service is disrupted") banner** on the APIM Overview page the moment the main gateway goes Internal. It isn't actually broken, the portal running in your browser just can't reach a management surface that's no longer public. Check the SLA/scale/API-count fields below the banner; if those resolve, the service is fine.
- **Internal mode is create-time-only in one direction, not the other.** Going from no VNet injection to injected requires recreating the instance. Flipping an already-injected instance between `External` and `Internal` (`ApiManagementGatewayMainVirtualNetworkType`) is a cheap in-place property update.
- **The Application Gateway subnet must exist before the DNS step works.** `set.apim.internal.dns.record.ps1` uses Application Gateway's backend health as its only way to verify a candidate IP; without it, DNS for the injected instance can't be configured at all. `validate.apim.applicationgateway.prerequisites.ps1`, which runs automatically as the core pipeline's first step, catches this combination before you get that far.
- **PremiumV2 provisioning is slow.** Budget 30–60+ minutes for the core pipeline's "Deploy platform core resources" step, and be aware of the ~60-minute per-subscription throttle on PremiumV2 activation attempts mentioned in the validation script, back-to-back failed attempts can compound this.

## Teardown

Neither pipeline deletes resource groups, that's left as a manual step. Using the same `hip_organization_name` / `hip_do_environmentletter` values from the variable group:

```bash
az group delete -n "rg-<hip_organization_name>-core-<hip_do_environmentletter>" --yes --no-wait
az group delete -n "rg-<hip_organization_name>-network-<hip_do_environmentletter>" --yes --no-wait
```

## Further reading

- [Part 1: VNet injection, workspaces & the workspace gateway](https://sahinozdemir.nl/deploying-azure-api-management-v2-with-vnet-injection-workspaces-and-a-workspace-gateway-the-parts-nobody-documented/)
- [Part 2: Sealing the gateway (this sample's source article)](https://sahinozdemir.nl/sealing-the-gateway-taking-api-management-v2-with-workspace-gateways-fully-private-behind-a-waf-part-2/)

## ☕ Support

If you find this project useful, consider [buying me a coffee](https://ko-fi.com/sahinozd). It helps keep the project maintained.
