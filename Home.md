![Beta](https://img.shields.io/badge/status-beta-orange) ![Version](https://img.shields.io/badge/version-0.0.7-blue) ![License](https://img.shields.io/badge/license-MIT-green)

**Development toolkit for Microsoft Sentinel Analytics Rules**

*Guard your Sentinel rules with precision*

---

## 📖 Documentation

**Complete documentation is available in our [Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)**

- **[Getting Started Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)** - Complete feature overview and quick start
- **[Rule Templates](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates)** - Professional templates with best practices
- **[ARM to YAML Conversion](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Decompile-ARM-to-YAML)** - Comprehensive migration guide
- **[Configuration](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide)** - Detailed setup and customization
- **[GUID Management](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/GUID-Management)** - Why GUID Management Matters
- **[Bulk Validation](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Bulk-Maintenance-&-Validation)** - Validate and report on your current rule dataset

---

## Beta Notice

**SentinelCodeGuard is currently in beta (v0.0.7).** We're actively developing and improving the extension. Please report any issues or feedback via [GitHub Issues](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues).

---

## About

Created by **TobyG** - Visit [sentinel.blog](https://sentinel.blog) for more Microsoft Sentinel resources, tutorials, and insights.

---

## ✨ Key Features

### 🎯 Intelligent Rule Development

- **Content-based detection** - Automatically identifies Sentinel rules by analyzing YAML content
- **Real-time validation** with instant feedback and error correction
- **Professional templates** for all rule types (Standard, Advanced, NRT, Behavior Analytics)
- **MITRE ATT&CK v16 validation** with auto-correction and hover information
- **Smart IntelliSense** for all Sentinel fields and values

### 🔄 ARM Template Migration

- **Single and bulk conversion** from ARM templates to YAML
- **Multiple naming strategies** for organised file management
- **Comprehensive field mapping** with validation
- **Configurable conversion options** for enterprise needs
- **Progress tracking** and detailed conversion summaries

### 🛠️ Development Tools

- **Professional formatting** with field reordering and duration auto-correction
- **Live validation** in the Problems panel with rule-type-specific checks
- **Rule snippets** and auto-completion
- **Entity mapping helpers** for all entity types
- **MITRE ATT&CK hover provider** with detailed technique and tactic information
- **Workspace integration** for team collaboration

---

## 🚀 Quick Start

### Installation

1. **From VS Code Marketplace**: Search for "SentinelCodeGuard" in Extensions
2. **Manual Installation**: Download `.vsix` from [GitHub Releases](https://github.com/noodlemctwoodle/SentinelCodeGuard/releases)

### Create Your First Rule

1. **Open Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. **Run**: `Sentinel: Generate Standard Rule Template`
3. **Edit the template** with real-time validation feedback
4. **Format automatically** with `Shift+Alt+F`

### Convert ARM Templates

1. **Right-click** any `.json` file containing ARM templates
2. **Select**: "Decompile ARM to YAML"
3. **Choose naming strategy** and output location
4. **Review conversion summary** with any warnings

---

## 📋 Available Templates

| Template | Use Case | Documentation |
|----------|----------|---------------|
| **Standard** | General detection rules | [Standard Rule Template](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates#standard-template) |
| **Advanced** | Complex multi-stage detection | [Advanced Rule Template](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates#advanced-template) |
| **NRT** | Near real-time alerts | [NRT Template](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates#near-real-time-template) |
| **Behavior Analytics** | ML-based anomaly detection | [Behavior Analytics Template](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates#anomaly-detection-template) |

---

## ⚡ Example Usage

### Content-Based Detection

**No special naming required!** Works with any YAML file containing Sentinel rule fields:

```text
detection-rules/
├── login-anomalies.yaml        # ✅ Auto-detected
├── data-exfiltration.yml       # ✅ Auto-detected  
├── rules/
│   ├── privilege-escalation.yaml  # ✅ Auto-detected
│   └── malware-detection.yaml     # ✅ Auto-detected
```

### Bulk ARM Conversion

Convert multiple rules from a single ARM template:

**Input**: `SecurityRules.json` (5 rules) → **Output**: 5 separate YAML files

- `suspicious_login_activity.yaml`
- `data_exfiltration_alert.yaml`
- `privilege_escalation.yaml`
- etc.

---

## 🎛️ Configuration

### Basic Settings

```json
{
  "sentinelRules.validation.enabled": true,
  "sentinelRules.formatting.enabled": true,
  "sentinelRules.conversion.defaultNamingStrategy": "displayName"
}
```

### Advanced Configuration

For comprehensive configuration options, see: **[Configuration Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide#advanced-conversion-settings)**

---

## 🔧 Commands

| Command | Description |
|---------|-------------|
| `Sentinel Rules: Generate Rule Template` | Interactive template creation workflow with multiple template types |
| `Sentinel Rules: Generate New Rule ID` | Generate new GUID for current rule |
| `Sentinel Rules: Generate New IDs for All Rules` | Bulk GUID regeneration for workspace |
| `Sentinel Rules: Fix Field Order` | Reorder fields according to best practices |
| `Sentinel Rules: Format Sentinel Rule` | Format and optimise rule structure |
| `Sentinel Rules: Bulk Maintenance & Validation` | Workspace-wide validation and maintenance |
| `Sentinel Rules: Decompile ARM to YAML` | Convert ARM templates to YAML |

---

## 🆘 Support & Troubleshooting

### Documentation

- **[Complete Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)** - Comprehensive guides and examples
- **[Troubleshooting](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide#-troubleshooting)** - Common issues and solutions
- **[Configuration Help](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide)** - Setup and settings guidance

### Community

- **[GitHub Issues](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues)** - Bug reports and feature requests
- **[sentinel.blog](https://sentinel.blog)** - Additional resources and tutorials

---

## 📈 Recent Updates

### v0.0.7 (2025-07-01)

#### 🎯 Enhanced MITRE ATT&CK Integration
- **Full MITRE ATT&CK v16 dataset** integrated as single source of truth
- **Rich hover provider** for techniques and tactics with detailed information
- **Context-aware hovers** that only trigger on actual MITRE fields
- **Comprehensive technique/tactic validation** with auto-correction

#### 🔧 Improved Formatting & Validation
- **Rule-type-specific validation** for Scheduled vs NRT rules
- **Enhanced duration handling** including `lookbackDuration` field support
- **Better field ordering** with `lookbackDuration` positioned correctly
- **Improved error handling** and YAML repair functionality

#### 🔄 ARM Conversion Enhancements
- **Renamed context menu** to "Decompile ARM to YAML" for clarity
- **Lowercase filename generation** for consistency
- **Improved command registration** and context menu integration
- **Better error handling** during conversion process

#### 🛠️ Developer Experience
- **Cleaner validation logic** with unused imports removed
- **Refactored required fields** logic for maintainability
- **Enhanced support** with proper definitions
- **Improved organisation** and documentation

### v0.0.6 (2025-06-25)

- **Enhanced ARM Conversion** with improved field mapping
- **Comprehensive Wiki Documentation** with detailed guides
- **Expanded Templates** including Behavior Analytics and NRT
- **Performance Optimisations** and cleaner packaging
- **Better Validation** with enhanced MITRE ATT&CK support

[View Full Changelog](https://github.com/noodlemctwoodle/SentinelCodeGuard/blob/main/CHANGELOG.md)

---

## 🤝 Contributing

We welcome contributions! See our [Contributing Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/blob/main/CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

MIT License - see [LICENSE](https://github.com/noodlemctwoodle/SentinelCodeGuard/blob/main/LICENSE.txt) for details.

---

## 🔗 Resources

- **[Wiki Documentation](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)** - Complete feature guides
- **[Microsoft Sentinel Docs](https://docs.microsoft.com/azure/sentinel/)** - Official documentation
- **[MITRE ATT&CK](https://attack.mitre.org/)** - Framework reference
- **[KQL Reference](https://docs.microsoft.com/azure/data-explorer/kusto/query/)** - Query language docs
- **[sentinel.blog](https://sentinel.blog)** - Additional tutorials and insights

---

**SentinelCodeGuard** - Professional development toolkit for Microsoft Sentinel Analytics Rules