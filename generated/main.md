<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-sql-server?ref=1.6.2"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9, < 2.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0, < 6.0 |
| <a name="requirement_random"></a> [random](#requirement\_random) | ~> 3.5 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0, < 6.0 |
| <a name="provider_random"></a> [random](#provider\_random) | ~> 3.5 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_elastic_pool"></a> [elastic\_pool](#module\_elastic\_pool) | git::https://github.com/miljodir/terraform-azurerm-avm-res-sql-server.git//modules/elasticpool | v1.1.0 |
| <a name="module_network_vars"></a> [network\_vars](#module\_network\_vars) | git@github.com:miljodir/cp-shared.git//modules/public_nw_ips | public_nw_ips/v1 |

## Resources

| Name | Type |
|------|------|
| [azurerm_mssql_database.db](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mssql_database) | resource |
| [azurerm_mssql_firewall_rule.known_pips](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mssql_firewall_rule) | resource |
| [azurerm_mssql_firewall_rule.sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mssql_firewall_rule) | resource |
| [azurerm_mssql_server.sqlsrv](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mssql_server) | resource |
| [azurerm_mssql_virtual_network_rule.sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mssql_virtual_network_rule) | resource |
| [azurerm_private_endpoint.sqlsrv_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_resource_group.sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [random_password.password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_string.unique](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |
| [azurerm_resource_group.rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/resource_group) | data source |
| [azurerm_subscription.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/subscription) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Virtual Network subnet id where private endpoints should be created. | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | Admin username for SQL server. Defaults to 'sqlserveradmin'. | `string` | `"sqlserveradmin"` | no |
| <a name="input_azuread_administrator"></a> [azuread\_administrator](#input\_azuread\_administrator) | n/a | <pre>list(object({<br/>    azuread_authentication_only = optional(bool, true)<br/>    login_username              = optional(string, "MDIR SQL Admins PIM")<br/>    object_id                   = optional(string, "0820ef72-b3ef-4b39-aebd-1d1912ef0df9")<br/>    tenant_id                   = optional(string, "f999e2e9-5aa8-467f-9eca-df0d6c4eaf13")<br/>  }))</pre> | <pre>[<br/>  {<br/>    "azuread_authentication_only": true,<br/>    "login_username": "MDIR SQL Admins PIM",<br/>    "object_id": "0820ef72-b3ef-4b39-aebd-1d1912ef0df9",<br/>    "tenant_id": "f999e2e9-5aa8-467f-9eca-df0d6c4eaf13"<br/>  }<br/>]</pre> | no |
| <a name="input_create_managed_identity"></a> [create\_managed\_identity](#input\_create\_managed\_identity) | Create system assigned managed identity for SQL server? Defaults to false. | `bool` | `false` | no |
| <a name="input_create_private_endpoint"></a> [create\_private\_endpoint](#input\_create\_private\_endpoint) | Create private endpoint for the SQL server? Defaults to true. | `bool` | `true` | no |
| <a name="input_create_resource_group"></a> [create\_resource\_group](#input\_create\_resource\_group) | Create resource group? Defaults to true. | `bool` | `true` | no |
| <a name="input_databases"></a> [databases](#input\_databases) | Map of objects containing information on databases to be created. | <pre>map(object({<br/>    sku_name                    = optional(string),           # Sku name for database. Many possibilities .Defaults to "GP_S_Gen5_1" which means serverless 1 vcore.<br/>    min_capacity                = optional(number),           # Minimum capacity for standalone GP_S serverless databases. Omitted/null defaults to 0.5; explicit zero is preserved.<br/>    auto_pause_delay_in_minutes = optional(number),           # Auto-pause delay for standalone GP_S serverless databases. Omitted/null defaults to 60 minutes; -1 disables auto-pause.<br/>    storage_account_type        = optional(string),           # Storage account type for database backup. Possible values are Geo, GeoZone, Local and Zone. Defaults to Local.<br/>    license_type                = optional(string),           # License type for hybrid benefit. LicenseIncluded (regular) or BasePrice(Hybrid benefit). Defaults to LicenseIncluded.<br/>    collation                   = optional(string),           # Collation for database. Defaults to "Danish_Norwegian_CI_AS".<br/>    max_size_gb                 = optional(number),           # Database size in GB. Omitted/null defaults to 50 for GP_S SKUs and 32 otherwise, including pooled databases.<br/>    capacity_unit               = optional(string),           # The capacity unit for database. Either Serverless or Provisioned. Only applicable if using vCore server type. Defaults to Serverless.<br/>    creation_source_database_id = optional(string),           # The resource ID of the source database if create_mode is not Default. Defaults to null.<br/>    create_mode                 = optional(string, "Default") # The creation mode of the database. Defaults to Default.<br/>    restore_point_in_time       = optional(string),           # The point in time to restore from if create_mode is PointInTimeRestore. Defaults to null.<br/>    long_term_retention_policy = optional(object({<br/>      monthly_retention = optional(string) # See own comment below<br/>      week_of_year      = optional(number) # See own comment below<br/>      weekly_retention  = optional(string) # See own comment below<br/>      yearly_retention  = optional(string) # See own comment below<br/>    }))<br/>    short_term_retention_policy = optional(object({<br/>      backup_interval_in_hours = optional(number, 12) # See own comment below<br/>      retention_days           = optional(number, 7)  # See own comment below<br/>    }))<br/>    use_elastic_pool = optional(bool) # Whether this database should be placed in the elastic pool. Defaults to true when an elastic pool is configured on the module. Set to false to opt out and use a standalone SKU instead.<br/>    })<br/>  )</pre> | <pre>{<br/>  "defaultdb": {}<br/>}</pre> | no |
| <a name="input_dns_resource_group_name"></a> [dns\_resource\_group\_name](#input\_dns\_resource\_group\_name) | Resource Group Name where DNS zone is located. | `string` | `"p-dns-pri"` | no |
| <a name="input_elastic_pool"></a> [elastic\_pool](#input\_elastic\_pool) | Optional elastic pool configuration for databases created by this module. When set, the module provisions an elastic pool using the Azure AVM elasticpool submodule and assigns all databases to it by default. Individual databases can opt out by setting use\_elastic\_pool = false in their database configuration. | <pre>object({<br/>    name                           = optional(string)<br/>    license_type                   = optional(string, "LicenseIncluded")<br/>    maintenance_configuration_name = optional(string, "SQL_Default")<br/>    max_size_bytes                 = optional(number)<br/>    max_size_gb                    = optional(number, 50)<br/>    per_database_settings = optional(object({<br/>      min_capacity = optional(number, 0)<br/>      max_capacity = optional(number, 2)<br/>    }), {})<br/>    sku = optional(object({<br/>      name     = optional(string, "GP_Gen5")<br/>      capacity = optional(number, 2)<br/>      tier     = optional(string, "GeneralPurpose")<br/>      family   = optional(string, "Gen5")<br/>    }), {})<br/>    zone_redundant = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_express_vulnerability_assessment_enabled"></a> [express\_vulnerability\_assessment\_enabled](#input\_express\_vulnerability\_assessment\_enabled) | Enable Express Vulnerability Assessment for SQL server? Defaults to false. | `bool` | `false` | no |
| <a name="input_firewall_rules"></a> [firewall\_rules](#input\_firewall\_rules) | Map of objects containing information on firewall rules to be created. | <pre>map(object({<br/>    start_ip_address = optional(string)<br/>    end_ip_address   = optional(string)<br/>  }))</pre> | `{}` | no |
| <a name="input_location"></a> [location](#input\_location) | Location for all resources involved. | `string` | `"norwayeast"` | no |
| <a name="input_minimum_tls_version"></a> [minimum\_tls\_version](#input\_minimum\_tls\_version) | Minimum TLS version the SQL server supports. Valid values 1.0, 1.1, 1.2. Defaults to 1.2 (preferred). | `string` | `"1.2"` | no |
| <a name="input_password_length"></a> [password\_length](#input\_password\_length) | Length of password for SQL server. Defaults to 16. | `number` | `16` | no |
| <a name="input_publicly_available"></a> [publicly\_available](#input\_publicly\_available) | Should SQL server be publicly available? Defaults to false. | `bool` | `false` | no |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource Group Name where resources should be placed. Defaults to auto-generated name for creating rg. | `string` | `null` | no |
| <a name="input_server_name"></a> [server\_name](#input\_server\_name) | Name of the SQL server. Defaults to auto-generated name. | `string` | `null` | no |
| <a name="input_transparent_data_encryption_key_vault_key_id"></a> [transparent\_data\_encryption\_key\_vault\_key\_id](#input\_transparent\_data\_encryption\_key\_vault\_key\_id) | The Key Vault Key ID to use for Transparent Data Encryption. Defaults to null. | `string` | `null` | no |
| <a name="input_unique"></a> [unique](#input\_unique) | Provide a unique string if you want to use an already generated one. | `string` | `null` | no |
| <a name="input_virtual_network_rules"></a> [virtual\_network\_rules](#input\_virtual\_network\_rules) | Map of objects containing information on virtual network rules to be created. A service endpoint for Microsoft.Sql is required at the target subnet. | <pre>map(object({<br/>    subnet_id = optional(string)<br/>  }))</pre> | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_access_script"></a> [access\_script](#output\_access\_script) | The script to grant your application access the database. This is currently done manually by a member of the SQL Server's Entra group admins. The group name not necessarily correct for your situation |
| <a name="output_elastic_pool"></a> [elastic\_pool](#output\_elastic\_pool) | The SQL elastic pool resource when created. |
| <a name="output_elastic_pool_id"></a> [elastic\_pool\_id](#output\_elastic\_pool\_id) | The SQL elastic pool resource ID when created. |
| <a name="output_private_ip"></a> [private\_ip](#output\_private\_ip) | The database private IP if created. |
| <a name="output_server"></a> [server](#output\_server) | The SQL Server resource |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.6.2 (2026-11-23)
* PR [#24](https://github.com/miljodir/terraform-azurerm-sql-server/pull/24) - Use AzureRM 5 compatible elastic pool fork

```
Use the SQL elastic pool fork v1.1.0, compatible with AzureRM 4.31+ and 5.x.

The reason for using the fork is that the upstream submodule is locked on 4.x provider.
```

## 1.6.1 (2026-11-18)
* PR [#22](https://github.com/miljodir/terraform-azurerm-sql-server/pull/22) - Fix omitted and null SQL database defaults

```
Fix omitted/null database settings to apply documented defaults: 0.5 minimum capacity and 60-minute auto-pause for standalone serverless databases, 50 GB for GP_S databases and 32 GB otherwise. Default missing/null short-term retention fields to 7 days and 12 hours. Preserve explicit values, including zero minimum capacity and disabled auto-pause, and existing elastic-pool opt-out behavior. Existing consumers relying on provider defaults may see changes in their next plan.
```

## 1.6.0 (2026-07-29)
* PR [#20](https://github.com/miljodir/terraform-azurerm-sql-server/pull/20) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.5.1 (2026-06-03)
* PR [#18](https://github.com/miljodir/terraform-azurerm-sql-server/pull/18) - admin password cannot be set if has been true

```
Avoiding issues in edge cases where re-enabling local SQL auth

`administrator_login_password` cannot be changed once `azuread_administrator.0.azuread_authentication_only = true`
```

## 1.5.0 (2026-06-03)
* PR [#19](https://github.com/miljodir/terraform-azurerm-sql-server/pull/19) - Add output for script to run

```
Adds SQL output which needs to be run to grant access.
The group name will not always be correct, especially if using managed identity.
In some cases db_owner will not be required (depends on how migrations are run)
```

## 1.4.2 (2026-05-01)
* PR [#16](https://github.com/miljodir/terraform-azurerm-sql-server/pull/16) - db: ignore changes to enclave_type

```
See https://github.com/hashicorp/terraform-provider-azurerm/issues/24195 for context
```

## 1.4.1 (2026-04-28)
* PR [#15](https://github.com/miljodir/terraform-azurerm-sql-server/pull/15) - Allow per-database opt-out of elastic pool via use_elastic_pool flag

```
Add use_elastic_pool per-database flag to allow individual databases to opt out of the elastic pool while siblings continue to use it.
```

## 1.3.3 (2025-06-27)
* PR [#12](https://github.com/miljodir/terraform-azurerm-sql-server/pull/12) - Enable express vuln assessment by default if prod

```
Avoids issues with "changes made outside terraform"
Feature seems to require Defender for SQL enabled at the subscription level to work
```

## 1.3.2 (2025-04-03)
* PR [#11](https://github.com/miljodir/terraform-azurerm-sql-server/pull/11) - Ensure prod databases have geo redundant backup

```
Ensure prod databases have geo redundant backup by default
```

## 1.3.1 (2025-03-24)
* PR [#10](https://github.com/miljodir/terraform-azurerm-sql-server/pull/10) - Do not set auto pause unless serverless

```
Serverless validation has changed
```

## 1.3.0 (2025-02-04)
* PR [#9](https://github.com/miljodir/terraform-azurerm-sql-server/pull/9) - removes dns record from module

```
removes dns record from module
```

## 1.2.0 (2025-01-28)
* PR [#7](https://github.com/miljodir/terraform-azurerm-sql-server/pull/7) - Ensure SQL Servers prefixed "d-" get some automatic openings

```
This will require whoever is running terraform init to also have access to the repository containing the IPs which are to be whitelisted.
The idea is that SQL Servers prefixed "d-" get some automatic firewall openings from certain public IPs.
```

## 1.1.2 (2025-01-28)
* PR [#8](https://github.com/miljodir/terraform-azurerm-sql-server/pull/8) - Add lifecycle block to ignore changes for ttl and tags in private DNS…

```
Add lifecycle block to ignore changes for ttl and tags in private DNS
```

## 1.1.1 (2025-01-15)
* PR [#6](https://github.com/miljodir/terraform-azurerm-sql-server/pull/6) - ignore changes to private_dns_zone_group

```
ignore changes to private_dns_zone_group in private endpoint resources
```

## 1.1.0 (2025-01-14)
* PR [#5](https://github.com/miljodir/terraform-azurerm-sql-server/pull/5) - Add optional block for virtual network rules

```
Add support for 0-n azurerm_mssql_virtual_network_rule
```

## 1.0.5 (2024-09-02)
* PR [#3](https://github.com/miljodir/terraform-azurerm-sql-server/pull/3) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.0.0 (2023-11-29)
* PR [#1](https://github.com/miljodir/terraform-azurerm-sql-server/pull/1) - Create v1 tag

```
Create v1 tag of existing module
```