# CapaInstaller PowerPack Semantic Function Index

This document provides a comprehensive semantic index of all PowerPack functions with rich metadata to help you find exactly what you need. Each entry includes title, summary, keywords, usage context, and relevant examples.

**Navigation:** Jump to [File Operations](#-file-operations) | [Registry](#-registry-operations) | [MSI](#-msi-operations) | [CMS](#-cms-functions) | [System](#-system-functions) | [Services](#-service-management) | [Users](#-user-management) | [Shell](#-shell--execution) | [INI Files](#-ini-file-operations) | [Logging](#-job--logging) | [UI](#-user-input--ui) | [PowerShell](#-advanced-powershell) | [Documentation](#-overview--documentation)

**Master Keywords:** reference, functions, API, library, scripting, PowerShell, VBScript, CMS, CapaInstaller, automation, deployment, package management, registry, files, MSI, Windows Installer, system administration

---


## 📁 File Operations

Functions for working with files, folders, and file system operations.

---

### `$cs.File_CopyFile`

**Summary:** Copies a file from a source location to a destination location with optional overwrite capability. Essential for deploying configuration files, executables, or any file-based resources during package installation.

**Keywords:** copy file, file copy, duplicate file, replicate file, move file, file deployment, xcopy, robocopy alternative, copy with overwrite, file replication, deploy file, distribute file, copy executable, copy config, file transfer

**Use When:**
- Deploying application files to specific directories
- Backing up configuration files before modification
- Distributing custom files to system folders
- Copying executables or DLLs to installation directories
- Replicating files across different locations

**Reference:** [📖 Full Documentation](../reference/%24cs.File_CopyFile_20342578865.md)

**Related Examples:**
- [Install-Branding - Set Desktop Wallpaper](../examples/Install-Branding%20-%20Set%20Desktop%20Wallpaper-v1.0.ps1)

---

### `$cs.File_CopyTree`

**Summary:** Recursively copies an entire directory tree including all subdirectories and files from source to destination. Perfect for deploying complete application folders or data structures.

**Keywords:** copy directory, copy folder, recursive copy, copy tree, copy all files, copy subdirectories, directory replication, folder copy, xcopy tree, robocopy directory, copy folder structure, mass file copy, deploy folder, replicate directory

**Use When:**
- Deploying complete application folders
- Copying program files with complex directory structures
- Backing up entire folder hierarchies
- Migrating application data folders
- Distributing folder-based resources

**Reference:** [📖 Full Documentation](../reference/%24cs.File_CopyTree_20342578889.md)

---

### `$cs.File_CreateDir`

**Summary:** Creates a new directory at the specified path. Automatically creates parent directories if they don't exist (similar to mkdir -p).

**Keywords:** create directory, create folder, make directory, mkdir, new folder, create path, ensure directory, create subdirectory, make dir, folder creation, directory creation, create parent directories

**Use When:**
- Setting up application directories before installation
- Creating log folders
- Ensuring required directory structures exist
- Preparing paths for file operations
- Setting up temporary working directories

**Reference:** [📖 Full Documentation](../reference/%24cs.File_CreateDir_20342578913.md)

---

### `$cs.File_DelFile`

**Summary:** Deletes a specified file from the file system. Use for cleanup operations or removing obsolete files.

**Keywords:** delete file, remove file, del file, erase file, unlink file, file deletion, file removal, cleanup file, delete executable, remove config, purge file, eliminate file, file cleanup

**Use When:**
- Cleaning up temporary files after installation
- Removing obsolete configuration files
- Deleting old versions of files
- Uninstalling application files
- Clearing cache or temporary data

**Reference:** [📖 Full Documentation](../reference/%24cs.File_DelFile_20342578985.md)

---

### `$cs.File_DelTree`

**Summary:** Recursively deletes an entire directory tree including all subdirectories and files. Use with caution - this is a destructive operation.

**Keywords:** delete directory, remove folder, delete tree, recursive delete, rmdir, remove tree, delete all files, purge folder, erase directory, folder deletion, cleanup directory, delete subdirectories, remove folder tree

**Use When:**
- Uninstalling applications completely
- Cleaning up old installation directories
- Removing temporary folder structures
- Purging obsolete data folders
- Complete cleanup during uninstallation

**Reference:** [📖 Full Documentation](../reference/%24cs.File_DelTree_20342579009.md)

---

### `$cs.File_DelEmptyFolder`

**Summary:** Deletes a folder only if it is empty (contains no files or subdirectories). Safe cleanup operation that won't remove folders with content.

**Keywords:** delete empty folder, remove empty directory, cleanup empty, rmdir empty, remove vacant folder, delete if empty, safe folder delete, conditional folder removal

**Use When:**
- Cleanup operations that should preserve folders with content
- Safe removal of temporary directories
- Conditional folder cleanup
- Tidy up directory structures without risking data loss

**Reference:** [📖 Full Documentation](../reference/%24cs.File_DelEmptyFolder_20342578937.md)

---

### `$cs.File_ExistFile`

**Summary:** Checks if a file exists at the specified path. Returns boolean true/false. Essential for conditional logic based on file presence.

**Keywords:** file exists, check file, test file, file present, file check, verify file, test path, file detection, check if file exists, file validation, test file presence, does file exist

**Use When:**
- Conditional installation logic based on existing files
- Checking if prerequisites are installed
- Validating file deployments
- Preventing file overwrites
- Detecting installed applications by file presence

**Reference:** [📖 Full Documentation](../reference/%24cs.File_ExistFile_20342579057.md)

**Related Examples:**
- Most installation scripts use this for prerequisite checking

---

### `$cs.File_ExistDir`

**Summary:** Checks if a directory exists at the specified path. Returns boolean true/false. Use for validating folder structures.

**Keywords:** directory exists, folder exists, check directory, test folder, path exists, directory check, verify folder, test directory, folder validation, check if folder exists, directory detection

**Use When:**
- Checking if installation directories exist
- Validating paths before file operations
- Conditional folder creation
- Detecting installed applications by directory presence
- Prerequisite validation

**Reference:** [📖 Full Documentation](../reference/%24cs.File_ExistDir_20342579033.md)

---

### `$cs.File_FindFile`

**Summary:** Searches for files matching a pattern within a specified directory. Useful for locating files when exact names are unknown.

**Keywords:** search file, find file, locate file, file search, wildcard search, pattern match, file lookup, discover file, locate files, search pattern, find by name, file discovery

**Use When:**
- Locating log files with dynamic names
- Finding version-specific files
- Searching for configuration files
- Discovering installed files
- Wildcard-based file operations

**Reference:** [📖 Full Documentation](../reference/%24cs.File_FindFile_20342579081.md)

---

### `$cs.File_RenameFile`

**Summary:** Renames a file from the old name to a new name. Can be used for moving files within the same directory.

**Keywords:** rename file, move file, file rename, change filename, rename, mv command, file move, change file name, file renaming

**Use When:**
- Renaming files to match naming conventions
- Moving files within a directory
- Updating file names after deployment
- Backing up files with different names

**Reference:** [📖 Full Documentation](../reference/%24cs.File_RenameFile_20342579201.md)

---

### `$cs.File_RenameDir`

**Summary:** Renames a directory from the old name to a new name. Can be used for moving folders.

**Keywords:** rename directory, rename folder, move folder, directory rename, change folder name, folder renaming, mv directory

**Use When:**
- Renaming installation directories
- Moving folders to different locations
- Updating folder names to match standards
- Reorganizing directory structures

**Reference:** [📖 Full Documentation](../reference/%24cs.File_RenameDir_20342579177.md)

---

### `$cs.File_GetFileVersion`

**Summary:** Retrieves the file version information from an executable or DLL file. Returns version as a string (e.g., "1.2.3.4").

**Keywords:** get version, file version, exe version, dll version, version info, check version, version number, file info, version detection, get file version, read version, product version

**Use When:**
- Checking installed application versions
- Conditional installations based on file versions
- Detecting if updates are needed
- Validation of deployed files
- Version compliance checking

**Reference:** [📖 Full Documentation](../reference/%24cs.File_GetFileVersion_20342579105.md)

---

### `$cs.File_GetProductVersion`

**Summary:** Retrieves the product version information from an executable or DLL file. Similar to FileVersion but returns the product-level version.

**Keywords:** product version, get product version, version info, exe version, dll version, software version, application version, version check, version detection

**Use When:**
- Determining product versions for reporting
- Version-based installation decisions
- Compliance and audit requirements
- Validating software versions

**Reference:** [📖 Full Documentation](../reference/%24cs.File_GetProductVersion_20342579153.md)

---

### `$cs.File_GetFolderSize`

**Summary:** Calculates and returns the total size of a folder including all subdirectories and files. Returns size in bytes.

**Keywords:** folder size, directory size, disk space used, calculate size, get folder size, directory space, storage used, folder bytes, space calculation, disk usage

**Use When:**
- Checking available space before installation
- Calculating disk space requirements
- Monitoring folder sizes for cleanup
- Validating installation success
- Disk space management

**Reference:** [📖 Full Documentation](../reference/%24cs.File_GetFolderSize_20342579129.md)

---

### `$cs.File_AppendToFile`

**Summary:** Appends text content to the end of an existing file. Creates the file if it doesn't exist.

**Keywords:** append file, add to file, write append, append text, add line, append content, write to file, log to file, file append, add content

**Use When:**
- Adding entries to log files
- Appending configuration data
- Adding lines to text files
- Cumulative file updates
- Log aggregation

**Reference:** [📖 Full Documentation](../reference/%24cs.File_AppendToFile_20342578841.md)

---

### `$cs.File_DeleteLineInFile`

**Summary:** Deletes a specific line from a text file. Useful for removing configuration entries or cleaning up file content.

**Keywords:** delete line, remove line, edit file, delete text, remove content, file editing, line removal, text deletion, file modification

**Use When:**
- Removing specific configuration entries
- Cleaning up text files
- Editing configuration files
- Removing obsolete entries from files

**Reference:** [📖 Full Documentation](../reference/%24cs.File_DeleteLineInFile_20342578961.md)

---


## 🗃️ Registry Operations

Functions for reading and writing Windows registry keys and values. Essential for application configuration, Windows settings, and software detection.

---

### `$cs.Reg_CreateKey`

**Summary:** Creates a new registry key at the specified path. Creates parent keys if they don't exist. Essential for setting up registry structures before writing values.

**Keywords:** create registry key, create reg key, new registry key, make registry key, registry key creation, create HKLM key, create HKCU key, registry structure, create subkey, registry path creation

**Use When:**
- Setting up application-specific registry structures
- Preparing registry paths for configuration values
- Creating organizational registry hierarchies
- Ensuring registry keys exist before writing values

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_CreateKey_20342579540.md)

