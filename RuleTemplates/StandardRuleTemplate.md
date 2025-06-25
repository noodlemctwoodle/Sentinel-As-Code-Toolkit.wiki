# Standard Rule Template

![Beta](https://img.shields.io/badge/status-beta-orange) ![Template](https://img.shields.io/badge/template-standard-blue)

The **Standard Rule Template** is the most commonly used template in SentinelCodeGuard, designed for general-purpose security detection scenarios. It provides a balanced configuration suitable for most detection use cases while maintaining simplicity and effectiveness.

## Overview

### Purpose

The Standard Rule Template serves as the foundation for creating Microsoft Sentinel Analytics Rules that detect common security threats and suspicious activities. It includes all essential fields required for effective detection while avoiding unnecessary complexity.

### Target Audience

- **Security Analysts** building detection rules
- **SOC Teams** implementing monitoring capabilities  
- **Security Engineers** developing detection logic
- **Compliance Teams** creating audit rules

### Use Cases

- Failed authentication monitoring
- Basic privilege escalation detection
- Standard compliance checks
- General security event correlation
- User behavior anomaly detection
- Network access monitoring

## Template Structure

### Complete Template

```yaml
# Microsoft Sentinel Analytics Rule - Standard Template

id: "{{GUID}}"
name: "New Detection Rule"
description: |
  Identifies suspicious activity that requires investigation.
  This is a standard template with common detection fields.
severity: "Medium"
status: "Available"
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
queryFrequency: "PT5M"
queryPeriod: "P1D"
triggerOperator: "gt"
triggerThreshold: 0
tactics:
  - "InitialAccess"
techniques:
  - "T1078"
tags:
  - "SecurityOps"
query: |
  SigninLogs
  | where TimeGenerated >= ago(1d)
  | where ResultType != 0
  | summarize FailedAttempts = count() by UserPrincipalName, IPAddress
  | where FailedAttempts > 5
  | extend LastFailedLogin = now()
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "IPAddress"
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: false
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
eventGroupingSettings:
  aggregationKind: "SingleAlert"
suppressionDuration: "PT5H"
suppressionEnabled: false
version: "1.0.0"
kind: "Scheduled"
```

## Field Breakdown

### Core Identification Fields

#### `id`

```yaml
id: "{{GUID}}"
```

- **Type**: String (GUID format)
- **Purpose**: Unique identifier for the rule
- **Template Value**: `{{GUID}}` placeholder - replaced with actual GUID during generation
- **Example**: `"12345678-1234-1234-1234-123456789abc"`

#### `name`

```yaml
name: "New Detection Rule"
```

- **Type**: String
- **Purpose**: Human-readable rule name displayed in Sentinel UI
- **Best Practices**: 
  - Keep under 64 characters
  - Use descriptive, specific names
  - Avoid special characters
- **Examples**:
  - `"Failed Login Attempts from Multiple IPs"`
  - `"Suspicious PowerShell Activity"`
  - `"Anomalous File Access Patterns"`

#### `description`

```yaml
description: |
  Identifies suspicious activity that requires investigation.
  This is a standard template with common detection fields.
```

- **Type**: Multi-line string
- **Purpose**: Detailed explanation of what the rule detects
- **Best Practices**:
  - Explain the threat being detected
  - Include context about why it's suspicious
  - Mention any prerequisites or assumptions

### Severity and Status

#### `severity`

```yaml
severity: "Medium"
```

- **Type**: String enum
- **Allowed Values**: `"Low"`, `"Medium"`, `"High"`, `"Critical"`
- **Template Default**: `"Medium"`
- **Purpose**: Indicates the impact level of the detected activity

#### `status`

```yaml
status: "Available"
```

- **Type**: String enum
- **Allowed Values**: `"Available"`, `"Disabled"`
- **Template Default**: `"Available"`
- **Purpose**: Controls whether the rule is active

### Data Source Configuration

#### `requiredDataConnectors`

```yaml
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
```

- **Type**: Array of connector objects
- **Template Default**: Azure Active Directory with SigninLogs
- **Purpose**: Specifies which data sources the rule requires
- **Common Connectors**:
  - `AzureActiveDirectory` (SigninLogs, AuditLogs)
  - `SecurityEvents` (SecurityEvent)
  - `Office365` (OfficeActivity)
  - `DNS` (DnsEvents)

### Execution Timing

#### `queryFrequency`

```yaml
queryFrequency: "PT5M"
```

- **Type**: ISO 8601 Duration
- **Template Default**: `"PT5M"` (every 5 minutes)
- **Purpose**: How often the rule executes
- **Common Values**:
  - `"PT5M"` - Every 5 minutes
  - `"PT15M"` - Every 15 minutes  
  - `"PT1H"` - Every hour
  - `"P1D"` - Daily

#### `queryPeriod`

```yaml
queryPeriod: "P1D"
```

- **Type**: ISO 8601 Duration
- **Template Default**: `"P1D"` (1 day lookback)
- **Purpose**: Time window of data to analyze
- **Relationship**: Must be >= queryFrequency
- **Common Values**:
  - `"PT1H"` - 1 hour of data
  - `"P1D"` - 1 day of data
  - `"P7D"` - 7 days of data

### Alert Triggering

#### `triggerOperator`

```yaml
triggerOperator: "gt"
```

- **Type**: String enum
- **Allowed Values**: `"gt"`, `"lt"`, `"eq"`, `"ne"`
- **Template Default**: `"gt"` (greater than)
- **Purpose**: Comparison operator for trigger threshold

#### `triggerThreshold`

```yaml
triggerThreshold: 0
```

- **Type**: Integer
- **Template Default**: `0`
- **Purpose**: Number of results that trigger an alert
- **Logic**: `query_results triggerOperator triggerThreshold`

### MITRE ATT&CK Mapping

#### `tactics`

```yaml
tactics:
  - "InitialAccess"
```

- **Type**: Array of strings
- **Template Default**: `["InitialAccess"]`
- **Purpose**: Maps to MITRE ATT&CK tactics
- **Validation**: Must be valid MITRE ATT&CK v16 tactics

#### `techniques`

```yaml
techniques:
  - "T1078"
```

- **Type**: Array of strings
- **Template Default**: `["T1078"]` (Valid Accounts)
- **Purpose**: Maps to MITRE ATT&CK techniques
- **Format**: Supports sub-techniques (e.g., `"T1078.001"`)

### Classification

#### `tags`

```yaml
tags:
  - "SecurityOps"
```

- **Type**: Array of strings
- **Template Default**: `["SecurityOps"]`
- **Purpose**: Custom labels for organizing rules
- **Common Tags**: `SecurityOps`, `Compliance`, `HighFidelity`, `Investigation`

## Query Structure

### Template Query

```yaml
query: |
  SigninLogs
  | where TimeGenerated >= ago(1d)
  | where ResultType != 0
  | summarize FailedAttempts = count() by UserPrincipalName, IPAddress
  | where FailedAttempts > 5
  | extend LastFailedLogin = now()
```

### Query Breakdown

1. **Data Source**: `SigninLogs` table from Azure AD
2. **Time Filter**: `ago(1d)` - matches the queryPeriod
3. **Event Filter**: `ResultType != 0` - failed sign-ins only
4. **Aggregation**: Groups by user and IP address
5. **Threshold**: Filters for > 5 failed attempts
6. **Enrichment**: Adds timestamp for investigation

### Query Customization Tips

**Time Range Variables**:

```kql
let timeRange = 1d;
SigninLogs
| where TimeGenerated >= ago(timeRange)
```

**Dynamic Thresholds**:

```kql
let threshold = 5;
| where FailedAttempts > threshold
```

**Additional Enrichment**:

```kql
| extend 
    RiskScore = case(
        FailedAttempts > 10, "High",
        FailedAttempts > 5, "Medium",
        "Low"
    ),
    InvestigationHint = "Check for credential stuffing attack"
```

## Entity Mappings

### Template Configuration

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "IPAddress"
```

### Entity Types and Identifiers

| Entity Type | Available Identifiers | Description |
|-------------|----------------------|-------------|
| Account | FullName, Name, UPNSuffix, AadUserId | User accounts and identities |
| IP | Address | IP addresses |
| Host | HostName, DnsDomain, NetBiosName | Computer systems |
| URL | Url | Web addresses |
| FileHash | Algorithm, Value | File hash values |

### Common Entity Mappings

**User Account**:

```yaml
- entityType: "Account"
  fieldMappings:
    - identifier: "FullName"
      columnName: "UserPrincipalName"
    - identifier: "Name"
      columnName: "UserName"
```

**IP Address**:

```yaml
- entityType: "IP"
  fieldMappings:
    - identifier: "Address"
      columnName: "IPAddress"
```

**Host/Computer**:

```yaml
- entityType: "Host"
  fieldMappings:
    - identifier: "HostName"
      columnName: "Computer"
```

## Incident Configuration

### Template Settings

```yaml
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: false
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
eventGroupingSettings:
  aggregationKind: "SingleAlert"
```

### Configuration Options

#### `createIncident`

- **Default**: `true`
- **Purpose**: Whether to create incidents for alerts
- **Options**: `true` (create incidents), `false` (alerts only)

#### `groupingConfiguration.enabled`

- **Default**: `false` (standard template keeps it simple)
- **Purpose**: Whether to group related alerts into single incidents
- **Note**: Advanced template enables grouping for complex scenarios

#### `eventGroupingSettings.aggregationKind`

- **Default**: `"SingleAlert"`
- **Options**: 
  - `"SingleAlert"` - One alert per query execution
  - `"AlertPerResult"` - One alert per query result row

## Suppression Configuration

### Template Settings

```yaml
suppressionDuration: "PT5H"
suppressionEnabled: false
```

### Suppression Options

#### `suppressionEnabled`

- **Default**: `false`
- **Purpose**: Whether to suppress duplicate alerts
- **Use Case**: Prevent alert fatigue from repeated detections

#### `suppressionDuration`

- **Default**: `"PT5H"` (5 hours)
- **Purpose**: How long to suppress alerts after initial detection
- **Format**: ISO 8601 duration

## How to Generate

### Method 1: Right-Click Menu

1. **Right-click** in VS Code Explorer
2. **Select** "Generate Standard Rule Template"
3. **Choose location** for the new file
4. **Template created** with placeholder values

### Method 2: Command Palette

1. **Open Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. **Type** `Sentinel: Generate Standard Rule Template`
3. **Select command** from the list
4. **Choose file location**

### Method 3: Quick Actions

- Use the **SentinelCodeGuard: Quick Actions** panel
- Click **"Standard Template"** button
- Template generates in current workspace

## Customization Guide

### Step 1: Basic Information

```yaml
# Update these first
name: "Your Custom Rule Name"
description: |
  Your detailed description of what this rule detects
  and why it's important for your environment.
severity: "High"  # Adjust based on threat level
```

### Step 2: Data Sources

```yaml
# Modify based on your data sources
requiredDataConnectors:
  - connectorId: "YourDataConnector"
    dataTypes:
      - "YourTableName"
```

### Step 3: Timing Configuration

```yaml
# Adjust based on detection requirements
queryFrequency: "PT15M"  # How often to run
queryPeriod: "PT1H"      # How much data to analyze
```

### Step 4: MITRE Mapping

```yaml
# Map to relevant MITRE techniques
tactics:
  - "YourRelevantTactic"
techniques:
  - "T1234.567"  # Your technique ID
```

### Step 5: Custom Query

```yaml
query: |
  YourTableName
  | where TimeGenerated >= ago(1h)
  | where YourConditions
  | summarize YourAggregation
  | where YourThreshold
```

### Step 6: Entity Mappings

```yaml
# Map to entities in your query results
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "YourUserColumn"
```

## Best Practices

### Query Development

1. **Start Simple**: Begin with basic filtering and gradually add complexity
2. **Use Variables**: Define thresholds and time ranges as variables
3. **Test Thoroughly**: Validate queries in Log Analytics before deployment
4. **Document Logic**: Add comments explaining complex query logic

### Performance Optimization

1. **Efficient Filtering**: Apply time and basic filters early in the query
2. **Appropriate Frequency**: Don't run more frequently than necessary
3. **Reasonable Lookback**: Balance detection capability with performance
4. **Index Usage**: Filter on indexed columns when possible

### False Positive Reduction

1. **Appropriate Thresholds**: Set realistic limits based on environment
2. **Context Enrichment**: Add business context to reduce noise
3. **Whitelist Known Good**: Exclude known legitimate activities
4. **Gradual Tuning**: Start conservative and adjust based on results

### Maintenance

1. **Regular Review**: Periodically review rule effectiveness
2. **Threshold Adjustment**: Tune based on environment changes
3. **Query Updates**: Update queries as data sources evolve
4. **Documentation**: Keep descriptions current and accurate

## Common Scenarios

### Failed Login Detection

```yaml
name: "Multiple Failed Login Attempts"
query: |
  SigninLogs
  | where TimeGenerated >= ago(1h)
  | where ResultType != 0
  | summarize FailedAttempts = count() by UserPrincipalName, IPAddress
  | where FailedAttempts >= 5
```

### Privilege Escalation Monitoring

```yaml
name: "Administrative Group Modification"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(1d)
  | where EventID in (4728, 4732, 4756)
  | where TargetUserName contains "admin"
```

### Unusual Access Patterns

```yaml
name: "Off-Hours Access Detection"
query: |
  SigninLogs
  | where TimeGenerated >= ago(1d)
  | where ResultType == 0
  | extend HourOfDay = hourofday(TimeGenerated)
  | where HourOfDay between (22 .. 23) or HourOfDay between (0 .. 6)
```

## Troubleshooting

### Common Issues

**Rule Not Triggering**:

- Check query syntax in Log Analytics
- Verify data connector configuration
- Confirm threshold settings
- Review time range settings

**Too Many False Positives**:

- Increase threshold values
- Add additional filtering conditions
- Exclude known legitimate activities
- Refine entity mappings

**Performance Issues**:

- Reduce query frequency
- Optimize query structure
- Limit data lookback period
- Use more specific filters

**Template Generation Fails**:

- Ensure VS Code extension is activated
- Check workspace permissions
- Verify extension installation
- Restart VS Code if necessary

### Validation Errors

**MITRE Validation Failures**:

```text
❌ Unknown tactic: 'InvalidTactic'
✅ Fix: Use valid MITRE ATT&CK v16 tactics
```

**Duration Format Errors**:

```text
❌ Invalid duration: '5m'
✅ Fix: Use ISO 8601 format 'PT5M'
```

**Required Field Missing**:

```text
❌ Missing required field: 'severity'
✅ Fix: Add severity field with valid value
```

## Related Templates

- **[Advanced Rule Template](AdvancedRuleTemplate.md)**: For complex scenarios with custom alerting
- **[NRT Rule Template](NRTRuleTemplate.md)**: For real-time, low-latency detection
- **[Behavior Analytics Template](BehaviorAnalyticsTemplate.md)**: For ML-based anomaly detection

## Additional Resources

- [Microsoft Sentinel Analytics Rules Documentation](https://docs.microsoft.com/azure/sentinel/detect-threats-built-in)
- [KQL Quick Reference](https://docs.microsoft.com/azure/data-explorer/kql-quick-reference)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Sentinel Analytics Rule Best Practices](https://docs.microsoft.com/azure/sentinel/best-practices-analytics)

---
