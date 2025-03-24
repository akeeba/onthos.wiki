There are six extension types in Joomla!, each one with different uses and purpose. 

## Components

Components are the basic building blocks of Joomla. Conceptually, if Joomla was your smartphone then Components would be its applications. 

Components render the main page content, and handle JSON API calls.

## Plugins

Unlike components, plugins are not applications in the strict sens of the word. They are “listeners”; they listen for and respond to _events_ raised by other extensions.

Plugins are the most important extension type. They handle CAPTCHA, render the visual content editor you use to edit content, handle media files, provide links between different translations of the same content, handle custom fields, implement custom field types, handle the Joomla JSON API routing, provide CLI commands for the Joomla! CLI application, implement the scheduled tasks, provide additional login buttons, handle content tags and versions, manage the security of your site and so much more.

Plugins may not be visible –they rarely render any output on the page– but they are **mighty**. They are what makes Joomla truly awesome – in all senses of the word.  

## Modules

Modules are used to render small snippets of information on the page. Conceptually, if Joomla was your smartphone then Modules would be the widgets you put on the home screen.

Modules are used in places where you might not expect them, too! They are used to render the front- and backend menus, breadcrumbs, and all the backend control panels.

## Templates

Templates change the look and feel of your site.

Beyond being mere “themes”, Joomla templates can also override the output of components, modules, plugins (if they have customisable output), and layouts (small building blocks used throughout Joomla, or a specific extension). As such, they _can_ modify the way your site operates, not just how it looks.

## Libraries

Libraries are collections of common code which can be used across multiple extensions. They are conceptually the same as drivers and DLL files on Windows.

For example, a third party developer may put all the code which is common across their extensions into a library package. Major developers like Regular Labs do that. We used to do that, too, when we were using our FOF framework for our extensions.

With the advent of Composer and its major improvements over the years Library packages are becoming less common. Instead of installing a library and manage its different versions and all the mess that comes from different software requiring different versions of the same library it's more practical to include the code necessary as a privately namespaced Composer dependency within each extension.

> ⚠️ Before Joomla! 1.6 there were no Library extensions. Developers included their library code in their extensions, or installed it to the site's `libraries` folder using custom code. This method was supported during Joomla! 3.x. Ever since Joomla! 3.10 this packaging method _will_ cause problems when updating Joomla to a newer minor or major version, therefore it's considered a wrong way to package library code.

## File

When there are files that need to be installed in Joomla but fall into none of the previous categories we have File packages.

These days, File packages are mainly used for installable translations.

Other common uses for File packages is to install scripts which run outside of Joomla, or JavaScript / CSS libraries which are placed in a subdirectory of the site's `media` directory.

> ⚠️ Before Joomla! 1.6 there were no File extensions. Language packages were a special case, or the files had to be copied manually. These workarounds have been considered the wrong way to package languages since 2012. 

## Package

Package extensions are a special extension type. They contain no code. Instead, they contain a packing list of other extensions (components, modules, plugins, templates, libraries, files) to install on your site.

Package extensions are the main way of installing non-trivial software for Joomla. Usually, they contain a component, and a number of associated module, plugins, and library files. Sometimes they may only contain closely related modules, or plugins but no component.

> ⚠️ Back in Joomla! 1.0 and 1.5 there were no Package extensions. Developers published a component or plugin extension with custom code to install additional extensions such as modules, plugins, etc. This packaging method became obsolete in 2012 with the release Joomla! 2.5. Using this packaging method was still possible, but strongly discouraged, during Joomla! 3.x. Ever since Joomla! 3.10 this packaging method _will_ cause problems when updating Joomla to a newer minor or major version, therefore it's considered a wrong way to package extensions.