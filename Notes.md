# Ideas on future work
## Performance is affected by memory footprint
- Optimize SrcPos representation
  - Use enum with short and long version where short version is packed into an unaligned pointer to the long version
- Balance size of enum variants such as Expressions
- Remove to_string() from Symbol and require external handle to symbol table