<!-- markdownlint-disable MD013 MD024 -->
# `forbidden-global-usage` - Forbidden usage of global

## Non-compliant Code Example

    _method map_plugin.draw_on(grs)
        _dynamic !current_grs! << grs
        _self.draw_parcels()
    _endmethod
    

## Compliant Code Example

    _method map_plugin.draw_on(grs)
        _self.draw_parcels(grs)
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| forbidden-global-usage.forbidden-globals | !current_grs!,  sw:!current_grs! | List of forbidden globals, separated by ',' |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
