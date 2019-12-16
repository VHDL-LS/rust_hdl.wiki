# Ideas on future work
## Performance is affected by memory footprint
- Optimize SrcPos representation
  - Use enum with short and long version where short version is packed into an unaligned pointer to the long version
- Balance size of enum variants such as Expressions
- Remove to_string() from Symbol and require external handle to symbol table

# Various improvements
- When the same file is mapped to several libraries duplicate references are send to LSP client, filter out unique ones
- Add all enum variants when explicitly using enum;
- Add implicit functions for type when used such as to_string/file_open;