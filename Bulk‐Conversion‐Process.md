# ARM Template to YAML Bulk Conversion Process

![Beta](https://img.shields.io/badge/status-beta-orange) ![Conversion](https://img.shields.io/badge/feature-conversion-blue) ![Bulk](https://img.shields.io/badge/processing-bulk-green)

The **ARM Template to YAML Bulk Conversion Process** automatically detects, converts, and manages multiple Microsoft Sentinel Analytics Rules within a single ARM template. This comprehensive process transforms complex ARM templates containing multiple rules into individual, properly formatted YAML files.

## Overview

### Purpose

The bulk conversion process enables security teams to efficiently migrate collections of Sentinel Analytics Rules from ARM template format to the standardized YAML format used by SentinelCodeGuard, handling multiple rules simultaneously with intelligent naming and validation.

### Key Benefits

- **Batch Processing**: Convert multiple rules in a single operation
- **Intelligent Detection**: Automatically identifies Sentinel resources
- **Smart Naming**: Multiple naming strategies for organized output
- **Progress Tracking**: Real-time conversion progress and reporting
- **Validation Integration**: Built-in MITRE and field validation
- **Error Handling**: Comprehensive error reporting and recovery

### Common Scenarios

- **Rule Migration**: Moving from ARM-based deployments to YAML workflows
- **Template Decomposition**: Breaking down monolithic ARM templates
- **Repository Organization**: Creating structured rule repositories
- **Version Control**: Enabling individual rule tracking and versioning
- **Documentation**: Generating human-readable rule documentation

## Process Flow Overview

### High-Level Process

```text
ARM Template Input
        ↓
   Parse & Validate
        ↓
  Detect Sentinel Rules
        ↓
   Process Each Rule
        ↓
  Apply Naming Strategy
        ↓
   Generate YAML Files
        ↓
   Validation & Summary
```

### Detailed Process Steps

#### Phase 1: Template Analysis

1. **JSON Parsing**: Validate ARM template structure
2. **Schema Validation**: Verify ARM template compliance
3. **Resource Discovery**: Identify Sentinel Analytics Rules
4. **Rule Counting**: Determine total rules for processing
5. **Prerequisite Check**: Verify conversion requirements

#### Phase 2: Rule Processing

1. **Individual Extraction**: Extract each rule's properties
2. **Field Mapping**: Convert ARM properties to YAML format
3. **Data Validation**: Validate field values and formats
4. **MITRE Validation**: Verify tactics and techniques (if enabled)
5. **Enrichment**: Add missing fields with defaults

#### Phase 3: File Generation

1. **Naming Strategy Application**: Generate appropriate filenames
2. **Conflict Resolution**: Handle duplicate names
3. **YAML Formatting**: Structure and format output
4. **File Writing**: Create individual YAML files
5. **Progress Reporting**: Update conversion status

#### Phase 4: Validation & Summary

1. **Output Validation**: Verify generated YAML files
2. **Error Compilation**: Collect warnings and errors
3. **Success Metrics**: Calculate conversion statistics
4. **Summary Generation**: Create comprehensive report

## ARM Template Detection

### Supported ARM Template Structures

#### Standard ARM Template

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": { ... },
  "variables": { ... },
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "apiVersion": "2021-03-01-preview",
      "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/',parameters('id'))]",
      "properties": {
        "displayName": "Suspicious Login Activity",
        "description": "Detects suspicious login patterns",
        "severity": "Medium",
        // ... more properties
      }
    }
    // ... more Sentinel rules
  ]
}
```

#### Resource Group Deployment Template

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2018-05-01/subscriptionDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "properties": {
        "template": {
          "resources": [
            {
              "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
              // ... Sentinel rule properties
            }
          ]
        }
      }
    }
  ]
}
```

### Detection Criteria

#### Valid Sentinel Rule Resources

- **Resource Type**: `Microsoft.OperationalInsights/workspaces/providers/alertRules`
- **Required Properties**: Must contain `displayName` field
- **API Version**: Any supported Sentinel API version
- **Properties Structure**: Valid Sentinel rule configuration

#### Validation Rules

```typescript
// Detection Logic
const isSentinelRule = (resource: any) => {
    return resource.type === 'Microsoft.OperationalInsights/workspaces/providers/alertRules' &&
           resource.properties &&
           resource.properties.displayName &&
           typeof resource.properties.displayName === 'string';
};
```

## Naming Strategies

### Strategy: Display Name (Default)

#### Implementation

- **Source**: `properties.displayName` field from ARM template
- **Processing**: Sanitization for file system compatibility
- **Output**: Human-readable, descriptive filenames

#### Sanitization Rules