**Related Examples:**
- [Install-Branding - Set Desktop Wallpaper](../examples/Install-Branding%20-%20Set%20Desktop%20Wallpaper-v1.0.ps1)
- [Install-Disable Shutdown option in start menu](../examples/Install-Disable%20Shutdown%20option%20in%20start%20menu-v2025.07.ps1)

---

### `$cs.Reg_DeleteVariable`

**Summary:** Deletes a specific registry value (variable) from a registry key. The key itself remains intact, only the value is removed.

**Keywords:** delete registry value, remove registry value, delete reg value, registry value deletion, remove DWORD, delete string value, registry cleanup, delete registry variable, remove registry entry

**Use When:**
- Cleaning up obsolete registry values
- Removing application configuration entries
- Uninstalling registry-based settings
- Resetting registry values to defaults
- Registry cleanup operations

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_DeleteVariable_20342579564.md)

---

### `$cs.Reg_DelTree`

**Summary:** Recursively deletes a registry key and all its subkeys and values. Destructive operation - use with caution. Equivalent to reg delete with /f flag.

**Keywords:** delete registry key, remove registry key, delete registry tree, recursive registry delete, remove reg key, registry key deletion, purge registry, delete subkeys, registry cleanup, remove registry branch

**Use When:**
- Complete uninstallation of application registry data
- Removing entire registry branches
- Cleaning up obsolete registry structures
- Resetting application configurations completely
- Major registry cleanup operations

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_DelTree_20342579588.md)

---

### `$cs.Reg_EnumKey`

**Summary:** Enumerates (lists) all subkeys under a specified registry key. Returns an array of subkey names for iteration or checking.

**Keywords:** enumerate registry keys, list subkeys, get subkeys, registry enumeration, list registry keys, iterate registry keys, get registry children, registry key list, subkey enumeration

**Use When:**
- Discovering installed applications in registry
- Iterating through registry structures
- Finding software installations
- Dynamic registry processing
- Building lists of registry-based items

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_EnumKey_20342579612.md)

---

### `$cs.Reg_ExistKey`

**Summary:** Checks if a registry key exists at the specified path. Returns boolean true/false. Essential for conditional registry operations.

**Keywords:** registry key exists, check registry key, test registry key, registry key check, verify registry key, registry key validation, does registry key exist, key presence check

**Use When:**
- Detecting if applications are installed (via registry)
- Conditional registry operations
- Prerequisite validation
- Checking for existing configurations
- Application detection logic

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_ExistKey_20342579636.md)

---

### `$cs.Reg_ExistVariable`

**Summary:** Checks if a specific registry value (variable) exists within a registry key. Returns boolean true/false.

**Keywords:** registry value exists, check registry value, test registry value, registry variable check, verify registry value, value presence check, does value exist, registry value validation

**Use When:**
- Checking if specific settings are configured
- Conditional value operations
- Detecting application settings
- Validating configuration presence
- Prerequisite checking for values

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_ExistVariable_20342579660.md)

---

### `$cs.Reg_GetString`

**Summary:** Reads a string (REG_SZ) value from the registry and returns it. Most common registry read operation for text-based configurations.

**Keywords:** read registry string, get registry value, registry read, read REG_SZ, get string value, registry string read, read registry data, fetch registry value, registry value retrieval

**Use When:**
- Reading application configuration values
- Retrieving installation paths from registry
- Reading version strings
- Getting user or system settings
- Configuration detection

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_GetString_20342579756.md)

---

### `$cs.Reg_GetInteger`

**Summary:** Reads an integer/DWORD (REG_DWORD) value from the registry and returns it as a number. Used for numeric configurations and flags.

**Keywords:** read registry integer, get DWORD, read REG_DWORD, registry integer read, get numeric value, read registry number, fetch DWORD value, registry numeric read

**Use When:**
- Reading numeric configuration values
- Getting flag settings (0/1, enabled/disabled)
- Reading version numbers stored as integers
- Retrieving count or size values
- Numeric settings retrieval

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_GetInteger_20342579708.md)

---

### `$cs.Reg_GetExpandString`

**Summary:** Reads an expandable string (REG_EXPAND_SZ) value from registry. These values can contain environment variable references like %ProgramFiles% that get expanded.

**Keywords:** read expand string, get REG_EXPAND_SZ, read expandable string, registry expand read, environment variable registry, expandable string read

**Use When:**
- Reading paths with environment variables
- Getting system path configurations
- Reading values that reference %variables%
- Path configurations with dynamic expansion

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_GetExpandString_20342579684.md)

---

### `$cs.Reg_GetMultiString`

**Summary:** Reads a multi-string (REG_MULTI_SZ) value from registry. Returns an array of strings. Used for list-based configurations.

**Keywords:** read multi string, get REG_MULTI_SZ, read string array, registry multi string, read string list, registry array read, multi value read

**Use When:**
- Reading list-based configurations
- Getting multiple values from single entry
- Reading array-type registry data
- List configurations

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_GetMultiString_20342579732.md)

---

### `$cs.Reg_SetString`

**Summary:** Writes a string (REG_SZ) value to the registry. Creates the value if it doesn't exist, overwrites if it does. Most common registry write operation.

**Keywords:** set registry string, write registry value, create registry value, registry write, set REG_SZ, write string value, registry string write, create string value, registry configuration, set registry data

**Use When:**
- Configuring application settings
- Writing installation paths
- Setting text-based configurations
- Storing string values in registry
- Application configuration deployment

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_SetString_20342579876.md)

**Related Examples:**
- [Install-Branding - Set Desktop Wallpaper](../examples/Install-Branding%20-%20Set%20Desktop%20Wallpaper-v1.0.ps1)

---

### `$cs.Reg_SetDword`

**Summary:** Writes a DWORD (REG_DWORD) 32-bit integer value to the registry. Used for numeric configurations, flags, and settings.

**Keywords:** set DWORD, write DWORD, set registry integer, write REG_DWORD, create DWORD, registry numeric write, set integer value, registry number, set flag, registry DWORD write

**Use When:**
- Setting numeric configuration values
- Writing enabled/disabled flags (0/1)
- Configuring numeric settings
- Setting feature flags
- Numeric registry configurations

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_SetDword_20342579780.md)

---

### `$cs.Reg_SetQword`

**Summary:** Writes a QWORD (REG_QWORD) 64-bit integer value to the registry. Used for large numeric values that exceed DWORD range.

**Keywords:** set QWORD, write QWORD, set 64-bit value, write REG_QWORD, create QWORD, registry 64-bit, large integer registry, set large number

**Use When:**
- Setting large numeric values (over 4 billion)
- Writing 64-bit configurations
- Large size or count values
- Timestamp values in registry

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_SetQword_20342579852.md)

---

### `$cs.Reg_SetInteger`

**Summary:** Writes an integer value to the registry. Similar to SetDword but more generic. Use for numeric configurations.

**Keywords:** set integer, write integer, set registry number, registry integer write, set numeric value, write number value

**Use When:**
- Setting integer-based configurations
- Writing numeric settings
- Integer value configurations
- Numeric registry operations

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_SetInteger_20342579828.md)

