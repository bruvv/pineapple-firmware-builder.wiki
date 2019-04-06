To add USB storage the usb drive should be formated to ext4, like so:
![image](https://user-images.githubusercontent.com/3063928/55674881-bed06300-58ba-11e9-9834-2dfd10be1967.png)

To mount it as the /sd folder the fstab should include the following:
```
config global
        option	anon_swap 0
        option	anon_mount 0
        option	auto_swap 1
        option	auto_mount 1
        option	delay_root 5
        option	check_fs 0

config mount
        option target /sd
        option device /dev/sda1
        option fstype ext4
        option options rw,sync
        option enabled 1
        option enabled_fsck 0

config swap
        option device /dev/sda2
        option enabled 1
```