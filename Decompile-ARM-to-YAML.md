# Decompile ARM to YAML

![Beta](https://img.shields.io/badge/status-beta-orange) ![Conversion](https://img.shields.io/badge/feature-conversion-blue) ![Bulk](https://img.shields.io/badge/processing-bulk-green)

The **Decompile ARM to YAML** feature transforms Microsoft Sentinel Analytics Rules from ARM (Azure Resource Manager) JSON templates into clean, maintainable YAML files optimised for development workflows and version control. This powerful conversion capability bridges the gap between Azure's deployment format and modern rule authoring practices.

## Overview

### Purpose

The ARM to YAML conversion feature addresses the critical need for transforming Sentinel Analytics Rules from their native ARM template deployment format into developer-friendly YAML files. When Sentinel rules are exported from the Azure portal or distributed as part of security solutions, they arrive in ARM template format—a structure optimised for Azure Resource Manager deployment but challenging for direct editing and maintenance.

### Key Benefits

- **Developer-Friendly Format**: Transform complex ARM JSON into readable YAML
- **Bulk Processing**: Convert multiple rules simultaneously from a single template
- **Intelligent Validation**: Automatic MITRE ATT&CK framework validation
- **Smart Naming**: Multiple file naming strategies for organised output
- **Quality Assurance**: Built-in field validation and format normalisation
- **Version Control Ready**: Generate files optimised for Git workflows

### Common Use Cases

- **Rule Migration**: Moving from ARM-based deployments to YAML-centric workflows
- **Template Decomposition**: Breaking down monolithic ARM templates into manageable components
- **Documentation Enhancement**: Creating human-readable rule definitions from deployment artifacts
- **Development Workflow Integration**: Enabling rule editing within development environments
- **Repository Organisation**: Establishing structured rule libraries with proper version control

## What This Feature Does

### The Transformation Process

The conversion feature performs a sophisticated multi-stage transformation that goes far beyond simple format conversion. It intelligently parses ARM template structures, extracts Sentinel Analytics Rule resources, validates and normalises the data, then reconstructs it as properly formatted YAML files following Microsoft Sentinel best practices.

**ARM Template Input Example**:
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
      "apiVersion": "2022-11-01-preview",
      "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/',guid())]",
      "kind": "Scheduled",
      "properties": {
        "displayName": "Suspicious Login Activity Detection",
        "description": "Identifies multiple failed login attempts from single source",
        "severity": "Medium",
        "enabled": true,
        "query": "SecurityEvent\\r\\n| where EventID == 4625\\r\\n| summarize FailedAttempts = count() by IpAddress, bin(TimeGenerated, 5m)\\r\\n| where FailedAttempts > 5",
        "queryFrequency": "PT5M",
        "queryPeriod": "PT5M",
        "triggerOperator": "GreaterThan",
        "triggerThreshold": 0,
        "tactics": ["CredentialAccess", "InitialAccess"],
        "techniques": ["T1110", "T1078"],
        "requiredDataConnectors": [
          {
            "connectorId": "SecurityEvents",
            "dataTypes": ["SecurityEvent"]
          }
        ]
      }
    }
  ]
}
```

**YAML Output Result**:
```yaml
id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
name: Suspicious Login Activity Detection
description: Identifies multiple failed login attempts from single source
severity: Medium
requiredDataConnectors:
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
queryFrequency: PT5M
queryPeriod: PT5M
triggerOperator: gt
triggerThreshold: 0
status: Available
tactics:
  - CredentialAccess
  - InitialAccess
techniques:
  - T1110
  - T1078
query: |
  SecurityEvent
  | where EventID == 4625
  | summarize FailedAttempts = count() by IpAddress, bin(TimeGenerated, 5m)
  | where FailedAttempts > 5
