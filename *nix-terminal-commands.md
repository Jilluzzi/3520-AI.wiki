
Command | Flags/Params | Author | Description/Notes
-- | -- | -- | --
[cat](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#cat) | file | Jordyn Illuzzi | Concatenates a file(s) and displays results
  | file1 file2 file N | Jordyn Illuzzi | This will show the content of each the files listed
  | -n | Jordyn Illuzzi | This will show the contents the file with each line numbered
[cd](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#cd) | directory | Dylan Gallagher | cd stands for change directory and can be used to move from one directory to another
  | ~ | Dylan Gallagher | this flag takes you back to your home directory
  | .. | Dylan Gallagher | This flag takes you back to the previous directory that you were in
[chmod](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#chmod) | file/dir | Jordyn Illuzzi | chmod changes the permissions of each given file according to mode given
[cp](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#cp) | file 1 file 2 | Dylan Gallagher | cp command creates a copy of the contents of the file or directory that is specified by the name
[grep](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#grep) | keyword file | Jordyn Illuzzi | grep command searches through the file, looking for matches to the pattern specified.
  | -l | Jordyn Illuzzi | This checks whether a file contains a particular string
[head](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#head) | file | Dylan Gallagher | command writes to standard output a specified number of lines or bytes of each of the specified files
  | -n | Dylan Gallagher | -n allows you to print the first number of lines you specify
[help](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#help) | command | Jordyn Illuzzi |command that's used to provide more information on another command
[history](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#history) | | Dylan Gallagher | The history command allows you to view previously executed commands
[less](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#less) | file | Jordyn Illuzzi |shows a file's contents one screen at a time
[ls](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#ls) |  | Dylan Gallagher | ls command list the files in the directory you are in
  | -a | Dylan Gallagher | This flag will show all files in the directory, even the hidden ones
  | -l | Dylan Gallagher | -l stands for long listing format and displays more information about all the files in the directory
  | -h | Dylan Gallagher | -h stands for human readable and will show | Print sizes in human-readable format
[mkdir](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#mkdir) | directory | Jordyn Illuzzi |allows users to create or make new directories
[mv](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#mv) | file 1 file 2 | Dylan Gallagher | mv command allows you to move files from one directory to another
[pwd](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#pwd) | |Jordyn Illuzzi |writes to standard output the full path name of your current directory (from the root directory)
rm | file | Dylan Gallagher | rm removes files you specify
  | -r | Dylan Gallagher | removes directories and their contents recursively
  | fil*e | Dylan Gallagher |
  | *file | Dylan Gallagher |
  | file* | Dylan Gallagher |
[split](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#split) | file | Jordyn Illuzzi |breaks files into smaller parts and is used for analyzing large text files with many lines
  | -b | Jordyn Illuzzi |divides the file according to size
  | -l | Jordyn Illuzzi |enables users to set the number of lines per file
sort | file | Dylan Gallagher | The sort command can sort data alphabetically or numerically in ascending or descending order
[tail](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#tail) | file | Jordyn Illuzzi | prints the last few lines (10 lines by default) of a certain file, then terminates
  | -n | Jordyn Illuzzi | displays a different number of lines as specified
touch | file | Dylan Gallagher | Allows you to modify the time stamps for accessing a file
  | -m | Dylan Gallagher | change only the modification time
  | -a | Dylan Gallagher | change only the access time
[!](https://github.com/Jilluzzi/3520-AI/wiki/*nix-terminal-commands#!) |  | Jordyn Illuzzi | executes specific commands from the history
who |  | Dylan Gallagher | This prints information about the user who is logged in

# CAT
The term "cat" is an abbreviation for concatenate. This command shows the contents within a file. When adding different flags to this command, you are able to customize how and how much you view the contents of these files. 
## Flag and Parameters 
###  File1 File2 File N
This flag will show the contents of each of the specified files. This flag is used when wanting to see/show the contents of multiple files at one time. 
### -n 
This flag allows you to customize how you view the contents of the file. More specifically, the "-n" flag lets you view the contents with each line numbered. 
# CD

# CHMOD
Chmod stands for "change mode". The chmod command and its different flags or parameters allow the control of who can access files, search directories, and run scripts. This command achieves this by altering Linux file permissions. When using "file/dir" with chmod, this allows you to change the permissions of a file (ex. adding or removing user access, changing the directory where the file is stored). 
# CP

# GREP
Grep stands for "global regular expression print". The grep command allows you to set a key for a specific word, number, character, etc., and will then search through the file, looking for those specific keys. Using different flags in association with the standard grep command, allows you to specify what you are looking for. Standard grep searches for a listed keyword within a file. 
## Flag and Parameters 
### -l
The "-l" flag allows you to search whether a file contains a particular string. This can be incredibly useful when you know exactly what string you are looking for and do not have time to search by other variables. 
# HEAD

# HELP
The help command is one of the most useful commands, for its purpose is to provide you with online information about the available list of commands as well as the shell environment you are working in. To use the command, type "help" into the command line followed by the command that you wish to learn more about. 

# HISTORY

# LESS
The less command allows you to view the contents of a file one screen at a time. This is useful when needing to comb through a longer file or when you do not know what exactly you are searching for. This command makes it much easier to view all contents in a large file by displaying only one page at a time. 

# LS

# MKDIR
The command mkdir is an abbreviation for "make directory". This command allows users to create or make new directories. Furthermore, this command also allows users to set permissions for those new directories. The mkdir directory command (aka the standard mkdir command) allows you to create a new directory in your current location. 

# MV

# PWD
The command pwd stands for "print working directory". This command writes to standard output the full path name of your current directory (from the root directory). This command is helpful when wanting to know where you are and what your directory path is. 

# RM

# SPLIT
The split command does exactly what you would expect it to do - split things. This command allows you to split a file into different pieces. The way the file is split can vary based on what flag you use. 
## Flag and Parameters 
### -b
The -b flag allows you to split a file based on a specific number of bytes. This flag is useful when you have an extremely large file size-wise, and would like to separate that one large file, into equal, smaller files. 
### -l
The -l flag allows you to split a file based on a specified line number. This flag is useful when you know exactly where you would like one file to end and another to begin. A note to remember is that the default line number is 1,000 if not otherwise specified. 
# SORT

# TAIL
prints the last few lines (10 lines by default) of a certain file, then terminates.
## Flag and Parameters 
### -n
The -n flag displays a different number of lines as specified. This flag is useful when you know how much of the end of a file you want to see because you do not have to look at the entire file to look at the small section that you need. 
# TOUCH

# !
The ! command is used as a logical negation operator and provides arguments from previously executed commands in your history. This is useful when wanting to run a previous command with or without modification, with ease. 

# WHO
