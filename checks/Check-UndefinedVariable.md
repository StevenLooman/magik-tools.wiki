The prefixed variable indicates it should have been declared in the local scope, but was used as a global.

## Noncompliant Code Example
    
    
    _method object.do_something()
      write(l_a)
    _endmethod
    

## Compliant Solution
    
    
    _method object.do_something()
      _local l_a << 10
      write(l_a)
    _endmethod
    
