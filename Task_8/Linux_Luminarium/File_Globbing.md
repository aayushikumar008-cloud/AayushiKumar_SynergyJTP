1. Matching with *

Objective: Understanding how wildcard characters are used to match filenames.
Commands Used: cd /ch*, /challenge/run
Approach: Used the * to shorten the directory path and navigate to the challenge directory.
Concepts Learnt: The * wildcard matches zero or more characters in filenames and paths.
Practical Application: Accessing multiple files or directories without typing their complete names.

2. Matching with ?

Objective: Learning how to match a single character using wildcards.
Commands Used: cd /?ha??enge, /challenge/run
Approach: Replaced specific characters in the directory path with ? to navigate to the required directory.
Concepts Learnt: The ? wildcard matches exactly one character.
Practical Application: Searching for files with similar names that differ by individual characters.

3. Matching with []

Objective: Learning how to match selected characters using square brackets.
Commands Used: cd /challenge/files, /challenge/run file_[bash]
Approach: Used square brackets to match filenames containing specific characters.
Concepts Learnt: Square brackets match any one character from the specified set.
Practical Application: Selecting files with similar naming patterns.

4. Tab Completion

Objective: Learning how to automatically complete filenames and paths.
Commands Used: cat /challenge/pwn followed by Tab
Approach: Entered part of the filename and pressed Tab to automatically complete the remaining characters.
Concepts Learnt: Tab completion helps complete filenames and directory paths without typing them entirely.
Practical Application: Saving time and reducing typing errors while working in the terminal.

8. Matching Paths with []

Objective: Learning how to use character matching with absolute file paths.
Commands Used: /challenge/run /challenge/files/file_[bash]
Approach: Used square brackets within an absolute path to match the required files without changing directories.
Concepts Learnt: Globbing can be applied to complete file paths, not just filenames.
Practical Application: Accessing multiple files in different directories using matching patterns.

9. Multiple Options for Tab Completion

Objective: Understanding how tab completion works when multiple filenames match.
Commands Used: cat /challenge/files/p followed by Tab
Approach: Used Tab to identify matching filenames and continued typing until the required file could be selected.
Concepts Learnt: Pressing Tab again can display multiple matching options when a filename is ambiguous.
Practical Application: Quickly locating files with similar names in large directories.

10. Tab Completion on Commands

Objective: Learning how to automatically complete command names.
Commands Used: pwncollege followed by Tab
Approach: Typed the beginning of the command and used Tab to complete its name before executing it.
Concepts Learnt: Tab completion works for executable commands as well as filenames and paths.
Practical Application: Executing commands faster while reducing typing mistakes.
