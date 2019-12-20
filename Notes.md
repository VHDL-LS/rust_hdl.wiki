# Ideas on future work
## Performance is affected by memory footprint
- Optimize SrcPos representation
  - Use enum with short and long version where short version is packed into an unaligned pointer to the long version
- Balance size of enum variants such as Expressions
- Remove to_string() from Symbol and require external handle to symbol table

# Various improvements
- When the same file is mapped to several libraries duplicate references are send to LSP client, filter out unique ones
- Add implicit functions for type when used such as to_string/file_open;

# Incremental analysis
- Re-analyze package when body disappears or appears to detect missing deferred constant or package body
- Only re-analyze files which are sensitive to change and not all files with errors.
  - Units doing 'use library.missing' would be sensitive to 'missing' appearing in the library. 
  - Units would be sensitive to changes in a library when doing 'use library.all'
  - Units would be sensitive to missing libraries when doing 'library missing'
- Keep track of design units individually instead of files to avoid re-analysis when changing the architecture but not the entity in the same file.
- Clear old references when resolving names.