---

### `$cs.Reg_SetExpandString`

**Summary:** Writes an expandable string (REG_EXPAND_SZ) value to registry. These values can contain environment variable references like %ProgramFiles%.

**Keywords:** set expand string, write REG_EXPAND_SZ, set expandable string, write expandable value, environment variable registry, expandable string write

**Use When:**
- Setting paths with environment variables
- Writing configurations with dynamic paths
- Storing values with %variable% references
- Path configurations needing expansion

**Reference:** [📖 Full Documentation](../reference/%24cs.Reg_SetExpandString_20342579804.md)

---


## 📦 MSI (Windows Installer) Operations

Functions for working with MSI files and Windows Installer products. Essential for MSI-based application detection and management.

---

### `$cs.MSI_GetProductCodeFromMSI`

**Summary:** Extracts the product code (GUID) from an MSI file without installing it. Returns the GUID that uniquely identifies the MSI product. Essential for detection and removal operations.

**Keywords:** MSI product code, get GUID, MSI GUID, product code extraction, MSI identifier, get product code, extract GUID from MSI, MSI product ID, Windows Installer GUID, unique product identifier, msi guid extraction

**Use When:**
- Getting product code for uninstall operations
- MSI-based application detection
- Building uninstall commands
- Identifying MSI products
- Pre-installation analysis of MSI files

**Reference:** [📖 Full Documentation](../reference/%24cs.MSI_GetProductCodeFromMSI_20342579420.md)

---

### `$cs.MSI_GetPropertyFromMSI`

**Summary:** Reads a specific property value from an MSI file without installing it. Properties include ProductName, ProductVersion, Manufacturer, etc.

**Keywords:** MSI properties, read MSI property, get MSI info, MSI metadata, MSI product name, MSI version, MSI manufacturer, extract MSI property, read MSI data, MSI information extraction

**Use When:**
- Reading MSI product information
- Getting product name or version from MSI
- MSI metadata extraction
- Pre-installation validation
- Building dynamic installation logic

**Reference:** [📖 Full Documentation](../reference/%24cs.MSI_GetPropertyFromMSI_20342579468.md)

---

### `$cs.MSI_GetPropertiesFromMSI`

**Summary:** Retrieves all properties from an MSI file as a collection. Returns comprehensive metadata about the MSI package.

**Keywords:** MSI all properties, get all MSI properties, MSI metadata collection, MSI info dump, complete MSI properties, MSI property list, full MSI information

**Use When:**
- Complete MSI analysis
- Extracting all MSI metadata
- Building detailed MSI reports
- Comprehensive pre-installation checks
- MSI package documentation

**Reference:** [📖 Full Documentation](../reference/%24cs.MSI_GetPropertiesFromMSI_20342579444.md)

---

### `$cs.MSI_IsMSIFileInstalled`

**Summary:** Checks if a specific MSI file is installed on the system by comparing the MSI file's product code with installed products. Returns boolean.

**Keywords:** check MSI installed, is MSI installed, MSI detection, check installed MSI, MSI installation check, verify MSI installed, detect MSI product, MSI presence check

**Use When:**
- Detecting if specific MSI version is installed
- Preventing reinstallation of same MSI
- Application detection logic
- Upgrade vs. fresh install decisions
- MSI-based prerequisite checking

**Reference:** [📖 Full Documentation](../reference/%24cs.MSI_IsMSIFileInstalled_20342579492.md)

---

### `$cs.MSI_IsMSIGuidInstalled`

**Summary:** Checks if a product with a specific GUID (product code) is installed on the system. Returns boolean. Fast detection method using Windows Installer API.

**Keywords:** check GUID installed, is product installed, GUID detection, check product code, MSI GUID check, product code detection, verify GUID installed, Windows Installer check

**Use When:**
- Fast application detection by GUID
- Checking if MSI product is installed
- Prerequisite validation
- Detection logic for upgrades
- Application presence verification

**Reference:** [📖 Full Documentation](../reference/%24cs.MSI_IsMSIGuidInstalled_20342579516.md)

---

## 🔧 CMS (CapaInstaller Management Server) Functions

Functions for interacting with the CapaInstaller Management Server. These functions enable dynamic package management, group operations, inventory reporting, and unit management directly from PowerPack scripts.

---

### Package Management Functions

#### `CMS_AddPackageToUnit`

**Summary:** Adds a specified package (by name and version) to the current unit (computer or user) on the CMS. The package will be scheduled for installation according to its deployment settings.

**Keywords:** add package, install package, deploy package, link package, add to unit, package deployment, package assignment, schedule package, CMS package, distribute package, assign package, package rollout

**Use When:**
- Dynamic package deployment based on conditions
- Installing additional packages from within a PowerPack
- Triggered installations based on inventory or detection
- Chaining package installations
- Conditional software deployment

**Reference:** [📖 Full Documentation](../reference/CMS_AddPackageToUnit_20342569356.md)

**Related Examples:**
- [Install-SDK - Add packages to BUs](../examples/Install-SDK%20-%20Add%20packages%20to%20BUs-v1.10.0.ps1)

---

#### `CMS_RemovePackageFromUnit`

**Summary:** Removes a package assignment from the current unit. The package will no longer be deployed or maintained on this unit.

**Keywords:** remove package, unassign package, delete package link, remove package assignment, unlink package, package removal, detach package, remove deployment

**Use When:**
- Removing obsolete package assignments
- Conditional package removal
- Cleanup operations
- Dynamic package management
- Removing unwanted packages

**Reference:** [📖 Full Documentation](../reference/CMS_RemovePackageFromUnit_20342570152.md)

**Related Examples:**
- [Install-SDK - Remove empty static groups](../examples/Install-SDK%20-%20Remove%20empty%20static%20groups-v1.10.0.ps1)

---

#### `CMS_UninstallPackageFromUnit`

**Summary:** Triggers the uninstallation of a package from the current unit by package name. Runs the package's uninstall script.

**Keywords:** uninstall package, remove software, package uninstall, trigger uninstall, execute uninstall, uninstall by name, software removal, package cleanup

**Use When:**
- Programmatically uninstalling software
- Conditional uninstallations
- Removing old versions before upgrade
- Cleanup scripts
- Software replacement scenarios

**Reference:** [📖 Full Documentation](../reference/CMS_UninstallPackageFromUnit_20342570538.md)

---

#### `CMS_UninstallPackageFromUnitById`

**Summary:** Triggers the uninstallation of a package from the current unit by package ID. Similar to UninstallPackageFromUnit but uses ID instead of name.

**Keywords:** uninstall by ID, remove by ID, package ID uninstall, uninstall package ID, ID-based uninstall, package removal by ID

**Use When:**
- Uninstalling packages when you have the ID
- More precise package identification
- Scripted uninstallations with IDs
- API-driven package removal

**Reference:** [📖 Full Documentation](../reference/CMS_UninstallPackageFromUnitById_20342570564.md)

---

#### `CMS_GetPackage`

**Summary:** Retrieves information about a specific package from the CMS, including its properties and metadata.

**Keywords:** get package info, package information, query package, package details, fetch package, package metadata, package properties

**Use When:**
- Querying package information
- Validating package existence
- Getting package metadata
- Building dynamic logic based on package info

**Reference:** [📖 Full Documentation](../reference/CMS_GetPackage_20342569650.md)

---

#### `CMS_GetPackageProperties`

**Summary:** Retrieves all properties of a specific package from the CMS. Returns detailed package metadata.

**Keywords:** package properties, get package details, package metadata, package attributes, package information, full package info

**Use When:**
- Detailed package analysis
- Reading package metadata
- Building reports
- Dynamic logic based on package properties

**Reference:** [📖 Full Documentation](../reference/CMS_GetPackageProperties_20342569670.md)

---

#### `CMS_GetPackageStatus`

**Summary:** Gets the current installation status of a package on the unit (installed, not installed, failed, etc.).

**Keywords:** package status, installation status, package state, check package status, get install status, package condition, deployment status

**Use When:**
- Checking if package installation succeeded
- Conditional logic based on package status
- Status reporting
- Validation of package deployments

**Reference:** [📖 Full Documentation](../reference/CMS_GetPackageStatus_20342569700.md)

---

#### `CMS_SetPackageStatusToInstalled`

**Summary:** Manually sets a package status to "installed" on the CMS. Useful for custom installation scenarios or fixing status issues.

**Keywords:** set installed status, mark installed, force installed status, set package status, mark as installed, status override

**Use When:**
- Custom installation workflows
- Marking packages as installed after manual operations
- Status correction
- Non-standard installation methods

**Reference:** [📖 Full Documentation](../reference/CMS_SetPackageStatusToInstalled_20342570418.md)

---

#### `CMS_SetPackageStatusToNotCompliant`

**Summary:** Sets a package status to "not compliant" on the CMS, indicating the package needs attention or reinstallation.

**Keywords:** set not compliant, mark non-compliant, compliance status, force rerun, trigger compliance check, mark for reinstall

