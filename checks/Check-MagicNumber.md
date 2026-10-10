<!-- markdownlint-disable MD013 MD024 -->
# `magic-number` - A magic number is a numeric literal that is used in code without being declared as a constant

Magic numbers can make code difficult to read and maintain because their meaning and purpose are not explicit. Declare magic numbers as constants or named variables to give them meaningful names.

## Non-compliant Code Example

    _method my_exemplar.calculate_total(price)
        _return price * 1.21  # magic number
    _endmethod
    

## Compliant Code Example

    my_exemplar.define_shared_constant(:vat_rate, 1.21, :private)
    $
    
    _method my_exemplar.calculate_total(price)
        _return price * _self.vat_rate
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| magic-number.exceptions | -1,  0,  1,  2 | List of numbers to ignore, separated by ',' |
| magic-number.ignore-constant-declarations | true | Ignore constant declarations |
| magic-number.ignore-slot-default-values | false | Ignore field (slot) declarations |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
