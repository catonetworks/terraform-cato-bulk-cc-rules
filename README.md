# terraform-cato-bulk-cc-rules

> [!IMPORTANT]
> **Early access (beta).** This module targets the Cato Terraform provider
> `2.0.0-prerelease.1`, an **early-access / beta** release. A general-availability
> (GA) release is planned shortly, following the current evaluation period.
> Until GA ships, pin the exact prerelease version.


Bulk-manages the Cato **Client Connectivity (clientConnectivity)** policy from a single
JSON export: sections and rules (flat policy - no sub-policies exist for this
type), with ordering and publishing via `cato_bulk_cc_move_rule`.

## Usage

The module reads a JSON configuration file that defines:
- **Rules**: Individual Client Connectivity rules with their configurations
- **Sections**: Logical groupings for organizing rules
- **Rule ordering**: Defines which rules belong to which sections and their order within sections

### Resources managed

| Resource | Keyed by | Notes |
|---|---|---|
| `cato_client_connectivity_section.sections` | `section_name` | created `LAST_IN_POLICY`; ordered by the move resource |
| `cato_client_connectivity_rule.rules` | rule name | placement: managed section -> `LAST_IN_SECTION`; sectionless -> `LAST_IN_POLICY` |
| `cato_bulk_cc_move_rule.all_cc_rules` | - | orders sections (`section_index`) and rules (`index_in_section`) and **publishes** |
| `cato_client_connectivity_policy.policy` | - | optional account-level enable/disable toggle (`policy_enabled` variable) |

**Publishing:** the rule/section resources save to the draft policy only -
`cato_bulk_cc_move_rule` is this stack's single publisher. Client Connectivity ships
**disabled** on new tenants - set `policy_enabled = true` (or enable it in
the CMA) for published rules to take effect.

### Basic Example

```hcl
module "cc_rules" {
  source                  = "catonetworks/bulk-cc-rules/cato"
  cc_rules_json_file_path = "${path.module}/config_data/all_cc_rules_and_sections.json"
}
```

### JSON Configuration Structure

The JSON file should contain a nested structure with the following key components:

- `data.policy.clientConnectivity.policy.rules[]` - Array of Client Connectivity rules
- `data.policy.clientConnectivity.policy.sections[]` - Array of sections with index and name
- `data.policy.clientConnectivity.policy.rules_in_sections[]` - Mapping of rules to sections with ordering

Rule entries use `{audit, rule, properties}` wrappers; ids are retained for brownfield import.

#### Key Fields:

**Rules Array**: Each rule contains standard Client Connectivity rule properties:
`action`, `confidenceLevel`, `connectionOrigin`, `country`, `device`, `platform`,
`source{user,usersGroup}`, `sourceRange[].globalIpRange`.

**Sections Array**: Defines sections with:
- `section_index`: The order of the section in the policy
- `section_name`: The display name of the section

**Rules in Sections Array**: Maps rules to sections with:
- `index_in_section`: The order of the rule within its section
- `section_name`: The section this rule belongs to (empty string `""` for rules at the policy root)
- `rule_name`: The name of the rule to place in the section

### How Rule Ordering Works

`cato_bulk_cc_move_rule.all_cc_rules` orders sections by `section_index` and
orders rules within a section by `index_in_section`. Rows in
`rules_in_sections` whose `section_name` is `""` (a rule not placed in any
managed section) are excluded from the move resource - those rules are
created `LAST_IN_POLICY` and their relative order is creation-order only.
They're surfaced via the `unordered_rules` output for visibility.

### Parameters

- `cc_rules_json_file_path`: Path to your JSON configuration file
- `policy_enabled`: (Optional) Manage the account-level Client Connectivity policy toggle. `null` leaves the toggle unmanaged; `true`/`false` manages it via `cato_client_connectivity_policy`.
- `allow_empty_policy`: (Optional) Safety guard - fail planning when the policy JSON contains 0 rules unless explicitly allowed.

## Working with Existing Rules (Brownfield Deployments)

For brownfield deployments where you have existing Client Connectivity rules in your Cato Management Application, you can use the Cato CLI to export and import these rules into Terraform state.

### Installing and Configuring Cato CLI

1. **Install the Cato CLI:**
   ```bash
   pip3 install catocli
   ```

2. **Configure the CLI with your Cato credentials:**
   ```bash
   catocli configure set
   ```
   This will prompt you for your Cato Management Application credentials and account information.

### Exporting Existing Rules