entityMappings:
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: IpAddress
version: 1.0.0
kind: Scheduled
```

### Intelligent Resource Detection

The feature automatically scans ARM templates to identify Sentinel Analytics Rule resources amongst potentially hundreds of other Azure resources. It specifically targets resources with the type `Microsoft.OperationalInsights/workspaces/providers/alertRules` and validates their structure to ensure they represent valid Sentinel rules.

**Detection Criteria**:
- Correct ARM resource type identification
- Presence of required properties structure
- Validation of display name and query fields
- API version compatibility checking
- Rule completeness verification

### Advanced Data Processing

The conversion engine performs extensive data transformation and validation to ensure output quality:

**Duration Normalisation**: ARM templates often contain duration values in various formats. The converter intelligently normalises these to proper ISO 8601 format, ensuring consistency and compatibility with Sentinel requirements.

**Query Formatting**: KQL queries embedded in ARM templates frequently contain escaped characters and compressed formatting. The converter processes these queries, removing escape sequences, restoring proper line breaks, and improving readability whilst preserving the original query logic.

**Field Validation**: All converted fields undergo validation against Sentinel requirements, with automatic correction of common issues such as case sensitivity in MITRE tactics, operator name normalisation, and severity level standardisation.

**Structure Ordering**: Generated YAML files follow the standardised field ordering established by SentinelCodeGuard, ensuring consistency and professional presentation across all converted rules.

## How to Access the Feature

### Context Menu Access

The most intuitive method for accessing the conversion feature is through VS Code's context menu system. When working with JSON files that potentially contain ARM templates:

1. **Right-click** on any JSON file in the Explorer panel or whilst editing
2. **Locate** the "Decompile ARM to YAML" option in the context menu
3. **Select** the option to initiate conversion

The context menu option intelligently appears only for JSON files and when the conversion feature is enabled in your configuration settings, providing a clean and relevant user interface.

### Command Palette Integration

For users who prefer keyboard-driven workflows or need to access the feature when no JSON file is currently active:

1. **Open** Command Palette with `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
2. **Type** "Sentinel: Decompile ARM to YAML"
3. **Select** the command from the filtered results
4. **Choose** your ARM template file when prompted

This approach provides flexibility to convert files from anywhere in your workspace without requiring them to be open in the editor first.

### File Selection Intelligence

The conversion feature employs intelligent file selection logic:

- **Active Editor Priority**: If a JSON file is currently open and active, it becomes the conversion target
- **Context Menu Selection**: Files selected via right-click are automatically processed
- **File Picker Fallback**: When no suitable file is active, a file selection dialog appears
- **Validation Check**: Only files containing valid ARM templates with Sentinel rules proceed to conversion

## Conversion Process Workflow

### Phase 1: Template Analysis and Validation

**JSON Structure Parsing**: The process begins with comprehensive JSON parsing, validating syntax and structure to ensure the file represents a properly formatted ARM template.

**Schema Compliance Verification**: The converter validates the presence of required ARM template elements, including the `$schema` property, `contentVersion`, and `resources` array.

**Sentinel Rule Discovery**: Within the resources array, the system identifies entries with the specific resource type `Microsoft.OperationalInsights/workspaces/providers/alertRules` that indicate Sentinel Analytics Rules.

**Resource Validation**: Each identified rule undergoes validation to ensure it contains the minimum required properties for successful conversion, including `displayName` and `query` fields.

### Phase 2: Rule Processing and Transformation

**Property Extraction**: For each validated rule, the converter extracts all relevant properties from the ARM template structure, handling nested objects and arrays appropriately.

**Field Mapping**: ARM template properties are mapped to their corresponding YAML equivalents, with consideration for naming convention differences and structural variations.

**Data Normalisation**: Field values undergo normalisation processes:
- Duration fields are converted to ISO 8601 format
- Severity levels are validated and corrected
- MITRE tactics and techniques are verified against the current framework
- Trigger operators are normalised to standard abbreviations

**Query Processing**: KQL queries receive special attention:
- Escape sequences are converted to actual line breaks
- Indentation is improved for readability
- Unnecessary whitespace is cleaned whilst preserving structure
- Comments and formatting are maintained where possible

### Phase 3: File Generation and Organisation

**Filename Generation**: Based on the configured naming strategy, appropriate filenames are generated:
- **Display Name Strategy**: Creates descriptive filenames from rule names
- **Rule ID Strategy**: Uses unique identifiers for guaranteed uniqueness
- **Original Strategy**: Derives names from the source template filename

**YAML Structure Creation**: The converter constructs proper YAML structures with:
- Correct field ordering following SentinelCodeGuard standards
- Appropriate indentation and formatting
- Literal block formatting for multiline content
- Proper handling of special characters and Unicode

