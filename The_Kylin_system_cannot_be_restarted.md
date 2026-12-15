date:2026.12.15
problem: The Kylin system won't restart. When a user clicks the reboot button in the system menu, the screen goes black and the system fails to reboot.
check:
1.   ls -lh /var/log/sys* shows that syslog is capped at 14 MB , not much.
2.   check vim /var/log/syslog.1 the log shows below:
 Dec 13 12:59:05 fs-pc kernel: [  321.293074][  T866] general protection fault, probably for non-canonical address 0xffefe3e30a8e3834: 0000 [#7] SMP NOPTI
Dec 13 12:59:05 fs-pc kernel: [  321.293084][  T866] CPU: 14 PID: 866 Comm: kylin-system-up Tainted: G      D    OE     5.15.0-33-generic #0~v10pro-KYLINOS
Dec 13 12:59:05 fs-pc kernel: [  321.293088][  T866] Hardware name: OEM To be filled by O.E.M./22DC4, BIOS SQD2041910 04/09/2025
Dec 13 12:59:05 fs-pc kernel: [  321.293090][  T866] RIP: 0010:filemap_get_read_batch+0x93/0x250
Dec 13 12:59:05 fs-pc kernel: [  321.293097][  T866] Code: 04 00 00 0f 84 66 01 00 00 48 81 ff 02 04 00 00 0f 84 33 01 00 00 4c 39 65 c0 0f 87 e9 00 00 00 40 f6 c7 01 0f 85 df 00 00 00 <8b> 47 34 85 c0 0f 84 14 01 00 00 8d 50 01 f0 0f b1 57 34 75 ee 48
Dec 13 12:59:05 fs-pc kernel: [  321.293100][  T866] RSP: 0018:ffffaed001163ba8 EFLAGS: 00010246
Dec 13 12:59:05 fs-pc kernel: [  321.293103][  T866] RAX: 0000000000000025 RBX: ffffaed001163ce0 RCX: 0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.293105][  T866] RDX: ffff9182056f8ff8 RSI: ffff9182056f8ff8 RDI: ffefe3e30a8e3800
Dec 13 12:59:05 fs-pc kernel: [  321.293107][  T866] RBP: ffffaed001163bf0 R08: 000000000001fcb6 R09: ffff91810afd4588
Dec 13 12:59:05 fs-pc kernel: [  321.293109][  T866] R10: ffffaed001163e78 R11: 0000000000000000 R12: 00000000000029c0
Dec 13 12:59:05 fs-pc kernel: [  321.293110][  T866] R13: ffffaed001163e58 R14: 000000000000299f R15: 000000000001fcb6
Dec 13 12:59:05 fs-pc kernel: [  321.293112][  T866] FS:  00007f792cb64740(0000) GS:ffff91846f180000(0000) knlGS:0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.293115][  T866] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
Dec 13 12:59:05 fs-pc kernel: [  321.293117][  T866] CR2: 00007f7923e6d028 CR3: 0000000107ecc000 CR4: 00000000003506e0
Dec 13 12:59:05 fs-pc kernel: [  321.293119][  T866] Call Trace:
Dec 13 12:59:05 fs-pc kernel: [  321.293121][  T866]  <TASK>
Dec 13 12:59:05 fs-pc kernel: [  321.293123][  T866]  filemap_get_pages+0x97/0x660
Dec 13 12:59:05 fs-pc kernel: [  321.293127][  T866]  filemap_read+0xbb/0x3d0
Dec 13 12:59:05 fs-pc kernel: [  321.293130][  T866]  ? lru_cache_add+0x64/0x70
Dec 13 12:59:05 fs-pc kernel: [  321.293135][  T866]  generic_file_read_iter+0xe5/0x150
Dec 13 12:59:05 fs-pc kernel: [  321.293137][  T866]  ext4_file_read_iter+0x5b/0x190
Dec 13 12:59:05 fs-pc kernel: [  321.293142][  T866]  new_sync_read+0x10d/0x1a0
Dec 13 12:59:05 fs-pc kernel: [  321.293146][  T866]  vfs_read+0xe1/0x180
Dec 13 12:59:05 fs-pc kernel: [  321.293148][  T866]  ksys_read+0x67/0xf0
Dec 13 12:59:05 fs-pc kernel: [  321.293151][  T866]  __x64_sys_read+0x1a/0x20
Dec 13 12:59:05 fs-pc kernel: [  321.293153][  T866]  do_syscall_64+0x38/0xc0
Dec 13 12:59:05 fs-pc kernel: [  321.293157][  T866]  entry_SYSCALL_64_after_hwframe+0x61/0xcb
Dec 13 12:59:05 fs-pc kernel: [  321.293161][  T866] RIP: 0033:0x7f792ce43142
Dec 13 12:59:05 fs-pc kernel: [  321.293164][  T866] Code: c0 e9 c2 fe ff ff 50 48 8d 3d 3a ca 0a 00 e8 f5 19 02 00 0f 1f 44 00 00 f3 0f 1e fa 64 8b 04 25 18 00 00 00 85 c0 75 10 0f 05 <48> 3d 00 f0 ff ff 77 56 c3 0f 1f 44 00 00 48 83 ec 28 48 89 54 24
Dec 13 12:59:05 fs-pc kernel: [  321.293167][  T866] RSP: 002b:00007ffef7f04018 EFLAGS: 00000246 ORIG_RAX: 0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.293169][  T866] RAX: ffffffffffffffda RBX: 0000000000000000 RCX: 00007f792ce43142
Dec 13 12:59:05 fs-pc kernel: [  321.293171][  T866] RDX: 000000000001fcb6 RSI: 0000000001996e19 RDI: 000000000000000e
Dec 13 12:59:05 fs-pc kernel: [  321.293172][  T866] RBP: 00007ffef7f040a0 R08: 00000000012b7e90 R09: 0000029b00000293
Dec 13 12:59:05 fs-pc kernel: [  321.293174][  T866] R10: 00007f7923e5b9d0 R11: 0000000000000246 R12: 00007f792cb646c0
Dec 13 12:59:05 fs-pc kernel: [  321.293175][  T866] R13: 000000000001fcb6 R14: 00007ffef7f042a0 R15: 0000000001996e19
Dec 13 12:59:05 fs-pc kernel: [  321.293178][  T866]  </TASK>
Dec 13 12:59:05 fs-pc kernel: [  321.293179][  T866] Modules linked in: nvidia_uvm(OE) iptable_filter intel_rapl_msr intel_rapl_common snd_hda_codec_hdmi snd_hda_intel nvidia_drm(OE) joydev snd_usb_audio snd_intel_dspcfg snd_intel_sdw_acpi edac_mce_amd snd_usbmidi_lib snd_hda_codec snd_hda_core mc snd_hwdep snd_pcm kvm_amd ccp nvidia_modeset(OE) snd_seq_midi kvm snd_seq_midi_event crct10dif_pclmul snd_rawmidi crc32_pclmul ghash_clmulni_intel snd_seq rapl nvidia(OE) snd_seq_device snd_timer efi_pstore amd_xgbe(OE) i2c_piix4 k10temp snd soundcore sch_fq_codel vmwgfx ttm drm_kms_helper cec fb_sys_fops syscopyarea sysfillrect sysimgblt parport_pc ppdev drm lp parport ip_tables x_tables autofs4 nls_iso8859_1 multipath linear input_leds hid_generic usbhid hid aesni_intel crypto_simd cryptd nvme ahci libahci nvme_core mac_hid
Dec 13 12:59:05 fs-pc kernel: [  321.293228][  T866] ---[ end trace 45780e916ee3b97e ]---
Dec 13 12:59:05 fs-pc kernel: [  321.576259][  T866] RIP: 0010:__audit_inode+0x222/0x350
Dec 13 12:59:05 fs-pc kernel: [  321.576305][  T866] Code: 74 0d f3 90 8b 15 9e 38 87 01 f6 c2 01 75 f3 48 8b 5d c0 eb 0c 48 8b 43 18 48 39 c3 74 5a 48 89 c3 48 8b 7b 30 48 85 ff 74 eb <48> 83 bf 58 02 00 00 00 74 e1 89 55 c8 e8 ac 32 00 00 8b 55 c8 48
Dec 13 12:59:05 fs-pc kernel: [  321.576311][  T866] RSP: 0018:ffffaed0069f7c28 EFLAGS: 00010282
Dec 13 12:59:05 fs-pc kernel: [  321.576317][  T866] RAX: 0000000000000000 RBX: ffff9182056fe180 RCX: 0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.576319][  T866] RDX: 0000000000000b1e RSI: ffff9182056fe180 RDI: fffd9181ea0c4ea8
Dec 13 12:59:05 fs-pc kernel: [  321.576322][  T866] RBP: ffffaed0069f7c70 R08: 0000000000000001 R09: 0000000000000064
Dec 13 12:59:05 fs-pc kernel: [  321.576324][  T866] R10: ffff9182056fe180 R11: 6379702e3031332d R12: fffd9181ea0c4ea8
Dec 13 12:59:05 fs-pc kernel: [  321.576326][  T866] R13: ffff91817af0b060 R14: ffff91817af0b000 R15: 0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.576329][  T866] FS:  00007f792cb64740(0000) GS:ffff91846f180000(0000) knlGS:0000000000000000
Dec 13 12:59:05 fs-pc kernel: [  321.576333][  T866] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
Dec 13 12:59:05 fs-pc kernel: [  321.576336][  T866] CR2: 00007f7923e6d028 CR3: 0000000107ecc000 CR4: 00000000003506e0
Dec 13 12:59:06 fs-pc systemd[1]: kylin-system-updater.service: Main process exited, code=killed, status=11/SEGV
Dec 13 12:59:06 fs-pc systemd[1]: kylin-system-updater.service: Failed with result 'signal'.
Dec 13 12:59:06 fs-pc systemd[1457]: kylin-background-upgrade-silent.service: Succeeded.
Dec 13 12:59:06 fs-pc systemd[1457]: Started 自动更新托盘更新程序.
Dec 13 12:59:09 fs-pc systemd[1]: kylin-system-updater.service: Scheduled restart job, restart counter is at 1.
Dec 13 12:59:09 fs-pc systemd[1]: Stopped kylin-system-updater dbus daemon.
Dec 13 12:59:09 fs-pc systemd[1]: Starting kylin-system-updater dbus daemon...
Dec 13 12:59:09 fs-pc dbus-daemon[847]: [system] [bus_registry_acquire_service] service com.kylin.systemupgrade has a unique name :1.172
Dec 13 12:59:09 fs-pc systemd[1]: Started kylin-system-updater dbus daemon.

The timestamp [  321.293074] means this occurred 321 seconds after the system booted.The [  T866] tag indicates that the faulting kernel task/thread ID is 866 (T stands for "task").
address 0xffefe3e30a8e3834 shows that the memory address is wrong because the kernel address must be 0xFFFF for the first 16bit.
