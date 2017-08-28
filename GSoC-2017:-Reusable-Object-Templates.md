# Summary

This project aims to create a template system in Tiled. Any created object can be saved as a template. These templates can be instantiated elsewhere as objects that inherit the template’s properties.

# Code

These are the pull requests created and merged during the project period

- [#1587 Reusable object templates.](https://github.com/bjorn/tiled/pull/1587)
- [#1612 Templates dock.](https://github.com/bjorn/tiled/pull/1612)
- [#1623 Template instances.](https://github.com/bjorn/tiled/pull/1623)
- [#1652 Creating template instances.](https://github.com/bjorn/tiled/pull/1652)
- [#1663 Editing templates.](https://github.com/bjorn/tiled/pull/1663)
- [#1666 Templates dock enhancements.](https://github.com/bjorn/tiled/pull/1666)
- [#1667 Add JSON support for reusable object templates.](https://github.com/bjorn/tiled/pull/1667)
- [#1703 Add templates docs.](https://github.com/bjorn/tiled/pull/1703)
- [#1698 Various improvements for templates.](https://github.com/bjorn/tiled/pull/1698)

# Project Overview

The project required creating a way for Tiled to store templates. Templates are stored as template groups, Template Group Format .tgx, standing for template group XML. You can read more about the format here [here](http://tiled.readthedocs.io/en/latest/reference/tmx-map-format/#templategroup).

Consequently, the map reader and writer were updated to be able to read the new file format so that templates are displayed properly. The templates dock was created to list the available templates and allow browsing, previewing and editing. Here is a demonstration of instantiating templates, by using the templates dock

![Creating Template Instances](https://raw.githubusercontent.com/bjorn/tiled/master/docs/manual/images/templates/creating-instances.gif)

And this is a demonstration of changing the template and having all instances updated

![Editing Templates](https://raw.githubusercontent.com/bjorn/tiled/master/docs/manual/images/templates/editing-templates.gif)

# Other links

Introduction and discussion about the project on the [forum](http://discourse.mapeditor.org/t/reusable-object-templates/2340).

Detailed description of the project as well as a the description of all the features is available at the [official documentation](http://tiled.readthedocs.io/en/latest/manual/using-templates/).

# Future Work

The core functionality of the project is done but there are still many improvements that could be added:
- Resetting overridden properties.
- Locking template properties.
- Handling wrong file paths.
- Managing template groups, e.g. removing a template or a template group.