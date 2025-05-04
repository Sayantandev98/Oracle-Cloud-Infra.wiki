# 1. login to Putty

command: Sayantan@20.57.132.184

![image](https://github.com/user-attachments/assets/8223aa78-acb2-4714-8728-f20d848c6df4)

# 2. Login as Root

Command: sudo -i

![image](https://github.com/user-attachments/assets/521f5f0b-342b-4158-8b18-327d3d16350d)

# 3. List all files

Command: Ls -ltr

![image](https://github.com/user-attachments/assets/e3556ffb-5421-40d4-a449-b414e5b32b63)

# 4 . Change directory to Root directory

Command: cd root

# 5. What is the purpose of the below commands

* /bin: It contains essential user binaries — basic command-line programs that are required for all users. It Contains core utilities needed to boot the system and run in single-user mode.

* /boot: Contains boot loader files which is essential for booting the OS.

* /dev: Contains device files for hardware

* /etc: Contains system-wide configuration files. Eg: Passwd

* /home: Contains user home directories. Eg: /home/sayantan

* /lib: Contains shared libraries needed to boot and run basic commands in /bin and /sbin

* /media: Temporary mount point for external devices(USB) that are auto-mounted.

* /mnt: A generic mount point for manually mounting filesystems like NFS or ISO files.

* /opt: Used for optional software packages like often third-party or commercial software is installed here.

* /root: Home directory of the root user. Only accessible by the superuser.

* /srb: Contains all data for services for web servers, FTP.

* /temp: Contains temporary files.

* /var: Represent variable files like log, spool, file.

* /usr: Contains user utilities and applications.It’s like a second root.

![image](https://github.com/user-attachments/assets/67277494-a9a4-4b2c-99e6-b62d5400556f)

# Create and Edit Files and folders

* Create a folder: mkdir OCI_Day3

![image](https://github.com/user-attachments/assets/ee248c14-3a57-476d-9568-a3e378623113)

* Create a File in the created folder: 

cd OCI_Day3

touch File1.txt

![image](https://github.com/user-attachments/assets/66c778c6-f5fa-4588-88b3-617aa9e11be4)

* Edit the file: vi File1.txt

'i' for INSERT mode

Type your Info

'ESC' to come out of INSERT mode

':wq!' for Saving the File

![image](https://github.com/user-attachments/assets/85d939e3-b3d4-4c4c-bcde-6c354ac057f2)

':q!'- Exit without Saving

* View Edited File: 'cat' command

cat File1.txt

![image](https://github.com/user-attachments/assets/cf214728-1953-48da-a09e-ecb985c271ca)

* To delete the files: 'rm' command

rm File1.txt

* To delete batch files: 'rm -r'

rm -r .logs*

* To delete batch files without confirmation prompt: 'rm -rf'

rm -rf .logs*