**Use When:**
- Forcing package compliance checks
- Triggering reinstallations
- Marking packages for attention
- Compliance enforcement

**Reference:** [📖 Full Documentation](../reference/CMS_SetPackageStatusToNotCompliant_20342570452.md)

---

#### `CMS_ExistPackageOnManagementServer`

**Summary:** Checks if a specific package exists on the management server by name and version. Returns boolean.

**Keywords:** package exists, check package, verify package, package availability, package presence check, does package exist

**Use When:**
- Validating package existence before operations
- Conditional package operations
- Prerequisite checking
- Dynamic package logic

**Reference:** [📖 Full Documentation](../reference/CMS_ExistPackageOnManagementServer_20342569490.md)

---

#### `CMS_GetAdvertisedPackages`

**Summary:** Gets a list of all packages advertised/available to the current unit. Returns array of package objects.

**Keywords:** advertised packages, available packages, package list, get packages, unit packages, available software, advertised software

**Use When:**
- Listing available software
- Building software catalogs
- Discovery of available packages
- User choice installations

**Reference:** [📖 Full Documentation](../reference/CMS_GetAdvertisedPackages_20342569516.md)

---

#### `CMS_InstallAdvertisedPackage`

**Summary:** Installs a package that has been advertised to the unit. Allows user or script-initiated installations of available packages.

**Keywords:** install advertised, install available package, user install, self-service install, trigger advertised install, install from catalog

**Use When:**
- Self-service software installations
- User-initiated installations
- Installing from software catalog
- On-demand package installations

**Reference:** [📖 Full Documentation](../reference/CMS_InstallAdvertisedPackage_20342569806.md)

---

#### `CMS_IsPackageLinked`

**Summary:** Checks if a package is linked (assigned) to the current unit. Returns boolean.

**Keywords:** package linked, is package assigned, check package link, package assignment check, is package deployed, package connection check

**Use When:**
- Checking package assignments
- Validation before operations
- Conditional logic based on linkage
- Assignment verification

**Reference:** [📖 Full Documentation](../reference/CMS_IsPackageLinked_20342569840.md)

---

#### `CMS_IsPackageScheduleEnabled`

**Summary:** Checks if package scheduling is enabled for a package. Returns boolean.

**Keywords:** schedule enabled, check schedule, package schedule, scheduling status, is schedule active, schedule check

**Use When:**
- Validating scheduling configuration
- Conditional logic based on scheduling
- Schedule status checking
- Deployment validation

**Reference:** [📖 Full Documentation](../reference/CMS_IsPackageScheduleEnabled_20342569860.md)

---

#### `CMS_RerunPackage`

**Summary:** Forces a package to rerun on the unit, regardless of its current status. Useful for re-applying configurations or forcing reinstalls.

**Keywords:** rerun package, force rerun, reexecute package, run again, force reinstall, reapply package, package rerun, trigger rerun

**Use When:**
- Forcing package re-execution
- Reapplying configurations
- Troubleshooting package issues
- Resetting package state

**Reference:** [📖 Full Documentation](../reference/CMS_RerunPackage_20342570274.md)

---

#### `CMS_GetUninstallSource`

**Summary:** Gets the uninstall source/script for a package. Returns the uninstall command or script path.

**Keywords:** get uninstall script, uninstall source, uninstall command, package uninstall info, uninstall path, removal source

**Use When:**
- Getting package uninstall information
- Building custom uninstall logic
- Discovering removal methods
- Uninstall script analysis

**Reference:** [📖 Full Documentation](../reference/CMS_GetUninstallSource_20342569746.md)

---

### Group Management Functions

#### `CMS_AddComputerToStaticGroup`

**Summary:** Adds the current computer to a specified static group in CMS. Static groups are used for targeting deployments and organizing units.

**Keywords:** add to group, join group, add computer group, static group add, group membership, add to static group, group assignment, computer group, unit group

**Use When:**
- Dynamic group assignment based on conditions
- Self-organizing group membership
- Conditional group placement
- Automated group management
- Computer categorization

**Reference:** [📖 Full Documentation](../reference/CMS_AddComputerToStaticGroup_20342569229.md)

**Related Examples:**
- [Install-Security - Join Managed Static Groups](../examples/Install-Security%20-%20Join%20Managed%20Static%20Groups-v2.0.ps1)

---

#### `CMS_RemoveComputerFromStaticGroup`

**Summary:** Removes the current computer from a specified static group in CMS.

**Keywords:** remove from group, leave group, remove computer group, static group remove, group removal, unassign group, detach from group

**Use When:**
- Dynamic group removal based on conditions
- Cleanup operations
- Conditional group management
- Automated group membership management

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveComputerFromStaticGroup_20342570040.md)

---

#### `CMS_AddComputerToCalendarGroup`

**Summary:** Adds the current computer to a calendar group. Calendar groups are used for scheduled operations based on time windows.

**Keywords:** add calendar group, schedule group, add to calendar, calendar group membership, scheduling group, time-based group

**Use When:**
- Setting up scheduled deployment windows
- Time-based group management
- Maintenance window assignment
- Scheduled operation groups

**Reference:** [📖 Full Documentation](../reference/CMS_AddComputerToCalendarGroup_20342569113.md)

---

#### `CMS_RemoveComputerFromCalendarGroup`

**Summary:** Removes the current computer from a calendar group.

**Keywords:** remove calendar group, leave calendar group, calendar group removal, unassign calendar, remove from schedule group

**Use When:**
- Removing from scheduled operations
- Calendar group cleanup
- Changing maintenance windows
- Schedule group management

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveComputerFromCalendarGroup_20342569918.md)

---

#### `CMS_AddComputerToDepartmentGroup`

**Summary:** Adds the current computer to a department group. Department groups organize units by organizational structure.

**Keywords:** add department group, organizational group, add to department, department membership, organization group, structural group

**Use When:**
- Organizational unit management
- Department-based deployments
- Organizational structure alignment
- Department categorization

**Reference:** [📖 Full Documentation](../reference/CMS_AddComputerToDepartmentGroup_20342569147.md)

---

#### `CMS_RemoveComputerFromDepartmentGroup`

**Summary:** Removes the current computer from a department group.

**Keywords:** remove department group, leave department, department removal, unassign department, organizational removal

**Use When:**
- Department reorganization
- Removing organizational assignments
- Department cleanup
- Structural changes

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveComputerFromDepartmentGroup_20342569946.md)

---

#### `CMS_AddComputerToPowerSchemeGroup`

**Summary:** Adds the current computer to a power scheme group. Power scheme groups manage power management settings.

**Keywords:** add power group, power management group, power scheme, add to power group, energy management, power settings group

**Use When:**
- Power management configuration
- Energy policy deployment
- Power scheme assignments
- Green IT initiatives

**Reference:** [📖 Full Documentation](../reference/CMS_AddComputerToPowerSchemeGroup_20342569175.md)

---

#### `CMS_RemoveComputerFromPowerSchemeGroup`

**Summary:** Removes the current computer from a power scheme group.

**Keywords:** remove power group, power scheme removal, unassign power group, leave power management

**Use When:**
- Changing power management policies
- Power group cleanup
- Energy policy changes

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveComputerFromPowerSchemeGroup_20342569980.md)

---

#### `CMS_AddComputerToReinstallGroup`

**Summary:** Adds the current computer to a reinstall group. Units in reinstall groups are flagged for OS reinstallation.

**Keywords:** add reinstall group, mark for reinstall, reinstall flag, OS reinstall, reimage group, reimaging group, rebuild group

**Use When:**
- Flagging computers for OS reinstallation
- Triggering rebuild processes
- Reimaging workflows
- OS deployment scenarios

**Reference:** [📖 Full Documentation](../reference/CMS_AddComputerToReinstallGroup_20342569201.md)

---

#### `CMS_RemoveComputerFromReinstallGroup`

**Summary:** Removes the current computer from a reinstall group. Typically used after successful OS deployment.

**Keywords:** remove reinstall group, clear reinstall flag, unmark reinstall, remove from reimage, clear rebuild flag

**Use When:**
- Post-installation cleanup
- Clearing reinstall flags after completion
- Removing from rebuild queue

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveComputerFromReinstallGroup_20342570006.md)

**Related Examples:**
- [Install-OS Install - Unjoin Build Groups](../examples/Install-OS%20Install%20-%20Unjoin%20Build%20Groups-v2.0.ps1)

---

#### `CMS_AddUserToStaticGroup`

**Summary:** Adds the current user to a specified static group in CMS. Used for user-based targeting and organization.

**Keywords:** add user group, user static group, user group membership, add user to group, user assignment, user categorization

**Use When:**
- User-based group management
- User categorization
- User-targeted deployments
- Dynamic user group assignment

**Reference:** [📖 Full Documentation](../reference/CMS_AddUserToStaticGroup_20342569428.md)

---

#### `CMS_RemoveUserFromStaticGroup`

