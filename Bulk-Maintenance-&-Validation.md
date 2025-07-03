## Overview

The Bulk Maintenance & Validation feature provides comprehensive workspace-wide analysis and maintenance capabilities for Microsoft Sentinel Analytics Rules. This powerful tool enables security teams to maintain large rule libraries efficiently, ensuring consistency, compliance, and quality across all Sentinel rules in a workspace.

## Why Bulk Maintenance Matters

### Enterprise Rule Management
- **Scale Efficiency**: Validate hundreds of rules simultaneously instead of one-by-one
- **Consistency Enforcement**: Ensure all rules follow organizational standards
- **Quality Assurance**: Catch validation issues before deployment
- **Maintenance Automation**: Automate formatting and field ordering corrections

### Common Use Cases
- **Pre-Deployment Validation**: Verify rule quality before production deployment
- **Library Auditing**: Regular health checks of existing rule collections
- **Migration Quality Control**: Validate rules after ARM-to-YAML conversion
- **Team Collaboration**: Maintain consistent formatting across team contributions
- **Compliance Reporting**: Generate detailed validation reports for auditing

---

## Command Overview

**Command**: `Sentinel Rules: Bulk Maintenance & Validation`

Performs workspace-wide validation, maintenance, and reporting for all Sentinel Analytics Rules.

### Access Methods
1. **Command Palette**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
   - Type "Bulk Maintenance & Validation"
   - Press Enter

### Interactive Workflow

#### 1. Folder Selection
- **Smart Defaults**: Automatically suggests workspace root folder
- **Flexible Targeting**: Choose any folder within your workspace
- **Recursive Scanning**: Searches all subfolders for YAML files
- **Context Awareness**: Excludes common non-rule folders (node_modules, etc.)

#### 2. File Detection
- **Content-Based Recognition**: Identifies Sentinel rules by analyzing YAML content
- **Broad Compatibility**: Works with any YAML file containing Sentinel rule fields
- **Naming Flexibility**: No specific naming conventions required
- **Accurate Filtering**: Distinguishes Sentinel rules from other YAML files

#### 3. Action Selection
Choose from three powerful maintenance options:

---

## Maintenance Actions

### 🔍 Validate Only

**Purpose**: Comprehensive validation without making changes

#### What It Does
- **Syntax Validation**: Checks YAML structure and formatting
- **Schema Compliance**: Validates against Sentinel rule schema
- **Field Validation**: Verifies required fields are present and correctly formatted
- **MITRE Framework Validation**: Checks tactics and techniques against official MITRE data
- **Data Connector Validation**: Verifies connector references
- **Entity Mapping Validation**: Validates entity types and mappings
- **KQL Query Analysis**: Basic query syntax validation

#### Output
- **Problems Panel Integration**: All issues appear in VS Code Problems panel
- **Summary Statistics**: Total files processed and issues found
- **Error Categorization**: Clear categorization of different issue types
- **File-by-File Breakdown**: Detailed results for each validated file

#### Example Results
```
Processed 45 Sentinel rule files in "detection-rules".

❌ Found 12 validation issues across 8 files.

Check the Problems panel for detailed error information.
```

### 🔧 Fix Formatting & Field Order

**Purpose**: Automatically correct formatting and structural issues

#### What It Fixes
- **Field Ordering**: Reorders fields according to Microsoft best practices
- **YAML Formatting**: Corrects indentation and spacing issues
- **Duration Formats**: Standardizes time period formats (PT5M, PT1H, etc.)
- **Capitalization**: Ensures proper case for severity levels and other enum values
- **Whitespace**: Removes trailing spaces and normalizes line endings
- **Comments**: Preserves existing comments while fixing formatting

#### Safe Operations
- **Non-Destructive**: Only fixes formatting issues, never changes logic
- **Content Preservation**: Maintains all rule functionality and queries
- **Backup Recommended**: Always version control before bulk operations
- **Validation Integration**: Re-validates after fixes to confirm improvements

#### Example Results
```
Processed 45 Sentinel rule files in "detection-rules".

🔧 Applied formatting fixes to 23 files.

⚠️ Some validation issues remain that require manual attention.
```

### 📄 Generate Validation Report

**Purpose**: Create comprehensive documentation of validation findings

