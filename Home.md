# Potato documentation

This wiki is no longer maintained. Its pages described Potato 1.x, whose
configuration keys and commands have since changed. The current
documentation is at **https://potatoannotator.readthedocs.io/en/latest/**.

Where the old wiki pages went:

| Old wiki page | Current page |
|---|---|
| Getting Started | [Quick start](https://potatoannotator.readthedocs.io/en/latest/quick-start/) and [Installation](https://potatoannotator.readthedocs.io/en/latest/deployment/installation/) |
| Configuration File Details | [Configuration](https://potatoannotator.readthedocs.io/en/latest/configuration/configuration/) and the [configuration reference](https://potatoannotator.readthedocs.io/en/latest/configuration/config_reference/) (every key, generated from the code) |
| Annotation Schema | [Annotation types](https://potatoannotator.readthedocs.io/en/latest/annotation-types/schemas_and_templates/) |
| Data Formats | [Data format](https://potatoannotator.readthedocs.io/en/latest/configuration/data_format/) |
| Customizing the Annotation UI, HTML Layouts | [Layout customization](https://potatoannotator.readthedocs.io/en/latest/configuration/layout_customization/) |

To upgrade a Potato 1.x config, run `potato migrate config.yaml --to-v2`
(see [the migration tool](https://potatoannotator.readthedocs.io/en/latest/tools/migration_cli/)).
To move a project from another tool, see
[Migrating into Potato](https://potatoannotator.readthedocs.io/en/latest/guides/migrating-into-potato/).
Questions and bug reports go to the
[issue tracker](https://github.com/davidjurgens/potato/issues).