**Summary:** Removes the current user from a specified static group.

**Keywords:** remove user group, user group removal, leave user group, unassign user group, user group cleanup

**Use When:**
- User group cleanup
- Dynamic user group management
- User recategorization
- Removing user assignments

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveUserFromStaticGroup_20342570215.md)

---

#### `CMS_RemoveUserFromDepartmentGroup`

**Summary:** Removes the current user from a department group.

**Keywords:** remove user department, user department removal, unassign user department, leave user department

**Use When:**
- User department changes
- Organizational restructuring
- User department cleanup
- User reassignment

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveUserFromDepartmentGroup_20342570187.md)

---

#### `CMS_GetGroupMembership`

**Summary:** Gets all groups that the current unit (computer or user) is a member of. Returns array of group objects.

**Keywords:** get groups, group membership, list groups, unit groups, member of, group list, enumerate groups

**Use When:**
- Discovering unit's group memberships
- Conditional logic based on groups
- Group membership reporting
- Validation of group assignments

**Reference:** [📖 Full Documentation](../reference/CMS_GetGroupMembership_20342569592.md)

---

#### `CMS_AddUnitToWSUSUnAssignedGroup`

**Summary:** Adds the unit to the WSUS unassigned group. Used for Windows Update Services management.

**Keywords:** WSUS group, Windows Update group, WSUS unassigned, update management, WSUS membership, Windows Update management

**Use When:**
- WSUS configuration
- Windows Update management
- Update group assignment
- Patch management setup

**Reference:** [📖 Full Documentation](../reference/CMS_AddUnitToWSUSUnAssignedGroup_20342570613.md)

---

### Business Unit Management Functions

#### `CMS_AddUnitToBusinessUnit`

**Summary:** Adds the current unit to a specified business unit in CMS. Business units are top-level organizational containers for units and packages.

**Keywords:** add business unit, business unit assignment, move to BU, business unit membership, organizational unit, add to BU, BU assignment

**Use When:**
- Moving units between business units
- Organizational structure management
- Business unit assignment
- Multi-tenant configurations

**Reference:** [📖 Full Documentation](../reference/CMS_AddUnitToBusinessUnit_20342569397.md)

**Related Examples:**
- [Install-SDK - Add packages to BUs](../examples/Install-SDK%20-%20Add%20packages%20to%20BUs-v1.10.0.ps1)

---

#### `CMS_GetContainer`

**Summary:** Gets information about the container (organizational structure) that the unit belongs to. Returns container properties.

**Keywords:** get container, container info, organizational container, get OU, organizational unit info, container properties

**Use When:**
- Discovering unit's organizational placement
- Container-based conditional logic
- Organizational reporting
- Structure validation

**Reference:** [📖 Full Documentation](../reference/CMS_GetContainer_20342569548.md)

---

### Inventory Management Functions

#### `CMS_AddCustomInventory`

**Summary:** Adds custom inventory data to the unit in CMS. Allows reporting any custom key-value data to the CMS database for tracking and reporting.

**Keywords:** custom inventory, add inventory, inventory data, custom data, unit data, reporting data, inventory reporting, custom tracking, add custom data

**Use When:**
- Reporting custom hardware information
- Tracking custom software data
- Adding business-specific inventory
- Custom compliance reporting
- Extended inventory data

**Reference:** [📖 Full Documentation](../reference/CMS_AddCustomInventory_20342569260.md)

**Related Examples:**
- [Install-Custom Inventory - HP](../examples/Install-Custom%20Inventory%20-%20HP%201.8.1-v1.0.ps1)
- [Install-Custom Inventory - Secure Boot Certificates](../examples/Install-Custom%20Inventory%20-%20Secure%20Boot%20Certificates-v2025.09.ps1)

---

#### `CMS_RemoveCustomInventory`

**Summary:** Removes custom inventory data from the unit in CMS. Cleans up previously reported custom data.

**Keywords:** remove inventory, delete inventory, clear inventory data, inventory cleanup, remove custom data, delete inventory data

**Use When:**
- Cleaning up obsolete inventory data
- Removing old custom inventory entries
- Inventory data maintenance
- Data cleanup operations

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveCustomInventory_20342570068.md)

---

#### `CMS_AddCustomUserInventory`

**Summary:** Adds custom inventory data specific to the current user in CMS. User-level custom data tracking.

**Keywords:** user inventory, custom user data, user tracking, user-specific inventory, add user data, user reporting, custom user inventory

**Use When:**
- Tracking user-specific data
- User compliance reporting
- User preference tracking
- User-level custom reporting

**Reference:** [📖 Full Documentation](../reference/CMS_AddCustomUserInventory_20342569292.md)

---

#### `CMS_RemoveCustomUserInventory`

**Summary:** Removes custom user inventory data from CMS.

**Keywords:** remove user inventory, delete user data, clear user inventory, user inventory cleanup, remove user tracking

**Use When:**
- Cleaning up user inventory data
- Removing obsolete user data
- User data maintenance
- User inventory cleanup

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveCustomUserInventory_20342570094.md)

---

#### `CMS_AddHardwareInventory`

**Summary:** Adds hardware inventory data to the unit in CMS. Reports hardware-specific information to the CMS database.

**Keywords:** hardware inventory, add hardware, hardware data, hardware reporting, system inventory, hardware tracking, device inventory

**Use When:**
- Reporting custom hardware information
- Extended hardware inventory
- Hardware tracking
- Asset management data

**Reference:** [📖 Full Documentation](../reference/CMS_AddHardwareInventory_20342569324.md)

---

#### `CMS_RemoveHardwareInventory`

**Summary:** Removes hardware inventory data from the unit in CMS.

**Keywords:** remove hardware inventory, delete hardware data, clear hardware inventory, hardware cleanup, remove device data

**Use When:**
- Cleaning up hardware inventory
- Removing obsolete hardware data
- Hardware data maintenance

**Reference:** [📖 Full Documentation](../reference/CMS_RemoveHardwareInventory_20342570126.md)

---

#### `CMS_GetInventory`

**Summary:** Retrieves inventory information from CMS for the current unit. Returns inventory data collection.

**Keywords:** get inventory, retrieve inventory, inventory data, fetch inventory, inventory information, read inventory

**Use When:**
- Reading existing inventory data
- Conditional logic based on inventory
- Inventory validation
- Data-driven decisions

**Reference:** [📖 Full Documentation](../reference/CMS_GetInventory_20342569626.md)

---

### Agent & Job Management Functions

#### `CMS_RunSystemAgent`

**Summary:** Triggers the CMS system agent to run immediately on the unit. Forces an agent execution cycle outside of normal schedule.

**Keywords:** run agent, trigger agent, agent run, execute agent, system agent, force agent run, agent execution, run CMS agent

**Use When:**
- Forcing immediate policy updates
- Triggering deployments immediately
- Testing agent functionality
- Immediate compliance checks
- Manual agent execution

**Reference:** [📖 Full Documentation](../reference/CMS_RunSystemAgent_20342570300.md)

---

#### `CMS_RunUserAgent`

**Summary:** Triggers the CMS user agent to run immediately for the current user. Forces user agent execution.

**Keywords:** run user agent, trigger user agent, user agent run, execute user agent, force user agent, user agent execution

**Use When:**
- Forcing user-level deployments
- Immediate user policy updates
- User agent testing
- User-specific operations

**Reference:** [📖 Full Documentation](../reference/CMS_RunUserAgent_20342570336.md)

---

#### `CMS_RerunAgent`

**Summary:** Forces the CMS agent to rerun on the unit. Similar to RunSystemAgent but may have different behavior.

**Keywords:** rerun agent, agent rerun, force agent rerun, agent restart, agent re-execution, rerun CMS agent

**Use When:**
- Forcing agent to re-evaluate conditions
- Troubleshooting agent issues
- Immediate policy refresh
- Agent testing

**Reference:** [📖 Full Documentation](../reference/CMS_RerunAgent_20342570249.md)

---

#### `CMS_JobRetryLater`

**Summary:** Instructs the current job to retry later. Used for graceful handling of temporary failures or conditions not yet met.

**Keywords:** retry job, postpone job, defer job, job retry, schedule retry, try again later, job postpone, delayed execution

**Use When:**
- Handling temporary failure conditions
- Waiting for prerequisites
- Deferred installations
- Time-sensitive operations
- Graceful failure handling

**Reference:** [📖 Full Documentation](../reference/CMS_JobRetryLater_20342569886.md)

---

#### `CMS_DefineEndUserCancellation`

**Summary:** Configures end-user cancellation behavior for the current job. Allows or prevents users from canceling the installation.

**Keywords:** user cancellation, cancel button, user cancel, prevent cancel, allow cancel, end-user control, cancellation behavior, user interaction

**Use When:**
- Configuring user interaction options
- Critical installations that shouldn't be canceled
- User-friendly installations allowing cancellation
- Controlling user experience

**Reference:** [📖 Full Documentation](../reference/CMS_DefineEndUserCancellation_20342569462.md)

