# Behavior Analytics Template

![Beta](https://img.shields.io/badge/status-beta-orange) ![Template](https://img.shields.io/badge/template-behavior--analytics-purple) ![ML](https://img.shields.io/badge/ML-enabled-green) ![UEBA](https://img.shields.io/badge/UEBA-integrated-blue)

The **Behavior Analytics Template** leverages Microsoft Sentinel's User and Entity Behavior Analytics (UEBA) capabilities to detect anomalous user behavior patterns using machine learning models. This template is designed for sophisticated insider threat detection and compromised account identification.

## Overview

### Purpose

The Behavior Analytics Template creates detection rules that utilize Microsoft Sentinel's built-in machine learning models to identify users exhibiting anomalous behavior patterns. It combines behavior analytics data with organizational context to provide high-fidelity insider threat and compromised account detection.

### Target Audience

- **Security Analysts** focused on insider threats
- **UEBA Specialists** implementing behavioral monitoring
- **Threat Hunters** investigating user anomalies
- **Compliance Teams** monitoring user activity
- **Identity Security Teams** protecting privileged accounts
- **SOC Teams** reducing false positives through ML

### Use Cases

- **Insider Threat Detection**: Identify malicious insiders
- **Compromised Account Detection**: Spot account takeovers
- **Privilege Abuse Monitoring**: Detect misuse of elevated access
- **Anomalous Access Patterns**: Identify unusual data access
- **Off-Hours Activity Detection**: Monitor after-hours access
- **Geographic Anomalies**: Detect impossible travel scenarios
- **Application Usage Anomalies**: Identify unusual app access patterns
- **Data Exfiltration Indicators**: Spot abnormal data movement

### Key Features

- **Machine Learning Integration**: Uses Sentinel's built-in UEBA models
- **Organizational Context**: Enriches alerts with HR data
- **Risk Scoring**: ML-generated investigation priorities
- **User Grouping**: Groups incidents by user account
- **Custom Risk Assessment**: Translates ML scores to business risk

## Prerequisites

### Required Sentinel Features

1. **UEBA Must Be Enabled**:
   - Navigate to Sentinel → Configuration → Settings → User and Entity Behavior Analytics
   - Enable UEBA for your workspace
   - Configure data sources for behavior analysis

2. **Required Data Connectors**:
   - **BehaviorAnalytics**: Core UEBA data (auto-generated)
   - **Azure Active Directory**: IdentityInfo table
   - **Additional Sources**: SigninLogs, AuditLogs (for enrichment)

3. **Data Requirements**:
   - Minimum 2 weeks of historical data for baseline establishment
   - Active user authentication data
   - Organizational identity information

### UEBA Configuration

#### Enable UEBA in Sentinel

```bash
# Via Azure CLI
az sentinel setting create \
    --resource-group "your-rg" \
    --workspace-name "your-sentinel-workspace" \
    --setting-name "UEBA" \
    --enabled true
```

#### Required Data Sources for UEBA

| Data Source | Purpose | Criticality |
|-------------|---------|-------------|
| Azure AD SigninLogs | Authentication patterns | Critical |
| Azure AD AuditLogs | Administrative activities | High |
| Office 365 Activity | Application usage | High |
| Security Events | Endpoint activities | Medium |
| Azure Activity | Cloud resource access | Medium |

## Template Structure

### Complete Template

```yaml
# Microsoft Sentinel Analytics Rule - Behavior Analytics Detection Template
# Uses BehaviorAnalytics and IdentityInfo tables for anomaly detection

id: "{{GUID}}"
name: "Anomalous User Behavior Detection"
description: |
  'Detects users with anomalous behavior patterns based on Microsoft Sentinel behavior analytics data'
severity: "Medium"
requiredDataConnectors:
  - connectorId: "BehaviorAnalytics"
    dataTypes:
      - "BehaviorAnalytics"
  - connectorId: "AzureActiveDirectory"
    dataTypes:
      - "IdentityInfo"
queryFrequency: "PT1H"
queryPeriod: "P1D"
triggerOperator: "gt"
triggerThreshold: 0
status: "Available"
tactics:
  - "InitialAccess"
  - "DefenseEvasion"
techniques:
  - "T1078"
  - "T1562"
tags:
  - "BehaviorAnalytics"
  - "AnomalyDetection"
  - "UEBA"
query: |
  let lookback = 1d;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(lookback)
  | where ActivityType in ("LogOn", "FailedLogOn")
  | where InvestigationPriority > 1  // Focus on higher priority anomalies
  | join kind=leftouter (
      IdentityInfo
      | where TimeGenerated >= ago(30d)
      | summarize arg_max(TimeGenerated, *) by AccountUPN
      | project AccountUPN, Department, JobTitle, Manager
  ) on $left.UserPrincipalName == $right.AccountUPN
  | extend
      AnomalyScore = InvestigationPriority,
      RiskLevel = case(
          InvestigationPriority >= 3, "High",
          InvestigationPriority >= 2, "Medium",
          "Low"
      ),
      UserContext = strcat("Dept: ", Department, " | Role: ", JobTitle)
  | where AnomalyScore >= 2  // Filter for medium+ risk
  | project 
      TimeGenerated,
      UserPrincipalName,
      ActivityType,
      AnomalyScore,
      RiskLevel,
      UserContext,
      SourceIPAddress,
      SourceDevice,
      DestinationIPAddress
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "SourceIPAddress"
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT6H"
    matchingMethod: "AllEntities"
    groupByEntities: ["Account"]
customDetails:
  AnomalyScore: "AnomalyScore"
  RiskAssessment: "RiskLevel"
  UserDepartment: "Department"
  UserRole: "JobTitle"
version: "1.0.0"
kind: "Scheduled"
```

## Behavior Analytics Deep Dive

### Understanding the BehaviorAnalytics Table

The `BehaviorAnalytics` table is automatically populated by Sentinel's UEBA engine and contains ML-generated insights about user and entity behavior.

#### Key Fields in BehaviorAnalytics

| Field | Description | Values | Use Case |
|-------|-------------|--------|----------|
| `UserPrincipalName` | User identifier | Email/UPN | Primary user tracking |
| `ActivityType` | Type of activity analyzed | LogOn, FailedLogOn, etc. | Activity categorization |
| `InvestigationPriority` | ML-generated priority score | 0-3 | Risk assessment |
| `ActivityInsights` | ML insights about the activity | JSON array | Detailed analysis |
| `SourceIPAddress` | Source IP of activity | IP address | Geographic/threat analysis |
| `SourceDevice` | Source device information | Device name/ID | Device tracking |
| `UsersInsights` | User-specific insights | JSON array | User behavior patterns |

#### Investigation Priority Levels

| Priority | Score Range | Description | Typical Use Case |
|----------|-------------|-------------|------------------|
| **Critical** | 3 | Highly anomalous behavior requiring immediate attention | Account compromise, insider threats |
| **High** | 2-2.9 | Significant anomalies worth investigating | Privilege misuse, policy violations |
| **Medium** | 1-1.9 | Minor anomalies for monitoring | Baseline deviations, training needs |
| **Low** | 0-0.9 | Normal behavior with slight variations | Informational only |

### Query Structure Analysis

#### Template Query Breakdown

```yaml
query: |
  let lookback = 1d;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(lookback)
  | where ActivityType in ("LogOn", "FailedLogOn")
  | where InvestigationPriority > 1  // Focus on higher priority anomalies
  | join kind=leftouter (
      IdentityInfo
      | where TimeGenerated >= ago(30d)
      | summarize arg_max(TimeGenerated, *) by AccountUPN
      | project AccountUPN, Department, JobTitle, Manager
  ) on $left.UserPrincipalName == $right.AccountUPN
  | extend
      AnomalyScore = InvestigationPriority,
      RiskLevel = case(
          InvestigationPriority >= 3, "High",
          InvestigationPriority >= 2, "Medium",
          "Low"
      ),
      UserContext = strcat("Dept: ", Department, " | Role: ", JobTitle)
  | where AnomalyScore >= 2  // Filter for medium+ risk
  | project 
      TimeGenerated,
      UserPrincipalName,
      ActivityType,
      AnomalyScore,
      RiskLevel,
      UserContext,
      SourceIPAddress,
      SourceDevice,
      DestinationIPAddress
```

#### Query Components Deep Dive

**1. Time Range Configuration**:

```kql
let lookback = 1d;
```

- **Purpose**: Defines analysis window
- **Tuning**: Adjust based on detection requirements
- **Performance**: Shorter periods improve query speed

**2. Core UEBA Data Filtering**:

```kql
BehaviorAnalytics
| where TimeGenerated >= ago(lookback)
| where ActivityType in ("LogOn", "FailedLogOn")
| where InvestigationPriority > 1
```

- **Time Filter**: Restricts to recent activities
- **Activity Focus**: Concentrates on authentication events
- **Priority Filter**: Excludes low-priority anomalies

**3. Organizational Context Enrichment**:

```kql
| join kind=leftouter (
    IdentityInfo
    | where TimeGenerated >= ago(30d)
    | summarize arg_max(TimeGenerated, *) by AccountUPN
    | project AccountUPN, Department, JobTitle, Manager
) on $left.UserPrincipalName == $right.AccountUPN
```

- **Data Source**: IdentityInfo from Azure AD
- **Join Type**: Left outer (preserves all behavior records)
- **Time Window**: 30-day lookback for identity data
- **Deduplication**: Gets most recent identity info per user

**4. Risk Assessment Logic**:

```kql
| extend
    AnomalyScore = InvestigationPriority,
    RiskLevel = case(
        InvestigationPriority >= 3, "High",
        InvestigationPriority >= 2, "Medium",
        "Low"
    ),
    UserContext = strcat("Dept: ", Department, " | Role: ", JobTitle)
```

- **Score Mapping**: Preserves ML-generated priority
- **Risk Categorization**: Translates numeric scores to business terms
- **Context Building**: Creates human-readable user context

### Advanced Query Patterns

#### Multi-Activity Type Analysis

```kql
let analysisWindow = 1d;

BehaviorAnalytics
| where TimeGenerated >= ago(analysisWindow)
| where InvestigationPriority >= 2
| summarize 
    AnomalousActivities = make_set(ActivityType),
    MaxPriority = max(InvestigationPriority),
    ActivityCount = count(),
    UniqueDevices = dcount(SourceDevice),
    UniqueIPs = dcount(SourceIPAddress)
  by UserPrincipalName, bin(TimeGenerated, 1h)
| where ActivityCount > 1  // Multiple anomalous activities
```

#### Geographic Anomaly Detection

```kql
BehaviorAnalytics
| where TimeGenerated >= ago(1d)
| where ActivityType == "LogOn"
| where InvestigationPriority >= 2
| join kind=leftouter (
    SigninLogs
    | where TimeGenerated >= ago(1d)
    | project UserPrincipalName, IPAddress, LocationDetails
) on UserPrincipalName
| extend CountryCode = tostring(LocationDetails.countryOrRegion)
| summarize 
    Countries = make_set(CountryCode),
    AnomalyScore = max(InvestigationPriority)
  by UserPrincipalName
| where array_length(Countries) > 1  // Multiple countries
```

#### Privilege Escalation Correlation

```kql
let privilegedUsers = IdentityInfo
| where TimeGenerated >= ago(30d)
| where JobTitle has_any ("admin", "manager", "director", "executive")
| distinct AccountUPN;

BehaviorAnalytics
| where TimeGenerated >= ago(1d)
| where InvestigationPriority >= 2
| where UserPrincipalName in (privilegedUsers)
| join kind=leftouter (
    AuditLogs
    | where TimeGenerated >= ago(1d)
    | where Category == "RoleManagement"
    | project InitiatedBy.user.userPrincipalName, OperationName, Result
) on $left.UserPrincipalName == $right.userPrincipalName
```

## Activity Types and Insights

### Common Activity Types

| Activity Type | Description | Typical Anomalies |
|---------------|-------------|-------------------|
| `LogOn` | Successful authentication | Unusual times, locations, devices |
| `FailedLogOn` | Failed authentication attempts | Brute force, credential stuffing |
| `MailItemsAccessed` | Email access patterns | Unusual email access volume |
| `FileUploaded` | File upload activities | Data exfiltration patterns |
| `FileDownloaded` | File download activities | Unusual data access |
| `ApplicationUsed` | Application usage | Unauthorized app access |

### Activity Insights Analysis

The `ActivityInsights` field contains JSON arrays with detailed ML analysis:

```kql
BehaviorAnalytics
| where TimeGenerated >= ago(1d)
| extend InsightDetails = parse_json(ActivityInsights)
| mv-expand InsightDetails
| extend 
    InsightType = tostring(InsightDetails.InsightType),
    Evidence = tostring(InsightDetails.Evidence),
    EntityType = tostring(InsightDetails.EntityType)
| summarize Insights = make_set(InsightType) by UserPrincipalName
```

#### Common Insight Types

| Insight Type | Description | Investigation Focus |
|--------------|-------------|-------------------|
| `FirstTimeUserConnectedFromCountry` | User's first connection from a country | Geographic anomaly |
| `FirstTimeUserConnectedFromISP` | First time from specific ISP | Network anomaly |
| `UncommonUserAgent` | Unusual browser/client | Potential compromise |
| `NewUserAgent` | Never-before-seen user agent | Tool/technique change |
| `UncommonApplicationForUser` | Unusual app access | Privilege abuse |

## Organizational Context Integration

### IdentityInfo Table Structure

The `IdentityInfo` table provides organizational context for users:

| Field | Description | Use Case |
|-------|-------------|----------|
| `AccountUPN` | User Principal Name | User identification |
| `AccountDisplayName` | Display name | Human-readable identification |
| `Department` | Department/division | Business context |
| `JobTitle` | Job title/role | Privilege context |
| `Manager` | Manager UPN | Reporting structure |
| `OnPremisesSecurityIdentifier` | On-prem SID | Hybrid environment tracking |

### Advanced Context Enrichment

#### Department-Based Risk Assessment

```kql
| join kind=leftouter (
    IdentityInfo
    | where TimeGenerated >= ago(30d)
    | summarize arg_max(TimeGenerated, *) by AccountUPN
    | extend DepartmentRisk = case(
        Department in ("Finance", "Executive", "Legal"), "Critical",
        Department in ("IT", "Security", "HR"), "High",
        Department in ("Sales", "Marketing"), "Medium",
        "Standard"
    )
) on $left.UserPrincipalName == $right.AccountUPN
```

#### Role-Based Anomaly Scoring

```kql
| extend RoleAdjustedScore = case(
    JobTitle has_any ("CEO", "CFO", "CTO"), InvestigationPriority * 1.5,
    JobTitle has_any ("Director", "VP"), InvestigationPriority * 1.3,
    JobTitle has_any ("Manager", "Lead"), InvestigationPriority * 1.1,
    InvestigationPriority
)
```

#### Manager Notification Logic

```kql
| extend NotificationLevel = case(
    InvestigationPriority >= 3, "Immediate",
    InvestigationPriority >= 2 and JobTitle has "admin", "Urgent",
    InvestigationPriority >= 2, "Standard",
    "None"
)
```

## Incident Configuration for UEBA

### Template Configuration

```yaml
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    reopenClosedIncident: false
    lookbackDuration: "PT6H"
    matchingMethod: "AllEntities"
    groupByEntities: ["Account"]
```

### UEBA-Specific Grouping Strategy

#### User-Centric Grouping

- **Primary Grouping**: By user account (`groupByEntities: ["Account"]`)
- **Rationale**: Tracks user behavior progression over time
- **Benefit**: Provides comprehensive user activity timeline

#### Time Window Considerations

- **Template Setting**: `PT6H` (6 hours)
- **Purpose**: Groups related user activities within reasonable timeframe
- **Adjustment**: Extend for long-term campaigns, reduce for acute incidents

#### Advanced Grouping Options

**Campaign-Based Grouping**:

```yaml
groupingConfiguration:
  enabled: true
  lookbackDuration: "P1D"
  groupByEntities: ["Account"]
  groupByCustomDetails: ["Department", "RiskLevel"]
```

**Multi-User Campaign Detection**:

```yaml
groupingConfiguration:
  enabled: true
  lookbackDuration: "PT12H"
  groupByCustomDetails: ["AttackVector", "SourceCountry"]
  groupByAlertDetails: ["DisplayName"]
```

### Custom Details for UEBA

#### Template Configuration

```yaml
customDetails:
  AnomalyScore: "AnomalyScore"
  RiskAssessment: "RiskLevel"
  UserDepartment: "Department"
  UserRole: "JobTitle"
```

#### Extended Custom Details

**Comprehensive User Context**:

```yaml
customDetails:
  # ML Analysis
  AnomalyScore: "AnomalyScore"
  RiskAssessment: "RiskLevel"
  InsightTypes: "InsightTypes"
  
  # User Context
  UserDepartment: "Department"
  UserRole: "JobTitle"
  UserManager: "Manager"
  
  # Activity Context
  ActivityTypes: "ActivityTypes"
  DeviceCount: "UniqueDevices"
  LocationCount: "UniqueLocations"
  
  # Timeline
  FirstAnomalousActivity: "FirstSeen"
  LastAnomalousActivity: "LastSeen"
  ActivityDuration: "Duration"
```

## Customization Examples

### Insider Threat Focus

```yaml
name: "High-Risk Insider Threat Detection"
description: |
  Detects high-priority behavioral anomalies in privileged users
  with focus on data access and administrative activities.

query: |
  let privilegedRoles = dynamic(["Admin", "Manager", "Director", "Executive"]);
  let criticalDepts = dynamic(["Finance", "Legal", "Executive", "IT"]);
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where InvestigationPriority >= 2
  | where ActivityType in ("FileDownloaded", "MailItemsAccessed", "ApplicationUsed")
  | join kind=inner (
      IdentityInfo
      | where TimeGenerated >= ago(30d)
      | summarize arg_max(TimeGenerated, *) by AccountUPN
      | where Department in (criticalDepts) or JobTitle has_any (privilegedRoles)
  ) on $left.UserPrincipalName == $right.AccountUPN
  | extend
      ThreatLevel = case(
          InvestigationPriority >= 3 and Department in (criticalDepts), "Critical",
          InvestigationPriority >= 3, "High",
          InvestigationPriority >= 2 and Department in (criticalDepts), "High",
          "Medium"
      )
  | where ThreatLevel in ("Critical", "High")
```

### Compromised Account Detection

```yaml
name: "Compromised Account Behavior Detection"
description: |
  Identifies accounts showing signs of compromise based on
  authentication and access pattern anomalies.

query: |
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where ActivityType in ("LogOn", "FailedLogOn")
  | where InvestigationPriority >= 2
  | summarize
      MaxPriority = max(InvestigationPriority),
      ActivityTypes = make_set(ActivityType),
      Countries = make_set(SourceCountry),
      Devices = make_set(SourceDevice),
      FirstActivity = min(TimeGenerated),
      LastActivity = max(TimeGenerated)
    by UserPrincipalName
  | extend
      CompromiseIndicators = bag_pack(
          "MultipleCountries", array_length(Countries) > 1,
          "MultipleDevices", array_length(Devices) > 2,
          "MixedActivities", array_length(ActivityTypes) > 1,
          "HighPriority", MaxPriority >= 3
      ),
      CompromiseScore = 
          iff(array_length(Countries) > 1, 2, 0) +
          iff(array_length(Devices) > 2, 2, 0) +
          iff(MaxPriority >= 3, 3, 1)
  | where CompromiseScore >= 4
```

### VIP Monitoring

```yaml
name: "VIP User Anomaly Monitoring"
description: |
  Enhanced monitoring for executive and high-value users
  with immediate alerting for any anomalous behavior.

query: |
  let vipUsers = IdentityInfo
  | where TimeGenerated >= ago(30d)
  | where JobTitle has_any ("CEO", "CFO", "CTO", "President", "Executive")
  | distinct AccountUPN;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where UserPrincipalName in (vipUsers)
  | where InvestigationPriority > 0  // Any anomaly for VIPs
  | join kind=leftouter (
      IdentityInfo
      | where TimeGenerated >= ago(30d)
      | summarize arg_max(TimeGenerated, *) by AccountUPN
  ) on $left.UserPrincipalName == $right.AccountUPN
  | extend
      VIPRiskLevel = case(
          InvestigationPriority >= 2, "Critical",
          InvestigationPriority >= 1, "High",
          "Medium"
      ),
      ExecutiveContext = strcat(JobTitle, " - ", Department)
```

## Best Practices

### UEBA Implementation

1. **Baseline Period**: Allow 2-4 weeks for ML models to establish baselines
2. **Data Quality**: Ensure consistent, high-quality identity data
3. **Gradual Deployment**: Start with high-confidence scenarios
4. **Regular Review**: Monitor and adjust investigation priority thresholds
5. **User Education**: Train analysts on interpreting ML insights

### Query Optimization

1. **Priority Filtering**: Use investigation priority to focus on relevant anomalies
2. **Activity Type Selection**: Target specific activity types for use case
3. **Time Window Management**: Balance detection capability with performance
4. **Join Efficiency**: Optimize joins with IdentityInfo table
5. **Insight Parsing**: Parse JSON insights only when needed

### False Positive Reduction

1. **Context Enrichment**: Use organizational data to reduce noise
2. **Department Allowlists**: Exclude known legitimate patterns by department
3. **Time-Based Filtering**: Consider business hours and time zones
4. **Gradual Threshold Adjustment**: Start conservative and tune over time
5. **Feedback Integration**: Use analyst feedback to improve detection

### Investigation Workflow

1. **Priority Triage**: Focus on highest investigation priorities first
2. **User Timeline**: Review complete user activity timeline
3. **Context Analysis**: Consider user role and department context
4. **Correlation**: Look for related activities across data sources
5. **Documentation**: Record findings for ML model improvement

## Common Scenarios and Examples

### Scenario 1: After-Hours Executive Access

```yaml
name: "Executive After-Hours Anomalous Activity"
query: |
  let executives = IdentityInfo
  | where JobTitle has_any ("CEO", "CFO", "CTO", "VP", "President")
  | distinct AccountUPN;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where UserPrincipalName in (executives)
  | where InvestigationPriority >= 1
  | extend HourOfDay = datetime_part("hour", TimeGenerated)
  | where HourOfDay not between (7 .. 19)  // Outside business hours
  | join kind=leftouter IdentityInfo on $left.UserPrincipalName == $right.AccountUPN
```

### Scenario 2: Department-Specific Data Access Anomalies

```yaml
name: "Finance Department Data Access Anomalies"
query: |
  let financeUsers = IdentityInfo
  | where Department == "Finance"
  | distinct AccountUPN;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where UserPrincipalName in (financeUsers)
  | where ActivityType in ("FileDownloaded", "FileUploaded", "MailItemsAccessed")
  | where InvestigationPriority >= 2
  | extend DataRiskLevel = case(
      ActivityType == "FileDownloaded" and InvestigationPriority >= 3, "Critical",
      ActivityType == "FileUploaded", "High",
      "Medium"
  )
```

### Scenario 3: New User Behavioral Monitoring

```yaml
name: "New User Behavioral Learning Period Monitoring"
query: |
  let newUsers = IdentityInfo
  | where TimeGenerated >= ago(30d)
  | where AccountCreatedDateTime >= ago(30d)
  | distinct AccountUPN;
  
  BehaviorAnalytics
  | where TimeGenerated >= ago(1d)
  | where UserPrincipalName in (newUsers)
  | where InvestigationPriority >= 1  // Lower threshold for new users
  | join kind=leftouter IdentityInfo on $left.UserPrincipalName == $right.AccountUPN
  | extend NewUserRisk = "Learning Phase - " + tostring(InvestigationPriority)
```

## Troubleshooting

### Common Issues

**UEBA Not Generating Data**:

- **Symptom**: Empty BehaviorAnalytics table
- **Solutions**:
  - Verify UEBA is enabled in Sentinel settings
  - Check data connector configurations
  - Ensure sufficient historical data (2+ weeks)
  - Verify required licenses (UEBA requires specific licensing)

**Low Investigation Priorities**:

- **Symptom**: All priorities are 0 or very low
- **Solutions**:
  - Wait for baseline establishment (2-4 weeks)
  - Check data source quality and volume
  - Review UEBA configuration settings
  - Verify user activity patterns exist

**Missing IdentityInfo Data**:

- **Symptom**: No organizational context in results
- **Solutions**:
  - Verify Azure AD connector is working
  - Check IdentityInfo table population
  - Ensure proper permissions for identity data sync
  - Review connector configuration

**Performance Issues**:

- **Symptom**: Slow query execution
- **Solutions**:
  - Reduce lookback periods
  - Add more restrictive filters
  - Optimize join conditions
  - Consider query chunking for large datasets

### Validation Errors

**Data Connector Issues**:
```
❌ BehaviorAnalytics connector not found
✅ Fix: Enable UEBA in Sentinel configuration
```

**Query Syntax Errors**:
```
❌ Column 'InvestigationPriority' not found
✅ Fix: Verify UEBA is generating data and table schema
```

**Join Failures**:
```
❌ IdentityInfo join returning no results
✅ Fix: Check UPN matching and data availability
```

## Related Resources

- **[Advanced Rule Template](AdvancedRuleTemplate.md)**: For complex non-ML detection scenarios
- **[Standard Rule Template](StandardRuleTemplate.md)**: For basic detection requirements
- **[NRT Rule Template](NRTRuleTemplate.md)**: For real-time detection needs

## Additional Resources

- [Microsoft Sentinel UEBA Documentation](https://docs.microsoft.com/azure/sentinel/identify-threats-with-entity-behavior-analytics)
- [UEBA Configuration Guide](https://docs.microsoft.com/azure/sentinel/enable-entity-behavior-analytics)
- [BehaviorAnalytics Table Schema](https://docs.microsoft.com/azure/azure-monitor/reference/tables/behavioranalytics)
- [Identity Protection Integration](https://docs.microsoft.com/azure/active-directory/identity-protection/)

---

*This template leverages machine learning for sophisticated behavioral analysis. Ensure proper UEBA configuration and sufficient baseline data for optimal results.*
