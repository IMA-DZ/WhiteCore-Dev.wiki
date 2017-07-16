; WhiteCore x64 server setup from scratch
; greythane @ gmail.com
; September 2014
;
; A preconfigured VM setup as per these instructions is available at
;  https://drive.google.com/file/d/0BxMBE_reBR03ZzB1eGRVUHVONGs/edit?usp=sharing
;   VMWare OVA format, approx 2Gb
;
; Configuration
;     VMWare image, 60 Gb HDD, 2 Gb RAM
;     User:  whitecore
;     Pass:  whitecaps
;
; WhiteCore configuration
;     V 0.9.2 'Quokka' Release codebase
;     Grid mode , No regions configured
;     External IP address's used
;     MySql database (localhost access)
;	root: whitecore
;	whitecore: whitecorepass
;----------------------------------------

; Install Ubuntu server 14.04 x64
;  eg using the downloaded image
;     ubuntu-14.04.1-server-amd64.iso
; Create user password etc when prompted
; If prompted for packages or servers to install, no selections are necessary
;   but you may choose to install with only the OpenSSH server package
; 
; NOTE:  MySQL, Apache, PHP etc are NOT REQUIRED for WhiteCore
;
; When completed, login as your new user

; Change to  SuperUser status
sudo su  >> enter your password

; If you want a minimum system, create a configuration for apt-get that will not install optional packages
nano /etc/apt/apt.conf

; add the following...
APT::Install-Recommends "0"
APT::Install-Suggests "0"

; save & exit

; Install some helpers...

apt-get install mc						; Midnight Commander, nice file manager
apt-get install openssh-server			; opensshd for access (if not previously installed)
apt-get install screen					; The 'screen' program used by the startup scripts

; Install MariaDB 10 (MySQL replacement)
apt-get install software-properties-common
apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
add-apt-repository 'deb http://mirror.aarnet.edu.au/pub/MariaDB/repo/10.1/ubuntu trusty main' ; check mariadb.org for your repository
apt-get update
apt-get install mariadb-server

; set root password >> eg: whitecore or something a bit more secure

; if you wish to enable tokudb engine (Faster and uses less storage)
nano /etc/mysql/conf.d/tokudb.conf			; uncomment 'plugin-load....'
; you will also need to ensure Transparent HugePage support in the kernel is turned off
; edit your /etc/rc.local file and add the following...

if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
   echo never > /sys/kernel/mm/transparent_hugepage/enabled
fi
if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
   echo never > /sys/kernel/mm/transparent_hugepage/defrag
fi

; save and exit
; To verify later enter
cat /sys/kernel/mm/transparent_hugepage/enabled
; this should result in 
>>   always madvise [never]


; configure MariaDB
nano /etc/mysql/my.cnf

; if external access to the database server is required, change the 'bind-address= 127.0.0.1'
  >> bind-address	= 0.0.0.0

; under the  '[mysqld] section, add the default storage engine  
;  and the default character set
; [mysqld]
default-storage-engine=TokuDB		; NOTE: locate and comment the default-storage-engine setting in the InnoDB section
character-set-server=utf8
; save configuration and restart MariaDB
/etc/init.d/mysql restart

; install (build) mono 3.6
apt-get install build-essential
apt-get install gettext
apt-get install libgdiplus

wget http://download.mono-project.com/sources/mono/mono-3.6.0.tar.bz2
tar -xvf mono-3.6.0.tar.bz2				; lots of files extracted
cd mono-3.6.0/
./configure --prefix=/usr/local			; lots of checks ending without error
make									; lots of output, time for a brew
sudo make install

; install git
apt-get install git

; exit from SuperUser
exit

; Get and build WhiteCore
; ensure you are in your home directory
cd ~/
git clone https://github.com/WhiteCoreSim/WhiteCore-Dev.git
cd WhiteCore-Dev
./runprebuild -a x64 -b					; this will configure and then build WhiteCore in the debug x64 configuration
cp -r WhiteCoreSim ../					; copy the WhiteCore binary and configuration directory
cd ..									; back to your home directory

; create the Whitecore database (blank)
mysqladmin -u root -p create whitecore	; enter root password when prompted

; create the whitecore user and grant access
mysql -u root -p						; enter root password when prompted
; at the mysql prompt, enter
CREATE USER 'whitecore'@'localhost' IDENTIFIED BY 'whitecorepass';
GRANT ALL PRIVILEGES ON whitecore.* TO whitecore@localhost IDENTIFIED BY 'whitecorepass';

; if you need remote access for the root user
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<your root password>';

flush privileges;
quit;

; Configure WhiteCore (Grid operation)
; Setup the data storage
cd ~/WhiteCoreSim/Config
nano Grid/ServerConfiguration/Data/Data.ini

; Comment out the Include-SQLite option and uncomment the Include-MySql option line, save & exit
   ;Include-SQLite = Grid/ServerConfiguration/Data/SQLite.ini
    Include-MySQL = Grid/ServerConfiguration/Data/MySQL.ini

; Configure the region server for grid mode
nano Sim/Main.ini

; Comment the Include-Standalone option and uncomment the Include-Grid option line, save & exit
   ;Include-Standalone = Sim/Standalone/StandaloneCommon.ini
   Include-Grid = Sim/Grid/GridCommon.ini

; At this point your WhiteCore Grid system is ready to run
; Configuration details as per the intro above.
; If required, additional configuration options may be enabled, configured etc.


;NOTE: 
; If you encounter errors related to not finding libgdiplus.so you may need to add a symbolic link to the installed library.  This appears to be a mono hiccup not a library problem.
; Locate your installed library
;   whereis libgdiplus.so ==>>  linbdiplus: /usr/lib/libgdiplus.so 
; add a link for mono
;   sudo ln -s /usr/lib/libgdiplus.so /usr/local/lib/libgdiplus.so


