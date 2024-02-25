Block is empty and can be removed.

## Noncompliant Code Example
    
    
    _if a
    _then
      write(a)
    _else
      # block without any contents
    _endif
    

## Compliant Solution
    
    
    _if a
    _then
      write(a)
    _endif
    
