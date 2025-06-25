# Advanced Rule Template

![Beta](https://img.shields.io/badge/status-beta-orange) ![Template](https://img.shields.io/badge/template-advanced-red) ![Complexity](https://img.shields.io/badge/complexity-high-orange)

The **Advanced Rule Template** is designed for sophisticated security detection scenarios that require complex analysis, custom alerting, and advanced incident management. This template provides comprehensive features for high-fidelity threat detection and detailed forensic analysis.

## Overview

### Purpose

The Advanced Rule Template serves as the foundation for creating complex Microsoft Sentinel Analytics Rules that detect sophisticated attack patterns, provide rich contextual information, and enable advanced incident correlation and response workflows.

### Target Audience

- **Senior Security Analysts** developing complex detection logic
- **Threat Hunters** building sophisticated hunting rules
- **Security Engineers** implementing advanced correlation
- **SOC Managers** requiring detailed incident context
- **Incident Response Teams** needing rich forensic data

### Use Cases

- Multi-stage attack detection
- Advanced persistent threat (APT) monitoring
- Insider threat detection
- Executive protection and VIP monitoring
- High-fidelity threat hunting
- Complex behavioral analysis
- Incident correlation and deduplication
- Custom alerting with business context

### Key Differentiators from Standard Template

- **Multiple Data Sources**: Correlates across multiple connectors
- **Advanced Query Logic**: Complex KQL with risk scoring
- **Incident Grouping**: Intelligent alert correlation
- **Custom Alert Details**: Rich metadata and context
- **Dynamic Alerting**: Variable-driven alert formatting
- **Multiple MITRE Mappings**: Comprehensive ATT&CK coverage

## Template Structure

### Complete Template

```yaml
# Microsoft Sentinel Analytics Rule - Advanced Template

id: "{{GUID}}"
name: "Advanced Detection Rule"
description: |
  Identifies sophisticated attack patterns requiring detailed analysis and correlation.
  This advanced template includes comprehensive incident configuration and custom details.
severity: "High"
status: "Available"
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "SigninLogs"
      - "AuditLogs"
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
queryFrequency: "PT5M"
queryPeriod: "PT1H"
triggerOperator: "gt"
triggerThreshold: 5
tactics:
  - "InitialAccess"
  - "LateralMovement"
  - "PrivilegeEscalation"
techniques:
  - "T1078"
  - "T1078.001"
  - "T1021"
relevantTechniques:
  - "T1110"
tags:
  - "SecurityOps"
  - "Advanced"
  - "HighFidelity"
query: |
  let timeRange = 1h;
  let threshold = 5;
  SigninLogs
  | where TimeGenerated >= ago(timeRange)
  | where ResultType != 0
  | summarize 
      FailedAttempts = count(),
      UniqueIPs = dcount(IPAddress),
      Countries = make_set(LocationDetails.countryOrRegion),
      Apps = make_set(AppDisplayName),
      IPAddresses = make_set(IPAddress)
    by UserPrincipalName, bin(TimeGenerated, 5m)
  | where FailedAttempts > threshold
  | extend
      RiskScore = iff(UniqueIPs > 3, "High", iff(UniqueIPs > 1, "Medium", "Low")),
      MultipleCountries = iff(array_length(Countries) > 1, true, false),
      PrimaryIP = tostring(IPAddresses[0])
  | project TimeGenerated, UserPrincipalName, FailedAttempts, UniqueIPs, Countries, Apps, RiskScore, MultipleCountries, PrimaryIP
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
      - identifier: "Name"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "PrimaryIP"
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
    groupByEntities: ["Account", "IP"]
    groupByAlertDetails: ["DisplayName"]
    groupByCustomDetails: ["RiskScore"]
eventGroupingSettings:
  aggregationKind: "AlertPerResult"
suppressionDuration: "PT5H"
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Suspicious login activity for {{UserPrincipalName}} from {{UniqueIPs}} IP addresses"
  alertDescriptionFormat: "User {{UserPrincipalName}} had {{FailedAttempts}} failed login attempts from {{UniqueIPs}} unique IP addresses with risk score: {{RiskScore}}"
  alertSeverityColumnName: "RiskScore"
customDetails:
  FailedAttemptCount: "FailedAttempts"
  UniqueIPCount: "UniqueIPs"
  CountriesInvolved: "Countries"
  ApplicationsTargeted: "Apps"
  RiskAssessment: "RiskScore"
  MultiCountryAccess: "MultipleCountries"
version: "1.0.0"
kind: "Scheduled"
```

## Advanced Features Deep Dive

### Multiple Data Sources Configuration

#### Template Configuration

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

#### Benefits of Multiple Data Sources

- **Correlation Capability**: Cross-reference events from different sources
- **Comprehensive Coverage**: Broader detection surface
- **Context Enrichment**: Additional data for investigation
- **Attack Chain Visibility**: See complete attack progression

#### Common Multi-Source Combinations

**Identity + Endpoint**:

```yaml
requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes: ["SigninLogs", "AuditLogs"]
  - connectorId: "SecurityEvents"
    dataTypes: ["SecurityEvent"]
  - connectorId: "MicrosoftThreatProtection"
    dataTypes: ["DeviceEvents", "DeviceLogonEvents"]
```

**Cloud + Network**:

```yaml
requiredDataConnectors:
  - connectorId: "AzureActivity"
    dataTypes: ["AzureActivity"]
  - connectorId: "DNS"
    dataTypes: ["DnsEvents"]
  - connectorId: "CommonSecurityLog"
    dataTypes: ["CommonSecurityLog"]
```

**Email + Identity**:

```yaml
requiredDataConnectors:
  - connectorId: "Office365"
    dataTypes: ["OfficeActivity"]
  - connectorId: "AzureActiveDirectory"
    dataTypes: ["SigninLogs"]
  - connectorId: "ThreatIntelligence"
    dataTypes: ["ThreatIntelligenceIndicator"]
```

### Comprehensive MITRE ATT&CK Mapping

#### Multi-Tactic Coverage

```yaml
tactics:
  - "InitialAccess"
  - "LateralMovement"
  - "PrivilegeEscalation"
techniques:
  - "T1078"      # Valid Accounts
  - "T1078.001"  # Default Accounts
  - "T1021"      # Remote Services
relevantTechniques:
  - "T1110"      # Brute Force
```

#### Advanced MITRE Mapping Strategies

**Attack Chain Mapping**:

```yaml
# Complete attack chain coverage
tactics:
  - "InitialAccess"
  - "Execution"
  - "Persistence"
  - "PrivilegeEscalation"
  - "DefenseEvasion"
  - "CredentialAccess"
  - "Discovery"
  - "LateralMovement"
  - "Collection"
  - "Exfiltration"
```

**Technique Hierarchies**:

```yaml
techniques:
  - "T1078"        # Valid Accounts (parent)
  - "T1078.001"    # Default Accounts
  - "T1078.002"    # Domain Accounts
  - "T1078.003"    # Local Accounts
  - "T1078.004"    # Cloud Accounts
```

**Related Techniques**:

```yaml
relevantTechniques:
  - "T1110"        # Brute Force
  - "T1110.001"    # Password Guessing
  - "T1110.002"    # Password Cracking
  - "T1110.003"    # Password Spraying
```

### Advanced Query Structure

#### Template Query Analysis

```yaml
query: |
  let timeRange = 1h;
  let threshold = 5;
  SigninLogs
  | where TimeGenerated >= ago(timeRange)
  | where ResultType != 0
  | summarize 
      FailedAttempts = count(),
      UniqueIPs = dcount(IPAddress),
      Countries = make_set(LocationDetails.countryOrRegion),
      Apps = make_set(AppDisplayName),
      IPAddresses = make_set(IPAddress)
    by UserPrincipalName, bin(TimeGenerated, 5m)
  | where FailedAttempts > threshold
  | extend
      RiskScore = iff(UniqueIPs > 3, "High", iff(UniqueIPs > 1, "Medium", "Low")),
      MultipleCountries = iff(array_length(Countries) > 1, true, false),
      PrimaryIP = tostring(IPAddresses[0])
  | project TimeGenerated, UserPrincipalName, FailedAttempts, UniqueIPs, Countries, Apps, RiskScore, MultipleCountries, PrimaryIP
```

#### Query Components Breakdown

**1. Variables and Parameters**:

```kql
let timeRange = 1h;
let threshold = 5;
```

- **Benefits**: Easy tuning without changing core logic
- **Maintainability**: Centralized configuration
- **Readability**: Self-documenting code

**2. Advanced Aggregation**:

```kql
| summarize 
    FailedAttempts = count(),
    UniqueIPs = dcount(IPAddress),
    Countries = make_set(LocationDetails.countryOrRegion),
    Apps = make_set(AppDisplayName),
    IPAddresses = make_set(IPAddress)
  by UserPrincipalName, bin(TimeGenerated, 5m)
```

- **Multiple Metrics**: Comprehensive analysis per user
- **Distinct Counts**: Unique IP tracking
- **Set Operations**: Country and application lists
- **Time Binning**: Temporal analysis

**3. Risk Scoring Logic**:

```kql
| extend
    RiskScore = iff(UniqueIPs > 3, "High", iff(UniqueIPs > 1, "Medium", "Low")),
    MultipleCountries = iff(array_length(Countries) > 1, true, false),
    PrimaryIP = tostring(IPAddresses[0])
```

- **Dynamic Risk Assessment**: Based on behavior patterns
- **Boolean Flags**: Easy filtering and alerting
- **Data Type Conversion**: Proper formatting for downstream use

#### Advanced Query Patterns

**Multi-Table Correlation**:

```kql
let suspiciousSignins = SigninLogs
| where TimeGenerated >= ago(1h)
| where ResultType != 0
| summarize FailedAttempts = count() by UserPrincipalName
| where FailedAttempts > 5;
SecurityEvent
| where TimeGenerated >= ago(1h)
| where EventID == 4625  // Failed logon
| join kind=inner suspiciousSignins on $left.TargetUserName == $right.UserPrincipalName
```

**Threat Intelligence Enrichment**:

```kql
SigninLogs
| where TimeGenerated >= ago(1h)
| join kind=leftouter (
    ThreatIntelligenceIndicator
    | where TimeGenerated >= ago(30d)
    | where Active == true
) on $left.IPAddress == $right.NetworkIP
| extend ThreatIntel = isnotnull(IndicatorId)
```

**Behavioral Baseline Comparison**:

```kql
let baseline = SigninLogs
| where TimeGenerated between (ago(30d) .. ago(1d))
| where ResultType != 0
| summarize BaselineCountries = dcount(LocationDetails.countryOrRegion) by UserPrincipalName;
SigninLogs
| where TimeGenerated >= ago(1h)
| summarize CurrentCountries = dcount(LocationDetails.countryOrRegion) by UserPrincipalName
| join kind=inner baseline on UserPrincipalName
| where CurrentCountries > BaselineCountries * 2  // 100% increase threshold
```

### Enhanced Entity Mappings

#### Template Configuration

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
      - identifier: "Name"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "PrimaryIP"
```

#### Advanced Entity Mapping Examples

**Comprehensive Account Mapping**:

```yaml
- entityType: "Account"
  fieldMappings:
    - identifier: "FullName"
      columnName: "UserPrincipalName"
    - identifier: "Name"
      columnName: "UserDisplayName"
    - identifier: "UPNSuffix"
      columnName: "UserDomain"
    - identifier: "AadUserId"
      columnName: "UserId"
```

**Multi-Entity Scenarios**:

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "PrimaryIP"
  - entityType: "Host"
    fieldMappings:
      - identifier: "HostName"
        columnName: "DeviceName"
  - entityType: "URL"
    fieldMappings:
      - identifier: "Url"
        columnName: "RequestURL"
```

## Advanced Incident Configuration

### Template Configuration

```yaml
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT5H"
    matchingMethod: "AllEntities"
    groupByEntities: ["Account", "IP"]
    groupByAlertDetails: ["DisplayName"]
    groupByCustomDetails: ["RiskScore"]
```

### Incident Grouping Deep Dive

#### Grouping Configuration Options

**`enabled`**: 

- **Template Setting**: `true`
- **Purpose**: Groups related alerts into single incidents
- **Benefits**: Reduces alert fatigue, provides comprehensive view

**`matchingMethod`** Options:

- **`AllEntities`**: Must match all specified entities
- **`AnyAlert`**: Groups any alerts in time window
- **`Selected`**: Custom grouping logic

**`groupByEntities`**:

- **Template Setting**: `["Account", "IP"]`
- **Logic**: Groups alerts for same user and IP combination
- **Use Case**: Tracks attacker progression per user/source

**`groupByAlertDetails`**:

- **Template Setting**: `["DisplayName"]`
- **Purpose**: Groups alerts with same display name pattern
- **Benefit**: Correlates similar attack types

**`groupByCustomDetails`**:

- **Template Setting**: `["RiskScore"]`
- **Purpose**: Groups by custom field values
- **Use Case**: Separates high/medium/low risk incidents

#### Advanced Grouping Strategies

**Attack Campaign Tracking**:

```yaml
groupingConfiguration:
  enabled: true
  lookbackDuration: "P1D"
  matchingMethod: "AllEntities"
  groupByEntities: ["Account", "IP"]
  groupByCustomDetails: ["AttackSignature", "ThreatActor"]
```

**Geographic Correlation**:

```yaml
groupingConfiguration:
  enabled: true
  lookbackDuration: "PT6H"
  matchingMethod: "Selected"
  groupByEntities: ["Account"]
  groupByCustomDetails: ["SourceCountry", "RiskLevel"]
```

**Time-Based Correlation**:

```yaml
groupingConfiguration:
  enabled: true
  lookbackDuration: "PT2H"
  matchingMethod: "AnyAlert"
  groupByAlertDetails: ["DisplayName"]
  groupByCustomDetails: ["TimeWindow"]
```

### Event Grouping Settings

#### Template Configuration

```yaml
eventGroupingSettings:
  aggregationKind: "AlertPerResult"
```

#### Aggregation Options

**`AlertPerResult`**:

- **Template Default**: Creates one alert per query result row
- **Use Case**: Detailed tracking of each affected user/entity
- **Benefit**: Granular visibility into attack scope

**`SingleAlert`**:

- **Alternative**: Creates one alert per query execution
- **Use Case**: High-level attack notification
- **Benefit**: Reduces alert volume

#### When to Use Each Method

**Use `AlertPerResult` for**:

- User-specific tracking
- Detailed forensic analysis
- Individual response actions
- Compliance reporting

**Use `SingleAlert` for**:

- System-wide threats
- Infrastructure alerts
- Executive notifications
- Trend analysis

## Custom Alert Details

### Alert Details Override

#### Template Configuration

```yaml
alertDetailsOverride:
  alertDisplayNameFormat: "Suspicious login activity for {{UserPrincipalName}} from {{UniqueIPs}} IP addresses"
  alertDescriptionFormat: "User {{UserPrincipalName}} had {{FailedAttempts}} failed login attempts from {{UniqueIPs}} unique IP addresses with risk score: {{RiskScore}}"
  alertSeverityColumnName: "RiskScore"
```

#### Dynamic Alert Formatting

**Variable Substitution**:

- **Syntax**: `{{ColumnName}}`
- **Source**: Query result columns
- **Processing**: Real-time variable replacement

**Advanced Formatting Examples**:

**Threat-Specific Alerts**:

```yaml
alertDisplayNameFormat: "{{ThreatType}} detected: {{UserPrincipalName}} from {{SourceCountry}}"
alertDescriptionFormat: "Advanced threat detected: {{UserPrincipalName}} exhibited {{ThreatType}} behavior from {{SourceCountry}} with confidence score {{ConfidenceScore}}%. Attack vector: {{AttackVector}}"
```

**Time-Aware Alerts**:

```yaml
alertDisplayNameFormat: "{{EventType}} during {{TimeCategory}}: {{UserPrincipalName}}"
alertDescriptionFormat: "User {{UserPrincipalName}} performed {{EventType}} activity during {{TimeCategory}} hours from {{IPAddress}}. Risk factors: {{RiskFactors}}"
```

**Multi-Entity Alerts**:

```yaml
alertDisplayNameFormat: "Multi-stage attack: {{InitialUser}} → {{TargetUser}} via {{AttackPath}}"
alertDescriptionFormat: "Lateral movement detected: {{InitialUser}} compromised {{TargetUser}} through {{AttackPath}}. Affected systems: {{AffectedHosts}}"
```

#### Dynamic Severity Assignment

**Risk-Based Severity**:

```yaml
alertSeverityColumnName: "RiskScore"
```

**Severity Mapping in Query**:

```kql
| extend AlertSeverity = case(
    RiskScore >= 8.0, "Critical",
    RiskScore >= 6.0, "High", 
    RiskScore >= 4.0, "Medium",
    "Low"
)
```

### Custom Details Configuration

#### Template Configuration

```yaml
customDetails:
  FailedAttemptCount: "FailedAttempts"
  UniqueIPCount: "UniqueIPs"
  CountriesInvolved: "Countries"
  ApplicationsTargeted: "Apps"
  RiskAssessment: "RiskScore"
  MultiCountryAccess: "MultipleCountries"
```

#### Advanced Custom Details

**Investigation Context**:

```yaml
customDetails:
  # Attack Characteristics
  AttackSignature: "AttackSignature"
  ThreatVector: "ThreatVector"
  ConfidenceScore: "ConfidenceScore"
  
  # Timeline Information
  FirstSeen: "FirstActivity"
  LastSeen: "LastActivity"
  AttackDuration: "AttackDuration"
  
  # Geographic Context
  SourceCountries: "Countries"
  UnusualLocations: "AnomalousCountries"
  TravelDistance: "GeographicDistance"
  
  # Business Context
  UserDepartment: "Department"
  UserRole: "JobTitle"
  DataClassification: "AccessedDataClass"
  BusinessImpact: "ImpactAssessment"
```

**Technical Details**:

```yaml
customDetails:
  # Network Information
  SourceIPs: "IPAddresses"
  ISPs: "InternetProviders"
  ASNs: "AutonomousSystems"
  
  # Application Context
  TargetApplications: "Apps"
  ProtocolsUsed: "Protocols"
  UserAgents: "UserAgents"
  
  # Authentication Details
  AuthenticationMethods: "AuthMethods"
  FailedReasons: "FailureReasons"
  SuccessfulMethods: "SuccessMethods"
```

## Advanced Suppression Configuration

### Template Configuration

```yaml
suppressionDuration: "PT5H"
suppressionEnabled: false
```

### When to Enable Suppression

**Enable Suppression For**:

- High-frequency, low-priority alerts
- Known recurring issues
- Maintenance windows
- Baseline establishment periods

**Keep Suppression Disabled For**:

- Critical security events
- Incident response scenarios
- Compliance monitoring
- Attack progression tracking

### Advanced Suppression Strategies

**Conditional Suppression**:

```yaml
// Implement in query logic
| extend SuppressAlert = case(
    RiskScore == "Low" and HourOfDay between (9 .. 17), true,  // Business hours low risk
    Department == "IT" and EventType == "AdminActivity", true,  // Expected IT activity
    false
)
| where SuppressAlert == false
```

**Dynamic Suppression Durations**:

```kql
| extend SuppressionHours = case(
    RiskScore == "Critical", 0,      // No suppression
    RiskScore == "High", 1,          // 1 hour
    RiskScore == "Medium", 4,        // 4 hours
    24                               // 24 hours for low risk
)
```

## Generation and Customization

### How to Generate

#### Method 1: Right-Click Menu

1. **Right-click** in VS Code Explorer
2. **Select** "Generate Advanced Rule Template"
3. **Choose location** for the new file
4. **Template created** with comprehensive configuration

#### Method 2: Command Palette

1. **Open Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. **Type** `Sentinel: Generate Advanced Rule Template`
3. **Select command** from the list
4. **Choose file location**

### Customization Strategy

#### Phase 1: Core Configuration

```yaml
# 1. Basic Information
name: "Your Advanced Rule Name"
description: |
  Detailed description of the sophisticated threat
  being detected and why it requires advanced analysis.
severity: "Critical"  # Adjust based on threat level

# 2. Data Source Selection
requiredDataConnectors:
  - connectorId: "YourPrimaryConnector"
    dataTypes: ["PrimaryTable"]
  - connectorId: "YourSecondaryConnector"
    dataTypes: ["SecondaryTable"]
```

#### Phase 2: Advanced Query Development

```yaml
query: |
  // Phase 2: Develop sophisticated detection logic
  let lookback = 1h;
  let riskThreshold = 5;
  
  // Primary data analysis
  YourPrimaryTable
  | where TimeGenerated >= ago(lookback)
  | where YourPrimaryConditions

  // Secondary data correlation
  | join kind=leftouter (
      YourSecondaryTable
      | where TimeGenerated >= ago(lookback)
      | where YourSecondaryConditions
  ) on CommonFields
  
  // Risk scoring and classification
  | extend RiskScore = YourRiskCalculation
  | where RiskScore > riskThreshold
```

#### Phase 3: Incident Configuration

```yaml
# 3. Configure advanced incident management
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    groupByEntities: ["YourKeyEntities"]
    groupByCustomDetails: ["YourRiskFactors"]

# 4. Custom alert formatting
alertDetailsOverride:
  alertDisplayNameFormat: "Your custom format with {{Variables}}"
  alertDescriptionFormat: "Detailed description with {{Context}}"
```

## Best Practices

### Query Development

1. **Start with Core Logic**: Build basic detection first
2. **Add Complexity Gradually**: Layer advanced features incrementally
3. **Use Variables**: Parameterize thresholds and configurations
4. **Test Thoroughly**: Validate each component separately
5. **Document Extensively**: Comment complex logic clearly

### Performance Optimization

1. **Efficient Joins**: Use appropriate join types and conditions
2. **Early Filtering**: Apply restrictive filters early in pipeline
3. **Appropriate Summarization**: Balance detail with performance
4. **Index Awareness**: Filter on indexed columns first

### Alert Quality

1. **Meaningful Grouping**: Group related attacks logically
2. **Rich Context**: Provide comprehensive investigation details
3. **Dynamic Severity**: Adjust severity based on risk factors
4. **Actionable Information**: Include response guidance

### Maintenance

1. **Regular Review**: Assess effectiveness and tune parameters
2. **Threat Landscape Updates**: Adapt to new attack methods
3. **Performance Monitoring**: Watch for query performance issues
4. **False Positive Analysis**: Continuously refine detection logic

## Common Advanced Scenarios

### Multi-Stage Attack Detection

```yaml
name: "Multi-Stage Credential Attack Campaign"
query: |
  let timeWindow = 1h;
  // Stage 1: Password spray detection
  let passwordSpray = SigninLogs
  | where TimeGenerated >= ago(timeWindow)
  | where ResultType != 0
  | summarize TargetCount = dcount(UserPrincipalName) by IPAddress
  | where TargetCount > 10;
  // Stage 2: Successful authentication after spray
  SigninLogs
  | where TimeGenerated >= ago(timeWindow)
  | where ResultType == 0
  | join kind=inner passwordSpray on IPAddress
  | extend AttackStage = "Post-Spray-Success"
```

### Insider Threat Detection

```yaml
name: "Anomalous Data Access by Privileged User"
query: |
  let baseline = OfficeActivity
  | where TimeGenerated between (ago(30d) .. ago(1d))
  | where Operation in ("FileDownloaded", "FileAccessed")
  | summarize BaselineAccess = count() by UserId, bin(TimeGenerated, 1d)
  | summarize AvgDailyAccess = avg(BaselineAccess)
````

## Related Resources

- **[Behavior Analytics Template](BehaviorAnalyticsTemplate.md)**: For ML-based behavioral detection scenarios
- **[Standard Rule Template](StandardRuleTemplate.md)**: For basic detection requirements
- **[NRT Rule Template](NRTRuleTemplate.md)**: For real-time detection needs

## Additional Resources

- [Microsoft Sentinel Analytics Rule Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-detect-threats-custom)
- [KQL Query Language Reference](https://docs.microsoft.com/azure/data-explorer/kusto/query/)
- [Microsoft Sentinel Documentation](https://docs.microsoft.com/azure/sentinel/)
- [Security Content Hub](https://techcommunity.microsoft.com/t5/azure-sentinel-blog/bg-p/AzureSentinelBlog)

---
