# ARM Template to YAML Conversion Configuration Options

![Beta](https://img.shields.io/badge/status-beta-orange) ![Configuration](https://img.shields.io/badge/feature-configuration-purple) ![Conversion](https://img.shields.io/badge/type-conversion-blue)

This guide provides comprehensive documentation for all configuration options available for ARM Template to YAML conversion in SentinelCodeGuard. These settings control every aspect of the conversion process, from naming strategies to validation behaviors.

## Overview

### Configuration Scope

All ARM conversion settings are prefixed with `sentinelRules.conversion.` and can be configured at multiple levels:

- **User Settings**: Global settings for all workspaces
- **Workspace Settings**: Project-specific configurations
- **Folder Settings**: Directory-specific overrides

### Configuration Location

Settings can be configured in:

- **VS Code Settings UI**: `File → Preferences → Settings → Extensions → SentinelCodeGuard`
- **settings.json**: Direct JSON configuration
- **Workspace Settings**: `.vscode/settings.json`
- **Command Palette**: `Preferences: Open Settings (JSON)`

## Core Configuration Options

### Conversion Control

#### `sentinelRules.conversion.enabled`

**Controls the overall ARM conversion functionality**

```json
{
  "sentinelRules.conversion.enabled": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Enable or disable ARM template to YAML conversion functionality |

**Use Cases**:

- **Enable** (`true`): Normal operation with conversion features available
- **Disable** (`false`): Completely disable conversion features for performance or policy reasons

**Impact**:

- When disabled, conversion commands are hidden from menus and command palette
- Right-click context menu options for JSON files are removed
- Conversion-related settings are ignored

---

### Naming Strategy Configuration

#### `sentinelRules.conversion.defaultNamingStrategy`

**Determines how converted YAML files are named**

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName"
}
```

| Property | Value |
|----------|-------|
| **Type** | String (enum) |
| **Default** | `"displayName"` |
| **Options** | `"original"`, `"displayName"`, `"ruleId"` |

#### Naming Strategy Details

**`"displayName"` (Default)**

- **Source**: ARM template `properties.displayName` field
- **Processing**: Sanitized for file system compatibility
- **Output Example**: `Suspicious_Login_Activity.yaml`

**Benefits**:

- Human-readable filenames
- Self-documenting file structure
- Easy identification and organization

**Considerations**:

- Potential naming conflicts with similar display names
- Length limitations may truncate very long names

**`"ruleId"`**

- **Source**: ARM template rule ID or generated GUID
- **Processing**: Direct GUID usage
- **Output Example**: `12345678-1234-1234-1234-123456789abc.yaml`

**Benefits**:

- Guaranteed unique filenames
- No naming conflicts
- Preserves original rule identification

**Considerations**:

- Not human-readable
- Requires additional documentation for identification

**`"original"`**

- **Source**: Original ARM template filename
- **Processing**: Sequential numbering for multiple rules
- **Output Example**: `template.yaml`, `template_2.yaml`, `template_3.yaml`

**Benefits**:

- Maintains connection to source template
- Simple sequential organization

**Considerations**:

- Multiple files may have similar names
- Harder to identify specific rules

#### Naming Strategy Examples

**ARM Template**: `SecurityRules.json`

```json
{
  "resources": [
    {
      "properties": {
        "displayName": "Suspicious Login Activity",
        "alertRuleId": "12345678-1234-1234-1234-123456789abc"
      }
    },
    {
      "properties": {
        "displayName": "Data Exfiltration Alert", 
        "alertRuleId": "87654321-4321-4321-4321-fedcba987654"
      }
    }
  ]
}
```

**Output by Strategy**:

| Strategy | Rule 1 Output | Rule 2 Output |
|----------|---------------|---------------|
| `displayName` | `Suspicious_Login_Activity.yaml` | `Data_Exfiltration_Alert.yaml` |
| `ruleId` | `12345678-1234-1234-1234-123456789abc.yaml` | `87654321-4321-4321-4321-fedcba987654.yaml` |
| `original` | `SecurityRules.yaml` | `SecurityRules_2.yaml` |

---

### Output Configuration

#### `sentinelRules.conversion.outputDirectory`

**Specifies where converted YAML files are saved**

```json
{
  "sentinelRules.conversion.outputDirectory": ""
}
```

| Property | Value |
|----------|-------|
| **Type** | String (path) |
| **Default** | `""` (empty - same directory as source) |
| **Description** | Custom output directory for converted files |

#### Output Directory Behaviors

**Empty String `""` (Default)**:

- Saves converted files in the same directory as the source ARM template
- Preserves source file context and organization

**Relative Path** (e.g., `"./converted"`, `"../yaml-rules"`):

- Relative to the workspace root or source file directory
- Creates directory if it doesn't exist

**Absolute Path** (e.g., `"/Users/username/sentinel-rules"`, `"C:\\SentinelRules"`):

- Uses exact specified path
- Must have write permissions

#### Example Configurations

**Same Directory**:

```json
{
  "sentinelRules.conversion.outputDirectory": ""
}
```

```text
/workspace/
├── SecurityRules.json
├── Suspicious_Login_Activity.yaml      ← Generated here
└── Data_Exfiltration_Alert.yaml        ← Generated here
```

**Relative Directory**:

```json
{
  "sentinelRules.conversion.outputDirectory": "./converted"
}
```

```text
/workspace/
├── SecurityRules.json
└── converted/                           ← Created automatically
    ├── Suspicious_Login_Activity.yaml
    └── Data_Exfiltration_Alert.yaml
```

**Absolute Directory**:

```json
{
  "sentinelRules.conversion.outputDirectory": "/Users/analyst/sentinel-rules"
}
```

```text
/Users/analyst/sentinel-rules/           ← Must exist or be creatable
├── Suspicious_Login_Activity.yaml
└── Data_Exfiltration_Alert.yaml
```

---

### Validation Configuration

#### `sentinelRules.conversion.validateMitreOnConversion`

**Controls MITRE ATT&CK validation during conversion**

```json
{
  "sentinelRules.conversion.validateMitreOnConversion": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Validate and correct MITRE tactics/techniques during conversion |

**When Enabled (`true`)**:

- Validates tactics against MITRE ATT&CK v16 framework
- Validates techniques and sub-techniques
- Auto-corrects common formatting issues
- Reports validation warnings and errors
- Suggests corrections for invalid entries

**When Disabled (`false`)**:

- Skips MITRE validation entirely
- Copies tactics and techniques as-is from ARM template
- No validation warnings or corrections
- Faster conversion process

#### MITRE Validation Examples

**Auto-Corrections** (when enabled):

```yaml
# ARM Template Input → YAML Output
tactics: ["initial-access"] → tactics: ["InitialAccess"]
techniques: ["t1078.001"] → techniques: ["T1078.001"]
```

**Validation Warnings**:

```text
⚠️ Unknown tactic 'InitialAcces' - did you mean 'InitialAccess'?
⚠️ Technique 'T9999' not found in MITRE ATT&CK v16
✅ Auto-corrected: 'initial-access' → 'InitialAccess'
```

#### `sentinelRules.conversion.validateEntityMappings`

**Controls entity mapping validation during conversion**

```json
{
  "sentinelRules.conversion.validateEntityMappings": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Validate entity types and identifiers during conversion |

**When Enabled (`true`)**:

- Validates entity types against supported Sentinel entities
- Validates field identifiers for each entity type
- Reports warnings for unknown entity types or identifiers
- Suggests corrections for common mistakes

**When Disabled (`false`)**:

- Skips entity mapping validation
- Copies entity mappings as-is from ARM template
- No validation warnings

#### Entity Validation Examples

**Supported Entity Types**: `Account`, `IP`, `Host`, `URL`, `File`, `FileHash`, `Process`, `CloudApplication`, `DNS`, `AzureResource`, `IoTDevice`, `Mailbox`, `MailCluster`, `MailMessage`, `SubmissionMail`

**Validation Warnings**:

```text
⚠️ Unknown entity type 'User' - did you mean 'Account'?
⚠️ Invalid identifier 'Email' for entity type 'Account' - valid identifiers: FullName, Name, UPNSuffix, AadUserId
✅ Entity mapping looks correct: Account.FullName → UserPrincipalName
```

### Processing Configuration

#### `sentinelRules.conversion.preserveQueryFormatting`

**Controls whether original KQL query formatting is maintained**

```json
{
  "sentinelRules.conversion.preserveQueryFormatting": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Preserve original KQL query formatting in converted YAML |

**When Enabled (`true`)**:

- Maintains original line breaks, spacing, and indentation
- Preserves comments and query structure
- Uses YAML literal block scalar (`|`) for multiline queries
- Keeps analyst-authored formatting intact

**When Disabled (`false`)**:

- May reformat queries during conversion
- Potential loss of custom formatting
- Standard YAML string formatting applied

#### Query Formatting Examples

**Original ARM Query**:

```json
{
  "query": "SecurityEvent\n| where EventID == 4624\n| where LogonType == 2\n// Interactive logons only\n| summarize count() by Account"
}
```

**Preserved Formatting** (enabled):

```yaml
query: |
  SecurityEvent
  | where EventID == 4624
  | where LogonType == 2
  // Interactive logons only
  | summarize count() by Account
```

**Standard Formatting** (disabled):

```yaml
query: "SecurityEvent | where EventID == 4624 | where LogonType == 2 // Interactive logons only | summarize count() by Account"
```

#### `sentinelRules.conversion.includeOptionalFields`

**Controls whether optional fields are included with default values**

```json
{
  "sentinelRules.conversion.includeOptionalFields": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Include optional fields with default values in converted YAML |

**When Enabled (`true`)**:

- Includes all optional YAML fields
- Adds default values for missing fields
- Creates complete, self-documenting YAML files
- Easier to customize and understand

**When Disabled (`false`)**:

- Includes only required fields and fields present in ARM template
- More compact YAML output
- Relies on SentinelCodeGuard defaults for missing fields

#### Optional Fields Examples

**Included Optional Fields** (enabled):

```yaml
# Complete rule structure
id: "12345678-1234-1234-1234-123456789abc"
name: "Suspicious Login Activity"
description: "Detects suspicious login patterns"
severity: "Medium"
status: "Available"                     # ← Optional, added with default
requiredDataConnectors: [...]
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 0
suppressionDuration: "PT5H"             # ← Optional, added with default
suppressionEnabled: false               # ← Optional, added with default
tactics: [...]
techniques: [...]
query: |
  ...
entityMappings: [...]
incidentConfiguration:                  # ← Optional, added with defaults
  createIncident: true
  groupingConfiguration:
    enabled: false
eventGroupingSettings:                  # ← Optional, added with defaults
  aggregationKind: "SingleAlert"
version: "1.0.0"                        # ← Optional, added with default
kind: "Scheduled"                       # ← Optional, added with default
```

**Minimal Fields** (disabled):

```yaml
# Only required and ARM-present fields
id: "12345678-1234-1234-1234-123456789abc"
name: "Suspicious Login Activity"
description: "Detects suspicious login patterns"
severity: "Medium"
requiredDataConnectors: [...]
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 0
tactics: [...]
techniques: [...]
query: |
  ...
entityMappings: [...]
```

#### `sentinelRules.conversion.autoFormatAfterConversion`

**Controls whether converted YAML files are automatically formatted**

```json
{
  "sentinelRules.conversion.autoFormatAfterConversion": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Automatically format converted YAML files using SentinelCodeGuard formatting |

**When Enabled (`true`)**:

- Applies SentinelCodeGuard field ordering
- Ensures consistent YAML structure
- Corrects indentation and spacing
- Applies formatting rules automatically

**When Disabled (`false`)**:

- Preserves conversion output as-is
- Manual formatting may be required
- Potential inconsistencies in structure

---

### Default Value Configuration

#### `sentinelRules.conversion.defaultVersion`

**Specifies default version for rules missing version information**

```json
{
  "sentinelRules.conversion.defaultVersion": "1.0.0"
}
```

| Property | Value |
|----------|-------|
| **Type** | String |
| **Default** | `"1.0.0"` |
| **Description** | Default version for rules missing templateVersion in ARM template |

**Usage**:

- Applied when ARM template lacks `templateVersion` property
- Follows semantic versioning format (major.minor.patch)
- Consistent versioning across converted rules

#### `sentinelRules.conversion.defaultStatus`

**Specifies default status for rules missing status information**

```json
{
  "sentinelRules.conversion.defaultStatus": "Available"
}
```

| Property | Value |
|----------|-------|
| **Type** | String (enum) |
| **Default** | `"Available"` |
| **Options** | `"Available"`, `"Disabled"` |
| **Description** | Default status when enabled property is missing or true in ARM template |

**Usage**:

- Applied when ARM template lacks `enabled` property
- Converts boolean `enabled` to string `status`:
  - `enabled: true` → `status: "Available"`
  - `enabled: false` → `status: "Disabled"`
  - Missing `enabled` → Uses default value

---

### User Experience Configuration

#### `sentinelRules.conversion.showConversionSummary`

**Controls whether conversion summary dialog is displayed**

```json
{
  "sentinelRules.conversion.showConversionSummary": true
}
```

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Default** | `true` |
| **Description** | Show conversion summary dialog with warnings and results |

**When Enabled (`true`)**:

- Displays detailed conversion summary after completion
- Shows success/failure counts
- Lists warnings and errors
- Provides links to converted files

**When Disabled (`false`)**:

- Silent conversion process
- Results available in output channel only
- No summary dialog interruption

#### Conversion Summary Dialog Example

**Summary Display** (when enabled):

```text
╔══════════════════════════════════════════════════════════════╗
║                   Conversion Summary                         ║
╠══════════════════════════════════════════════════════════════╣
║ Source Template: SecurityRules.json                          ║
║ Total Rules: 5                                               ║
║ Successful: 4                                                ║
║ Failed: 1                                                    ║
║ Warnings: 3                                                  ║
╠══════════════════════════════════════════════════════════════╣
║ ✅ Successful Conversions:                                   ║
║    • Suspicious_Login_Activity.yaml                          ║
║    • Data_Exfiltration_Alert.yaml                             ║
║    • Privilege_Escalation.yaml                               ║
║    • Insider_Threat_Detection.yaml                           ║
║                                                              ║
║ ❌ Failed Conversions:                                       ║
║    • Malware Detection: Missing required severity field       ║
║                                                              ║
║ ⚠️ Warnings:                                                 ║
║    • Auto-corrected MITRE tactic in 2 rules                  ║
║    • Duration format corrected in 1 rule                     ║
╚══════════════════════════════════════════════════════════════╝
```

---

## Configuration Profiles

### Recommended Configurations

#### Production Environment

**Focus**: Reliability, validation, complete documentation

```json
{
  "sentinelRules.conversion.enabled": true,
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.validateEntityMappings": true,
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.showConversionSummary": true,
  "sentinelRules.conversion.outputDirectory": "./converted-rules",
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.includeOptionalFields": true,
  "sentinelRules.conversion.defaultVersion": "1.0.0",
  "sentinelRules.conversion.defaultStatus": "Available"
}
```

#### Development Environment

**Focus**: Speed, flexibility, minimal validation

```json
{
  "sentinelRules.conversion.enabled": true,
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.validateMitreOnConversion": false,
  "sentinelRules.conversion.validateEntityMappings": false,
  "sentinelRules.conversion.autoFormatAfterConversion": false,
  "sentinelRules.conversion.showConversionSummary": false,
  "sentinelRules.conversion.outputDirectory": "",
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.includeOptionalFields": false,
  "sentinelRules.conversion.defaultVersion": "0.1.0",
  "sentinelRules.conversion.defaultStatus": "Available"
}
```

#### Migration Project

**Focus**: Organization, traceability, comprehensive output

```json
{
  "sentinelRules.conversion.enabled": true,
  "sentinelRules.conversion.defaultNamingStrategy": "ruleId",
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.validateEntityMappings": true,
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.showConversionSummary": true,
  "sentinelRules.conversion.outputDirectory": "./migrated-rules",
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.includeOptionalFields": true,
  "sentinelRules.conversion.defaultVersion": "1.0.0",
  "sentinelRules.conversion.defaultStatus": "Available"
}
```

---

## Advanced Configuration

### Workspace-Specific Settings

#### Multi-Environment Workspace

```json
// .vscode/settings.json
{
  "sentinelRules.conversion.outputDirectory": "./rules/${workspaceFolderBasename}",
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.validateMitreOnConversion": true
}
```

#### Team Collaboration Settings

```json
// settings.json (shared via repository)
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.includeOptionalFields": true,
  "sentinelRules.conversion.outputDirectory": "./converted"
}
```

### Configuration Validation

#### Setting Conflicts

Some configuration combinations may produce warnings:

**Warning**: `preserveQueryFormatting: false` + `autoFormatAfterConversion: true`

- May result in unexpected query formatting
- Recommendation: Keep both enabled or both disabled

**Warning**: `includeOptionalFields: false` + `autoFormatAfterConversion: true`

- Auto-formatting may add fields that were intentionally excluded
- Recommendation: Enable optional fields when auto-formatting

#### Performance Considerations

**High-Performance Configuration**:

```json
{
  "sentinelRules.conversion.validateMitreOnConversion": false,
  "sentinelRules.conversion.validateEntityMappings": false,
  "sentinelRules.conversion.autoFormatAfterConversion": false,
  "sentinelRules.conversion.showConversionSummary": false,
  "sentinelRules.conversion.includeOptionalFields": false
}
```

**Quality-Focused Configuration**:

```json
{
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.validateEntityMappings": true,
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.showConversionSummary": true,
  "sentinelRules.conversion.includeOptionalFields": true
}
```

---

## Troubleshooting Configuration Issues

### Common Configuration Problems

#### Invalid Configuration Values

**Problem**: Settings not taking effect or showing validation errors.

**Solution**: Verify configuration values match expected types:

- Boolean settings: Use `true` or `false` (lowercase)
- String settings: Use double quotes around values
- Number settings: Use numeric values without quotes

**Example**:

```json
// ❌ Incorrect
{
  "sentinelRules.conversion.includeMetadata": "true",  // Should be boolean
  "sentinelRules.conversion.indentSize": "2"          // Should be number
}

// ✅ Correct
{
  "sentinelRules.conversion.includeMetadata": true,
  "sentinelRules.conversion.indentSize": 2
}
```

#### Configuration Not Applied

**Problem**: Changes to settings don't seem to take effect.

**Solutions**:

1. **Restart VS Code**: Some settings require a full restart
2. **Check scope**: Ensure settings are in the correct configuration file:
   - Global: User settings (`settings.json`)
   - Project: Workspace settings (`.vscode/settings.json`)
3. **Validate JSON**: Ensure configuration file has valid JSON syntax
4. **Clear cache**: Run "Developer: Reload Window" command

#### Field Mapping Conflicts

**Problem**: Custom field mappings not working or causing errors.

**Solutions**:

1. **Check field names**: Ensure ARM template field names are correct
2. **Validate mapping syntax**: Follow the exact format shown in examples
3. **Test incrementally**: Add mappings one at a time to identify issues
4. **Check for typos**: Common mistakes include case sensitivity and spelling

**Example debugging**:

```json
{
  "sentinelRules.conversion.customFieldMappings": {
    // Test one mapping at a time
    "properties.displayName": "name"
  }
}
```

### Performance Considerations

#### Large File Processing

For processing large ARM templates or bulk conversions:

```json
{
  "sentinelRules.conversion.validateOnConversion": false,    // Disable for speed
  "sentinelRules.conversion.autoFormatAfterConversion": false, // Skip formatting
  "sentinelRules.conversion.showConversionSummary": false   // Reduce output
}
```

#### Memory Usage

When working with many files simultaneously:

```json
{
  "sentinelRules.validation.maxFileSize": 1048576,     // 1MB limit
  "sentinelRules.conversion.batchSize": 10            // Process in smaller batches
}
```

### Best Practices for Configuration Management

#### Version Control

**Include in repository**:
```json
// .vscode/settings.json - Project-specific settings
{
  "sentinelRules.conversion.outputPath": "./converted-rules",
  "sentinelRules.conversion.namingStrategy": "original"
}
```

**Exclude from repository**:

- Personal formatting preferences
- User-specific paths
- Development-only settings

#### Team Collaboration

**Recommended shared settings**:

```json
{
  "sentinelRules.conversion.outputPath": "./sentinel-rules",
  "sentinelRules.conversion.namingStrategy": "kebab-case",
  "sentinelRules.conversion.includeMetadata": true,
  "sentinelRules.conversion.preserveComments": true
}
```

#### Documentation

Document custom configurations in your project:

```markdown
# Sentinel Rules Configuration

## Custom Field Mappings
- `properties.customField` → `custom_field`
- `properties.legacyName` → `modern_name`

## Naming Convention
We use kebab-case for all rule files to maintain consistency.
```

### Advanced Configuration Scenarios

#### Multi-Environment Setup

Different settings for different environments:

**Development** (`.vscode/settings.json`):

```json
{
  "sentinelRules.conversion.validateOnConversion": true,
  "sentinelRules.conversion.showConversionSummary": true,
  "sentinelRules.conversion.outputPath": "./dev-rules"
}
```

**Production** (separate configuration):

```json
{
  "sentinelRules.conversion.validateOnConversion": true,
  "sentinelRules.conversion.includeOptionalFields": false,
  "sentinelRules.conversion.outputPath": "./production-rules"
}
```

#### Template-Specific Configurations

Configure different settings based on rule types:

```json
{
  "sentinelRules.conversion.ruleTypeSpecificSettings": {
    "ScheduledAlertRule": {
      "includeMetadata": true,
      "validateQuery": true
    },
    "NrtAlertRule": {
      "includeMetadata": false,
      "validateQuery": false
    }
  }
}
```

### Configuration Validation

#### Automatic Validation

The extension automatically validates:

- Configuration syntax
- Setting value types
- Required dependencies
- File path accessibility

#### Manual Validation

To manually check configuration:

1. Open Command Palette (`Cmd+Shift+P`)
2. Run "Sentinel Rules: Validate Configuration"
3. Review output for any issues

### Related Resources

- [Conversion Overview](./Conversion%20Overview.md) - Understanding the conversion process
- [Field Mapping](./Field%20Mapping.md) - Detailed field mapping documentation
- [Naming Strategies](./Naming%20Strategies.md) - File naming conventions
- [Bulk Conversion Process](./Bulk%20Conversion%20Process.md) - Processing multiple files

### Configuration Schema Reference

For the complete configuration schema and all available options, refer to the extension's `package.json` contribution points or use VS Code's built-in settings editor with IntelliSense support.

---

*This documentation covers SentinelCodeGuard v0.0.6. For the latest updates and additional configuration options, check the extension changelog.*
