# Changelog

All notable changes to the SentinelCodeGuard extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Enhanced KQL query validation with syntax checking
- Additional rule templates for specialized use cases
- Integration with Azure DevOps for CI/CD pipelines
- Advanced entity mapping suggestions

---

## [0.0.7] - 2025-06-30

### Added

- **Comprehensive Test Suite**: 68 unit tests covering all functionality
  - Validation tests for YAML syntax, structure, and Sentinel-specific fields
  - MITRE ATT&CK validation tests with comprehensive tactics/techniques coverage
  - Connector validation tests including custom connector support
  - ARM to YAML conversion tests with field mapping validation
  - Field order validation tests for all template types
  - Constants and utility function tests
- **Cross-Platform CI/CD Testing**: Automated testing across multiple environments
  - Ubuntu, Windows, and macOS support
  - Node.js 18 and 20 compatibility testing
  - GitHub Actions integration with comprehensive test pipeline
- **Enhanced Code Quality**: Comprehensive linting and standardization
  - ESLint configuration with TypeScript support
  - Automated code quality checks in CI/CD pipeline
  - Standardized code patterns across entire codebase

### Changed

- **Standardized Connector Properties**: Unified usage of `displayName` property
  - Updated all completion providers to use `displayName` consistently
  - Enhanced connector validation logic for better accuracy
  - Improved IntelliSense suggestions for data connectors
- **Trigger Operator Format**: Standardized to use short forms
  - Updated validation logic to accept both formats but prefer short forms
  - Enhanced auto-completion suggestions for trigger operators
- **Field Order Validation**: Enhanced validation for advanced templates
  - Improved `EXPECTED_ORDER` in constants to match advanced template requirements
  - Better handling of partial field scenarios in validation
  - Enhanced field order correction suggestions

### Fixed

- **MITRE Validation Logic**: Corrected validation for invalid tactics and techniques
  - Fixed error reporting to properly flag unknown MITRE elements
  - Enhanced validation to work with MITRE ATT&CK v16 data structure
  - Improved error messages and suggestions for MITRE corrections
- **GUID Validation**: Enhanced format validation for rule IDs
  - Added comprehensive GUID format checking
  - Better error messages for invalid GUID formats
  - Support for both uppercase and lowercase GUID formats
- **Test Infrastructure**: Fixed test discovery and execution
  - Corrected test runner configuration for VS Code extension testing
  - Fixed test file imports and module resolution
  - Enhanced test setup and teardown procedures
- **Build Process**: Optimized packaging and CI/CD pipeline
  - Fixed `.vscodeignore` to properly exclude test files from VSIX packages
  - Enhanced GitHub Actions workflow for better artifact generation
  - Improved build script reliability and performance

### Technical Improvements

- **Constants Export**: Added missing exports for formatter and validator modules
  - `DURATION_CONVERSION_PATTERNS`, `WEEKS_PATTERN`
  - `SENTINEL_RULE_INDICATORS`, `MIN_SENTINEL_INDICATORS`
  - Enhanced module organization and dependency management
- **Error Handling**: Improved validation error reporting
  - Better integration with VS Code Problems panel
  - Enhanced error message clarity and actionability
  - Improved validation result formatting
- **Performance Optimizations**: Enhanced extension loading and execution
  - Optimized test execution for faster CI/CD pipelines
  - Improved memory usage during validation operations
  - Better caching mechanisms for repeated validations

### Development

- **Test Coverage**: Achieved comprehensive test coverage across all modules
  - Extension activation and command registration tests
  - Validation engine tests with edge case coverage
  - Data loader tests for MITRE and connector modules
  - Conversion utility tests with complex scenario validation
- **Quality Assurance**: Enhanced development workflow
  - Automated linting and formatting in CI/CD pipeline
  - Comprehensive code review through test validation
  - Better debugging and troubleshooting capabilities

---

## [0.0.6] - 2025-06-25

### Added

- **Comprehensive Wiki Documentation**: Complete documentation overhaul with detailed guides
  - Rule Templates: Standard, Advanced, NRT, and Behavior Analytics templates
  - ARM Conversion: Conversion Overview, Configuration Options, Field Mapping, Naming Strategies, Bulk Process
  - Troubleshooting guides and best practices for all features
- **Enhanced ARM Template Conversion**: Improved field mapping and validation logic
- **Expanded Data Sets**:
  - Complete MITRE ATT&CK v16 framework data with all tactics and techniques
  - Comprehensive data connector definitions with 180+ connectors
- **New Rule Templates**:
  - Behavior Analytics Template for ML-based detection
  - Enhanced NRT Template with optimized configuration
- **Configuration Enhancements**:
  - Additional conversion options for enterprise scenarios
  - Better default values and validation

### Changed

- **Cleaned Package Configuration**: Removed redundant `activationEvents` to let VS Code auto-generate
- **Optimized Extension Packaging**: Improved `.vscodeignore` to reduce extension size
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
  - Output directory customization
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

- **Content-Based Rule Detection**: Revolutionary approach that automatically detects Sentinel rules by analyzing YAML content rather than filename patterns
  - Works with any YAML file containing 3+ Sentinel-specific fields
  - No special naming conventions required
  - Flexible file organization support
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
- **Extension Packaging**: Improved build process for consistent behavior across environments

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
  - YAML structure optimization

### Changed

- **Dynamic Data Loading**: Replaced hard-coded validation lists with dynamic loaders
- **Extensible Architecture**: Support for custom entity types and data connectors
- **Improved Error Handling**: Better fallback mechanisms and user feedback

### Fixed

- Validation accuracy for complex rule structures
- Performance issues with large rule files
- Memory usage optimization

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
  - Problems panel integration for centralized error reporting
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
| **0.0.7** | 2025-06-30 | Comprehensive testing, quality improvements, CI/CD enhancements |
| **0.0.6** | 2025-06-25 | Wiki documentation, enhanced conversion, expanded templates |
| **0.0.5** | 2025-06-24 | ARM to YAML conversion, bulk processing, naming strategies |
| **0.0.4** | 2025-06-24 | Content-based detection, repository migration, debugging |
| **0.0.3** | 2025-06-23 | Dynamic validation, import fixes, packaging improvements |
| **0.0.2** | 2025-01-22 | MITRE v16, configurable validation, professional formatting |
| **0.0.1** | 2025-01-21 | Initial release, basic validation, templates, VS Code integration |

---

## Migration Notes

### Upgrading from 0.0.6 to 0.0.7

- No breaking changes for end users
- Enhanced reliability through comprehensive testing
- Improved validation accuracy and error reporting
- Better performance and reduced memory usage
- Standardized code patterns may improve extension responsiveness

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