| Character/Pattern | Replacement | Example |
|-------------------|-------------|---------|
| Spaces | `_` (underscore) | `Suspicious Login` → `Suspicious_Login` |
| Special Characters | Removed | `Login@Risk!` → `LoginRisk` |
| Multiple Underscores | Single underscore | `User__Activity` → `User_Activity` |
| Leading/Trailing | Trimmed | `_Rule_` → `Rule` |
| Length Limit | 200 characters | Truncated with `...` |

#### Example Transformations

```json
// ARM Template Rules
{
  "displayName": "Suspicious Login Activity from Multiple Countries"
}
{
  "displayName": "Data Exfiltration via Email - High Volume"
}
{
  "displayName": "Privilege Escalation: Admin Group Modification"
}
```

```text
// Generated Filenames
Suspicious_Login_Activity_from_Multiple_Countries.yaml
Data_Exfiltration_via_Email_High_Volume.yaml
Privilege_Escalation_Admin_Group_Modification.yaml
```

### Strategy: Rule ID

#### Implementation

- **Source**: `properties.alertRuleId` or generated GUID
- **Processing**: Direct GUID usage
- **Output**: Unique, collision-free filenames

#### Benefits and Considerations

**Benefits**:

- Guaranteed unique filenames
- No naming conflicts
- Preserves traceability to original rule

**Considerations**:

- Not human-readable
- Difficult to identify rules by filename
- Requires additional documentation

#### Example Output

```text
12345678-1234-1234-1234-123456789abc.yaml
87654321-4321-4321-4321-fedcba987654.yaml
abcdef12-3456-7890-abcd-ef1234567890.yaml
```

### Strategy: Original Filename

#### Implementation

- **Source**: Original ARM template filename
- **Processing**: Sequential numbering for multiple rules
- **Output**: Template-based naming with incremental suffixes

#### Naming Pattern

```text
// Original: SecurityRules.json
SecurityRules.yaml           // First rule
SecurityRules_2.yaml         // Second rule
SecurityRules_3.yaml         // Third rule
// ... continues sequentially
```

#### Use Cases

- **Template Preservation**: Maintaining connection to source template
- **Batch Organization**: Grouping related rules by source
- **Migration Tracking**: Linking converted rules to original templates

## Conversion Configuration

