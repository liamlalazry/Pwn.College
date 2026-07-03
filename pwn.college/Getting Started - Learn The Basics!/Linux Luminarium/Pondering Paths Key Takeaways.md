./ - Workind Dir 
absolute path - the path from the root till destination
relative path - any path that doesnt start with root and is relative to mt position in my working dir

Linux explicitly avoids automatically looking in the current directory when you provide a "naked" path. 
This is actually a safety measure: if Linux searched the current directory for programs every time you entered a naked path, you could accidentally execute programs in your current directory that happened to have the same names as core system utilities!

The solution is to mention ./ - The Working dir then the file -> ./run


The symbol ~ represent the home dir cd ~ will take u home 
cd nothing - will take u home and ~ is an absolute path 