**File System Operations**: Generated YAML files are written to the configured output directory with appropriate permissions and metadata.

### Phase 4: Validation and Reporting

**Output Validation**: Each generated YAML file undergoes validation to ensure:
- Syntactic correctness of YAML structure
- Compliance with SentinelCodeGuard schema requirements
- Preservation of original rule logic and intent
- Proper encoding and character handling

**Summary Generation**: A comprehensive conversion report is compiled, including:
- Total number of rules processed
- Successful conversion count
- Failed conversion details with specific error messages
- Warning notifications for potential issues
- Recommendations for manual review items

## Field Mapping Reference

### Core Identification Fields

Understanding how ARM template properties map to YAML fields is essential for successful conversion validation.

#### Rule Identification Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `name` property (GUID extraction) | `id` | Extract GUID from ARM resource name |
| Generated GUID | `id` | Create new unique identifier if none exists |
| `properties.displayName` | `name` | Direct copy with validation |
| `properties.description` | `description` | Multiline formatting preservation |
| `properties.templateVersion` | `version` | Direct mapping or default "1.0.0" |
| `kind` property | `kind` | Direct mapping or default "Scheduled" |

**ARM Template Example**:
```json
{
  "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/','12345678-1234-1234-1234-123456789abc')]",
  "kind": "Scheduled",
  "properties": {
    "displayName": "Suspicious Login Activity",
    "description": "This rule detects suspicious login activity\\nfrom multiple geographic locations",
    "templateVersion": "2.1.0"
  }
}
```

**YAML Output**:
```yaml
id: 12345678-1234-1234-1234-123456789abc
name: Suspicious Login Activity
description: |
  This rule detects suspicious login activity
  from multiple geographic locations
version: 2.1.0
kind: Scheduled
```

### Configuration Fields Mapping

#### Severity and Status Conversion

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.severity` | `severity` | Case normalisation and validation |
| `properties.enabled: true` | `status` | `"Available"` |
| `properties.enabled: false` | `status` | `"Disabled"` |

**Severity Normalisation Examples**:
- `"high"` → `"High"`
- `"MEDIUM"` → `"Medium"`
- `"invalid"` → `"Medium"` (default fallback)

### Timing and Execution Mapping

#### Query Timing Configuration

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.queryFrequency` | `queryFrequency` | ISO 8601 format validation |
| `properties.queryPeriod` | `queryPeriod` | ISO 8601 format validation |
| `properties.triggerOperator` | `triggerOperator` | Operator normalisation |
| `properties.triggerThreshold` | `triggerThreshold` | Direct numeric mapping |

**Duration Format Normalisation**:
- `"5m"` → `"PT5M"`
- `"1h"` → `"PT1H"`
- `"2d"` → `"P2D"`
- `"15 minutes"` → `"PT15M"`

**Trigger Operator Mapping**:
- `"GreaterThan"` → `"gt"`
- `"LessThan"` → `"lt"`
- `"Equal"` → `"eq"`
- `"NotEqual"` → `"ne"`

### MITRE ATT&CK Framework Mapping

#### Tactics and Techniques Conversion

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.tactics` | `tactics` | Array validation with MITRE normalisation |
| `properties.techniques` | `techniques` | Array validation with technique ID normalisation |

**MITRE Tactic Normalisation**:
- `"initial-access"` → `"InitialAccess"`
- `"lateral-movement"` → `"LateralMovement"`
- `"privilege-escalation"` → `"PrivilegeEscalation"`

**Technique ID Normalisation**:
- `"t1078"` → `"T1078"`
- `"1078"` → `"T1078"`
- `"t1078.1"` → `"T1078.001"`

### Data Source Configuration Mapping

#### Required Data Connectors

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.requiredDataConnectors` | `requiredDataConnectors` | Array of connector objects |

**ARM Template Example**:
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
  - connectorId: AzureActiveDirectory
    dataTypes:
      - SigninLogs
      - AuditLogs
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
```

### Query and Logic Mapping

#### Query Formatting Conversion

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.query` | `query` | Format preservation with escape sequence handling |

