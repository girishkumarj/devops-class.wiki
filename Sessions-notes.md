ROLE OF A DEVOPS:
•	The responsibility of Devops is to take care of release management of an app from dev to production. Also, maintain the infrastructure of that particular management.

TYPES OF LINUX:
•	¬Debian – uses Ubuntu-Server
•	Novell – uses SUSE server
•	RedHat – uses RHEL (most used LINUX in the market)

•	RedHat is part of an OpenSource. If any company pacts with OpenSource they’ve got to release their complete code to all (OpenSource).

**SESSION 1:**
Types of Cloud based (iaas) Web Services:
1.	Microsoft Azure
2.	Google Compute Engine 
3.	Amazon Web Services
4.	DigitalOcean
5.	HP Enterprise Converged Infrastructure
6.	IBM SmartCloud Enterprise

Q) What are SAAS softwares?



**SESSION 2:**  [MOSTLY ALL ABOUT CONNECTING TO SERVER/INSTANCE WITH GITBASH &XSHELL]
1.	Tools needed through this course
1.1.	GitBash (for windows) (For Mac, no need to install this. Use Terminal, instead) : It is an utility. It is used to connect servers (Linux machines). It is useful for once only.
I.	ssh-keygen -f devops [this will create PEM and PUB files]
II.	mv devops devops.pem   [RUN THIS TWO FILES ONCE YOU’VE INSTALLED THE GITBASH]
1.2.	Xshell (or) Putty (for windows only, no need for MAC) 
1.3.	Xftp (or) Winscp (for windows) (Cyberduck/Filezilla for MAC)
1.4.	Visual Studio Code (or) Notepad++ (or) Sublime (for Mac & Windows)


2.	Using GitBash, we generate PEM and PUB files.
3.	After that with Xshell, we import the PEM file in Xhsell software. (Tools -> User Key Manager -> Import (It will open the PEM file location. Choose the PEM file. Don’t overwrite it once it is generated).
4.	After dropping the PEM file in XShell, we go to “Google Cloud” and in that google cloud we open Metadata (Google Cloud -> Compute Engine –> MetaData -> SSH Keys -> Add the pub file data here).

Q) WHAT ARE THESE PUB, PEM FILES? WHERE TO COPY WHAT? 
A) WILL BE EXPLAINED DURING THE ANSIBLE CONCEPT

5.	Now create VM instance in Google Cloud Platform. (Compute Engine -> VM Instance -> Create). Copy the external IP address of that instance.
WAYS TO CONNECT INSTANCE/SERVER
6.	Now open GITBASH and type ssh -i devops.pem -l [UserName] [external IP address] (or) ssh -i devops.pem [UserName@ExternalIPAddress] to connect to the server/instance. 
6.1.	We can do this step using Xshell as well. Open Xshell ->Address Bar -> type [UserName@ExternalIPAddress].
6.2.	OR just insert External IP Address of the instance in the Xshell Address bar.
6.3.	We automate this procedure in Xshell [Properties(image) -> Authentication -> Enter Username and choose the available in User Key -> Click connect]. After doing this, whenever you wanna login into instance just copy and paste External IP address in the Xshell Address bar.
Q) Tired to connect to Server/Instance using Xshell but throwed an error “The selected user key is not registered in the remote host. Try again”.
 

Self-Notes:
•	It is always important to shut the servers whenever we stop working on it. 
•	Whenever we start the server the INTERNAL IP stays the same but the EXTERNAL IP changes.
Questions:
1)	Is it always necessary to shut the servers whenever we stop working on it in real time as well?



**SESSION 3:**
1.	As a LINUX admin, one would be dealing :
1.1.	Package Management
1.2.	Service Management
1.3.	User Management
1.3.1.	Users
1.3.2.	Groups
1.3.3.	Sudoers
1.3.4.	File/Dir Permissions
1.4.	Disk Management
1.5.	Network Management

LINUX:
1)	Basic:
a.	System info:

i.	H/W
1.	($/#) CPU: cat /proc/cpuinfo
2.	($/#) Memory: cat /proc/meminfo
3.	($/#) DISK: sudo fdisk -l

ii.	S/W
1.	OS Vendor: ($/#) cat /etc/*release
2.	OS Version: ($/#) cat /etc/*release
3.	OS Architecture: ($/#) uname -i

2)	User Notations:
a.	$ -> Normal user
b.	#  -> Root user (Like Administrator in Windows)
LINUX COMMAND SYNTAX:
	Command-name {options} {inputs}
•	Command name -> ex: uname, cat
•	Options -> always starts with ‘-‘ and have single character (ex: -i, -x, -s) (or) –(single word). Ex: --help, --verbose
•	Use - man {command name} to get more details and options about the command.


2.	FILES:

•	To search for a files/directories, we use “ls” command.

2.1.	Create File: touch {FIleName}
2.2.	Remove File: rm {FileName}
2.3.	Rename a File: mv {FileName} {NewFileName}
2.4.	Copy a File: cp {FIleName} {NewFileName}

•	“ls -l” command derives all the list of Files and Directories. In the list, the first character denotes the type ( ‘-‘   Regular File, ‘d’  Directory). 
Ex: - rw-rw-r--. 1 ec2-user ec2-user 0 May 18 20:33 Gidy (“-“ before rw at the front denotes that it’s file).
•	“ll” command is aliased to “ls -l” command.

**SESSION 4:**
1.	DIRECTORIES: 
a)	Linux Directory Structure:  

•	‘/’   Root directory
•	‘pwd’ command shows which directory we’re on.
•	‘cd’ command is used to move to different directories. Upon typing ‘cd’ it takes us to our own home directory. In order to move different directory give “cd {directory_name}”.
•	‘cd –‘ takes to the previous working directory you were on.
•	cd  takes to your home directory.
•	cd /  takes you to ‘/’ directory.
•	cd ..  takes you to parent directory (.. denotes parent directory, ‘.’ Denotes present working directory).

2.	CREATE A DIRECTORY:
a.	Syntax: mkdir {directory_name}
b.	In ls command results, the directory names are generally coloured. 

3.	REMOVE DIRECTORY:
a.	Sytax: rm -r {directory_name}

4.	RENAME DIRECTORY:
a.	Syntax: mv {directory_name} {new_directory_name}
b.	For instance, there are two directories, Dir1, Dir2, and if you rename Dir1 to Dir2 (mv Dir1 Dir2), it’ll move the Dir1 directory into Dir2 directory. It applies for the files as well. 

5.	COPY A DIRECTORY:
a.	Syntax: cp -r {directory_name} {new_directory_name}  applies to files as well.












**`SESSION 5:`** [Completely about "vi" editors and it's operational commands]

1.	Editor: There are different types of editors  vi / vim / nano / gedit / notepad++ 

•	Vi editor: There are 3 modes, helps in certain operations in certain mode.

i)	ESC mode
ii)	COLON mode
iii)	INSERT mode

	: button
	ESC	INS button	ESC
	Insert Mode


	To switch the from ESC mode to Colon mode  press “:” (it would automatically switch to colon mode).
	To switch from Colon mode to ESC mode  press “ESC” button.
	To switch from ESC mode to Insert mode  press “INSERT” button (if using mac os  press “i”).

i)	ESC mode: When a file is opened in the vi editor, it opens in ESC mode. ($ vi sample)

Major operations in ESC mode:
OPERATIONS	SYNTAX
Search  (a word)	“/ {word}” (ex: / shutdown)
Copy a line	“yy” (Go to a particular line and press ‘YY’. If you want to copy multiple lines, then go to that particular and press ‘y’ for required number of times.

Paste a line	“p” / “np” – if you wanna paste multiple times.
Delete a line	“dd” / “ndd” – if you wanna delete multiple times. It don’t actually delete the line but cuts it.

Copy a word	“yw”/ ”nyw” (for multiple words)
Paste a word	“p”/ ”np” (for multiple words)
Undo	“u”



ii)	Insert mode: Let’s you to write or enter a content in the file.
iii)	Colon mode: 
Operation	Syntax
Save a file	:w
Quit	:q
Save and Quite	:wq
Quit the file without saving	:q!
Search	:/(word)
Search & Replace	:%s

Set numbers in editor	:set nu  
Remove set number in editor	:set nonu
Case insensitivity 	:set ic    / :i (substitute)
No Case insensitivity 	:set noic





LINUX:

There are three types of modes
1)	ESC mode: You go to ESC mode by default, otherwise press ESC button – (Things we can do in this mode: Search [ / (search word)]
, copy a line, paste a line, delete a line, copy a word, copy a line, paste a word, undo)
2)	Colon mode
3)	Insert mode

Session 11th may:

Q) how to write a script to search for a file or directory in multiple server at once?

