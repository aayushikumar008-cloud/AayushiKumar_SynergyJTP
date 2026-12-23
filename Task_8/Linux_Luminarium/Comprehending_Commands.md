1. Cat: Not the Pet, but the Command!

Objective: Learnig how to read file contents.
Commands Used: cat flag
Approach: Used cat to display the contents of the flag file.
Concepts Learnt: cat displays file contents and can combine multiple files.
Practical Application: Reading configuration files, source code and text files.

2. Catting Absolute Paths

Objective: Learning to read files using absolute paths.
Commands Used: cat /flag
Approach: Specified the complete path of the file.
Concepts Learnt: Absolute paths allow files to be accessed from any working directory.
Practical Application: Accessing files stored in different directories.

3. More Catting Practice

Objective: Practising reading files using their complete paths.
Commands Used: cat /path/to/flag
Approach: Used the absolute path provided to read the file.
Concepts Learnt: Files can be accessed directly using their full paths.
Practical Application: Reading files from different locations without navigating between folders.

4. Grepping for a Needle in a Haystack

Objective: Learning to search for specific text in large files.
Commands Used: grep pwn.college /challenge/data.txt
Approach: Used grep to locate the flag in a file containing many lines.
Concepts Learnt: grep searches for matching text and displays the corresponding lines.
Practical Application: Searching logs, datasets and large text files.

5. Comparing Files

Objective: Learning how to identify differences between two files.
Commands Used: diff /challenge/decoys_only.txt /challenge/decoys_and_real.txt
Approach: Compared the two files to identify the additional line(flag).
Concepts Learnt: diff compares files line by line and highlights differences.
Practical Application: Identifying changes between different versions of files.

6. Listing Files

Objective: Learning how to view files and directories.
Commands Used: ls /challenge
Approach: Listed the contents of the challenge directory to locate the executable file.
Concepts Learnt: ls displays files and directories at a specified location.
Practical Application: Exploring project directories and locating files.

7. Touching Files

Objective: Learn how to create files.
Commands Used: touch /tmp/pwn, touch /tmp/college
Approach: Created the required files using the touch command.
Concepts Learnt: touch creates empty files if they do not already exist.
Practical Application: Creating files for scripts, notes and testing.

8. Removing Files

Objective: Learning how to delete files.
Commands Used: rm delete_me, /challenge/check
Approach: Removed the specified file and executed the checking program.
Concepts Learnt: rm removes files from the filesystem.
Practical Application: Removing unnecessary files and cleaning project directories.

9. Moving Files

Objective: Learning how to move files.
Commands Used: mv /flag /tmp/hack-the-planet, /challenge/check
Approach: Moved the required file to the specified destination.
Concepts Learnt: mv moves files between locations and can also rename them.
Practical Application: Organising files and restructuring project folders.

10. Copying Files

Objective: Learning how to create copies of files.
Commands Used: cp /flag /tmp/hack-the-planet, /challenge/check
Approach: Copied the specified file to the required destination while keeping the original.
Concepts Learnt: cp creates copies of files without removing the source.
Practical Application: Creating backups and duplicating important files.

11. Hidden Files

Objective: Learning how to identify hidden files.
Commands Used: cd /, ls -a, cat /filename
Approach: Used ls -a to display hidden files and cat to read the required file.
Concepts Learnt: Files beginning with a dot are hidden from normal ls output.
Practical Application: Viewing hidden configuration files and directories.

12. An Epic Filesystem Quest

Objective: Practising navigating directories and locating files using clues.
Commands Used: cd, ls, cat
Approach: Started from the root directory and located the flag using the clues.
Concepts Learnt: Directory navigation, absolute paths and file inspection using cd, ls and cat.
Practical Application: Locating files and exploring unfamiliar directory structures.

13. Making Directories

Objective: Learning how to create directories and files.
Commands Used: mkdir /tmp/pwn, touch /tmp/pwn/college, /challenge/run
Approach: Created the required directory and placed an empty file inside it.
Concepts Learnt: mkdir creates directories, while touch creates files.
Practical Application: Setting up folders and organising project files.

14. Finding Files

Objective: Learning how to search for files across directories.
Commands Used: find / -name flag
Approach: Searched the filesystem for files with the specified name.
Concepts Learnt: find searches for files and directories based on conditions such as filenames.
Practical Application: Locating missing files in large directory structures.

15. Linking Files

Objective: Understanding how symbolic links work in Linux.
Commands Used: ln -s /flag /home/hacker/not-the-flag, /challenge/catflag
Approach: Created a symbolic link pointing to the required file and accessed it through the challenge program.
Concepts Learnt: Symbolic links provide an alternative path to an existing file.
Practical Application: Accessing shared files from multiple locations without duplicating them.