### Complete Configuration Options

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.outputDirectory": "",
  "sentinelRules.conversion.includeOptionalFields": true,
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.showConversionSummary": true,
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.defaultVersion": "1.0.0",
  "sentinelRules.conversion.defaultStatus": "Available",
  "sentinelRules.conversion.handleDuplicateNames": true,
  "sentinelRules.conversion.maxFileNameLength": 200,
  "sentinelRules.conversion.continueOnError": true
}
```

### Configuration Details

#### Core Settings

**`defaultNamingStrategy`**

- **Values**: `"displayName"`, `"ruleId"`, `"original"`
- **Default**: `"displayName"`
- **Impact**: Determines how output files are named

**`outputDirectory`**

- **Type**: String (path)
- **Default**: `""` (same directory as source)
- **Impact**: Controls where converted files are saved

**`includeOptionalFields`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Whether to include non-required YAML fields

#### Processing Settings

**`preserveQueryFormatting`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Maintains original KQL query formatting

**`validateMitreOnConversion`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Validates MITRE tactics/techniques during conversion

**`autoFormatAfterConversion`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Automatically formats YAML output according to standards

#### Default Values

**`defaultVersion`**

- **Type**: String
- **Default**: `"1.0.0"`
- **Impact**: Version assigned to rules without explicit versions

**`defaultStatus`**

- **Type**: String
- **Default**: `"Available"`
- **Impact**: Status assigned to rules without explicit status

#### Error Handling

**`continueOnError`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Whether to continue processing remaining rules if one fails

**`handleDuplicateNames`**

- **Type**: Boolean
- **Default**: `true`
- **Impact**: Automatically resolves filename conflicts

## Bulk Processing Workflow

### Step-by-Step Process

#### Step 1: Template Validation

```typescript
// Validation Process
1. Parse JSON structure
2. Verify ARM template schema
3. Check for required fields ($schema, resources)
4. Validate resource array structure
5. Count Sentinel rule resources
```

**Validation Checks**:

- ✅ Valid JSON syntax
- ✅ ARM template schema compliance
- ✅ Resources array present
- ✅ At least one Sentinel rule found
- ✅ Required properties present

#### Step 2: Rule Discovery

```typescript
// Discovery Process
const sentinelRules = armTemplate.resources.filter(resource => 
    resource.type === 'Microsoft.OperationalInsights/workspaces/providers/alertRules' &&
    resource.properties &&
    resource.properties.displayName
);
```

**Discovery Criteria**:

- Correct resource type
- Properties object exists
- Display name field present
- Valid rule structure

#### Step 3: Individual Rule Processing

**For Each Rule**:

1. **Extract Properties**: Pull ARM rule properties
2. **Map Fields**: Convert to YAML field structure
3. **Validate Data**: Check field values and formats
4. **Generate Filename**: Apply naming strategy
5. **Handle Conflicts**: Resolve duplicate names
6. **Create YAML**: Format as YAML structure

#### Step 4: File Generation

**File Creation Process**:

```typescript
// File Generation Logic
for (const rule of sentinelRules) {
    1. Generate base filename
    2. Check for existing files
    3. Apply conflict resolution
    4. Create YAML content
    5. Write file to disk
    6. Record result status
}
```

### Progress Tracking

#### Real-Time Progress Updates

```text
Converting ARM template: DetectionRules.json
├── Analyzing template structure... ✅
├── Found 5 Sentinel Analytics Rules... ✅
├── Processing rules:
│   ├── [1/5] Suspicious Login Activity... ✅
│   ├── [2/5] Data Exfiltration Alert... ✅
│   ├── [3/5] Privilege Escalation... ⚠️ (1 warning)
│   ├── [4/5] Malware Detection... ✅
│   └── [5/5] Insider Threat Indicator... ❌ (conversion failed)
├── Generating summary report... ✅
└── Conversion completed: 4/5 rules successful
```

#### Progress Events

- **Template Analysis**: JSON parsing and validation
- **Rule Discovery**: Sentinel rule identification
- **Individual Processing**: Per-rule conversion status
- **File Creation**: YAML file generation
- **Summary Generation**: Final reporting

## Error Handling and Recovery

### Error Categories

#### Template-Level Errors

- **Invalid JSON**: Syntax errors in ARM template
- **Missing Schema**: ARM template lacks required schema
- **No Sentinel Rules**: Template contains no convertible rules
- **Access Denied**: Insufficient permissions to read template

#### Rule-Level Errors

- **Missing Required Fields**: Critical properties absent
- **Invalid Field Values**: Malformed or invalid data
- **MITRE Validation Failures**: Invalid tactics/techniques
- **Conversion Exceptions**: Unexpected processing errors

#### File-Level Errors

- **Write Permissions**: Cannot create output files
- **Disk Space**: Insufficient storage for output
- **Filename Conflicts**: Unresolvable naming collisions
- **Path Length**: File paths exceed system limits

### Error Recovery Strategies

#### Continue-on-Error Processing

```typescript
// Error Recovery Logic
for (const rule of sentinelRules) {
    try {
        const result = await convertRule(rule);
        results.push(result);
    } catch (error) {
        // Log error but continue processing
        results.push({
            success: false,
            errors: [error.message],
            ruleName: rule.properties.displayName
        });
        // Continue with next rule
    }
}
```

#### Graceful Degradation

- **Partial Success**: Report successful conversions even if some fail
- **Warning Collection**: Gather non-fatal issues for review
- **Fallback Values**: Use defaults for missing optional fields
- **Alternative Naming**: Auto-resolve filename conflicts

### Error Reporting

#### Detailed Error Messages

```typescript
// Error Message Structure
{
    "ruleName": "Suspicious Login Activity",
    "errors": [
        "Invalid MITRE tactic: 'InvalidTactic'",
        "Missing required field: 'severity'"
    ],
    "warnings": [
        "Query frequency format corrected: '5m' → 'PT5M'"
    ],
    "success": false
}
```

#### Summary Error Report

```text
Conversion Summary for: SecurityRules.json
═══════════════════════════════════════════
Total Rules Found: 5
Successful Conversions: 3
Failed Conversions: 2
Warnings Generated: 4

✅ Successful Rules:
   • Suspicious_Login_Activity.yaml
   • Data_Exfiltration_Alert.yaml
   • Privilege_Escalation.yaml

❌ Failed Rules:
   • Malware Detection: Missing required severity field
   • Insider Threat: Invalid MITRE technique 'T9999'

⚠️ Warnings:
   • Duration format auto-corrected in 2 rules
   • MITRE technique case corrected in 1 rule
```

## Field Mapping Process

### Core Field Transformations

#### Direct Mappings

| ARM Property | YAML Field | Transformation |
|--------------|------------|----------------|
| `displayName` | `name` | Direct copy |
| `description` | `description` | Preserve multiline format |
| `severity` | `severity` | Validate against allowed values |
| `query` | `query` | Preserve formatting |
| `tactics` | `tactics` | Array validation |
| `techniques` | `techniques` | Array validation |

#### Complex Mappings

| ARM Property | YAML Field | Transformation Logic |
|--------------|------------|---------------------|
| `enabled` | `status` | `true` → `"Available"`, `false` → `"Disabled"` |
| `queryFrequency` | `queryFrequency` | ISO 8601 format validation |
| `suppressionDuration` | `suppressionDuration` | ISO 8601 format validation |
| `incidentConfiguration` | `incidentConfiguration` | Object structure mapping |
| `entityMappings` | `entityMappings` | Array of mapping objects |

### Data Connector Transformation

#### ARM Format

```json
{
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
```

#### YAML Output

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

### Entity Mapping Transformation

#### ARM Format

```json
{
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
          "columnName": "UserName"
        }
      ]
    }
  ]
}
```

#### YAML Output

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
      - identifier: "Name"
        columnName: "UserName"
```