**Query Format Processing**:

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

### Entity Mappings Conversion

#### Entity Configuration Mapping

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.entityMappings` | `entityMappings` | Complex object array mapping |

**ARM Template Example**:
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
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: UserPrincipalName
      - identifier: Name
        columnName: AccountName
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: SourceIPAddress
```

### Advanced Features Mapping

#### Incident Configuration

| ARM Source | YAML Target | Transformation |
|------------|-------------|----------------|
| `properties.incidentConfiguration` | `incidentConfiguration` | Complex object preservation |
| `properties.eventGroupingSettings` | `eventGroupingSettings` | Object preservation |
| `properties.alertDetailsOverride` | `alertDetailsOverride` | Complex object with template variables |
| `properties.customDetails` | `customDetails` | Key-value mapping preservation |
| `properties.suppressionDuration` | `suppressionDuration` | ISO 8601 duration validation |
| `properties.suppressionEnabled` | `suppressionEnabled` | Boolean preservation |

### Field Ordering and Structure

The conversion process applies consistent field ordering according to SentinelCodeGuard standards:

```yaml
# Standard YAML field order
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
query: |
  ...
entityMappings: [...]
incidentConfiguration: {...}    # If present
eventGroupingSettings: {...}    # If present
suppressionDuration: "..."      # If present
suppressionEnabled: false       # If present
alertDetailsOverride: {...}     # If present
customDetails: {...}            # If present
version: "..."
kind: "..."
```

### Default Values and Fallbacks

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

**Missing Data Connectors Placeholder**:
```yaml
requiredDataConnectors:
  - connectorId: YourConnectorId
    dataTypes:
      - YourDataType
```

**Missing Entity Mappings Placeholder**:
```yaml
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: YourColumnName
```

## Configuration Options

### Basic Configuration Settings

#### Conversion Feature Control

**Enable ARM Template Conversion**
- **Setting**: `sentinelRules.conversion.enabled`
- **Default**: `true`
- **Description**: Master control for enabling or disabling the entire ARM-to-YAML conversion feature
- **Impact**: When disabled, removes conversion commands from menus and command palette

#### Output Management

**Output Directory**
- **Setting**: `sentinelRules.conversion.outputDirectory`
- **Default**: `""` (empty - uses source file directory)
- **Description**: Specifies the directory where converted YAML files will be created
- **Impact**: Enables organised file structure and separation of converted content from source templates

**Default Naming Strategy**
- **Setting**: `sentinelRules.conversion.defaultNamingStrategy`
- **Values**: `"displayName"`, `"ruleId"`, `"original"`
- **Default**: `"displayName"`
- **Description**: Determines the strategy for generating output filenames
- **Impact**: Controls file organisation and naming conventions

### Advanced Processing Configuration

#### Data Processing Options

**Include Optional Fields**
- **Setting**: `sentinelRules.conversion.includeOptionalFields`
- **Default**: `true`
- **Description**: Controls whether optional fields with default values are included in converted YAML
- **Impact**: 
  - When `true`: Creates comprehensive rule definitions with all available fields
  - When `false`: Produces minimal files focused on essential fields only

**Preserve Query Formatting**
- **Setting**: `sentinelRules.conversion.preserveQueryFormatting`
- **Default**: `true`
- **Description**: Determines how KQL queries are processed during conversion
- **Impact**:
  - When `true`: Maintains original query structure whilst cleaning up escape sequences
  - When `false`: Applies more aggressive formatting that may alter original structure

#### Validation Integration

**Validate MITRE on Conversion**
- **Setting**: `sentinelRules.conversion.validateMitreOnConversion`
- **Default**: `true`
- **Description**: Enables automatic validation and correction of MITRE ATT&CK tactics and techniques
- **Impact**: Provides warnings and suggestions for outdated or incorrect MITRE references

**Auto-format After Conversion**
- **Setting**: `sentinelRules.conversion.autoFormatAfterConversion`
- **Default**: `true`
- **Description**: Automatically applies SentinelCodeGuard formatting rules to converted YAML files
- **Impact**: Ensures consistency with extension's other features and maintains professional code quality

