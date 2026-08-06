
*This project has been created as part of the 42 curriculum by momahdam

 1. Description :


Born to be root is an introduction to system adminstration and security, it 's
a linux based sys tool where you have to choose wether to work using one of these two linux distrubitions :
Debian or Rockey. 
I used Debian because it is close to ubuntu wich I usally work with, another reason is that it is easy to 
setup and configure.


2. Instructions 


First thing I have installed was sudo and then ssh, after that I installed ufw firewall
all these packages were mostly from apt.

Second thing I did is configration files like sshd and sudoers and all that stuufs 
to make sure everything works corectly 
 

3.  Resources


At my first time setuping the Virtual machine, I watched a video on youtube showing
step by step how to setup b2br (bonus part), Unfortunatly my Vm was aborted soo many times  :( :( 
but I learned a lot from that, like shutdown the machine 
before the lockscreen and other lessons.
right after the setup, I used a guide on google :https://noreply.gitbook.io/born2beroot 
and in the bonus part I watched another video about word press and how to include resources like 
images etc ....
and little help from friends (aka peer learning) to understand every
theory stuffs and how the defense gonna be like (they tested me before pushing)

# Additional

4. Description

-What 's the goal of b2b?
B2broot is a security-focused project designed to manage root privileges and automate system administration tasks.
It was developed using Debian, known for its stability, security, and broad compatibility with various tools.
so you have the all the previlages to learn sys adminstration.

-What is Debian and Why use it??

We chose Debian for its proven stability and 
robust community support, making it ideal for long-term usage
in production environments. Debian's package management system (APT) provides access to a large repository of software.
which ensures flexibility in choosing tools for the project, and for the following reasons :

#DEBIAN OR ROCKY LINUX

Based on the requirements provided in the subject, Debian is highly recommended "Born to be Root" project. Here's why:

1- Stability and Ease of Use: Debian is known for its stability and reliability, making it an excellent choice for a server environment. It has a well-established release cycle and extensive documentation, making it suitable for both beginners and experienced users.

2- Strong Community Support: Debian has a large and active community with a wealth of resources available online. This support network can be invaluable, especially for those new to system administration.

3- Suitability for System Administration: The project specifically mentions that Debian is highly recommended for newcomers to system administration. Debian's user-friendly package management system (apt) and comprehensive documentation make it well-suited for learning and implementing the required tasks.

4- Security Features: Debian comes with robust security features, including SELinux, which must be running at startup and configured according to the project's needs. Additionally, AppArmor must be running at startup for Debian, further enhancing security.

5- Compatibility with Project Requirements: Debian aligns well with the project's requirements, including setting up encrypted partitions using LVM, implementing a strong password policy, configuring sudo, setting up SSH with restricted access, and configuring the firewall using UFW.

6- Bonus Part Consideration: If you decide to pursue the bonus part of the project, Debian provides a stable platform for setting up additional services such as WordPress or a custom service of your choice.

7- The latest version now that im writing this guide is Debian 12.5. Go to this link to download Debian image - https://www.debian.org/download.
#AppArmor vs SELinux

SELinux (Security-Enhanced Linux):
SELinux enforces security policies through Mandatory Access Control (MAC), 
where it defines strict access controls for every resource (files, processes, ports, etc.). 
Policies are based on labels (contexts) that define which process can access which resource under what conditions.

AppArmor (Application Armor):
AppArmor also uses Mandatory Access Control (MAC) but is more focused on defining access policies for individual applications.
It applies security policies to programs rather than general system-wide objects, and 
policies are specified by paths to executable files.

#UFW  vs Firewall 
 UFW (Uncomplicated Firewall) is a user-friendly front-end for iptables, designed for
 ease of use and quick configuration, primarily aimed at beginner to intermediate 
 users, typically on Ubuntu and Debian systems. firewalld, on the other hand, is a more 
dynamic and flexible firewall management tool, using zones and services to define 
network access, and is commonly used in Red Hat-based distributions like RHEL and CentOS. While UFW offers
 simplicity with predefined rules, firewalld provides more advanced features, such
 as runtime 
changes and better zone-based management, appealing to those requiring finer control.