---

#### `CMS_IncrementSessionID`

**Summary:** Increments the session ID for the current job. Used in complex multi-step operations to track execution phases.

**Keywords:** session ID, increment session, job session, execution phase, session tracking, multi-step job, phase tracking

**Use When:**
- Multi-phase installations
- Tracking complex operations
- Session management
- Execution flow control

**Reference:** [📖 Full Documentation](../reference/CMS_IncrementSessionID_20342569772.md)

---

### Unit Properties & Configuration Functions

#### `CMS_GetProperty`

**Summary:** Retrieves a property value from the unit's properties in CMS. Properties include custom fields and standard attributes.

**Keywords:** get property, unit property, read property, get attribute, unit attribute, property value, fetch property, unit data

**Use When:**
- Reading unit-specific properties
- Conditional logic based on properties
- Configuration retrieval
- Data-driven operations

**Reference:** [📖 Full Documentation](../reference/CMS_GetProperty_20342569726.md)

---

#### `CMS_GetDeploymentTemplateVariable`

**Summary:** Retrieves a variable value from a deployment template. Templates can contain custom variables for dynamic installations.

**Keywords:** template variable, deployment variable, get template var, template data, deployment data, template value, variable retrieval

**Use When:**
- Reading template-specific variables
- Dynamic installations using templates
- Template-driven logic
- Parameterized deployments

**Reference:** [📖 Full Documentation](../reference/CMS_GetDeploymentTemplateVariable_20342569574.md)

---

### UI Color Scheme Functions

#### `CMS_ActivateAlternativeColorScheme`

**Summary:** Activates an alternative color scheme for the CMS user interface. Used for visual customization of deployment UI.

**Keywords:** color scheme, UI colors, alternative colors, theme, UI theme, visual customization, color customization, branding

**Use When:**
- Branding CMS UI
- Visual differentiation of environments
- Custom color schemes
- UI customization

**Reference:** [📖 Full Documentation](../reference/CMS_ActivateAlternativeColorScheme_20342569086.md)

---

#### `CMS_UseAlternativeColorSchemeAt`

**Summary:** Schedules alternative color scheme activation at a specific time. Time-based UI customization.

**Keywords:** scheduled colors, time-based colors, color schedule, scheduled theme, timed color scheme, scheduled UI change

**Use When:**
- Time-based UI changes
- Scheduled branding changes
- Event-based color schemes
- Dynamic UI customization

**Reference:** [📖 Full Documentation](../reference/CMS_UseAlternativeColorSchemeAt_20342570586.md)

---

#### `CMS_SetBorderColor`

**Summary:** Sets the border color for the CMS UI elements. Part of UI customization functions.

**Keywords:** border color, UI border, border customization, border style, UI styling, border appearance

**Use When:**
- Customizing CMS UI appearance
- Branding requirements
- Visual customization
- UI styling

**Reference:** [📖 Full Documentation](../reference/CMS_SetBorderColor_20342570360.md)

---

#### `CMS_SetBottomColor`

**Summary:** Sets the bottom color for CMS UI elements. Part of UI gradient or section customization.

**Keywords:** bottom color, UI bottom, bottom section color, gradient color, UI styling, bottom appearance

**Use When:**
- UI gradient customization
- Section color styling
- Visual branding
- UI appearance customization

**Reference:** [📖 Full Documentation](../reference/CMS_SetBottomColor_20342570389.md)

---

#### `CMS_SetTopColor`

**Summary:** Sets the top color for CMS UI elements. Part of UI gradient or section customization.

**Keywords:** top color, UI top, top section color, gradient color, header color, UI styling, top appearance

**Use When:**
- Header color customization
- UI gradient styling
- Top section branding
- Visual customization

**Reference:** [📖 Full Documentation](../reference/CMS_SetTopColor_20342570509.md)

---

#### `CMS_SetTextColor`

**Summary:** Sets the text color for CMS UI elements. Controls text appearance in the UI.

**Keywords:** text color, font color, text styling, UI text, text appearance, font styling, text customization

**Use When:**
- Text readability adjustments
- Branding text colors
- UI text customization
- Accessibility improvements

**Reference:** [📖 Full Documentation](../reference/CMS_SetTextColor_20342570486.md)

---


## 🖥️ System Functions

Functions for system-level operations including process management, disk space monitoring, sleep operations, and user session detection.

---

### `$cs.Sys_ExistProcess`

**Summary:** Checks if a specific process is currently running on the system by process name. Returns boolean true/false.

**Keywords:** check process, process exists, process running, detect process, process check, is process running, find process, process detection, process validation, running process, process presence

**Use When:**
- Checking if an application is running before installation
- Detecting conflicting processes
- Validation before software operations
- Process-based conditional logic
- Waiting for processes to start

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_ExistProcess_20342580020.md)

---

### `$cs.Sys_KillProcess`

**Summary:** Terminates a running process by process name. Forcefully stops the specified process. Use with caution as it may cause data loss.

**Keywords:** kill process, terminate process, stop process, end process, force close, process termination, end task, kill application, stop application, process kill, force quit, terminate app

**Use When:**
- Closing applications before installation
- Terminating hung processes
- Forcing application closure
- Pre-installation cleanup
- Resolving process conflicts

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_KillProcess_20342580116.md)

---

### `$cs.Sys_WaitForProcess`

**Summary:** Waits for a specific process to complete (exit) before continuing script execution. Blocks execution until the process ends.

**Keywords:** wait for process, wait for completion, wait for exit, process wait, wait until done, wait for finish, process completion, wait for end, synchronous wait, block until exit

**Use When:**
- Waiting for installers to complete
- Sequential installation steps
- Ensuring process completion before next step
- Synchronizing with external processes
- Installation chaining

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_WaitForProcess_20342580164.md)

---

### `$cs.Sys_WaitForProcessToExist`

**Summary:** Waits for a specific process to start (exist) before continuing. Blocks execution until the process appears in the process list.

**Keywords:** wait for start, wait for process start, wait until running, wait for launch, process start wait, wait for application, wait for exe, wait until exists

**Use When:**
- Waiting for application launches
- Detecting when installations start
- Synchronizing with launched processes
- Ensuring processes have started
- Installation monitoring

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_WaitForProcessToExist_20342580188.md)

---

### `$cs.Sys_GetFreeDiskSpace`

**Summary:** Returns the amount of free disk space available on a specified drive in bytes. Use for space validation before operations.

**Keywords:** free disk space, available space, disk space, free space, drive space, storage available, disk available, check space, free bytes, available storage, disk capacity

**Use When:**
- Validating disk space before installation
- Checking space requirements
- Disk space monitoring
- Pre-installation validation
- Storage capacity checks

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_GetFreeDiskSpace_20342580044.md)

---

### `$cs.Sys_IsMinimumRequiredDiskspaceAvailable`

**Summary:** Checks if a minimum required amount of disk space is available on a specified drive. Returns boolean. Convenient for space validation.

**Keywords:** minimum space check, required space, check minimum space, space requirement, disk space requirement, minimum disk space, space validation, storage requirement, enough space

**Use When:**
- Validating installation requirements
- Prerequisite space checking
- Preventing failed installations due to space
- Storage requirement validation
- Space-based conditional logic

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_IsMinimumRequiredDiskspaceAvailable_20342580068.md)

---

### `$cs.Sys_isUserLoggedOn`

**Summary:** Checks if a user is currently logged on to the system. Returns boolean. Useful for determining if user-context operations are possible.

**Keywords:** user logged on, user session, user logged in, check logged in, user present, active user, user session check, logged in user, interactive user, user presence

**Use When:**
- Checking for active user sessions
- User-context installations
- Determining installation timing
- User-specific operations
- Interactive vs. silent installations

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_isUserLoggedOn_20342580092.md)

---

### `$cs.Sys_Sleep`

**Summary:** Pauses script execution for a specified number of seconds. Use for adding delays or waiting periods in scripts.

**Keywords:** sleep, wait, delay, pause, timeout, wait seconds, script pause, execution delay, wait time, delay seconds, pause execution, wait period

**Use When:**
- Adding delays between operations
- Waiting for services to start
- Timing-based operations
- Allowing time for processes to initialize
- Controlled execution pacing

**Reference:** [📖 Full Documentation](../reference/%24cs.Sys_Sleep_20342580140.md)

---

## ⚙️ Service Management

Functions for managing Windows services including checking service existence, starting, and stopping services.

---

### `$cs.Service_Exist`

**Summary:** Checks if a Windows service exists on the system by service name. Returns boolean true/false.

**Keywords:** service exists, check service, service present, service detection, does service exist, find service, service validation, service check, service presence, verify service

**Use When:**
- Checking if a service is installed
- Service-based prerequisite validation
- Detecting installed components
- Conditional service operations
- Service presence validation

**Reference:** [📖 Full Documentation](../reference/%24cs.Service_Exist_20342579900.md)

---

