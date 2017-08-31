UNIX:
* Users communicate with the kernel through a program known as the shell.
* The shell is a command line interpreter; it translates commands entered by the user and converts them into a language that is understood by the kernel.
* userId and password are both case-sensitive.

Main concept that unites all the versions of Unix :

Kernel : 
* heart of the operating system. It interacts with the hardware and most of the tasks like memory management, task scheduling and file management.

Shell :
* shell is the utility that processes your requests. When you type in a command at your terminal, the shell interprets the command and calls the program that you want.
* shell uses standard syntax for all commands. C Shell, Bourne Shell and Korn Shell are the most famous shells which are available with most of the Unix variants.

Commands and Utilities:
* cp, mv, cat and grep, etc. are few examples of commands and utilities which you can make use of in your day to day activities.
* There are over 250 standard commands.

Metacharacters:
* have a special meaning in Unix.
* For example, * and ? are metacharacters. We use * to match 0 or more characters, a question mark (?) matches with a single character.

Files and Directories:
* All the data of Unix is organized into files.
* All files are then organized into directories.
* These directories are further organized into a tree-like structure called the filesystem.

File Management:
* In Unix, there are three basic types of files - (Ordinary files, Directories , Special Files)
* Ordinary Files:
	* file on the system that contains data, text, or program instructions.
	* use the vi editor to create ordinary files on any Unix system.
* Directories :  
	* store both special and ordinary files.(similar to windows folders).
* Special Files: 
	* special files provide access to hardware such as hard drives, CD-ROM drives, modems, and Ethernet adapters.
	* Other special files are similar to aliases or shortcuts and enable you to access a single file using different names.
* In ls -l command  listing example, every file line begins with a d, -, or l
Prefix & Description
	* - -> Regular file, such as an ASCII text file, binary executable, or hard link.
	* b -> Block special file. Block input/output device file such as a physical hard drive.
	* c -> Character special file. Raw input/output device file such as a physical hard drive.
	* d -> Directory file that contains a listing of other files and directories.
	* l -> Symbolic link file. Links on any regular file.
	* p -> Named pipe. A mechanism for interprocess communications.
	* s -> Socket used for interprocess communication.

* Single dot (.) − This represents the current directory.
* Double dot (..) − This represents the parent directory.

Hidden Files:
* invisible file is one, the first character of which is the dot or the period character (.)
Some common examples of the hidden files include the files
	* .profile − The Bourne shell ( sh) initialization script.
	* .kshrc − The Korn shell ( ksh) initialization script.
	* .cshrc − The C shell ( csh) initialization script.
	* .rhosts − The remote shell configuration file.
	
Vi editor:
* used to  create ordinary files on any Unix system.
* vi filename - command will open a file with the given filename.
Editing Files:
	* press key i to come into the edit mode.
	* Press the key esc to come out of the edit mode.
	* Press two keys Shift + ZZ together to come out of the file completely.
* you can use the following keys to move inside a file −
	* l key to move to the right side.
	* h key to move to the left side.
	* k key to move upside in the file.
	* j key to move downside in the file.
	
Directory Management:
* directory is a file the solo job of which is to store the file names and the related information. 
* All the files, whether ordinary, special, or directory, are contained in directories.
* The tree has a single root node, the slash character (/).
 Absolute/Relative Pathnames:
 * A pathname is absolute, if it is described in relation to root, thus absolute pathnames always begin with a /.(EX: /etc/passwd).
 * relative to your current working directory. Relative pathnames never begin with /.
 
File Permission / Access Modes:
* Every file in Unix has the following attributes(owner,group,other(world) permissions.
* Owner permissions − determine what actions the owner of the file can perform on the file.
* Group permissions − determine what actions a user, who is a member of the group that a file belongs to, can perform on the file.
* Other (world) permissions − The permissions for others indicate what action all other users can perform on the file.
* permissions are broken into groups of threes, and each position in the group denotes a specific permission, in this order: read (r), write (w), execute (x).
Ex : -rwxr-xr--- it's a regular file 
(2-4) - characters represnts permissions for the file's owner.
(5-7) - consists of the permissions for the group to which the file belongs.
(8-10) represents the permissions for everyone else.

Changing Permissions:

* [chmod] - used to change the file or the directory permissions.
* There are two ways to use chmod — the symbolic mode and the absolute mode.
chmod with Absolute Permissions:
	* 0	No permission	---
	* 1	Execute permission	--x
	* 2	Write permission	-w-
	* 3	Execute and write permission: 1 (execute) + 2 (write) = 3	-wx
	* 4	Read permission	r--
	* 5	Read and execute permission: 4 (read) + 1 (execute) = 5	r-x
	* 6	Read and write permission: 4 (read) + 2 (write) = 6	rw-
	* 7	All permissions: 4 (read) + 2 (write) + 1 (execute) = 7	rwx

Changing Owners and Groups:
* while creating an account on Unix, it assigns a owner ID and a group ID to each user.

SUID and SGID and sticky bit Permissions:
* 3 special permission that are available for executable files and directories.

Set-user Identification (SUID):
* Have you ever thought, how a non-root user can change his own password when he does not have write permission to the /etc/shadow file. hmmm… interesting isn’t it? Well to understand the trick check for the permission of /usr/bin/passwd command :
* When a command or script with SUID bit set is run, its effective UID becomes that of the owner of the file, rather than of the user who is running it.
* – The setuid permission displayed as an “s” in the owner’s execute field.

Set-group identification (SGID):

Sticky Bit:




Commands:

login related: 

* [whoami] - lists the account name associated with the current login.
* [users] or [who] or [w] - lists down information associated with the users logged in the system.

File Related:

* [ls] 	  - list the files and directories stored in the current directory.
Options:
	* [ls -l] - would help you to get more information about the listed files.
	* [ls -a] - list the invisible files.
* [cat]   - used to see the content of a file.
Options:
	* [cat -b] - display the line numbers along with content of a file.
	
*[wc filename]  -  get a count of the total number of lines, words, and characters contained in a file.
Ex: wc -b test display (2  19 103 filename) - lines,words,bytes,filename.

*[cp] - copy of a file use the cp command.
* basic syntax of the command is [cp source_file destination_file].

* [mv] - used to rename a file or directory. 
* mv command will move the existing file completely into the new file. In this case, you will find only newfile in your current directory.
* syntax: mv old_file new_file.

* [rm] - used to delete an existing file.
* It is better to use the -i option along with rm command.
* You can remove multiple files at a time with the command given [$ rm filename1 filename2 filename3]

Directory Related:
* [pwd] -  to print the current working directory.

* [mkdir dirname] - create directories.[Ex: mkdir test]
Options:
	* [mkdir -p dirname]  - creates all the necessary directories for you. Ex: [mkdir -p /tmp/amrood/test]
	
* [rmdir dirname] - removes directory.
* Note − To remove a directory, make sure it is empty which means there should not be any file or sub-directory inside this directory.
You can remove multiple directories at a time as follows −[rmdir dirname1 dirname2 dirname3].

* [cd dirname] - change directories.

* directories . (dot) and .. (dot dot)
* filename . (dot) represents the current working directory.
* filename .. (dot dot) represents the directory one level above the current working directory, often referred to as the parent directory.

Changing Owners and Groups: 
* [chown] - stands for change owner and is used to change the owner of a file.
Syntax: chown user filelist - The value of the user can be either the name of a user on the system or the user id (uid) .

* [chgrp] - stands for "change group" and is used to change the group of a file.  
Syntax: chgrp group filelist - value of group can be the name of a group on the system or the group ID (GID) of a group on the system.




