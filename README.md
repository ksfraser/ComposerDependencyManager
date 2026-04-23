# Shared Common Libraries

This directory contains reusable libraries shared across all KSF modules.

## ComposerDependencyManager

A platform-agnostic utility for managing Composer dependencies in modular applications.

### Purpose

- Checks if a module's Composer dependencies are installed
- Automatically runs `composer install` if needed
- Handles platform differences (Windows vs Unix)
- Provides status information

### Installation

Each module that needs Composer dependency management should:

1. Add the namespace mapping to its `composer.json`:

```json
{
    "autoload": {
        "psr-4": {
            "Ksfraser\\Common\\": "../../vendor-src/Ksfraser/Common/"
        }
    }
}
```

2. Or reference it from the root project's composer.json which already includes the mapping.

### Usage

```php
<?php
use Ksfraser\Common\ComposerDependencyManager;

// Initialize with module directory
$manager = new ComposerDependencyManager(__DIR__);

// Ensure dependencies are installed (auto-installs if needed)
try {
    $manager->ensureDependencies();
} catch (Exception $e) {
    error_log('Failed to ensure dependencies: ' . $e->getMessage());
    // Handle error
}

// Get path to autoloader (safe to use after ensureDependencies())
$autoloadPath = $manager->getAutoloadPath();
require_once $autoloadPath;

// Check status
$status = $manager->getStatus();
echo 'Installed: ' . ($status['is_installed'] ? 'Yes' : 'No');
```

### Configuration

```php
$config = [
    'dry_run' => false,              // Don't actually run composer
    'dev_dependencies' => false,     // Include dev deps with --no-dev flag
    'timeout' => 300,                // Timeout in seconds
];
$manager = new ComposerDependencyManager(__DIR__, $config);
```

### Methods

- `ensureDependencies(): bool` - Main method; ensures composer is installed
- `hasComposerJson(): bool` - Check if composer.json exists
- `isInstalled(): bool` - Check if already installed
- `getAutoloadPath(): string` - Get path to vendor/autoload.php
- `install(): string` - Run composer install manually
- `getStatus(): array` - Get full installation status

### Integration in Module Hooks

```php
<?php
// In your module's hooks.php

use Ksfraser\Common\ComposerDependencyManager;

class hooks_mymodule extends hooks {
    function install() {
        // Step 1: Ensure Composer has been run
        $composerMgr = new ComposerDependencyManager(__DIR__);
        try {
            $composerMgr->ensureDependencies();
        } catch (\Exception $e) {
            error_log('ERROR: ' . $e->getMessage());
            throw $e;
        }
        
        // Step 2: Load autoloader
        $autoload = $composerMgr->getAutoloadPath();
        require_once $autoload;
        
        // Step 3: Your module installation logic...
    }
}
```

## Adding New Shared Libraries

When creating new shared libraries:

1. Create a new directory under `vendor-src/Ksfraser/[LibraryName]/`
2. Add appropriate PSR-4 namespace mapping in root `composer.json`
3. Document the library here
4. Make utilities platform-agnostic when possible
