# ARM Template to YAML Field Mapping Reference

![Beta](https://img.shields.io/badge/status-beta-orange) ![Mapping](https://img.shields.io/badge/feature-field--mapping-purple) ![Reference](https://img.shields.io/badge/type-reference-blue)

This comprehensive reference guide documents the complete field mapping process used when converting Microsoft Sentinel Analytics Rules from ARM template format to YAML format. Understanding these mappings is essential for successful conversion and validation of converted rules.

## Overview

### Field Mapping Purpose

Field mapping transforms ARM template properties into their equivalent YAML fields, ensuring:

- **Semantic Preservation**: All rule functionality is maintained
- **Format Standardization**: Consistent YAML structure across all rules
- **Validation Compliance**: Output meets SentinelCodeGuard validation requirements
- **Data Integrity**: No loss of configuration or metadata

### Mapping Categories

Field mappings are organized into several categories:

- **[Core Identification Fields](#core-identification-fields)**: Basic rule identity and metadata
- **[Configuration Fields](#configuration-fields)**: Rule behavior and settings
- **[Timing and Execution](#timing-and-execution)**: Frequency and trigger configuration
- **[MITRE ATT&CK Mapping](#mitre-attck-mapping)**: Tactics and techniques
- **[Data Source Configuration](#data-source-configuration)**: Required connectors and data types
- **[Query and Logic](#query-and-logic)**: Detection logic and query formatting
- **[Entity Mappings](#entity-mappings)**: Entity extraction and correlation
- **[Incident Configuration](#incident-configuration)**: Incident creation and grouping
- **[Advanced Features](#advanced-features)**: Custom details, alerting, and suppression

## Core Identification Fields

### Rule Identification

#### `id` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `name` property (GUID extraction) | `id` | Extract GUID from resource name |
| `properties.alertRuleId` | `id` | Direct mapping if available |
| Not specified | `id` | Generate new GUID |

**ARM Template Examples**:

```json
// Method 1: GUID in resource name
{
  "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/','12345678-1234-1234-1234-123456789abc')]",
  "properties": { ... }
}

// Method 2: Explicit alertRuleId
{
  "properties": {
    "alertRuleId": "87654321-4321-4321-4321-fedcba987654",
    ...
  }
}

// Method 3: No ID specified (generates new GUID)
{
  "properties": {
    "displayName": "Rule Name",
    ...
  }
}
```

**YAML Output**:

```yaml
# Method 1 & 2: Extracted/specified GUID
id: "12345678-1234-1234-1234-123456789abc"

# Method 3: Generated GUID
id: "abcdef12-3456-7890-abcd-ef1234567890"
```

#### `name` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.displayName` | `name` | Direct copy with validation |

**ARM Template**:

```json
{
  "properties": {
    "displayName": "Suspicious Login Activity from Multiple Countries"
  }
}
```

**YAML Output**:

```yaml
name: "Suspicious Login Activity from Multiple Countries"
```

#### `description` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.description` | `description` | Multiline formatting preservation |

**ARM Template**:

```json
{
  "properties": {
    "description": "This rule detects suspicious login activity\\nfrom multiple geographic locations\\nwithin a short time period."
  }
}
```

**YAML Output**:

```yaml
description: |
  This rule detects suspicious login activity
  from multiple geographic locations
  within a short time period.
```

#### `version` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.templateVersion` | `version` | Direct mapping or default |
| Not specified | `version` | Use configured default (typically "1.0.0") |

**ARM Template**:

```json
{
  "properties": {
    "templateVersion": "2.1.0"
  }
}
```

**YAML Output**:

```yaml
version: "2.1.0"
```

#### `kind` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `kind` property | `kind` | Direct mapping with validation |
| Not specified | `kind` | Default to "Scheduled" |

**Supported Kind Values**:

- `"Scheduled"` - Standard scheduled analytics rules
- `"NRT"` - Near Real-Time analytics rules

## Configuration Fields

### Severity and Status

#### `severity` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.severity` | `severity` | Case normalization and validation |

**Severity Normalization**:

```typescript
// Conversion Logic
const validSeverities = ['Low', 'Medium', 'High', 'Critical'];
const normalizedSeverity = severity.toLowerCase();
const validSeverity = validSeverities.find(s => s.toLowerCase() === normalizedSeverity);
return validSeverity || 'Medium';  // Default fallback
```

**ARM Template Examples**:

```json
// Various input formats
{ "severity": "high" }      // → "High"
{ "severity": "MEDIUM" }    // → "Medium" 
{ "severity": "critical" }  // → "Critical"
{ "severity": "invalid" }   // → "Medium" (default)
```

**YAML Output**:

```yaml
severity: "High"
```

#### `status` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.enabled: true` | `status` | `"Available"` |
| `properties.enabled: false` | `status` | `"Disabled"` |
| Not specified | `status` | Use configured default (typically "Available") |

**ARM Template**:

```json
{
  "properties": {
    "enabled": false
  }
}
```

**YAML Output**:

```yaml
status: "Disabled"
```

## Timing and Execution

### Query Timing Configuration

#### `queryFrequency` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.queryFrequency` | `queryFrequency` | ISO 8601 format validation and correction |

**Format Normalization**:

```typescript
// Auto-correction examples
"5m"           → "PT5M"      // Minutes
"1h"           → "PT1H"      // Hours  
"2d"           → "P2D"       // Days
"PT30M"        → "PT30M"     // Already valid
"15 minutes"   → "PT15M"     // Text parsing
```

**ARM Template**:

```json
{
  "properties": {
    "queryFrequency": "5m"
  }
}
```

**YAML Output**:

```yaml
queryFrequency: "PT5M"
```

#### `queryPeriod` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.queryPeriod` | `queryPeriod` | ISO 8601 format validation and correction |

**Validation Rules**:

- Must be valid ISO 8601 duration format
- Must be greater than or equal to `queryFrequency`
- Auto-corrects common duration formats

### Trigger Configuration

#### `triggerOperator` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.triggerOperator` | `triggerOperator` | Operator normalization |

**Operator Mapping**:

```typescript
// ARM to YAML operator mapping
"GreaterThan"    → "gt"
"LessThan"       → "lt"
"Equal"          → "eq"
"NotEqual"       → "ne"
"gt"             → "gt"      // Already valid
"invalid"        → "gt"      // Default fallback
```

**ARM Template**:

```json
{
  "properties": {
    "triggerOperator": "GreaterThan"
  }
}
```

**YAML Output**:

```yaml
triggerOperator: "gt"
```

#### `triggerThreshold` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.triggerThreshold` | `triggerThreshold` | Direct numeric mapping |
| Not specified | `triggerThreshold` | Default to 0 |

**ARM Template**:

```json
{
  "properties": {
    "triggerThreshold": 5
  }
}
```

**YAML Output**:

```yaml
triggerThreshold: 5
```

## MITRE ATT&CK Mapping

### Tactics Mapping

#### `tactics` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.tactics` | `tactics` | Array validation and MITRE normalization |

**MITRE Tactic Normalization**:

```typescript
// Auto-correction examples
"initial-access"     → "InitialAccess"
"lateral-movement"   → "LateralMovement"
"privilege-escalation" → "PrivilegeEscalation"
"defense-evasion"    → "DefenseEvasion"
```

**ARM Template**:

```json
{
  "properties": {
    "tactics": ["initial-access", "lateral-movement"]
  }
}
```

**YAML Output**:

```yaml
tactics:
  - "InitialAccess"
  - "LateralMovement"
```

### Techniques Mapping

#### `techniques` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.techniques` | `techniques` | Array validation and technique ID normalization |

**Technique ID Normalization**:

```typescript
// Auto-correction examples
"t1078"          → "T1078"       // Case correction
"T1078.001"      → "T1078.001"   // Already valid
"1078"           → "T1078"       // Add T prefix
"t1078.1"        → "T1078.001"   // Sub-technique zero-padding
```

**ARM Template**:

```json
{
  "properties": {
    "techniques": ["t1078", "T1078.001", "t1110"]
  }
}
```

**YAML Output**:

```yaml
techniques:
  - "T1078"
  - "T1078.001"
  - "T1110"
```

### Additional MITRE Fields

#### `relevantTechniques` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.relevantTechniques` | `relevantTechniques` | Same normalization as techniques |

**ARM Template**:

```json
{
  "properties": {
    "relevantTechniques": ["t1110", "t1558"]
  }
}
```

**YAML Output**:

```yaml
relevantTechniques:
  - "T1110"
  - "T1558"
```

## Data Source Configuration

### Required Data Connectors

#### `requiredDataConnectors` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.requiredDataConnectors` | `requiredDataConnectors` | Array of connector objects |
| Not specified | `requiredDataConnectors` | Generate placeholder based on query |

**Complex Connector Mapping**:

**ARM Template**:

```json
{
  "properties": {
    "requiredDataConnectors": [
      {
        "connectorId": "AzureActiveDirectory",
        "dataTypes": ["SigninLogs", "AuditLogs"]
      },
      {
        "connectorId": "SecurityEvents",
        "dataTypes": ["SecurityEvent"]
      }
    ]
  }
}
```

**YAML Output**:

```yaml
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
      - "AuditLogs"
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
```

**Auto-Detection Logic** (when not specified):

```typescript
// Query-based connector detection
if (query.includes("SigninLogs")) {
  return [{ connectorId: "AzureActiveDirectory", dataTypes: ["SigninLogs"] }];
}
if (query.includes("SecurityEvent")) {
  return [{ connectorId: "SecurityEvents", dataTypes: ["SecurityEvent"] }];
}
// Default fallback
return [{ connectorId: "YourConnectorId", dataTypes: ["YourDataType"] }];
```

## Query and Logic

### Query Formatting

#### `query` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.query` | `query` | Format preservation with escape sequence handling |

**Query Format Preservation**:

**ARM Template** (escaped):

```json
{
  "properties": {
    "query": "SecurityEvent\\n| where EventID == 4624\\n| where LogonType == 2\\n// Interactive logons only\\n| summarize count() by Account"
  }
}
```

**YAML Output** (formatted):

```yaml
query: |
  SecurityEvent
  | where EventID == 4624
  | where LogonType == 2
  // Interactive logons only
  | summarize count() by Account
```

**Escape Sequence Handling**:

```typescript
// Format conversion logic
const formattedQuery = query
  .replace(/\\r\\n/g, '\n')    // Convert \r\n to line breaks
  .replace(/\\n/g, '\n')       // Convert \n to line breaks
  .replace(/\\r/g, '\n')       // Convert \r to line breaks
  .replace(/\\t/g, '    ')     // Convert \t to 4 spaces
  .trim();
```

## Entity Mappings

### Entity Configuration

#### `entityMappings` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.entityMappings` | `entityMappings` | Complex object array mapping |
| Not specified | `entityMappings` | Generate default Account mapping |

**Complex Entity Mapping**:

**ARM Template**:

```json
{
  "properties": {
    "entityMappings": [
      {
        "entityType": "Account",
        "fieldMappings": [
          {
            "identifier": "FullName",
            "columnName": "UserPrincipalName"
          },
          {
            "identifier": "Name",
            "columnName": "AccountName"
          }
        ]
      },
      {
        "entityType": "IP",
        "fieldMappings": [
          {
            "identifier": "Address",
            "columnName": "SourceIPAddress"
          }
        ]
      }
    ]
  }
}
```

**YAML Output**:

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
      - identifier: "Name"
        columnName: "AccountName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "SourceIPAddress"
```

### Supported Entity Types

| Entity Type | Supported Identifiers | Common Use Cases |
|-------------|----------------------|------------------|
| `Account` | `FullName`, `Name`, `UPNSuffix`, `AadUserId` | User identification |
| `IP` | `Address` | Network source tracking |
| `Host` | `HostName`, `DnsDomain`, `NetBiosName` | Computer/server identification |
| `URL` | `Url` | Web resource tracking |
| `File` | `Name`, `Directory` | File system monitoring |
| `FileHash` | `Algorithm`, `Value` | File integrity checking |
| `Process` | `ProcessId`, `CommandLine` | Process monitoring |
| `DNS` | `DomainName` | DNS query tracking |

## Incident Configuration

### Incident Management

#### `incidentConfiguration` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.incidentConfiguration` | `incidentConfiguration` | Complex object preservation |
| Not specified | `incidentConfiguration` | Optional - added if `includeOptionalFields` is true |

**Complex Incident Configuration**:

**ARM Template**:

```json
{
  "properties": {
    "incidentConfiguration": {
      "createIncident": true,
      "groupingConfiguration": {
        "enabled": true,
        "reopenClosedIncident": false,
        "lookbackDuration": "PT5H",
        "matchingMethod": "AllEntities",
        "groupByEntities": ["Account", "IP"],
        "groupByAlertDetails": ["DisplayName"],
        "groupByCustomDetails": ["RiskScore"]
      }
    }
  }
}
```

**YAML Output**:

```yaml
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
    groupByEntities:
      - "Account"
      - "IP"
    groupByAlertDetails:
      - "DisplayName"
    groupByCustomDetails:
      - "RiskScore"
```

### Event Grouping

#### `eventGroupingSettings` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.eventGroupingSettings` | `eventGroupingSettings` | Object preservation |

**ARM Template**:

```json
{
  "properties": {
    "eventGroupingSettings": {
      "aggregationKind": "AlertPerResult"
    }
  }
}
```

**YAML Output**:

```yaml
eventGroupingSettings:
  aggregationKind: "AlertPerResult"
```

## Advanced Features

### Alert Customization

#### `alertDetailsOverride` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.alertDetailsOverride` | `alertDetailsOverride` | Complex object with template variables |

**ARM Template**:

```json
{
  "properties": {
    "alertDetailsOverride": {
      "alertDisplayNameFormat": "Suspicious activity detected for {{UserPrincipalName}}",
      "alertDescriptionFormat": "User {{UserPrincipalName}} triggered {{RuleName}} with {{ThreatLevel}} severity",
      "alertSeverityColumnName": "ThreatLevel",
      "alertDynamicProperties": [
        {
          "alertProperty": "ProductComponentName",
          "value": "CustomDetection"
        }
      ]
    }
  }
}
```

**YAML Output**:

```yaml
alertDetailsOverride:
  alertDisplayNameFormat: "Suspicious activity detected for {{UserPrincipalName}}"
  alertDescriptionFormat: "User {{UserPrincipalName}} triggered {{RuleName}} with {{ThreatLevel}} severity"
  alertSeverityColumnName: "ThreatLevel"
  alertDynamicProperties:
    - alertProperty: "ProductComponentName"
      value: "CustomDetection"
```

### Custom Details

#### `customDetails` Field Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.customDetails` | `customDetails` | Key-value mapping preservation |

**ARM Template**:

```json
{
  "properties": {
    "customDetails": {
      "AttackStage": "InitialAccess",
      "ConfidenceScore": "HighConfidence",
      "ThreatActor": "Unknown",
      "DataClassification": "Confidential"
    }
  }
}
```

**YAML Output**:

```yaml
customDetails:
  AttackStage: "InitialAccess"
  ConfidenceScore: "HighConfidence"
  ThreatActor: "Unknown"
  DataClassification: "Confidential"
```

### Suppression Configuration

#### Suppression Field Mappings

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.suppressionDuration` | `suppressionDuration` | ISO 8601 duration validation |
| `properties.suppressionEnabled` | `suppressionEnabled` | Boolean preservation |

**ARM Template**:

```json
{
  "properties": {
    "suppressionDuration": "PT5H",
    "suppressionEnabled": false
  }
}
```

**YAML Output**:

```yaml
suppressionDuration: "PT5H"
suppressionEnabled: false
```

## Field Ordering and Structure

### Standard YAML Field Order

The conversion process applies consistent field ordering according to SentinelCodeGuard standards:

```yaml
# Standard field order
id: "..."
name: "..."
description: "..."
severity: "..."
status: "..."
requiredDataConnectors: [...]
queryFrequency: "..."
queryPeriod: "..."
triggerOperator: "..."
triggerThreshold: 0
tactics: [...]
techniques: [...]
relevantTechniques: [...]  # If present
tags: [...]               # If present
query: |
  ...
entityMappings: [...]
incidentConfiguration: {...}  # If present
eventGroupingSettings: {...}  # If present
suppressionDuration: "..."    # If present
suppressionEnabled: false     # If present
alertDetailsOverride: {...}   # If present
customDetails: {...}          # If present
version: "..."
kind: "..."
```

## Default Values and Fallbacks

### Default Value Application

When ARM template fields are missing, the conversion process applies sensible defaults:

| Missing Field | Default Value | Reasoning |
|---------------|---------------|-----------|
| `severity` | `"Medium"` | Safe middle-ground severity |
| `status` | `"Available"` | Assumes rule should be active |
| `queryFrequency` | `"PT5M"` | Common 5-minute interval |
| `queryPeriod` | `"PT5M"` | Matches frequency for NRT-style rules |
| `triggerOperator` | `"gt"` | Most common threshold operation |
| `triggerThreshold` | `0` | Trigger on any results |
| `version` | `"1.0.0"` | Initial version number |
| `kind` | `"Scheduled"` | Standard rule type |

### Placeholder Generation

For complex missing fields, meaningful placeholders are generated:

**Missing Data Connectors**:

```yaml
requiredDataConnectors:
  - connectorId: "YourConnectorId"
    dataTypes:
      - "YourDataType"
```

**Missing Entity Mappings**:

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "YourColumnName"
```

**Missing Query**:

```yaml
query: |
  // Enter your KQL query here
  // Replace this with your actual query
```

## Validation and Error Handling

### Field Validation Rules

During mapping, the following validations are performed:

#### Required Field Validation

- **Critical Fields**: `name`, `description`, `severity`
- **Detection Logic**: `query` (unless placeholder)
- **Timing**: `queryFrequency`, `queryPeriod`

#### Format Validation

- **GUID Format**: `id` field must be valid GUID
- **ISO 8601 Durations**: `queryFrequency`, `queryPeriod`, `suppressionDuration`
- **MITRE Framework**: Tactics and techniques against ATT&CK v16
- **Enum Values**: Severity, trigger operator, entity types

#### Cross-Field Validation

- **Timing Consistency**: `queryPeriod` ≥ `queryFrequency`
- **Threshold Logic**: `triggerThreshold` appropriate for `triggerOperator`
- **Entity Consistency**: Entity field mappings match query output

### Common Mapping Issues and Resolutions

#### Issue: Invalid Duration Formats

**Problem**: ARM template contains non-ISO 8601 durations
**Resolution**: Auto-convert to valid format with warning

```text
Input:  "5 minutes"
Output: "PT5M"
Warning: "Duration format auto-corrected: '5 minutes' → 'PT5M'"
```

#### Issue: Unknown MITRE Techniques

**Problem**: ARM template contains invalid technique IDs
**Resolution**: Flag as warning, include in output for manual review

```text
Input:  ["T1078", "T9999", "T1110"]
Output: ["T1078", "T9999", "T1110"]
Warning: "Unknown MITRE technique 'T9999' - please verify"
```

#### Issue: Missing Required Data Connectors

**Problem**: ARM template lacks data connector specification
**Resolution**: Generate placeholder based on query analysis

```text
Query: "SigninLogs | where..."
Generated:
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
```

## Best Practices

### Pre-Conversion Preparation

1. **Review ARM Templates**: Manually inspect for completeness
2. **Standardize Formats**: Use consistent duration and severity formats
3. **Complete Metadata**: Ensure all required fields are populated
4. **Test Queries**: Validate KQL syntax in Log Analytics

### Post-Conversion Validation

1. **Field Completeness**: Verify all required fields are present
2. **MITRE Accuracy**: Validate tactics and techniques mapping
3. **Query Integrity**: Test converted queries in Sentinel
4. **Entity Mapping**: Verify entity fields match query output

### Configuration Optimization

1. **Enable Validation**: Use MITRE and entity validation features
2. **Preserve Formatting**: Maintain query structure and comments
3. **Include Optional Fields**: Generate complete, self-documenting YAML
4. **Choose Appropriate Naming**: Select naming strategy for your workflow

## Related Resources

- **[Configuration Options](ConfigurationOptions.md)**: Detailed conversion configuration
- **[Bulk Conversion Process](BulkConversionProcess.md)**: Multi-rule conversion workflow
- **[Conversion Overview](ConversionOverview.md)**: General conversion functionality
- **[Validation Features](../Validation/ValidationFeatures.md)**: Post-conversion validation

## Additional Resources

- [ARM Template Reference](https://docs.microsoft.com/azure/azure-resource-manager/templates/)
- [Sentinel Analytics Rules Documentation](https://docs.microsoft.com/azure/sentinel/detect-threats-built-in)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [YAML Specification](https://yaml.org/spec/1.2/spec.html)

---

*This field mapping reference ensures accurate conversion from ARM templates to YAML format while preserving all rule functionality and adding appropriate validations.*
