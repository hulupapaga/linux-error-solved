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
there are two many RSI: ffff9182056fe180 RDI: fffd9181ea0c4ea8 like RDI address is not like FFFF, so the memory device has problem, it has to be clean or replaced.

Dec 15 08:31:41 fs-pc kernel: [50343.703457][   C10] watchdog: BUG: soft lockup - CPU#10 stuck for 40088s! [ToDesk_Session:25582]
Dec 15 08:31:41 fs-pc kernel: [50343.703472][   C10] Modules linked in: nvidia_uvm(OE) iptable_filter intel_rapl_msr intel_rapl_common snd_hda_codec_hdmi snd_hda_intel snd_intel_dspcfg snd_intel_sdw_acpi nvidia_drm(OE) snd_hda_codec edac_mce_amd snd_usb_audio snd_hda_core snd_usbmidi_lib kvm_amd snd_hwdep snd_seq_midi snd_seq_midi_event ccp kvm snd_rawmidi crct10dif_pclmul nvidia_modeset(OE) joydev crc32_pclmul mc ghash_clmulni_intel snd_seq snd_pcm rapl nvidia(OE) snd_seq_device efi_pstore k10temp snd_timer amd_xgbe(OE) i2c_piix4 snd soundcore sch_fq_codel vmwgfx ttm drm_kms_helper cec fb_sys_fops syscopyarea sysfillrect sysimgblt parport_pc ppdev lp drm parport ip_tables x_tables autofs4 nls_iso8859_1 multipath linear input_leds hid_generic usbhid hid aesni_intel crypto_simd cryptd ahci nvme libahci nvme_core mac_hid
Dec 15 08:31:41 fs-pc kernel: [50343.703522][   C10] CPU: 10 PID: 25582 Comm: ToDesk_Session Tainted: G      D W  OEL    5.15.0-33-generic #0~v10pro-KYLINOS
Dec 15 08:31:41 fs-pc kernel: [50343.703526][   C10] Hardware name: OEM To be filled by O.E.M./22DC4, BIOS SQD2041910 04/09/2025
Dec 15 08:31:41 fs-pc kernel: [50343.703529][   C10] RIP: 0010:native_queued_spin_lock_slowpath+0x60/0x1d0
Dec 15 08:31:41 fs-pc kernel: [50343.703537][   C10] Code: 71 f0 0f ba 2f 08 0f 92 c0 0f b6 c0 c1 e0 08 89 c2 8b 07 30 e4 09 d0 a9 00 01 ff ff 75 4b 85 c0 74 0e 8b 07 84 c0 74 08 f3 90 <8b> 07 84 c0 75 f8 b8 01 00 00 00 5d 66 89 07 c3 cc cc cc cc 8b 37
Dec 15 08:31:41 fs-pc kernel: [50343.703540][   C10] RSP: 0018:ffffa3680e0bb990 EFLAGS: 00000202
Dec 15 08:31:41 fs-pc kernel: [50343.703543][   C10] RAX: 0000000000000101 RBX: ffff95e459153400 RCX: ffff95e590689ae8
Dec 15 08:31:41 fs-pc kernel: [50343.703545][   C10] RDX: 0000000000000000 RSI: 0000000000000000 RDI: ffff95e46d7f8430
Dec 15 08:31:41 fs-pc kernel: [50343.703547][   C10] RBP: ffffa3680e0bb990 R08: ffff95e46d7f8430 R09: ffffffffc1e3ae18
Dec 15 08:31:41 fs-pc kernel: [50343.703549][   C10] R10: 0000000000000000 R11: ffff95e46df4e000 R12: 0000000000000001
Dec 15 08:31:41 fs-pc kernel: [50343.703550][   C10] R13: 0000000000000001 R14: ffffffffc1e23060 R15: 00000000000004a3
Dec 15 08:31:41 fs-pc kernel: [50343.703552][   C10] FS:  00007f5396ffd700(0000) GS:ffff95e76f080000(0000) knlGS:0000000000000000
Dec 15 08:31:41 fs-pc kernel: [50343.703555][   C10] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
Dec 15 08:31:41 fs-pc kernel: [50343.703556][   C10] CR2: 00007f5143ffcfb8 CR3: 0000000371df4000 CR4: 00000000003506e0
Dec 15 08:31:41 fs-pc kernel: [50343.703558][   C10] Call Trace:
Dec 15 08:31:41 fs-pc kernel: [50343.703561][   C10]  <TASK>
Dec 15 08:31:41 fs-pc kernel: [50343.703564][   C10]  _raw_spin_lock+0x22/0x30
Dec 15 08:31:41 fs-pc kernel: [50343.703570][   C10]  channel_pool_lock+0x24/0x40 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.703603][   C10]  try_claim_channel+0x1f/0x80 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.703631][   C10]  channel_reserve_in_pool+0x73/0x4d0 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.703660][   C10]  ? getAddressSpaceInfo+0x23d/0x410 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.703905][   C10]  uvm_channel_reserve_type+0x22/0x30 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.703934][   C10]  __uvm_push_begin_acquire_with_info+0x168/0x180 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.703968][   C10]  uvm_page_tree_init+0x1b5/0x440 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.704002][   C10]  uvm_va_space_register_gpu_va_space+0x161/0x680 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.704028][   C10]  uvm_api_register_gpu_va_space+0x4e/0x70 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.704052][   C10]  uvm_ioctl+0xe0e/0x1860 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.704075][   C10]  ? RmIoctl+0x90b/0xda0 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.704306][   C10]  ? os_acquire_spinlock+0x12/0x30 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.704437][   C10]  ? portSyncSpinlockAcquire+0x18/0x30 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.704595][   C10]  ? os_release_spinlock+0x1a/0x20 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.704725][   C10]  ? threadStateFree+0xe3/0x1d0 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.704959][   C10]  ? rm_ioctl+0x7a/0x4f0 [nvidia]
Dec 15 08:31:41 fs-pc kernel: [50343.705193][   C10]  ? native_smp_send_reschedule+0x27/0x50
Dec 15 08:31:41 fs-pc kernel: [50343.705197][   C10]  ? resched_curr+0x53/0xb0
Dec 15 08:31:41 fs-pc kernel: [50343.705200][   C10]  uvm_unlocked_ioctl+0x36/0x60 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.705223][   C10]  uvm_unlocked_ioctl_entry+0x91/0xb0 [nvidia_uvm]
Dec 15 08:31:41 fs-pc kernel: [50343.705245][   C10]  ? auditd_test_task+0x37/0x50
Dec 15 08:31:41 fs-pc kernel: [50343.705249][   C10]  ? __fget_light+0xd6/0x100
Dec 15 08:31:41 fs-pc kernel: [50343.705253][   C10]  __x64_sys_ioctl+0x92/0xd0
Dec 15 08:31:41 fs-pc kernel: [50343.705256][   C10]  do_syscall_64+0x38/0xc0
Dec 15 08:31:41 fs-pc kernel: [50343.705260][   C10]  entry_SYSCALL_64_after_hwframe+0x61/0xcb
Dec 15 08:31:41 fs-pc kernel: [50343.705263][   C10] RIP: 0033:0x7f53dbfa350b

this part meas todesk and nvidia driver caught CPU stuck, so delete the todesk is OK for now.
