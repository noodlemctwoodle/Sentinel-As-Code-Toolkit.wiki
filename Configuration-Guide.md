![Beta](https://img.shields.io/badge/status-beta-orange) ![Version](https://img.shields.io/badge/version-0.0.7-blue)

This guide covers all available configuration options for **SentinelCodeGuard**, allowing you to customise the extension's behaviour to match your development workflow and organisational requirements.

---

## 📖 Quick Navigation

- **[Accessing Settings](#-accessing-settings)** - How to configure the extension
- **[Validation Settings](#-validation-settings)** - Control rule validation behaviour
- **[Formatting & Field Ordering](#️-formatting--field-ordering)** - Customise formatting options
- **[IntelliSense & MITRE Integration](#-intellisense--mitre-integration)** - Configure auto-completion and MITRE validation
- **[ARM Conversion Settings](#-arm-conversion-settings)** - Customise ARM to YAML conversion
- **[Connector Validation](#-connector-validation)** - Configure data connector validation
- **[Recommended Configurations](#-recommended-configurations)** - Pre-configured setups for different scenarios
- **[Troubleshooting](#-troubleshooting)** - Common configuration issues

---

## 🔧 Accessing Settings

### Via VS Code Settings UI
1. Open **File** → **Preferences** → **Settings** (or `Ctrl+,` / `Cmd+,`)
2. Search for **"SentinelCodeGuard"** or **"sentinelRules"**
3. Modify settings using the visual interface

### Via Settings JSON
1. Open **Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Run **"Preferences: Open Settings (JSON)"**
3. Add configuration options to your `settings.json`

### Workspace vs User Settings
- **User Settings**: Apply globally to all VS Code instances
- **Workspace Settings**: Apply only to the current workspace (recommended for teams)

---

## ✅ Validation Settings

Control how and when SentinelCodeGuard validates your Sentinel rules.

### Core Validation Options

```json
{
  "sentinelRules.validation.enabled": true,
  "sentinelRules.validation.onSave": true,
  "sentinelRules.validation.onType": false
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `validation.enabled` | `true` | Master switch for all validation features |
| `validation.onSave` | `true` | Automatically validate when files are saved |
| `validation.onType` | `false` | Validate whilst typing (may impact performance) |

### 💡 Validation Best Practices

- **Keep `onSave` enabled** for consistent validation without performance impact
- **Disable `onType`** unless you have a powerful machine or work with small files
- **Team environments**: Set `enabled: true` in workspace settings to ensure consistency

---

## 🛠️ Formatting & Field Ordering

Configure how SentinelCodeGuard formats and organises your Sentinel rules.

### Formatting Configuration

```json
{
  "sentinelRules.formatting.enabled": true,
  "sentinelRules.fieldOrdering.enforceOrder": true,
  "sentinelRules.fieldOrdering.showOrderHints": true
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `formatting.enabled` | `true` | Enable automatic formatting features |
| `fieldOrdering.enforceOrder` | `true` | Reorder fields according to Sentinel best practices |
| `fieldOrdering.showOrderHints` | `true` | Show diagnostic hints for incorrect field ordering |

### Field Order Standards

SentinelCodeGuard follows Microsoft's recommended field order:
1. **Metadata fields** (`displayName`, `description`, `severity`)
2. **Query configuration** (`queryFrequency`, `queryPeriod`, `triggerOperator`)
3. **Detection logic** (`query`, `entityMappings`)
4. **Classification** (`tactics`, `techniques`, `customDetails`)

---

## 🧠 IntelliSense & MITRE Integration

Configure auto-completion and MITRE ATT&CK framework integration.

### IntelliSense Settings

```json
{
  "sentinelRules.intellisense.enabled": true,
  "sentinelRules.mitre.version": "v16"
}
```

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| `intellisense.enabled` | `true` | `true/false` | Enable smart auto-completion for Sentinel fields |
| `mitre.version` | `"v16"` | `"v16", "v15", "v14"` | MITRE ATT&CK framework version for validation |

### MITRE Validation Settings

```json
{
  "sentinelRules.mitre.allowUnknownTactics": true,
  "sentinelRules.mitre.allowUnknownTechniques": true,
  "sentinelRules.mitre.strictValidation": false
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `allowUnknownTactics` | `true` | Show info message for unrecognised tactics (not errors) |
| `allowUnknownTechniques` | `true` | Show info message for unrecognised techniques (not errors) |
| `strictValidation` | `false` | Treat unknown MITRE items as errors instead of info messages |

### 🎯 MITRE Best Practices

- **Use v16** for the latest MITRE ATT&CK data
- **Keep `strictValidation: false`** to allow custom or newer techniques
- **Enable both `allowUnknown` options** for flexibility with emerging threats

---

## 🔄 ARM Conversion Settings

Customise how ARM templates are converted to YAML format.

### Core Conversion Options

```json
{
  "sentinelRules.conversion.enabled": true,
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.autoFormatAfterConversion": true
}
```

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| `conversion.enabled` | `true` | `true/false` | Enable ARM to YAML conversion functionality |
| `defaultNamingStrategy` | `"displayName"` | `"original", "displayName", "ruleId"` | How to name converted YAML files |
| `autoFormatAfterConversion` | `true` | `true/false` | Apply SentinelCodeGuard formatting to converted files |

### File Naming Strategies

| Strategy | Example Output | Best For |
|----------|----------------|-----------|
| **`original`** | `SecurityRules.yaml` | Simple conversions, maintaining source names |
| **`displayName`** | `suspicious_login_activity.yaml` | Organised repositories with descriptive names |
| **`ruleId`** | `a4b12c34-d567-89ef-0123-456789abcdef.yaml` | Ensuring unique filenames, automated processing |

### Advanced Conversion Settings

```json
{
  "sentinelRules.conversion.outputDirectory": "",
  "sentinelRules.conversion.preserveQueryFormatting": true,
  "sentinelRules.conversion.includeOptionalFields": true,
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.showConversionSummary": true
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `outputDirectory` | `""` | Custom output location (empty = same directory as source) |
| `preserveQueryFormatting` | `true` | Maintain original KQL query formatting |
| `includeOptionalFields` | `true` | Include fields with default values in output |
| `validateMitreOnConversion` | `true` | Validate and correct MITRE data during conversion |
| `showConversionSummary` | `true` | Display results dialogue after conversion |

### Entity Mapping & Version Settings

```json
{
  "sentinelRules.conversion.validateEntityMappings": true,
  "sentinelRules.conversion.defaultVersion": "1.0.0",
  "sentinelRules.conversion.defaultStatus": "Available"
}
```

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| `validateEntityMappings` | `true` | `true/false` | Validate entity types and identifiers |
| `defaultVersion` | `"1.0.0"` | Any semantic version | Version for rules missing `templateVersion` |
| `defaultStatus` | `"Available"` | `"Available", "Disabled"` | Status when ARM template shows `enabled: true` |

---

## 🔌 Connector Validation

Configure how SentinelCodeGuard validates data connector references in your rules.

### Connector Validation Modes

```json
{
  "sentinelRules.connectors.validationMode": "permissive",
  "sentinelRules.connectors.customConnectors": []
}
```

| Mode | Description | Best For |
|------|-------------|-----------|
| **`strict`** | Only allow known connectors from extension database | High-security environments, standardised deployments |
| **`workspace`** | Allow connectors from workspace `.sentinel-connectors.json` | Team projects with custom connectors |
| **`permissive`** | Allow any valid connector ID format | Flexible development, emerging connector support |

### Custom Connector Configuration

Add custom connector IDs that should be recognised as valid:

```json
{
  "sentinelRules.connectors.customConnectors": [
    "MyCustomConnector",
    "OrganisationSpecificConnector",
    "ThirdPartySecurityTool"
  ]
}
```

### Workspace Connector File

Create `.sentinel-connectors.json` in your workspace root for team-shared connectors:

```json
{
  "connectors": [
    {
      "id": "CustomSIEMConnector",
      "displayName": "Custom SIEM Integration",
      "description": "Organisation-specific SIEM connector"
    }
  ]
}
```

---

## 📋 Recommended Configurations

### 🏢 Enterprise/Team Environment

```json
{
  "sentinelRules.validation.enabled": true,
  "sentinelRules.validation.onSave": true,
  "sentinelRules.validation.onType": false,
  "sentinelRules.formatting.enabled": true,
  "sentinelRules.fieldOrdering.enforceOrder": true,
  "sentinelRules.fieldOrdering.showOrderHints": true,
  "sentinelRules.intellisense.enabled": true,
  "sentinelRules.mitre.version": "v16",
  "sentinelRules.mitre.strictValidation": false,
  "sentinelRules.connectors.validationMode": "workspace",
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.autoFormatAfterConversion": true,
  "sentinelRules.conversion.showConversionSummary": true
}
```

### 🚀 High-Performance Development

```json
{
  "sentinelRules.validation.onType": false,
  "sentinelRules.validation.onSave": true,
  "sentinelRules.conversion.showConversionSummary": false,
  "sentinelRules.fieldOrdering.showOrderHints": false,
  "sentinelRules.intellisense.enabled": true
}
```

### 🔒 Strict Compliance Environment

```json
{
  "sentinelRules.mitre.strictValidation": true,
  "sentinelRules.mitre.allowUnknownTactics": false,
  "sentinelRules.mitre.allowUnknownTechniques": false,
  "sentinelRules.connectors.validationMode": "strict",
  "sentinelRules.fieldOrdering.enforceOrder": true,
  "sentinelRules.conversion.validateMitreOnConversion": true,
  "sentinelRules.conversion.validateEntityMappings": true
}
```

### 🛠️ Flexible Development

```json
{
  "sentinelRules.mitre.allowUnknownTactics": true,
  "sentinelRules.mitre.allowUnknownTechniques": true,
  "sentinelRules.connectors.validationMode": "permissive",
  "sentinelRules.conversion.includeOptionalFields": false,
  "sentinelRules.fieldOrdering.showOrderHints": true
}
```

---

## 🔧 Troubleshooting

### Common Configuration Issues

#### Extension Not Detecting YAML Files
**Problem**: Extension features not available for YAML files
**Solution**:
```json
{
  "sentinelRules.validation.enabled": true
}
```
Ensure the extension is activated by opening any YAML file.

#### Poor Performance with Large Files
**Problem**: VS Code becomes slow when editing large rule files
**Solution**:
```json
{
  "sentinelRules.validation.onType": false,
  "sentinelRules.fieldOrdering.showOrderHints": false
}
```

#### ARM Conversion Not Available
**Problem**: "Decompile ARM to YAML" option missing from context menu
**Solution**:
```json
{
  "sentinelRules.conversion.enabled": true
}
```

#### MITRE Validation Too Strict
**Problem**: Valid techniques showing as errors
**Solution**:
```json
{
  "sentinelRules.mitre.strictValidation": false,
  "sentinelRules.mitre.allowUnknownTechniques": true
}
```

#### Custom Connectors Not Recognised
**Problem**: Organisation-specific connectors flagged as invalid
**Solution**:
```json
{
  "sentinelRules.connectors.validationMode": "permissive",
  "sentinelRules.connectors.customConnectors": ["YourCustomConnector"]
}
```

### Configuration Reset

To reset all settings to defaults:
1. Open **Settings UI** (`Ctrl+,` / `Cmd+,`)
2. Search for **"sentinelRules"**
3. Click **"Reset Setting"** for each modified option

Or reset via settings JSON by removing all `sentinelRules.*` entries.

### Workspace vs User Settings Priority

Settings are applied in this order (later overrides earlier):
1. **Default extension settings**
2. **User settings** (`settings.json` in user profile)
3. **Workspace settings** (`.vscode/settings.json` in project)

---

## 📚 Additional Resources

- **[SentinelCodeGuard Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)** - Complete documentation
- **[VS Code Settings Guide](https://code.visualstudio.com/docs/getstarted/settings)** - Understanding VS Code configuration
- **[MITRE ATT&CK Framework](https://attack.mitre.org/)** - Reference for tactics and techniques
- **[Microsoft Sentinel Docs](https://docs.microsoft.com/azure/sentinel/)** - Official Sentinel documentation

---

## 🤝 Support

If you encounter configuration issues:

1. **Check this guide** for common solutions
2. **Review VS Code settings** for syntax errors
3. **Create an issue** on [GitHub](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues) with:
   - Your configuration settings
   - Steps to reproduce the issue
   - Expected vs actual behaviour

---

**SentinelCodeGuard Configuration Guide** - Customise your Sentinel rule development experience