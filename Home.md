```shell
echo <something> : print to screen
chsh: change shell ie sudo chsh -s /bin/sh bob
env : get all enviroment variables
echo $<environement variable> - displays a specific environment variable
export VARIABLE=Value - create a new environemnt variable and set value - not persistent - modify ~/.profile for persistence
df -hP # Disk Filesystem Command prints out details about all the mounted files systems.
$PS = shell prompt layout
ls: list files and directories
cd: change directory
pwd: print working directory
mkdir <directory>: make a directory
mkdir -p <directory/subdir1/sudir2: make a directory hierarchy
cd new_direectory; mkdir www; pwd : use semi colon to run multiple commands
rm -r <directory>: remove a directory
rm <file>: delete a file
cp <file1> <file2>: copy a file
cp -r <my_dir1> /tmp/<my_dir1>: copy a directory
touch <file>: create a new file no content
cat > <file>: add content to file then <CTRL-D> to exit  *
cat <file>: view contents of a file
mv <oldfilename> <newfilename>: move (rename) file - if source and destination are the same its just rename
mv folders (adds)
tree: show directory and files in tree format
dmesg > dmesg.`date +%m.%d.%Y`.txt
dmesg
tail -f /var/log/{messages,kernel,dmesg,syslog}
whatis <command> - fast onle line answer (summary from man pages) to what a command does
ls /etc/*release*: list OS release files
cat /etc/*release*: display contents of release file for more granular information

ip addr add 10.1.1.1/24 dev enp0s3 or eth0 - set initial ip at the console.
ip addr del 10.1.1.1/24 dev enp0s3
route : the the kernel routing table
ip route - add routes
ip link
sudo ip link set dev eth0 up

DNS
/etc/resolv.com
namesever	10.1.1.1
search mycompany.com  prod.mycompany.com
lookup /etc/nsswitch.conf change hosts: dns files to use dns before /etc/hosts

ALIAS
Run: alias up=uptime
echo 'alias up=uptime' >> ~bob/.profile

DOCKER or VM
cat /proc/self/cgroup

```

### vi or vim basic

```shell
vi has 2 modes: command mode (default when starting the program) and insert mode
command mode: issue commands and manipulation against the file but you CANNOT write new content to the file
vi filename: opens file
goto insert mode: <i> or <insert>
goto back to command mode: <esc>
command mode:
move around: arrow keys or kjhl
delete character: x
delete line: dd
copy a line: yy
paste: p
scroll up: CTRL + u
scroll down: CTRL + d
commands:  :
save the file:  :w or :w <filename>
quit: :q
save and quit: :wq
find word: /<word>
move to the next occurence of the find word:  n
```

### User Account

```shell
root user uid = 0
whoami : echo current user logged in
who : list all users that are logged in
id: give users userid (uid #) - gorup id (gid #) and groups the user belongd too (group)
su <username> switch user: 
su -c "whoami" running a command as another user. not recommended - use sudo instead
ssh: connect to remote linux server ie <username>@10.1.1.1
give user sudo:  edit /etc/sudoer
run a command with root priv: sudo command

UID: user account identifier that is unique for each user in the system
GID: unique group identifier
/etc/passwd : file for stored user information - never edit with text editor

grep -i ^stephen /etc/passwd
stephen:x:1000:1000:stephen,,,:/home/stephen:/bin/bash

/etc/group: group: collection os users organized based on common atrributes - if a user is not assigned to a group, by default he is put in a group and gid being the same as uid

/etc/shadow conatains actual password information
username:password:lastchange:minage:maxage:warn:inactive:expdate
notes - age is days since january 1st 1970
min: minimum days before user can change password
max: days before user has to change password

prevent root logon: set shell to /usr/sbin/nologin
sudo: located in /etc/sudoers

useradd <user> : create user
passwd <user> : set password
userdel : delete user
groupadd -g 1011 developer : create groups
groupdel developer - delete group
```

![34a3965b8a5c3158b0a691dd4ef90c7e.png](:/8baf4faaf9f145aeb771fd097397c6cf)

### download file

```shell
curl https://somewebsite/somefile.txt -o  #without -o will just display the file to screen
wget https://somewebsite/somefile.txt -o <filename.txt>
```

### Package managers

