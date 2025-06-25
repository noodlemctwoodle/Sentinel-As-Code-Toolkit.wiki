# ARM Template to YAML Conversion Naming Strategies

![Beta](https://img.shields.io/badge/status-beta-orange) ![Naming](https://img.shields.io/badge/feature-naming-green) ![Strategy](https://img.shields.io/badge/type-strategy-blue)

Naming strategies determine how converted YAML files are named when transforming ARM templates containing Microsoft Sentinel Analytics Rules. The right naming strategy ensures organized, discoverable, and maintainable rule collections that align with your team's workflow and organizational structure.

## Overview

### Purpose of Naming Strategies

Naming strategies address several critical concerns in rule management:

- **Organization**: Logical file structure for large rule collections
- **Discoverability**: Easy identification and location of specific rules
- **Uniqueness**: Preventing filename conflicts and overwrites
- **Traceability**: Maintaining connections to source templates and systems
- **Collaboration**: Team-friendly naming conventions for shared repositories

### Available Strategies

SentinelCodeGuard provides three distinct naming strategies:

1. **[Display Name Strategy](#display-name-strategy)** (`displayName`) - Human-readable, descriptive filenames
2. **[Rule ID Strategy](#rule-id-strategy)** (`ruleId`) - GUID-based unique identifiers
3. **[Original Filename Strategy](#original-filename-strategy)** (`original`) - Template-based sequential naming

### Strategy Selection Criteria

| Criterion | Display Name | Rule ID | Original |
|-----------|--------------|---------|----------|
| **Human Readability** | ✅ Excellent | ❌ Poor | ⚡ Moderate |
| **Uniqueness Guarantee** | ⚠️ Potential conflicts | ✅ Guaranteed | ⚠️ Within template |
| **Self-Documentation** | ✅ Excellent | ❌ None | ❌ Limited |
| **Source Traceability** | ⚡ Moderate | ✅ Excellent | ✅ Excellent |
| **Team Collaboration** | ✅ Excellent | ❌ Poor | ⚡ Moderate |
| **Repository Organization** | ✅ Excellent | ❌ Poor | ⚡ Template-based |

## Display Name Strategy

### Overview

The **Display Name Strategy** uses the rule's `displayName` property from the ARM template to generate human-readable, descriptive filenames. This is the default and most commonly used strategy.

### Configuration

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName"
}
```

### How It Works

#### Source Data

```json
{
  "properties": {
    "displayName": "Suspicious Login Activity from Multiple Countries"
  }
}
```

#### Sanitization Process

```typescript
// Sanitization steps applied to display name
function sanitizeFileName(name: string): string {
  return name
    .replace(/[<>:"/\\|?*]/g, '_')    // Replace invalid characters
    .replace(/\s+/g, '_')             // Replace spaces with underscores
    .replace(/_+/g, '_')              // Collapse multiple underscores
    .replace(/^_|_$/g, '')            // Remove leading/trailing underscores
    .substring(0, 100);               // Limit to 100 characters
}
```

#### Output

```text
Suspicious_Login_Activity_from_Multiple_Countries.yaml
```

### Sanitization Rules

#### Character Replacement

| Character Category | Characters | Replacement | Reason |
|-------------------|------------|-------------|--------|
| **File System Invalid** | `< > : " / \ | ? *` | `_` | Prevent file system errors |
| **Whitespace** | Spaces, tabs, newlines | `_` | Consistent formatting |
| **Multiple Underscores** | `__`, `___`, etc. | `_` | Clean appearance |
| **Edge Underscores** | Leading/trailing `_` | Removed | Professional appearance |

#### Length Limitation

- **Maximum Length**: 100 characters
- **Truncation**: Cuts off excess characters
- **Preservation**: Keeps most meaningful part of name

#### Examples of Sanitization

**Basic Sanitization**:

```text
Input:  "Failed Login Attempts"
Output: "Failed_Login_Attempts.yaml"
```

**Special Character Handling**:

```text
Input:  "Data Exfiltration: High Risk Events"
Output: "Data_Exfiltration_High_Risk_Events.yaml"
```

**Complex Sanitization**:

```text
Input:  "Advanced Threat Detection (Multi-Stage) - Version 2.1"
Output: "Advanced_Threat_Detection_Multi-Stage_Version_2.1.yaml"
```

**Invalid Character Removal**:

```text
Input:  "Malware Detection <Critical> [Updated]"
Output: "Malware_Detection_Critical_Updated.yaml"
```

**Length Truncation**:

```text
Input:  "Very Long Rule Name That Exceeds The Maximum Character Limit And Needs To Be Truncated For File System Compatibility And Management Purposes"
Output: "Very_Long_Rule_Name_That_Exceeds_The_Maximum_Character_Limit_And_Needs_To_Be_Truncated_For.yaml"
```

### Advantages

#### Human Readability

- **Self-Documenting**: Filenames immediately convey rule purpose
- **Team Friendly**: Easy for team members to identify and locate rules
- **Repository Browsing**: Intuitive file organization in repositories
- **Code Reviews**: Reviewers can quickly understand what files contain

#### Organization Benefits

- **Logical Grouping**: Similar rules naturally group together alphabetically
- **Search Friendly**: Easy to find rules using filename search
- **Documentation**: Filenames serve as additional documentation

#### Example Repository Structure

```text
detection-rules/
├── Advanced_Persistent_Threat_Detection.yaml
├── Brute_Force_Login_Attempts.yaml
├── Data_Exfiltration_via_Email.yaml
├── Insider_Threat_File_Access.yaml
├── Malware_Command_and_Control.yaml
├── Privilege_Escalation_Detection.yaml
├── Suspicious_Login_Activity_from_Multiple_Countries.yaml
└── Unusual_Data_Transfer_Patterns.yaml
```

### Disadvantages and Mitigation

#### Potential Naming Conflicts

**Problem**: Multiple rules with similar display names

```text
"Failed Login Detection"     → Failed_Login_Detection.yaml
"Failed Login Detection v2"  → Failed_Login_Detection_v2.yaml
```

**Mitigation Strategies**:

1. **Descriptive Naming**: Use more specific display names in ARM templates
2. **Version Management**: Include version numbers in display names
3. **Automatic Conflict Resolution**: Extension handles conflicts automatically
4. **Manual Review**: Check for conflicts during conversion

#### Character Limitations

**Problem**: Some meaningful characters are removed

```text
Input:  "Login from IP: 192.168.1.1"
Output: "Login_from_IP_192.168.1.1.yaml"  // Colon removed
```

**Mitigation**: Use descriptive but file-system-friendly display names

### Best Practices

#### ARM Template Preparation

1. **Descriptive Names**: Use clear, specific display names
2. **Consistent Patterns**: Follow team naming conventions
3. **Version Information**: Include version details in display names
4. **Avoid Special Characters**: Minimize use of problematic characters

**Good Display Name Examples**:

```text
"Suspicious Login Activity - Multiple Countries"
"Data Exfiltration Detection - High Volume Transfers"
"Privilege Escalation - Administrative Group Changes"
"Insider Threat - Unusual File Access Patterns"
```

**Avoid These Patterns**:

```text
"Rule #1"                    // Not descriptive
"Detection"                  // Too generic
"Test/Debug Rule"            // Contains problematic characters
"RuleRuleRuleRule..."        // Would be truncated
```

## Rule ID Strategy

### Overview

The **Rule ID Strategy** uses the rule's unique identifier (GUID) to generate filenames, ensuring absolute uniqueness at the cost of human readability.

### Configuration

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "ruleId"
}
```

### How It Works

#### GUID Extraction Process

```typescript
// GUID extraction logic
function extractRuleId(resourceName: string): string {
  // Try to extract GUID from ARM resource name
  const guidMatch = resourceName.match(
    /[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}/
  );
  
  if (guidMatch) {
    return guidMatch[0];
  }
  
  // Generate new GUID if none found
  return generateNewGuid();
}
```

#### Source Data Examples

**Method 1: GUID in Resource Name**

```json
{
  "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/','12345678-1234-1234-1234-123456789abc')]",
  "properties": {
    "displayName": "Suspicious Login Activity"
  }
}
```

**Output**: `12345678-1234-1234-1234-123456789abc.yaml`

**Method 2: Explicit Alert Rule ID**

```json
{
  "properties": {
    "alertRuleId": "87654321-4321-4321-4321-fedcba987654",
    "displayName": "Data Exfiltration Detection"
  }
}
```

**Output**: `87654321-4321-4321-4321-fedcba987654.yaml`

**Method 3: Generated GUID**

```json
{
  "properties": {
    "displayName": "Privilege Escalation Detection"
    // No GUID present
  }
}
```

**Output**: `abcdef12-3456-7890-abcd-ef1234567890.yaml` (generated)

### Advantages

#### Guaranteed Uniqueness

- **No Conflicts**: GUIDs ensure no filename collisions
- **Scalability**: Works with thousands of rules without conflicts
- **Automation Friendly**: Perfect for automated processing systems
- **Database Integration**: Easy mapping to database records

#### Traceability

- **Source Linkage**: Direct connection to original ARM template IDs
- **Audit Trails**: Clear tracking of rule lineage and versions
- **System Integration**: Easy integration with other tools using GUIDs
- **Deployment Tracking**: Precise tracking through deployment pipelines

#### Example Repository Structure

```text
detection-rules/
├── 12345678-1234-1234-1234-123456789abc.yaml
├── 23456789-2345-2345-2345-234567890abc.yaml
├── 34567890-3456-3456-3456-34567890abcd.yaml
├── 45678901-4567-4567-4567-45678901bcde.yaml
├── 56789012-5678-5678-5678-56789012cdef.yaml
├── 67890123-6789-6789-6789-67890123def0.yaml
├── 78901234-7890-7890-7890-78901234ef01.yaml
└── 89012345-8901-8901-8901-89012345f012.yaml
```

### Disadvantages

#### Human Readability Issues

- **No Context**: Filenames provide no information about rule content
- **Team Challenges**: Difficult for team members to identify rules
- **Browsing Difficulty**: Hard to navigate repositories visually
- **Documentation Dependency**: Requires external documentation for context

#### Collaboration Impact

- **Code Reviews**: Reviewers can't identify rules from filenames
- **Onboarding**: New team members struggle to understand structure
- **Communication**: Difficult to reference specific rules in discussions
- **Mental Mapping**: Team members must memorize GUID-to-rule mappings

### When to Use Rule ID Strategy

#### Ideal Scenarios

1. **Large-Scale Automation**: Systems processing thousands of rules
2. **Database Integration**: Rules stored and managed in databases
3. **Audit Requirements**: Strict traceability and lineage tracking
4. **Legacy System Migration**: Converting from GUID-based systems
5. **Conflict-Prone Environments**: Teams with duplicate display names

#### Mitigation Strategies for Readability

**Documentation Approach**:

```markdown
# Rule Index
| GUID | Display Name | Description |
|------|--------------|-------------|
| 12345678-1234-1234-1234-123456789abc | Suspicious Login Activity | Detects multi-country logins |
| 23456789-2345-2345-2345-234567890abc | Data Exfiltration Detection | Monitors unusual data transfers |
```

**Metadata Files**:

```json
// rules-index.json
{
  "rules": [
    {
      "id": "12345678-1234-1234-1234-123456789abc",
      "displayName": "Suspicious Login Activity",
      "category": "Authentication",
      "severity": "Medium"
    }
  ]
}
```

**Directory Organization**:

```text
detection-rules/
├── authentication/
│   ├── 12345678-1234-1234-1234-123456789abc.yaml
│   └── 23456789-2345-2345-2345-234567890abc.yaml
├── data-protection/
│   ├── 34567890-3456-3456-3456-34567890abcd.yaml
│   └── 45678901-4567-4567-4567-45678901bcde.yaml
└── privilege-escalation/
    ├── 56789012-5678-5678-5678-56789012cdef.yaml
    └── 67890123-6789-6789-6789-67890123def0.yaml
```

## Original Filename Strategy

### Overview

The **Original Filename Strategy** bases output filenames on the source ARM template filename, adding sequential numbers for multiple rules within the same template.

### Configuration

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "original"
}
```

### How It Works

#### Base Name Derivation

```typescript
// Original filename strategy logic
function generateOriginalBasedName(
  originalTemplate: string,
  ruleIndex: number
): string {
  const baseName = path.basename(originalTemplate, '.json');
  
  if (ruleIndex === 0) {
    return `${baseName}.yaml`;
  } else {
    return `${baseName}_${ruleIndex + 1}.yaml`;
  }
}
```

#### Naming Examples

**Single Rule Template**:

```text
Source: SecurityRules.json (1 rule)
Output: SecurityRules.yaml
```

**Multi-Rule Template**:

```text
Source: DetectionRules.json (3 rules)
Output: 
- DetectionRules.yaml      (first rule)
- DetectionRules_2.yaml    (second rule)
- DetectionRules_3.yaml    (third rule)
```

**Complex Template Names**:

```text
Source: Advanced-Threat-Detection-v2.1.json (2 rules)
Output:
- Advanced-Threat-Detection-v2.1.yaml
- Advanced-Threat-Detection-v2.1_2.yaml
```

### Advantages

#### Source Preservation

- **Template Connection**: Clear link to original ARM template
- **Version Tracking**: Template versions carry through to YAML files
- **Batch Organization**: Rules from same template stay grouped
- **Migration History**: Maintains conversion history and source tracking

#### Simplicity

- **Predictable Naming**: Easy to anticipate output filenames
- **Minimal Configuration**: No complex sanitization rules
- **Automation Friendly**: Simple sequential numbering

#### Example Repository Structure

```text
converted-rules/
├── authentication-rules.yaml
├── authentication-rules_2.yaml
├── authentication-rules_3.yaml
├── data-protection-v1.2.yaml
├── data-protection-v1.2_2.yaml
├── privilege-escalation.yaml
├── privilege-escalation_2.yaml
├── threat-hunting-advanced.yaml
├── threat-hunting-advanced_2.yaml
└── threat-hunting-advanced_3.yaml
```

### Disadvantages

#### Limited Descriptiveness

- **No Rule Context**: Filenames don't indicate rule content
- **Number Dependency**: Must use numbers to distinguish rules
- **Generic Names**: Template names may be generic or unclear

#### Scalability Issues

- **Sequential Limits**: Large templates create many numbered files
- **Organization Challenges**: Difficult to categorize or group logically
- **Search Difficulties**: Hard to find specific rules without opening files

### When to Use Original Strategy

#### Ideal Scenarios

1. **Template Migration**: Converting existing ARM template collections
2. **Preservation Requirements**: Need to maintain source template connections
3. **Batch Processing**: Converting multiple templates systematically
4. **Legacy Compliance**: Organizational requirements for source traceability
5. **Development Workflows**: Teams working with template-based development

#### Enhancement Strategies

**Descriptive Template Names**:

```text
// Good template naming
authentication-failed-logins.json → authentication-failed-logins.yaml
data-exfiltration-detection.json → data-exfiltration-detection.yaml
privilege-escalation-monitoring.json → privilege-escalation-monitoring.yaml

// Avoid generic naming
rules.json → rules.yaml
detection.json → detection.yaml
template.json → template.yaml
```

**Directory Organization by Source**:

```text
converted-rules/
├── production-templates/
│   ├── auth-rules.yaml
│   ├── auth-rules_2.yaml
│   └── data-rules.yaml
├── development-templates/
│   ├── test-rules.yaml
│   └── experimental-rules.yaml
└── legacy-templates/
    ├── old-detection.yaml
    ├── old-detection_2.yaml
    └── old-detection_3.yaml
```

## Advanced Configuration

### Strategy Selection in Different Environments

#### Development Environment

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.outputDirectory": "./dev-rules"
}
```

**Benefits**: Human-readable for development and testing

#### Production Environment

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "ruleId",
  "sentinelRules.conversion.outputDirectory": "./production-rules"
}
```

**Benefits**: Guaranteed uniqueness for automated deployment

#### Migration Project

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "original",
  "sentinelRules.conversion.outputDirectory": "./migrated-rules"
}
```

**Benefits**: Maintains source template traceability

### Dynamic Strategy Selection

#### Context-Aware Configuration

Different strategies can be applied based on context:

**By Template Source**:

```json
// For vendor-provided templates
{
  "sentinelRules.conversion.defaultNamingStrategy": "ruleId"
}

// For custom organizational templates  
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName"
}
```

**By Rule Count**:

```json
// Single rule templates
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName"
}

