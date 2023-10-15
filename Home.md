`mkdir ~/.ssh`
`chmod 700 ~/.ssh`

`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`



The commands you provided are related to setting up a secure environment for SSH keys. Here's what each command does:

mkdir ~/.ssh:

This command creates a directory named .ssh in the user's home directory (indicated by the ~).
The .ssh directory is traditionally where SSH-related configuration and key files are stored on Unix-based systems. It might contain your SSH private and public keys (id_rsa and id_rsa.pub respectively), as well as other configuration files related to SSH.
chmod 700 ~/.ssh:

This command sets the permissions for the .ssh directory.
chmod is used to change the permissions of a file or directory.
700 in terms of permissions means:
The owner (user) has read (r), write (w), and execute (x) permissions: rwx.
The group and others have no permissions: ---.
In simpler terms, only the owner of the .ssh directory can read, write, or enter the directory, while no one else (neither group members nor others) can access it in any way. This is a security measure to protect sensitive SSH-related files from being accessed by unauthorized users.
In essence, these commands are ensuring that the .ssh directory exists and that its contents are kept secure from unauthorized access.




User
why does it name 700
ChatGPT
The number 700 in the chmod command refers to the permission mode set for a file or directory in Unix-like operating systems. This mode is represented using octal (base-8) notation. Let's break down how this numbering system works:

In Unix-like systems, there are three types of permissions:

Read (r): Represented by the number 4.
Write (w): Represented by the number 2.
Execute (x): Represented by the number 1.
And there are three types of user classes to which these permissions can be assigned:

User (u): The owner of the file.
Group (g): The group associated with the file.
Others (o): Everyone else.
The octal permission mode 700 can be broken down as follows:

The first digit (7) refers to the owner's permissions.
The second digit (0) refers to the group's permissions.
The third digit (0) refers to the permissions for everyone else.
For the number 7 (in the context of 700):

4 (read) + 2 (write) + 1 (execute) = 7
Thus, 700 means:

The owner (user) has read, write, and execute permissions (rwx).
The group has no permissions (---).
Others have no permissions (---).
In simpler terms, only the owner of the file or directory can read, write, and execute (or enter, in the case of a directory), while everyone else (group members and others) has no permissions at all.


`eval "$(ssh-agent -s)"`
`ssh-add ~/.ssh/id_rsa`

`cat ~/.ssh/id_rsa.pub`

`git remote set-url origin git@github.com:USERNAME/REPOSITORY.git`

`ssh -T git@github.com`


How to copy all files from folder to different folder through CMD?
cp /path/to/source/*.txt /path/to/destination/

cp /path/to/source/{file1.txt,file2.txt,*.jpg} /path/to/destination/


ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh-add ~/.ssh/id_rsa
Identity added: /home/ubuntu/.ssh/id_rsa (vikasdeep.shukla.ext@bayer.com)
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ cat ~/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDG30lztNW2yoAeGjMwGSuULiLM8SZ05w2nR3dtsOtGM6ZQYQle6HioFGR7RCCHRa14/O57Mrn1rycaXnNJcF9YSKGbXMMfuxM03DPzI/5vH0e7+9jUTsfFFt3JlII9AawwbDFj4DUNonUHZNWO45oqxohm3HK0ua/BwBYmJ0KLDZBqg9RTg9pK3TUiOH7EGCaprkbBs/nlpdSl+9bQ2VOdaO7bg1uOd/I4PDflifRubdcDvA58FQcI4hspU8O4gvSPyOMzUWZ5UFzI6RrhBw0WvYCXZoGQxIclw3q9h1xoaQ0OPgtKdpXcOaTtX9ROuaCsDA7fZBByK30ZNaPPCVFVoRr2lKU05DWVGy8iXZOaFMmfdgC/ksr0G1MfpcU2/EOgaJ/h6M/0IC61PadyiV7541+VmtllRD9I7QtRUyStUY1078tMzFfwhEh8eB67mqFcoik8bPRtWmpqMA8K3uPA4Z4T9CXwYr2bNXD1xkD3nUL7AQei9AvlYXwP4UlIbljnN/bY42Yd08rcVty3ig0QQz/nX0Ftxixfq019iEgCsCNLofUZpalzBC4JFnGn+fkomoN6vWpztq+CCQegg15CM5Fwj66gM0YxNnCTn7Zsl8gYEvy6K7gkLnSrDbITvKeT6Sd0IQhAxNxiTXGxEgiqgnXlhnr68YZWBJqnkJAlCQ== vikasdeep.shukla.ext@bayer.com
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ git remote set-url origin git@github.com:bayer-int/REPOSITORY.git
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh -T git@gitgithub.com
ssh: connect to host gitgithub.com port 22: Connection timed out
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh -T git@gitgithub.com
ssh: connect to host gitgithub.com port 22: Connection timed out
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ git remote set-url origin git@github.com:bayer-int/bamboobridge-corn-commercial-report.git
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$ ssh -T git@gitgithub.com
ssh: connect to host gitgithub.com port 22: Connection timed out
ubuntu@run-6527521f56af3a46ee9d1cbb-gpd9n:/mnt/bamboobridge-corn-commercial-report$




