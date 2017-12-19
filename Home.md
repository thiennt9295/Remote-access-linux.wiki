Welcome to the Remote-access-linux wiki!
h1. Setup remote access linux via windows

First of all try to install xRDP on Linux Ubuntu. Before installing xRDP packages try to update the Ubuntu with “apt-get update” command.

1. While you are logon on Ubuntu Linux, press Ctrl+Alt+t to open the Linux Terminal and type “
<pre>sudo apt-get install xrdp</pre>
” then press enter. Do it like the below screenshot.
Install xRDP on Linux Ubuntu - Remote Access Windows 10 via Ubuntu

Install xRDP on Linux Ubuntu – Remote Access Windows 10 via Ubuntu

2. Let the xRDP installation process will be finish successfully. When it complete, try to install xfce4 with the “<pre>sudo apt-get install xfce4</pre>” command.
Install xfce4 on Ubuntu Linux

3. We need to modify the xRDP startup file to make it start automatically. Before editing xRDP startup file, try to create .xsession file in home directory with below command.

    echo xfce4-session >~/.xsession

4. Now the second file we need to edit is the startup file for xRDP, so it will start xfce4 service on startup.

“sudo nano /etc/xrdp/startwm.sh”
Edite xRDP Startup File

Edite xRDP Startup File

5. On the editor add the startxfce4 at the end of the code and press Ctrl+O to save it. When it’s done, once restart the xRDP service with “sudo service xrdp restart” command.

6. From Windows 10, type “mstsc” on run and press enter to open remote desktop protocol. Then type the IP address of Ubuntu Linux and click Connect.
Connecte Remotely to Ubuntu Linux

Connect Remotely to Ubuntu Linux

Finally type user name and password of Ubuntu Linux to connect it remotely from Windows 10…

This is just a simple way to connect remotely from Windows 10 to Linux and Linux to Windows 10. There more option that help you do the remote desktop easily. But I have test this on xRDP and Windows 10 remote desktop.