#### Report Contents
- **Executive Summary**: High-level statistics and overview
- **File-by-File Analysis**: Detailed findings for each rule
- **Issue Categorization**: Grouped by severity and type
- **Recommendations**: Specific guidance for resolving issues
- **Timestamp & Metadata**: When report was generated and scope covered

#### Report Format
```
Sentinel Rules Validation Report
Generated: 2025-07-03T10:30:00.000Z
Folder: detection-rules
Total Files Processed: 45
Files with Issues: 8
Total Issues Found: 12

==================================================
DETAILED FINDINGS:
==================================================

login-anomalies.yaml:
  1. Line 15: Missing required field 'queryFrequency'
  2. Line 23: Invalid severity level 'Critical' (should be 'High')

privilege-escalation.yaml: ✅ No issues found

malware-detection.yaml:
  1. Line 8: MITRE tactic 'InvalidTactic' not found in any framework
```

#### File Management
- **Automatic Naming**: Uses timestamp-based naming for uniqueness
- **Workspace Location**: Saves to selected folder for easy access
- **Instant Access**: Option to immediately open generated report
- **Version Control Friendly**: Text format suitable for Git tracking

---

## Validation Capabilities

### Core Rule Structure
- **Required Fields**: Validates presence of mandatory Sentinel rule fields
- **Field Types**: Ensures correct data types for all fields
- **Field Relationships**: Validates logical relationships between fields
- **Rule Kind Support**: Handles Scheduled, NRT, and Anomaly rule types

### YAML Syntax & Structure
- **Syntax Validation**: Comprehensive YAML parsing and validation
- **Indentation**: Proper YAML indentation requirements
- **Data Types**: String, numeric, boolean, and array validation
- **Special Characters**: Handling of quotes, escapes, and special YAML syntax

### Microsoft Sentinel Schema
- **Field Validation**: All Sentinel-specific fields and their constraints
- **Enum Values**: Validates severity levels, trigger operators, and other enums
- **Duration Formats**: ISO 8601 duration format validation (PT5M, PT1H, etc.)
- **Query Validation**: Basic KQL query syntax checking

### MITRE ATT&CK Framework
- **Multi-Framework Support**: Enterprise, Mobile, and ICS frameworks
- **Tactic Validation**: Ensures tactics exist in MITRE frameworks
- **Technique Validation**: Validates technique IDs and relationships
- **Framework Context**: Shows which framework contains each tactic/technique

### Data Connectors
- **Connector References**: Validates data connector names and types
- **Availability Checking**: Ensures referenced connectors are available
- **Configuration Validation**: Checks connector-specific requirements

### Entity Mappings
- **Entity Types**: Validates against official Sentinel entity types
- **Mapping Structure**: Ensures proper entity mapping configuration
- **Field References**: Validates entity field references in queries

---

## Best Practices

### Pre-Validation Preparation

#### ✅ **Before Running Bulk Validation**:
- **Version Control**: Commit all changes to source control
- **Backup Creation**: Create workspace backup for large operations
- **Team Coordination**: Inform team members of bulk maintenance activities
- **Test Environment**: Consider running on development copy first

#### 📋 **Optimal Workflow**:
1. **Start with Validation**: Run "Validate Only" to assess current state
2. **Review Findings**: Analyze the validation report thoroughly
3. **Fix Automatically**: Use "Fix Formatting & Field Order" for correctable issues
4. **Manual Resolution**: Address remaining issues that require manual attention
5. **Re-validate**: Run validation again to confirm all fixes

### Maintenance Scheduling

#### Regular Validation Cadence
- **Weekly Checks**: For active development environments
- **Pre-Deployment**: Always validate before production releases
- **Post-Migration**: After ARM-to-YAML conversions or major changes
- **Quarterly Audits**: Comprehensive reviews for compliance

#### CI/CD Integration
- **Automated Validation**: Include bulk validation in build pipelines
- **Quality Gates**: Block deployments with validation failures
- **Report Archiving**: Store validation reports for compliance tracking

---

## Troubleshooting

### Common Issues

#### No Files Found
**Problem**: "No Sentinel rule files found" message
**Solutions**:
- Verify folder contains YAML files with Sentinel rule content
- Check file permissions and accessibility
- Ensure files contain recognizable Sentinel fields (tactics, queryFrequency, etc.)