**Validate Entity Mappings**
- **Setting**: `sentinelRules.conversion.validateEntityMappings`
- **Default**: `true`
- **Description**: Enables validation of entity types and identifiers during conversion
- **Impact**: Helps ensure entity mappings follow Sentinel best practices and use valid entity types

### Default Value Configuration

#### Version and Status Management

**Default Version**
- **Setting**: `sentinelRules.conversion.defaultVersion`
- **Default**: `"1.0.0"`
- **Description**: Version number assigned to rules that don't specify a templateVersion in the ARM template

**Default Status**
- **Setting**: `sentinelRules.conversion.defaultStatus`
- **Values**: `"Available"`, `"Disabled"`
- **Default**: `"Available"`
- **Description**: Status assigned to rules where the ARM template's enabled property is true

### User Experience Configuration

#### Feedback and Reporting

**Show Conversion Summary**
- **Setting**: `sentinelRules.conversion.showConversionSummary`
- **Default**: `true`
- **Description**: Controls whether a detailed summary dialog appears after conversion completion
- **Content**: Includes conversion statistics, warnings, and recommendations

## Naming Strategies Explained

### Display Name Strategy (Recommended)

The Display Name strategy creates human-readable filenames based on the rule's `displayName` property from the ARM template.

**Character Sanitisation Process**:
- Replace invalid filename characters with underscores
- Convert spaces to underscores for consistency
- Remove consecutive underscores
- Trim leading and trailing underscores
- Convert to lowercase for uniformity
- Limit length to 100 characters

**Example Transformations**:

| Original Display Name | Generated Filename |
|-----------------------|-------------------|
| "Suspicious Login Activity" | `suspicious_login_activity.yaml` |
| "Data Exfiltration via Email - High Volume" | `data_exfiltration_via_email_high_volume.yaml` |
| "Privilege Escalation: Admin Group Modification" | `privilege_escalation_admin_group_modification.yaml` |
| "Multi-Factor Authentication Bypass Attempt" | `multi_factor_authentication_bypass_attempt.yaml` |

### Rule ID Strategy (Unique)

The Rule ID strategy utilises the unique identifier (GUID) associated with each Sentinel rule to generate filenames.

**Example Output**:
```text
12345678-1234-1234-1234-123456789abc.yaml
87654321-4321-4321-4321-fedcba987654.yaml
abcdef12-3456-7890-abcd-ef1234567890.yaml
```

**Use Cases**:
- Automated pipeline integration where unique identification is critical
- Large-scale deployments managing hundreds of rules
- Audit and compliance scenarios requiring clear traceability

### Original Strategy (Sequential)

The Original strategy derives filenames from the source ARM template name with sequential numbering for multiple rules.

**Naming Pattern**:
```text
// Source: SecurityRules.json
SecurityRules.yaml          // First rule
SecurityRules_2.yaml        // Second rule  
SecurityRules_3.yaml        // Third rule
```

**Strategic Applications**:
- Template preservation maintaining connection to source templates
- Batch organisation grouping related rules by source
- Migration tracking linking rules to original ARM templates

## Validation and Quality Assurance

### MITRE ATT&CK Framework Integration

The conversion process includes comprehensive MITRE ATT&CK framework validation to ensure converted rules maintain accurate threat intelligence mappings.

#### Validation Capabilities

**Tactic Verification**: Validates all tactics against the current MITRE ATT&CK framework, checking for proper naming conventions and current validity.

**Technique Validation**: Supports both parent techniques (e.g., T1078) and sub-techniques (e.g., T1078.001), ensuring accurate threat behaviour mapping.

**Auto-Correction Features**: Automatically corrects common formatting issues such as case sensitivity, spacing, and prefix formatting.

#### Example Corrections

**Tactic Corrections**:
```text
Original: "initial-access" → Corrected: "InitialAccess"
Original: "credential_access" → Corrected: "CredentialAccess"
Original: "Defense Evasion" → Corrected: "DefenseEvasion"
```

**Technique Corrections**:
```text
Original: "t1078" → Corrected: "T1078"
Original: "T1078.1" → Corrected: "T1078.001"
Original: "1078" → Corrected: "T1078"
```

