# Summary

This project aims to create a template system in Tiled, Any created object can be saved as a template. These templates can be instantiated elsewhere as objects that inherit the template’s properties.

# Code

These are the pull requests created and merged during the project period

- [#1587](https://github.com/bjorn/tiled/pull/1587)
- [#1612](https://github.com/bjorn/tiled/pull/1612)
- [#1623](https://github.com/bjorn/tiled/pull/1623)
- [#1652](https://github.com/bjorn/tiled/pull/1652)
- [#1663](https://github.com/bjorn/tiled/pull/1663)
- [#1666](https://github.com/bjorn/tiled/pull/1666)
- [#1667](https://github.com/bjorn/tiled/pull/1667)
- [#1703](https://github.com/bjorn/tiled/pull/1703)

# Project Overview

The project required creating a new way for Tiled to store templates. Templates are stored as template groups, Template Group Format .tgx, standing for tempalte group XML.
Which stored the format, you can read more about it [here](http://tiled.readthedocs.io/en/latest/reference/tmx-map-format/#templategroup).

Consequently, The map reader and writer were updated to be able to read the new file format so that templates are displayed properly. The templates dock was created to list the available templates and allow browsing, previewing and editing. Here is a demonstration of instantiating templates, by using the templates dock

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