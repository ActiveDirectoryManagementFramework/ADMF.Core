# Changelog

## 1.4.27 (2026-12-11)

- Upd: Compare-AdcProperty - added `-Ignore` parameter to more neatly override ignored comparisons
- Upd: Compare-AdcProperty - added `-NullValue` parameter, to better handle inequal $null states between configuration and AD
- Fix: PrivilegedGroupSet DomainAdmins - Fails to enumerate domains in one-way trust scenarios
- Fix: PrivilegedGroupSet DomainAdminsEx - Fails to enumerate domains in one-way trust scenarios

## 1.4.23 (2026-10-09)

- Fix: Access Rules - "NoFixConfig" option within AccessRules wasn't respected. (issue [#81](https://github.com/ActiveDirectoryManagementFramework/DomainManagement/issues/81) | Thanks @AndiBellstedt, harvested from PR [#82](https://github.com/ActiveDirectoryManagementFramework/DomainManagement/pull/82))
- Fix: Convert-DMSchemaGuid - added alias to undo breaking change rename / migration of command
- Fix: Compare-AdcAccessRuleIdentity - on PS5.1, failure to resolve an identity will lead to the use of the previous identity, rather than just using the SID that cannot be resolved

## 1.4.20 (2026-06-19)

- New: Tool: Privileged Group Set - support tool for ACL, allowing multiple acceptable owners for a resource
- Upd: Component AccessRuleMode - moved over from DomainManagement
- Upd: Component AccessRules - partially moved over from DomainManagement
- Upd: Component DomainCredentials - moved over from DomainManagement
- Upd: Component ObjectCategories - moved over from DomainManagement
- Upd: Tools - moved over most of the Identity resolution tools from DomainManagement
- Upd: Get-AdcObjectDefaultPermission - moved over from DomainManagement and Get-DMObjectDefaultPermission
- Upd: New-AdcPSSession - added `Server` alias for parameter `ComputerName`, to allow using the same connection hashtable for AD and PSRemoting commands.

## 1.2.12 (2025-10-31)

- New: Remoting config handling, to allow specifying the settings used during invocation.

## 1.1.9 (2023-05-16)

- New: Command Write-AdcChangeLog - Writes a log entry for change objects.
- Upd: New-AdcChange - added `Data` parameter, to accept additional properties to include in the object.
- Upd: New-AdcChange - added `ToString` parameter, to allow overriding default display styles.

## 1.1.6 (2023-02-10)

- New: Command Compare-AdcProperty - Helper function simplifying the changes processing of Test-* commands.
- New: Command New-AdcChange - Create a new change object.

## 1.1.4 (2022-03-17)

- Upd: New Exchange CU Version definitions

## 1.1.3 (2021-03-04)

- New: Command Sync-AdcObject - Replicate a single item between DCs.
- New: Command Get-AdcExchangeVersion - Get a list of exchange versions and the various identifiers to see which has been deployed.
- Upd: Incremented PSFramework minimum version.

## 1.0.0 (2020-09-10)

- Initial Release
