<!-- markdownlint-disable MD013 MD024 -->
# `duplicate-method-in-file` - Method is defined multiple times in the same file

## Non-compliant Code Example

    _method example.name
        _return .name
    _endmethod
    $
    
    _method example.name
        _return .name.default("")
    _endmethod
    $
    

## Compliant Code Example

    _method example.name
        _return .name.default("")
    _endmethod
    $
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
