# ARM Template to YAML Conversion Overview

![Beta](https://img.shields.io/badge/status-beta-orange) ![Conversion](https://img.shields.io/badge/feature-conversion-blue) ![ARM](https://img.shields.io/badge/source-ARM-orange) ![YAML](https://img.shields.io/badge/target-YAML-green)

The **ARM Template to YAML Conversion** feature in SentinelCodeGuard provides comprehensive functionality to transform Microsoft Sentinel Analytics Rules from Azure Resource Manager (ARM) template format to standardized YAML format, enabling better version control, readability, and integration with modern DevOps workflows.

## Overview

### What is ARM to YAML Conversion?

ARM to YAML conversion transforms Microsoft Sentinel Analytics Rules from their native ARM template JSON format into human-readable, version-control-friendly YAML files that integrate seamlessly with SentinelCodeGuard's validation, formatting, and development features.

### Why Convert from ARM to YAML?

#### Benefits of YAML Format

- **Human Readable**: Easy to read, edit, and understand
- **Version Control Friendly**: Clean diffs and merge capabilities
- **IDE Integration**: Full IntelliSense, validation, and formatting support
- **DevOps Ready**: Better integration with CI/CD pipelines
- **Collaborative**: Easier for teams to review and modify
- **Self-Documenting**: Clear structure and field organization

#### ARM Template Limitations

- **Complex JSON Structure**: Difficult to read and edit manually
- **Nested Parameters**: Complex parameter and variable references
- **Deployment Focused**: Optimized for Azure deployment, not development
- **Limited IDE Support**: Basic JSON editing without rule-specific features
- **Merge Conflicts**: JSON structure creates difficult merge scenarios

### Conversion Capabilities

#### Single Rule Conversion

- Convert individual ARM templates containing one Sentinel rule
- Direct file-to-file transformation
- Preserves all rule properties and metadata

#### Bulk Rule Conversion

- Process ARM templates containing multiple Sentinel rules
- Automatically creates separate YAML files for each rule
- Intelligent naming and organization strategies

#### Advanced Features

- **MITRE ATT&CK Validation**: Validates and corrects tactics/techniques
- **Field Mapping**: Complete ARM property to YAML field mapping
- **Query Preservation**: Maintains KQL query formatting and structure
- **Entity Mapping**: Preserves complex entity mapping configurations
- **Custom Details**: Converts alert customization and incident configuration

## Supported ARM Template Types

### Standard Sentinel Analytics Rule Templates

#### Basic ARM Structure

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "workspace": {
      "type": "string"
    }
  },
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "apiVersion": "2021-03-01-preview",
      "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/',parameters('id'))]",
      "properties": {
        "displayName": "Suspicious Login Activity",
        "description": "Detects suspicious login patterns",
        "severity": "Medium",
        "enabled": true,
        "query": "SigninLogs | where ResultType != 0",
        "queryFrequency": "PT5M",
        "queryPeriod": "PT1H",
        "triggerOperator": "GreaterThan",
        "triggerThreshold": 0,
        "tactics": ["InitialAccess"],
        "techniques": ["T1078"],
        "entityMappings": [
          {
            "entityType": "Account",
            "fieldMappings": [
              {
                "identifier": "FullName",
                "columnName": "UserPrincipalName"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

#### Converted YAML Output

```yaml
# Microsoft Sentinel Analytics Rule

id: "12345678-1234-1234-1234-123456789abc"
name: "Suspicious Login Activity"
description: "Detects suspicious login patterns"
severity: "Medium"
status: "Available"
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 0
tactics:
  - "InitialAccess"
techniques:
  - "T1078"
query: |
  SigninLogs 
  | where ResultType != 0
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
version: "1.0.0"
kind: "Scheduled"
```

### Complex ARM Templates

#### Multi-Rule Templates

ARM templates can contain multiple Sentinel Analytics Rules:

```json
{
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "properties": {
        "displayName": "Failed Login Attempts",
        // ... rule 1 properties
      }
    },
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules", 
      "properties": {
        "displayName": "Privilege Escalation Detection",
        // ... rule 2 properties
      }
    },
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "properties": {
        "displayName": "Data Exfiltration Alert",
        // ... rule 3 properties
      }
    }
  ]
}
```

**Conversion Result**: Three separate YAML files

- `Failed_Login_Attempts.yaml`
- `Privilege_Escalation_Detection.yaml`
- `Data_Exfiltration_Alert.yaml`

#### Advanced Rule Configurations

Supports all Sentinel rule features:

- **Incident Configuration**: Complex grouping and correlation settings
- **Alert Details Override**: Custom alert formatting and dynamic content
- **Custom Details**: Additional metadata and investigation context
- **Suppression Settings**: Alert suppression and deduplication
- **Entity Mappings**: Complex entity extraction and mapping

## Conversion Process Flow

### High-Level Workflow

```text
ARM Template Input
       ↓
JSON Parsing & Validation
       ↓
Sentinel Rule Detection
       ↓
Field Mapping & Transformation
       ↓
MITRE & Entity Validation
       ↓
YAML Generation & Formatting
       ↓
File Creation & Summary
```

### Detailed Process Steps

#### Phase 1: Input Processing

1. **File Selection**: User selects ARM template JSON file
2. **JSON Parsing**: Validate JSON syntax and structure
3. **Schema Validation**: Verify ARM template compliance
4. **Resource Discovery**: Identify Sentinel Analytics Rule resources

#### Phase 2: Rule Extraction

1. **Rule Identification**: Filter for Sentinel rule resource types
2. **Property Extraction**: Extract rule properties from ARM structure
3. **Validation**: Verify required fields and data integrity
4. **Count Determination**: Calculate total rules for processing

#### Phase 3: Data Transformation

1. **Field Mapping**: Convert ARM properties to YAML fields
2. **Data Type Conversion**: Transform values to appropriate types
3. **Format Standardization**: Apply consistent formatting rules
4. **Default Application**: Add missing fields with sensible defaults

#### Phase 4: Validation & Enhancement

1. **MITRE Validation**: Verify tactics and techniques against ATT&CK framework
2. **Entity Validation**: Check entity types and field mappings
3. **Query Preservation**: Maintain KQL formatting and structure
4. **Field Ordering**: Apply standard field organization

#### Phase 5: Output Generation

1. **Naming Strategy**: Apply configured file naming approach
2. **Conflict Resolution**: Handle duplicate names automatically
3. **YAML Formatting**: Structure output according to standards
4. **File Creation**: Write individual YAML files to disk

#### Phase 6: Summary & Reporting

1. **Result Compilation**: Gather conversion statistics and outcomes
2. **Error Collection**: Compile warnings and error messages
3. **Summary Display**: Present results to user
4. **File Navigation**: Provide quick access to converted files

## Key Features

### Intelligent Field Mapping

#### Comprehensive Property Support

| ARM Property | YAML Field | Transformation |
|--------------|------------|----------------|
| `displayName` | `name` | Direct mapping |
| `description` | `description` | Multiline preservation |
| `severity` | `severity` | Value validation |
| `enabled` | `status` | Boolean to enum conversion |
| `tactics` | `tactics` | Array with MITRE validation |
| `techniques` | `techniques` | Array with MITRE validation |
| `query` | `query` | Formatting preservation |
| `queryFrequency` | `queryFrequency` | ISO 8601 validation |
| `entityMappings` | `entityMappings` | Complex object mapping |
| `incidentConfiguration` | `incidentConfiguration` | Nested object preservation |

#### Automatic Data Type Conversion

- **Boolean to String**: `enabled: true` → `status: "Available"`
- **Duration Formats**: Auto-correct to ISO 8601 format
- **Severity Normalization**: Standardize severity values
- **Operator Mapping**: `GreaterThan` → `gt`, `Equal` → `eq`

### MITRE ATT&CK Integration

#### Framework Validation

- **Version**: Uses MITRE ATT&CK v16 framework data
- **Tactic Validation**: Verifies against official tactic list
- **Technique Validation**: Supports parent and sub-techniques
- **Auto-Correction**: Fixes common formatting and casing issues

#### Example Corrections

```yaml
# Before Conversion (ARM)
"tactics": ["initial-access", "lateral-movement"]
"techniques": ["t1078", "t1078.001", "t1021"]

# After Conversion (YAML)
tactics:
  - "InitialAccess"
  - "LateralMovement"
techniques:
  - "T1078"
  - "T1078.001"
  - "T1021"
```

### Query Preservation

#### KQL Format Maintenance

- **Whitespace Preservation**: Maintains original spacing and indentation
- **Comment Preservation**: Keeps KQL comments intact
- **Multiline Structure**: Uses YAML literal blocks for readability
- **Syntax Integrity**: Preserves KQL syntax and structure

#### Example Query Preservation

```yaml
# ARM Template Query (compressed)
"query": "SecurityEvent\n| where EventID == 4624\n| where LogonType == 2\n// Interactive logons only\n| summarize count() by Account"

# YAML Output (formatted)
query: |
  SecurityEvent
  | where EventID == 4624
  | where LogonType == 2
  // Interactive logons only
  | summarize count() by Account
```

### Flexible Naming Strategies

#### Display Name Strategy (Default)

- **Source**: Rule's `displayName` property
- **Processing**: File system sanitization
- **Output**: `Suspicious_Login_Activity.yaml`
- **Benefit**: Human-readable, self-documenting filenames

#### Rule ID Strategy

- **Source**: Rule's unique identifier (GUID)
- **Processing**: Direct GUID usage
- **Output**: `12345678-1234-1234-1234-123456789abc.yaml`
- **Benefit**: Guaranteed unique filenames, no conflicts

#### Original Filename Strategy

- **Source**: Original ARM template filename
- **Processing**: Sequential numbering for multiple rules
- **Output**: `template.yaml`, `template_2.yaml`, `template_3.yaml`
- **Benefit**: Maintains connection to source template

## How to Use

### Method 1: Right-Click Context Menu (Recommended)

#### Steps

1. **Locate ARM Template**: Find your `.json` ARM template file in VS Code Explorer
2. **Right-Click**: Right-click on the JSON file
3. **Select Conversion**: Choose "Convert ARM Template to YAML"
4. **Monitor Progress**: Watch the conversion progress indicator
5. **Review Results**: Check the conversion summary dialog
6. **Access Files**: Navigate to the generated YAML files

#### Visual Workflow

```text
Explorer Panel
├── SecurityRules.json              ← Right-click here
│   ├── Convert ARM Template to YAML ← Select this option
├── (conversion progress appears)
├── Conversion Summary Dialog        ← Review results
└── Generated Files:
    ├── Suspicious_Login_Activity.yaml
    ├── Data_Exfiltration_Alert.yaml
    └── Privilege_Escalation.yaml
```

### Method 2: Command Palette

#### Steps

1. **Open Command Palette**: Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
2. **Type Command**: Enter "Sentinel: Convert ARM Template to YAML"
3. **Select File**: Choose the ARM template file when prompted
4. **Monitor Conversion**: Watch progress in output channel
5. **Review Results**: Check conversion summary and generated files

### Method 3: Direct File Opening

#### Steps

1. **Open ARM Template**: Open the JSON ARM template file in VS Code editor
2. **Access Command**: Use Command Palette or right-click in editor
3. **Execute Conversion**: Run conversion command
4. **Review Output**: Check results and generated files

## Conversion Examples

### Example 1: Simple Authentication Rule

#### ARM Template Input

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "apiVersion": "2021-03-01-preview",
      "properties": {
        "displayName": "Multiple Failed Login Attempts",
        "description": "Detects users with multiple failed login attempts",
        "severity": "Medium",
        "enabled": true,
        "query": "SigninLogs | where ResultType != 0 | summarize FailedAttempts = count() by UserPrincipalName | where FailedAttempts > 5",
        "queryFrequency": "PT5M",
        "queryPeriod": "PT1H",
        "triggerOperator": "GreaterThan",
        "triggerThreshold": 0,
        "tactics": ["InitialAccess"],
        "techniques": ["T1078", "T1110"]
      }
    }
  ]
}
```

#### YAML Output

```yaml
# Microsoft Sentinel Analytics Rule

id: "12345678-1234-1234-1234-123456789abc"
name: "Multiple Failed Login Attempts"
description: "Detects users with multiple failed login attempts"
severity: "Medium"
status: "Available"
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 0
tactics:
  - "InitialAccess"
techniques:
  - "T1078"
  - "T1110"
query: |
  SigninLogs 
  | where ResultType != 0 
  | summarize FailedAttempts = count() by UserPrincipalName 
  | where FailedAttempts > 5
version: "1.0.0"
kind: "Scheduled"
```

### Example 2: Advanced Rule with Custom Configuration

#### ARM Template Input

```json
{
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "properties": {
        "displayName": "Advanced Threat Detection",
        "description": "Multi-stage attack detection with custom alerting",
        "severity": "High",
        "enabled": true,
        "query": "SecurityEvent | where EventID in (4728, 4732) | extend GroupMod = TargetUserName",
        "queryFrequency": "PT5M",
        "queryPeriod": "PT1H",
        "triggerOperator": "GreaterThan",
        "triggerThreshold": 0,
        "tactics": ["PrivilegeEscalation", "Persistence"],
        "techniques": ["T1078.001", "T1098"],
        "suppressionDuration": "PT5H",
        "suppressionEnabled": false,
        "incidentConfiguration": {
          "createIncident": true,
          "groupingConfiguration": {
            "enabled": true,
            "reopenClosedIncident": false,
            "lookbackDuration": "PT5H",
            "matchingMethod": "AllEntities"
          }
        },
        "alertDetailsOverride": {
          "alertDisplayNameFormat": "Advanced threat detected: {{UserPrincipalName}}",
          "alertDescriptionFormat": "User {{UserPrincipalName}} triggered advanced threat detection"
        },
        "customDetails": {
          "ThreatLevel": "High",
          "DetectionType": "Advanced"
        },
        "entityMappings": [
          {
            "entityType": "Account",
            "fieldMappings": [
              {
                "identifier": "FullName",
                "columnName": "UserPrincipalName"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

#### YAML Output

```yaml
# Microsoft Sentinel Analytics Rule

id: "87654321-4321-4321-4321-fedcba987654"
name: "Advanced Threat Detection"
description: "Multi-stage attack detection with custom alerting"
severity: "High"
status: "Available"
requiredDataConnectors:
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 0
tactics:
  - "PrivilegeEscalation"
  - "Persistence"
techniques:
  - "T1078.001"
  - "T1098"
query: |
  SecurityEvent 
  | where EventID in (4728, 4732) 
  | extend GroupMod = TargetUserName
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
suppressionDuration: "PT5H"
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Advanced threat detected: {{UserPrincipalName}}"
  alertDescriptionFormat: "User {{UserPrincipalName}} triggered advanced threat detection"
customDetails:
  ThreatLevel: "High"
  DetectionType: "Advanced"
version: "1.0.0"
kind: "Scheduled"
```

## Benefits and Use Cases

### Development Workflow Benefits

#### Version Control Integration

- **Clean Diffs**: YAML structure provides readable version differences
- **Merge Friendly**: Easier conflict resolution compared to JSON
- **Branch Management**: Better support for feature branches and rule variations
- **History Tracking**: Clear change history and attribution

#### Collaborative Development

- **Code Reviews**: Easier rule review process with readable YAML
- **Documentation**: Self-documenting rule structure
- **Team Onboarding**: Simplified rule understanding for new team members
- **Knowledge Sharing**: Better rule sharing and reuse across teams

#### DevOps Integration

- **CI/CD Pipelines**: Better integration with automation workflows
- **Testing**: Easier rule testing and validation in pipelines
- **Deployment**: Simplified deployment processes with YAML
- **Infrastructure as Code**: Better alignment with IaC practices

### Migration Scenarios

#### Legacy Rule Modernization

- Convert existing ARM-based rule collections
- Modernize rule development workflows
- Improve rule maintainability and documentation
- Enable advanced IDE features and validation

#### Repository Restructuring

- Organize rules by category, team, or environment
- Create standardized rule repositories
- Implement rule governance and approval processes
- Enable better rule discovery and reuse

#### Tool Consolidation

- Consolidate rule development in single IDE
- Unify rule format across different deployment methods
- Simplify rule development and testing workflows
- Reduce context switching between different tools

## Limitations and Considerations

### Current Limitations

#### ARM Template Complexity

- **Parameter Dependencies**: Complex parameter references may require manual adjustment
- **Variable Substitution**: Dynamic ARM variables need manual resolution
- **Nested Templates**: Linked templates require separate conversion
- **Conditional Logic**: ARM conditions not directly translatable

#### Validation Scope

- **Runtime Validation**: Some validations only occur during Sentinel deployment
- **Environment Dependencies**: Some ARM features depend on specific Azure environments
- **API Version Differences**: Different ARM API versions may have varying support

### Best Practices

#### Pre-Conversion

1. **Review ARM Templates**: Manually inspect templates before conversion
2. **Backup Originals**: Always maintain original ARM template copies
3. **Test Environment**: Use test Sentinel workspace for validation
4. **Configuration Review**: Set appropriate conversion options

#### Post-Conversion

1. **Validate Output**: Review converted YAML files for accuracy
2. **Test Rules**: Deploy and test converted rules in Sentinel
3. **Update Documentation**: Refresh rule documentation and metadata
4. **Version Control**: Commit converted files to repository

#### Ongoing Maintenance

1. **Regular Updates**: Keep conversion tools updated
2. **Feedback Integration**: Report issues and provide feedback
3. **Process Documentation**: Document team conversion procedures
4. **Training**: Educate team on YAML format and workflows

## Related Resources

- **[Bulk Conversion Process](BulkConversionProcess.md)**: Detailed bulk conversion workflow
- **[Configuration Options](ConfigurationOptions.md)**: Complete configuration reference
- **[Field Mapping Reference](FieldMappingReference.md)**: ARM to YAML field mappings
- **[Naming Strategies](NamingStrategies.md)**: File naming approach documentation

## Additional Resources

- [ARM Template Documentation](https://docs.microsoft.com/azure/azure-resource-manager/templates/)
- [Sentinel Analytics Rules ARM Reference](https://docs.microsoft.com/azure/sentinel/create-analytics-rules-arm-templates)
- [YAML Specification](https://yaml.org/spec/1.2/spec.html)
- [SentinelCodeGuard Rule Templates](../RuleTemplates/)
- [Microsoft Sentinel Documentation](https://docs.microsoft.com/azure/sentinel/)

---

*ARM to YAML conversion enables modern rule development workflows while preserving all rule functionality and metadata. Always validate converted rules in a test environment before production deployment.*