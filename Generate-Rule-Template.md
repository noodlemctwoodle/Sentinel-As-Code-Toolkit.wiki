## Overview

The "Generate Rule Template" feature provides a unified, interactive interface for creating professional Microsoft Sentinel Analytics Rule templates. This streamlined command consolidates all template types into a single, user-friendly workflow available from both the command palette and context menus.

## Why Use Rule Templates

### Professional Foundation
- **Best Practice Compliance** - Templates follow Microsoft's recommended rule structure and field ordering
- **Complete Configuration** - All essential fields pre-configured with appropriate defaults
- **MITRE Integration** - Pre-populated with common tactics and techniques
- **Production Ready** - Includes proper GUID generation and formatting

### Development Efficiency
- **Rapid Prototyping** - Quickly create new rules without starting from scratch
- **Consistency** - Ensures uniform structure across all rules in your organization
- **Error Prevention** - Reduces syntax errors and missing required fields
- **Learning Tool** - Demonstrates proper Sentinel rule construction

---

## Command Access

### Command Palette
1. **Open Command Palette**: `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
2. **Type**: "Generate Rule Template"
3. **Select**: `Sentinel Rules: Generate Rule Template`
4. **Choose Template**: Interactive picker with all available template types

### Context Menu (Right-Click)
1. **Right-click** any folder in the Explorer
2. **Select**: "Create Sentinel Rule Template..."
3. **Choose Template**: Same interactive picker interface
4. **Auto-Location**: Uses the right-clicked folder as default save location

---

## Interactive Template Selection

### Visual Quick Pick Interface

The command presents a comprehensive template selector with:

#### 📄 Standard Rule
- **Icon**: `$(file-code)`
- **Description**: General-purpose detection rule with standard fields
- **Best For**: Most detection scenarios, SOC analyst workflows
- **Complexity**: Medium

#### ⚙️ Advanced Rule  
- **Icon**: `$(gear)`
- **Description**: Complex multi-stage detection with advanced fields
- **Best For**: Sophisticated threat detection, advanced correlation
- **Complexity**: High

#### ⏰ Near Real-Time (NRT) Rule
- **Icon**: `$(clock)`
- **Description**: Low-latency alerting for immediate threats
- **Best For**: Time-sensitive detections, critical asset monitoring
- **Complexity**: Medium

#### 📊 Behavior Analytics Rule
- **Icon**: `$(graph)`
- **Description**: Machine learning-based anomaly detection
- **Best For**: Detecting unusual patterns, behavioral analysis
- **Complexity**: High

#### 📋 Minimal Rule
- **Icon**: `$(file)`
- **Description**: Basic template with essential fields only
- **Best For**: Quick prototyping, simple rules, learning
- **Complexity**: Low

#### 📦 Fallback Rule
- **Icon**: `$(archive)`
- **Description**: Generic fallback template for edge cases
- **Best For**: Custom scenarios, specialized requirements
- **Complexity**: Variable

### Selection Features
- **Search Integration**: Type to filter templates by name or description
- **Detailed Information**: Each template shows use case and target audience
- **Visual Icons**: Clear iconography for quick identification
- **Cancel Support**: ESC or clicking away cancels the operation

---

## Workflow Process

### Step-by-Step Creation

#### 1. Template Selection
- **Rich Interface**: Visual picker with descriptions and icons
- **Smart Filtering**: Search functionality for quick template location
- **Context Awareness**: Recommendations based on current workspace

#### 2. Location Selection
- **Save Dialog**: Native VS Code file save interface
- **Smart Defaults**: Pre-filled with appropriate filename and location
- **Flexible Naming**: Support for both `.yaml` and `.yml` extensions
- **Directory Navigation**: Full file system access for organization

#### 3. Template Generation
- **GUID Replacement**: Automatic conversion of `{{GUID}}` placeholders to real UUIDs
- **Content Processing**: Template content optimized for immediate use
- **Format Preservation**: Proper YAML indentation and structure maintained

#### 4. File Opening
- **Automatic Launch**: Generated template opens immediately in editor
- **Language Detection**: Properly set to YAML for syntax highlighting
- **Ready to Edit**: Cursor positioned for immediate customization

#### 5. Success Notification
- **Confirmation Message**: Clear indication of successful template creation
- **File Reference**: Shows the created file name and location
- **Next Steps**: Guidance for customization and validation

---

## Template Details & Customization

For comprehensive information about each template type, including:
- **Complete field documentation**
- **Use case examples**
- **Customization guidelines**
- **Best practices**
- **Sample queries**

👉 **Visit**: [Rule Templates Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates)

---

## GUID Management Integration

### Automatic GUID Generation
- **Unique Identifiers**: Every template gets a fresh UUID
- **Placeholder Replacement**: `{{GUID}}` automatically converted to real GUID
- **Format Compliance**: Standard UUID format (8-4-4-4-12 hexadecimal)
- **No Duplicates**: Ensures unique identification across all rules

### Template-to-Production Workflow
1. **Generate Template**: Create template with unique GUID
2. **Customize Rule**: Modify query, fields, and configuration  
3. **Validate**: Use built-in validation to ensure correctness
4. **Deploy**: Rule ready for production with proper identification

---

## Best Practices

### Template Selection Guide

#### Choose **Standard Rule** When:
- ✅ Creating general detection rules
- ✅ Working with common threat scenarios
- ✅ Need comprehensive field coverage
- ✅ Building rules for SOC analysts

#### Choose **Advanced Rule** When:
- ✅ Implementing complex multi-stage detection
- ✅ Requiring sophisticated correlation logic
- ✅ Building threat hunting queries
- ✅ Need advanced configuration options

#### Choose **NRT Rule** When:
- ✅ Time-sensitive detection is critical
- ✅ Monitoring high-value assets
- ✅ Need sub-5-minute alert latency
- ✅ Working with real-time threat response

#### Choose **Behavior Analytics** When:
- ✅ Detecting anomalous patterns
- ✅ Using machine learning capabilities
- ✅ Building baseline-deviation rules
- ✅ Focusing on behavioral analysis

#### Choose **Minimal Rule** When:
- ✅ Learning Sentinel rule structure
- ✅ Creating quick prototypes
- ✅ Building simple detection logic
- ✅ Need lightweight rule foundation

### Development Workflow

#### Template-First Development
1. **Start with Template**: Generate appropriate template type
2. **Customize Gradually**: Modify fields incrementally
3. **Validate Frequently**: Use validation features throughout development
4. **Test Thoroughly**: Validate in development environment
5. **Document Changes**: Update description and comments

#### Team Collaboration
- **Standard Templates**: Ensure team uses consistent template types
- **Naming Conventions**: Establish organizational naming standards
- **Version Control**: Commit templates and track changes
- **Code Reviews**: Review template customizations before deployment

---

## Integration with Other Features

### Validation Integration
- **Immediate Validation**: Templates validated upon creation
- **Real-time Feedback**: Issues highlighted as you customize
- **Problems Panel**: Comprehensive error reporting
- **Quick Fixes**: Suggested corrections for common issues

### Formatting Integration
- **Auto-Formatting**: Templates properly formatted by default
- **Field Ordering**: Follows Microsoft best practices
- **Consistent Style**: Uniform appearance across all templates
- **Format Preservation**: Maintains structure during customization

### ARM Conversion Workflow
- **Migration Path**: Convert ARM templates, then enhance with templates
- **Gap Filling**: Use templates to add missing fields after conversion
- **Standardization**: Apply template structure to converted rules
- **Quality Improvement**: Upgrade converted rules to current standards

---

## Troubleshooting

### Common Issues

#### Template Not Generated
**Problem**: Command completes but no file appears
**Solutions**:
- Check selected save location and permissions
- Verify disk space availability
- Ensure VS Code has file system access
- Try different save location

#### GUID Not Replaced
**Problem**: Template still contains `{{GUID}}` placeholder
**Solutions**:
- Regenerate template using the command again
- Use "Generate New Rule ID" command on the file
- Manually replace with generated UUID

#### Template Opens with Wrong Language
**Problem**: File doesn't have YAML syntax highlighting
**Solutions**:
- Use "Change Language Mode" in VS Code
- Ensure file has `.yaml` or `.yml` extension
- Check VS Code YAML extension is installed

### Error Messages

#### "Failed to create template"
- **Cause**: File system permissions or template loading error
- **Fix**: Check folder permissions and try different location

#### "Template selection cancelled"
- **Cause**: User cancelled operation or no template selected
- **Fix**: Run command again and make a selection

#### "Invalid save location"
- **Cause**: Selected location is not writable or doesn't exist
- **Fix**: Choose different folder or create target directory

---

## Advanced Usage

### Automation Scenarios

#### Batch Template Creation
```powershell
# Example: Create multiple templates for different rule types
foreach ($type in @("standard", "advanced", "nrt")) {
    code --command "sentinelRules.generateRuleTemplate"
}
```

#### CI/CD Integration
- **Pipeline Templates**: Generate templates as part of development workflow
- **Standard Enforcement**: Ensure all rules start from approved templates
- **Quality Gates**: Validate template usage in deployment pipelines

### Custom Template Workflows

#### Template Customization Pipeline
1. **Generate Base Template**: Use appropriate template type
2. **Apply Organization Standards**: Add custom fields and configurations
3. **Save as Organization Template**: Store customized version
4. **Distribute to Team**: Share standardized templates across team
5. **Version Control**: Track template evolution and improvements

#### Rule Library Management
- **Template Categories**: Organize templates by use case or team
- **Version Control**: Track template modifications over time
- **Documentation**: Maintain template usage guidelines
- **Training**: Use templates for team education and onboarding

---

## Configuration Options

### Template Settings
```json
{
  "sentinelRules.templates.autoOpenAfterCreation": true,
  "sentinelRules.templates.defaultFileExtension": "yaml",
  "sentinelRules.templates.autoReplaceGuid": true
}
```

### Generation Settings
```json
{
  "sentinelRules.generation.includeComments": true,
  "sentinelRules.generation.validateAfterCreation": true,
  "sentinelRules.generation.formatAfterCreation": true
}
```

### File Management Settings
```json
{
  "sentinelRules.files.defaultSaveLocation": "rules/",
  "sentinelRules.files.namingStrategy": "descriptive",
  "sentinelRules.files.confirmOverwrite": true
}
```

---

## See Also

- **[Rule Templates](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates)** - Complete template documentation and examples
- **[GUID Management](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/GUID-Management)** - Rule identification and GUID operations
- **[Bulk Maintenance & Validation](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Bulk-Maintenance-&-Validation)** - Workspace-wide template validation
- **[ARM to YAML Conversion](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Decompile-ARM-to-YAML)** - Migration workflows and template enhancement
- **[Configuration Guide](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Configuration-Guide)** - Advanced template and generation settings

---

**Need Help?** 
- 📖 Check our [FAQ](FAQ) for common questions
- 🐛 Report issues on [GitHub](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues)
- 📚 Explore [Rule Templates](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki/Rule-Templates) for detailed template information