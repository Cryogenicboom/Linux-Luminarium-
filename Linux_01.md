# 0. Linux Basic Commands
	### 1. CAT
		read out the files, it can also concatenate multiple files.
		`grep` helps to search for specifics elements - text in the files, it returns each line having element 'SEARCH_STRING'.
		```Shell
		  hacker@dojo:~$ grep SEARCH_STRING /path/to/file
		```
		`diff` compares two files, line by line and outputs the differences between them. Below, 2c2 means file1's second line is different from file2's second line. xay - means file1 had x lines, but then file2 has yth new line.
		```Shell
		  hacker@dojo:~$ cat old
		  pwn
		  hacker@dojo:~$ cat new
		  pwn
		  college
		  hacker@dojo:~$ diff old new
		  1a2
		  > college
		```
	## [SHEBANG](https://linuxize.com/post/bash-shebang/)
	It is an interpreter directive, you need to run the script as `./script_name`, to let the shebang line execute and use the interpreter it wants. writing `bash script_name` would override the shebang and use bash.
	### 2. ls -al
		list hidden files. Hidden files name start with a dot `.`
		What might be difference between `ls -al` and `ls -a`. ls -a gave me more info than ls -al.
	### 3. find
		` $ find / -name file_name` ; this will find file_name in whole system.
	### File types
		- : regular file,    d : directory,     l : symbolic link,    p : pipe,   c : character device file (hardware that produces data, like microphone),        b : block device file (hardware that store or loads blocks of data, hard drive),     s : unix socket (local network connection)
		**ls -ld** gives out these details about a file. ls -ls path/to/your/file
	### 4. Symbolic Link ( ln -s )
		when one file contains nothing but path to another file. that file is symbolically linked.
		`ln -s file1 file2` ; file1 now contains file2's path
		links are relative to directory, so moving the file, link no longer works.
		This is called Soft link.
		Hard Links ` ln file1 file2` ( no -s used ) ; file1 and file2 now both shares same inode of data, that means if file2 is deleted, file1 will retain that inode's data.
		Symbolic links are created with the `ln` command using the syntax `ln -s TARGET LINK_NAME`. `TARGET` is the path that the link will point to, and `LINK_NAME` is the new path you are creating.
		```Shell
		  hacker@dojo:~$ cat /tmp/myfile
		  This is my file!
		  hacker@dojo:~$ ln -s /tmp/myfile /home/hacker/ourfile
		  hacker@dojo:~$ cat ~/ourfile
		  This is my file!
		  hacker@dojo:~$
		```
	### 5. Globbing
		Globbing is the shell’s expansion of wildcard patterns into matching file and directory names, and it happens before the command runs.
		When you write a command containing `*`, `?`, or `[...]`, the shell looks at the current directory, replaces the pattern with every name that matches, and only then executes the command with that list of names as arguments.
		The asterisk `*` matches any sequence of characters, including none. List every file ending in `.txt`:
			> ls *.txt will output --> notes.txt  report.txt  todo.txt
		The question mark `?` matches exactly one character. This matches `file1.log` and `fileA.log` but not `file10.log`, because `?` stands for a single character only
		Mixing Globes
	### 6. grep
		` grep 'pattern_to_find' file.txt `
			While normal `grep` shows lines that MATCH a pattern, `grep -v` shows lines that do NOT match a pattern. Below command filters out the line containing world.
				```Shell
				  hacker@dojo:~$ cat data.txt | grep -v world
				```
	### 7. sed
		`sed` provides an easy way to substitute patterns in text with a different word. The syntax for matching and replacing is simple:
			` sed "s/oldword/newword/g" `
				`s/` - substitute
				  `oldword` - the word to replace  
				  `newword` - the replacement for `oldword`  
				  `/g` - global (search for all occurrences of the pattern)  
# 1. Pipeline
every process in Linux has three initial, standard channels of communication, these are called File Descriptor;  FD is a number that *describes* a communication channel in Linux.
	FD(0) : ` stdin ` : Standard *Input* is the channel through which the process takes input.
	FD(1) : ` stdout ` : Standard *Output* is the channel through which processes output normal data.
	FD(2) : ` stderr` : Standard *Error* is the channel through which processes output error details.
Output redirection ` > ` always write over the file, sometimes we might want to append into file, without deleting old contents. that is done using ` >> `.
To direct outputs or inputs into specific channels;
	```Shell
	  hacker@dojo:~$ echo hi 1> asdf
	  hacker@dojo:~$ /challenge/run 2> errors.log
	  hacker@dojo:~$ some_command > output.log 2> errors.log
	```
` program_generating_output > file.txt ` | ` program_wanting_input < data.txt `
what if you wanted to `grep` through errors directly?  The `|` operator redirects *only standard output* to another program, and there is no `2|` form of the operator. It can *only* redirect standard output (file descriptor 1).
**The shell has a `>&` operator**, which **redirects a file descriptor to another file descriptor**. This means that we can have a two-step process to `grep` through errors: first, we redirect standard error to standard output (`2>& 1`) and then pipe the now-combined stderr and stdout as normal (`|`)
### 1.1 tee ( Tee splitter )
	When you run a command, you often want to see its output and save it to a file at the same time. A plain `>` redirect writes the output to a file, but nothing is shown on the screen.
	  The `tee` command reads from the standard input and writes to both standard output and one or more files at the same time.  
	The most basic usage of the `tee` command is to display the [standard output](https://linuxize.com/post/what-is-stdin-stdout-and-stderr-in-linux/) (`stdout`) of a program and write it to a file.
	```Shell
	  hacker@dojo:~$ command_1 | command_2
	  Command 2 failed!
	  hacker@dojo:~$ command_1 | tee cmd1_output | command_2
	  Command 2 failed!
	  hacker@dojo:~$ cat cmd1_output
	  Command 1 failed: must pass --succeed!
	  hacker@dojo:~$ command_1 --succeed | command_2
	  Commands succeeded!
	```
		at line-3, we intercept the flow of data between cmd_1 and cmd_2 and store whatever is going between them in cmd_1_output, then we later inspect it to read the problem.
### 1.2 Process Substitution
	usecase :
		Sometimes you need to compare the output of two commands rather than two files. You might think to save each output to a file first:
		```
		  hacker@dojo:~$ command1 > file1
		  hacker@dojo:~$ command2 > file2
		  hacker@dojo:~$ diff file1 file2
		```
		Interestingly, we can go further, and hook input and output of programs to *arguments* of commands. This is done using [Process Substitution](https://www.gnu.org/software/bash/manual/html_node/Process-Substitution.html). For reading from a command (input process substitution), use `<(command)`. When you write `<(command)`, bash will run the command and hook up its output to a temporary file that it will create. This isn't a *real* file, of course, it's what's called a *named pipe*,
### 1.3 TEE
	As `tee` says in its manpage, it's designed to write to files and to standard output:
	You can duplicate data to two files with `tee`:
	    
	```
	  hacker@dojo:~$ echo HACK | tee THE > PLANET
	  hacker@dojo:~$ cat THE
	  HACK
	  hacker@dojo:~$ cat PLANET
	  HACK
	```
	And you've used `tee` to duplicate data to a file and a command:
	    
	```
	  hacker@dojo:~$ echo HACK | tee THE | cat
	  HACK
	  hacker@dojo:~$ cat THE
	  HACK
	```
	**Another way to pipe the data : **
		```Shell
		  hacker@dojo:~$ echo hi | rev
		  ih
		  hacker@dojo:~$ echo hi > >(rev)
		  ih
		  hacker@dojo:~$
		```
