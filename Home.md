# Welcome to SentinelCodeGuard Wiki

![Beta](https://img.shields.io/badge/status-beta-orange) ![Version](https://img.shields.io/badge/version-0.0.6-blue) ![VS Code Extension](https://img.shields.io/badge/VS%20Code-Extension-blue)

**SentinelCodeGuard** is a comprehensive VS Code extension designed to streamline Microsoft Sentinel analytics rule development, validation, and management. This wiki provides detailed documentation for all features and capabilities.

## 🎯 Quick Start

- **Installation**: Install from VS Code Extensions Marketplace
- **Getting Started**: Create your first rule using `Ctrl+Shift+P` → "Sentinel Rules: Create Rule Template"
- **Need Help?**: Check the [troubleshooting sections](#troubleshooting) in each feature guide

---

## 📚 Documentation Sections

### 🔧 Rule Templates

Create analytics rules using professionally designed templates with built-in validation and best practices.

| Template | Description | Use Cases |
|----------|-------------|-----------|
| **[Standard Rule Template](RuleTemplates/StandardRuleTemplate)** | General-purpose scheduled analytics rules | Most common detection scenarios, threat hunting, compliance monitoring |
| **[Advanced Rule Template](RuleTemplates/AdvancedRuleTemplate)** | Complex rules with advanced features | Multi-stage attacks, correlation rules, advanced threat detection |
| **[Near Real-Time (NRT) Template](RuleTemplates/NearReal-Time(NRT)Template)** | Low-latency detection rules | Critical security events, immediate response scenarios |
| **[Behavior Analytics Template](RuleTemplates/BehaviorAnalyticsTemplate)** | User and entity behavior analytics | Insider threats, anomaly detection, baseline deviations |

### 🔄 ARM Template to YAML Conversion

Convert existing ARM templates to modern YAML format with comprehensive configuration options.

| Feature | Description | Benefits |
|---------|-------------|----------|
| **[Conversion Overview](ARMTemplatetoYAMLConversion/Conversion%20Overview)** | Understanding the conversion process | Learn how ARM templates are transformed to YAML |
| **[Configuration Options](ARMTemplatetoYAMLConversion/Configuration%20Options)** | Comprehensive configuration guide | Customize conversion behavior for your needs |
| **[Field Mapping](ARMTemplatetoYAMLConversion/Field%20Mapping)** | ARM to YAML field transformation | Understand how data is mapped between formats |
| **[Naming Strategies](ARMTemplatetoYAMLConversion/Naming%20Strategies)** | File naming conventions | Organize converted files consistently |
| **[Bulk Conversion Process](ARMTemplatetoYAMLConversion/Bulk%20Conversion%20Process)** | Processing multiple files | Efficiently convert entire rule libraries |

---

## 🚀 Core Features

### ✅ Validation & Quality Assurance

- **MITRE ATT&CK Framework Validation**: Automatic validation against MITRE ATT&CK v16
- **Schema Validation**: Comprehensive YAML schema validation
- **Data Connector Validation**: Verify required data connectors
- **Entity Mapping Validation**: Ensure correct entity type and identifier usage
- **KQL Query Validation**: Basic syntax and structure checking

### 🎨 Formatting & Code Quality

- **Intelligent Formatting**: Automatic YAML structure optimization
- **Field Ordering**: Consistent field arrangement following best practices
- **Syntax Highlighting**: Full YAML syntax highlighting for Sentinel rules
- **Code Completion**: IntelliSense support for Sentinel-specific fields

### 🔧 Development Tools

- **Template Engine**: Quick rule creation from professional templates
- **Snippet Library**: Pre-built code snippets for common patterns
- **Live Validation**: Real-time feedback as you type
- **Error Reporting**: Detailed validation messages with fix suggestions

---

## 📖 Feature Documentation

### Rule Templates

Each template includes:

- **Complete field structure** with descriptions
- **Best practice examples** and use cases
- **Customization guides** for specific scenarios
- **Troubleshooting sections** for common issues
- **Related resources** and cross-references

### ARM Conversion

Comprehensive conversion capabilities:

- **Multiple naming strategies** for organized file management
- **Configurable validation** with MITRE and entity checking
- **Flexible output options** with custom directory support
- **Batch processing** for large-scale migrations
- **Detailed field mapping** with customization options

---

## 🛠️ Configuration

### Global Settings

Configure SentinelCodeGuard through VS Code settings:

```json
{
  "sentinelRules.validation.enableMitreValidation": true,
  "sentinelRules.formatting.autoFormat": true,
  "sentinelRules.conversion.defaultNamingStrategy": "displayName",
  "sentinelRules.conversion.validateOnConversion": true
}
```

### Workspace Settings

Project-specific configurations in `.vscode/settings.json`:

```json
{
  "sentinelRules.conversion.outputDirectory": "./converted-rules",
  "sentinelRules.dataConnectors.customPath": "./data/custom-connectors.json"
}
```

---

## 🎯 Use Cases & Scenarios

### 🏢 Enterprise Environments

- **Large-scale rule management** with consistent templates
- **ARM template migration** to modern YAML format
- **Team collaboration** with standardized rule structures
- **Compliance reporting** with validated MITRE mappings

### 🔬 Security Research

- **Rapid rule prototyping** with intelligent templates
- **Behavior analytics development** with specialized templates
- **Threat hunting rules** with advanced validation
- **Custom detection logic** with flexible formatting

### 🚨 Incident Response

- **Near real-time rules** for critical scenarios
- **Quick rule deployment** from proven templates
- **Validated rule quality** to prevent false positives
- **Consistent rule structure** for operational efficiency

---

## 🆘 Getting Help

### Troubleshooting

Each wiki page includes comprehensive troubleshooting sections:

- **Common Issues**: Frequently encountered problems and solutions
- **Configuration Problems**: Settings and setup troubleshooting
- **Validation Errors**: Understanding and fixing validation messages
- **Performance Tips**: Optimizing for large-scale operations

### Best Practices

- **Rule Development**: Professional rule creation guidelines
- **Team Collaboration**: Shared settings and standards
- **Version Control**: Managing rules in source control
- **Performance**: Optimizing validation and conversion

### Community Resources

- **GitHub Issues**: Report bugs and request features
- **Discussions**: Community support and knowledge sharing
- **Examples**: Real-world rule examples and patterns
- **Updates**: Latest features and improvements

---

## 📈 Version History & Updates

### Current Version: 0.0.6 (2025-06-25)

- **Enhanced ARM Conversion**: Improved field mapping and validation
- **Expanded Templates**: New behavior analytics and NRT templates
- **Comprehensive Wiki Documentation**: Complete documentation overhaul
- **Improved Validation**: Enhanced MITRE ATT&CK and entity validation
- **Performance Optimizations**: Faster processing for large files

### Complete Version History

For detailed version history, feature additions, bug fixes, and migration notes, see:

**[📋 CHANGELOG.md](https://github.com/noodlemctwoodle/SentinelCodeGuard/blob/main/CHANGELOG.md)** - Complete version history with detailed release notes

#### Quick Version Overview

| Version | Release Date | Key Features |
|---------|--------------|--------------|
| **0.0.6** | 2025-06-25 | Wiki documentation, enhanced conversion, expanded templates |
| **0.0.5** | 2025-06-24 | ARM to YAML conversion, bulk processing, naming strategies |
| **0.0.4** | 2025-06-24 | Content-based detection, repository migration, debugging |
| **0.0.3** | 2025-06-23 | Dynamic validation, import fixes, packaging improvements |
| **0.0.2** | 2025-01-22 | MITRE v16, configurable validation, professional formatting |
| **0.0.1** | 2025-01-21 | Initial release, basic validation, templates, VS Code integration |

---

## 🚀 Quick Navigation

### For New Users

1. Start with [Standard Rule Template](RuleTemplates/StandardRuleTemplate) for basic rule creation
2. Learn about [Conversion Overview](ARMTemplatetoYAMLConversion/Conversion%20Overview) for ARM migration
3. Explore [Configuration Options](ARMTemplatetoYAMLConversion/Configuration%20Options) for customization

### For Existing Users

1. Check [Advanced Rule Template](RuleTemplates/AdvancedRuleTemplate) for complex scenarios
2. Use [Bulk Conversion Process](ARMTemplatetoYAMLConversion/Bulk%20Conversion%20Process) for large migrations
3. Review [Field Mapping](ARMTemplatetoYAMLConversion/Field%20Mapping) for custom mappings

### For Teams

1. Set up [Configuration Options](ARMTemplatetoYAMLConversion/Configuration%20Options) for shared settings
2. Establish [Naming Strategies](ARMTemplatetoYAMLConversion/Naming%20Strategies) for consistency
3. Use [Behavior Analytics Template](RuleTemplates/BehaviorAnalyticsTemplate) for advanced detection

---

## 📋 Complete Wiki Contents

### Rule Templates

- [Standard Rule Template](RuleTemplates/StandardRuleTemplate) - General-purpose scheduled rules
- [Advanced Rule Template](RuleTemplates/AdvancedRuleTemplate) - Complex detection scenarios
- [Near Real-Time (NRT) Template](RuleTemplates/NearReal-Time(NRT)Template) - Low-latency detection
- [Behavior Analytics Template](RuleTemplates/BehaviorAnalyticsTemplate) - UEBA and anomaly detection

### ARM Template to YAML Conversion

- [Conversion Overview](ARMTemplatetoYAMLConversion/Conversion%20Overview) - Process understanding
- [Configuration Options](ARMTemplatetoYAMLConversion/Configuration%20Options) - Comprehensive settings
- [Field Mapping](ARMTemplatetoYAMLConversion/Field%20Mapping) - Data transformation
- [Naming Strategies](ARMTemplatetoYAMLConversion/Naming%20Strategies) - File organization
- [Bulk Conversion Process](ARMTemplatetoYAMLConversion/Bulk%20Conversion%20Process) - Large-scale migration

### Project Information

- **[📋 CHANGELOG.md](https://github.com/noodlemctwoodle/SentinelCodeGuard/blob/main/CHANGELOG.md)** - Complete version history and release notes
- **[🐛 GitHub Issues](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues)** - Bug reports and feature requests
- **[💬 Discussions](https://github.com/noodlemctwoodle/SentinelCodeGuard/discussions)** - Community support and feedback

---

*SentinelCodeGuard Wiki - Comprehensive documentation for professional Sentinel rule development*

**Extension Info**: SentinelCodeGuard v0.0.6 | [GitHub Repository](https://github.com/noodlemctwoodle/SentinelCodeGuard) | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=your-publisher.sentinelcodeguard)
