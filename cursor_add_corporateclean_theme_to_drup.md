# Adding Corporate Clean Theme to Drupal 11 with DDEV

## Overview
This document summarises the complete process of adding and enabling the Corporate Clean theme in a Drupal 11 installation running under DDEV with Docker.

## Prerequisites
- Drupal 11 installation
- DDEV running locally
- Composer available in DDEV environment

## Step-by-Step Commands

### 1. Check DDEV Status
```bash
ddev status
```
**Purpose**: Verify DDEV is running and accessible

### 2. Install BaseCore Theme (Dependency)
```bash
ddev composer require drupal/basecore
```
**Purpose**: Install BaseCore theme which is required by Corporate Clean
**Output**: Installs BaseCore v1.0.4

### 3. Install Corporate Clean Theme
```bash
ddev composer require drupal/corporateclean
```
**Purpose**: Install the main Corporate Clean theme
**Output**: Installs Corporate Clean v1.0.5

### 4. Clear Drupal Cache
```bash
ddev drush cr
```
**Purpose**: Clear cache to ensure new themes are discovered

### 5. Enable BaseCore Theme
```bash
ddev drush theme:enable basecore
```
**Purpose**: Enable the BaseCore theme (required dependency)
**Output**: "Successfully installed theme: basecore"

### 6. Enable Corporate Clean Theme
```bash
ddev drush theme:enable corporateclean
```
**Purpose**: Enable the Corporate Clean theme
**Output**: "Successfully installed theme: corporateclean"

### 7. Set Corporate Clean as Default Theme
```bash
ddev drush config:set system.theme default corporateclean --yes
```
**Purpose**: Make Corporate Clean the default theme for the site

### 8. Clear Cache Again
```bash
ddev drush cr
```
**Purpose**: Ensure theme changes take effect

## Verification Commands

### Check Enabled Themes
```bash
ddev drush pm:list --type=Theme --status=enabled
```
**Output**:
```
Package   Name                                  Status    Version  
--------- ------------------------------------- --------- --------- 
Core      Claro (claro)                         Enabled   11.2.3   
Core      Olivero (olivero)                     Enabled   11.2.3   
Core      Stable 9 (stable9)                    Enabled   11.2.3   
          Starterkit theme (starterkit_theme)   Enabled   11.2.3   
          BaseCore (basecore)                   Enabled   1.0.4    
          Corporate Clean (corporateclean)      Enabled   1.0.5    
```

### Verify Default Theme
```bash
ddev drush config:get system.theme default
```
**Output**: `'system.theme:default': corporateclean`

## File Locations

### Theme Installation Paths
- **BaseCore theme**: `web/themes/contrib/basecore/`
- **Corporate Clean theme**: `web/themes/contrib/corporateclean/`

### Configuration Files Updated
- `composer.json` - Added theme dependencies
- `composer.lock` - Locked dependency versions
- Drupal configuration sync files

## Composer Dependencies Added

### composer.json additions:
```json
{
  "require": {
    "drupal/basecore": "^1.0",
    "drupal/corporateclean": "^1.0"
  }
}
```

## Git Version Control

### Save Changes
```bash
# Add composer files
git add composer.json composer.lock

# Add configuration sync
git add config/sync/

# Add DDEV configuration
git add .ddev/

# Commit changes
git commit -m "Add Corporate Clean theme with BaseCore dependency

- Install Corporate Clean theme (v1.0.5) and BaseCore theme (v1.0.4)
- Set Corporate Clean as default theme
- Update composer dependencies
- Add DDEV configuration
- Include configuration sync files"
```

## Key Points

1. **Dependency Management**: Corporate Clean requires BaseCore as a base theme
2. **Composer Installation**: Themes are installed via Composer for proper dependency management
3. **Theme Hierarchy**: BaseCore must be enabled before Corporate Clean
4. **Cache Management**: Cache clearing is essential after theme installation
5. **Configuration**: Theme settings are stored in Drupal's configuration system

## Troubleshooting

### Common Issues:
- **Missing dependency error**: Ensure BaseCore is installed and enabled first
- **Theme not discovered**: Clear cache after installation
- **Permission issues**: Ensure DDEV has proper file permissions

### Verification Steps:
1. Check DDEV status
2. Verify theme installation in `web/themes/contrib/`
3. Confirm themes are enabled in Drupal
4. Test theme appearance on frontend

## Result
After completing these steps, the Corporate Clean theme will be:
- ✅ Installed in the correct location
- ✅ Enabled in Drupal
- ✅ Set as the default theme
- ✅ Ready for customisation through Drupal admin interface
- ✅ Properly version controlled
