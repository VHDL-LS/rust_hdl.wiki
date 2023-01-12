# Improve syntax errors
Better syntax errors when a token is expected after another token.
## Today
```
signal foo : 

signal
~~~~~~  -- Expected identifier
```

## Should be
```
signal foo : 
            ~ -- Expected identifier
signal
