<!-- markdownlint-disable MD013 MD024 -->
# `global-exists` - Global exists

## Non-compliant Code Example

    _block
        # non_existing_exemplar is a non-existing global/exemplar.
        _local var << non_existing_exemplar.new()
    _endblock
    $
    

## Compliant Code Example

    _block
        _local var << rope.new()
    _endblock
    $
    

The global `non_existing_exemplar` in the example above does not exist.

A name declared with a `_global` statement anywhere in the same file is not reported: compiling the statement creates the global when it does not exist yet.

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
