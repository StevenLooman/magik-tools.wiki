<!-- markdownlint-disable MD013 MD024 -->
# `parameter-count` - Methods/Procedures should not have too many parameters

By default, more than 6 parameters are reported.

## Non-compliant Code Example

    _method object.example(p1, p2, p3, p4, p5, p6, p7)
    _endmethod
    

## Compliant Code Example

    _method object.example(p1, p2, p3)
    _endmethod
    

## Non-compliant Code Example

    _proc@example_proc(p1, p2, p3, p4, p5, p6, p7)
    _endproc
    

## Compliant Code Example

    _proc@example_proc(p1, p2, p3)
    _endproc
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| parameter-count.max-parameter-count | 6 | Maximum number of parameters for a method or procedure |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