To export your existing Client Connectivity rules and sections into the JSON format required by this module:

```bash
catocli export cc_rules --json-filename all_cc_rules_and_sections.json
```

This command will generate a JSON file containing all your existing Client Connectivity rules and sections in the correct format for this Terraform module.

### Importing Existing Rules into Terraform State (native import blocks)

The project's standard mechanism for brownfield adoption is Terraform's native
declarative `import` block (Option A, requires Terraform >= 1.7) - it lets you
preview the adoption with `terraform plan` before anything touches state.
The imperative `catocli import cc_rules_to_tf` command (Option B) remains
available as a fallback when native import blocks aren't practical (e.g. an
older Terraform), but it mutates state immediately with no plan preview, so
prefer Option A.

All `for_each` addresses above are keyed by name (`section_name` / rule
`name`), which is why the import blocks' map keys line up directly with the
exported JSON.

<details>
<summary>Option A (recommended) — native Terraform import blocks (migration.tf)</summary>

```hcl
# migration.tf — one-shot; delete after a successful `terraform apply` adopts
# the existing rules/sections into state.

locals {
  migrate_json     = jsondecode(file("${path.module}/config_data/all_cc_rules_and_sections.json"))
  migrate_policy   = local.migrate_json.data.policy.clientConnectivity.policy
  migrate_sections = { for s in local.migrate_policy.sections : s.section_name => s.section_id }
  migrate_rules    = { for rw in local.migrate_policy.rules : rw.rule.name => rw.rule.id }
}

import {
  for_each = local.migrate_sections
  to       = module.cc_rules.cato_client_connectivity_section.sections[each.key]
  id       = each.value
}

import {
  for_each = local.migrate_rules
  to       = module.cc_rules.cato_client_connectivity_rule.rules[each.key]
  id       = each.value
}

# Only if your module call sets policy_enabled to a non-null value - that's
# what makes cato_client_connectivity_policy.policy exist as index [0]. Its
# ImportState ignores the id you pass (it hardcodes state to a fixed
# singleton value), so any string works here.
import {
  to = module.cc_rules.cato_client_connectivity_policy.policy[0]
  id = "client_connectivity"
}
```

`terraform plan` against this should show `N to import, 1 to add, 0 to
change, 0 to destroy`. The "1 to add" is expected - it's
`cato_bulk_cc_move_rule.all_cc_rules`, which **cannot be imported** (the
provider implements no `ImportState` for it; it's a plan-time
ordering/publish resource with no independent API identity of its own) and is
always created fresh on the first apply after an import. Any *other* "change"
on an imported section/rule means `config_data/...` is stale versus the live
tenant - re-export with `catocli export cc_rules` and diff before applying;
never let Terraform overwrite live policy from an old backup.

`terraform apply` adopts the sections and rules into state (and creates the
move/publish resource, republishing once - a harmless no-op since content
already matches live policy). Delete `migration.tf` afterward.
</details>

<details>
<summary>Option B — catocli import cc_rules_to_tf (imperative alternative)</summary>

An imperative alternative to Option A, for when native import blocks aren't practical (e.g. scripting a fully automated onboarding pipeline). Unlike Option A, this mutates Terraform state immediately — there is no plan preview before the import happens.

```bash
catocli import cc_rules_to_tf config_data/all_cc_rules_and_sections.json \
  --module-name module.cc_rules --auto-approve
terraform plan   # expect: only cato_bulk_cc_move_rule to add
```

**Parameters:**
- `config_data/all_cc_rules_and_sections.json`: Path to your exported JSON file
- `--module-name module.cc_rules`: The name of your Terraform module instance

</details>

### Typical Brownfield Workflow

1. **Export existing rules:**
   ```bash
   catocli export cc_rules --json-filename all_cc_rules_and_sections.json
   ```

2. **Create your Terraform configuration:**
   ```hcl
   module "cc_rules" {
     source                  = "catonetworks/bulk-cc-rules/cato"
     cc_rules_json_file_path = "./config_data/all_cc_rules_and_sections.json"
   }
   ```

3. **Adopt existing state (Option A — recommended):** create `migration.tf` with the import blocks shown above, then:
   ```bash
   terraform plan    # preview: expect only "to import" (plus the move resource "to add")
   terraform apply   # adopt into state
   ```
   Delete `migration.tf` afterwards. (Option B: `catocli import cc_rules_to_tf config_data/all_cc_rules_and_sections.json --module-name module.cc_rules --auto-approve` — imperative, no plan preview.)