**Validation Warnings**:
```text
Warning: Unknown technique "T9999" - please verify against current MITRE framework
Warning: Tactic "CustomTactic" not found in MITRE ATT&CK v16
Info: Technique "T1078.001" requires parent tactic "CredentialAccess"
```

### Field Format Standardisation

#### Duration Field Processing

ARM templates often contain duration values in various formats that require normalisation to ISO 8601 standard.

**Supported Input Formats**:
```text
Common Formats → ISO 8601 Output
"5 minutes" → "PT5M"
"1 hour" → "PT1H"
"2 hours" → "PT2H"
"1 day" → "P1D"
"30 seconds" → "PT30S"
"15m" → "PT15M"
"2h" → "PT2H"
"1d" → "P1D"
```

#### Severity Level Validation

**Standard Validation**:
```text
Input Variations → Standardised Output
"high" → "High"
"MEDIUM" → "Medium"
"low" → "Low"
"info" → "Informational"
"informational" → "Informational"
```

#### Trigger Operator Normalisation

**Operator Conversion**:
```text
ARM Format → YAML Format
"GreaterThan" → "gt"
"LessThan" → "lt"
"Equal" → "eq"
"NotEqual" → "ne"
"GreaterThanOrEqual" → "ge"
"LessThanOrEqual" → "le"
```

### Data Integrity Verification

#### Query Preservation Validation

The conversion process ensures KQL queries maintain their logical integrity whilst improving formatting:

**Escape Sequence Processing**:
```text
ARM Escaped → Clean YAML
"\\r\\n" → actual line breaks
"\\n" → actual line breaks
"\\t" → proper indentation (4 spaces)
"\\"" → proper quote handling
```

**Formatting Improvements**:
- Removes unnecessary escape sequences
- Standardises indentation and spacing
- Preserves query logic and operators
- Maintains comment structure where present

#### Entity Mapping Validation

**Validation Checks**:
- Entity types against Sentinel supported entities
- Field identifiers against entity schema requirements
- Column name format and validity
- Mapping completeness and accuracy

**Supported Entity Types**:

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

## Error Handling and Recovery

### Error Classification System

#### Template-Level Errors

**Invalid JSON Structure**:
- **Cause**: Malformed JSON syntax in ARM template
- **Resolution**: Detailed syntax error reporting with line numbers
- **User Action**: Fix JSON syntax issues in source template

**Missing ARM Schema**:
- **Cause**: ARM template lacks required `$schema` property
- **Resolution**: Clear error message explaining missing requirement
- **User Action**: Verify file is a valid ARM template

**No Sentinel Rules Found**:
- **Cause**: ARM template contains no Sentinel Analytics Rules
- **Resolution**: Informative message distinguishing from structural errors
- **User Action**: Verify template contains Sentinel rule resources

#### Rule-Level Errors

**Missing Critical Properties**:
- **Cause**: Sentinel rule lacks required fields like `displayName` or `query`
- **Resolution**: Continue processing other rules, report specific missing fields
- **User Action**: Add missing properties to ARM template rule definition

**Invalid Field Values**:
- **Cause**: Rule properties contain malformed or invalid data
- **Resolution**: Apply default values where possible, warn about corrections
- **User Action**: Review and update invalid field values

**MITRE Validation Failures**:
- **Cause**: Unknown or incorrect MITRE tactics/techniques
- **Resolution**: Continue conversion with warnings, suggest corrections
- **User Action**: Update MITRE references to current framework values

#### File System Errors

**Permission Denied**:
- **Cause**: Insufficient permissions to write to output directory
- **Resolution**: Clear error message identifying permission issue
- **User Action**: Adjust directory permissions or choose different output location

**Disk Space Insufficient**:
- **Cause**: Inadequate storage space for output files
- **Resolution**: Immediate failure notification with space requirements
- **User Action**: Free disk space or choose different output location

### Comprehensive Error Reporting

#### Individual Rule Error Details

```text
Rule Conversion Error Report
═══════════════════════════
Rule: "Suspicious Login Activity"
Status: Failed
Error: Missing required field 'severity'
Suggestions:
  • Add severity property to ARM template rule
  • Valid values: High, Medium, Low, Informational
  • Example: "severity": "Medium"

Rule: "Data Exfiltration Alert"  
Status: Warning
Issues:
  • MITRE technique "T1234" not found in current framework
  • Query frequency format auto-corrected: "5m" → "PT5M"
Suggestions:
  • Verify MITRE technique against current ATT&CK framework
  • Review auto-corrected duration format
```

