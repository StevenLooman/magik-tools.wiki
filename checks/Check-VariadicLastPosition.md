<!-- markdownlint-disable MD013 MD024 -->
# `variadic-last-position` - Variadic @return / @loop must be the last entry of its kind

## Explanation

A variadic `@return` or `@loop` annotation (a type ending in `...`) represents zero or more trailing values. Only the last entry of each kind may be variadic; any earlier entry must specify a single non-variadic type.

A variadic `@return` must follow the fixed ones:

## Non-compliant Code Example

    _method example_exemplar.example_method()
        ## @return {sw:integer...} variadic, but not last
        ## @return {sw:symbol} after variadic
    _endmethod
    

## Compliant Code Example

    _method example_exemplar.example_method()
        ## @return {sw:symbol} a fixed value
        ## @return {sw:integer...} variadic tail
    _endmethod
    

The same holds for `@loop`:

## Non-compliant Code Example

    _iter _method example_exemplar.example_iter()
        ## @loop {sw:integer...} variadic, but not last
        ## @loop {sw:symbol} after variadic
        _loopbody(1, :a)
    _endmethod
    

## Compliant Code Example

    _iter _method example_exemplar.example_iter()
        ## @loop {sw:symbol} a fixed value
        ## @loop {sw:integer...} variadic tail
        _loopbody(:a, 1)
    _endmethod
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
