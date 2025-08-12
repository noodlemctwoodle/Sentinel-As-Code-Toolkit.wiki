![Beta](https://img.shields.io/badge/status-beta-orange) ![Changelog](https://img.shields.io/badge/type-changelog-blue)

All notable changes to the SentinelCodeGuard extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Enhanced KQL query validation with syntax checking
- Additional rule templates for specialised use cases
- Integration with Azure DevOps for CI/CD pipelines
- Advanced entity mapping suggestions

---

### [v0.1.0] 2025-08-12

#### ✨ New: Defender XDR Custom Detections

- Export, import, and list Defender XDR custom detections via Microsoft Graph (no PowerShell required).
- Service principal auth (client credentials) with secure secret storage; last-used clientId remembered.
- Commands:
  - Defender XDR: Configure Authentication
  - Defender XDR: Clear Authentication
  - Defender XDR: List Custom Detections
  - Defender XDR: Export Custom Detections
  - Defender XDR: Import Custom Detections
  - Defender XDR: Show Auth Status

#### 📊 Data

- Refreshed Microsoft Sentinel connectors dataset (updated counts and timestamp).

## [v0.0.11] 2025-07-04

#### ⚡ Performance & Security Enhancements

- **Optimized Validation Engine** - Significantly improved rule validation performance with streamlined data processing
- **Enhanced Security Framework** - Strengthened dependency management and updated security protocols
- **Updated Dependencies** - Latest security patches and compatibility improvements for all core libraries

#### 🔧 Infrastructure Improvements

- **Modernized Build Pipeline** - Updated CI/CD workflows for more reliable builds and releases
- **Enhanced Test Coverage** - Comprehensive test suite improvements ensuring higher code quality

#### 🎯 User Experience Refinements

- **Better Resource Management** - Optimized background processes for seamless development experience

## [v0.0.10] 2025-07-03

#### 🔌 Comprehensive Data Connector Validation

- **Official Sentinel Connector Database** - Validates against the complete catalog of Microsoft Sentinel data connectors from Content Hub
- **Smart Connector Suggestions** - Intelligent autocomplete for connector IDs with descriptions and categories  
- **Data Type Validation** - Comprehensive validation of data types (tables) for each connector with helpful suggestions
- **Custom Connector Support** - Full support for custom and codeless connectors alongside official ones
- **Enhanced Error Messages** - Clear, actionable validation messages with suggested alternatives for misspelled connectors
- **Category-Based Organization** - Connectors grouped by categories (Cloud, Network, Security, etc.) for easier discovery

#### 📊 Improved IntelliSense & Hover Information

- **Rich Connector Details** - Hover over connector IDs to see descriptions, categories, and available data types
- **Data Type Tooltips** - Hover over data types to see which connectors provide them
- **Always-Fresh Data** - Connector information automatically updated from official Microsoft sources
- **Deprecation Warnings** - Alerts for deprecated connectors with migration guidance
- **Smart Completion** - Context-aware suggestions that understand your rule requirements

#### 🎯 Enhanced User Experience

- **Eliminated False Positives** - No more "unknown connector" errors for valid Microsoft connectors
- **Faster Development** - Instant validation and suggestions reduce time spent looking up connector documentation
- **Professional Validation** - Enterprise-grade validation using the same data sources as Azure Portal
- **Backward Compatibility** - Existing rules continue to work while benefiting from enhanced validation

## [v0.0.9] 2025-07-03

#### 🌐 Enhanced MITRE ATT&CK Support

- **Multi-Framework Coverage** - Now supports Enterprise, Mobile, and ICS MITRE ATT&CK frameworks
- **Eliminated "Tactics Not Found" Errors** - Comprehensive coverage of all Sentinel-supported tactics and techniques
- **Framework-Aware Hover Information** - Enhanced tooltips showing which framework tactics/techniques belong to
- **Official MITRE Data Integration** - Direct use of official MITRE JSON data sources for accuracy

#### 🆔 GUID Management Features

- **Regenerate Rule GUID** - Right-click on YAML files to replace existing GUIDs with new ones
- **Add Missing GUID** - Automatically detect files without GUIDs and offer to add them
- **Smart GUID Detection** - Recognises both actual GUIDs and template placeholders (`{{GUID}}`)
- **Confirmation Dialogs** - Preview old and new GUIDs before replacement
- **Auto-GUID Templates** - All new templates automatically replace `{{GUID}}` placeholders with real UUIDs

#### 🛠️ Enhanced Template Experience

- **Unified Command Interface** - Single "Generate Rule Template" command in command palette with interactive template selection
- **Streamlined Command Palette** - Removed individual template commands for cleaner interface
- **Dual Access Points** - Templates available via both command palette and right-click context menu
- **Unique IDs for Every Template** - No more duplicate GUIDs when creating multiple templates
- **Proper Indentation Preservation** - GUID replacement maintains YAML formatting
- **Context Menu Integration** - "Regenerate Rule GUID" available via right-click
- **Bulk Template Creation** - Each template gets a unique GUID automatically

#### 🎯 Developer Productivity

- **Simplified Workflow** - One command for all template types instead of multiple separate commands
- **Quick GUID Regeneration** - Perfect for duplicating existing rules
- **Template-to-Production** - Convert templates with placeholder GUIDs to production-ready rules
- **Rule Duplication Workflow** - Copy existing rules and generate new GUIDs instantly
- **Error Prevention** - Ensures unique identifiers across rule sets
- **Professional Command Structure** - Clean, organized command palette experience

## [v0.0.8] 2025-07-02

#### 🎯 Enhanced Template Creation Workflow

- **Interactive template selection** with visual quick-pick interface
- **Intelligent right-click workflow** - Right-click folder → Create Sentinel Rule Template → Choose type → Select location
- **All template types available** from context menu (Standard, Advanced, NRT, Behaviour Analytics, Minimal, Fallback)
- **Smart default locations** using right-clicked folder path
- **Professional file naming** with template-specific suggestions

#### 🛠️ Improved User Experience

- **Single entry point** for all template creation via "Create Sentinel Rule Template..."
- **Step-by-step workflow** with clear prompts and cancellation support
- **Automatic file opening** after template creation
- **Enhanced notifications** for success and error states
- **Native VS Code integration** using standard save dialogues and UI patterns

#### 📋 Template Management

- **Visual template selection** with icons, descriptions, and use cases
- **Template-specific filenames** following established naming conventions
- **Support for both extensions** (.yaml and .yml)
- **Comprehensive template library** covering all Sentinel rule scenarios

## [0.0.7] - 2025-07-02

### Added

- **Enhanced MITRE ATT&CK Integration**: Complete overhaul of MITRE framework support
  - Rich hover provider for techniques and tactics with detailed information, descriptions, and links
  - Context-aware hover detection that only triggers on actual MITRE fields
  - Full MITRE ATT&CK v16 dataset integrated as single source of truth
- **Rule-Type-Specific Validation**: Intelligent validation system for different rule types
  - Dedicated validation logic for Scheduled vs Near Real-Time (NRT) rules
  - Dynamic required field determination based on rule kind
- **Improved Duration Field Handling**: Comprehensive duration field support
  - Added `lookbackDuration` field to duration validation and auto-correction
  - Automatic conversion of shorthand formats (`5h` → `PT5H`, `30m` → `PT30M`)
- **Professional Template System**: Updated templates with clean formatting
  - Improved template naming convention (`advanced_sentinel_rule.yaml`)
  - Clean YAML formatting following production standards

### Changed

- **ARM Template Conversion**: Renamed context menu option to "Decompile ARM to YAML" for clarity
- **Template Generation**: Templates now correctly open as YAML files with proper language mode
- **Field Ordering**: Improved field organisation with proper positioning of duration fields

### Fixed

- **MITRE Hover Provider**: Resolved false positive triggers on non-MITRE fields
  - Hover provider now only activates within actual MITRE sections (`tactics:`, `techniques:`)
  - Eliminated incorrect triggering on entity mappings and other YAML arrays
- **Duration Field Processing**: `lookbackDuration` now properly included in formatting and validation
- **Template Quality**: Removed unnecessary quotes from MITRE values following YAML best practices

### Removed

- **Invalid Template Fields**: Cleaned up templates by removing non-standard fields
  - Removed `relevantTechniques` field (not supported in Microsoft Sentinel)
  - Eliminated unnecessary quotes around MITRE values and identifiers
---

## [0.0.6] - 2025-06-25

### Added

- **Comprehensive Wiki Documentation**: Complete documentation overhaul with detailed guides
  - Rule Templates: Standard, Advanced, NRT, and Behaviour Analytics templates
  - ARM Conversion: Conversion Overview, Configuration Options, Field Mapping, Naming Strategies, Bulk Process
  - Troubleshooting guides and best practices for all features
- **Enhanced ARM Template Conversion**: Improved field mapping and validation logic
- **Expanded Data Sets**:
  - Complete MITRE ATT&CK v16 framework data with all tactics and techniques
  - Comprehensive data connector definitions with 180+ connectors
- **New Rule Templates**:
  - Behaviour Analytics Template for ML-based detection
  - Enhanced NRT Template with optimised configuration
- **Configuration Enhancements**:
  - Additional conversion options for enterprise scenarios
  - Better default values and validation

### Changed

- **Cleaned Package Configuration**: Removed redundant `activationEvents` to let VS Code auto-generate
- **Optimised Extension Packaging**: Improved `.vscodeignore` to reduce extension size
- **Documentation Structure**: Moved detailed documentation to wiki, streamlined README
- **Performance Improvements**: Reduced extension package size and improved loading times

### Fixed

- Template generation reliability improvements
- Better error handling in ARM conversion process
- Improved MITRE validation accuracy

### Removed

- Redundant configuration options that caused confusion
- Unused dependencies and files from extension package

---

## [0.0.5] - 2025-06-24

### Added

- **ARM Template to YAML Conversion**: Complete conversion functionality for Microsoft Sentinel Analytics Rules
  - Single file conversion with right-click context menu
  - Bulk conversion support for ARM templates containing multiple rules
  - Command Palette integration with `Sentinel: Convert ARM Template to YAML`
- **Multiple Naming Strategies**: 
  - `displayName`: Human-readable filenames based on rule display name
  - `ruleId`: GUID-based naming for unique identification
  - `original`: Sequential numbering based on source filename
- **Comprehensive Configuration Options**: Extensive settings under `sentinelRules.conversion.*`
  - Output directory customisation
  - Validation toggle options
  - Formatting preferences
  - Default value configuration
- **Progress and User Experience**:
  - Real-time progress indication during conversion
  - Detailed conversion summaries with success/failure reports
  - Warning and error reporting with suggestions

### Changed

- **Field Mapping**: Complete mapping from ARM properties to YAML format with proper type conversion
- **Validation Integration**: Auto-correct MITRE tactics/techniques during conversion process
- **Error Handling**: Enhanced error messages and user feedback

### Fixed

- Conversion accuracy for complex ARM template structures
- Proper handling of optional fields and default values

---

## [0.0.4] - 2025-06-24

### Added

- **Content-Based Rule Detection**: Revolutionary approach that automatically detects Sentinel rules by analysing YAML content rather than filename patterns
  - Works with any YAML file containing 3+ Sentinel-specific fields
  - No special naming conventions required
  - Flexible file organisation support
- **Enhanced Debugging**: Comprehensive logging system for troubleshooting extension activation and command registration

### Changed

- **Repository Migration**: Updated all repository URLs to point to new GitHub location (noodlemctwoodle/SentinelCodeGuard)
- **Documentation Overhaul**: Complete README rewrite to accurately reflect current features and capabilities
- **Simplified Configuration**: Removed manual setup requirements - extension now works automatically

### Fixed

- **Command Registration Issues**: Resolved import path problems causing "command not found" errors in packaged extension
- **Extension Activation**: Fixed activation issues in compiled VSIX packages
- **Module Resolution**: Corrected command import paths for proper functionality in production environment

### Removed

- Filename pattern-based detection (replaced with content-based detection)
- Manual configuration requirements for basic functionality

---

## [0.0.3] - 2025-06-23

### Added

- **Dynamic Validation System**: Implemented content-based Sentinel rule detection mechanism
- **Improved Build Process**: Enhanced extension packaging and file inclusion strategies

### Changed

- **Import Path Architecture**: Restructured module imports for better reliability
- **Extension Packaging**: Improved build process for consistent behaviour across environments

### Fixed

- **Command Registration**: Resolved module import issues preventing proper command registration
- **Extension Activation**: Fixed activation problems in non-development environments
- **Command Execution**: Eliminated "command not found" errors in installed extension

---

## [0.0.2] - 2025-06-22

### Added

- **MITRE ATT&CK v16 Support**: Updated to latest framework version with dynamic data loading
  - Complete tactics and techniques database
  - Sub-technique validation
  - Dynamic loading from JSON data files
- **Configurable Data Connector Validation**: Multiple validation modes
  - `strict`: Only known connectors from extension database
  - `permissive`: Accept any valid connector ID format (default)
  - `workspace`: Allow custom connectors from workspace configuration
- **ISO 8601 Duration Auto-Correction**: Automatic conversion of common duration formats
  - `5m` → `PT5M`
  - `1h` → `PT1H`
  - `30s` → `PT30S`
- **Enhanced Template System**: Complete set of rule templates
  - Standard Rule Template
  - Minimal Rule Template
  - Advanced Rule Template
  - Near Real-Time (NRT) Template
  - Fallback Template
- **Professional Formatting Engine**:
  - Intelligent field reordering according to Microsoft best practices
  - Missing field completion with sensible defaults
  - YAML structure optimisation

### Changed

- **Dynamic Data Loading**: Replaced hard-coded validation lists with dynamic loaders
- **Extensible Architecture**: Support for custom entity types and data connectors
- **Improved Error Handling**: Better fallback mechanisms and user feedback

### Fixed

- Validation accuracy for complex rule structures
- Performance issues with large rule files
- Memory usage optimisation

### Removed

- Hard-coded MITRE tactics and techniques lists
- Static data connector definitions
- Legacy validation approaches

---

## [0.0.1] - 2025-01-21

### Added

- **Initial Release**: First version of SentinelCodeGuard extension
- **Basic YAML Validation**: Core Sentinel analytics rule validation functionality
  - Schema validation for required fields
  - Basic syntax checking
- **Field Order Enforcement**: Implementation of Microsoft recommended field ordering
  - Consistent rule structure
  - Professional appearance
- **Template Generation System**: Basic rule template creation
  - Standard template with common fields
  - Minimal template for quick starts
- **MITRE ATT&CK Integration**: Initial validation for tactics and techniques
  - Basic framework support
  - Validation warnings for unknown values
- **VS Code Integration**: 
  - Problems panel integration for centralised error reporting
  - Syntax highlighting for YAML files
  - Command palette integration
- **Core Commands**:
  - `Sentinel: Generate Standard Rule Template`
  - `Sentinel: Generate Minimal Rule Template`
  - `Sentinel: Format Sentinel Rule`
  - `Sentinel: Fix Field Order`

### Technical Implementation

- TypeScript-based extension architecture
- JSON schema validation system
- Basic file detection mechanisms
- Initial packaging and distribution setup

---

## Version History Summary

| Version | Release Date | Key Features |
|---------|--------------|--------------|
| **0.0.7** | 2025-07-02 | Enhanced MITRE integration, rule-type validation, duration handling, professional templates |
| **0.0.6** | 2025-06-25 | Wiki documentation, enhanced conversion, expanded templates |
| **0.0.5** | 2025-06-24 | ARM to YAML conversion, bulk processing, naming strategies |
| **0.0.4** | 2025-06-24 | Content-based detection, repository migration, debugging |
| **0.0.3** | 2025-06-23 | Dynamic validation, import fixes, packaging improvements |
| **0.0.2** | 2025-01-22 | MITRE v16, configurable validation, professional formatting |
| **0.0.1** | 2025-01-21 | Initial release, basic validation, templates, VS Code integration |

---

## Migration Notes

### Upgrading from 0.0.6 to 0.0.7

- **No breaking changes** for end users - all existing functionality preserved
- **Enhanced MITRE experience**: Improved hover information and validation accuracy
- **Better template quality**: Existing templates will format cleaner with new standards
- **Improved duration handling**: `lookbackDuration` and other duration fields now format automatically
- **Template generation improvements**: New templates use better naming (`advanced_sentinel_rule.yaml`)
- **ARM conversion enhancement**: Context menu now shows "Decompile ARM to YAML" with improved functionality

### Upgrading from 0.0.5 to 0.0.6

- No breaking changes
- New wiki documentation available at https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki
- Enhanced conversion options may require configuration review
- New templates available via command palette

### Upgrading from 0.0.4 to 0.0.5

- ARM conversion feature now available
- New configuration options under `sentinelRules.conversion.*`
- Enhanced field mapping for better conversion accuracy

### Upgrading from 0.0.3 to 0.0.4

- Content-based detection replaces filename pattern matching
- No configuration changes required - automatic detection
- Repository URLs updated automatically

### Upgrading from 0.0.2 to 0.0.3

- No breaking changes in functionality
- Improved reliability and performance
- Better error handling and debugging

### Upgrading from 0.0.1 to 0.0.2

- MITRE ATT&CK validation may show new warnings for previously accepted values
- New configuration options available for connector validation
- Enhanced formatting may change field order in existing files

---

## Roadmap

### Upcoming Features (0.0.8)

- Advanced KQL query validation with syntax checking
- Integration with Azure REST APIs for live validation
- Custom rule template creation and sharing
- Enhanced performance for large workspaces

### Future Releases

- CI/CD pipeline integration
- Rule deployment automation
- Advanced analytics and reporting
- Team collaboration features

---

*For the latest updates and detailed feature documentation, visit the [SentinelCodeGuard Wiki](https://github.com/noodlemctwoodle/SentinelCodeGuard/wiki)*