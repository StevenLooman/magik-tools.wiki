Statements after a body-exit statement (_return, >>, _leave, _continue) are never executed.

## Noncompliant Code Example
    
    
    _method a.b
      _return 10
      write(10)  # never executed
    _endmethod
    