#### Validation Failures
**Problem**: High number of validation errors
**Common Causes**:
- **MITRE Framework Issues**: Outdated or incorrect tactic/technique references
- **Schema Changes**: Rule structure doesn't match current Sentinel schema
- **Field Ordering**: Fields not in recommended order
- **Format Issues**: YAML syntax or formatting problems

#### Performance Issues
**Problem**: Slow processing of large rule sets
**Optimization**:
- Process smaller subsets of rules
- Close unnecessary VS Code extensions
- Ensure adequate system memory
- Use validation mode instead of fixing mode for large initial scans

### Error Messages

#### "Failed to process file"
- **Cause**: YAML syntax errors or file access issues
- **Fix**: Check individual file syntax and permissions

#### "Validation service unavailable"
- **Cause**: Extension service initialization problems
- **Fix**: Restart VS Code or reload extension

#### "Cannot write validation report"
- **Cause**: Insufficient permissions or disk space
- **Fix**: Check folder permissions and available disk space

---

## Integration with Other Features

### Template Generation
- **Quality Assurance**: Validate generated templates before use
- **Standard Compliance**: Ensure templates meet organizational standards
- **Bulk Template Validation**: Validate multiple generated templates simultaneously

### ARM Conversion
- **Post-Conversion Validation**: Verify ARM-to-YAML conversion accuracy
- **Migration Quality Control**: Ensure converted rules maintain functionality
- **Bulk Conversion Support**: Validate large sets of converted rules

### GUID Management
- **GUID Validation**: Verify GUID format and uniqueness
- **Bulk GUID Operations**: Combine with GUID regeneration workflows
- **Template Processing**: Validate GUID replacement in templates

### Formatting Tools
- **Coordination**: Works alongside individual formatting commands
- **Bulk Application**: Apply formatting standards across entire workspace
- **Consistency Enforcement**: Maintain uniform formatting standards

---

## Advanced Usage

### Enterprise Workflows

#### Rule Library Management
```
1. Developer creates/modifies rules
2. Bulk validation in development branch
3. Automated fixing of formatting issues
4. Manual resolution of validation errors
5. Final validation before merge
6. Deployment with validation report
```

#### Compliance Reporting
- **Regular Audits**: Generate validation reports for compliance reviews
- **Trend Analysis**: Track validation improvements over time
- **Quality Metrics**: Measure rule library health and maintenance

### Custom Validation Scenarios

#### Focused Validation
- **Rule Type Specific**: Validate only NRT rules or specific rule categories
- **Framework Specific**: Focus on MITRE framework compliance
- **Connector Specific**: Validate rules for specific data connectors

#### Integration Scenarios
- **CI/CD Pipelines**: Automated validation in deployment workflows
- **Git Hooks**: Pre-commit validation to prevent issues
- **Scheduled Maintenance**: Regular automated rule library health checks

---

## Configuration Options

### Validation Settings
```json
{
  "sentinelRules.validation.enabled": true,
  "sentinelRules.validation.strictMode": false,
  "sentinelRules.validation.includeWarnings": true,
  "sentinelRules.validation.mitreFrameworks": ["enterprise", "mobile", "ics"]
}
```

### Formatting Settings
```json
{
  "sentinelRules.formatting.enforceFieldOrder": true,
  "sentinelRules.formatting.fixDurationFormats": true,
  "sentinelRules.formatting.preserveComments": true
}
```

### Reporting Settings
```json
{
  "sentinelRules.reporting.includeSuccessfulFiles": false,
  "sentinelRules.reporting.detailLevel": "full",
  "sentinelRules.reporting.timestampFormat": "iso"
}
```

---

## See Also

- **[GUID Management](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/GUID-Management)** - Bulk GUID operations and rule identification
- **[Rule Templates](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates)** - Template generation and validation
- **[ARM to YAML Conversion](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Decompile-ARM-to-YAML)** - Conversion validation workflows
- **[Configuration Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide)** - Advanced validation and formatting settings
- **[Format and Fix Field Order](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Format-and-Fix-Field-Order)** - Complete formatting of rules and and ordering

---

**Need Help?** 
- 📖 Check our [FAQ](FAQ) for common questions
- 🐛 Report issues on [GitHub](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues)