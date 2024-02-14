## 📃 Subject

Based on [version 2 subject](https://github.com/pin3dev/42_Born2BeRoot/blob/main/Born2BeRoot_subject.en.pdf) (updated in 2023) of [École 42's common core](https://42.fr/en/the-program/software-engineer-degree/) project,  
Born2BeRoot construction parameters and objectives are as follows:

1. Use VM to create the machine to be configured (VirtualBox).  
2. Install the latest stable version of the operating system (Debian or Rocky), without a graphical interface.  
3. Configure the server with the minimum number of services.  
4. Create at least 2 encrypted partitions using LVM.  
5. Install SSH and configure to only allow connection through port 4242 (never as sudo).  
6. Install a Firewall (UFW or Firewalld) and configure connections, only port 4242 can be open (it must be active when the machine is turned on).  
7. Set hostname to yourusername42.  
8. Configure a strong password policy for sudo and non-adm users.  
9. Create and configure new users and user groups.  
10. Connect virtual machine with physical machine via SSH.  
11. Design `monitoring.sh` system monitoring script (Bash Script).  
12. Configure script execution automation (Crontab).   
13. Answer theoretical questions about the entire configuration.  
14. Reconfigure some points during assessment.  



   [⏮️ *Previous*](https://github.com/pin3dev/42_Born2BeRoot/wiki/Home)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Born2BeRoot/wiki/Remarks)  