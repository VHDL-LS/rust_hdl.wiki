# Ideas on future work
## Performance is affected by memory footprint
- Optimize SrcPos representation
  - Use enum with short and long version where short version is packed into an unaligned pointer to the long version
- Balance size of enum variants such as Expressions
- Remove to_string() from Symbol and require external handle to symbol table

# Various improvements
- When the same file is mapped to several libraries duplicate references are send to LSP client, filter out unique ones
- Add implicit functions for type when used such as to_string/file_open;


# Things to test
## Duplicated aliases
```vhdl
    function f1 return natural is
    begin
      return 0;
    end function;

    function f2 return natural is
    begin
      return 0;
    end function;

    -- Ok since f1 is the same function
    alias bar is f1[return natural];
    alias bar is f1[return natural];

    -- Homograph since nonoverload is not overloaded
    constant nonoverload : natural := 0;
    alias homo1 is nonoverload;
    alias homo1 is nonoverload;

    -- Not ok since f1 and f2 are different functions with the same signature
    alias homo2 is f1[return natural];
    alias homo2 is f2[return natural];
```

# Signatures and overloaded names
- Ensure signatures are resolved down to base type when compared (flatten alias and subtypes)
- Add implicit definitions of to_string for scalar and array types to not cause example project breakage
- Differ between subprogram declarations and definitions. Overwrite declaration upon definition and do not complain about duplicate declaration.