### `$cs.Service_Start`

**Summary:** Starts a Windows service by service name. Returns result of the start operation.

**Keywords:** start service, service start, launch service, run service, start Windows service, service startup, activate service, start service command, service start operation

**Use When:**
- Starting services after installation
- Activating disabled services
- Service startup operations
- Post-installation service configuration
- Service initialization

**Reference:** [📖 Full Documentation](../reference/%24cs.Service_Start_20342579924.md)

---

### `$cs.Service_Stop`

**Summary:** Stops a running Windows service by service name. Returns result of the stop operation.

**Keywords:** stop service, service stop, halt service, service shutdown, stop Windows service, deactivate service, end service, service stop operation, service termination

**Use When:**
- Stopping services before uninstallation
- Service maintenance operations
- Preparing for service updates
- Pre-installation service stops
- Service deactivation

**Reference:** [📖 Full Documentation](../reference/%24cs.Service_Stop_20342579948.md)

---

## 🔐 User Management

Functions for managing local Windows user accounts and group memberships. Essential for user account provisioning and local security management.

---

### `$cs.UsrMgr_CreateLocalUser`

**Summary:** Creates a new local user account on the Windows system with specified username and password. Returns boolean success/failure.

**Keywords:** create user, new user, create account, add user, local user creation, user account creation, create local account, new local user, add local user, user provisioning

**Use When:**
- Creating local administrative accounts
- User account provisioning
- Setting up service accounts
- Local user management
- Account creation during deployment

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_CreateLocalUser_20342580260.md)

---

### `$cs.UsrMgr_DeleteLocalUserAccount`

**Summary:** Deletes a local user account from the Windows system by username. Permanently removes the user account.

**Keywords:** delete user, remove user, delete account, remove account, delete local user, user deletion, account removal, remove local account, user account deletion

**Use When:**
- Removing obsolete user accounts
- Cleanup operations
- User account management
- Security cleanup
- Account deprovisioning

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_DeleteLocalUserAccount_20342580284.md)

---

### `$cs.UsrMgr_ExistLocalUserAccount`

**Summary:** Checks if a local user account exists on the system by username. Returns boolean true/false.

**Keywords:** user exists, check user, user account exists, account exists, check local user, verify user, user presence, does user exist, user validation, account check

**Use When:**
- Checking if user accounts exist
- Prerequisite validation
- Conditional user operations
- User account detection
- Avoiding duplicate user creation

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_ExistLocalUserAccount_20342580332.md)

---

### `$cs.UsrMgr_ChangePassword`

**Summary:** Changes the password for a local user account. Updates user password to a new value.

**Keywords:** change password, reset password, update password, set password, password change, password reset, modify password, user password, password update

**Use When:**
- Updating user passwords
- Password reset operations
- Security compliance
- Password management
- Account maintenance

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_ChangePassword_20342580236.md)

**Related Examples:**
- [Install-Security - Set Local Admin Password](../examples/Install-Security%20-%20Set%20Local%20Admin%20Password-v1.0.ps1)

---

### `$cs.UsrMgr_AddUserToLocalGroup`

**Summary:** Adds a user account to a local Windows group (e.g., Administrators, Users). Grants group-based permissions.

**Keywords:** add to group, add user to group, group membership, add to administrators, add to local group, group assignment, user group, local group membership, grant group access

**Use When:**
- Granting administrative privileges
- Adding users to specific groups
- Permission management
- User access control
- Group-based security configuration

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_AddUserToLocalGroup_20342580212.md)

---

### `$cs.UsrMgr_RemoveUserFromLocalGroup`

**Summary:** Removes a user account from a local Windows group. Revokes group-based permissions.

**Keywords:** remove from group, remove user from group, revoke group, remove from administrators, group removal, user group removal, revoke group access, group membership removal

**Use When:**
- Removing administrative privileges
- Revoking group memberships
- Permission cleanup
- Security hardening
- Access control management

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_RemoveUserFromLocalGroup_20342580380.md)

---

### `$cs.UsrMgr_EnumMembersOfLocalGroup`

**Summary:** Enumerates (lists) all members of a local Windows group. Returns array of user accounts in the group.

**Keywords:** list group members, enumerate group, group members, list users in group, get group members, group membership list, enumerate users, list group users

**Use When:**
- Auditing group memberships
- Discovering group members
- Security audits
- Access control reviews
- Group membership reports

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_EnumMembersOfLocalGroup_20342580308.md)

---

### `$cs.UsrMgr_GetNameBySid`

**Summary:** Converts a Windows Security Identifier (SID) to a username. Returns the account name for a given SID.

**Keywords:** SID to name, get username, SID lookup, convert SID, SID resolution, username from SID, account name, SID translation, resolve SID

**Use When:**
- Converting SIDs to readable names
- User account resolution
- Security identifier lookup
- Account identification
- Security auditing

**Reference:** [📖 Full Documentation](../reference/%24cs.UsrMgr_GetNameBySid_20342580356.md)

---

## 🚀 Shell & Execution

Functions for executing external commands, programs, and scripts. Essential for running installers, command-line tools, and batch operations.

---

### `$cs.Shell_Execute`

**Summary:** Executes a shell command or program and waits for completion. Returns exit code. Core function for running external executables.

**Keywords:** execute command, run command, shell execute, run program, execute exe, run executable, command execution, shell command, run installer, execute script, run batch, execute process

**Use When:**
- Running installers (EXE, MSI with msiexec)
- Executing command-line tools
- Running batch files
- Executing external programs
- Command-line operations

**Reference:** [📖 Full Documentation](../reference/%24cs.Shell_Execute_20342579972.md)

---

### `$cs.Shell_ExecuteWithTimeout`

**Summary:** Executes a command with a specified timeout. Terminates the process if it exceeds the timeout period. Returns exit code or timeout indicator.

**Keywords:** execute with timeout, command timeout, timed execution, timeout execution, run with timeout, limited execution time, timeout command, execute with limit, kill on timeout

**Use When:**
- Running potentially long-running commands
- Preventing hung installations
- Time-limited operations
- Controlled execution with failsafe
- Operations that might hang

**Reference:** [📖 Full Documentation](../reference/%24cs.Shell_ExecuteWithTimeout_20342579996.md)

---

## 📝 INI File Operations

Functions for reading and writing INI (initialization) configuration files. Common for legacy application configurations.

---

### `$cs.Ini_ReadEntry`

**Summary:** Reads a value from an INI file given the section and key name. Returns the value as a string.

**Keywords:** read INI, INI file read, read config, INI value, get INI entry, read INI value, config file read, INI parser, read configuration, get INI setting

**Use When:**
- Reading application configuration files
- Loading INI-based settings
- Configuration discovery
- Reading legacy config files
- Extracting INI values

**Reference:** [📖 Full Documentation](../reference/%24cs.Ini_ReadEntry_20342579225.md)

---

### `$cs.Ini_WriteEntry`

**Summary:** Writes a value to an INI file in a specified section with a given key name. Creates section/key if they don't exist.

**Keywords:** write INI, INI file write, write config, set INI value, INI entry write, config file write, update INI, set INI setting, INI configuration, modify INI

**Use When:**
- Configuring applications via INI files
- Writing application settings
- Creating INI configurations
- Updating INI-based configs
- Legacy application configuration

**Reference:** [📖 Full Documentation](../reference/%24cs.Ini_WriteEntry_20342579249.md)

---

## 📋 Job & Logging Functions

Functions for managing PowerPack job execution, logging operations, and system reboot operations. Essential for tracking installations and controlling execution flow.

---

### `$cs.Job_WriteLog`

**Summary:** Writes a message to the PowerPack job log. Essential for debugging, tracking progress, and documenting installation steps.

**Keywords:** write log, log message, logging, write to log, log entry, job log, log output, log write, add log, create log entry, log text, log information

**Use When:**
- Logging installation steps
- Documenting operations
- Debugging PowerPacks
- Creating audit trails
- Progress tracking
- Error logging

**Reference:** [📖 Full Documentation](../reference/%24cs.Job_WriteLog_20342579372.md)

---

### `$cs.Job_EnableLog`

**Summary:** Enables job logging. Activates log writing if it has been disabled. Logging is typically enabled by default.

**Keywords:** enable logging, activate log, turn on logging, start logging, logging enable, activate logging, log activation

**Use When:**
- Re-enabling logging after disabling
- Conditional logging activation
- Logging control
- Debug mode activation

**Reference:** [📖 Full Documentation](../reference/%24cs.Job_EnableLog_20342579297.md)

---

### `$cs.Job_DisableLog`

**Summary:** Disables job logging. Stops log writing for operations where logging is not desired (e.g., sensitive operations).

**Keywords:** disable logging, deactivate log, turn off logging, stop logging, logging disable, suppress logging, log suppression

**Use When:**
- Disabling logging for sensitive operations
- Reducing log verbosity
- Performance optimization
- Suppressing log output