// Multi-rule templates
{
  "sentinelRules.conversion.defaultNamingStrategy": "original"
}
```

### Conflict Resolution

#### Automatic Conflict Handling

When naming conflicts occur, the extension automatically resolves them:

**Display Name Conflicts**:

```text
First occurrence:  Suspicious_Login_Activity.yaml
Second occurrence: Suspicious_Login_Activity_2.yaml
Third occurrence:  Suspicious_Login_Activity_3.yaml
```

**Original Name Conflicts** (across different templates):

```text
Template 1: SecurityRules.json → SecurityRules.yaml
Template 2: SecurityRules.json → SecurityRules_conflict_1.yaml
```

#### Manual Conflict Prevention

**ARM Template Preparation**:

1. **Unique Display Names**: Ensure distinct rule names
2. **Descriptive Names**: Use specific, meaningful names
3. **Version Information**: Include version numbers
4. **Category Prefixes**: Add category indicators

**Example Improved Naming**:

```text
// Before
"Login Detection"
"Login Detection"
"Login Detection"

// After  
"Login Detection - Failed Attempts"
"Login Detection - Multiple Countries"
"Login Detection - Off Hours"
```

## Best Practices by Use Case

### Small Team Development

**Recommended**: Display Name Strategy

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.outputDirectory": "./rules"
}
```

