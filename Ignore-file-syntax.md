Librevault supports creating ignore files, similar to that in Git, Docker, and many others. A `lvignore` file specifies files, intentionally left unsynchronized.

Files are ignored using the following sources:
- Hard-coded path of `.librevault` folder (or similar) in the root of synchronization folder.
- Paths, defined in `ignore_paths` section of [folders.conf](https://github.com/Librevault/librevault/wiki/Librevault-Configuration#foldersconf) using ECMAScript syntax.
- Paths, defined in `.lvignore` files inside the synchronization directory.

Each line in a `lvignore` file specifies a pattern.
Ignored files and folders are defined using wildcards: `*` for zero to many characters and `?` for exactly one character. The subfolders inside the synchronization folders may contain their own `.lvignore` file, and paths in these files will be processed, relatively to `.lvignore` location and **will not** affect their parent folder.

Trailing spaces from the left are ignored (now, if you need gitignore-style escaping, then, please, file an issue).  
Commentary lines start with `#` character and may only occupy the whole line. (there is no escaping of `#` character now, file an issue if you want one)  
Empty lines are ignored.

Examples
--------
    # This is an example of lvignore file
    #
    # This is a comment
      # This is a comment, too, as trailing spaces are ignored

    # Ignore ONLY file.txt in the current directory
    file.txt
    
    # Ignore file2.txt in the current directory and all its subdirectories
    */file2.txt
    
    # Ignore all files inside directory1, but not the directory itself
    directory1/*

    # Ignore all files, named fileX.txt, containing a single character, instead of X
    file?.txt