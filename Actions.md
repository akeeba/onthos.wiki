## Actions

Onthos displays six different actions for each extension.

### Enable

Sets the extension's status to Published.

### Disable

Sets the extension's status to Unpublished.

> Unpublished extensions are not loaded by Joomla!; it's as if the extension in question has not been installed. Furthermore, if a component is unpublished all menu link items pointing to that component no longer work. Any cross-links to that component from other components, modules, plugins, or templates will result in an error page stating “Component not found”.

### Protect

Marks an extension as [protected](Protected-extensions.md).

> Only core Joomla! extensions should be marked as Protected. Protected extensions cannot be uninstalled by Joomla's Extensions Manager. Onthos does have a feature to unprotect and uninstall these extensions.

### Unprotect

Marks an extension as NOT [protected](Protected-extensions.md).

> You should never unprotected core Joomla! extensions. This will make them uninstallable using Joomla's Extensions Manager. Uninstalling core extensions can cause stability or security issues to your site in the long term. If you want to prevent access to a core Joomla extension you should just Disable it instead!

### Lock

Sets an extension to [Locked](Locked-extensions.md).

> Locked extensions cannot be enabled or disabled by Joomla's Extensions Manager (Onthos will enable or disable them regardless; Onthos, due to its nature as your last resort in extension management, does not honor the locked status). Only select core extensions fundamental to the operation of Joomla –such the Users component– need to be locked. You _can_ lock third party extensions to prevent your clients from messing with third party extensions critical to their site's operation, but you MUST make a note somewhere so future you doesn't get caught out by this non-standard behaviour! 

### Unlock

Sets an extension to [Unlocked](Locked-extensions.md).

## Danger Zone

This drop-down shows you the different [uninstallation options](Uninstallation-Options.md) available.

It's marked as the “Danger Zone” because uninstalling an extension _can_ be dangerous. At the very least, you have to be perfectly sure you're uninstalling the right extension!