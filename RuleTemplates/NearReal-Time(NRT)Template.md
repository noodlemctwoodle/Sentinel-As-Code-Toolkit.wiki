# Near Real-Time (NRT) Template

![Beta](https://img.shields.io/badge/status-beta-orange) ![Template](https://img.shields.io/badge/template-NRT-red) ![Real-Time](https://img.shields.io/badge/processing-real--time-green) ![Critical](https://img.shields.io/badge/priority-critical-red)

The **Near Real-Time (NRT) Template** is designed for ultra-low latency detection of critical security events that require immediate response. This template provides sub-minute detection capabilities for high-priority threats that cannot wait for standard scheduled rule intervals.

## Overview

### Purpose

The NRT Template creates analytics rules that process data in near real-time (typically within 1-2 minutes) to detect critical security events requiring immediate incident response. It sacrifices some query complexity for speed and immediate alerting.

### Target Audience

- **Incident Response Teams** requiring immediate threat notification
- **SOC Analysts** monitoring critical infrastructure
- **Security Engineers** implementing real-time defenses
- **Compliance Teams** with real-time monitoring requirements
- **Executive Protection** teams monitoring VIP accounts
- **Critical System Administrators** protecting high-value assets

### Use Cases

- **Critical Privilege Escalation**: Administrative group modifications
- **Emergency Response Triggers**: Immediate threat response activation
- **High-Value Asset Protection**: Critical system access monitoring
- **Compliance Violations**: Real-time regulatory violation detection
- **VIP Account Monitoring**: Executive account protection
- **Infrastructure Attacks**: Critical system compromise detection
- **Data Breach Indicators**: Immediate data exfiltration alerts
- **Insider Threat Response**: Critical insider activity detection

### Key Characteristics

- **Ultra-Low Latency**: 1-2 minute detection window
- **Simplified Queries**: Optimized for speed over complexity
- **Immediate Alerting**: No suppression or grouping delays
- **Critical Events Focus**: High-impact, low-volume events
- **Resource Intensive**: Higher computational cost

## NRT vs. Scheduled Rules

### Comparison Matrix

| Aspect | NRT Rules | Scheduled Rules |
|--------|-----------|-----------------|
| **Latency** | 1-2 minutes | 5 minutes to hours |
| **Query Complexity** | Simple to moderate | Simple to very complex |
| **Data Volume** | Low to moderate | Low to very high |
| **Cost** | Higher (frequent execution) | Lower (batch processing) |
| **Use Case** | Critical, immediate response | General monitoring, analysis |
| **Suppression** | Not recommended | Commonly used |
| **Grouping** | Minimal | Extensive |

### When to Use NRT

**✅ Use NRT For**:

- Administrative privilege changes
- Critical system access
- Executive account activity
- Regulatory compliance violations
- Emergency response triggers
- High-value data access
- Infrastructure attack indicators

**❌ Don't Use NRT For**:

- High-volume events (login failures, DNS queries)
- Complex multi-table correlations
- Historical trend analysis
- Noisy security events
- Non-critical monitoring

## Template Structure

### Complete Template

```yaml
# Microsoft Sentinel Analytics Rule - Near Real-Time Template

id: "{{GUID}}"
name: "NRT Critical Alert Detection"
description: |
  'Identifies critical security events requiring immediate response using Near Real-Time processing'
severity: "High"
requiredDataConnectors:
  - connectorId: "SecurityEvents"
    dataTypes:
      - "SecurityEvent"
queryFrequency: "PT5M"
queryPeriod: "PT5M"
triggerOperator: "gt"
triggerThreshold: 0
status: "Available"
tactics:
  - "PrivilegeEscalation"
  - "Impact"
techniques:
  - "T1078.003"
tags:
  - "NRT"
  - "Critical"
  - "RealTime"
query: |
  SecurityEvent
  | where EventID in (4728, 4732, 4756)  // Admin group modifications
  | where TimeGenerated >= ago(5m)
  | extend
      GroupName = TargetUserName,
      ModifiedBy = SubjectUserName,
      Action = case(
          EventID == 4728, "User Added to Global Group",
          EventID == 4732, "User Added to Local Group", 
          EventID == 4756, "User Added to Universal Group",
          "Unknown Action"
      )
  | project TimeGenerated, Computer, ModifiedBy, GroupName, Action, EventID
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "ModifiedBy"
  - entityType: "Host"
    fieldMappings:
      - identifier: "HostName"
        columnName: "Computer"
eventGroupingSettings:
  aggregationKind: "SingleAlert"
version: "1.0.0"
kind: "NRT"
```

## NRT-Specific Configuration

### Critical Rule Type Setting

```yaml
kind: "NRT"
```

- **Required Field**: Must be set to `"NRT"` for near real-time processing
- **Processing Engine**: Uses dedicated NRT processing pipeline
- **Performance**: Optimized for speed over complexity

### Timing Configuration

```yaml
queryFrequency: "PT5M"
queryPeriod: "PT5M"
```

#### Key Timing Rules for NRT

**Query Frequency = Query Period**:

- **Requirement**: Both values must be identical for NRT rules
- **Template Values**: Both set to `"PT5M"` (5 minutes)
- **Rationale**: Ensures continuous, non-overlapping data analysis

**Supported Frequencies**:

- `"PT5M"` - Every 5 minutes (recommended)
- `"PT10M"` - Every 10 minutes
- `"PT15M"` - Every 15 minutes

**Performance Considerations**:

- **Lower Frequency**: Better performance, higher resource usage
- **Higher Frequency**: Slightly higher latency, lower resource usage
- **Sweet Spot**: `PT5M` balances performance and latency

### Event Grouping for NRT

```yaml
eventGroupingSettings:
  aggregationKind: "SingleAlert"
```

#### NRT Grouping Principles

**SingleAlert (Recommended)**:

- **Behavior**: Creates one alert per query execution
- **Benefit**: Immediate notification without grouping delays
- **Use Case**: Critical events requiring immediate attention

**AlertPerResult (Alternative)**:

- **Behavior**: Creates one alert per query result row
- **Benefit**: Granular tracking of each event
- **Use Case**: When individual event tracking is required

### Severity and Response

```yaml
severity: "High"
```

- **Template Default**: `"High"` severity
- **Rationale**: NRT rules typically detect critical events
- **Options**: `"High"` or `"Critical"` recommended for NRT

## Query Design for NRT

### Template Query Analysis

```yaml
query: |
  SecurityEvent
  | where EventID in (4728, 4732, 4756)  // Admin group modifications
  | where TimeGenerated >= ago(5m)
  | extend
      GroupName = TargetUserName,
      ModifiedBy = SubjectUserName,
      Action = case(
          EventID == 4728, "User Added to Global Group",
          EventID == 4732, "User Added to Local Group", 
          EventID == 4756, "User Added to Universal Group",
          "Unknown Action"
      )
  | project TimeGenerated, Computer, ModifiedBy, GroupName, Action, EventID
```

### Query Optimization Principles

#### 1. Efficient Filtering

```kql
SecurityEvent
| where EventID in (4728, 4732, 4756)  // Specific Event IDs only
| where TimeGenerated >= ago(5m)        // Time filter early
```

- **Event ID Filtering**: Target specific high-value events
- **Time Filtering**: Match query period exactly
- **Early Filtering**: Apply restrictive filters first

#### 2. Minimal Data Processing

```kql
| extend
    GroupName = TargetUserName,
    ModifiedBy = SubjectUserName,
    Action = case(
        EventID == 4728, "User Added to Global Group",
        EventID == 4732, "User Added to Local Group", 
        EventID == 4756, "User Added to Universal Group",
        "Unknown Action"
    )
```

- **Simple Extensions**: Basic field mapping and categorization
- **Avoid Complex Logic**: No heavy aggregations or joins
- **Clear Classification**: Human-readable event interpretation

#### 3. Focused Output

```kql
| project TimeGenerated, Computer, ModifiedBy, GroupName, Action, EventID
```

- **Essential Fields Only**: Include only necessary information
- **Performance Benefit**: Reduces data transfer and processing
- **Investigation Focus**: Key fields for immediate analysis

### NRT Query Patterns

#### Pattern 1: Critical Event Detection

```kql
// High-privilege account creation
SecurityEvent
| where EventID == 4720  // User account created
| where TimeGenerated >= ago(5m)
| where TargetUserName has_any ("admin", "root", "service")
| extend
    CreatedBy = SubjectUserName,
    NewAccount = TargetUserName,
    AlertType = "Critical Account Creation"
| project TimeGenerated, Computer, CreatedBy, NewAccount, AlertType
```

#### Pattern 2: Critical System Access

```kql
// Emergency system logon detection
SecurityEvent
| where EventID == 4624  // Successful logon
| where TimeGenerated >= ago(5m)
| where Computer has_any ("DC01", "EMERGENCY", "CRITICAL")
| where LogonType in (2, 10)  // Interactive or RemoteInteractive
| extend
    LoginUser = TargetUserName,
    CriticalSystem = Computer,
    AlertType = "Critical System Access"
| project TimeGenerated, CriticalSystem, LoginUser, IpAddress, AlertType
```

#### Pattern 3: Data Protection Violation

```kql
// Critical file access monitoring
SecurityEvent
| where EventID in (4656, 4663)  // Object access
| where TimeGenerated >= ago(5m)
| where ObjectName has_any ("confidential", "secret", "executive")
| where AccessMask has_any ("DELETE", "WRITE_DAC", "WRITE_OWNER")
| extend
    AccessedBy = SubjectUserName,
    CriticalFile = ObjectName,
    AccessType = AccessMask,
    AlertType = "Critical Data Access"
| project TimeGenerated, Computer, AccessedBy, CriticalFile, AccessType, AlertType
```

### Advanced NRT Patterns

#### Multi-Event Correlation (Simplified)

```kql
// Rapid privilege escalation detection
SecurityEvent
| where TimeGenerated >= ago(5m)
| where EventID in (4728, 4732) and TargetUserName has "admin"
| summarize
    GroupsAdded = count(),
    Groups = make_set(TargetUserName),
    FirstEvent = min(TimeGenerated),
    LastEvent = max(TimeGenerated)
  by SubjectUserName, Computer
| where GroupsAdded > 1  // Multiple admin groups
| extend
    EscalationUser = SubjectUserName,
    EscalationSpan = LastEvent - FirstEvent,
    AlertType = "Rapid Privilege Escalation"
```

#### Geographic Anomaly (Real-Time)

```kql
// Impossible travel for critical accounts
SigninLogs
| where TimeGenerated >= ago(5m)
| where UserPrincipalName has_any ("admin", "exec", "ceo")
| where ResultType == 0  // Successful
| extend
    Country = tostring(LocationDetails.countryOrRegion),
    City = tostring(LocationDetails.city),
    VIPUser = UserPrincipalName,
    AlertType = "VIP Geographic Access"
| where Country != "United States"  // Organization's primary location
```

## Entity Mappings for NRT

### Template Configuration

```yaml
entityMappings:
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "ModifiedBy"
  - entityType: "Host"
    fieldMappings:
      - identifier: "HostName"
        columnName: "Computer"
```

### NRT Entity Mapping Strategies

#### Critical System Entities

```yaml
entityMappings:
  - entityType: "Host"
    fieldMappings:
      - identifier: "HostName"
        columnName: "Computer"
      - identifier: "DnsDomain"
        columnName: "Domain"
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "TargetAccount"
      - identifier: "Name"
        columnName: "AccountName"
```

#### Network-Focused Entities

```yaml
entityMappings:
  - entityType: "IP"
    fieldMappings:
      - identifier: "Address"
        columnName: "SourceIP"
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "UserPrincipalName"
  - entityType: "Host"
    fieldMappings:
      - identifier: "HostName"
        columnName: "SourceHost"
```

#### Data-Focused Entities

```yaml
entityMappings:
  - entityType: "File"
    fieldMappings:
      - identifier: "Name"
        columnName: "FileName"
      - identifier: "Directory"
        columnName: "FilePath"
  - entityType: "Account"
    fieldMappings:
      - identifier: "FullName"
        columnName: "AccessedBy"
```

## NRT Incident Configuration

### Simplified Incident Management

```yaml
# NRT rules typically avoid complex incident configuration
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: false  # Disable grouping for immediate response
suppressionDuration: "PT5H"
suppressionEnabled: false  # No suppression for critical events
```

### NRT Incident Principles

**Immediate Incident Creation**:

- **Always Create**: Every NRT alert should create an incident
- **No Grouping**: Avoid grouping delays for critical events
- **No Suppression**: Critical events need immediate attention

**Exception: Limited Grouping**

```yaml
incidentConfiguration:
  createIncident: true
  groupingConfiguration:
    enabled: true
    lookbackDuration: "PT15M"  # Very short window
    matchingMethod: "AllEntities"
    groupByEntities: ["Account", "Host"]
```

## Critical Event Categories

### Administrative Privilege Changes

#### Group Membership Modifications

```yaml
name: "Critical Group Membership Changes"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID in (4728, 4732, 4756, 4733, 4729, 4757)
  | where TargetUserName has_any ("admin", "domain admin", "enterprise admin")
  | extend
      Action = case(
          EventID in (4728, 4732, 4756), "Added to Admin Group",
          EventID in (4729, 4733, 4757), "Removed from Admin Group",
          "Unknown"
      ),
      CriticalGroup = TargetUserName,
      ModifiedBy = SubjectUserName
```

#### Policy and Rights Assignments

```yaml
name: "Critical Rights Assignment"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID in (4704, 4705, 4706, 4707)  // User rights assigned/removed
  | where UserRightList has_any ("SeDebugPrivilege", "SeTakeOwnershipPrivilege", "SeBackupPrivilege")
  | extend
      PrivilegeGranted = UserRightList,
      GrantedTo = TargetUserName,
      GrantedBy = SubjectUserName
```

### Critical System Access

#### Emergency System Logons

```yaml
name: "Emergency System Access"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID == 4624  // Successful logon
  | where Computer has_any ("DC", "EMERGENCY", "CRITICAL", "BACKUP")
  | where LogonType in (2, 3, 10)  // Interactive, Network, RemoteInteractive
  | extend
      CriticalSystem = Computer,
      EmergencyUser = TargetUserName,
      AccessMethod = case(
          LogonType == 2, "Interactive",
          LogonType == 3, "Network",
          LogonType == 10, "Remote Desktop",
          "Other"
      )
```

#### Service Account Abuse

```yaml
name: "Service Account Interactive Logon"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID == 4624  // Successful logon
  | where TargetUserName startswith "svc_" or TargetUserName contains "service"
  | where LogonType in (2, 10)  // Interactive or RDP (unusual for service accounts)
  | extend
      ServiceAccount = TargetUserName,
      UnusualLogonType = LogonType,
      AlertType = "Service Account Interactive Access"
```

### Data Protection Violations

#### Critical File Access

```yaml
name: "Critical Data File Access"
query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID in (4656, 4663)  // Object access
  | where ObjectName has_any ("confidential", "secret", "payroll", "executive")
  | where AccessMask has_any ("DELETE", "WRITE_DAC", "WRITE_OWNER", "WRITE_DATA")
  | extend
      SensitiveFile = ObjectName,
      AccessedBy = SubjectUserName,
      AccessType = AccessMask,
      RiskLevel = case(
          AccessMask has "DELETE", "Critical",
          AccessMask has "WRITE", "High",
          "Medium"
      )
```

#### Database Administrative Access

```yaml
name: "Database Administrative Commands"
query: |
  SecurityEvent
| where TimeGenerated >= ago(5m)
| where EventID == 4688  // Process creation
| where ProcessCommandLine has_any ("sqlcmd", "mysql", "psql") 
| where ProcessCommandLine has_any ("drop", "delete", "truncate", "alter")
| extend
    DatabaseCommand = ProcessCommandLine,
    ExecutedBy = SubjectUserName,
    AlertType = "Critical Database Operation"
```

## Performance Optimization

### Query Performance Best Practices

#### 1. Index-Aware Filtering

```kql
// Efficient: Filter on indexed columns first
SecurityEvent
| where TimeGenerated >= ago(5m)  // Indexed time column
| where EventID == 4624           // Indexed EventID
| where Computer == "CRITICAL-01" // Further filtering
```

#### 2. Minimal Data Processing

```kql
// Efficient: Simple operations only
| extend
    AlertType = "Critical Access",
    User = TargetUserName
| project TimeGenerated, Computer, User, AlertType
```

#### 3. Avoid Heavy Operations

```kql
// Avoid in NRT: Complex aggregations
// | summarize count() by Computer, bin(TimeGenerated, 1m)  // Too complex

// Prefer: Simple filtering and projection
| where Computer has "CRITICAL"
| project TimeGenerated, Computer, User, EventID
```

### Resource Management

#### Monitor Query Performance

```kql
// Check query execution time
SecurityEvent
| where TimeGenerated >= ago(5m)
| where EventID == 4624
| extend QueryStart = now()
// ... query logic ...
| extend QueryDuration = now() - QueryStart
| where QueryDuration > time(30s)  // Flag slow queries
```

#### Data Volume Considerations

- **Target Volume**: <1000 events per 5-minute window
- **Warning Level**: >5000 events per window
- **Critical Level**: >10000 events per window

## Customization Examples

### Executive Protection

```yaml
name: "Executive Account Real-Time Monitoring"
description: |
  Real-time monitoring of executive accounts for any unusual activity
  requiring immediate investigation and response.

requiredDataConnectors:
  - connectorId: "AzureActiveDirectory"
    dataTypes: ["SigninLogs"]
  - connectorId: "SecurityEvents"
    dataTypes: ["SecurityEvent"]

query: |
  let executiveAccounts = dynamic([
      "ceo@company.com",
      "cfo@company.com", 
      "cto@company.com"
  ]);
  
  union SigninLogs, SecurityEvent
  | where TimeGenerated >= ago(5m)
  | extend UserAccount = case(
      Type == "SigninLogs", UserPrincipalName,
      Type == "SecurityEvent", TargetUserName,
      ""
  )
  | where UserAccount in (executiveAccounts)
  | extend
      ActivityType = case(
          Type == "SigninLogs" and ResultType != 0, "Failed Sign-in",
          Type == "SigninLogs" and ResultType == 0, "Successful Sign-in",
          Type == "SecurityEvent" and EventID == 4624, "System Logon",
          "Other Activity"
      ),
      RiskLevel = "Critical",
      ExecutiveUser = UserAccount
```

### Infrastructure Protection

```yaml
name: "Critical Infrastructure Access Monitoring"
description: |
  Real-time detection of access to critical infrastructure systems
  requiring immediate security response.

query: |
  let criticalSystems = dynamic([
      "DC01", "DC02", "BACKUP-01", "PKI-01", "ADFS-01"
  ]);
  
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where Computer in (criticalSystems)
  | where EventID in (4624, 4625, 4648)  // Logon events
  | extend
      CriticalSystem = Computer,
      AccessUser = TargetUserName,
      AccessResult = case(
          EventID == 4624, "Successful Access",
          EventID == 4625, "Failed Access",
          EventID == 4648, "Explicit Credential Use",
          "Unknown"
      ),
      ThreatLevel = case(
          EventID == 4625, "Medium",  // Failed access
          LogonType in (2, 10), "High",  // Interactive access
          "Critical"  // Other successful access
      )
```

### Compliance Monitoring

```yaml
name: "Real-Time Compliance Violation Detection"
description: |
  Immediate detection of activities that violate regulatory
  compliance requirements (SOX, HIPAA, PCI, etc.).

query: |
  SecurityEvent
  | where TimeGenerated >= ago(5m)
  | where EventID in (4656, 4663, 4688)  // Object access and process creation
  | where ObjectName has_any ("finance", "medical", "cardholder", "pii")
      or ProcessCommandLine has_any ("export", "backup", "copy")
  | where SubjectUserName !has "service"  // Exclude service accounts
  | extend
      ComplianceRisk = case(
          ObjectName has "cardholder", "PCI Violation Risk",
          ObjectName has "medical", "HIPAA Violation Risk",
          ObjectName has "finance", "SOX Violation Risk",
          "Data Protection Risk"
      ),
      AccessedBy = SubjectUserName,
      SensitiveResource = ObjectName
```

## Best Practices

### Implementation Strategy

1. **Start Small**: Begin with highest-priority events only
2. **Test Thoroughly**: Validate query performance in test environment
3. **Monitor Resource Usage**: Watch for performance impact
4. **Gradual Expansion**: Add more NRT rules incrementally
5. **Regular Review**: Assess effectiveness and adjust as needed

### Query Development

1. **Keep It Simple**: Avoid complex logic and aggregations
2. **Filter Early**: Apply restrictive filters first
3. **Minimize Data**: Project only essential fields
4. **Test Performance**: Validate execution time regularly
5. **Document Logic**: Comment critical filtering decisions

### Incident Response Integration

1. **Clear Escalation**: Define immediate response procedures
2. **Automation Ready**: Design for SOAR integration
3. **Context Rich**: Include essential investigation details
4. **Action Oriented**: Enable quick decision making
5. **Feedback Loop**: Collect analyst feedback for improvement

### Cost Management

1. **Strategic Deployment**: Use only for critical events
2. **Performance Monitoring**: Track resource consumption
3. **Regular Optimization**: Tune queries for efficiency
4. **Alternative Approaches**: Consider scheduled rules for less critical events
5. **ROI Assessment**: Evaluate value versus cost regularly

## Troubleshooting

### Common Issues

**High Resource Consumption**:

- **Symptom**: Increased workspace costs, slow performance
- **Solutions**:
  - Reduce query complexity
  - Add more restrictive filters
  - Consider increasing frequency to reduce execution rate
  - Review data volume being processed

**Alert Fatigue**:

- **Symptom**: Too many NRT alerts overwhelming analysts
- **Solutions**:
  - Increase trigger thresholds
  - Add business hour filtering
  - Implement allowlists for known good activity
  - Consider moving less critical detection to scheduled rules

**Query Timeouts**:

- **Symptom**: NRT rule execution failures
- **Solutions**:
  - Simplify query logic
  - Reduce lookback period
  - Optimize filtering conditions
  - Check data source performance

**False Positives**:

- **Symptom**: NRT alerts for legitimate activity
- **Solutions**:
  - Add context-aware filtering
  - Implement time-based exclusions
  - Create service account allowlists
  - Refine event selection criteria

### Validation Errors

**Invalid NRT Configuration**:

```text
❌ queryFrequency must equal queryPeriod for NRT rules
✅ Fix: Set both to same value (e.g., "PT5M")
```

**Unsupported Features**:

```text
❌ Suppression not recommended for NRT rules
✅ Fix: Set suppressionEnabled: false
```

**Performance Warnings**:

```text
⚠️ Query execution time exceeds NRT recommendations
✅ Optimize: Simplify query logic and add filters
```

## Related Resources

- **[Advanced Rule Template](AdvancedRuleTemplate.md)**: For complex scheduled detection
- **[Standard Rule Template](StandardRuleTemplate.md)**: For general-purpose detection
- **[Behavior Analytics Template](BehaviorAnalyticsTemplate.md)**: For ML-based detection

## Additional Resources

- [Near Real-Time Analytics Rules Documentation](https://docs.microsoft.com/azure/sentinel/near-real-time-rules)
- [Sentinel Query Performance Optimization](https://docs.microsoft.com/azure/sentinel/query-optimization)
- [Incident Response Automation](https://docs.microsoft.com/azure/sentinel/tutorial-respond-threats-playbook)
- [Cost Management for Sentinel](https://docs.microsoft.com/azure/sentinel/billing)

---

*NRT rules provide critical real-time detection capabilities. Use judiciously for highest-priority events to balance security value with operational cost.*
