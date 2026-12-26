
##  lsblk

```
sda
├─sda1  vfat     FAT32 EFI         3E69-AE72                             157.8M    19% /boot/efi
├─sda2
├─sda3  ntfs                       01DD5307DFC6D810
├─sda4  ntfs           WINDOWS     96888168888147A7
├─sda5  ext4     1.0   LINUXBOOT   708ec0fd-7f18-4573-9593-8b90ae2c9ec2    3.5G     4% /boot
├─sda6  ext4     1.0   LINUXROOT   215787e8-e252-4ae0-9193-caad218c6855   58.1G    21% /
├─sda7  ntfs           PROGRAM     01DC773FE4CFC960
├─sda8  ntfs           NOINST      01DC78800D678F70
└─sda9  vfat     FAT32 PARAGON     DB13-8030
sdb
├─sdb1
├─sdb2  swap     1                 1583691c-592c-4fc4-9a37-aa58347c461e
├─sdb3  ext4     1.0   LINUXTMP    b5d531b3-62db-4a20-bc92-4a5e953b06a5    7.4G     0% /tmp
├─sdb4  ext4     1.0   LINUXHOME   6bd24c20-de00-4aec-8b76-381615f30afd  237.9G     0% /home
├─sdb5  ntfs           USERS       01DC773E746FE480
├─sdb6  ntfs           RAMBK       01DC773E75556280
├─sdb7  vfat     FAT32 DATA1       9742-1E50
├─sdb8  ntfs           DATA2       01DC773F98B92DF0
├─sdb9  ntfs           MOZILLA     01DC773F9A0C13C0
├─sdb10 ntfs           INSTALLER   01DC773F9B464170
├─sdb11 vfat     FAT32 EFIBACKUP   9A2E-9D20
├─sdb12 ext4     1.0   LINUXBOOTBK 99fdb18e-b693-dd01-90c9-b18eb693dd01
├─sdb13 ntfs           PQSERVICE   01DD452232BC0390
├─sdb14 vfat     FAT32 DATA1       44BA-49F0
└─sdb15 ntfs           NOBACKUP    01DC779D7453EBE0
```

##  blkid

- /dev/sda

```
/dev/sda1: LABEL_FATBOOT="EFI" LABEL="EFI" UUID="3E69-AE72" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="49122e80-d9e1-4a34-a209-bbdb6662ae52"
/dev/sda2: PARTLABEL="Microsoft reserved partition" PARTUUID="4e1d974e-e86c-4b6b-b548-7000a4c7db32"
/dev/sda3: BLOCK_SIZE="512" UUID="01DD5307DFC6D810" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="dfcfc910-5307-01dd-88a4-e4ef83a9ee00"
/dev/sda4: LABEL="WINDOWS" BLOCK_SIZE="512" UUID="96888168888147A7" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="9abfb990-770a-01dc-c8d8-484d853bee00"
/dev/sda5: LABEL="LINUXBOOT" UUID="708ec0fd-7f18-4573-9593-8b90ae2c9ec2" BLOCK_SIZE="4096" TYPE="ext4" PARTLABEL="Basic data partition" PARTUUID="10a6ead0-76f9-01dc-6875-52887c3bee00"
/dev/sda6: LABEL="LINUXROOT" UUID="215787e8-e252-4ae0-9193-caad218c6855" BLOCK_SIZE="4096" TYPE="ext4" PARTLABEL="Basic data partition" PARTUUID="0000afaf-8200-1146-f9fe-de015e5f0100"
/dev/sda7: LABEL="PROGRAM" BLOCK_SIZE="512" UUID="01DC773FE4CFC960" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="aaf7fc70-770b-01dc-384e-21d5853bee00"
/dev/sda8: LABEL="NOINST" BLOCK_SIZE="512" UUID="01DC78800D678F70" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="0004f23d-5b40-91b8-b077-ff3f7ae40900"
/dev/sda9: LABEL_FATBOOT="PARAGON" LABEL="PARAGON" UUID="DB13-8030" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="ff5ff030-77b0-01dc-18c0-896dd83bee00"
```

- /dev/sdb

```
/dev/sdb1: PARTLABEL="Microsoft reserved partition" PARTUUID="f2523e28-fa3b-49ac-a03f-f5defbb3c07e"
/dev/sdb2: UUID="1583691c-592c-4fc4-9a37-aa58347c461e" TYPE="swap" PARTLABEL="Basic data partition" PARTUUID="000327f7-4cf0-c074-3df7-dc01ee4f0600"
/dev/sdb3: LABEL="LINUXTMP" UUID="b5d531b3-62db-4a20-bc92-4a5e953b06a5" BLOCK_SIZE="4096" TYPE="ext4" PARTLABEL="Basic data partition" PARTUUID="00041a8f-9e70-e578-3df7-fc011e350800"
/dev/sdb4: LABEL="LINUXHOME" UUID="6bd24c20-de00-4aec-8b76-381615f30afd" BLOCK_SIZE="4096" TYPE="ext4" PARTLABEL="Basic data partition" PARTUUID="000452d9-6910-ee0f-3df7-fc01b2a50800"
/dev/sdb5: LABEL="USERS" BLOCK_SIZE="512" UUID="01DC773E746FE480" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="0007c1b7-28f0-742a-3ef7-fc216e830f00"
/dev/sdb6: LABEL="RAMBK" BLOCK_SIZE="512" UUID="01DC773E75556280" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="75f1be60-773e-01dc-309f-683a9f3bee00"
/dev/sdb7: LABEL_FATBOOT="DATA1" LABEL="DATA1" UUID="9742-1E50" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="000f356d-1e50-9742-3ff7-fc2fda6a1e00"
/dev/sdb8: LABEL="DATA2" BLOCK_SIZE="512" UUID="01DC773F98B92DF0" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="df32f1c0-773f-01dc-e038-19cc9f3bee00"
/dev/sdb9: LABEL="MOZILLA" BLOCK_SIZE="512" UUID="01DC773F9A0C13C0" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="df6fac60-773f-01dc-3096-a7cc9f3bee00"
/dev/sdb10: LABEL="INSTALLER" BLOCK_SIZE="512" UUID="01DC773F9B464170" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="ff7d9a40-773f-01dc-20cd-3ecd9f3bee00"
/dev/sdb11: LABEL_FATBOOT="EFIBACKUP" LABEL="EFIBACKUP" UUID="9A2E-9D20" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="00028785-8900-98dc-66f3-fdd70b0f0500"
/dev/sdb12: LABEL="LINUXBOOTBK" UUID="99fdb18e-b693-dd01-90c9-b18eb693dd01" BLOCK_SIZE="1024" TYPE="ext4" PARTLABEL="Basic data partition" PARTUUID="00024865-b700-8f3a-66f3-ddd9cb900400"
/dev/sdb13: LABEL="PQSERVICE" BLOCK_SIZE="512" UUID="01DD452232BC0390" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="fbbdf500-4523-01dd-808a-5e1991a2ee00"
/dev/sdb14: LABEL="DATA1" UUID="44BA-49F0" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="00173597-49f0-44ba-b9fa-fcdb2f6b2e00"
/dev/sdb15: LABEL="NOBACKUP" BLOCK_SIZE="512" UUID="01DC779D7453EBE0" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="000f52bd-2350-9bbb-3ff7-fcfb7ba51e00"
```

