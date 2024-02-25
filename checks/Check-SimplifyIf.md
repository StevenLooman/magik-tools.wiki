This if-statement can be simplified.

## Noncompliant Code Example
    
    
    _if a
    _then
        ...
    _else
        _if b
        _then
            ...
        _endif
    _endif
    

## Compliant Solution
    
    
    _if a
    _then
        ...
    _elif b
    _then
        ...
    _endif
    
