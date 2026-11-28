# TryHackMe: Classic Passwd

## Task:
Practice your skills in reversing and get the flag bypassing the login

## Tools:
file, radare2, ltrace

## Solution steps as a newbie:
I decided to do my first task with using Kali Linux OS. I downloaded Oracle VirtualBox, installed the newest version of Kali Linux on it. Then I had to install the tools. Looking at other people's write-ups, I decided to get an assistance of Claude AI to help me install ltrace and radare2 tools. After the installation, I did that:

1. Copied the file and make it executable. The commands I used in a raw:
```bash
ls /media/sf_kali_files/
cp /media/sf_kali_files/Challenge* ~/challenge
cd ~
chmod +x challenge
file challenge
```

2. Started the file with a command:
```bash
./challenge
```
(The program asked for a username and password, I wrote "test" and it replied with "Authentification error", so that's when I decided to use ltrace tool.)

3. Using ltrace to find the right username. The commands I used in a raw:
```bash
sudo apt update
sudo apt install ltrace
ltrace ./challenge
```
ltrace worked, and the answer was right on my screen. Look at this line:
```bash
strcmp("test", "AGB6js5d9dkG7")
```
The first argument was my input ("test"), and the second is what the program compares it against. This means the correct username is: AGB6js5d9dkG7
I restarted the program and entered "./challenge" in the terminal. I inserted the username: AGB6js5d9dkG7. It didn't ask for password, so after inserting the username and clicking enter, I got the flag and completed the challenge.