**Reference:** [📖 Full Documentation](../reference/%24cs.Job_DisableLog_20342579273.md)

---

### `$cs.Log_SectionHeader`

**Summary:** Writes a formatted section header to the log. Useful for organizing log output into clear sections.

**Keywords:** log header, section header, log section, log separator, log divider, section marker, log formatting, log organization, header text

**Use When:**
- Organizing log output
- Creating clear log sections
- Improving log readability
- Structuring installation logs
- Log formatting

**Reference:** [📖 Full Documentation](../reference/%24cs.Log_SectionHeader_20342579396.md)

---

### `$cs.Job_Start`

**Summary:** Starts or initializes a job. Used at the beginning of PowerPack execution to set up the job context.

**Keywords:** start job, initialize job, job start, begin job, job initialization, job startup, start execution, begin execution

**Use When:**
- Job initialization
- Starting PowerPack execution
- Setting up job context
- Beginning installation operations

**Reference:** [📖 Full Documentation](../reference/%24cs.Job_Start_20342579345.md)

---

### `$cs.Job_RebootWS`

**Summary:** Triggers a system reboot. Reboots the workstation after installation operations. Can be configured for immediate or delayed reboot.

**Keywords:** reboot, restart, reboot computer, restart computer, system reboot, workstation reboot, restart system, reboot PC, restart PC, system restart, reboot machine

**Use When:**
- Completing installations requiring reboot
- Post-installation restarts
- Applying system changes
- Finishing driver installations
- Completing OS updates

**Reference:** [📖 Full Documentation](../reference/%24cs.Job_RebootWS_20342579321.md)

**Related Examples:**
- [Install-OS - Reboot](../examples/Install-OS%20-%20Reboot-v1.0.ps1)

---

## 💬 User Input & UI Functions

Functions for displaying messages and dialogs to users. Essential for user interaction and feedback during installations.

---

### `$InputObject.ShowMessageBox`

**Summary:** Displays a message box dialog to the user with customizable text, buttons, and icons. Returns user's button selection.

**Keywords:** message box, show message, dialog box, popup message, user prompt, show dialog, display message, user message, popup dialog, message prompt, user notification, alert box

**Use When:**
- Displaying information to users
- Getting user confirmation
- Showing warnings or errors
- User prompts for choices
- Interactive installations
- User feedback and notifications

**Reference:** [📖 Full Documentation](../reference/%24InputObject.ShowMessageBox_20342580404.md)

---

## 🔧 Advanced PowerShell Functions

PowerShell-specific advanced functions for script control and execution context management.

---

### `Exit-PSScript`

**Summary:** Exits a PowerShell script with a specified exit code. Properly terminates script execution with return value for CMS.

**Keywords:** exit script, script exit, exit code, terminate script, script termination, exit PowerShell, script end, exit with code, script return, stop script

**Use When:**
- Exiting scripts with specific exit codes
- Returning success/failure codes to CMS
- Early script termination
- Error handling with exit codes
- Controlled script exit

**Reference:** [📖 Full Documentation](../reference/Exit-PSScript_20342580435.md)

---

### `Invoke-RunAsLoggedOnUser`

**Summary:** Executes a script block or command in the context of the currently logged-on user rather than SYSTEM context. Essential for user-specific operations.

**Keywords:** run as user, user context, logged on user, impersonate user, user session, run in user context, execute as user, user execution, user impersonation, interactive user context

**Use When:**
- Configuring user-specific settings
- User profile modifications
- Running user-context applications
- User-level configurations
- Operations requiring user privileges
- User desktop interactions

**Reference:** [📖 Full Documentation](../reference/Invoke-RunAsLoggedOnUser_20342580461.md)

---

## 📚 Overview & General Documentation

High-level documentation pages providing conceptual overviews, reference collections, and error code listings.

---

### PowerPacks Overview

**Summary:** Main overview page for PowerPacks including concepts, tips, examples, and general PowerPacks documentation. Entry point for understanding PowerPacks.

**Keywords:** PowerPacks overview, PowerPacks intro, PowerPacks documentation, PowerPacks guide, what are PowerPacks, PowerPacks concepts, PowerPacks help

**Use When:**
- Learning about PowerPacks
- Understanding PowerPacks concepts
- Getting started with PowerPacks
- Finding PowerPacks examples
- General PowerPacks reference

**Reference:** [📖 Full Documentation](../reference/PowerPacks_20342580485.md)

---

### CMS Functions Overview

**Summary:** Overview page listing all CMS (CapaInstaller Management Server) functions. Central reference for CMS-related operations.

**Keywords:** CMS functions, CMS overview, CMS reference, management server functions, CMS operations, CMS API, CMS function list

**Use When:**
- Discovering CMS functions
- CMS function reference
- Understanding CMS capabilities
- Finding CMS operations
- CMS development reference

**Reference:** [📖 Full Documentation](../reference/CMS-Functions_20342569060.md)

---

### PowerShell CMS Functions

**Summary:** PowerShell-specific implementations and documentation for CMS functions. PowerShell syntax and usage for CMS operations.

**Keywords:** PowerShell CMS, PS CMS functions, PowerShell management server, PS CMS syntax, PowerShell CMS operations, CMS PowerShell guide

**Use When:**
- Using CMS functions in PowerShell
- PowerShell-specific CMS syntax
- PS CMS examples
- PowerShell CMS development

**Reference:** [📖 Full Documentation](../reference/PowerShell-CMS-Functions_20342578812.md)

---

### PowerShell Scripting Library

**Summary:** Complete reference for the PowerShell scripting library including all $cs functions. Comprehensive function documentation.

**Keywords:** scripting library, PS library, PowerShell library, $cs functions, script functions, PowerShell reference, scripting reference, function library

**Use When:**
- Finding scripting functions
- Complete function reference
- PowerShell development
- Function discovery
- Scripting capabilities

**Reference:** [📖 Full Documentation](../reference/PowerShell-Scripting-Library_20342578761.md)

---

### PowerPack Global Variables

**Summary:** Documentation of global variables available in PowerPack scripts including $global:Packageroot, $global:LogFile, and other built-in variables.

**Keywords:** global variables, PowerPack variables, script variables, built-in variables, $global variables, package variables, environment variables, script context

**Use When:**
- Understanding available variables
- Using global variables
- Accessing package paths
- Script context variables
- Built-in variable reference

**Reference:** [📖 Full Documentation](../reference/PowerPack-Global-Variables_20342578788.md)

---

### Error Codes

**Summary:** Complete listing of PowerPack and CMS error codes with descriptions. Essential reference for troubleshooting failed installations.

**Keywords:** error codes, error messages, return codes, exit codes, error reference, troubleshooting codes, failure codes, status codes, error numbers

**Use When:**
- Troubleshooting failed installations
- Understanding error messages
- Diagnosing installation issues
- Error code lookup
- Debugging PowerPacks

**Reference:** [📖 Full Documentation](../reference/Error-Codes_20342580566.md)

---

## 🔍 Quick Function Finder

Use these search patterns to quickly find functions:

| What You Need | Try Searching For |
|---------------|-------------------|
| **File Operations** | copy, delete, create, rename, exists, find, version, size, file, folder, directory |
| **Registry** | reg, HKLM, HKCU, registry, dword, qword, string, key, value, registry set, registry get |
| **MSI** | product code, GUID, MSI, installer, properties, check installed, windows installer |
| **CMS Packages** | add package, remove package, install package, package status, advertised, deploy |
| **CMS Groups** | add to group, static group, calendar group, department, power scheme, group membership |
| **Inventory** | custom inventory, hardware inventory, inventory data, add inventory, report data |
| **System** | process, kill, wait, disk space, sleep, logged on, user session |
| **Services** | service, start service, stop service, service exists, Windows service |
| **Users** | create user, local user, password, add to group, administrators, user account |
| **Execution** | execute, run, shell, command, timeout, run program, installer |
| **Logging** | write log, log message, section header, enable log, reboot |

---

## 📖 Related Documentation

- [Overview](overview.md) - PowerPacks-GPT overview and introduction
- [Structure](structure.md) - Repository structure and organization guide
- [Conventions](conventions.md) - Coding conventions and standards for PowerPacks
- [Workflows](workflows.md) - Common workflows and patterns for PowerPack development
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [FAQ](faq.md) - Frequently asked questions about PowerPacks

---

## 🎯 How to Use This Index

1. **Browse by Category** - Scroll through organized sections to discover functions
2. **Search for Keywords** - Use Ctrl+F to search for specific terms in your natural language
3. **Check Use When** - Each function includes when-to-use guidance for decision making
4. **Follow Examples** - Linked examples show real-world usage patterns
5. **Read Full Docs** - Click reference links for complete syntax and parameter details

This semantic index is designed for both human readers and AI retrieval systems, ensuring you can find the right function whether you search for "registry set value", "set DWORD", or "write registry".

---

**Last updated:** February 2026
**Maintained by:** CapaSystems
**Version:** 2.0 - Semantic Index
