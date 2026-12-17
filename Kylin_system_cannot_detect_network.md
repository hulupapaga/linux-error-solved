after install XGbEDriver-xgbe-hygon-v11 driver for HG ethernet , when reboot the system network has no ethernet.
dmesg shows:
[    0.484225] pci 0000:07:00.4: [1d94:1458] type 00 class 0x020000
[    0.484353] pci 0000:07:00.5: [1d94:1458] type 00 class 0x020000
[    0.484475] pci 0000:07:00.6: [1d94:1459] type 00 class 0x020000
[    0.484598] pci 0000:07:00.7: [1d94:1459] type 00 class 0x020000
it has four ethernet device, so the problem is in system
dmesg shows:
[    3.013333] audit: type=1450 audit(1797496644.524:5): denied { insmod } for pid=723 comm='systemd-udevd' 
name='/usr/lib/modules/5.4.18-142-generic/updates/drivers/net/ethernet/amd/xgbe/amd-xgbe.ko' ssid=0x01 osid=0x00
loginuid=4294967295 session=4294967295 kysec_status=2 lsm=kysec res=warn

it has kysec module that blocked the amd-xgbe.ko
So when booting the system , close the security center the ethernet shows in the right corrner of desktop 
