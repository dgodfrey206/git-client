# Custom Git Client

A CL (command-line) source code version control system. It allows you to archive, restore and compare source code among different versions. I implemented an efficient `diff` algorithm, making the speed of comparing files very fast even when the file contains tens of thousands lines of code.

```
sit commands are:
  add        Add file contents to the index
  checkout   Checkout paths to the working tree
  config     Get and set repository or global options
  commit     Record changes to the repository
  diff       Show changes between commits, commit and working tree, etc
  gc         Remove useless files to free disk space
  help       Show this help message
  init       Create an empty sit repository or reinitialize an existing one
  log        Show commit logs
  reset      Reset current HEAD to the specified state
  rm         Remove files from the working tree and from the index
  status     Show the working tree status
```
