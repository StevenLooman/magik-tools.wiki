<!-- markdownlint-disable MD013 MD024 -->
# `import-missing-definition` - Import missing definition

## Non-compliant Code Example

    _method exemplar.method
      _proc@nested_proc()
        _import value
      _endproc
    _endmethod
    

## Compliant Code Example

    _method exemplar.method
      _local value << 10
      _proc@nested_proc()
        _import value
      _endproc
    _endmethod
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