**Rationale**: Human readability most important for small teams

### Enterprise Deployment

**Recommended**: Rule ID Strategy

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "ruleId",
  "sentinelRules.conversion.outputDirectory": "./enterprise-rules"
}
```

**Rationale**: Scalability and uniqueness critical for large deployments

### Migration Projects

**Recommended**: Original Strategy

```json
{
  "sentinelRules.conversion.defaultNamingStrategy": "original",
  "sentinelRules.conversion.outputDirectory": "./migrated/${templateName}"
}
```

**Rationale**: Maintains traceability during migration

### Hybrid Approach

**Implementation**: Use different strategies for different rule categories

```bash
# Authentication rules (high collaboration)
--namingStrategy displayName --outputDir ./auth-rules

# System rules (automated deployment)
--namingStrategy ruleId --outputDir ./system-rules

# Legacy rules (migration tracking)
--namingStrategy original --outputDir ./legacy-rules
```

## Troubleshooting Common Issues

### Issue: Filename Too Long

**Problem**: Display names exceed file system limits
**Solution**: 

- Shorten display names in ARM templates
- Use abbreviations for common terms
- Consider rule ID strategy for very long names

### Issue: Special Characters Causing Problems

**Problem**: Sanitization removes meaningful characters
**Solution**:

- Use file-system-friendly display names
- Replace problematic characters with acceptable alternatives
- Review sanitization rules and adjust naming accordingly

### Issue: Duplicate Filenames

**Problem**: Multiple rules create same filename
**Solution**:

- Make display names more specific
- Add version numbers or categories
- Enable automatic conflict resolution
- Consider rule ID strategy for guaranteed uniqueness

### Issue: Unreadable Repository Structure

**Problem**: GUID-based filenames hard to navigate
**Solution**:

- Create documentation index
- Use directory organization by category
- Implement metadata files for rule mapping
- Consider hybrid approach with meaningful directory names

## Related Resources

- **[Configuration Options](ConfigurationOptions.md)**: Detailed conversion configuration settings
- **[Bulk Conversion Process](BulkConversionProcess.md)**: Multi-rule conversion workflow
- **[Field Mapping Reference](FieldMapping.md)**: ARM to YAML field transformations
- **[Conversion Overview](ConversionOverview.md)**: General conversion functionality

## Additional Resources

- [File Naming Best Practices](https://docs.microsoft.com/windows/win32/fileio/naming-a-file)
- [Git Repository Organization](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)
- [Team Collaboration Guidelines](https://docs.microsoft.com/azure/devops/repos/git/gitworkflow)
- [ARM Template Naming Conventions](https://docs.microsoft.com/azure/azure-resource-manager/management/resource-name-rules)

---

*Choose the naming strategy that best fits your team's workflow, repository organization, and automation requirements. Consistency across your organization is more important than the specific strategy chosen.*