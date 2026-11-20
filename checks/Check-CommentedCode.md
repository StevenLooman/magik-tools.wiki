<!-- markdownlint-disable MD013 MD024 -->
# `commented-code` - Commented code should be removed

## Non-compliant Code Example

    _method example.calculate(a, b)
        # _local result << a + b
        # write(result)
        # _return result
        _return a * b
    _endmethod
    

## Compliant Code Example

    _method example.calculate(a, b)
        _return a * b
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| commented-code.min-lines | 3 | Minimum number of commented lines |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
