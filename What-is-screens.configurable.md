The `screens.configurable` package provides a built-in library for making interactive screens, mainly used in factories. Ideally, addons would also use the same system, so all the menus are consistent. The structure is currently a bit of a mess, but here is the overview:

* `ConfigPanel` is the element that should be added to screens, and it supplies scrolling functionality
* `ConfigPath` is a interface that represents the main structure components: `ConfigCategory`, `ConfigBar`, `ConfigList`, and `ConfigItem`
* `ConfigItem` is a specific entry, which has a name and a `ConfigValue`
* `ConfigValue` represents something that can be modified, including: `ConfigValueText`, `ConfigValueNumber`, `ConfigValueBoolean`, `ConfigValueDropdown`, and `ConfigValueSlider`

Refer to the config menu or the factories for examples.