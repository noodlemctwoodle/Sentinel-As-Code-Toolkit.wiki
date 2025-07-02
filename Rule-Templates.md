![Beta](https://img.shields.io/badge/status-beta-orange) ![Templates](https://img.shields.io/badge/templates-5-blue) ![Professional](https://img.shields.io/badge/quality-professional-green)

**Professional Microsoft Sentinel Analytics Rule templates for comprehensive threat detection and security monitoring**

*Accelerate your detection engineering with industry-standard templates*

---

## Overview

SentinelCodeGuard provides a comprehensive suite of professional rule templates designed to address various threat detection scenarios. Each template follows Microsoft best practices and includes advanced features for modern security operations centres.

### Template Philosophy

Our templates are built on four core principles:

- **📋 Professional Standards**: Following Microsoft's recommended field ordering and structure
- **🎯 Use Case Optimised**: Tailored for specific detection scenarios and requirements
- **⚡ Production Ready**: Comprehensive configuration with real-world considerations
- **🔧 Easily Customisable**: Clear structure enabling rapid customisation for your environment

### Template Categories

| Template | Complexity | Use Case | Target Audience |
|----------|------------|----------|-----------------|
| **[Minimal](#minimal-template)** | ![Low](https://img.shields.io/badge/complexity-low-green) | Quick prototyping | New users, rapid testing |
| **[Standard](#standard-template)** | ![Medium](https://img.shields.io/badge/complexity-medium-yellow) | General detection | SOC analysts, security engineers |
| **[Advanced](#advanced-template)** | ![High](https://img.shields.io/badge/complexity-high-orange) | Complex correlation | Senior analysts, threat hunters |
| **[NRT](#near-real-time-template)** | ![Medium](https://img.shields.io/badge/complexity-medium-yellow) | Real-time alerts | Critical asset monitoring |
| **[Anomaly Detection](#anomaly-detection-template)** | ![High](https://img.shields.io/badge/complexity-high-orange) | Behavioural analysis | Advanced threat hunting |

---

## Template Generation

### Available Methods

#### Command Palette Generation
1. **Open Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. **Select template command**:
   - `Sentinel: Generate Standard Rule Template`
   - `Sentinel: Generate Advanced Rule Template`
   - `Sentinel: Generate NRT Rule Template`
   - `Sentinel: Generate Anomaly Detection Template`
   - `Sentinel: Generate Minimal Rule Template`
3. **Choose file location** and begin customisation

#### Right-Click Context Menu
1. **Right-click** in VS Code Explorer
2. **Select** desired template from the context menu
3. **Template generated** with professional naming (`standard_sentinel_rule.yaml`)

### File Naming Convention

Generated templates use descriptive, lowercase naming:
- `standard_sentinel_rule.yaml`
- `advanced_sentinel_rule.yaml`
- `nrt_sentinel_rule.yaml`
- `anomaly_sentinel_rule.yaml`
- `minimal_sentinel_rule.yaml`

---

## Minimal Template

![Complexity](https://img.shields.io/badge/complexity-low-green) ![Users](https://img.shields.io/badge/target-beginners-blue)

### Purpose

The **Minimal Template** provides the essential fields required for a functional Sentinel analytics rule. Perfect for quick prototyping, learning, or simple detection scenarios.

### Use Cases

- **Learning and Training**: Understanding basic rule structure
- **Rapid Prototyping**: Quick rule development and testing
- **Simple Detections**: Straightforward single-table queries
- **Template Foundation**: Starting point for custom development

### Template Structure

```yaml
# Microsoft Sentinel Analytics Rule - Minimal Template

id: {{GUID}}
name: New Detection Rule
description: |
  Identifies suspicious activity that requires investigation.
  This is a minimal template with only the essential fields required for a Sentinel analytics rule.
severity: Medium
status: Available
requiredDataConnectors:
  - connectorId: AzureActiveDirectory
    dataTypes:
      - SigninLogs
queryFrequency: PT5M
queryPeriod: PT1H
triggerOperator: gt
triggerThreshold: 0
tactics:
  - InitialAccess
techniques:
  - T1078
tags:
  - Detection
query: |
  SigninLogs
  | where TimeGenerated >= ago(1h)
  | where ResultType != 0
  | summarize FailedSignins = count() by UserPrincipalName
  | where FailedSignins > 3
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: UserPrincipalName
version: 1.0.0
kind: Scheduled
```

### Key Features

- **Essential Fields Only**: Contains only required fields for rule functionality
- **Simple Query Logic**: Basic failed login detection
- **Single Data Source**: Uses Azure Active Directory SigninLogs
- **Basic Entity Mapping**: Account entity for investigation context

### When to Use

✅ **Ideal for**:
- First-time rule creation
- Simple detection requirements
- Learning Sentinel rule structure
- Quick testing and validation

❌ **Not suitable for**:
- Complex multi-stage attacks
- Advanced correlation scenarios
- Production environments requiring rich context
- Incident management workflows

---

## Standard Template

![Complexity](https://img.shields.io/badge/complexity-medium-yellow) ![Users](https://img.shields.io/badge/target-analysts-blue)

### Purpose

The **Standard Template** provides a comprehensive foundation for most detection scenarios. It includes professional formatting, enhanced query logic, and incident configuration suitable for production environments.

### Use Cases

- **General Purpose Detection**: Most common security monitoring scenarios
- **Production Deployment**: Professional rules for operational environments
- **Team Collaboration**: Standardised structure for security teams
- **Compliance Monitoring**: Structured approach to regulatory requirements

### Template Structure

```yaml
# Microsoft Sentinel Analytics Rule - Standard Template

id: {{GUID}}
name: New Detection Rule
description: |
  Identifies suspicious activity that requires investigation.
  This is a standard template with common detection fields for general-purpose security monitoring.
severity: Medium
status: Available
requiredDataConnectors:
  - connectorId: AzureActiveDirectory
    dataTypes:
      - SigninLogs
queryFrequency: PT5M
queryPeriod: P1D
triggerOperator: gt
triggerThreshold: 0
tactics:
  - InitialAccess
techniques:
  - T1078
tags:
  - SecurityOps
query: |
  SigninLogs
  | where TimeGenerated >= ago(1d)
  | where ResultType != 0
  | summarize 
      FailedAttempts = count(),
      UniqueIPs = dcount(IPAddress),
      Countries = make_set(LocationDetails.countryOrRegion),
      FirstFailure = min(TimeGenerated),
      LastFailure = max(TimeGenerated)
    by UserPrincipalName, IPAddress
  | where FailedAttempts > 5
  | extend 
      RiskScore = case(
          UniqueIPs > 3, "High",
          UniqueIPs > 1, "Medium",
          "Low"
      ),
      TimeWindow = LastFailure - FirstFailure
  | project-reorder 
      LastFailure, 
      UserPrincipalName, 
      IPAddress, 
      FailedAttempts, 
      RiskScore, 
      Countries
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: UserPrincipalName
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: IPAddress
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: false
    reopenClosedIncident: false
    lookbackDuration: PT5H
    matchingMethod: AllEntities
eventGroupingSettings:
  aggregationKind: SingleAlert
suppressionDuration: PT5H
suppressionEnabled: false
version: 1.0.0
kind: Scheduled
```

### Key Features

- **Enhanced Query Logic**: Risk scoring and comprehensive analysis
- **Multiple Entity Mappings**: Account and IP address correlation
- **Incident Configuration**: Professional incident management setup
- **Geographic Awareness**: Country tracking for threat intelligence
- **Risk Assessment**: Dynamic risk scoring based on behaviour patterns

### Advanced Capabilities

**Risk-Based Analysis**:
```kql
| extend RiskScore = case(
    UniqueIPs > 3, "High",
    UniqueIPs > 1, "Medium", 
    "Low"
)
```

**Temporal Analysis**:
```kql
TimeWindow = LastFailure - FirstFailure
```

**Professional Output Formatting**:
```kql
| project-reorder 
    LastFailure, 
    UserPrincipalName, 
    IPAddress, 
    FailedAttempts, 
    RiskScore, 
    Countries
```

### When to Use

✅ **Ideal for**:
- Production security monitoring
- SOC operational requirements
- Professional security teams
- Compliance and auditing needs
- Standard threat detection scenarios

❌ **Consider alternatives for**:
- Highly complex correlation requirements
- Real-time critical alerts
- Advanced behavioural analysis
- Multi-stage attack detection

---

## Advanced Template

![Complexity](https://img.shields.io/badge/complexity-high-orange) ![Users](https://img.shields.io/badge/target-experts-red)

### Purpose

The **Advanced Template** is designed for sophisticated threat detection scenarios requiring complex analysis, custom alerting, and comprehensive incident management. Ideal for detecting advanced persistent threats and multi-stage attacks.

### Use Cases

- **Advanced Persistent Threat (APT) Detection**: Complex attack campaign monitoring
- **Multi-Stage Attack Correlation**: Linking related attack activities
- **Executive Protection**: High-value target monitoring
- **Threat Hunting Operations**: Advanced investigative scenarios
- **Custom Alert Workflows**: Sophisticated alerting and response automation

### Template Structure

```yaml
# Microsoft Sentinel Analytics Rule - Advanced Template

id: {{GUID}}
name: Advanced Detection Rule
description: |
  Identifies sophisticated attack patterns requiring detailed analysis and correlation.
  This advanced template includes comprehensive incident configuration and custom details.
severity: High
status: Available
requiredDataConnectors:
  - connectorId: AzureActiveDirectory
    dataTypes:
      - SigninLogs
      - AuditLogs
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
queryFrequency: PT5M
queryPeriod: PT1H
triggerOperator: gt
triggerThreshold: 5
tactics:
  - InitialAccess
  - LateralMovement
  - PrivilegeEscalation
techniques:
  - T1078
  - T1078.001
  - T1021
  - T1021.001
  - T1110
tags:
  - SecurityOps
  - Advanced
  - HighFidelity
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
  | project-reorder 
      TimeGenerated, 
      UserPrincipalName, 
      FailedAttempts, 
      RiskScore, 
      UniqueIPs, 
      Countries
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: UserPrincipalName
      - identifier: Name
        columnName: UserPrincipalName
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: PrimaryIP
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: PT5H
    matchingMethod: AllEntities
    groupByEntities: [Account, IP]
    groupByAlertDetails: [DisplayName]
    groupByCustomDetails: [RiskScore]
eventGroupingSettings:
  aggregationKind: AlertPerResult
suppressionDuration: PT5H
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Suspicious login activity for {{UserPrincipalName}} from {{UniqueIPs}} IP addresses"
  alertDescriptionFormat: "User {{UserPrincipalName}} had {{FailedAttempts}} failed login attempts from {{UniqueIPs}} unique IP addresses with risk score: {{RiskScore}}"
  alertSeverityColumnName: RiskScore
customDetails:
  FailedAttemptCount: FailedAttempts
  UniqueIPCount: UniqueIPs
  CountriesInvolved: Countries
  ApplicationsTargeted: Apps
  RiskAssessment: RiskScore
  MultiCountryAccess: MultipleCountries
version: 1.0.0
kind: Scheduled
```

### Key Features

**Multi-Source Correlation**:
- Azure Active Directory (SigninLogs, AuditLogs)
- Security Events for comprehensive coverage
- Cross-platform attack detection

**Advanced MITRE Mapping**:
```yaml
tactics:
  - InitialAccess
  - LateralMovement
  - PrivilegeEscalation
techniques:
  - T1078      # Valid Accounts
  - T1078.001  # Default Accounts  
  - T1021      # Remote Services
  - T1021.001  # Remote Desktop Protocol
  - T1110      # Brute Force
```

**Intelligent Incident Grouping**:
```yaml
groupingConfiguration:
  enabled: true
  matchingMethod: AllEntities
  groupByEntities: [Account, IP]
  groupByCustomDetails: [RiskScore]
```

**Dynamic Alert Formatting**:
```yaml
alertDetailsOverride:
  alertDisplayNameFormat: "Suspicious login activity for {{UserPrincipalName}} from {{UniqueIPs}} IP addresses"
  alertSeverityColumnName: RiskScore
```

**Rich Investigation Context**:
```yaml
customDetails:
  FailedAttemptCount: FailedAttempts
  UniqueIPCount: UniqueIPs
  CountriesInvolved: Countries
  RiskAssessment: RiskScore
```

### Advanced Query Capabilities

**Parameterised Logic**:
```kql
let timeRange = 1h;
let threshold = 5;
```

**Comprehensive Risk Assessment**:
```kql
| extend
    RiskScore = iff(UniqueIPs > 3, "High", iff(UniqueIPs > 1, "Medium", "Low")),
    MultipleCountries = iff(array_length(Countries) > 1, true, false)
```

**Temporal Binning for Pattern Analysis**:
```kql
by UserPrincipalName, bin(TimeGenerated, 5m)
```

### When to Use

✅ **Ideal for**:
- Advanced persistent threat detection
- Multi-stage attack correlation
- High-value target protection
- Sophisticated threat hunting
- Complex security workflows
- Executive and VIP monitoring

❌ **Consider alternatives for**:
- Simple single-event detection
- High-frequency, low-complexity alerts
- Resource-constrained environments
- Basic compliance monitoring

---

## Near Real-Time Template

![Complexity](https://img.shields.io/badge/complexity-medium-yellow) ![Speed](https://img.shields.io/badge/latency-sub--minute-green)

### Purpose

The **Near Real-Time (NRT) Template** is optimised for critical security events requiring immediate response. It processes data with sub-minute latency for time-sensitive threats.

### Use Cases

- **Critical Asset Protection**: Real-time monitoring of high-value systems
- **Privilege Escalation Detection**: Immediate alerts for permission changes
- **Security Control Tampering**: Real-time detection of security modifications
- **Emergency Response**: Time-critical incident detection
- **Compliance Violations**: Immediate regulatory breach detection

### Template Structure

```yaml
# Microsoft Sentinel Analytics Rule - Near Real-Time Template

id: {{GUID}}
name: NRT Critical Alert Detection
description: |
  Identifies critical security events requiring immediate response using Near Real-Time processing.
  This template monitors privileged group modifications that could indicate privilege escalation attacks.
severity: High
requiredDataConnectors:
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
triggerOperator: gt
triggerThreshold: 0
status: Available
tactics:
  - PrivilegeEscalation
  - Impact
  - Persistence
techniques:
  - T1078.003
  - T1098
  - T1484
tags:
  - NRT
  - Critical
  - RealTime
  - PrivilegeEscalation
query: |
  SecurityEvent
  | where EventID in (4728, 4732, 4756)  // Admin group modifications
  | where TimeGenerated >= ago(5m)
  | extend
      GroupName = TargetUserName,
      ModifiedBy = SubjectUserName,
      SourceComputer = Computer,
      Action = case(
          EventID == 4728, "User Added to Global Group",
          EventID == 4732, "User Added to Local Group", 
          EventID == 4756, "User Added to Universal Group",
          "Unknown Action"
      ),
      RiskLevel = case(
          GroupName contains "Admin", "Critical",
          GroupName contains "Domain", "High",
          GroupName contains "Enterprise", "Critical",
          "Medium"
      )
  | where RiskLevel in ("Critical", "High")  // Focus on high-risk groups
  | project 
      TimeGenerated, 
      SourceComputer, 
      ModifiedBy, 
      GroupName, 
      Action, 
      EventID, 
      RiskLevel
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: ModifiedBy
      - identifier: Name
        columnName: ModifiedBy
  - entityType: Host
    fieldMappings:
      - identifier: HostName
        columnName: SourceComputer
  - entityType: SecurityGroup
    fieldMappings:
      - identifier: ObjectGuid
        columnName: GroupName
eventGroupingSettings:
  aggregationKind: SingleAlert
suppressionDuration: PT1H
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Critical privilege escalation: {{ModifiedBy}} added to {{GroupName}} on {{SourceComputer}}"
  alertDescriptionFormat: "User {{ModifiedBy}} was added to privileged group {{GroupName}} on computer {{SourceComputer}}. Risk Level: {{RiskLevel}}"
  alertSeverityColumnName: RiskLevel
customDetails:
  PrivilegeAction: Action
  TargetGroup: GroupName
  RiskAssessment: RiskLevel
  EventIdentifier: EventID
version: 1.0.0
kind: NRT
```

### Key Features

**Sub-Minute Latency**: NRT rules process data in near real-time without standard query frequency constraints

**Critical Event Focus**:
```kql
| where EventID in (4728, 4732, 4756)  // Admin group modifications
```

**Risk-Based Filtering**:
```kql
RiskLevel = case(
    GroupName contains "Admin", "Critical",
    GroupName contains "Domain", "High",
    GroupName contains "Enterprise", "Critical",
    "Medium"
)
| where RiskLevel in ("Critical", "High")
```

**Multiple Entity Types**:
- Account entities for user tracking
- Host entities for system context
- SecurityGroup entities for group correlation

### NRT-Specific Configuration

**No Query Frequency**: NRT rules don't use `queryFrequency` or `queryPeriod` as they process data continuously

**Event-Driven Processing**: Each matching event triggers immediate evaluation

**Optimised for Speed**: Simplified logic for fastest possible processing

### When to Use

✅ **Ideal for**:
- Critical infrastructure protection
- Privilege escalation detection
- Security control tampering
- Emergency incident response
- Regulatory compliance violations
- High-value asset monitoring

❌ **Not suitable for**:
- High-volume, routine events
- Complex correlation requiring historical data
- Resource-intensive queries
- Statistical analysis over time periods

---

## Anomaly Detection Template

![Complexity](https://img.shields.io/badge/complexity-high-orange) ![AI](https://img.shields.io/badge/powered-by-AI-purple)

### Purpose

The **Anomaly Detection Template** leverages Microsoft Sentinel's behaviour analytics capabilities to identify unusual patterns that may indicate sophisticated threats or insider activities.

### Use Cases

- **Insider Threat Detection**: Identifying malicious or compromised insiders
- **Advanced Persistent Threat (APT) Detection**: Unusual behaviour patterns
- **Zero-Day Attack Detection**: Novel attack methods
- **User Behaviour Analysis**: Anomalous user activities
- **Machine Learning-Based Detection**: AI-powered threat identification

### Template Structure

```yaml
# Microsoft Sentinel Analytics Rule - Anomaly Detection Template

id: {{GUID}}
name: Anomalous User Behaviour Detection
description: |
  Detects users with anomalous behaviour patterns based on Microsoft Sentinel behaviour analytics data.
  This template identifies users with unusual activity patterns that may indicate compromise or insider threats.
severity: Medium
requiredDataConnectors:
  - connectorId: BehaviorAnalytics
    dataTypes:
      - BehaviorAnalytics
  - connectorId: AzureActiveDirectory
    dataTypes:
      - IdentityInfo
queryFrequency: PT1H
queryPeriod: P1D
triggerOperator: gt
triggerThreshold: 0
status: Available
tactics:
  - InitialAccess
  - DefenseEvasion
  - CredentialAccess
techniques:
  - T1078
  - T1078.004
  - T1562
  - T1110
tags:
  - BehaviorAnalytics
  - AnomalyDetection
  - UEBA
  - InsiderThreat
query: |
  let lookback = 1d;
  let anomalyThreshold = 2;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(lookback)
  | where ActivityType in ("LogOn", "FailedLogOn", "UserAccess")
  | where InvestigationPriority >= anomalyThreshold
  | join kind=leftouter (
      IdentityInfo
      | where TimeGenerated >= ago(30d)
      | summarize arg_max(TimeGenerated, *) by AccountUPN
      | project AccountUPN, Department, JobTitle, Manager, EmployeeId
  ) on $left.UserPrincipalName == $right.AccountUPN
  | extend
      AnomalyScore = InvestigationPriority,
      RiskLevel = case(
          InvestigationPriority >= 4, "Critical",
          InvestigationPriority >= 3, "High", 
          InvestigationPriority >= 2, "Medium",
          "Low"
      ),
      UserContext = strcat("Dept: ", coalesce(Department, "Unknown"), " | Role: ", coalesce(JobTitle, "Unknown")),
      AnomalyReason = case(
          ActivityType == "FailedLogOn", "Unusual Failed Login Pattern",
          ActivityType == "LogOn", "Anomalous Login Behaviour", 
          ActivityType == "UserAccess", "Unusual Access Pattern",
          "Unknown Anomaly"
      )
  | extend
      ThreatScore = case(
          RiskLevel == "Critical", 90,
          RiskLevel == "High", 75,
          RiskLevel == "Medium", 50,
          25
      )
  | where AnomalyScore >= anomalyThreshold
  | summarize 
      AnomalousActivities = count(),
      HighestAnomalyScore = max(AnomalyScore),
      AnomalyTypes = make_set(AnomalyReason),
      ActivityTypes = make_set(ActivityType),
      SourceIPs = make_set(SourceIPAddress),
      Devices = make_set(SourceDevice),
      FirstAnomalyTime = min(TimeGenerated),
      LastAnomalyTime = max(TimeGenerated)
      by UserPrincipalName, Department, JobTitle, UserContext
  | extend
      ThreatLevel = case(
          HighestAnomalyScore >= 4, "Critical",
          HighestAnomalyScore >= 3, "High",
          HighestAnomalyScore >= 2, "Medium", 
          "Low"
      ),
      AnomalyWindow = LastAnomalyTime - FirstAnomalyTime,
      UniqueIPs = array_length(SourceIPs),
      UniqueDevices = array_length(Devices)
  | where AnomalousActivities >= 1
  | project-reorder 
      LastAnomalyTime, 
      UserPrincipalName, 
      ThreatLevel, 
      HighestAnomalyScore, 
      AnomalousActivities, 
      AnomalyTypes,
      UserContext,
      UniqueIPs,
      UniqueDevices,
      SourceIPs,
      Devices
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: UserPrincipalName
      - identifier: Name
        columnName: UserPrincipalName
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: SourceIPs
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: PT6H
    matchingMethod: AllEntities
    groupByEntities: [Account]
    groupByAlertDetails: [DisplayName]
    groupByCustomDetails: [ThreatLevel]
eventGroupingSettings:
  aggregationKind: AlertPerResult
suppressionDuration: PT6H
suppressionEnabled: false
alertDetailsOverride:
  alertDisplayNameFormat: "Anomalous behaviour detected for user {{UserPrincipalName}} - {{ThreatLevel}} threat level"
  alertDescriptionFormat: "User {{UserPrincipalName}} exhibited {{AnomalousActivities}} anomalous activities with highest score {{HighestAnomalyScore}}. Anomaly types: {{AnomalyTypes}}"
  alertSeverityColumnName: ThreatLevel
customDetails:
  AnomalyScore: HighestAnomalyScore
  AnomalousActivityCount: AnomalousActivities
  ThreatAssessment: ThreatLevel
  AnomalyCategories: AnomalyTypes
  UserDepartment: Department
  UserRole: JobTitle
  UniqueIPCount: UniqueIPs
  UniqueDeviceCount: UniqueDevices
  SourceIPAddresses: SourceIPs
version: 1.0.0
kind: Scheduled
```

### Key Features

**Behaviour Analytics Integration**:
```kql
BehaviorAnalytics
| where InvestigationPriority >= anomalyThreshold
```

**Identity Context Enrichment**:
```kql
| join kind=leftouter (
    IdentityInfo
    | project AccountUPN, Department, JobTitle, Manager
) on $left.UserPrincipalName == $right.AccountUPN
```

**Multi-Dimensional Risk Scoring**:
```kql
RiskLevel = case(
    InvestigationPriority >= 4, "Critical",
    InvestigationPriority >= 3, "High", 
    InvestigationPriority >= 2, "Medium",
    "Low"
)
```

**Anomaly Pattern Analysis**:
```kql
| summarize 
    AnomalousActivities = count(),
    HighestAnomalyScore = max(AnomalyScore),
    AnomalyTypes = make_set(AnomalyReason)
```

### Advanced Analytics Capabilities

**Behavioural Baseline Comparison**: Uses Microsoft's ML models to identify deviations from normal user behaviour

**Contextual Risk Assessment**: Incorporates organisational context (department, role) into risk calculations

**Pattern Aggregation**: Groups multiple anomalous activities for comprehensive threat assessment

**Temporal Analysis**: Tracks anomaly evolution over time windows

### When to Use

✅ **Ideal for**:
- Insider threat programmes
- Advanced persistent threat detection
- Zero-day attack identification
- User behaviour monitoring
- Machine learning-based detection
- Sophisticated threat hunting

❌ **Consider alternatives for**:
- Simple rule-based detection
- High-frequency, low-complexity events
- Environments without behaviour analytics data
- Basic compliance monitoring

---

## Template Comparison Matrix

| Feature | Minimal | Standard | Advanced | NRT | Anomaly |
|---------|---------|----------|----------|-----|---------|
| **Complexity** | Low | Medium | High | Medium | High |
| **Data Sources** | Single | Single | Multiple | Single | Multiple |
| **Query Logic** | Basic | Enhanced | Complex | Optimised | ML-Based |
| **Entity Mapping** | Basic | Multiple | Comprehensive | Multiple | Enhanced |
| **Incident Config** | None | Basic | Advanced | Basic | Advanced |
| **Custom Details** | None | None | Rich | Rich | Rich |
| **Alert Override** | None | None | Dynamic | Dynamic | Dynamic |
| **MITRE Mapping** | Basic | Basic | Comprehensive | Specific | Comprehensive |
| **Processing** | Standard | Standard | Standard | Real-time | Standard |
| **Use Case** | Learning | Production | APT/Hunting | Critical | Insider/ML |

---

## Customisation Guidelines

### Phase 1: Core Configuration

**Essential Customisation Points**:

```yaml
# 1. Rule Identity
name: "Your Descriptive Rule Name"
description: |
  Clear description of the threat being detected,
  why it's important, and what actions should be taken.

# 2. Severity Assessment
severity: Medium  # Adjust based on threat impact

# 3. Data Source Selection
requiredDataConnectors:
  - connectorId: "YourConnector"
    dataTypes: ["YourTable"]
```

### Phase 2: Query Development

**Query Customisation Strategy**:

```kql
// 1. Set parameters for easy tuning
let lookbackPeriod = 1h;
let alertThreshold = 5;

// 2. Primary detection logic
YourTable
| where TimeGenerated >= ago(lookbackPeriod)
| where YourConditions

// 3. Add enrichment and context
| extend YourCalculations

// 4. Apply threshold filtering
| where YourMetric > alertThreshold
```

### Phase 3: Advanced Features

**Production Enhancement**:

```yaml
# Advanced incident management
incidentConfiguration:
  groupingConfiguration:
    groupByEntities: ["YourKeyEntities"]

# Custom alert formatting
alertDetailsOverride:
  alertDisplayNameFormat: "{{YourVariables}}"

# Investigation context
customDetails:
  YourKey: "YourValue"
```

---

## Best Practices

### Template Selection

1. **Start Simple**: Begin with Minimal or Standard templates
2. **Assess Requirements**: Match complexity to use case needs
3. **Consider Performance**: Higher complexity requires more resources
4. **Plan for Growth**: Choose templates that can be enhanced over time

### Customisation Approach

1. **Understand the Template**: Review all sections before modification
2. **Test Incrementally**: Validate each change separately
3. **Document Changes**: Comment your modifications clearly
4. **Performance Monitor**: Watch for query performance impacts

### Production Deployment

1. **Validate Data Sources**: Ensure all required connectors are active
2. **Test Query Logic**: Verify detection accuracy with historical data
3. **Review Alert Volume**: Assess potential alert frequency
4. **Configure Notifications**: Set up appropriate response workflows

### Maintenance Strategy

1. **Regular Review**: Assess template effectiveness monthly
2. **Tune Thresholds**: Adjust based on false positive rates
3. **Update MITRE Mappings**: Keep attack technique mappings current
4. **Monitor Performance**: Track query execution times and costs

---

## Common Use Case Mappings

### By Industry

**Financial Services**:
- Advanced Template: Fraud detection and insider trading
- Anomaly Template: Unusual transaction patterns
- NRT Template: Critical system access monitoring

**Healthcare**:
- Standard Template: HIPAA compliance monitoring
- Anomaly Template: Unusual patient data access
- NRT Template: Critical patient system alerts

**Manufacturing**:
- Advanced Template: Intellectual property protection
- NRT Template: Critical infrastructure monitoring
- Standard Template: General security monitoring

### By Threat Type

**External Threats**:
- Advanced Template: APT and sophisticated attacks
- Standard Template: Common attack patterns
- NRT Template: Critical system breaches

**Insider Threats**:
- Anomaly Template: Behavioural analysis
- Advanced Template: Privilege abuse detection
- Standard Template: Policy violations

**Infrastructure Threats**:
- NRT Template: System tampering
- Advanced Template: Multi-stage attacks
- Standard Template: Configuration monitoring

---

## Performance Considerations

### Resource Usage by Template

| Template | CPU Usage | Memory Usage | Storage I/O | Cost Impact |
|----------|-----------|--------------|-------------|-------------|
| Minimal | Low | Low | Low | Minimal |
| Standard | Medium | Medium | Medium | Moderate |
| Advanced | High | High | High | Significant |
| NRT | Medium | Medium | Low | Moderate |
| Anomaly | High | High | High | Significant |

### Optimisation Strategies

**Query Performance**:
- Use appropriate time ranges
- Filter early in the pipeline
- Leverage indexed columns
- Avoid unnecessary joins

**Cost Management**:
- Monitor data ingestion costs
- Optimise query frequency
- Use appropriate retention policies
- Consider data sampling for high-volume sources

**Alert Quality**:
- Tune thresholds to reduce false positives
- Implement proper suppression
- Use intelligent grouping
- Provide rich investigation context

---

## Getting Started Recommendations

### For New Users

1. **Start with Minimal Template**: Learn basic rule structure
2. **Progress to Standard**: Add production features gradually
3. **Experiment with NRT**: Understand real-time capabilities
4. **Explore Advanced**: When ready for complex scenarios

### For Experienced Users

1. **Choose by Use Case**: Select template matching threat model
2. **Customise Extensively**: Adapt to specific environment needs
3. **Implement Best Practices**: Follow security operations standards
4. **Monitor and Tune**: Continuously improve detection quality

### For Security Teams

1. **Standardise on Templates**: Ensure consistent rule structure
2. **Develop Custom Templates**: Create organisation-specific variants
3. **Implement Peer Review**: Quality assurance for rule deployment
4. **Document Customisations**: Maintain change documentation

---

## Additional Resources

### Microsoft Documentation

- [Sentinel Analytics Rules](https://docs.microsoft.com/azure/sentinel/tutorial-detect-threats-custom)
- [KQL Query Language](https://docs.microsoft.com/azure/data-explorer/kusto/query/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Behaviour Analytics](https://docs.microsoft.com/azure/sentinel/identify-threats-with-entity-behavior-analytics)

### Community Resources

- [Sentinel Community GitHub](https://github.com/Azure/Azure-Sentinel)
- [Security Content Hub](https://techcommunity.microsoft.com/t5/azure-sentinel-blog/bg-p/AzureSentinelBlog)
- [KQL Learning Resources](https://docs.microsoft.com/azure/data-explorer/kusto/query/tutorials/learn-common-operators)

### SentinelCodeGuard Resources

- [Installation Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)
- [Configuration Options](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Options)
- [ARM Template Conversion](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/ARMTemplatetoYAMLConversion)

---

*For technical support and feature requests, visit our [GitHub repository](https://github.com/noodlemctwoodle/SentinelCodeGuard) or consult the [comprehensive wiki documentation](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki).*