#### Summary Error Report

```text
Conversion Summary: SecurityRules.json
═════════════════════════════════════
Total Rules Processed: 8
Successful Conversions: 6
Failed Conversions: 2
Warnings Generated: 3

✅ Successfully Converted:
   • suspicious_login_activity.yaml
   • privilege_escalation_detection.yaml
   • malware_behaviour_analysis.yaml
   • insider_threat_indicator.yaml
   • network_anomaly_detection.yaml
   • data_classification_violation.yaml

❌ Failed Conversions:
   • "Incomplete Rule A": Missing required query field
   • "Malformed Rule B": Invalid JSON in properties section

⚠️ Conversion Warnings:
   • Auto-corrected 2 duration format issues
   • Found 1 unknown MITRE technique reference
   • Applied default values to 3 optional fields

💡 Recommendations:
   • Review failed rules and add missing required fields
   • Verify MITRE technique references against current framework
   • Consider manual review of auto-corrected values
```

## Best Practices for Successful Conversion

### Pre-Conversion Preparation

#### Template Assessment

**Content Verification**: Before initiating conversion, manually review ARM templates to understand their structure and content. Look for:
- Number of Sentinel rules present
- Complexity of rule definitions
- Presence of custom or unusual field values
- Template size and processing requirements

**Backup Strategy**: Always maintain backup copies of original ARM templates. While the conversion process doesn't modify source files, having backups provides security for valuable rule definitions.

**Environment Preparation**: Ensure your development environment is ready:
- Sufficient disk space for output files
- Appropriate directory permissions
- VS Code settings configured for your workflow

#### Configuration Optimisation

**Naming Strategy Selection**: Choose the naming strategy that best fits your organisational workflow:
- **Display Name**: For human-readable rule libraries
- **Rule ID**: For automated deployment pipelines
- **Original**: For maintaining template relationships

**Output Organisation**: Plan your output directory structure to support:
- Logical rule categorisation
- Integration with existing repositories
- Compliance with team standards
- Future maintenance requirements

### During Conversion

#### Process Monitoring

**Progress Awareness**: Monitor conversion progress, especially for large ARM templates. Watch for:
- Processing time estimates
- Individual rule conversion status
- Warning notifications as they appear
- Error messages requiring attention

#### Quality Control

**Real-Time Validation**: Pay attention to conversion warnings and errors as they appear:
- MITRE validation warnings may indicate outdated references
- Field format corrections suggest areas for review
- Missing field warnings highlight incomplete rule definitions

### Post-Conversion Activities

#### Validation and Verification

**Converted File Review**: Systematically examine each converted YAML file:
- Verify rule logic preservation
- Check field mappings for accuracy
- Review auto-corrected values
- Confirm proper formatting and structure

**Functional Testing**: Test converted rules in a development Sentinel environment:
- Deploy rules to test workspace
- Verify query execution
- Confirm alert generation
- Validate entity mappings

**Schema Compliance**: Use SentinelCodeGuard's validation features on converted files:
- Run schema validation
- Check MITRE framework compliance
- Verify field ordering and formatting
- Address any validation warnings

#### Documentation and Integration

**Change Documentation**: Record conversion activities and outcomes:
- Source ARM template information
- Conversion settings used
- Manual modifications made
- Testing results and validation

**Repository Integration**: Integrate converted files into your development workflow:
- Commit to version control systems
- Update documentation and README files
- Configure CI/CD pipeline integration
- Establish maintenance procedures

**Team Enablement**: Ensure team members understand the new YAML format:
- Provide training on YAML editing
- Share best practices for rule development
- Establish code review procedures
- Document local development workflows

### Troubleshooting Common Challenges

#### Performance Optimisation

**Large Template Handling**:
- **Issue**: Slow processing of ARM templates with many rules
- **Solutions**:
  - Break large templates into smaller, focused templates
  - Process during low-activity periods
  - Close unnecessary editors and extensions

