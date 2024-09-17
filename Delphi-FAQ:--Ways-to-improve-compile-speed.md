*Marco Cantu* has a definitive blog post on this topic from December 2022: [Some Suggestions to Help the Delphi Compiler](https://blog.marcocantu.com/blog/2022-december-suggestions-help-delphi-compiler.html) Post saved to the [WebArchive](https://web.archive.org/web/20240915202436/https://blog.marcocantu.com/blog/2022-december-suggestions-help-delphi-compiler.html)

## Compile Speed Related Topics

### Invalid Search Path or Library Path Entries
- Invalid paths cause repeated lookup failures
- Small app test with invalid path 40.3 seconds, fixed paths: 1.7 seconds

### Source Code Files on UNC drives
- Local SSD / NVMe drives suggested for large increase in compiling speed

### Unit Aliases
- Aliases add extra work to the compiler, penalty is small but best not to use aliases
- No longer part of new projects, but was common in old code `WinTypes=Windows;WinProcs=Windows;DbiProcs=BDE;DbiTypes=BDE;DbiErrs=BDE`

### Unit Scope Names
- Can generate a massive amount of file lookup work - always use fully scoped unit name references
- See [RSP-18130](https://quality.embarcadero.com/browse/RSP-18130)
- [Snapshot RSP-18130.pdf](https://github.com/user-attachments/files/17021453/RSP-18130.pdf)
- [RSP-18130.DCU-Lookup.zip](https://github.com/user-attachments/files/17021456/RSP-18130.DCU-Lookup.zip)



### Circular Unit References
- One of the most critical issues
- Reorganizing uses statements to avoid circular references has reduced some projects compilation time 90%

### Repeated Generic Types Instances
- Create shared instances of generic types whenever possible.
- Example: Create type `TListOfStrings = TList<string>;` and use TListOfStrings instead of defining the same generic type in multiple units

### Disable Show Compiler Progress
- Two comments to get some improvement by: `Tools > Options > IDE > Compiling and Running > disable "Show compiler progress"`


- Also see [Delphi: How to organize source code to increase compiler performance?](https://stackoverflow.com/questions/920560/delphi-how-to-organize-source-code-to-increase-compiler-performance)


