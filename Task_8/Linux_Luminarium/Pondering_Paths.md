1. The Root

Objective: Learning how to execute programs using absolute paths.
Commands Used: /pwn
Approach: Executed the pwn program using its absolute path from the root directory.
Concepts Learnt: Absolute paths begin with / and specify the complete location of a file or program.
Practical Application: Running programs directly by specifying their full paths.

2. Program and Absolute Paths

Objective: Understanding how to execute programs located inside directories.
Commands Used: /challenge/run
Approach: Executed the run program located inside the challenge directory using its absolute path.
Concepts Learnt: Linux uses / to separate directories and filenames in a path.
Practical Application: Executing programs stored in different directories without navigating to them.

3. Position Thy Self

Objective: Learning how to change the current working directory.
Commands Used: cd , /challenge/run
Approach: Used the cd command to navigate to the directory specified by the challenge and executed the program.
Concepts Learnt: The cd command changes the current working directory.
Practical Application: Navigating between project folders and directories.

4. Position Elsewhere

Objective: Practising navigating between multiple directories.
Commands Used: cd, /challenge/run
Approach: Changed directories multiple times and executed the challenge program from each required location.
Concepts Learnt: The current working directory determines the location from which commands are executed.
Practical Application: Moving between different directories while managing files and projects.

5. Implicit Relative Paths, From /

Objective: Understanding relative paths in Linux.
Commands Used: cd, challenge/run
Approach: Executed the challenge program using a relative path instead of its complete absolute path.
Concepts Learnt: Relative paths are interpreted based on the current working directory and do not begin with /.
Practical Application: Accessing nearby files and programs without repeatedly typing their complete paths.

6. Explicit Relative Paths, From /

Objective: Learning explicit relative paths.
Commands Used:cd, ./challenge/run
Approach: Changed the working directory to root and executed the challenge using ./ 
Concepts Learnt: The . symbol represents the current directory.
Practical Application: Executing programs using relative paths.

7. Implicit Relative Path

Objective: Learning how to execute programs from the current directory.
Commands Used: cd /challenge, ./run
Approach: Navigated to the challenge directory and executed the run program.
Concepts Learnt: Linux does not automatically execute programs from the current directory when only their names are entered.
Practical Application: Running files stored in the current working directory.

8. Home Sweet Home

Objective: Understanding the home directory shortcut and path expansion.
Commands Used: /challenge/run ~/a
Approach: Initially I tried using ~ and /home/hacker, but these did not work.
Used ~/a, which expands to /home/hacker/a while remaining within the three-character limit before expansion.
Concepts Learnt: The ~ symbol represents the home directory.
The shell expands ~ into the complete home directory path.
Practical Application: Quickly accessing and managing files inside the home directory without typing their full paths.
