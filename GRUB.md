##grub未找到全部系统的解决方案
    sudo update-grub
##grub rescue
- ls (hd0,msdos*)/
- ...
- set root=(hd0,msdos`n`)
- set prefix=/boot/gurb
- insmod normal
- normal