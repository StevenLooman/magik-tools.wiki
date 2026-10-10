<!-- markdownlint-disable MD013 MD024 -->
# `exemplar-file-name-mismatch` - Exemplar related definitions (such as exemplar definitions and method definitions) should be in a file named `*<exemplar_name>*.magik`

## Non-compliant Code Example

    # in file other.magik:
    _method my_exemplar.my_method()
        _return 42
    _endmethod
    

## Compliant Code Example

    # in file my_exemplar.magik:
    _method my_exemplar.my_method()
        _return 42
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| exemplar-file-name-mismatch.exceptions | record_exemplars.magik,  glue.magik | List of ignored file names, separated by ',' |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