package managers help you install software on the machine
centos uses RPM (Red Hat Package Manager)
packages are bundled into packages with the extention .rpm
install using rpm does not install dependancies the application may have - for this we have yum
yum is a highlevel package manager that will install depandencies and libraries and application may have but still uses rpm underneath
yum searches local and remote repositores that contain 1000s of packages
yum repo list: `/etc/yum.repos.d`

```shell
rpm -i <package.rpm>: install package
rpm -e <package name>: unistall a package
rpm -q <package name>: query a package

yum install ansible: install ansible and all of its depandent packages recursively such as python and python dependancies


yum repolist: get the list of repos available on system
yum /etc/yum.repos.d : show the files that contain the repo config
cat /etc/yum.repos.d/CentOS-Base.reo : you will see the url of the repo - you can browse there to get packages and versions avaialble

yum list ansible: show latest version and repo it belongs too
yum --showduplicates list ansible: shows all version in every repo
yum install ansible-2.4.2.0: installs a specific verion if available in a repo
yum remove <package>: removes the package from system

```

### Services

once you install software that runs as server, it will create services that run in the background. you need to make sure these service are running and that they startup after a reboot and that they start in the right order. (as some services have depandancies)

`systemctl` is the command that manages systemd services

```shell
systemctl status <service>: check status of service
systemctl enable <service>: enables service to start at system boot
systemctl disable <service>: prevents service to start at system boot
systemctl start <service>: start service
systemctl stop <service>: stop service
```

### File Commands

```shell
du: disk usage
du -sh <filename>: shows directory or filename usage in human readable format
ls -lh long list huma readable
tar -cf output.tar file1 file2.. - (tape) -c reate archive of files aka tarballs add -z to compress
tar -tf: see the contents of the tarball
tar -xf: extract the contents of the tarball
gzip /home/bob/python.tar = python.tar.gz
bzip2, gzip, xz: compression programs
find /path/to/search -name filename.ext
grep: print lines matching a pattern
grep <keyword> filename.ext: use -i for case insensitive
grep -r <keyword> </path/: use -r to search every file in a directory for pattern match
grep -v <keyword> filename.txt: print every line that DOES NOT contain keyword
grep -w <pattern> : search the whole word pattern only - ie exam witll only return exam and not examples
grep -A1 or B1 <pattern> filename.ext: print match and include one line above or beloow
```

### IO Redirection

There are 3 datastreams created when you launch a linux command.

```
stdin - standard input string - this accepts text as its input - ie cat sample_text.txt
stdout - standard output - is the text output from the command
stderr - standard error - error messages from the command are sent through standard error stream with IO redirection.

Note: the standard input, output, and error can be redirected to text files
```

![3a2adbf44ff626fdaaefc6b18467b674.png](:/f59a9dd4cd6c41efb8fee53749bfd2f5)

#### Redirect STDOUT

```
> used to redirect stdout - ie echo $SHELL > shell.txt created or overwrites shell.txt
>> used to redirect stdout and append to the output ie >> shell.txt, will append the data to the end of the file

```

#### Redirect STDERR

In order to redirect JUST the error messages

```
2> redirect error messages - ie cat missing_file 2> error.txt or >>2 append or /dev/null to not show or store
/dev/null is a bitbucket of things we dont need - instant delete
```

#### Command Line Pipes

Instead of piping information to a file, to be consumed by another command, we can pipe the output of one command (stdout) as the input (stdin) to another command using the pipe symbol `|`

```
command1 | command2
tee : echo $SHELL | tee shell.txt - tee will allow the output to echo to the screen before in writes it to the file. Use te -a to append the file.

```

### Create a Service

let say you have a simple webserver developped in pythongand you call it as follows:
`/usr/bin/python3 /opt/code/my_app.py` # calling the the python binary and passing in your code.
Now lets say you want to configure this a s service :-) so you can start your service with:

```
systemctl start my_app
systemctl stop my_app
```

and allow systemd in linux to manage the service.
**A systemd services is configured using a systemd unit file. These files are located in `/etc/systemd/system`**

lets create a unit file in that path for the new service

1.  the file needs to be called <servicename>.service ie. `my_app.service`</servicename>
2.  Inside the file, define a section called `[Service]` and provide a *directive* called `ExecStart=` under it. This is where you will specify the command to run your application (same command you ran manually to boot the python website)