## Validation and Quality Assurance

### Integrated Validation

#### MITRE ATT&CK Validation

- **Framework Version**: MITRE ATT&CK v16
- **Tactic Validation**: Verifies against official tactic list
- **Technique Validation**: Supports parent and sub-techniques
- **Auto-Correction**: Fixes common formatting issues

**Example Corrections**:

```text
Original: "initial-access" → Corrected: "InitialAccess"
Original: "t1078.001" → Corrected: "T1078.001"
Invalid: "T9999" → Error: "Unknown technique T9999"
```

#### Field Format Validation

- **ISO 8601 Durations**: Auto-correct common formats
- **Severity Values**: Validate against allowed list
- **Trigger Operators**: Ensure valid operator values
- **Entity Types**: Verify supported entity types

**Example Corrections**:

```text
Duration: "5m" → "PT5M"
Duration: "1h" → "PT1H"
Duration: "1d" → "P1D"
Severity: "medium" → "Medium"
```

#### Required Field Checking

- **Critical Fields**: Ensure all required YAML fields present
- **Default Values**: Add sensible defaults for missing fields
- **Type Validation**: Verify field value types match expected

### Output Quality Control

#### YAML Structure Validation

- **Syntax Checking**: Verify valid YAML format
- **Schema Compliance**: Ensure SentinelCodeGuard compatibility
- **Field Ordering**: Apply standard field order
- **Indentation**: Consistent 2-space indentation

#### Content Validation

- **Query Preservation**: Maintain KQL structure and logic
- **Multiline Handling**: Proper YAML literal block formatting
- **Special Characters**: Escape or quote as needed
- **Unicode Support**: Handle international characters correctly

## Best Practices

### Preparation

1. **Backup Originals**: Always maintain original ARM templates
2. **Review Templates**: Manually inspect ARM templates before conversion
3. **Plan Organization**: Decide on output directory structure
4. **Configure Settings**: Set appropriate conversion options
5. **Test First**: Try conversion on small sample templates

### Processing

1. **Batch Similar Rules**: Group related rules in templates
2. **Monitor Progress**: Watch conversion progress for large templates
3. **Review Warnings**: Address validation warnings promptly
4. **Verify Output**: Spot-check converted YAML files
5. **Document Changes**: Record any manual modifications needed

### Post-Conversion

1. **Validate Rules**: Test converted rules in Sentinel
2. **Update Documentation**: Refresh rule documentation
3. **Version Control**: Commit converted files to repository
4. **Training**: Educate team on new YAML format
5. **Cleanup**: Archive original ARM templates appropriately

### Troubleshooting Common Issues

#### Large Template Performance

- **Symptom**: Slow conversion of large ARM templates
- **Solutions**:
  - Break large templates into smaller chunks
  - Increase VS Code memory allocation
  - Process during off-peak hours
  - Consider parallel processing

#### Naming Conflicts

- **Symptom**: Multiple rules with same display name
- **Solutions**:
  - Enable automatic conflict resolution
  - Use Rule ID naming strategy
  - Manually rename conflicting rules in ARM template
  - Add distinguishing details to display names

#### Query Formatting Issues

- **Symptom**: KQL queries lose formatting after conversion
- **Solutions**:
  - Ensure `preserveQueryFormatting` is enabled
  - Manually review complex queries post-conversion
  - Consider query restructuring for clarity
  - Use YAML literal blocks for complex queries

## Related Resources

- **[Single Rule Conversion](SingleRuleConversion.md)**: Converting individual ARM templates
- **[Naming Strategies](NamingStrategies.md)**: Detailed naming strategy documentation
- **[Field Mapping Reference](FieldMappingReference.md)**: Complete ARM to YAML field mapping
- **[Validation and Quality Control](ValidationAndQualityControl.md)**: Conversion validation processes

## Additional Resources

- [ARM Template Reference](https://docs.microsoft.com/azure/azure-resource-manager/templates/)
- [Sentinel Analytics Rules ARM Schema](https://docs.microsoft.com/azure/sentinel/create-analytics-rules-arm-templates)
- [YAML Specification](https://yaml.org/spec/1.2/spec.html)
- [SentinelCodeGuard Rule Templates](../RuleTemplates/)

---

*The bulk conversion process provides efficient migration from ARM templates to YAML format. Always validate converted rules in a test environment before production deployment.*
