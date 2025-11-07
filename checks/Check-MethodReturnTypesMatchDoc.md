<!-- markdownlint-disable MD013 MD024 -->
# `method-return-types-match-doc` - Method return types match doc

## Explanation

    _method example_exemplar.example_method()
        ## Method returning an sw:integer.
        ## @return {sw:integer} Returned value.
        _return :symbol
    _endmethod
    $
    

This will raise an issue, because the method is documented to return an

    sw:integer

, but actually returns a

    sw:symbol

.

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
