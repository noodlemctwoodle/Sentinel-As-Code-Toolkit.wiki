## Overview

SentinelCodeGuard provides powerful GUID (Globally Unique Identifier) management tools to ensure your Sentinel Analytics Rules have unique identifiers. These features help prevent conflicts when deploying rules and maintain proper rule identification across environments.

## Why GUID Management Matters

### Unique Rule Identification
- **Prevents Deployment Conflicts**: Each rule needs a unique GUID to avoid overwrites
- **Environment Consistency**: Ensures rules maintain identity across dev/test/prod
- **Rule Tracking**: Enables proper versioning and change management
- **Template Conversion**: Converts placeholder GUIDs to production-ready identifiers

### Common Scenarios
- **Rule Duplication**: When copying existing rules for modification
- **Template Usage**: Converting templates with `{{GUID}}` placeholders
- **Bulk Operations**: Managing GUIDs across multiple rules simultaneously
- **Environment Migration**: Ensuring unique identifiers when moving between workspaces

---

## Commands

### Generate New Rule ID

**Command**: `Sentinel Rules: Generate New Rule ID`

Generates a new GUID for the currently active Sentinel rule file.

#### Usage
1. **Open a Sentinel rule YAML file**
2. **Access via Command Palette**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
   - Type "Generate New Rule ID"
   - Press Enter
3. **Or Right-Click**:
   - Right-click on a YAML file in Explorer
   - Select "Generate New Rule ID"

#### Features
- **Smart Detection**: Automatically finds existing GUID fields
- **Placeholder Recognition**: Detects both actual GUIDs and `{{GUID}}` placeholders
- **Confirmation Dialog**: Shows old and new GUID before replacement
- **Format Preservation**: Maintains YAML formatting and indentation
- **Instant Preview**: See changes before confirming

#### Example

**Before**:
```yaml
id: 12345678-1234-1234-1234-123456789abc
name: "Suspicious Login Activity"
# ... rest of rule
```

**After**:
```yaml
id: 9a8b7c6d-5e4f-3210-abcd-ef9876543210
name: "Suspicious Login Activity"
# ... rest of rule
```

---

### Generate New IDs for All Rules

**Command**: `Sentinel Rules: Generate New IDs for All Rules`

Performs bulk GUID regeneration for all Sentinel rules in the current workspace.

#### Usage
1. **Open Command Palette**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
   - Type "Generate New IDs for All Rules"
   - Press Enter
2. **Confirm Operation**: Review the list of files that will be processed
3. **Monitor Progress**: Watch the progress indicator as files are updated

#### Features
- **Workspace-Wide Processing**: Scans all YAML files in the workspace
- **Content-Based Detection**: Only processes files containing Sentinel rule content
- **Batch Progress**: Real-time progress updates during processing
- **Summary Report**: Detailed report of all changes made
- **Safe Operation**: Creates backups before making changes
- **Selective Processing**: Only updates files that actually contain rules

#### Process Flow
1. **Workspace Scan**: Searches for all YAML files
2. **Content Analysis**: Identifies files containing Sentinel rules
3. **GUID Detection**: Finds existing GUIDs or placeholders
4. **Confirmation**: Shows list of files to be processed
5. **Bulk Update**: Generates new GUIDs for all identified rules
6. **Progress Tracking**: Real-time updates on processing status
7. **Summary Report**: Final report of all changes made

---

## GUID Detection Logic

### Supported Formats

#### Standard GUID Format
```yaml
id: 12345678-1234-1234-1234-123456789abc
```

#### Template Placeholder
```yaml
id: {{GUID}}
```

#### Quoted Formats
```yaml
id: "12345678-1234-1234-1234-123456789abc"
id: '{{GUID}}'
```

### Detection Rules
- **Field Names**: Looks for `id`, `guid`, or `identifier` fields
- **Pattern Matching**: Recognizes standard GUID patterns
- **Placeholder Detection**: Identifies `{{GUID}}` template syntax
- **Case Insensitive**: Handles various casing patterns
- **Context Aware**: Only processes GUIDs in rule context

---

## Best Practices

### When to Regenerate GUIDs

#### ✅ **Always Regenerate When**:
- Copying an existing rule for modification
- Converting templates to production rules
- Duplicating rules across environments
- Creating rule variations or derivatives

