<!-- markdownlint-disable MD013 MD024 -->
# `method-exists` - Method Exists

## Non-compliant Code Example

    _block
        rope.non_existing_method()
    _endblock
    $
    

## Compliant Code Example

    _block
        rope.new()
    _endblock
    $
    

Calling the method `rope.non_existing_method()` will result in an error, because the method does not exist.

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
