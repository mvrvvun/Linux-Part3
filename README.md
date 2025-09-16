# Linux-Part3:

This cheat sheet contains essential Linux commands for beginners.
It covers commands for:

🗂 File and directory management

✍️ Text editing using Vim

👥 User and group management

👀 Viewing and navigating files

⚙️ Basic system commands


# 🔹 Sorting & Filtering
sort file.txt | uniq        # 📝 Sort lines in file.txt and remove duplicates
history -c                  # 🧹 Clear command history

# 🔹 Vim Basics
vim                        # 📝 Open Vim editor
i                          # ✍️ Enter insert mode
esc                        # ❌ Exit insert mode
:w                         # 💾 Save file
:q                         # 🚪 Quit
:wq                        # 💾🚪 Save and quit
:q!                        # ❌💨 Quit without saving

# 🔹 File Management
ls -lt                     # 📂 List files sorted by modification time
ls -R                      # 📂 List all files recursively
touch Marwan{1..7}         # 📝 Create multiple files
rm file*                   # ❌ Remove all files matching pattern
rm file -i                 # ❓ Remove file with confirmation
rm file -f                 # ⚡ Force remove file without confirmation
mkdir directory/directory ... -p  # 📁 Create multiple directories
mv file1 work/project3/file3      # 🔀 Move and rename file
mv file file file dir/dir          # 🔀 Move multiple files
cp dir1 dir2 -r                     # 📄 Copy directory recursively
cp -r /etc/* directory              # 📄 Copy all /etc content
cp -rv /etc/* directory             # 📄 Copy with verbose output
cp dir dir dir dir/dir -r           # 📄 Copy multiple directories

# 🔹 Viewing & Scrolling Files
cat /etc/passwd | grep mvrwun      # 🔎 Search user in passwd
grep mvrwun /etc/passwd
getent passwd mvrwun
less file                          # 👀 Scrollable view
more file                          # 👀 Scrollable view
head /etc/passwd                   # 🔝 Show first lines
tail /etc/passwd                   # 🔚 Show last lines

# 🔹 User & Group Management
id                                  # 🆔 Show user ID
su -                                # 🔒 Switch to root user with password
su user                              # 🔑 Switch to another user
sudo -i                              # 🔓 Switch to root without password
su - user                             # 🔑 Switch to user with environment
sudo useradd -m -s /bin/bash -c "Full Name" user  # ➕ Create user manually
sudo userdel -r user                 # ❌ Delete user and home directory
sudo userdel user                    # ❌ Delete user without home
sudo usermod -u 1999 user            # 🆔 Change UID
sudo usermod -g group1 user          # 👥 Change primary group
sudo usermod -G group user           # 👥 Add user to primary group
sudo usermod -aG group user          # 👥 Add user to primary and secondary groups
sudo usermod -rG group user          # 👥 Remove user from group
sudo usermod -L user                  # 🔒 Lock user
sudo usermod -U user                  # 🔓 Unlock user
sudo kill -9 7473                     # 💀 Kill running process

# 🔹 System Commands
sudo shutdown now || sudo poweroff  # 🔌 Shutdown system
date                                # 📅 Show current date
cal                                 # 📆 Show calendar
ctrl + k / ctrl + u                  # ✂️ Delete line / undo
alt + .                               # 🔁 Last command
ctrl + + / ctrl + -                   # 🔍 Zoom in/out
ctrl + w                              # 🚪 Log out
ctrl + d                              # 🏃 Exit terminal
sudo nano /etc/sudoers                # 🛠 Edit sudoers file