```
[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py
```

save the file (`:wq`) and that is the very basic system to create a systemd service.
run `systemctl daemon-reload` for systemd to pick up the new service
then start the servie with `systemctl start my_app`
check the status of your service with `systemctl status my_app`

Now this service will not be able to start on its own on system boot because we have not specidied depandencie. One of the main depandencies is that before user services can run, the system at the correct runlevel. which is multi-user runlevel - look up runlevel.

add the multiuser depandancy

```
[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py

[Install]
WantedBy=multi-user.target
```

You can also add additional meta data information about your service. so that admins can understand what this service is

```
[Unit]
Description=My python wed application

[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py

[Install]
WantedBy=multi-user.target
```

If your application has other depandencies such as command or scripts that need to be run **before starting the application** or **after starting the application** then add the `ExecStarPre` and `ExecStartPost` directives under `[Service]`

```
[Unit]
Description=My python wed application

[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py
ExecStartPre=/opt/code/configure_db.sh
ExecStartPost=/opt/code/email_status.sh

[Install]
WantedBy=multi-user.target
```

if you want the application to restart automatically if it crashes, add the `Restart` directive in `[Service]`

```
[Unit]
Description=My python wed application

[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py
ExecStartPre=/opt/code/configure_db.sh
ExecStartPost=/opt/code/email_status.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SYSTEMD sample 2

requirements:
-start a script file
-start python after postgress
-use service account project_murcury
-auto restart on failure with 10 second interval
-log system events - automatically met as systemd takes care of this without any other configuration

```
/etc/systemd/system/project-mercury.service

[Unit]
Description= Python Django
Documentation:=https://wiki.blah
After=postgresql.service
[Service]
ExecStart=/usr/bin/bash /usr/bin/project-mercury.sh
User=project_mercury

ExecStartPre=
ExecStartPost=
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

`systemctl daemon-reload`

systemctl and journalctl will be the 2 commands to monitor and maintain systemd
`systemctl list-units all - show all system service units and status`

####JOURNALCTL

```
journalctl: prints all log entries from oldest to newest
journalctl -b: see logs from current boot
journalctl -u docker.service: see a specific unit file journal entry
```

### IPTABLES

On devapp01, add an incoming rule permitting SSH and HTTP connection from Bob's Laptop.
Bob's Laptop has an IP address of 172.16.238.187

```
sudo iptables -A INPUT -p TCP -s 172.16.238.187 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p TCP -s 172.16.238.187 --dport 80 -j ACCEPT
```

Now, lockdown incoming traffic on devapp01. Drop incoming connections from any source on any destination port for any protocol (TCP/UDP).
Remember, this rule should be at the bottom of the chain for the SSH and HTTP access from caleston-lp10 to work.

```
sudo iptables -A INPUT -j DROP
```

On devapp01, add an outgoing rule permitting access to port 5432 on devdb01 and HTTP access to caleston-repo-01. Once this is done, block outgoing traffic to any destination on http/https ports from devapp01
Note: caleston-repo-01 has the ip address of 172.16.238.15

```
sudo iptables -A OUTPUT -p TCP -d 172.16.238.11 --dport 5432 -j ACCEPT
sudo iptables -A OUTPUT -p TCP -d 172.16.238.15 --dport 80 -j ACCEPT
sudo iptables -A OUTPUT -p tcp --dport 80 -j DROP
sudo iptables -A OUTPUT -p tcp --dport 443 -j DROP
```

Add an OUTPUT rule to the top of the chain which will allow https connection to google.com on devapp01
`sudo iptables -I OUTPUT -p tcp -d google.com --dport 443 -j ACCEPT`

### CRON and CRONJOBS

crond is service name
check /var/log/syslog for cron job logs
run crontab -e with the user you want to run this task
`crontab -l - list cronjobs for the user`

to run a job on Febuary 19th at 8:10am
minute:10 hour:8 day:19 month:2

to schedule is only feb 19th is a monday add weekday:1
minute:10 hour:8 day:19 month:2 weekday:1

- = any value
    step values are written with slash / ie to run job every 2 minute in the minute column you would put */2