# Changelog

All notable changes to this module are listed here, newest first

A new entry is added automatically by the `ChangeLog` GitHub workflow after the `Release` workflow completes successfully

<!-- releases -->

## [v2.1.0](https://github.com/Celerium/Celerium.AutoTask/releases/tag/v2.1.0) - 2026-12-18

**Full Changelog**: https://github.com/Celerium/Celerium.AutoTask/compare/2.0.0...v2.1.0

## AutoTask API Changes
 
Taken from the output of the spec comparison. Group headings below are based on endpoint paths.
 
### Summary
 
| Category | Count |
|---|---|
| Added endpoints | 8 |
| Removed endpoints | 0 |
| Changed endpoints | 1 |
| Added schemas | 3 |
| Removed schemas | 0 |
| Changed schemas | 0 |
 
The API version did not change (v1 to v1), but the contents did.
 
---
 
### Added Endpoints (8)
 
#### `/V2.0/ContractServiceBundleUnits`
 
| Method | Endpoint |
|---|---|
| GET | `/V2.0/ContractServiceBundleUnits/{id}` |
| GET | `/V2.0/ContractServiceBundleUnits/entityInformation` |
| GET | `/V2.0/ContractServiceBundleUnits/entityInformation/fields` |
| GET | `/V2.0/ContractServiceBundleUnits/entityInformation/userDefinedFields` |
| GET | `/V2.0/ContractServiceBundleUnits/query` |
| GET | `/V2.0/ContractServiceBundleUnits/query/count` |
| POST | `/V2.0/ContractServiceBundleUnits/query` |
| POST | `/V2.0/ContractServiceBundleUnits/query/count` |
 
### Removed Endpoints (0)
 
None.
 
---
 
### Changed Endpoints (1)
 
The comparison reports which part of the endpoint changed, not the individual differences.
 
| Method | Endpoint | Changed |
|---|---|---|
| GET | `/V1.0/Version` | tags, operationId, responses |
 
---
 
### Schemas
 
#### Added (3)
 
- `definitions/ContractServiceBundleRevisedModel`
- `definitions/ItemQueryResultModel[ContractServiceBundleRevisedModel,ContractServiceBundleRevised]`
- `definitions/QueryActionResult[ContractServiceBundleRevisedModel,ContractServiceBundleRevised]`
 
#### Removed
 
None.
 
#### Changed
 
None.

## [2.0.0](https://github.com/Celerium/Celerium.AutoTask/releases/tag/2.0.0) - 2026-11-29

### What's Changed
* Consistency/agents md by @Celerium in https://github.com/Celerium/Celerium.AutoTask/pull/1

### New Contributors
* @Celerium made their first contribution in https://github.com/Celerium/Celerium.AutoTask/pull/1

**Full Changelog**: https://github.com/Celerium/Celerium.AutoTask/compare/v1.0.0...2.0.0
