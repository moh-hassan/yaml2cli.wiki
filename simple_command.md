
### YAML CLI Definition for a simple file reader application
### This defines a command that reads and displays file contents with optional verbose output
Every line is explained with a comment 

```yaml
name: Demo                                    # Command name - users type this to execute the command
description: Sample app                       # Description shown in help screens

options:                                      # Start of options section (named parameters)
  - name: verbose                             # First option: verbose flag
    type: bool                                # Boolean type - no value needed, just presence
    description: Enable verbose output        # Help text explaining what --verbose does
    aliases: ["-v"]                           # Short form alias: users can use -v instead of --verbose
    
  - name: file                                # Second option: file path
    description: The file to read and display on the console  # Help text explaining --file
    type: FileInfo                            # .NET FileInfo type - validates and handles file paths
    aliases: ["-f"]                           # Short form alias: users can use -f instead of --file
```

When the command is generated and executing the RootCommand, it will display help like this:

```csharp
   var root= new DemoCommand();
   root.Parse(["-h"]).Invoke();
```

```
Description:
  Sample app

Usage:
  YamlDemo [options]

Options:
  -v, --verbose      Enable verbose output
  -f, --file <file>  The file to read and display on the console
  -?, -h, --help     Show help and usage information
  --version          Show version information

```
