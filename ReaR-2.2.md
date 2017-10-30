# Test matrix of Rear v2.2 executed with rear-automated-testing

## RHEL/CentOS 7.4
[rear-2.2-5.el7.x86_64.rpm](download.opensuse.org/repositories/Archiving:/Backup:/Rear/CentOS_7/x86_64/rear-2.2-5.el7.x86_64.rpm) with `BACKUP=NETFS` and `BACKUP=BAREOS`

## Ubuntu 14.04 (trusty)
[rear_2.2+dfsg-2_amd64.deb](http://launchpadlibrarian.net/334198471/rear_2.2+dfsg-2_amd64.deb) with `BACKUP=BAREOS`

ReaR version that will be tested is:

    Relax-and-Recover 2.2 / Git
    
Content of `/etc/rear/local.conf` is:

    OUTPUT=ISO
    OUTPUT_URL=nfs://10.0.2.2/export/isos
    
    BACKUP=BAREOS
    BAREOS_RESTORE_JOB=client-restore
    BAREOS_FILESET=client-fileset
    BAREOS_RECOVERY_MODE="automatic"
    
    PRE_BACKUP_SCRIPT=/usr/local/bin/client-backup-with-bareos
    
    PROGS=( "${PROGS[@]}" showmount mount.nfs umount.nfs )
    MODULES=( "${MODULES[@]}" nfs )
    PRE_RECOVERY_SCRIPT="systemctl start rpcbind.target"
    
    PXE_CONFIG_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/pxelinux.cfg
    
    ISO_DEFAULT="automatic"
    ISO_RECOVER_MODE="unattended"
    
    USE_STATIC_NETWORKING=y
    KERNEL_CMDLINE="$KERNEL_CMDLINE net.ifnames=0"
    
    FIRMWARE_FILES=( 'no' )
    
    SSH_ROOT_PASSWORD="vagrant"


[rear_2.2_amd64.deb](http://download.opensuse.org/repositories/Archiving:/Backup:/Rear/xUbuntu_14.04/amd64/rear_2.2_amd64.deb)  with `BACKUP=BAREOS`

ReaR version that will be tested is:

    Relax-and-Recover 2.2 / 2017-07-20
    
Content of `/etc/rear/local.conf` is:

    OUTPUT=ISO
    OUTPUT_URL=nfs://10.0.2.2/export/isos
    
    BACKUP=BAREOS
    BAREOS_RESTORE_JOB=client-restore
    BAREOS_FILESET=client-fileset
    BAREOS_RECOVERY_MODE="automatic"
    
    PRE_BACKUP_SCRIPT=/usr/local/bin/client-backup-with-bareos
    
    PROGS=( "${PROGS[@]}" showmount mount.nfs umount.nfs )
    MODULES=( "${MODULES[@]}" nfs )
    PRE_RECOVERY_SCRIPT="systemctl start rpcbind.target"
    
    PXE_CONFIG_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/pxelinux.cfg
    
    ISO_DEFAULT="automatic"
    ISO_RECOVER_MODE="unattended"
    
    USE_STATIC_NETWORKING=y
    KERNEL_CMDLINE="$KERNEL_CMDLINE net.ifnames=0"
    
    FIRMWARE_FILES=( 'no' )
    
    SSH_ROOT_PASSWORD="vagrant"


## Ubuntu 16.04
[rear_2.2+dfsg-2_amd64.deb](http://launchpadlibrarian.net/334198471/rear_2.2+dfsg-2_amd64.deb) with `BACKUP=BAREOS`

ReaR version that will be tested is:

    Relax-and-Recover 2.2 / Git

Content of /etc/rear/local.conf is:

    OUTPUT=ISO
    OUTPUT_URL=nfs://10.0.2.2/export/isos
    
    BACKUP=BAREOS
    BAREOS_RESTORE_JOB=client-restore
    BAREOS_FILESET=client-fileset
    BAREOS_RECOVERY_MODE="automatic"
    
    PRE_BACKUP_SCRIPT=/usr/local/bin/client-backup-with-bareos
    
    PROGS=( "${PROGS[@]}" showmount mount.nfs umount.nfs )
    MODULES=( "${MODULES[@]}" nfs )
    PRE_RECOVERY_SCRIPT="systemctl start rpcbind.target"
    
    PXE_CONFIG_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/pxelinux.cfg
    
    ISO_DEFAULT="automatic"
    ISO_RECOVER_MODE="unattended"
    
    USE_STATIC_NETWORKING=y
    
    FIRMWARE_FILES=( 'no' )
    
    SSH_ROOT_PASSWORD="vagrant"