#### ⚠️ **Consider Carefully When**:
- Updating existing deployed rules (may break references)
- Working with version-controlled rules (coordinate with team)
- Rules already in production (may cause tracking issues)

#### ❌ **Avoid Regenerating When**:
- Rules are actively deployed and referenced
- Working on collaborative rules without team coordination
- Debugging existing rule issues

### Workflow Recommendations

#### Individual Rule Development
1. **Create from Template**: Use template generation commands
2. **Customize Rule**: Modify query, fields, and configuration
3. **Verify GUID**: Ensure unique GUID is present
4. **Test Rule**: Validate in development environment
5. **Deploy**: Move to production with confirmed unique GUID

#### Bulk Rule Management
1. **Workspace Preparation**: Ensure all rules are version controlled
2. **Backup Creation**: Create workspace backup before bulk operations
3. **Bulk Generation**: Run "Generate New IDs for All Rules"
4. **Review Changes**: Check the summary report for accuracy
5. **Testing**: Validate rules still function correctly
6. **Documentation**: Update any references to old GUIDs

---

## Troubleshooting

### Common Issues

#### No GUID Found
**Problem**: Command reports no GUID found in file
**Solution**: 
- Verify file contains Sentinel rule content
- Check that `id` field exists in YAML
- Ensure proper YAML formatting

#### GUID Not Replaced
**Problem**: GUID appears unchanged after regeneration
**Solution**:
- Check file permissions (ensure writable)
- Verify YAML syntax is valid
- Ensure VS Code has file system access

#### Bulk Operation Incomplete
**Problem**: Some files not processed during bulk operation
**Solution**:
- Check VS Code output panel for errors
- Verify workspace permissions
- Ensure files are not read-only
- Check for YAML syntax errors in skipped files

### Error Messages

#### "No active YAML file"
- **Cause**: Command run without active YAML file
- **Fix**: Open a YAML file first, then run command

#### "No Sentinel rule content detected"
- **Cause**: File doesn't contain recognizable Sentinel rule structure
- **Fix**: Verify file contains proper Sentinel rule fields

#### "Failed to write file"
- **Cause**: Permission or file system error
- **Fix**: Check file permissions and disk space

---

## Integration with Other Features

### Template Generation
- **Auto-GUID**: New templates automatically get unique GUIDs
- **Placeholder Replacement**: `{{GUID}}` automatically converted
- **Consistent Format**: All generated GUIDs follow standard format

### ARM Conversion
- **Legacy GUID Handling**: Preserves or replaces GUIDs during conversion
- **Bulk Processing**: Handles multiple rules with unique identifiers
- **Format Standardization**: Ensures consistent GUID formatting

### Validation
- **GUID Validation**: Rule validation includes GUID format checking
- **Uniqueness Warnings**: Alerts for potential duplicate GUIDs
- **Format Compliance**: Ensures GUIDs meet Microsoft standards

---

## Advanced Usage

### Scripting and Automation

#### Command Line Integration
```powershell
# Example: Regenerate GUIDs as part of deployment pipeline
code --command workbench.action.tasks.runTask "Sentinel Rules: Generate New IDs for All Rules"
```

#### Workspace Settings
```json
{
  "sentinelRules.guid.autoGenerate": true,
  "sentinelRules.guid.format": "standard",
  "sentinelRules.guid.preserveExisting": false
}
```

### Custom Workflows

#### Development Environment Setup
1. Clone rule repository
2. Run bulk GUID regeneration
3. Commit changes to development branch
4. Test rules in dev environment
5. Merge to main after validation

#### Rule Library Management
1. Maintain template library with `{{GUID}}` placeholders
2. Use individual GUID generation when creating specific rules
3. Implement automated GUID validation in CI/CD pipeline
4. Document GUID assignment strategy for team

---

## See Also

- **[Rule Templates](Rule-Templates)** - Creating rules with automatic GUID generation
- **[ARM to YAML Conversion](ARM-to-YAML-Conversion)** - GUID handling during conversion
- **[Validation](Validation)** - GUID validation and compliance checking
- **[Configuration Guide](Configuration-Guide)** - Advanced GUID management settings

---

**Need Help?** 
- 📖 Check our [FAQ](FAQ) for common questions
- 🐛 Report issues on [GitHub](https://github.com/noodlemctwoodle/SentinelCodeGuard/issues)
- 💬 Join discussions in our [Community](https://github.com/noodlemctwoodle/SentinelCodeGuard/discussions)