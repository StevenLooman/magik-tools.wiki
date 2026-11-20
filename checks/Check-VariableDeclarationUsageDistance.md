<!-- markdownlint-disable MD013 MD024 -->
# `variable-declaration-usage-distance` - Distance between a variable declaration and its first usage

By default, a distance of more than 5 statements is reported.

## Non-compliant Code Example

    _method example.run()
        _local a << 10
        do_something_unrelated()  # distance to a is 1
        do_something_unrelated()  # distance to a is 2
        do_something_unrelated()  # distance to a is 3
        do_something_unrelated()  # distance to a is 4
        do_something_unrelated()  # distance to a is 5
        show(a)                   # distance to a is 6
    _endmethod
    

## Compliant Code Example

    _method example.run()
        do_something_unrelated()
        do_something_unrelated()
        do_something_unrelated()
        do_something_unrelated()
        do_something_unrelated()
        _local a << 10
        show(a)                   # distance to a is 1
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| variable-declaration-usage-distance.max-distance | 5 | Maximum distance between declaration and usage |
| variable-declaration-usage-distance.ignore-constants | true | Ignore declared constants |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
