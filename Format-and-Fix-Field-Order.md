![Stable](https://img.shields.io/badge/status-stable-green) ![Formatting](https://img.shields.io/badge/feature-formatting-purple) ![Auto-Fix](https://img.shields.io/badge/type-auto--fix-orange)

The **Format and Fix Field Order** features provide comprehensive standardisation for Microsoft Sentinel Analytics Rules, ensuring professional presentation, consistent structure, and optimal readability. These complementary features work together to deliver complete rule formatting and organisation capabilities.

## Overview

### Purpose

Microsoft Sentinel Analytics Rules require consistent formatting and field organisation for professional presentation and team collaboration. The Format and Fix Field Order features address these needs by providing:

- **Structural Organisation**: Proper field ordering according to Microsoft best practices
- **Professional Presentation**: Clean YAML formatting and syntax standardisation
- **Team Consistency**: Uniform formatting across multiple contributors
- **Quality Assurance**: Professional standards for production deployments

### Key Benefits

- **Professional Standards**: Ensures rules follow Microsoft's recommended structure and formatting
- **Consistency**: Standardises presentation across entire rule libraries
- **Readability**: Improves rule comprehension through logical organisation and clean formatting
- **Maintainability**: Reduces formatting conflicts and improves version control workflows
- **Team Collaboration**: Eliminates inconsistencies between contributors
- **Compliance**: Aligns with YAML best practices and Microsoft Sentinel standards

### Common Use Cases

- **Rule Standardisation**: Bringing imported or legacy rules into compliance
- **Team Workflows**: Ensuring consistency across multiple contributors
- **Quality Assurance**: Preparing rules for production deployment
- **Import Processing**: Cleaning up rules from external sources
- **Documentation**: Creating professional rule documentation
- **Version Control**: Reducing unnecessary diff noise from formatting variations

## What These Features Do

### Fix Field Order: Structural Organisation

The Fix Field Order feature automatically reorganises fields according to Microsoft's recommended field ordering:

**Standard Field Order**:
```yaml
# Core Identity and Metadata
id: "unique-rule-identifier"
name: "Rule Display Name"
description: "Comprehensive rule description"
severity: "High"
status: "Available"

# Data Source Requirements
requiredDataConnectors:
  - connectorId: "DataConnectorName"
    dataTypes:
      - "DataTypeName"

# Execution Timing
queryFrequency: "PT5M"
queryPeriod: "PT5M"
triggerOperator: "gt"
triggerThreshold: 0

# Threat Intelligence
tactics:
  - "TacticName"
techniques:
  - "T1234"

# Detection Logic
query: |
  YourTable
  | where Condition

# Entity Configuration
entityMappings:
  - entityType: "EntityType"
    fieldMappings:
      - identifier: "Identifier"
        columnName: "ColumnName"

# Advanced Configuration (Optional)
incidentConfiguration:
  createIncident: true
eventGroupingSettings:
  aggregationKind: "SingleAlert"
suppressionDuration: "PT5H"
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Custom Alert Name"
customDetails:
  CustomField: "CustomValue"

# Version and Type
version: "1.0.0"
kind: "Scheduled"
```

### Format Sentinel Rules: Professional Presentation

The Format Sentinel Rules feature applies comprehensive YAML formatting for professional presentation:

- **Indentation Standardisation**: Consistent 2-space indentation
- **Line Spacing Optimisation**: Proper spacing between sections
- **Quote Normalisation**: Consistent string quoting
- **Array Formatting**: Clean, readable array presentation
- **Query Formatting**: Professional KQL query structure
- **Comment Preservation**: Maintains comments whilst improving layout

### Combined Example: Before and After

**Before** (inconsistent structure and formatting):
```yaml
kind: "Scheduled"
query: SecurityEvent|where EventID==4625|summarize count() by Account
tactics:["CredentialAccess"]
name:      "Failed Login Detection"
version:   "1.0.0"
severity:"High"
queryFrequency:     "PT5M"
id:    "12345678-1234-1234-1234-123456789abc"
triggerThreshold:0
description:    "This rule detects failed login attempts"
   status: "Available"
triggerOperator:  "gt"
requiredDataConnectors:
- connectorId:"SecurityEvents"
  dataTypes:
      - "SecurityEvent"
techniques:   
  -   "T1110"
queryPeriod:"PT5M"
entityMappings:
-   entityType:"Account"
    fieldMappings:
  -identifier:"FullName"
      columnName: "Account"
```

**After** (proper field order and professional formatting):
```yaml
id: "12345678-1234-1234-1234-123456789abc"
name: "Failed Login Detection"
description: "This rule detects failed login attempts"
severity: "High"
status: "Available"
requiredDataConnectors:
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
queryFrequency: "PT5M"
queryPeriod: "PT5M"
triggerOperator: "gt"
triggerThreshold: 0
tactics:
  - "CredentialAccess"
techniques:
  - "T1110"
query: |
  SecurityEvent
  | where EventID == 4625
  | summarize count() by Account
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "Account"
version: "1.0.0"
kind: "Scheduled"
```

## How to Use These Features

### Individual Feature Access

#### Fix Field Order

**Context Menu**:
1. Right-click in a Sentinel rule YAML file
2. Select "Fix Field Order"

**Command Palette**:
1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
2. Type "Sentinel: Fix Field Order"

**Keyboard Shortcut**:
- **Windows/Linux**: `Ctrl+Shift+F`
- **macOS**: `Cmd+Shift+F`

#### Format Sentinel Rules

**Context Menu**:
1. Right-click in a Sentinel rule YAML file
2. Select "Format Sentinel Rule"

**Command Palette**:
1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
2. Type "Sentinel: Format Sentinel Rule"

**Standard VS Code Formatting**:
- **Windows/Linux**: `Shift+Alt+F`
- **macOS**: `Shift+Option+F`

### Recommended Workflow

For optimal results, use both features in sequence:

1. **Fix Field Order**: Organise field structure first
2. **Format Sentinel Rules**: Apply professional formatting second
3. **Validate**: Verify rule compliance and functionality

This sequence ensures both proper structure and professional presentation.

### Automatic Integration

#### Format on Save

Enable automatic formatting when saving files:
- Integrates with VS Code's format on save functionality
- Automatically applies formatting without manual intervention
- Ensures consistency across team workflows

#### Template Integration

New templates generated by SentinelCodeGuard include:
- Proper field ordering from creation
- Professional formatting standards
- Demonstration of best practices

## Field Organisation Categories

### Core Identity Fields

**Purpose**: Essential rule identification appearing first for immediate recognition

**Fields**:
- `id`: Unique rule identifier (GUID)
- `name`: Human-readable rule name
- `description`: Comprehensive rule description
- `severity`: Rule severity level
- `status`: Rule operational status

### Data Source Configuration

**Purpose**: Defines data requirements and connectivity

**Fields**:
- `requiredDataConnectors`: Array of required data connectors
- `dataTypes`: Associated data types for each connector

### Execution Configuration

**Purpose**: Controls rule execution timing and thresholds

**Fields**:
- `queryFrequency`: Execution frequency
- `queryPeriod`: Data analysis time window
- `triggerOperator`: Threshold comparison operator
- `triggerThreshold`: Threshold value

### Threat Intelligence

**Purpose**: Maps to threat intelligence frameworks

**Fields**:
- `tactics`: MITRE ATT&CK tactics
- `techniques`: MITRE ATT&CK techniques
- `tags`: Additional classification (if present)

### Detection Logic

**Purpose**: Core detection functionality

**Fields**:
- `query`: KQL query defining detection logic

### Entity and Output Configuration

**Purpose**: Defines event processing and information extraction

**Fields**:
- `entityMappings`: Entity extraction configuration
- `incidentConfiguration`: Incident creation settings
- `eventGroupingSettings`: Event grouping configuration
- `alertDetailsOverride`: Custom alert formatting
- `customDetails`: Additional custom fields

### Advanced Features

**Purpose**: Optional advanced functionality

**Fields**:
- `suppressionDuration`: Alert suppression timeframe
- `suppressionEnabled`: Suppression activation

### Version and Classification

**Purpose**: Rule versioning and type classification

**Fields**:
- `version`: Rule version number
- `kind`: Rule type classification

## Formatting Standards

### Indentation and Structure

#### Two-Space Standard

All indentation uses exactly 2 spaces for consistency:

```yaml
# Correct indentation
requiredDataConnectors:
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
      - "WindowsEvent"
```

#### Nested Structure Handling

Properly handles complex nested structures:
- Entity mappings with multiple levels
- Incident configuration objects
- Custom details and alert overrides

### String Handling

#### Quote Normalisation

Consistent quoting strategy:
- Simple strings use quotes for clarity
- Complex strings use appropriate escaping
- Multiline content uses literal block scalars

#### KQL Query Formatting

Specialised processing for KQL queries:

**Before**:
```yaml
query: SecurityEvent|where EventID==4625|summarize count() by Account
```

**After**:
```yaml
query: |
  SecurityEvent
  | where EventID == 4625
  | summarize count() by Account
```

### Array and Object Formatting

#### Consistent Array Style

**Before**:
```yaml
tactics:["CredentialAccess","InitialAccess"]
```

**After**:
```yaml
tactics:
  - "CredentialAccess"
  - "InitialAccess"
```

#### Complex Object Formatting

**Before**:
```yaml
entityMappings:[{entityType:"Account",fieldMappings:[{identifier:"FullName",columnName:"UserName"}]}]
```

**After**:
```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserName"
```

## Configuration Options

### Feature Control

#### Enable Field Ordering

**Setting**: `sentinelRules.fieldOrdering.enforceOrder`
- **Default**: `true`
- **Description**: Enables field ordering functionality

#### Show Ordering Hints

**Setting**: `sentinelRules.fieldOrdering.showOrderHints`
- **Default**: `true`
- **Description**: Display field ordering hints in Problems panel

#### Enable Formatting

**Setting**: `sentinelRules.formatting.enabled`
- **Default**: `true`
- **Description**: Enables formatting functionality

### Integration Settings

Both features integrate with SentinelCodeGuard's validation and template systems:

- **Schema Validation**: Maintains compliance whilst improving presentation
- **Template Generation**: Applies standards to new templates
- **ARM Conversion**: Enhances converted rule presentation

## Best Practices

### When to Apply Formatting and Field Order

#### Optimal Scenarios

**Pre-Commit**: Apply both features before committing to ensure consistency

**Post-Import**: Standardise rules imported from external sources

**Team Collaboration**: Use as part of standard development workflows

**Quality Assurance**: Apply before production deployment

**Documentation**: Ensure professional presentation for formal documentation

#### Recommended Workflow

**Development Cycle**:
1. Create or modify rule content
2. Fix field order for proper structure
3. Apply formatting for professional presentation
4. Validate rule compliance
5. Commit to version control

**Quality Assurance Process**:
1. Review rule functionality
2. Apply structural organisation
3. Apply professional formatting
4. Validate against standards
5. Approve for deployment

### Team Collaboration Guidelines

#### Consistency Standards

**Establish Guidelines**: Define when and how to apply formatting:
- Before committing changes
- After importing external rules
- During regular maintenance
- As part of review processes

**Training Requirements**: Ensure team understanding of:
- Purpose and benefits of consistent formatting
- How to apply formatting using available methods
- Integration with other SentinelCodeGuard features
- Best practices for maintaining formatted libraries

#### Version Control Integration

**Pre-Commit Hooks**: Consider automated formatting in version control workflows

**Branch Protection**: Establish formatting requirements for merging

**Pull Request Standards**: Include formatting compliance in review criteria

## Troubleshooting

### Common Issues and Solutions

#### Features Not Available

**Issue**: Commands don't appear in context menu or command palette

**Possible Causes**:
- File not recognised as Sentinel Analytics Rule
- Features disabled in settings
- File missing required Sentinel fields

**Solutions**:
1. Verify file contains Sentinel rule content with required fields
2. Check that formatting and field ordering are enabled in settings
3. Ensure file uses `.yaml` or `.yml` extension
4. Restart VS Code if features were recently enabled

#### Unexpected Results

**Issue**: Formatting or field ordering produces unexpected changes

**Possible Causes**:
- Custom fields not recognised
- Non-standard field names
- Complex nested configurations

**Solutions**:
1. Review results for accuracy
2. Check for non-standard field names
3. Manually adjust custom fields if necessary
4. Use undo if changes are undesirable

#### Keyboard Shortcut Conflicts

**Issue**: Shortcuts don't work as expected

**Solutions**:
1. Ensure active editor contains Sentinel rule file
2. Check for shortcut conflicts in VS Code settings
3. Use Command Palette as alternative
4. Verify file is properly recognised

### Performance Considerations

#### Large Files

- Features optimised for typical rule sizes
- May experience slower performance with very large rules
- Consider processing during low-activity periods

#### Complex Structures

- Review complex formatting results for accuracy
- Test functionality after formatting complex rules
- Consider simplifying overly complex structures

## Integration with Other Features

### Template Generation

**Built-in Standards**: New templates include proper formatting and field ordering from creation

### ARM Conversion

**Post-Conversion Enhancement**: Apply formatting and field ordering to converted rules for consistency

### Validation Features

**Quality Assurance**: Combined with validation for comprehensive rule quality checking

### MITRE Integration

**Framework Compliance**: Maintains MITRE field formatting whilst ensuring proper presentation

## Related Features

### Template Generation

Templates demonstrate proper formatting and field ordering standards

### Validation Features

Work alongside formatting for comprehensive quality assurance

### ARM Conversion

Enhanced by formatting and field ordering for professional output

## Conclusion

The Format and Fix Field Order features provide essential capabilities for maintaining professional, consistent Microsoft Sentinel Analytics Rules. By combining structural organisation with professional formatting, these features ensure rules meet the highest standards for presentation, readability, and maintainability.

Regular use of both features as part of standard development practices helps establish and maintain high-quality rule libraries that support effective security operations and meet professional standards. The features' integration with SentinelCodeGuard's broader ecosystem provides a complete solution for rule development, maintenance, and deployment.

Whether used individually or in combination, these features contribute to better team collaboration, reduced maintenance overhead, and improved rule quality across your entire Sentinel Analytics Rule library.

---

*For additional information about formatting standards and field ordering best practices, consult the [SentinelCodeGuard Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki) or review the Microsoft Sentinel documentation.*