**Memory Management**:
- **Issue**: VS Code becomes unresponsive during large conversions
- **Solutions**:
  - Restart VS Code before large conversions
  - Process templates in smaller batches
  - Monitor system resource usage

#### Quality Assurance Issues

**Query Format Problems**:
- **Issue**: KQL queries lose formatting or become unreadable
- **Solutions**:
  - Enable `preserveQueryFormatting` setting
  - Review complex queries manually post-conversion
  - Consider restructuring queries for clarity

**MITRE Framework Mismatches**:
- **Issue**: Converted rules contain outdated MITRE references
- **Solutions**:
  - Enable MITRE validation during conversion
  - Update ARM template with current MITRE data
  - Use MITRE ATT&CK Navigator for reference checking

## Integration with Development Workflows

### Version Control Integration

#### Git Workflow Optimisation

**Repository Structure**: Organise converted YAML files in a structure that supports effective version control:

```text
sentinel-rules/
├── detection/
│   ├── credential-access/
│   ├── initial-access/
│   └── persistence/
├── hunting/
│   ├── advanced-threats/
│   └── insider-threats/
└── compliance/
    ├── regulatory/
    └── internal-policy/
```

**Commit Strategies**: Develop consistent commit practices for converted rules:
- Separate commits for each ARM template conversion
- Include conversion summary in commit messages
- Tag releases with conversion batch identifiers
- Document manual modifications separately

### Team Collaboration

#### Code Review Processes

**Review Guidelines**: Establish specific review criteria for converted rules:
- Verify preservation of original rule logic
- Check MITRE framework alignment
- Confirm field mapping accuracy
- Validate query syntax and logic

#### Knowledge Management

**Documentation Standards**: Maintain comprehensive documentation alongside converted rules:
- Rule purpose and business justification
- Conversion history and modifications
- Testing results and validation outcomes
- Deployment and operational notes

## Related Features and Integration

### SentinelCodeGuard Ecosystem Integration

#### Validation Integration

The converted YAML files seamlessly integrate with other SentinelCodeGuard features:

**Schema Validation**: Converted files automatically work with the extension's schema validation, providing immediate feedback on structure and content compliance.

**MITRE Framework Validation**: Integration with the extension's MITRE validation features ensures converted rules maintain current threat intelligence mappings.

**Field Ordering**: Converted files follow the extension's standard field ordering, ensuring consistency across all rule development activities.

#### Development Workflow Features

**Template Generation**: Converted rules can serve as the foundation for new rule development using the extension's template generation features.

**Formatting Integration**: The extension's formatting capabilities work seamlessly with converted files, maintaining consistent code quality.

**IntelliSense Support**: Converted YAML files benefit from the extension's IntelliSense features, providing guided editing and validation.

### External Tool Compatibility

#### Microsoft Sentinel Integration

**Direct Deployment**: Converted YAML files can be deployed to Microsoft Sentinel using standard deployment tools and practices.

**Content Hub Compatibility**: Files are structured to integrate with Microsoft Sentinel's Content Hub for sharing and distribution.

**API Integration**: Converted rules maintain compatibility with Sentinel's REST API for programmatic management.

## Conclusion

The Decompile ARM to YAML feature represents a significant advancement in Sentinel rule management, providing comprehensive tools for transforming complex deployment artifacts into maintainable, developer-friendly rule definitions. Through intelligent processing, extensive validation, and flexible configuration options, this feature enables security teams to adopt modern development practices whilst maintaining the integrity and effectiveness of their detection capabilities.

The detailed field mapping reference ensures accurate conversion from ARM templates to YAML format while preserving all rule functionality and adding appropriate validations. Understanding these mappings is essential for successful conversion validation and post-conversion rule maintenance.

The feature's integration with SentinelCodeGuard's broader ecosystem ensures that converted rules benefit from the full range of development, validation, and maintenance capabilities, creating a seamless workflow from initial conversion through ongoing rule lifecycle management.

By following the best practices and configuration guidance outlined in this documentation, teams can successfully migrate from ARM-based rule management to YAML-centric workflows that support collaboration, version control, and continuous improvement of their security detection capabilities.

---

*For additional information and support, consult the [SentinelCodeGuard Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki) or engage with the community through the project's GitHub repository.*