4. **Run Terraform plan to verify:**
   ```bash
   terraform plan
   ```
   This should show no changes if the import was successful.

### Backup and Restore Workflow

If unintended changes are made directly to rules and sections in the Cato Management Application, you can restore to the last known good state:

1. **Apply your last known good configuration:**
   ```bash
   terraform apply
   ```
   This will restore rules and sections to match your Terraform configuration.

2. **Alternatively, re-export and compare:**
   ```bash
   catocli export cc_rules --json-filename all_cc_rules_and_sections.json
   # Compare with your existing JSON file to identify changes
   ```

## Using Module Outputs

The module provides outputs that can be used for monitoring, auditing, integration with other systems, and operational insights.

<details>
<summary>Click to expand example client-side outputs</summary>

```hcl
# Basic deployment information
output "deployment_info" {
  description = "Basic information about the Client Connectivity deployment"
  value = {
    total_sections = module.cc_rules.deployment_summary.sections
    total_rules    = module.cc_rules.deployment_summary.rules
  }
}

# Quick reference for rule and section IDs
output "quick_reference" {
  description = "Quick reference maps for rules and sections"
  value = {
    section_ids = module.cc_rules.section_ids
    rule_ids    = module.cc_rules.rule_ids
  }
}

# Rules that might need attention
output "rules_needing_attention" {
  description = "Rows this module could not order because they aren't placed in a managed section"
  value       = module.cc_rules.unordered_rules
}
```
</details>

### Output Use Cases

- **`deployment_info`**: Quick deployment overview for dashboards
- **`quick_reference`**: ID mappings for referencing resources in other modules
- **`rules_needing_attention`**: Identifying rules excluded from `cato_bulk_cc_move_rule` ordering (section-less rules), for review

## Known limitations

- Ordering rows with `section_name: ""` are excluded from the move resource
  and surfaced via `unordered_rules`; their order is creation order.
- Run applies with `-parallelism=1` when several module instances share an
  account.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5.0 |
| <a name="requirement_cato"></a> [cato](#requirement\_cato) | >= 2.0.0-prerelease.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_cato"></a> [cato](#provider\_cato) | >= 2.0.0-prerelease.1 |
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [cato_bulk_cc_move_rule.all_cc_rules](https://registry.terraform.io/providers/catonetworks/cato/latest/docs/resources/bulk_cc_move_rule) | resource |
| [cato_client_connectivity_policy.policy](https://registry.terraform.io/providers/catonetworks/cato/latest/docs/resources/client_connectivity_policy) | resource |
| [cato_client_connectivity_rule.rules](https://registry.terraform.io/providers/catonetworks/cato/latest/docs/resources/client_connectivity_rule) | resource |
| [cato_client_connectivity_section.sections](https://registry.terraform.io/providers/catonetworks/cato/latest/docs/resources/client_connectivity_section) | resource |
| [terraform_data.guard_empty_policy](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_allow_empty_policy"></a> [allow\_empty\_policy](#input\_allow\_empty\_policy) | Safety guard: fail planning when the policy JSON contains 0 rules unless explicitly allowed. Protects against a truncated or wrong-tenant export destroying the live policy. Set true only for intentional greenfield/teardown. | `bool` | `false` | no |
| <a name="input_cc_rules_json_file_path"></a> [cc\_rules\_json\_file\_path](#input\_cc\_rules\_json\_file\_path) | Path to the Client Connectivity JSON export produced by `catocli export cc_rules` (data.policy.clientConnectivity.policy root). | `string` | n/a | yes |
| <a name="input_policy_enabled"></a> [policy\_enabled](#input\_policy\_enabled) | Manage the account-level Client Connectivity policy toggle. null leaves the toggle unmanaged; true/false manages it via cato\_client\_connectivity\_policy. | `bool` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_deployment_summary"></a> [deployment\_summary](#output\_deployment\_summary) | Counts of managed Client Connectivity objects. |
| <a name="output_rule_ids"></a> [rule\_ids](#output\_rule\_ids) | Map of rule name to rule id. |
| <a name="output_section_ids"></a> [section\_ids](#output\_section\_ids) | Map of section name to section id. |
| <a name="output_unordered_rules"></a> [unordered\_rules](#output\_unordered\_rules) | rules\_in\_sections rows excluded from cato\_bulk\_cc\_move\_rule (no managed section to order within). |
<!-- END_TF_DOCS -->
