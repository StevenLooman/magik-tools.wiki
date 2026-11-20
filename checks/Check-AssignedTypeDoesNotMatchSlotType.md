<!-- markdownlint-disable MD013 MD024 -->
# `assigned-type-does-not-match-slot-type` - Assigned type does not match slot type

## Non-compliant Code Example

    ## Example exemplar.
    ## @slot {sw:rope} slot_1
    def_slotted_exemplar(
            :example_exemplar,
            {
                {:slot_1, sw:rope}
            })
    
    _method example_exemplar.example_method()
        .slot_1 << 12345
    _endmethod
    $
    

## Compliant Code Example

    ## Example exemplar.
    ## @slot {sw:rope} slot_1
    def_slotted_exemplar(
            :example_exemplar,
            {
                {:slot_1, sw:rope}
            })
    
    _method example_exemplar.example_method()
        .slot_1 << rope.new()
    _endmethod
    $
    

In the above example, in method `example_exemplar.example_method()`, we are trying to assign an integer value to a slot that is declared as a rope.

A union value matches when any of its types matches the slot type. A value or slot whose type is not known is not reported: an undefined or unresolvable type, a generic reference, or a union with such a type. `_self` stands for the exemplar the method is defined on.

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
