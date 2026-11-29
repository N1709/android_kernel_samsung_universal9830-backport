# 6.18.y backport patches

Fixes are taken from upstream 6.18.y (`v6.18.50` to `v6.18.64`).
`UPSTREAM:` is a clean cherry-pick, `BACKPORT:` is adapted to 4.19.

## Unified device support

One Image runs on x1s, x1slte, y2s, y2slte, z3s, c1s, c1slte, c2s, c2slte, and r8s.
The kernel selects the matching panel, display power/VRR/doze path, camera vendor
configuration, touch controller, fingerprint driver, and sensorhub factory from the
device tree model at boot, with `androidboot.device` as the fallback.

## UPSTREAM

| Patch | 6.18.y | Description |
|---|---|---|
| [dda2a17](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/dda2a17e11de6dbc7a1e8cf8ab66f19e70c149f8) | [4be8380](https://github.com/gregkh/linux/commit/4be8380e3af008f418f97992c06f23be649a430d) | netfilter: nf_conntrack_sip: fix OOB read in sip_skip_whitespace() |
| [677e971](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/677e971ecff42290d3dc163c36957d218bf61a39) | [71e5619](https://github.com/gregkh/linux/commit/71e5619db11dd6429101bd967230d0321ec5ea26) | Input: evdev - zero absinfo before partial copy in EVIOCSABS |
| [a320e6f](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/a320e6f2e80ff130db0591741d901f6fd2b49f25) | [0d05b43](https://github.com/gregkh/linux/commit/0d05b43b55d4784a42ce8fb318175f8ad7d9af5a) | Input: zero ff_effect before compat copy in input_ff_effect_from_user |
| [74a81e0](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/74a81e076c2fbdc6c58dd6e17d9123e16aa13ae7) | [d63f5a9](https://github.com/gregkh/linux/commit/d63f5a9f8121fb43c798056d7dd34c58f47185d7) | ALSA: pcm: set timer->private_data before registering the PCM timer |
| [08bd806](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/08bd8062e83f7afaa7d9a67107f2d7415c0b486b) | [7811d8e](https://github.com/gregkh/linux/commit/7811d8e26c77f8eea79e22d0d14c67ec0658b348) | usb: gadget: f_fs: Fix NULL pointer dereference in FUNCTIONFS_ENDPOINT_DESC |
| [5308b7d](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/5308b7df6ee43538110229646f7d2eddfbbc8134) | [4fba239](https://github.com/gregkh/linux/commit/4fba239be9110b0fb82948e5fb4d17c5ca49b27b) | usb_string_copy: Use kzalloc() to avoid leaking old data |
| [d88a3a9](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/d88a3a9742e05bbc92132199cf114fa84602cb37) | [a39ecb8](https://github.com/gregkh/linux/commit/a39ecb856514274c80d0fac4d128dba6b266a8ed) | netfilter: nf_conntrack_expect: zero at allocation time |
| [ce9d763](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/ce9d763fdd0ee1b3a402dc53d81fc4f78e2bf7d9) | [9d8ec0b](https://github.com/gregkh/linux/commit/9d8ec0b5b5295bd23d979d1b2b905de25c36fff2) | wifi: cfg80211: fix out-of-bounds read in valid_rule() |
| [de3c392](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/de3c392df5feedd5328c6e55febe367f2448fcd6) | [6320736](https://github.com/gregkh/linux/commit/6320736af7dcb90da6ee9fd651ecc11c564d45b7) | Bluetooth: L2CAP: Reject signalling responses in invalid states |
| [d5b066e](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/d5b066eb886cd3d131e78cfd07968b2cc7511dcd) | [c5ebb02](https://github.com/gregkh/linux/commit/c5ebb0245fe927cf5fa33510a9cb2799c4a2dd01) | Bluetooth: L2CAP: Reject invalid TxWindow in configuration requests |
| [67a49f2](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/67a49f20b480f766be8f4bb912e17cde4d88d92e) | [fe99bbb](https://github.com/gregkh/linux/commit/fe99bbeee5c5dbd3abc30721a8079ced59649d97) | tcp: fix use-after-free of retransmit_skb_hint in tcp_send_synack() |
| [988e283](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/988e28356c7a54fa31758effa1d232550a37c138) | [816e900](https://github.com/gregkh/linux/commit/816e90057ab1879562a5b7cc688e35bb9027ae97) | net/sched: sfq: clamp quantum to avoid signed overflow soft lockup |
| [cce2dda](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/cce2dda8eac60641578c8462d743ea7a0ee35ae1) | [2164b51](https://github.com/gregkh/linux/commit/2164b512b97bb053e8ce4d6e95576f11bed6a005) | net/sched: hhf: clamp quantum before hhf_change() to avoid overflow |
| [95fb8ff](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/95fb8ffefa523dd95d893d92b82558a8ef7a2f78) | [d5559f4](https://github.com/gregkh/linux/commit/d5559f43d76b398392b26a15cbc16d731969cd1c) | usb: core: hcd: fix possible deadlock in rh control transfers |
| [59addad](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/59addad71f3beff54741981e1647644ddd445902) | [6702c7d](https://github.com/gregkh/linux/commit/6702c7da86d8cdb88d0fc57166286e115ffeb8c0) | ext4: fix out-of-bounds read in ext4_read_inline_dir() |
| [099d70e](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/099d70e724c357e41d5333806f700de0f1023c05) | [7ace189](https://github.com/gregkh/linux/commit/7ace189b9ea79cf78df9c32b940ce12735f9459a) | ext4: skip extra isize expansion during mount to prevent deadlock |
| [15f1c17](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/15f1c1762e8e82108ce25b74d652a068f4ea43bc) | [a661f40](https://github.com/gregkh/linux/commit/a661f401f83b8462f2d424e0a1a72b7681e92ea2) | Bluetooth: RFCOMM: Fix NULL tty_dev dereference in rfcomm_dev_shutdown |
| [a9a3fda](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/a9a3fdac974bfcc91a6e022406f3e90df7082e6c) | [8f5b30c](https://github.com/gregkh/linux/commit/8f5b30cc12c409ff62891e47ed51e6bf0945a3ea) | Bluetooth: RFCOMM: fix NULL dereference of dlc->session in RFCOMM_CONNINFO |
| [6c58e54](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/6c58e543da1bfda531ad81c3a874eb1f4048632b) | [dd4db9f](https://github.com/gregkh/linux/commit/dd4db9f808ac27ed6c2948078ecc75748a9f868a) | Bluetooth: hci_core: Fix inquiry cache timestamps on 64-bit systems |
| [1d2ef68](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/1d2ef68f1d86f17653f05b561dae689d2d0e3ed1) | [2de6fe2](https://github.com/gregkh/linux/commit/2de6fe2980963a1b23676bff90e4def80646d162) | ext4: skip extra isize expansion while unmounting |
| [8f72c72](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/8f72c72d9294bc13b720379615c3c8dc6ee4f5ca) | [6166f19](https://github.com/gregkh/linux/commit/6166f19a699540a7ef8bf424df6c192813b2344a) | ext4: set EXT4_STATE_NO_EXPAND in ext4_evict_inode |
| [4e3f603](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/4e3f6031c65e4d50e336c1447f77ab5808cf477c) | [dc40b64](https://github.com/gregkh/linux/commit/dc40b64d04f80fee740f322a969593f4b5d44dff) | ext4: reduce max cluster size to match documented 256MB limit |
| [17befb8](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/17befb89d4b4a566c1bb2e417459bf15dd33a738) | [0a55490](https://github.com/gregkh/linux/commit/0a554901bd227537f79220443b2b36d585d62893) | Bluetooth: RFCOMM: Fix initial port reference race |
| [f1dcc6a](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/f1dcc6a1ee2475211a5bc73c80ab02362cafcac7) | [8f31031](https://github.com/gregkh/linux/commit/8f31031326994d1abfcc6ebb6927ef96e51fb9ff) | Bluetooth: bnep: fix out-of-bounds reads on short RX/TX frames and control fallthrough |
| [2ce1afb](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/2ce1afbac4d22b8616ea6a9d5959f5c90e362484) | [11c4ba0](https://github.com/gregkh/linux/commit/11c4ba0c976415176a6d82d6051457455d5b7e40) | net/sched: sch_qfq: prevent aggregate self-replacement |
| [9141c99](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/9141c99329d71df75ff61f70ddc7031b47716204) | [d43cded](https://github.com/gregkh/linux/commit/d43cded350fe1218493ad3d37a276aff14108ae6) | net/sched: drr: clamp quantum in change class |
| [731f97c](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/731f97cb8b9b5f4d6f1d1e5e0628cd5d0e5ecd5a) | [2e77947](https://github.com/gregkh/linux/commit/2e77947bbf6c166e76c038663832d0914418f761) | net/sched: hhf: clamp quantum in change and init paths |
| [237f7a4](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/237f7a432d58b10b49772a65291edc5779557dbf) | [534cd7e](https://github.com/gregkh/linux/commit/534cd7ecbbc6e8a974f4003a5c1557439c6e0a72) | net/sched: sfq: clamp quantum in change path |
| [913a153](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/913a15349ba74a686de928c27796776cdea61b75) | [1a5c26e](https://github.com/gregkh/linux/commit/1a5c26e586481bc82abc19ac92c3d9f10518f525) | net/sched: bound qdisc_pkt_len to prevent qdisc soft lockup |
| [8655c00](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/8655c007693c1406d7f7a88694a72c9006016a6d) | [9923e1c](https://github.com/gregkh/linux/commit/9923e1c537f91f3530b52d4efce85f3d9c131bf8) | net/sched: fix potential stack infoleak in em_text_dump() |
| [4b4d388](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/4b4d38861ea2439a7fbb412ad4afc64a40b70795) | [85e5512](https://github.com/gregkh/linux/commit/85e5512369d4fe6e5f2c43712d9f9e01d4ae8437) | net/sched: em_text: reject unterminated algo before autoload |
| [f665d69](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/f665d69a7c8e384f28ba84f7a0e9444aac3170ad) | [9042867](https://github.com/gregkh/linux/commit/9042867d4701728f0c6527215b11471759904d8f) | fou: Fix use-after-free in fou_create() |
| [1a64886](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/1a6488660c90a0b0a1aae7dffeaf9e81efc92c8d) | [b1229b2](https://github.com/gregkh/linux/commit/b1229b210ef5a39c58be665e6798203751411842) | fou: reject omitted FOU_ATTR_IPPROTO on FOU_ENCAP_DIRECT |
| [e659b72](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/e659b72152fd0dd98a5305d161871ca70f735219) | [86814e5](https://github.com/gregkh/linux/commit/86814e5370068ec2bf0caa6e6d55c3e5bfc6c324) | tcp: fix use-after-free in do_tcp_getsockopt(TCP_CC_INFO) |
| [fabadf7](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/fabadf7006b1f2b80f038f8431bdd477f6a789d4) | [ba664d8](https://github.com/gregkh/linux/commit/ba664d83638640cf454b65167339cbf20dfd6f10) | net: arp: terminate device name before lookup |
| [3cb511a](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/3cb511ab193808618b0a0a2e6383328d1b453ff6) | [1da16c4](https://github.com/gregkh/linux/commit/1da16c46b8d7101b74bc2d72a04e23cf5c7ddea1) | usb: core: clear both ep_in and ep_out for non-ep0 control endpoints |
| [3f262ac](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/3f262ac9f564fe60893b0969312c70c037d32897) | [c6a288e](https://github.com/gregkh/linux/commit/c6a288e6001bcce16553c3853e0f5a45eaaf85c7) | Bluetooth: L2CAP: validate frame length before control and FCS access |
| [54f049d](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/54f049dc56de16cd73fb8ca2574adbbd447be742) | [bbc310c](https://github.com/gregkh/linux/commit/bbc310caa2b6bf5fe42896ba27da0fbc12e4ac51) | Bluetooth: RFCOMM: validate skb length in rfcomm_recv_frame |
| [56ffa2a](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/56ffa2a47ce8385a52ab91b14624e917d485ef0f) | [aeee917](https://github.com/gregkh/linux/commit/aeee917a4878af95f0c63e18c5f22eaf6299c7b8) | Bluetooth: RFCOMM: Validate MTU in rfcomm_apply_pn() to prevent infinite loop |
| [cf65d87](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/cf65d87f3bed85233307b5e7605893794132acfa) | [a05e54c](https://github.com/gregkh/linux/commit/a05e54c1eeaba10414aa2fde94589a7c9885f2a1) | xhci: Prevent queuing new commands if xhci is inaccessible |
| [e6b1646](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/e6b1646714c03e72eedbf4666a52f89926447fc5) | [2d432d5](https://github.com/gregkh/linux/commit/2d432d59f10a43972217b7bcd777fa320788fc7e) | net/packet: avoid truncating TPACKET_V3 private size |
| [56611a2](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/56611a2b4bc68a0de1af7dbb01d1b118d93241b2) | [805edbd](https://github.com/gregkh/linux/commit/805edbdcb8681da5f7ee43b3c3c809f7a8c31208) | net/packet: clear RX owner on VNET header error |
| [8fb2e8f](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/8fb2e8feab4c4d43d41660340fc600a70fec3a53) | [72abe77](https://github.com/gregkh/linux/commit/72abe77e88c3f1f71c5348124e9b28e285f26950) | af_packet: Don't cast tpacket_hdr.tp_len to int in tpacket_parse_header(). |
| [229fd24](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/229fd247323ab4d916f9cc9574592cee4e021186) | [6fdabd6](https://github.com/gregkh/linux/commit/6fdabd654578e5248c4d0f2435901cc149cb2dd8) | Bluetooth: SMP: reject Security Request over BR/EDR |
| [702324a](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/702324a964c9bf3bc29caeb0946ea65828c9afea) | [ae69dca](https://github.com/gregkh/linux/commit/ae69dca122f6d6046a68cf40153e6e827c77ff5c) | Bluetooth: L2CAP: validate connectionless PSM length |
| [57bbf2e](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/57bbf2e2cd71abc6e5febb08dff05ef05ae3ca89) | [4f46de6](https://github.com/gregkh/linux/commit/4f46de658ce61968aef5ea7ae809d1c180330544) | Bluetooth: RFCOMM: free the skb when the DLC has no owner |
| [6c5be36](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/6c5be364b2650fdfb6f578f94fdd5a0543a2dc48) | [2cc1c39](https://github.com/gregkh/linux/commit/2cc1c3977acbffc417fb5b57699d1df3dcffb5fd) | net: xps: reject an out of range traffic class |

| [852c023](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/852c023fe0a32f341c2b44106655fb424823ba80) | [3a1b23f](https://github.com/gregkh/linux/commit/3a1b23f9ede955e4a8d111ae3ad184904cbce302) | PM: sleep: Fix off-by-one in wakelocks number limit check |

| [f1b889b](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/f1b889b56c548f030334e7ce69389cdf7a02d110) | [afbf39c](https://github.com/gregkh/linux/commit/afbf39c0f2297c6abef6d670a82a2079b0836191) | usb: gadget: configfs: fix out-of-bounds read of qw_sign |

## BACKPORT

| Patch | 6.18.y | Description |
|---|---|---|
| [be6c961](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/be6c961f9264e7a5854ec4b852df976f67c49690) | [03905e5](https://github.com/gregkh/linux/commit/03905e564048b095163cfa42e21d8a382fecfd54) | lib/cmdline: fix get_options() count and overflow with large ranges |
| [69de62e](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/69de62e970db4a86313f38365ed82287b2cb535a) | [3634a1b](https://github.com/gregkh/linux/commit/3634a1beb0395f02807d41a2edf4288732d3f90e) | ALSA: hwdep: Serialize DSP load requests |
| [a6ad0af](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/a6ad0afc82ac17dd7c83f81e8a178b345e92be78) | [04d11c4](https://github.com/gregkh/linux/commit/04d11c4db269e76ded488e650af9b70d523c6cee) | ALSA: control: Fix UAF in snd_ctl_elem_add() on card disconnect |
| [0b95925](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/0b959255fb622cae215e318f2601466e3167a476) | [d0fa85e](https://github.com/gregkh/linux/commit/d0fa85e364968f531ea906df59962e32872e4b63) | USB: gadget: inode: fix mm lifetime handling |
| [f7be8a9](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/f7be8a93caba2e31703b64837d8eb37d7fdf2552) | [2cf81fc](https://github.com/gregkh/linux/commit/2cf81fc9505b148b1b70068303ea6ea4b1212403) | net/packet: prevent TX_RING byte count overflow |
| [287f4f7](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/287f4f79797131c7d3911d8c67812f4e224da14f) | [56d8286](https://github.com/gregkh/linux/commit/56d82862a0a243ac14ba11b6d7b57ddc2d064b95) | af_packet: fix integer overflow in prb_calc_retire_blk_tmo() |
| [8ecf609](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/8ecf6098e36509ff84b5338e9d4fc41ed2af5383) | [d1ebd90](https://github.com/gregkh/linux/commit/d1ebd9081879fd9ae9c8fb7e8928f19cc88ae320) | xfrm: fix compat ALLOCSPI request use-after-free |
| [3baebcc](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/3baebcc0fd90c79d662343ffb69071bcbf28e484) | [a9f9eeb](https://github.com/gregkh/linux/commit/a9f9eeb5344fc7dc625e5700ccf09891bc2603b5) | Bluetooth: L2CAP: Ignore connection responses with wrong ident |
| [9b545c4](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/9b545c48760da1d404131e0c1a659fcc8713df37) | [41e85e5](https://github.com/gregkh/linux/commit/41e85e54e5649a1617698438b0ce64c6f9d83d69) | net/sched: cls_route: Fix in-place replace |
| [0075927](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/00759273e95e491d5fdcf53313209743b446c375) | [ef8154d](https://github.com/gregkh/linux/commit/ef8154d8b52d60338c1fd8d793cd8e891c604c14) | usb: fix UAF when probe runs concurrent to dyn ID removal |
| [f899bf9](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/f899bf9779f2d75bcdbf7533da3bccc4b3e2c052) | [301ac49](https://github.com/gregkh/linux/commit/301ac490daf619b8affe12b07e2d68c99adcda79) | mm: memcontrol: fix NULL pointer deref and UAF from high_work_func() on dying memcg |
| [e4320be](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/e4320bee58f486218251d635745cfd4004999503) | [2465d27](https://github.com/gregkh/linux/commit/2465d27ef90de9105c2bffb6c35f8ce08918e642) | net/sched: fix use-after-free in __tcf_action_put() |
| [388880c](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/388880cc4c9e3d369a69ea437a556dc3bd529953) | [02eea74](https://github.com/gregkh/linux/commit/02eea74948bda0409d7e359969218a814238a42a) | ext4: fix out-of-bounds read in ext4_get_group_info() |
| [1604d0a](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/1604d0a5a92e3437627bebdaab7da94866c1cb6c) | [eb69dba](https://github.com/gregkh/linux/commit/eb69dba4610f68465b95c1045716580f42f8c8ba) | ext4: fix ABBA deadlock in ext4_rmdir() |
| [51ef47c](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/51ef47c98ac77c6337c2182f38d06d7e0703c6e5) | [e422323](https://github.com/gregkh/linux/commit/e4223231b6860141813637a6413c2371ae4d6fa8) | ext4: fix circular lock dependency in ext4_ext_migrate |
| [6f7f2f3](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/6f7f2f3ef3720b57b53190ddcc9a9f25f3902d55) | [29e07ec](https://github.com/gregkh/linux/commit/29e07ec352f0ad06c833a18bf47d82c81f55544f) | ext4: validate donor file superblock early in EXT4_IOC_MOVE_EXT |
| [e6f2fa0](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/e6f2fa0fc7d80b0fc0cdb3fb44aaa7db7938171a) | [2431c46](https://github.com/gregkh/linux/commit/2431c46f95a353ecea7a3db2da54164f2e654505) | f2fs: fix to update superblock crc in sanity_check_area_boundary() |
| [392f54f](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/392f54fe1866a6d84ee1d4aad2685a0213db7719) | [3efe0e0](https://github.com/gregkh/linux/commit/3efe0e0944157fdd2072b4dc7eb0491a317ed272) | net/packet: guard the ll header push in packet_rcv_spkt() |
| [07058dd](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/07058ddd08e6dec646d63c92752abee7d0c401c2) | [bea1687](https://github.com/gregkh/linux/commit/bea16873a071bc62162efb6213e9141ac7732a67) | net: unix: reject negative max_dgram_qlen values |
| [9f8ba30](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/9f8ba30fea39d7b6f60ebe83db556d1b04b58a9c) | [7898bda](https://github.com/gregkh/linux/commit/7898bda1ebc198f5559b301a96dd5398edd4d4d3) | tcp: do not let tcp_rmem be set below 4096 |
| [39fa98c](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/39fa98ce99c7640f54880fac9bbc9b0eacbae110) | [cfb44c6](https://github.com/gregkh/linux/commit/cfb44c6028e6f979720315e0772bbd0d4d33ed61) | tcp: clamp route advmss to TCP_MIN_MSS |
| [2954dc0](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/2954dc08b8cbb08418e0c305146e80ade5340511) | [e9c2864](https://github.com/gregkh/linux/commit/e9c2864ec4cf7c3e2909dcccc6cae8b26d1bbc9a) | workqueue: reject watchdog thresholds that overflow jiffies |
| [81ee8b0](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/81ee8b08ab471308367e5b7a0f8c588eda32abf0) | [ef073ed](https://github.com/gregkh/linux/commit/ef073edd7cfd31aeb90eeab23273102c601f4d8e) | zram: fix out-of-bounds access in writeback_store() |
| [7df5686](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/7df568644120fb6f42f265649d4473e2ebb73f48) | [fb0e9ec](https://github.com/gregkh/linux/commit/fb0e9ecffae59d5479f26500972eea87160d32a9) | zram: fix the issue that the write-back limits might overflow |
| [8221861](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/82218618ed0e4f5cdea9dac890e52909b926b57b) | [d0d15d7](https://github.com/gregkh/linux/commit/d0d15d7a11f2a45e5d29ab4780a094992d7a26a2) | usb: xhci: Fix bounce buffer overflow |
| [b6dc4f8](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/b6dc4f84e9c6a38c32da040ff276b224679006fa) | [b037c2f](https://github.com/gregkh/linux/commit/b037c2f7794aa01ee2a00e43c29645fd2dd2dfb9) | mmc: core: Add validation for host-provided max_segs |
| [ce58926](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/ce58926908874683745c2d6cfcfb88ed58485203) | [4553b50](https://github.com/gregkh/linux/commit/4553b5004eca9c9eae29a421f1a9c4d5db2c9114) | mmc: core: Cancel SDIO IRQ work before freeing host |
| [a5a5f8e](https://github.com/N1709/android_kernel_samsung_universal9830-backport/commit/a5a5f8ef1975f4186ce67280b90f6c4802635d88) | [e098d9c](https://github.com/gregkh/linux/commit/e098d9cc8859614a7f7baebc96e32a5a16b18ed2) | net: tun: bound receive headroom |
## 7.0.y

Fixes taken from upstream 7.0.y stable releases (v7.0.1 onward).
Patches whose upstream context does not exist in 4.19 are listed in
the release notes rather than applied.

| Local | 7.0.y | Description |
|---|---|---|
| 93393a852 | [2b5dd4632966c39da6ba74dbc8689b309065e82c](https://github.com/gregkh/linux/commit/2b5dd4632966c39da6ba74dbc8689b309065e82c) | nfc: llcp: add missing return after LLCP_CLOSED checks |
| ea1d948b3 | [c0128c7157d639a931353ea344fb44aad6d6e17a](https://github.com/gregkh/linux/commit/c0128c7157d639a931353ea344fb44aad6d6e17a) | i2c: s3c24xx: check the size of the SMBUS message before using it |
| 0d2411108 | [1badfc4319224820d5d890f8eab6aa52e4e83339](https://github.com/gregkh/linux/commit/1badfc4319224820d5d890f8eab6aa52e4e83339) | HID: alps: fix NULL pointer dereference in alps_raw_event() |
| 1a6df158b | [600dc40554dc5ad1e6f3af51f700228033f43ea7](https://github.com/gregkh/linux/commit/600dc40554dc5ad1e6f3af51f700228033f43ea7) | net: usb: cdc-phonet: fix skb frags[] overflow in rx_complete() |
| cff57a384 | [46ce8be2ced389bccd84bcc04a12cf2f4d0c22d1](https://github.com/gregkh/linux/commit/46ce8be2ced389bccd84bcc04a12cf2f4d0c22d1) | NFC: digital: Bounds check NFC-A cascade depth in SDD response handler |
| b5f4f33ee | [07704bbf36f57e4379e4cadf96410dab14621e3b](https://github.com/gregkh/linux/commit/07704bbf36f57e4379e4cadf96410dab14621e3b) | ALSA: fireworks: bound device-supplied status before string array lookup |
| 36d777dd8 | [8f98b81fe011e1879e6a7b1247e69e06a5e17af2](https://github.com/gregkh/linux/commit/8f98b81fe011e1879e6a7b1247e69e06a5e17af2) | fbdev: tdfxfb: avoid divide-by-zero on FBIOPUT_VSCREENINFO |
| 1a4a99ecc | [8f993d30b95dc9557a8a96ceca11abed674c8acb](https://github.com/gregkh/linux/commit/8f993d30b95dc9557a8a96ceca11abed674c8acb) | usb: gadget: f_ncm: validate minimum block_len in ncm_unwrap_ntb() |
| b26353ce7 | [c088d5dd2fffb4de1fb8e7f57751c8b82942180a](https://github.com/gregkh/linux/commit/c088d5dd2fffb4de1fb8e7f57751c8b82942180a) | usb: gadget: f_phonet: fix skb frags[] overflow in pn_rx_complete() |
| 48386d702 | [f880aac8a57ebd92abfa685d45424b2998ac1059](https://github.com/gregkh/linux/commit/f880aac8a57ebd92abfa685d45424b2998ac1059) | usb: gadget: renesas_usb3: validate endpoint index in standard request handlers |
| 5f75b7fbb | [2ab833a16a825373aad2ba7d54b572b277e95b71](https://github.com/gregkh/linux/commit/2ab833a16a825373aad2ba7d54b572b277e95b71) | usbip: validate number_of_packets in usbip_pack_ret_submit() |
| d0931ab0d | [609865ab3d5d803556f628e221ecd3d06aed9f30](https://github.com/gregkh/linux/commit/609865ab3d5d803556f628e221ecd3d06aed9f30) | usb: storage: Expand range of matched versions for VL817 quirks entry |
| b694224a5 | [a31e4518bec70333a0a98f2946a12b53b45fe5b9](https://github.com/gregkh/linux/commit/a31e4518bec70333a0a98f2946a12b53b45fe5b9) | fbdev: udlfb: avoid divide-by-zero on FBIOPUT_VSCREENINFO |
| 4309903b1 | [e9418da50d9e5c496c22fe392e4ad74c038a94eb](https://github.com/gregkh/linux/commit/e9418da50d9e5c496c22fe392e4ad74c038a94eb) | ALSA: ctxfi: Limit PTP to a single page |
| 367d0edd0 | [4a1c0ddc6e7bcf2e9db0eeaab9340dcfe97f448f](https://github.com/gregkh/linux/commit/4a1c0ddc6e7bcf2e9db0eeaab9340dcfe97f448f) | ocfs2: handle invalid dinode in ocfs2_group_extend |
| 7008a5705 | [d1db4118489fffd2b2f612140b7acbb477880839](https://github.com/gregkh/linux/commit/d1db4118489fffd2b2f612140b7acbb477880839) | checkpatch: add support for Assisted-by tag |
| 4c78bc466 | [51d8c78be0c27ddb91bc2c0263941d8b30a47d3b](https://github.com/gregkh/linux/commit/51d8c78be0c27ddb91bc2c0263941d8b30a47d3b) | mm/kasan: fix double free for kasan pXds |
| 6414dbda0 | [a66485a934c7187ae8e36517d40615fa2e961cff](https://github.com/gregkh/linux/commit/a66485a934c7187ae8e36517d40615fa2e961cff) | media: em28xx: fix use-after-free in em28xx_v4l2_open() |
| 722862a53 | [8bd29dbe03fc5b0f039ab2395ff37b64236d2f0c](https://github.com/gregkh/linux/commit/8bd29dbe03fc5b0f039ab2395ff37b64236d2f0c) | media: as102: fix to not free memory after the device is registered in as102_usb_probe() |
| 5f94c6b89 | [4a4e0328edd9e9755843787d28f16dd4165f8b48](https://github.com/gregkh/linux/commit/4a4e0328edd9e9755843787d28f16dd4165f8b48) | nilfs2: fix NULL i_assoc_inode dereference in nilfs_mdt_save_to_shadow_map |
| fbf4f82ba | [3b7da2b4d0fe014eff181ed37e3bf832eb8ed258](https://github.com/gregkh/linux/commit/3b7da2b4d0fe014eff181ed37e3bf832eb8ed258) | media: hackrf: fix to not free memory after the device is registered in hackrf_probe() |
| 0408c4b71 | adapted | HID: adapt the s32ton() report_size clamp to 4.19 |
| 09f9847d7 | adapted | mm: adapt the cgwb release ordering to the 4.19 blkcg refcount |

### 7.0.2

Four fixes from v7.0.2 apply to code that exists here: three clean
and the AF_PACKET one adapted.

| Local | Upstream | Subject |
|---|---|---|
| 8da4e7ed2 | [51a8de6c50bf](https://github.com/gregkh/linux/commit/51a8de6c50bf947c8f534cd73da4c8f0a13e7bed) | fuse: reject oversized dirents in page cache |
| 8d7d02934 | [80bb50e2d459](https://github.com/gregkh/linux/commit/80bb50e2d459213cccff3111d5ef98ed4238c0d5) | ALSA: caiaq: take a reference on the USB device in create_card() |
| 4236dbaf1 | [eff87ab17c4e](https://github.com/gregkh/linux/commit/eff87ab17c4e76943e854e9c362fa04606688029) | scripts/dtc: Remove unused dts_version in dtc-lexer.l |
| 87c453293 | adapted | net: packet: copy the vnet header out of the tx ring before parsing |

### 7.0.10 to 7.0.14

Everything from these five releases that applies cleanly to 4.19 is
listed below. They were taken in release order with `git am`.

| Local | Upstream | Subject |
|---|---|---|
| 1fa9fafd3 | [e17492979319](https://github.com/gregkh/linux/commit/e174929793195e0cd6a4adb0cad731b39f9019b4) | net/rds: reset op_nents when zerocopy page pin fails |
| 5e8df8cc5 | [950953f774b3](https://github.com/gregkh/linux/commit/950953f774b3f69da6f413e045ef075e1f3da2df) | drm/gma500/oaktrail_hdmi: fix i2c adapter leak on setup |
| 92bfa0ac7 | [d289478cfc0b](https://github.com/gregkh/linux/commit/d289478cfc0bcf81c7914200d6abdcb78bd04ded) | libceph: handle rbtree insertion error in decode_choose_args() |
| 92de6d8aa | [4c79fc2d5986](https://github.com/gregkh/linux/commit/4c79fc2d598694bda845b46229c9d48b65042970) | libceph: Fix potential out-of-bounds access in crush_decode() |
| 6defd1a70 | [28b0a2ab8c82](https://github.com/gregkh/linux/commit/28b0a2ab8c82d0bbdeb8013029c67c978ce6e4bf) | libceph: Fix potential null-ptr-deref in decode_choose_args() |
| 8ae82fcac | [108d7f951271](https://github.com/gregkh/linux/commit/108d7f951271cbd36ca36efc5e5d106966f5180c) | powerpc/warp: Fix error handling in pika_dtm_thread |
| 8620f36e2 | [5d3cc36b4e77](https://github.com/gregkh/linux/commit/5d3cc36b4e77a27ce7b686b7c59c7072bcb3fa8e) | ceph: fix a buffer leak in __ceph_setxattr() |
| 5f6a319f7 | [d6854daa67be](https://github.com/gregkh/linux/commit/d6854daa67be623860f4e1873fd3d3c275aba4ed) | ALSA: usb-audio: Bound MIDI endpoint descriptor scans |
| 7662fe46e | [2c308cf34284](https://github.com/gregkh/linux/commit/2c308cf34284420963607d677d576a2b4124d8bd) | net: atlantic: preserve PCI wake-from-D3 on shutdown when WOL enabled |
| 7bddde877 | [e4c06479d705](https://github.com/gregkh/linux/commit/e4c06479d7059888adf2f22bc1ebcf053bf691a2) | crypto: af_alg - Cap AEAD AD length to 0x80000000 |
| 7454c21b1 | [9ea16f64189b](https://github.com/gregkh/linux/commit/9ea16f64189bf7b6ba50fc7f0325b3c1f836d105) | drm/amd/display: Read EDID from VBIOS embedded panel info |
| 417ffac69 | [ac27e3f99035](https://github.com/gregkh/linux/commit/ac27e3f99035f132f23bc0409d0e57f11f054c70) | drm/amd/display: Allow DCE link encoder without AUX registers |
| 3f0c170b5 | [8a92cb475ca9](https://github.com/gregkh/linux/commit/8a92cb475ca90d84db769e4d4383e631ace0d6e5) | sctp: discard stale INIT after handshake completion |
| 56915a1f7 | [a201aef1a88b](https://github.com/gregkh/linux/commit/a201aef1a88b675e9eb8487e27d14e2eef3cef80) | ASoC: codecs: ab8500: Fix casting of private data |
| 3eef676fa | [a9bc28aa4e64](https://github.com/gregkh/linux/commit/a9bc28aa4e64320668131349436a650bf42591a5) | NFC: trf7970a: Ignore antenna noise when checking for RF field |
| 84f0ea276 | [01801c359a74](https://github.com/gregkh/linux/commit/01801c359a74737b9b1aa28568b60374d857241a) | net/sched: netem: validate slot configuration |
| b7054e7a2 | [8cf6809cddcb](https://github.com/gregkh/linux/commit/8cf6809cddcbe301aedfc6b51bcd4944d45795f6) | netfilter: nf_conntrack_sip: don't use simple_strtoul |
| 77c99583b | [4b2b4d7d4e20](https://github.com/gregkh/linux/commit/4b2b4d7d4e203c92db8966b163edfacb1f0e1e29) | netfilter: xt_policy: fix strict mode inbound policy matching |
| cae32346e | [fe2b84f9228e](https://github.com/gregkh/linux/commit/fe2b84f9228e2a0903221a4d0d8c350b018e9c0c) | drm/amdgpu/gfx6: Support harvested SI chips with disabled TCCs (v2) |
| 9bc7073c0 | [f902877b6355](https://github.com/gregkh/linux/commit/f902877b635551513729bdf9a8d1422c4aab7741) | rculist: add list_splice_rcu() for private lists |
| 19254a5ed | [1e8e3f449b1e](https://github.com/gregkh/linux/commit/1e8e3f449b1e73b73a843257635b9c50f0cc0f0a) | netfilter: arp_tables: fix IEEE1394 ARP payload parsing |
| 45d7a22b3 | [3b75dd76e64a](https://github.com/gregkh/linux/commit/3b75dd76e64a04771861bb5647951c264919e563) | tracing: branch: Fix inverted check on stat tracer registration |
| 68e0403c2 | [c1aad75595fb](https://github.com/gregkh/linux/commit/c1aad75595fb67edc7fda8af249d3b886efa1be9) | mailbox: add sanity check for channel array |
| ae0833481 | [c802f460dd48](https://github.com/gregkh/linux/commit/c802f460dd485c1332b5a35e7adcfb2bc22536a2) | cgroup/rdma: fix integer overflow in rdmacg_try_charge() |
| c62164f1f | [869b93ba0408](https://github.com/gregkh/linux/commit/869b93ba04088713596e68453c1146f52f713290) | fbdev: offb: fix PCI device reference leak on probe failure |
| aba3c1776 | [4078c5611d75](https://github.com/gregkh/linux/commit/4078c5611d7585548b249377ebd60c272e410490) | nfp: fix swapped arguments in nfp_encode_basic_qdr() calls |
| eef7b605e | [1ada03fdef82](https://github.com/gregkh/linux/commit/1ada03fdef82d3d7d2edb9dcd3acc91917675e48) | net/sched: sch_sfb: annotate data-races in sfb_dump_stats() |
| fab6bbc12 | [bbfaa73ea687](https://github.com/gregkh/linux/commit/bbfaa73ea6871db03dc05d7f05f00557a8981f25) | net/sched: sch_fq_codel: remove data-races from fq_codel_dump_stats() |
| 6bcd698fd | [a6edf2cd4156](https://github.com/gregkh/linux/commit/a6edf2cd4156b71e07258876b7626692e158f7e8) | net_sched: sch_hhf: annotate data-races in hhf_dump_stats() |
| 1d56b1a56 | [c88eb7e8d839](https://github.com/gregkh/linux/commit/c88eb7e8d8397a8c1db59c425332c5a30b2a1682) | net/rds: zero per-item info buffer before handing it to visitors |
| b156b6bfe | [f5ca450087c3](https://github.com/gregkh/linux/commit/f5ca450087c3baf3651055e7a6de92600f827af3) | netfilter: nfnetlink_osf: fix out-of-bounds read on option matching |
| c797396a7 | [67bf42cae41d](https://github.com/gregkh/linux/commit/67bf42cae41d847fd6e5749eb68278ca5d748b25) | ipvs: fix MTU check for GSO packets in tunnel mode |
| e09bdd4fb | [b6fe26f86a16](https://github.com/gregkh/linux/commit/b6fe26f86a1649f84e057f3f15605b08eda15497) | netfilter: xtables: restrict several matches to inet family |
| 0191883a2 | [6e7066bdb481](https://github.com/gregkh/linux/commit/6e7066bdb481a87fe88c4fa563e348c03b2d373d) | netfilter: conntrack: remove sprintf usage |
| 10ae13fc2 | [2091c6aa0df6](https://github.com/gregkh/linux/commit/2091c6aa0df6aba47deb5c8ab232b1cb60af3519) | openvswitch: cap upcall PID array size and pre-size vport replies |
| 34dfd6b9c | [0cf004ffb61c](https://github.com/gregkh/linux/commit/0cf004ffb61cd32d140531c3a84afe975f9fc7ea) | sctp: fix OOB write to userspace in sctp_getsockopt_peer_auth_chunks |
| e671567b0 | [aa3f7fe40935](https://github.com/gregkh/linux/commit/aa3f7fe409350857c25d050482a2eef2cfd69b58) | e1000e: Unroll PTP in probe error handling |
| 63445680e | [a24162f18825](https://github.com/gregkh/linux/commit/a24162f18825684ad04e3a5d0531f8a50d679347) | i40e: don't advertise IFF_SUPP_NOFCS |
| c3fa691ad | [d6d4ff335db2](https://github.com/gregkh/linux/commit/d6d4ff335db2d9242937ca474d292010acd35c38) | tcp: inline tcp_chrono_start() |
| 8bd68f34d | [bfeaa6814bd3](https://github.com/gregkh/linux/commit/bfeaa6814bd3f9a1f6d525b3b35a03b9a0368961) | PCMCIA: Fix garbled log messages for KERN_CONT |
| 79d73671d | [57b3ec396dd8](https://github.com/gregkh/linux/commit/57b3ec396dd898aadc073bb16f3d05ee64b2c8af) | sh: Include <linux/io.h> in dac.h |
| bee266820 | [8e8cb6f39930](https://github.com/gregkh/linux/commit/8e8cb6f39930e836144f51cdb6d409c9e4cb71fe) | scsi: hpsa: Enlarge controller and IRQ name buffers |
| f5f7dfd32 | [f520a492e07b](https://github.com/gregkh/linux/commit/f520a492e07bc6718e26cfb7543ab4cadd8bb0e2) | clk: xgene: Fix mapping leak in xgene_pllclk_init() |
| 5c9420b21 | [096abbb6682e](https://github.com/gregkh/linux/commit/096abbb6682ee031a0f5ce9f4c71ead9fa63d31e) | clk: qoriq: avoid format string warning |
| 00319bd8c | [9faf20720895](https://github.com/gregkh/linux/commit/9faf207208951460f3f7eefbc112246c8d28ff1b) | clk: imx: imx6q: Fix device node reference leak in of_assigned_ldb_sels() |
| 129ec23cd | [2bf2d65f7669](https://github.com/gregkh/linux/commit/2bf2d65f76697820dbc4227d13866293576dd90a) | scsi: target: core: Fix integer overflow in UNMAP bounds check |
| 5fea6766a | [d06a310b45e1](https://github.com/gregkh/linux/commit/d06a310b45e153872033dd0cf19d5a2279121099) | scsi: sg: Resolve soft lockup issue when opening /dev/sgX |
| 6e7466d88 | [6ed3d14fc45d](https://github.com/gregkh/linux/commit/6ed3d14fc45d3da6025e7fe4a6a09066856698e2) | RDMA/core: Prefer NLA_NUL_STRING |
| 6132d6c50 | [f83c8dda456c](https://github.com/gregkh/linux/commit/f83c8dda456ce4863f346aa26d88efa276eda35d) | nfs/blocklayout: Fix compilation error (`make W=1`) in bl_write_pagelist() |
| 334e98df3 | [a5a65a7fb2f7](https://github.com/gregkh/linux/commit/a5a65a7fb2f7796bbe492cd6be59c92cb64377d1) | mfd: mc13xxx-core: Fix memory leak in mc13xxx_add_subdevice_pdata() |
| 8006a4df1 | [34006f77890d](https://github.com/gregkh/linux/commit/34006f77890d050e6d80cbee365b5d703c1140b4) | pinctrl: abx500: Fix type of 'argument' variable |
| f5aad30f5 | [e1d486445af3](https://github.com/gregkh/linux/commit/e1d486445af3c392628532229f7ce5f5cf7891b6) | bpf, arm32: Reject BPF-to-BPF calls and callbacks in the JIT |
| d63b21a41 | [e5f635edd393](https://github.com/gregkh/linux/commit/e5f635edd393aeaa7cad9e42831d397e6e2e1eed) | bpf: Fix precedence bug in convert_bpf_ld_abs alignment check |
| 20bb501ba | [8df2c1b47ee3](https://github.com/gregkh/linux/commit/8df2c1b47ee3cd50fd454f75c7a7e2ae8a6adf72) | HID: usbhid: fix deadlock in hid_post_reset() |
| deefb0796 | [7253091766de](https://github.com/gregkh/linux/commit/7253091766ded0fd81fe8d8be9b8b835495b06e8) | HID: asus: do not abort probe when not necessary |
| 225d02aa5 | [51d33b42b8ae](https://github.com/gregkh/linux/commit/51d33b42b8ae23da92819d28439fdd5636c45186) | HID: asus: make asus_resume adhere to linux kernel coding standards |
| 6229fc4f8 | [5ec1d1e97de1](https://github.com/gregkh/linux/commit/5ec1d1e97de134beed3a5b08235a60fc1c51af96) | tracing: Rebuild full_name on each hist_field_name() call |
| c50d642a9 | [70b672833f40](https://github.com/gregkh/linux/commit/70b672833f4025341c11b22c7f83778a5cd611bc) | ocfs2: validate group add input before caching |
| 192932dfb | [8f687eeed3da](https://github.com/gregkh/linux/commit/8f687eeed3da3012152b0f9473f578869de0cd7b) | ocfs2: validate bg_bits during freefrag scan |
| c1e78d740 | [d12f558e6200](https://github.com/gregkh/linux/commit/d12f558e6200b3f47dbef9331ed6d115d2410e59) | ocfs2: fix listxattr handling when the buffer is full |
| c44f8fe87 | [675a0dd596e7](https://github.com/gregkh/linux/commit/675a0dd596e712404557286d0a883b54ee28e4f4) | arm64/xor: fix conflicting attributes for xor_block_template |
| db15524c6 | [01b61e8dda9b](https://github.com/gregkh/linux/commit/01b61e8dda9b0fdb0d4cda43de25f4e390554d7b) | ocfs2/dlm: fix off-by-one in dlm_match_regions() region comparison |
| 92a0fc4b6 | [7ab3fbb01bc6](https://github.com/gregkh/linux/commit/7ab3fbb01bc6d79091bc375e5235d360cd9b78be) | ocfs2/dlm: validate qr_numregions in dlm_match_regions() |
| e3ab7a1f6 | [9597ab9a8296](https://github.com/gregkh/linux/commit/9597ab9a8296ab337e6820f8a717ff621078b632) | memory: tegra124-emc: Fix dll_change check |
| eed977e4e | [48a428215782](https://github.com/gregkh/linux/commit/48a428215782321b56956974f23593e40ce84b7a) | efi/capsule-loader: fix incorrect sizeof in phys array reallocation |
| ac60742cf | [e93ab401da4b](https://github.com/gregkh/linux/commit/e93ab401da4b2e2c1b8ef2424de2f238d51c8b2d) | quota: Fix race of dquot_scan_active() with quota deactivation |
| a9891be30 | [a2de57a3c819](https://github.com/gregkh/linux/commit/a2de57a3c8192dcd67cccaff6c341b93748d799b) | ktest: Honor empty per-test option overrides |
| 91b733195 | [057854f8a595](https://github.com/gregkh/linux/commit/057854f8a595160656fe77ed7bf0d2403724b915) | ktest: Avoid undef warning when WARNINGS_FILE is unset |
| 9f3a60a9f | [2d028f3e4bbb](https://github.com/gregkh/linux/commit/2d028f3e4bbbfd448928a8d3d2814b0b04c214f4) | selftest: memcg: skip memcg_sock test if address family not supported |
| 6def32462 | [cf50ccdb765b](https://github.com/gregkh/linux/commit/cf50ccdb765b3a6f1cd8e75642b0439fea0263a5) | drm/msm: Reject fb creation from _NO_SHARE objs |
| 5afd3fcbb | [127367ad2e0f](https://github.com/gregkh/linux/commit/127367ad2e0f4870de60c6d719ae82ecf68d674c) | drm/sun4i: Fix resource leaks |
| a5dd4594d | [5d441a4bc936](https://github.com/gregkh/linux/commit/5d441a4bc93642ed6f41da87327a39946b4e1455) | platform/chrome: chromeos_tbmc: Drop wakeup source on remove |
| f1ac79252 | [e4f66341779d](https://github.com/gregkh/linux/commit/e4f66341779d0cf4c83c74793753a84094286d9e) | dm cache: fix concurrent write failure in passthrough mode |
| a40a7de1a | [2d1f7b65f5de](https://github.com/gregkh/linux/commit/2d1f7b65f5deedd2e6b09fdc6ea27f8375f24b45) | dm cache policy smq: fix missing locks in invalidating cache blocks |
| 29820fdb2 | [0c5eef0aad50](https://github.com/gregkh/linux/commit/0c5eef0aad508231d8e43ff8392692925e131b68) | dm cache: fix write path cache coherency in passthrough mode |
| 252c6dc42 | [7d1f98d668ee](https://github.com/gregkh/linux/commit/7d1f98d668ee34c1d15bdc0420fdd062f24a27c0) | dm cache: fix null-deref with concurrent writes in passthrough mode |
| c6433e4f0 | [272aabef50bc](https://github.com/gregkh/linux/commit/272aabef50bc3fe58edd26de000f4cdd41bdbe60) | ASoC: sti: Return errors from regmap_field_alloc() |
| 6ece5fab6 | [06277983eca4](https://github.com/gregkh/linux/commit/06277983eca4a31d3c2114fa33d99a6e82484b11) | drm/sun4i: backend: fix error pointer dereference |
| c6ffd36b5 | [bf6f95ae3b8b](https://github.com/gregkh/linux/commit/bf6f95ae3b8b2638c0e1d6d802d50983ce5d0f45) | sctp: fix missing encap_port propagation for GSO fragments |
| d2ee90f94 | [68d39ea5e0ad](https://github.com/gregkh/linux/commit/68d39ea5e0adc9ecaea1ce8abd842ec972eb8718) | Bluetooth: hci_ldisc: Clear HCI_UART_PROTO_INIT on error |
| c95ef23ca | [12bec2bd4b76](https://github.com/gregkh/linux/commit/12bec2bd4b76d81c5d3996bd14ec1b7f4d983747) | bpf: reject short IPv4/IPv6 inputs in bpf_prog_test_run_skb |
| 39b51bbea | [2bb6379416fd](https://github.com/gregkh/linux/commit/2bb6379416fd19f44c3423a00bfd8626259f6067) | ppp: require CAP_NET_ADMIN in target netns for unattached ioctls |
| ff3a3a430 | [10f86a2a5c91](https://github.com/gregkh/linux/commit/10f86a2a5c91fc4c4d001960f1c21abe52545ef6) | bpf: Fix same-register dst/src OOB read and pointer leak in sock_ops |
| 4ac1fdbaa | [65782b2db732](https://github.com/gregkh/linux/commit/65782b2db7321d5f97c16718c4c7f6c7205a56be) | net/sched: cls_fw: fix NULL dereference of "old" filters before change() |
| ce4878de1 | [1dfd95bdf4d1](https://github.com/gregkh/linux/commit/1dfd95bdf4d18d263aa8fad06bfb9f4d9c992b18) | netfilter: nft_fwd_netdev: check ttl/hl before forwarding |
| 52e715de3 | [57f3f53d2c9c](https://github.com/gregkh/linux/commit/57f3f53d2c9c5a9e133596e2f7bc1c50688a6d38) | net: bcmgenet: fix off-by-one in bcmgenet_put_txcb |
| c78b722d2 | [a0c584fc1805](https://github.com/gregkh/linux/commit/a0c584fc18056709c8e047a82a6045d6c209f4ce) | bpf: Fix use-after-free in offloaded map/prog info fill |
| 9ff17a6ff | [a1aa9ef47c29](https://github.com/gregkh/linux/commit/a1aa9ef47c299c5bbc30594d3c2f0589edf908e6) | bpf: Fix stale offload->prog pointer after constant blinding |
| c4e407979 | [5828b9e5b272](https://github.com/gregkh/linux/commit/5828b9e5b272ecff7cf5d345128d3de7324117f7) | bpf: fix end-of-list detection in cgroup_storage_get_next_key() |
| e9fede85d | [c064abc68e00](https://github.com/gregkh/linux/commit/c064abc68e009d2cc18416e7132d9c25e03125b6) | firmware: dmi: Correct an indexing error in dmi.h |
| b94cdc879 | [756a0e011cfc](https://github.com/gregkh/linux/commit/756a0e011cfca0b45a48464aa25b05d9a9c2fb0b) | locking: Fix rwlock support in <linux/spinlock_up.h> |
| 0eb7a930a | [2ddb69f686ef](https://github.com/gregkh/linux/commit/2ddb69f686ef7a621645e97fc7329c50edf5d0e5) | pstore/ram: fix resource leak when ioremap() fails |
| 06e1e97fe | [be3e5d10643d](https://github.com/gregkh/linux/commit/be3e5d10643d3be1cbac9d9939f220a99253f980) | nilfs2: reject zero bd_oblocknr in nilfs_ioctl_mark_blocks_dirty() |
| a3d9f77bc | [2b31e86387e6](https://github.com/gregkh/linux/commit/2b31e86387e60b3689339f0f0fbb4d3623d9d494) | drbd: Balance RCU calls in drbd_adm_dump_devices() |
| ab551b64c | [0621c385fda1](https://github.com/gregkh/linux/commit/0621c385fda1376e967f37ccd534c26c3e511d14) | fs/omfs: reject s_sys_blocksize smaller than OMFS_DIR_START |
| 5b4260d69 | [43a1e3744548](https://github.com/gregkh/linux/commit/43a1e3744548e6fd85873e6fb43e293eb4010694) | security/keys: fix missed RCU read section on lookup |
| ef025137c | [78effd896eee](https://github.com/gregkh/linux/commit/78effd896eee11ac9db9bcbb53e7bbcad96073d7) | udp: Fix UDP length on last GSO_PARTIAL segment |
| ef306aef5 | [36a8d04a8293](https://github.com/gregkh/linux/commit/36a8d04a8293afcb9304cf0cd3741f67698f2a1a) | net: ethernet: cs89x0: remove stale CONFIG_MACH_MX31ADS reference |
| 49419ae5e | [b266bacba796](https://github.com/gregkh/linux/commit/b266bacba796ff5c4dcd2ae2fc08aacf7ab39153) | net: ethernet: cortina: Drop half-assembled SKB |
| 9f9906d71 | [06937db21ee3](https://github.com/gregkh/linux/commit/06937db21ee311ed07eba47954447245041a982d) | net: ethernet: cortina: Make RX SKB per-port |
| b5124e62e | [0fa10fb77069](https://github.com/gregkh/linux/commit/0fa10fb77069fb67aa51384868ef3702b7791465) | irqchip/ath79-cpu: Remove unused function |
| d6371c2e8 | [b64963a2ceeb](https://github.com/gregkh/linux/commit/b64963a2ceeb7529310b6cf253a1e540784422f4) | batman-adv: tt: fix negative tt_buff_len |
| d66edd024 | [fc92cdfcb295](https://github.com/gregkh/linux/commit/fc92cdfcb295cefa4344d71a527d61b638b7bfc4) | batman-adv: tt: fix negative last_changeset_len |
| 4f551e297 | [6c65cf23d4c6](https://github.com/gregkh/linux/commit/6c65cf23d4c6170fcf5714c32aa64689718cb142) | batman-adv: tp_meter: avoid use of uninit sender vars |
| 14588c33d | [0459430add32](https://github.com/gregkh/linux/commit/0459430add32ea41f3e2ef9351610e6d33627a6b) | batman-adv: bla: fix report_work leak on backbone_gw purge |
| b6ea338db | [bc62216dc8e2](https://github.com/gregkh/linux/commit/bc62216dc8e221e3781afa14430f45208bfa9af9) | batman-adv: frag: disallow unicast fragment in fragment |
| 49a1eb7a2 | [94f3b133168d](https://github.com/gregkh/linux/commit/94f3b133168d1c49895e7cc6afbcf1cc0b354602) | batman-adv: fix tp_meter counter underflow during shutdown |
| 265788b80 | [2d8826a2d365](https://github.com/gregkh/linux/commit/2d8826a2d3657cea66fb0370f9e521575a673871) | batman-adv: dat: handle forward allocation error |
| 3d8185687 | [a340a51ed801](https://github.com/gregkh/linux/commit/a340a51ed801eab7bb454150c226323b865263cc) | batman-adv: clear current gateway during teardown |
| 607e01f47 | [cd86529ec614](https://github.com/gregkh/linux/commit/cd86529ec61474a38c3837fb7823790a7c3f8cce) | drm/amd/display: Fix integer overflow in bios_get_image() |
| 3e75727d3 | [b52a8d52c312](https://github.com/gregkh/linux/commit/b52a8d52c3125ec9a93106ed816582368de34426) | scsi: isci: Fix use-after-free in device removal path |
| e139a8fcd | [2ccd8ff980b5](https://github.com/gregkh/linux/commit/2ccd8ff980b50e842481bae71102fa3883fc4377) | arm64: probes: Handle probes on hinted conditional branch instructions |
| c16056565 | [8f0f5c4fb9df](https://github.com/gregkh/linux/commit/8f0f5c4fb9df0e19a341e0c6ed8dc4fda9124f03) | tracing: Do not call map->ops->elt_free() if elt_alloc() fails |
| ac9ba883a | [5d49b568c188](https://github.com/gregkh/linux/commit/5d49b568c188dc77199d8d2b959c91da8cc27cf1) | ixgbevf: fix use-after-free in VEPA multicast source pruning |
| 499446eb7 | [915fab69823a](https://github.com/gregkh/linux/commit/915fab69823a14c170dbaa3b41978768e0fe62fc) | ipv4: raw: reject IP_HDRINCL packets with ihl < 5 |
| b91a9948e | [99e22ddf4edb](https://github.com/gregkh/linux/commit/99e22ddf4edb63dc8382bc028af928056d3450cf) | vsock/vmci: fix UAF when peer resets connection during handshake |
| 2445e4a42 | [4322dcde6b41](https://github.com/gregkh/linux/commit/4322dcde6b4173c2d8e8e6118ed290794263bcc8) | netfilter: ip6t_hbh: reject oversized option lists |
| 0df3fdd85 | [9a1730245e41](https://github.com/gregkh/linux/commit/9a1730245e416d11ad5c0f2c100061d61cc43f60) | net: bcmgenet: keep RBUF EEE/PM disabled |
| 6ded32cc6 | [dbc81608e3a6](https://github.com/gregkh/linux/commit/dbc81608e3a653dea6cf403f20cae35468b8ab9c) | phonet/pep: disable BH around forwarded sk_receive_skb() |
| ed2c1d55c | [59e932ded949](https://github.com/gregkh/linux/commit/59e932ded949fa6f0340bf7c6d7818f962fa4fd2) | Bluetooth: bnep: Fix UAF read of dev->name |
| a744ee874 | [7b7d6572145c](https://github.com/gregkh/linux/commit/7b7d6572145c1dab2dd9bfb550b188e5f0ff3c3f) | ALSA: asihpi: Fix potential OOB array access at reading cache |
| dc8bdad5b | [b59d5c51bb32](https://github.com/gregkh/linux/commit/b59d5c51bb328a60749b4dd5fe7e649bfb4089b4) | ALSA: ua101: Reject too-short USB descriptors |
| b9c740567 | [237557b8a81a](https://github.com/gregkh/linux/commit/237557b8a81ab948e8332f7c0058e758f081c0a3) | sysfs: don't remove existing directory on update failure |
| cdda9c5d3 | [d1e280334b7f](https://github.com/gregkh/linux/commit/d1e280334b7f0a1df441e08bd1f6a1bcc36b3bbb) | usb: core: Fix SuperSpeed root hub wMaxPacketSize |
| f83ef53d7 | [8572955630f3](https://github.com/gregkh/linux/commit/8572955630f30948837088aa98bcbe0532d1ceac) | serial: zs: Switch to using channel reset |
| 176ab3239 | [6c05cf72e133](https://github.com/gregkh/linux/commit/6c05cf72e13314ce9b770b5951695dc5a2152920) | serial: zs: Fix bootconsole handover lockup |
| 71d439dc7 | [ca904f4b4235](https://github.com/gregkh/linux/commit/ca904f4b42355287bc5ce8b7550ebe909cda4c2c) | serial: dz: Fix bootconsole message clobbering at chip reset |
| 46b82d514 | [d15cd40cb185](https://github.com/gregkh/linux/commit/d15cd40cb1858f75846eaafa9a6bca841b790a92) | serial: zs: Fix swapped RI/DSR modem line transition counting |
| 8df8ab3e5 | [92b1ea22454b](https://github.com/gregkh/linux/commit/92b1ea22454b08a39baef3a7290fb3ec50366616) | serial: sh-sci: fix memory region release in error path |
| eeb1237b3 | [9eed1bd59937](https://github.com/gregkh/linux/commit/9eed1bd59937e6828b00d2f2dfef631d964f3636) | scsi: fcoe: Reject FIP descriptors with zero fip_dlen in CVL walker |
| dd3e4a4a2 | [01deda015206](https://github.com/gregkh/linux/commit/01deda0152066c6c955f0619114ea6afa070aaec) | thunderbolt: property: Reject u32 wrap in tb_property_entry_valid() |
| 0fb4b66dd | [7d9633528dd4](https://github.com/gregkh/linux/commit/7d9633528dd40e33964d2dc74a5abbf5c4d116ce) | usb: gadget: dummy_hcd: Reject hub port requests for non-existent ports |
| 8b2204e05 | [c8547c74988e](https://github.com/gregkh/linux/commit/c8547c74988e0b5f4cbb1b895e2a57aae084f070) | usb: gadget: net2280: Fix double free in probe error path |
| c0baa7c50 | [245aba83e3c2](https://github.com/gregkh/linux/commit/245aba83e3c288e176ed037a1f6b618b09e92ed8) | USB: serial: mct_u232: fix missing interrupt-in transfer sanity check |
| b374d8ebb | [4085f0dbb1ce](https://github.com/gregkh/linux/commit/4085f0dbb1ce2251c9a5938d693de6593f0ab2bd) | USB: serial: mxuport: fix memory corruption with small endpoint |
| 7d7d9a5d5 | [ab8336a7e414](https://github.com/gregkh/linux/commit/ab8336a7e414f018430aa1af3a46944032f7ff96) | USB: serial: keyspan: fix missing indat transfer sanity check |
| c4c44117b | [9f9bfc80c67f](https://github.com/gregkh/linux/commit/9f9bfc80c67f35a275820da7e83a35dface08281) | USB: serial: cypress_m8: validate interrupt packet headers |
| 09355d837 | [4ce058df2ee0](https://github.com/gregkh/linux/commit/4ce058df2ee02cc2a0f0fd5cd64ce6f1482a0b65) | USB: serial: belkin_sa: validate interrupt status length |
| 2c4c8ecca | [121d2f682ba9](https://github.com/gregkh/linux/commit/121d2f682ba912b1427cddca7cf84840f41cc620) | usb: usbtmc: reject interrupt endpoints with small wMaxPacketSize |
| b1ef6002e | [52f2ad3f7e5e](https://github.com/gregkh/linux/commit/52f2ad3f7e5eb3b5908e1d685d4342519dc9cfcd) | usb: usbtmc: check URB actual_length for interrupt-IN notifications |
| ef55e3179 | [b53ebb811e00](https://github.com/gregkh/linux/commit/b53ebb811e00be50a779ce4e7aee604178b4a825) | usb: storage: Add quirks for PNY Elite Portable SSD |
| 2592ae384 | [9ddb9c0deca4](https://github.com/gregkh/linux/commit/9ddb9c0deca48d2c2a22ebf4d2f35c925a520328) | USB: quirks: add NO_LPM for Lenovo ThinkPad USB-C Dock Gen2 hub controllers |
| 5ed4a8f34 | [6fe472c1bbbe](https://github.com/gregkh/linux/commit/6fe472c1bbbe238e91141f7cabc1226e96a60d43) | tty: serial: pch_uart: add check for dma_alloc_coherent() |
| 6aef53ab9 | [baa0210fb6a9](https://github.com/gregkh/linux/commit/baa0210fb6a9dc3882509a9411b6d284d88fe30e) | Input: atmel_mxt_ts - fix boundary check in mxt_prepare_cfg_mem |
| 82f6dba3d | [bed6e04be8e6](https://github.com/gregkh/linux/commit/bed6e04be8e6b9133d8b16d5a42d0e0ce674fa9a) | netfilter: conntrack: tcp: do not force CLOSE on invalid-seq RST without direction check |
| 6998222d2 | [7e2a4f7ca095](https://github.com/gregkh/linux/commit/7e2a4f7ca0952820731ef7bdadfc9a9e9d3571b4) | xfrm: route MIGRATE notifications to caller's netns |
| e4c23a823 | [f040e590c035](https://github.com/gregkh/linux/commit/f040e590c035bfd9553fe79ee9585caf1b14d67b) | nfc: hci: fix out-of-bounds read in HCP header parsing |
| f8837b55d | [11b326fb0a37](https://github.com/gregkh/linux/commit/11b326fb0a374f4654f9be22d0f0f7abd9f7d3fe) | ip6: vti: Use ip6_tnl.net in vti6_changelink(). |
| 9c651dc45 | [dd433671fef3](https://github.com/gregkh/linux/commit/dd433671fef381fdaf7b530c631e6b782d66e224) | ipv6: validate extension header length before copying to cmsg |
| 65dd8ba15 | [8b484efd5cb4](https://github.com/gregkh/linux/commit/8b484efd5cb4eeef9021a661e198edc5349dacf6) | ip6: vti: Use ip6_tnl.net in vti6_siocdevprivate(). |
| bbebbe65b | [f72eed9b84fb](https://github.com/gregkh/linux/commit/f72eed9b84fb771019a955908132410a9ba9ea3f) | bpf: sockmap: fix tail fragment offset in bpf_msg_push_data |
| 85f8b9d21 | [f75e3eb08fe3](https://github.com/gregkh/linux/commit/f75e3eb08fe31d30a9af6ed80cdd22e6772837e2) | wireguard: send: append trailer after expanding head |
| c5edeec33 | [76b0d0baa9ae](https://github.com/gregkh/linux/commit/76b0d0baa9ae9c60e726bbe1b6ff0bec2c993634) | Input: elan_i2c - validate firmware size before use |
| 0a9f145cb | [9ea06a3fbf9f](https://github.com/gregkh/linux/commit/9ea06a3fbf9f16e0d98c52cb3b99642be15ec281) | usb: dwc2: Fix use after free in debug code |
| 0501cc7e3 | [6f5ed4f2c7c8](https://github.com/gregkh/linux/commit/6f5ed4f2c7c83f33344e0ba179f72a12e5dad4a4) | iio: buffer: hw-consumer: fix use-after-free in error path |
| 179a9d9c0 | [1f4f0bcc5255](https://github.com/gregkh/linux/commit/1f4f0bcc5255dec5c4c3a1551bf49d8c33b69b20) | iio: light: cm3323: fix reg_conf not being initialized correctly |
| 95e40e6ba | [4701e471c168](https://github.com/gregkh/linux/commit/4701e471c16866e7aa8f5e6a3a6b0d31e097e2c9) | iio: temperature: tsys01: fix broken PROM checksum validation |
| f5884fa4e | [6bdc3023d62e](https://github.com/gregkh/linux/commit/6bdc3023d62ed5c7d591f0eb27a5adb37fb892ae) | iio: gyro: itg3200: fix i2c read into the wrong stack location |
| a5b024024 | [422b5bbf333f](https://github.com/gregkh/linux/commit/422b5bbf333f75fb486855ad0eedc23cf21f3277) | iio: adc: viperboard: Fix error handling in vprbrd_iio_read_raw |
| ec79a2187 | [d0a228d90342](https://github.com/gregkh/linux/commit/d0a228d903425e653f18a4341e60c0538afb6d41) | iio: dac: max5821: fix return value check in powerdown sync |
| d4256d90f | [852534744c2d](https://github.com/gregkh/linux/commit/852534744c2d35626a604f128ff0b8ec12805591) | iio: adc: xilinx-xadc: Fix sequencer mode in postdisable for dual mux |
| 495fd48e7 | [ef15ccbb3e86](https://github.com/gregkh/linux/commit/ef15ccbb3e8640a723c42ad90eaf81d66ae02017) | parport: Fix race between port and client registration |
| 857eec5cc | [2a3ac9ee11db](https://github.com/gregkh/linux/commit/2a3ac9ee11dbb9845f3947cef4a79dba658cf6f6) | Bluetooth: HIDP: fix missing length checks in hidp_input_report() |
| 55e77eb2f | [974820a59efd](https://github.com/gregkh/linux/commit/974820a59efde7c1a7e1260bcfe9bb81f833cc9f) | hpfs: fix a crash if hpfs_map_dnode_bitmap fails |
| 676a2aff7 | [82855073c108](https://github.com/gregkh/linux/commit/82855073c1081732656734b74d7d1d5e4cfd0da7) | Bluetooth: btusb: Allow firmware re-download when version matches |
| 120e56e5c | [dab48a7e74e6](https://github.com/gregkh/linux/commit/dab48a7e74e6a394f3aa0461a2b1fb0c7b38fcb8) | Input: ims-pcu - fix usb_free_coherent() size in ims_pcu_buffers_free() |
| ccb7a388e | [438061ed1ad8](https://github.com/gregkh/linux/commit/438061ed1ad85e6743e2dce826671772d81089ec) | USB: serial: safe_serial: fix memory corruption with small endpoint |
| 436a66e8c | [fbceb39b536e](https://github.com/gregkh/linux/commit/fbceb39b536e40c2f7cc47ab42037bb7c2b7ced9) | drm/i915/psr: Add defininitions for INTEL_WA_REGISTER_CAPS DPCD register |
| 6ea963046 | [f14fe6395a8b](https://github.com/gregkh/linux/commit/f14fe6395a8b3d961a61e138ad7b36ba3626dd4e) | sctp: fix race between sctp_wait_for_connect and peeloff |
| e76aeee59 | [eda0b7f203bb](https://github.com/gregkh/linux/commit/eda0b7f203bb166c98d1418b204135bd566ac83b) | net/sched: Revert "net/sched: Restrict conditions for adding duplicating netems to qdisc tree" |
| 325dffd5a | [7205b5870227](https://github.com/gregkh/linux/commit/7205b58702273baf21d6ba7992e6ba15852325f7) | scsi: core: Run queues for all non-SDEV_DEL devices from scsi_run_host_queues |
| 00dfb238d | [3589d20a666c](https://github.com/gregkh/linux/commit/3589d20a666caf30ad100c960a2de7de390fce88) | net/iucv: fix locking in .getsockopt |
| 7ef59270c | [70f8592ee905](https://github.com/gregkh/linux/commit/70f8592ee90585272018a725054b6eb2ab7e99ca) | net: netlink: fix sending unassigned nsid after assigned one |
| 42696c9a2 | [f438d1786d65](https://github.com/gregkh/linux/commit/f438d1786d657d57790c5d138d6db3fc9fdac392) | netfilter: ebtables: fix OOB read in compat_mtw_from_user |
| 07cf5505d | [c376f07e16c0](https://github.com/gregkh/linux/commit/c376f07e16c02239ed44cabb97145d03f65b4d15) | netfilter: xt_cpu: prefer raw_smp_processor_id |
| d7e6db485 | [b493ea2765cc](https://github.com/gregkh/linux/commit/b493ea2765cc17cb8aa7e7544a4b6dcb05b6ed77) | nfc: llcp: Fix use-after-free race in nfc_llcp_recv_cc() |
| c09928503 | [f4268b466190](https://github.com/gregkh/linux/commit/f4268b466190dae95a7585f69b4f1f8ad097632c) | nfc: llcp: Fix use-after-free in llcp_sock_release() |
| 3f69d1ad8 | [1b9bc71153b0](https://github.com/gregkh/linux/commit/1b9bc71153b01dbde8045b9edede4240f4f5520e) | net/sched: sch_sfb: Replace direct dequeue call with peek and qdisc_dequeue_peeked |
| 934015321 | [00633c468382](https://github.com/gregkh/linux/commit/00633c4683828acd5256fa8d5163f440d74bbe71) | fs/fcntl: fix SOFTIRQ-unsafe lock order in fasync signaling |
| 1baa64737 | [da48bc4461b8](https://github.com/gregkh/linux/commit/da48bc4461b8a5ebfb9264c9b191a701d8e99009) | drm/amd/display: Use krealloc_array() in dal_vector_reserve() |
| 1e6f7f013 | [6590fe323ce2](https://github.com/gregkh/linux/commit/6590fe323ce2807f5d9454e7fccf3fab875d4352) | drm/amd/display: add missing CSC entries for BT.2020 for DCE IPs |
| 79b8e7a7e | [4db2bd2ed478](https://github.com/gregkh/linux/commit/4db2bd2ed4785dbadaeeab9f4e346b21ac5fb8eb) | thunderbolt: Limit XDomain response copy to actual frame size |
| 02aadf609 | [322e93448d90](https://github.com/gregkh/linux/commit/322e93448d908434ae5545660fcbe8f5a7a8e141) | thunderbolt: Clamp XDomain response data copy to allocation size |
| e136fd02c | [a5f8a90ac9f7](https://github.com/gregkh/linux/commit/a5f8a90ac9f77c678a9781c0a464b635e0d63e49) | sctp: stream: fully roll back denied add-stream state |
| 446792348 | [5a52c5701a67](https://github.com/gregkh/linux/commit/5a52c5701a67d5176eb1afbf1bdaf7d6dfeec597) | mmc: core: Fix host controller programming for fixed driver type |
| 00f6aa8b1 | [754d60ad1c91](https://github.com/gregkh/linux/commit/754d60ad1c91895be0bc7d771fbf9fb3c9448640) | memory: atmel-ebi: Allow deferred probing |
| 3eabc244d | [2e5c6f4fd400](https://github.com/gregkh/linux/commit/2e5c6f4fd4001562781e99bbfc7f1f0127187542) | ipc/shm: serialize orphan cleanup with shm_nattch updates |
| bdcf0cf17 | [fb402386af4c](https://github.com/gregkh/linux/commit/fb402386af4cdce108ff991a796386de55439735) | Input: atkbd - skip deactivate for HONOR BCC-N's internal keyboard |
| 230dedba1 | [ad0979fe053e](https://github.com/gregkh/linux/commit/ad0979fe053e9f2db82da82188256ef6eb41095a) | Input: atkbd - add DMI quirk for Lenovo Yoga Air 14 (83QK) |
| d163dd7f3 | [9c954499d43a](https://github.com/gregkh/linux/commit/9c954499d43aefac01c5dfb57a82b13d2dcf4b94) | fuse: reject fuse_notify() pagecache ops on directories |
| ce288b3fa | [29e7b925ae6d](https://github.com/gregkh/linux/commit/29e7b925ae6df64894e82ab6419994dc25580a8a) | IB/isert: Reject login PDUs shorter than ISER_HEADERS_LEN |
| ec6cf2fab | [c05fa14db43e](https://github.com/gregkh/linux/commit/c05fa14db43ebef3bd862ca9d073981c0358b3f0) | vsock/vmci: fix sk_ack_backlog leak on failed handshake |
| 26f4e38fa | [d59ed803715a](https://github.com/gregkh/linux/commit/d59ed803715a71fb9582e139d648ece8d66dc743) | ARM: 9474/1: io: avoid KASAN instrumentation of raw halfword I/O |
| c5ec2082d | [63838c323924](https://github.com/gregkh/linux/commit/63838c323924fe4a78b2323bd45aa1030f72ca60) | ARM: socfpga: Fix OF node refcount leak in SMP setup |
| 7a7515955 | [13e91fd07630](https://github.com/gregkh/linux/commit/13e91fd076306f5d0cdfa14f53d69e37274723c4) | RDMA/srp: bound SRP_RSP sense copy by the received length |
| 48e9ea6db | [49c3da65961f](https://github.com/gregkh/linux/commit/49c3da65961fe9857c831d47fa1989084e87514a) | drm/amd/display: Reject gpio_bitshift >= 32 in bios_parser_get_gpio_pin_info() |
| 9205789ce | [053a401b592b](https://github.com/gregkh/linux/commit/053a401b592be424fea9d57c789f66cd5d8cec11) | ALSA: timer: Fix UAF at snd_timer_user_params() |
| 342dea814 | [96d47e40bf9d](https://github.com/gregkh/linux/commit/96d47e40bf9db4a9efd5c8fb53287a508d165f14) | USB: serial: kl5kusb105: fix bulk-out buffer overflow |
| 138b53936 | [1938fb9fe38c](https://github.com/gregkh/linux/commit/1938fb9fe38c4f04a3f30bea44f8071c80a63be4) | USB: serial: option: add usb-id for Dell Wireless DW5826e-m |
| df9b8ef7b | [0fd2b00b2d3d](https://github.com/gregkh/linux/commit/0fd2b00b2d3d05e3eaa13342b3dfb0fa85c226ae) | USB: serial: io_ti: fix heap overflow in build_i2c_fw_hdr() |
| 3c69d95a9 | [183c1076eca4](https://github.com/gregkh/linux/commit/183c1076eca43bbb3e7bdf597456f91d81c73e74) | USB: serial: io_ti: fix heap overflow in get_manuf_info() |
| 16c7fd81a | [c32b26aaa2f9](https://github.com/gregkh/linux/commit/c32b26aaa2f9216520a38b3f4bfeec846eb3eb8a) | netfilter: nft_tunnel: fix use-after-free on object destroy |
| 4fef995fe | [5d563a5da871](https://github.com/gregkh/linux/commit/5d563a5da8717629ae72f9eadf1e0e340bd1658b) | drm/vc4: fix krealloc() memory leak |
| e860cdd55 | [772cecf198da](https://github.com/gregkh/linux/commit/772cecf198da732faebb5dcfc46d66a505be8495) | netfilter: nft_exthdr: fix register tracking for F_PRESENT flag |
| 3171e4bb0 | [f7f2fbb0e893](https://github.com/gregkh/linux/commit/f7f2fbb0e893a0238dc464f8d8c0f5609bec584f) | netfilter: x_tables: avoid leaking percpu counter pointers |
| 17b27b554 | [a5c0359f5cbc](https://github.com/gregkh/linux/commit/a5c0359f5cbc51a2e2b114d6041e0f3c73f903e9) | ip6_vti: fix incorrect tunnel matching in vti6_tnl_lookup() |
| 012cf3042 | [34080db3e70d](https://github.com/gregkh/linux/commit/34080db3e70ddf94c38512ad2331e3c3afca6cc1) | net/rds: fix NULL deref in rds_ib_send_cqe_handler() on masked atomic completion |
| 6b431f960 | [1ee90b77b727](https://github.com/gregkh/linux/commit/1ee90b77b727df903033db873c75caac5c27ec98) | net: guard timestamp cmsgs to real error queue skbs |
| 683d793bd | [d289d5307762](https://github.com/gregkh/linux/commit/d289d5307762d1838aaece22c6b6fcad9e8865f9) | ip6_vti: set netns_immutable on the fallback device. |
| 683d034c6 | [f8373d7090b7](https://github.com/gregkh/linux/commit/f8373d7090b745728de66308deeecc67e8d319ce) | sctp: fix uninit-value in __sctp_rcv_asconf_lookup() |
| 258d395b5 | [ee30dd2909d8](https://github.com/gregkh/linux/commit/ee30dd2909d8b98619f4341c70ec8dc8e155ab02) | net: openvswitch: fix possible kfree_skb of ERR_PTR |
| 59691d3cb | [9772589b57e4](https://github.com/gregkh/linux/commit/9772589b57e44aedc240211c5c3f7a684a034d3a) | netlabel: validate unlabeled address and mask attribute lengths |
| 471ef5f97 | [2b5ff4db5d7a](https://github.com/gregkh/linux/commit/2b5ff4db5d7aa5b981d966df02e687f79ad7b311) | ALSA: seq: dummy: fix UMP event stack overread |
| da5ad73b2 | [e374b22e9b07](https://github.com/gregkh/linux/commit/e374b22e9b07b72a25909621464ff74096151bfb) | sctp: purge outqueue on stale COOKIE-ECHO handling |
| c08fcc461 | [7561c7fbc694](https://github.com/gregkh/linux/commit/7561c7fbc694308da73300f036719e63e42bf0b4) | net/802/mrp: fix vector attribute parsing in mrp_pdu_parse_vecattr |
| 76f6cbec2 | [3a5f3f7aff18](https://github.com/gregkh/linux/commit/3a5f3f7aff18bcc36a57839cf50cf0cc8de707f3) | ieee802154: 6lowpan: only accept IPv6 packets in lowpan_xmit() |
| 07c217199 | [d3915a1f5a4b](https://github.com/gregkh/linux/commit/d3915a1f5a4bc0ac911032903c3c6ab8df9fcc7c) | ipv4: restrict IPOPT_SSRR and IPOPT_LSRR options |
| 99e669693 | [72b8deccff17](https://github.com/gregkh/linux/commit/72b8deccff17a7644e0367e1aaf1a36cfb014324) | Bluetooth: bnep: fix incorrect length parsing in bnep_rx_frame() extension handling |
| c9a3d9542 | [23882b828c3c](https://github.com/gregkh/linux/commit/23882b828c3c8c51d0c946446a396b10abb3b16b) | Bluetooth: RFCOMM: validate skb length in MCC handlers |
| 71cb7d37b | [de23fb62259a](https://github.com/gregkh/linux/commit/de23fb62259aa01d294f77238ae3b835eb674413) | Bluetooth: MGMT: validate advertising TLV before type checks |
| f306688b0 | [16e408e607a9](https://github.com/gregkh/linux/commit/16e408e607a94b646fb14a2a98422c6877ae4b3c) | net: garp: fix unsigned integer underflow in garp_pdu_parse_attr |
| b7cf53b6c | [73bf3cca7de6](https://github.com/gregkh/linux/commit/73bf3cca7de6a73f53b6a52dc3b1c82ae5667a4d) | pcnet32: stop holding device spin lock during napi_complete_done |
| 4eb4e954f | [2a58899d1100](https://github.com/gregkh/linux/commit/2a58899d11009bffc7b4b32a571858f381121837) | 6lowpan: fix off-by-one in multicast context address compression |
| 1857fd0e7 | [67ba971ae025](https://github.com/gregkh/linux/commit/67ba971ae02514d85818fe0c32549ab4bfa3bf49) | netfilter: bridge: make ebt_snat ARP rewrite writable |
| ca1e7e3c1 | [66eba0ffce3b](https://github.com/gregkh/linux/commit/66eba0ffce3b7e11449946b4cbbef8ea36112f56) | netfilter: conntrack_irc: fix possible out-of-bounds read |
| 01cf18a4f | [c6c5327dd18b](https://github.com/gregkh/linux/commit/c6c5327dd18bec1e1bbf139b2cf5ae53608a9d30) | netfilter: xt_NFQUEUE: prefer raw_smp_processor_id |
| 01bcf45d5 | [387a926ee166](https://github.com/gregkh/linux/commit/387a926ee166814611acecb960207fe2f3c4fd3e) | tee: optee: prevent use-after-free when the client exits before the supplicant |
| b4127925f | [617eb7c0961a](https://github.com/gregkh/linux/commit/617eb7c0961a8dfcfc811844a6396e406b2923ea) | i2c: dev: prevent integer overflow in I2C_TIMEOUT ioctl |
| 6952575ca | [df12be096302](https://github.com/gregkh/linux/commit/df12be096302d2c947388acc25764456c7f18cc1) | rose: release netdev ref and destroy orphaned incoming sockets |
| f95fbde0d | [d4f4cf9f09a3](https://github.com/gregkh/linux/commit/d4f4cf9f09a3f5fafa8f09110a7c1b5d10f2f261) | rose: disconnect orphaned STATE_2 sockets when device is gone |
| 0f7d78d1c | [f71a8a1edc14](https://github.com/gregkh/linux/commit/f71a8a1edc14dba746edde38adddd654ba202b4d) | rose: fix notifier unregistered too early in rose_exit() |
| 3200109f1 | [d270a7a5793a](https://github.com/gregkh/linux/commit/d270a7a5793af84555c40dd1eb80f1d497fdf53c) | rose: hold loopback neighbour reference across timer callback |
| c84e375dc | [ff91adc54db2](https://github.com/gregkh/linux/commit/ff91adc54db2b62c7cdf063ff761eceb5adf2215) | rose: fix dev_put() leak in rose_loopback_timer() |
| a03a7c6a4 | [b08472db93b1](https://github.com/gregkh/linux/commit/b08472db93b1ccff84a7adec5779d47f0e9d3a30) | agp/amd64: Fix broken error propagation in agp_amd64_probe() |
| 14cc3f60d | [6036b5067a81](https://github.com/gregkh/linux/commit/6036b5067a8199ba7a2dc7b377d4b9dd276d5f9e) | i2c: stub: Reject I2C block transfers with invalid length |
| 9b94a3281 | [375e4e33c18d](https://github.com/gregkh/linux/commit/375e4e33c18dfa05c5dfd5f3dfffeb29343dd4c7) | bpf: Fix NULL pointer dereference in bpf_sk_storage_clone and diag paths |
| 36858cc10 | [f6b079629bec](https://github.com/gregkh/linux/commit/f6b079629becfa977f9c51fe53ad2e6dcc55ef44) | RDMA/bnxt_re: zero shared page before exposing to userspace |

### 7.1.1 to 7.1.13

Everything from these thirteen releases that applies cleanly to 4.19. Applied in release order.

| Local | Upstream | Subject |
|---|---|---|
| 5154893e1 | [d189f224308c](https://github.com/gregkh/linux/commit/d189f224308c8ac3feeea8e442c99922bd18f1b2) | NFS: Prevent resource leak in nfs_alloc_server() |
| ce23a744e | [d894c48a57d7](https://github.com/gregkh/linux/commit/d894c48a57d78206e4df9c90d4acfaf39394806a) | fbdev: modedb: Fix misaligned fields in the 1920x1080-60 mode |
| 50b535395 | [9f3f3bdc6d9d](https://github.com/gregkh/linux/commit/9f3f3bdc6d9dac1a5a8262ee7ad0f2ff1527a7e7) | MIPS: smp: report dying CPU to RCU in stop_this_cpu() |
| 7257c0f97 | [9bd541e09dff](https://github.com/gregkh/linux/commit/9bd541e09dffff27e5bec0f9f45b0228173a5375) | ocfs2: reject oversized group bitmap descriptors |
| 1364f0660 | [54f3c5643ec5](https://github.com/gregkh/linux/commit/54f3c5643ec523a04b6ec0e7c19eb10f5ebebdd3) | fpga: region: fix use-after-free in child_regions_with_firmware() |
| 7bb9373af | [f1edbed787ba](https://github.com/gregkh/linux/commit/f1edbed787ba67988ed34e0132ca128b052b6ce8) | KVM: Replace guest-triggerable BUG_ON() in ioeventfd datamatch with get_unaligned() |
| 7e2c4d336 | [4c21b5927d43](https://github.com/gregkh/linux/commit/4c21b5927d4364bfe7365f2700da5fea0ed0d004) | bpf: use kvfree() for replaced sysctl write buffer |
| 37baf3b32 | [c4810ada31e8](https://github.com/gregkh/linux/commit/c4810ada31e80cbe4011467c4f3b1e93f94134f3) | f2fs: validate ACL entry sizes in f2fs_acl_from_disk() |
| 87c0d42cf | [fd38b75c4b43](https://github.com/gregkh/linux/commit/fd38b75c4b43295b10d69772a46d1c74dbd6fc81) | kernel/fork: clear PF_BLOCK_TS in copy_process() |
| 8dd2bbb03 | [84a04eb5b210](https://github.com/gregkh/linux/commit/84a04eb5b210643bd67aab81ff805d32f62aa865) | mac802154: llsec: add skb_cow_data() before in-place crypto |
| 2ea6fa9d9 | [20d7658b7416](https://github.com/gregkh/linux/commit/20d7658b74169f86d4ac01b9185b3eadddf71f28) | batman-adv: dat: prevent false sharing between VLANs |
| 40c70e9d0 | [15ccbf685222](https://github.com/gregkh/linux/commit/15ccbf685222274f5add1387af58c2a41a95f81e) | batman-adv: tp_meter: add only finished tp_vars to lists |
| 03ba4ab93 | [2b0d08f08ed3](https://github.com/gregkh/linux/commit/2b0d08f08ed3b2174f05c43089ec65f3543a025b) | batman-adv: tp_meter: fix fast recovery precondition |
| 8776f6c16 | [33ccd52f3cc9](https://github.com/gregkh/linux/commit/33ccd52f3cc9ed46ce395199f89aa3234dc83314) | batman-adv: tp_meter: avoid divide-by-zero for dec_cwnd |
| 3baa06376 | [765947b81fb5](https://github.com/gregkh/linux/commit/765947b81fb54b6ebb0bc1cfe55c0fa399e002b8) | batman-adv: tp_meter: avoid window underflow |
| 958aea9c2 | [b2b68b32a715](https://github.com/gregkh/linux/commit/b2b68b32a715e0328662801576974aa37b942b00) | batman-adv: tp_meter: initialize dup_acks explicitly |
| bf94f8c23 | [5aa8651527ea](https://github.com/gregkh/linux/commit/5aa8651527ea0b610e7a09fb3b8204c1398b9525) | batman-adv: tp_meter: keep unacked list in ascending ordered |
| 57f3c73f2 | [d38eaf611839](https://github.com/gregkh/linux/commit/d38eaf611839b85ade3dd3db309dbc8aaaaf0095) | Bluetooth: 6lowpan: Fix using chan->conn as indication to no remote netdev |
| 26d35feaa | [b5befa80fdbe](https://github.com/gregkh/linux/commit/b5befa80fdbe287a98480effed9564712924add5) | fuse: re-lock request before returning from fuse_ref_folio() |
| 1ade99e25 | [9fa4f7a53406](https://github.com/gregkh/linux/commit/9fa4f7a53406430ee9982f2f636a15b338185122) | fuse: fix device node leak in cuse_process_init_reply() |
| 1d56601d3 | [fe938ee497d5](https://github.com/gregkh/linux/commit/fe938ee497d58c644f6910cfe6ae155f6fb3e523) | Input: maplecontrol - set driver data before registering input device |
| 5abf27633 | [536394ec8141](https://github.com/gregkh/linux/commit/536394ec81419b67d9f4f0028812c4372397be1b) | Input: maple_keyb - set driver data before registering input device |
| 4e84e0bc4 | [adea84ee6cde](https://github.com/gregkh/linux/commit/adea84ee6cdea611146c4251d3c1616f5a09feca) | Input: mms114 - fix multi-touch slot corruption |
| d46ff3b02 | [ee89db004238](https://github.com/gregkh/linux/commit/ee89db004238bd0b034f2a6176e175561658750b) | Input: maplemouse - fix NULL pointer dereference in open() |
| 6ebc11101 | [478cdd736f2c](https://github.com/gregkh/linux/commit/478cdd736f2ce3114f90e775d7358136d3977b94) | Input: touchwin - reset the packet index on every complete packet |
| 436600cf3 | [d577e46785d4](https://github.com/gregkh/linux/commit/d577e46785d45484b2ab7e7309c49b18764bf56c) | Input: synaptics-rmi4 - bound the F30 keymap to the GPIO/LED count |
| d5082af13 | [6251f7d3472c](https://github.com/gregkh/linux/commit/6251f7d3472c0409e30f8d6a24f10d33d12e3f9a) | Input: synaptics-rmi4 - unregister function handlers on physical driver registration failure |
| 02d053abe | [5140f099ecd8](https://github.com/gregkh/linux/commit/5140f099ecd8a2f2808b7f7b720ee1bad8468974) | NFSv4: include MAY_WRITE in open permission mask for O_TRUNC |
| 368ced1a5 | [0a6070839b1e](https://github.com/gregkh/linux/commit/0a6070839b1ef276d5b05bedfb787743e140fb17) | tracing: Prevent out-of-bounds read in glob matching |
| 09717dccc | [a8a1f93080ef](https://github.com/gregkh/linux/commit/a8a1f93080efc83a9ff8452954429ae379e9e614) | crypto: drbg - Fix the fips_enabled priority boost |
| 18e300a1d | [6f49f00c981b](https://github.com/gregkh/linux/commit/6f49f00c981bbb9ef602966f19bfdbef46b681d2) | crypto: drbg - Fix drbg_max_addtl() on 64-bit kernels |
| 716df16a0 | [39a31ad9e2a5](https://github.com/gregkh/linux/commit/39a31ad9e2a5ed7e9c9c6f711dca96c8c8f5f26b) | crypto: drbg - Fix returning success on failure in CTR_DRBG |
| cc9e5df7c | [ed459fe31937](https://github.com/gregkh/linux/commit/ed459fe319376e876de433d12b6c6772e612ca36) | crypto: pcrypt - restore callback for non-parallel fallback |
| fdb25eaf0 | [5fa1d6a5ec23](https://github.com/gregkh/linux/commit/5fa1d6a5ec2356d2107dead614437c66fa7138b1) | isofs: bound Rock Ridge symlink components to the SL record |
| 8f2f26e49 | [2dc0bfd2fe35](https://github.com/gregkh/linux/commit/2dc0bfd2fe355fb930de63c2f2eb8ced8570c579) | partitions: aix: bound the pp_count scan to the ppe array |
| f2215a8ec | [457e32348d60](https://github.com/gregkh/linux/commit/457e32348d606a77f9b20e25e989734189834c07) | dm-ioctl: report an error if a device has no table |
| ed458343e | [3ec997bd5508](https://github.com/gregkh/linux/commit/3ec997bd5508e9b25210b5bbec89031629cdb093) | udf: validate sparing table length as an entry count, not a byte count |
| c3f7a3b63 | [d8202786b3d7](https://github.com/gregkh/linux/commit/d8202786b3d75125c84ebc4de6d946f92fde0ee8) | udf: validate VAT header length against the VAT inode size |
| b1317297b | [c5371e0b91b2](https://github.com/gregkh/linux/commit/c5371e0b91b24159a3ebaa61e70b0980bcf03c0a) | usbip: vudc: fix NULL deref in vep_dequeue() |
| 6407e604f | [195e667c8719](https://github.com/gregkh/linux/commit/195e667c8719480c320cd48ac0fbf1cb81d6ffe0) | usbip: tools: support SuperSpeedPlus devices |
| 58a1c2b3b | [5fc3f333c001](https://github.com/gregkh/linux/commit/5fc3f333c001f1e308bbcdeecdec0d054d24338b) | USB: usb-storage: ene_ub6250: restore media-ready check |
| 940407988 | [5c1ea24b53bf](https://github.com/gregkh/linux/commit/5c1ea24b53bf3bfb859f0a05573997487975da23) | USB: serial: digi_acceleport: fix hard lockup on disconnect |
| 31cdc5904 | [83a3dfc01894](https://github.com/gregkh/linux/commit/83a3dfc018943b05b6daf3a6f891833e1aabfa1f) | USB: serial: digi_acceleport: fix broken rx after throttle |
| da8dcfac0 | [b33ab1dd80f5](https://github.com/gregkh/linux/commit/b33ab1dd80f5c1742f49eb6ec7b337c5ffcf3d32) | USB: serial: option: add Telit Cinterion FE990D50 compositions |
| 1d58f6ef5 | [0bddda5a1166](https://github.com/gregkh/linux/commit/0bddda5a11665c210339de76d27ebbd1a2e0b43c) | usb: mtu3: unmap request DMA on queue failure |
| 143f5bac0 | [2c00e09e3f9f](https://github.com/gregkh/linux/commit/2c00e09e3f9f06f8434f5ea2ee6179ce46692ee6) | USB: storage: include US_FL_NO_SAME in quirks mask |
| a4d026b49 | [4e8ba83ac4d3](https://github.com/gregkh/linux/commit/4e8ba83ac4d311992e6a4c21de5dd705010df06e) | usb: sl811-hcd: disable controller wakeup on remove |
| f619acdc8 | [fc591787785b](https://github.com/gregkh/linux/commit/fc591787785b9709a0bb65a7df3ba2537d611c47) | USB: quirks: add NO_LPM for the Samsung T5 EVO Portable SSD |
| 7e50ce256 | [bc0e4f16c44e](https://github.com/gregkh/linux/commit/bc0e4f16c44e50daa0b1ea729934baa3b4815dee) | USB: iowarrior: fix use-after-free on disconnect |
| 2e3f8ab80 | [f8f680609c2b](https://github.com/gregkh/linux/commit/f8f680609c2b3ab795ffcd6f21585b6dfc46d395) | usb: gadget: composite: fix dead empty check in the USB_DT_OTG handler |
| 8e118e12d | [bd728c3d9b1c](https://github.com/gregkh/linux/commit/bd728c3d9b1cc0bb0fda6a7055c5c8b55d7477b2) | USB: core: add USB_QUIRK_NO_LPM for VIA Labs USB 2.0 hub |
| 380a47f81 | [6eba58568f6c](https://github.com/gregkh/linux/commit/6eba58568f6cc3ff8515a00b05e258d8cfb72b72) | usb: cdc_acm: Add quirk for Uniden BC125AT scanner |
| 4817f7648 | [47b6bcef6e67](https://github.com/gregkh/linux/commit/47b6bcef6e679593d2e86e04ee72c46a4e2f7139) | net: usb: kalmia: bound RX frame length in kalmia_rx_fixup() |
| 8a1cb91cc | [0e7a690fe435](https://github.com/gregkh/linux/commit/0e7a690fe435f8d5ea3feb7c1d8d73ba7e8b8aa9) | nilfs2: reject CLEAN_SEGMENTS ioctl with out-of-range segment numbers |
| 5181b08cf | [6b3014ec0e9a](https://github.com/gregkh/linux/commit/6b3014ec0e9a390ca563030b2d7689921f0daef5) | HID: wacom: fix slab-out-of-bounds write in wacom_wac_queue_insert |
| 2f856d7d5 | [ec2612b8ad9e](https://github.com/gregkh/linux/commit/ec2612b8ad9e642596db011dd8b6568ef1edeaa1) | HID: wacom: stop hardware after post-start probe failures |
| 8b614f457 | [f24df84cbe05](https://github.com/gregkh/linux/commit/f24df84cbe05e4471c04ac4b921fc0340bbc7752) | time/jiffies: Register jiffies clocksource before usage |
| 1452b93de | [87bd2ad568e1](https://github.com/gregkh/linux/commit/87bd2ad568e15b90d5f7d4bcd70342d05dad649c) | posix-cpu-timers: Fix pid refcount leak in do_cpu_nanosleep() error path |
| 308375d7e | [266d3dd8b757](https://github.com/gregkh/linux/commit/266d3dd8b757b48a576e90f018b51f7b7563cc32) | cpufreq: pcc: fix use-after-free and double free in _OSC evaluation |
| 2516c4836 | [a9029dd55696](https://github.com/gregkh/linux/commit/a9029dd55696c651ee46912afa2a166fa456bb3e) | cpufreq: Fix hotplug-suspend race during reboot |
| 44650651a | [6de2aeffabaa](https://github.com/gregkh/linux/commit/6de2aeffabaafaeda819e60ec8d04f199711e11a) | libfs: set SB_I_NOEXEC and SB_I_NODEV by default in init_pseudo() |
| f97714af8 | [687617555ced](https://github.com/gregkh/linux/commit/687617555cedfb74c9e3cb85d759b908dcb17856) | Bluetooth: L2CAP: validate option length before reading conf opt value |
| 0aee2a786 | [084d23f81832](https://github.com/gregkh/linux/commit/084d23f818321390509e9738a0b08bbf46df6425) | netfilter: ebtables: module names must be null-terminated |
| 3d5f9e034 | [a7f57320bbbc](https://github.com/gregkh/linux/commit/a7f57320bbbc67e347bf5fff4b4a9bab980d5956) | netfilter: ctnetlink: use nf_ct_exp_net() in expectation dump |
| 3eae96c19 | [7993211bde16](https://github.com/gregkh/linux/commit/7993211bde166471dffac074dc965489f86531f8) | ipv4: igmp: remove multicast group from hash table on device destruction |
| 8916f8592 | [d129c3177d7b](https://github.com/gregkh/linux/commit/d129c3177d7b1138fd5066fcc63a698b3ba415b0) | net: af_key: initialize alg_key_len for IPComp states |
| e9683c4ea | [1720db928e5a](https://github.com/gregkh/linux/commit/1720db928e5a58ca7d75ac1d514c3b73fd7061a7) | 6lowpan: fix NHC entry use-after-free on error path |
| cc05637f9 | [abf76d3239de](https://github.com/gregkh/linux/commit/abf76d3239dee97b66e7241ad04811f1ce562e28) | USB: chaoskey: Fix slab-use-after-free in chaoskey_release() |
| e1ad88d58 | [e3046eeada29](https://github.com/gregkh/linux/commit/e3046eeada299f917a8ad883af4434bfb86556b1) | hwrng: virtio: clamp device-reported used.len at copy_data() |
| 4940e2303 | [7cd9103283b2](https://github.com/gregkh/linux/commit/7cd9103283b26b917360ec99d7d2f2d761bcf1ab) | netfilter: ipset: fix race between dump and ip_set_list resize |
| bf318fda6 | [42c37c4b75d3](https://github.com/gregkh/linux/commit/42c37c4b75d38b51d84f31a8e29427f5e06a7c2a) | usb: xhci: Fix sleep in atomic context in xhci_free_streams() |
| 7582c444b | [114a116aaa5f](https://github.com/gregkh/linux/commit/114a116aaa5f0295376cdf12da743c5bce3b20ce) | binder: fix UAF in binder_thread_release() |
| 1267c454d | [a440c17869ec](https://github.com/gregkh/linux/commit/a440c17869ecd71da0f295b62868fc742d09a8ba) | ALSA: usb-audio: Update US-16x08 EQ/comp shadow state after successful writes |
| 6d9f3f4c1 | [0f25cf1f02e3](https://github.com/gregkh/linux/commit/0f25cf1f02e3dba626791d949c759a48c0a44996) | ALSA: usb-audio: Propagate errors in scarlett_ctl_enum_put() |
| 966c30e10 | [7693c0cc415f](https://github.com/gregkh/linux/commit/7693c0cc415f3a16a7a3355f245474a5e661be4e) | ALSA: usb-audio: avoid kobject path lookup in DualSense match |
| 8bfd9cc3a | [29b9667982e4](https://github.com/gregkh/linux/commit/29b9667982e4df2ed7744f86b1144f8bb58eb698) | ALSA: firewire: isight: bound the sample count to the packet payload |
| b5a8d326c | [1edd1f02dddd](https://github.com/gregkh/linux/commit/1edd1f02dddd20aeb6066ded41017615766ea42f) | ALSA: es1938: check snd_ctl_new1() return value |
| 656ec1b79 | [f7f3f9fd81e7](https://github.com/gregkh/linux/commit/f7f3f9fd81e7adbaa12c2e62ee07f0e094a543fd) | ALSA: caiaq: fix out-of-bounds read in the Traktor Kontrol S4 input parser |
| 7851cad33 | [e94944d7364d](https://github.com/gregkh/linux/commit/e94944d7364d3ddb273539492f9bd9c9a622549a) | iio: magnetometer: ak8975: Add missed pm_runtime_put_autosuspend() call |
| 67db58737 | [c123ca6ee26a](https://github.com/gregkh/linux/commit/c123ca6ee26ad98f70a866ff428b08145c5a24fe) | iio: light: opt3001: fix missing state reset on timeout |
| 285a5313c | [088fcb9b567f](https://github.com/gregkh/linux/commit/088fcb9b567f8723074ad9eb1bf5cb46f8a0096b) | iio: gyro: bmg160: wait full startup time after mode change at probe |
| 708cd82c8 | [8320c77e6738](https://github.com/gregkh/linux/commit/8320c77e67382d5d55d77043a5f60a867d408a2b) | iio: gyro: bmg160: bail out when bandwidth/filter is not in table |
| d77ceaeed | [6325d6e22043](https://github.com/gregkh/linux/commit/6325d6e2204327965b849c0a16efb6ac9202e5a8) | iio: buffer: hw-consumer: free scan_mask on buffer release |
| 83507997a | [ce0e1cae2609](https://github.com/gregkh/linux/commit/ce0e1cae26096fe959a0da5563a6d6d5a801d5fb) | iio: accel: bmc150: clamp the device-reported FIFO frame count |
| 26fbb481c | [95f90eea0708](https://github.com/gregkh/linux/commit/95f90eea070837f7c72207d5520f805bdefc3bc5) | usb: gadget: function: rndis: add length check to response query |
| 8f997f932 | [027e128abb82](https://github.com/gregkh/linux/commit/027e128abb82788189d6d45b68e3e8e7329b67be) | ACPI: NFIT: core: Fix possible NULL pointer dereference |
| 0b0dfcadd | [05c5075c3115](https://github.com/gregkh/linux/commit/05c5075c3115010f97434c53d353d9a0d4b0e64e) | usb: atm: ueagle-atm: use dev_dbg() for 'device found' message |
| d3bad54ba | [9707a015fe8f](https://github.com/gregkh/linux/commit/9707a015fe8f3ba8ec7c270f3b2b8efb38823d6b) | Bluetooth: 6lowpan: fix cyclic locking warning on netdev unregister |
| b8c49b7bb | [17a8ce84964f](https://github.com/gregkh/linux/commit/17a8ce84964f243c8f89dc7353ac7e8d3137bc74) | mtd: rawnand: lpc32xx_slc: fail DMA transfer on completion timeout |
| c49b3ed52 | [f9a13e05a327](https://github.com/gregkh/linux/commit/f9a13e05a327080c3a1c8165adf9e678fb68fef2) | mtd: rawnand: fsl_ifc: return errors for failed page reads |
| 532b6cd95 | [ee5fb641c4cc](https://github.com/gregkh/linux/commit/ee5fb641c4ccac8406c668d3e947eb20ce44f233) | mmc: vub300: defer reset until cmd_mutex is unlocked |
| fc57d6cf6 | [d322e40f4edf](https://github.com/gregkh/linux/commit/d322e40f4edf92bf0ca329e5aa4ae1c0316feb38) | mtd: mchp23k256: use SPI match data for chip caps |
| 29cc65857 | [d78a407bad6f](https://github.com/gregkh/linux/commit/d78a407bad6f500884a8606aea1a5a9207be4030) | wifi: mwifiex: fix permanently busy scans after multiple roam iterations |
| 03c132041 | [47b87f469a35](https://github.com/gregkh/linux/commit/47b87f469a35b5ffc81c16eee6b13a9b6c8d55c6) | powerpc/spufs: fix out-of-bounds access in spufs_mem_mmap_access() |
| 512ad3d2d | [1a8c89f8c112](https://github.com/gregkh/linux/commit/1a8c89f8c112c75e84ff9a140f969e372aed0c9a) | reset: sunxi: fix memory region leak on ioremap failure |
| 25f51dc69 | [718178f524b9](https://github.com/gregkh/linux/commit/718178f524b98bc920d74bc771aed823c8b81425) | memstick: ms_block: reject a card that reports too many blocks |
| a97d55a58 | [2c72eb628634](https://github.com/gregkh/linux/commit/2c72eb6286347d05a885412fb076993bd5286b53) | llc: fix SAP refcount leak when creating incoming sockets |
| b6f4101f3 | [609c5b04a28d](https://github.com/gregkh/linux/commit/609c5b04a28dc1b0f3af6a7bc93055135b2d2059) | Bluetooth: btrtl: validate firmware patch bounds |
| fc242a032 | [50dce2e2f84b](https://github.com/gregkh/linux/commit/50dce2e2f84b56d8b4b406d97a1543709e8a87f5) | regulator: ltc3676: Fix incorrect IRQSTAT bit offsets |
| c7437882a | [536fb3d739d7](https://github.com/gregkh/linux/commit/536fb3d739d75a03cb318c0c6fe799425cfea501) | wifi: rt2x00: avoid full teardown before work setup in probe |
| 0d52cdb81 | [b983c5642638](https://github.com/gregkh/linux/commit/b983c56426383e4a06fa5970c4e33cee879b1482) | cgroup/cpuset: rebind mm mempolicy to effective_mems, not mems_allowed |
| 7d08b9c06 | [bd910a7660d2](https://github.com/gregkh/linux/commit/bd910a7660d280595ef94cb6d193951d855d330f) | drbd: reject data replies with an out-of-range payload size |
| 452c2cae8 | [793bf193b18e](https://github.com/gregkh/linux/commit/793bf193b18e9bff6c4280268bbffd16a5b533e5) | ata: libata-core: Allow capacity transition to zero for locked drives |
| 7109d37d8 | [660667cd4066](https://github.com/gregkh/linux/commit/660667cd406648bbaffbd5c0d897c2263a852f11) | llc: fix SAP refcount leak in llc_ui_autobind() |
| c3f68be4d | [539dfcf69105](https://github.com/gregkh/linux/commit/539dfcf69105d8d3d4d677b71de6e5ede2e6dfa0) | mac802154: remove interfaces with RCU list deletion |
| 62c232720 | [2995ccec260c](https://github.com/gregkh/linux/commit/2995ccec260caa9e85b3301a4aba1e66ed80ad74) | s390/monwriter: Reject buffer reuse with different data length |
| e465f8a76 | [e2735b39f044](https://github.com/gregkh/linux/commit/e2735b39f044bad7bf2017aef248935525bc0b97) | hwmon: (asus_atk0110) Check package count before accessing element |
| 9cfec66e6 | [fcaf242e7fc4](https://github.com/gregkh/linux/commit/fcaf242e7fc406e78f444a35441e3b58f5e28781) | ata: pata_pxa: Fix DMA channel leak on probe error |
| 4cb1b9eb3 | [18227a6bc98b](https://github.com/gregkh/linux/commit/18227a6bc98bd0ba96ed3ce9d5b28776a5a28dfc) | orangefs: keep the readdir entry size 64-bit in fill_from_part() |
| baea29478 | [943a749bdffd](https://github.com/gregkh/linux/commit/943a749bdffdd2132fab9240db890e07d93e1fcf) | hwmon: (max1619) add missing 'select REGMAP' to Kconfig |
| ea3786758 | [d288efa2b94a](https://github.com/gregkh/linux/commit/d288efa2b94abc2e45a061fceb156b4f4e5b37be) | fsl/fman: Free init resources on KeyGen failure in fman_init() |
| 14aa5d6d7 | [77b983757280](https://github.com/gregkh/linux/commit/77b983757280c69b0290811669ff1d31022e5f1d) | hwmon: (w83793) remove vrm sysfs file on probe failure |
| fbb2bd233 | [278296b69fae](https://github.com/gregkh/linux/commit/278296b69fae5dd951599692cd481bae4995215c) | netfilter: nfnetlink_cthelper: cap to maximum number of expectation per master on updates |
| 51b0b6e8f | [bf5355cfdede](https://github.com/gregkh/linux/commit/bf5355cfdede3e30b30e63a5a74f6bdaafb26082) | netfilter: nfnetlink_cthelper: cap to maximum number of expectation per master |
| 42f31a003 | [6d7f7bcf225b](https://github.com/gregkh/linux/commit/6d7f7bcf225b2d566176bf6229dbd1252940cb3c) | ieee802154: ca8210: fix pointer truncation in kfifo on 64-bit |
| 64415c5e4 | [e09390e439bd](https://github.com/gregkh/linux/commit/e09390e439bd7cca30dd10893b1f64802961667a) | ieee802154: ca8210: fix cas_ctl leak on spi_async failure |
| cd7489981 | [9c1e0b6d4947](https://github.com/gregkh/linux/commit/9c1e0b6d49471a712511d23fc9d06901561135e8) | ieee802154: admin-gate legacy LLSEC dump operations |
| 09f5cfd8d | [e2ac3b242c37](https://github.com/gregkh/linux/commit/e2ac3b242c37dff323a964962e43854f4b1a2b79) | net: ip6_vti: require CAP_NET_ADMIN in the device netns for changelink |
| 6d75f5c9d | [27ccb68e7ccc](https://github.com/gregkh/linux/commit/27ccb68e7cccead5d8c611665a45d23032d468b3) | net: sit: require CAP_NET_ADMIN in the device netns for changelink |
| 9bfe74eac | [db4a79713ed8](https://github.com/gregkh/linux/commit/db4a79713ed8e252d5e4edf6eaaa80948b6855a2) | gpios: palmas: add .get_direction() op |
| fbf685911 | [673db10729fb](https://github.com/gregkh/linux/commit/673db10729fb121ea1b16fe57791a0cb9eac1eb5) | cpu: hotplug: Preserve per instance callback errors |
| 5b700354e | [ca459e237bc4](https://github.com/gregkh/linux/commit/ca459e237bc49567649c56bc72e4c602fb92fd67) | Input: ims-pcu - fix type confusion in CDC union descriptor parsing |
| 25383f462 | [d4579af29e67](https://github.com/gregkh/linux/commit/d4579af29e67ca8722db0a1194227f8015c8981d) | Input: ims-pcu - fix potential infinite loop in CDC union descriptor parsing |
| 3fe31223f | [403b0a6970b1](https://github.com/gregkh/linux/commit/403b0a6970b1084bb27907c0f8225801fdd0fe1d) | Input: ims-pcu - fix out-of-bounds read in ims_pcu_irq() debug logging |
| 10cc937d6 | [48c9d92fd4ee](https://github.com/gregkh/linux/commit/48c9d92fd4ee3a8f5d2cb46c802a0eff8e67c79c) | Input: ims-pcu - add response length checks |
| cc5e73242 | [baf569758065](https://github.com/gregkh/linux/commit/baf56975806534268e24acf9a8abb1c447ce11e9) | Input: ims-pcu - validate control endpoint type |
| 2ddd22c52 | [441c510a649c](https://github.com/gregkh/linux/commit/441c510a649c8ddce38aa0311334ed8bb546b36c) | Input: ims-pcu - release data interface on disconnect |
| a2bf20c80 | [66aefc277ebb](https://github.com/gregkh/linux/commit/66aefc277ebb796ec285d550305535dc3fc0179f) | scsi: xen: scsiback: Free the command tag on the TMR submit-failure path |
| 8de7e2e67 | [1d3a742afeb7](https://github.com/gregkh/linux/commit/1d3a742afeb761eaead774691bde1ced699e9a5d) | scsi: sg: Report request-table problems when any status is set |
| 37da7ea38 | [88dd117c92a1](https://github.com/gregkh/linux/commit/88dd117c92a142253fb7a17e791773902b3babc6) | dm-verity: increase sprintf buffer size |
| 825597090 | [386df1a57b63](https://github.com/gregkh/linux/commit/386df1a57b631c456d14f857cb0c0c2e11c16bef) | dm-stats: fix dm_jiffies_to_msec64 |
| da2c01607 | [5bcd4d3058eb](https://github.com/gregkh/linux/commit/5bcd4d3058ebaf46ad2e163829d87dd4870c7a45) | dm thin metadata: fix metadata snapshot consistency on commit failure |
| 4f6f51d05 | [4b22d0801fad](https://github.com/gregkh/linux/commit/4b22d0801fadfcae2e106e6ba32e49439c7c7ebf) | dm thin metadata: fix superblock refcount leak on snapshot shadow failure |
| c9e672f9e | [1cd23ca80784](https://github.com/gregkh/linux/commit/1cd23ca80784223fa2204e16203f754da4e821f8) | sctp: validate STALE_COOKIE cause length before reading staleness |
| 6d584380f | [1a58f6115bfb](https://github.com/gregkh/linux/commit/1a58f6115bfb34eabcc7de8a3a9745b219179781) | tpm: fix event_size output in tpm1_binary_bios_measurements_show |
| 460c8ddb0 | [095515d89b19](https://github.com/gregkh/linux/commit/095515d89b19b6cc19dfcdc846f97403ed1ebce3) | xfrm: xfrm_interface: require CAP_NET_ADMIN in the device netns for changelink |
| 65102f7b7 | [45ca1afe2fd1](https://github.com/gregkh/linux/commit/45ca1afe2fd14c04e37227e79d3f8455831d8408) | xen/gntdev: fix error handling in ioctl |
| b4f8019b3 | [deb35336b5bf](https://github.com/gregkh/linux/commit/deb35336b5bfed5db9231b5348bc1514db930797) | i2c: mediatek: fix WRRD for SoCs without auto_restart option |
| 8dce5d5ec | [ed576f2f4eef](https://github.com/gregkh/linux/commit/ed576f2f4eef8cbe2c110da503825a8dc4717030) | hwmon: (max6697) add missing 'select REGMAP_I2C' to Kconfig |
| 5eb96e1b2 | [a291c77c034b](https://github.com/gregkh/linux/commit/a291c77c034b7a81849ce9b71cc9ecda9e587d89) | ocfs2: add journal NULL check in ocfs2_checkpoint_inode() |
| 6b2a77b7f | [452a8467be81](https://github.com/gregkh/linux/commit/452a8467be8143747292218212671deeb186d2ae) | ocfs2: fix UBSAN array-index-out-of-bounds in ocfs2_sum_rightmost_rec |
| 20448e036 | [22920541c35a](https://github.com/gregkh/linux/commit/22920541c35a9f23f219038ba5874c843a7c4419) | ocfs2: avoid moving extents to occupied clusters |
| 32d979763 | [93c8c6ea90be](https://github.com/gregkh/linux/commit/93c8c6ea90be9e9df8fe14048ad4e3caad0770a6) | ocfs2: use kzalloc for quota recovery bitmap allocation |
| d944fe8a5 | [57db1307afb1](https://github.com/gregkh/linux/commit/57db1307afb1f83d45f5ff53b93f8d040100d13e) | scsi: smartpqi: Use shost_to_hba() in pqi_scan_finished() |
| 1ddf3dc93 | [574aa0b47994](https://github.com/gregkh/linux/commit/574aa0b4799470ac814479f1138d19efe6262255) | 9p: skip nlink update in cacheless mode to fix WARN_ON |
| 345317312 | [36f1648644d7](https://github.com/gregkh/linux/commit/36f1648644d769c496a8e47e53603e863e358d73) | mtd: slram: remove failed entries from the device list |
| 317ca2431 | [ec4f061f2219](https://github.com/gregkh/linux/commit/ec4f061f2219e0f0c6465d56d0380bf749235a53) | ntfs: detect mapping-pairs LCN accumulator overflow |
| ee23153dd | [b82930a4c5db](https://github.com/gregkh/linux/commit/b82930a4c5dbc5c4df39c0f93d968c239f2c6885) | MIPS: ip22-gio: fix device reference leak in probe |
| c87863f08 | [c62cdd3e919b](https://github.com/gregkh/linux/commit/c62cdd3e919bdf84c37ec46810f87cdb1736e822) | MIPS: ip22-gio: fix kfree() of static object |
| 89e1958be | [7de9a1b45f5a](https://github.com/gregkh/linux/commit/7de9a1b45f5a95b58145653c525c8fb80292d9ab) | MIPS: ip22-gio: fix gio device memory leak |
| dbe78711d | [1a6b6442a982](https://github.com/gregkh/linux/commit/1a6b6442a982d0ca5fb6a1a39b6f6dfd760eda57) | nvdimm/btt: Free arenas on btt_init() error paths |
| 971a9955f | [3001ed2b4e06](https://github.com/gregkh/linux/commit/3001ed2b4e06da2276c42ace6551617065a5b1f9) | mfd: tps6586x: Fix OF node refcount |
| cc1594307 | [7a581d9aaba8](https://github.com/gregkh/linux/commit/7a581d9aaba8c82bd6177fa36b2588eea77f6e2b) | batman-adv: tt: prevent TVLV OOB check overflow |
| 23f5f14b6 | [353d2c1d5492](https://github.com/gregkh/linux/commit/353d2c1d5492e53ae34f490a84494124dc3d3531) | batman-adv: frag: fix primary_if leak on failed linearization |
| 37a266c12 | [6b628425aed4](https://github.com/gregkh/linux/commit/6b628425aed49a1c7a4ffc997583840fc582d32b) | batman-adv: frag: free unfragmentable packet |
| 56e6d1cd7 | [fdb3be00ba4d](https://github.com/gregkh/linux/commit/fdb3be00ba4dafa313e699d6b5b90d13f22f3f25) | batman-adv: fix VLAN priority offset |
| da10a0e89 | [98052bdaf6ac](https://github.com/gregkh/linux/commit/98052bdaf6ac1639a63ffc10244eeeab1f62ed2b) | batman-adv: dat: fix tie-break for candidate selection |
| b36728b4b | [26560c4a03dc](https://github.com/gregkh/linux/commit/26560c4a03dc4d607331600c187f59ab2df5f341) | batman-adv: dat: ensure accessible eth_hdr proto field |
| 877c32f3f | [cdf3b5af2bc4](https://github.com/gregkh/linux/commit/cdf3b5af2bc4431e58629e8ad2086b1e9185c761) | batman-adv: bla: reacquire gw address after skb realloc |
| dc064b271 | [7141990add3f](https://github.com/gregkh/linux/commit/7141990add3f75436f2933cb310654cad3b1e3e9) | batman-adv: access unicast_ttvn skb->data only after skb realloc |
| 67e9261aa | [77880a3be88d](https://github.com/gregkh/linux/commit/77880a3be88d378d60cc1e8f8ec70430e2ed0518) | batman-adv: gw: acquire ethernet header only after skb realloc |
| a87f26d5a | [ffa0aa5b625f](https://github.com/gregkh/linux/commit/ffa0aa5b625fe0bed7463ac613f8b06676ff4542) | x86/boot: Validate console=uart8250 baud rate to fix early boot hang |
| ee96942b6 | [8c2f0b42fc25](https://github.com/gregkh/linux/commit/8c2f0b42fc252e1bf1c7746447091a468e784ca1) | mfd: sm501: Fix reference leak on failed device registration |
| 971da1df4 | [c19fe864f667](https://github.com/gregkh/linux/commit/c19fe864f667afc49d1391d764e20b66555bcf7a) | leds: uleds: Fix potential buffer overread |
| beadd0535 | [44c74d27d1b9](https://github.com/gregkh/linux/commit/44c74d27d1b9aaa99fa8a83640c1223575262b80) | selinux: check connect-related permissions on TCP Fast Open |
| ccee7ea12 | [a0fe29d20e78](https://github.com/gregkh/linux/commit/a0fe29d20e7822182e12324905af5115c1b3aed3) | soc: fsl: qe: panic on ioremap() failure in qe_reset() |
| d1251dc6e | [e75717f9aec0](https://github.com/gregkh/linux/commit/e75717f9aec04355777be41070890c6a815c76df) | gpu: host1x: Fix device reference leak in host1x_device_parse_dt() error path |
| 894da0302 | [5d1a2240935e](https://github.com/gregkh/linux/commit/5d1a2240935ea47e2673d0ea17fdb058e4dc91dd) | netfilter: xt_nat: reject unsupported target families |
| 0b98cc7bb | [3b08fed5b7e0](https://github.com/gregkh/linux/commit/3b08fed5b7e0d5e3a25d73ef3ba09cd33ade16c9) | netfilter: nf_conntrack_reasm: guard mac_header adjustment after IPv6 defrag |
| d19dfb1fd | [5feba91006ec](https://github.com/gregkh/linux/commit/5feba91006ec92da57acc1cc2e34df623b98541e) | netfilter: xt_cluster: reject template conntracks in hash match |
| 171d6e35c | [d738feccb98c](https://github.com/gregkh/linux/commit/d738feccb98cb224ebabecb703e98f5008276bff) | netfilter: nfnl_cthelper: apply per-class values when updating policies |
| dfa00b4ab | [ef6400ca25a1](https://github.com/gregkh/linux/commit/ef6400ca25a13fd6dedbe8ef4a1d0979bbbfe88a) | netfilter: nf_conntrack_irc: fix parse_dcc() off-by-one OOB read |
| c6a0537d8 | [7a35ec619d9a](https://github.com/gregkh/linux/commit/7a35ec619d9af8ee128320975c1252b8ad65f1e8) | fbdev: tridentfb: fix potential memory leak in trident_pci_probe() |
| 01ceaca16 | [85f5e38c162b](https://github.com/gregkh/linux/commit/85f5e38c162bdf9dbbe197275d416402712f3707) | fbdev: nvidia: fix potential memory leak in nvidiafb_probe() |
| 5a43a14cc | [6fcca16a2b19](https://github.com/gregkh/linux/commit/6fcca16a2b19c37f60693c56cbc0c923364ff3ef) | fbdev: carminefb: fix potential memory leak in alloc_carmine_fb() |
| ef6bfff87 | [bb019d755366](https://github.com/gregkh/linux/commit/bb019d755366cc3e777a12d4bf457ff289837370) | fbdev: tdfxfb: fix potential memory leak in tdfxfb_probe() |
| 8a50961f4 | [033e56fed090](https://github.com/gregkh/linux/commit/033e56fed09047ee63072e9f58789f40c1c7079d) | fbdev: uvesafb: fix potential memory leak in uvesafb_probe() |
| aa26d95f2 | [3b0ed04bc852](https://github.com/gregkh/linux/commit/3b0ed04bc852887a9164e1bbf521652e8ef3eb92) | fbdev: s3fb: fix potential memory leak in s3_pci_probe() |
| 25bfbaf6f | [5936063409af](https://github.com/gregkh/linux/commit/5936063409af230a2c88b8700c47b89a19fd70b5) | fbdev: i740fb: fix potential memory leak in i740fb_probe() |
| cd2c32934 | [df8c1101c9a0](https://github.com/gregkh/linux/commit/df8c1101c9a08859da612b5d0a08d55d475522c6) | fbdev: radeon: fix potential memory leak in radeonfb_pci_register() |
| 9845b02a6 | [5dbe5b65df0b](https://github.com/gregkh/linux/commit/5dbe5b65df0b0c0ec77492427c274b7b5011890e) | fbdev: sm712: Fix operator precedence in big_swap macro |
| b07e6b10f | [9406f6012b73](https://github.com/gregkh/linux/commit/9406f6012b7343661efb516a11c62d4db2b62f75) | net: ife: require ETH_HLEN to be pullable in ife_decode() |
| 59e3c9830 | [cdf19f380e46](https://github.com/gregkh/linux/commit/cdf19f380e46192e7084be559638aab1f6ed86a2) | net: atm: reject out-of-range traffic classes in QoS validation |
| 676283083 | [21cf8dc478a4](https://github.com/gregkh/linux/commit/21cf8dc478a49e8de039c2739b1646a774cb1944) | mlxsw: fix refcount leak in mlxsw_sp_vrs_lpm_tree_replace() |
| 117c9612a | [2500fa3958b1](https://github.com/gregkh/linux/commit/2500fa3958b1ba51c2b065e39db1b04dfa7e23a2) | ipvs: use parsed transport offset in TCP state lookup |
| 71cd303f9 | [c37e0a4b79a6](https://github.com/gregkh/linux/commit/c37e0a4b79a6bbb96ce5ffe279d7c001e20529e0) | ring-buffer: Fix event length with forced 8-byte alignment |
| c7177e323 | [dd068ef04412](https://github.com/gregkh/linux/commit/dd068ef044128db655f48323a4acfd5907e04903) | Bluetooth: bpa10x: avoid OOB read of revision string in bpa10x_setup() |
| 73197d86f | [a0a558ca7e75](https://github.com/gregkh/linux/commit/a0a558ca7e75b49e71f8c545c30e8c005e6e4e2f) | qede: fix off-by-one in BD ring consumption on build_skb failure |
| 9c182f767 | [444853cd4382](https://github.com/gregkh/linux/commit/444853cd438201007da5359821adcc2995655ab1) | netfilter: xt_rateest: fix u64 truncation in xt_rateest_mt() |
| dbc129b50 | [64cdf7d30ac1](https://github.com/gregkh/linux/commit/64cdf7d30ac18e43df6c48004435febb965809a8) | netfilter: xt_u32: reject invalid shift counts |
| dff060f1f | [d335dcc6f521](https://github.com/gregkh/linux/commit/d335dcc6f521571d57117b8deeebc940836e5450) | gue: validate REMCSUM private option length |
| 6350cae8a | [03f384bc0cb8](https://github.com/gregkh/linux/commit/03f384bc0cb8d4a1301d4f5b0baef2d980258383) | net: usb: net1080: validate packet_len before pad-byte access in rx_fixup |
| 4c99aef0f | [0021eb09041f](https://github.com/gregkh/linux/commit/0021eb09041f021c079be1022934a280f7f176c0) | HID: picolcd: prevent NULL pointer dereference in picolcd_send_and_wait() |
| f45b6ce45 | [c0ace4130e81](https://github.com/gregkh/linux/commit/c0ace4130e813acbabdfaa28d4e94a849c2ffdd7) | ata: sata_gemini: unwind clocks on IDE pinctrl errors |
| ef4d80e13 | [abf08854d224](https://github.com/gregkh/linux/commit/abf08854d224085e2ebb3ba660e7995909f47d6a) | x86/uprobes: Keep shadow stack in sync for emulated CALLs |
| c086dfda5 | [8c256fba2b46](https://github.com/gregkh/linux/commit/8c256fba2b46020004201c500b2a1fbc707a33ef) | cachefiles: Fix double unlock in nomem_d_alloc error path |
| c5ed7f453 | [fb3e566cafc3](https://github.com/gregkh/linux/commit/fb3e566cafc38fe3ba35e6843a2d529a3748870c) | minix: avoid overflow in bitmap block count calculation |
| 793bf8bc0 | [a225f8c20712](https://github.com/gregkh/linux/commit/a225f8c20712713406ae47024b8df42deacddd4a) | net/sched: hhf: clear heavy-hitter state on reset |
| 1b737e8cf | [8d7e62d5e9b2](https://github.com/gregkh/linux/commit/8d7e62d5e9b2d2ff146f472a9215d7e29c7e2307) | gpio: timberdale: Return -ENOMEM on dynamic memory allocation in probe |
| f8a818ec5 | [5d6dc22d6268](https://github.com/gregkh/linux/commit/5d6dc22d62682d93f5f55f145ad792f2891de911) | cxgb4: Fix decode strings dump for T6 adapters |
| 5d999f064 | [cda1fbfc5313](https://github.com/gregkh/linux/commit/cda1fbfc5313bb90daa271d45eea4a8d317a8544) | tracing/events: Fix to check the simple_tsk_fn creation |
| bd5734669 | [2a00517db8de](https://github.com/gregkh/linux/commit/2a00517db8de4be7df3d483b215c5544fb30a191) | bridge: stp: Fix a potential use-after-free when deleting a bridge |
| 5c90aa435 | [8ff7f2a6da4f](https://github.com/gregkh/linux/commit/8ff7f2a6da4fccaa5cc9be7251a24e71e29fbd1a) | usbnet: gl620a: fix out-of-bounds read in genelink_rx_fixup() |
| 1ec83b23c | [a75d99f46bf2](https://github.com/gregkh/linux/commit/a75d99f46bf21b45965ce39c5cfb3b8bb5ffb1aa) | seg6: validate SRH length before reading fixed fields |
| 23f1aaac8 | [72a85e9464a5](https://github.com/gregkh/linux/commit/72a85e9464a5332fb2cd7efd26d9295275ceda2d) | bpf: Mask pseudo pointer values in verifier logs |
| afd35e10c | [36dea2f63924](https://github.com/gregkh/linux/commit/36dea2f639249460d13f6ca66b2a9064187cd34d) | net: sungem: fix probe error cleanup |
| be293b22f | [fd398d648098](https://github.com/gregkh/linux/commit/fd398d6480987e4c84fff0aaab6b9d6642a93343) | net: mvneta: re-enable percpu interrupt on resume |
| 81d971c75 | [a5bb580df018](https://github.com/gregkh/linux/commit/a5bb580df018b5d1c5668f05f7979044fb19e23a) | rtc: cmos: unregister HPET IRQ handler on probe failure |
| 2c398ad8d | [6882aab3c661](https://github.com/gregkh/linux/commit/6882aab3c66112b33b251be95c09c8ead3e8d580) | rtc: ds1307: Fix off-by-one issue with wday for rx8130 |
| c7bb545e6 | [3e0e51c0ee1d](https://github.com/gregkh/linux/commit/3e0e51c0ee1d08cc9d48dc17f3248d5b31cf8066) | ipv6: fix error handling in disable_policy sysctl |
| bf4962ee2 | [058b9b19f963](https://github.com/gregkh/linux/commit/058b9b19f9639fe1e1225a17c540f61b65bee6ad) | ipv6: fix error handling in forwarding sysctl |
| a848581b7 | [cf4f2b14401f](https://github.com/gregkh/linux/commit/cf4f2b14401f29ccac56393ca9e4b42a2505f540) | ipv6: fix error handling in ignore_routes_with_linkdown sysctl |
| 872a38c59 | [c779441e5070](https://github.com/gregkh/linux/commit/c779441e5070e2268bdfe77f6e2e0de926c431e3) | ipv6: fix error handling in disable_ipv6 sysctl |
| b793863fe | [de5c46373eb8](https://github.com/gregkh/linux/commit/de5c46373eb8148aa92c024cf30d26a6d495e278) | Docs/driver-api/uio-howto: document mmap_prepare callback |
| b6dec59f9 | [802a3b3f470b](https://github.com/gregkh/linux/commit/802a3b3f470b9bc1148f26e01fc9cbfeb4dfcb57) | alpha/PCI: Fix __pci_mmap_fits() overflow for zero-length BARs |
| 47e3400fd | [9dbba7e694ec](https://github.com/gregkh/linux/commit/9dbba7e694ec045f21ede2f892fb42b81b4e1692) | netfilter: nft_compat: ebtables emulation must reject non-bridge targets |
| ed5d20511 | [b72f0db64205](https://github.com/gregkh/linux/commit/b72f0db64205d9ce462038ba995d5d31eff32dc1) | ipv4: fib: Don't ignore error route in local/main tables. |
| 3679c563c | [faaa1e115583](https://github.com/gregkh/linux/commit/faaa1e1155833e7d4ce7e3cfaf64c0d636b190db) | drm/edid: fix OOB read in drm_parse_tiled_block() |
| 0f2d4d779 | [d1d53aa30ab3](https://github.com/gregkh/linux/commit/d1d53aa30ab3b5ae89161c9cc840b3f7489ad386) | bpf: Fix stack slot index in nospec checks |
| 3d50df57a | [4c6d43db2a4d](https://github.com/gregkh/linux/commit/4c6d43db2a4d2cef3921e885cf34798f790d34ea) | net: dst_metadata: fix false-positive memcpy overflow in tun_dst_unclone |
| 24ab4c4ec | [a1074dd62faa](https://github.com/gregkh/linux/commit/a1074dd62faa6572921d387e8a21589ccea00efc) | irqchip/crossbar: Fix parent domain resource leak |
| 8d275297a | [4db86f8ab11b](https://github.com/gregkh/linux/commit/4db86f8ab11b5a41bfc36680be837e6ac1375ec6) | ieee802154: fix kernel-infoleak in dgram_recvmsg() |
| 3e018650d | [e69ed6fc9fb3](https://github.com/gregkh/linux/commit/e69ed6fc9fb3b386b5fcdb9f51623f122cee2ebd) | ieee802154: Remove WARN_ON() in cfg802154_pernet_exit() |
| e29e24329 | [78ad5c7722b7](https://github.com/gregkh/linux/commit/78ad5c7722b7bed9d35ffc5b45eb0f12e2c22fee) | ACPI: resource: Amend kernel-doc style |
| 19b73753b | [4cc70f75853b](https://github.com/gregkh/linux/commit/4cc70f75853bebac022334b6a86b953348072f74) | arm64/hw_breakpoint: reject unaligned watchpoints that would truncate BAS |
| 594b64312 | [fdf043f5f3ba](https://github.com/gregkh/linux/commit/fdf043f5f3bae150b678feae3d7bb1beed87ec14) | ASoC: tlv320aic3x: restrict CLKDIV bypass Q values in dual-rate mode |
| 5f3dce8dd | [fe63d3bca288](https://github.com/gregkh/linux/commit/fe63d3bca288c5bb983304efd5fc3a5ff3183403) | perf machine: Use snprintf() for guestmount path construction |
| d6c34332a | [40f0b1047918](https://github.com/gregkh/linux/commit/40f0b1047918539f0b0f795ac65e35336b4c2c78) | xfrm: validate selector family and prefixlen during match |
| 0e2d0c801 | [7b0df6f4d498](https://github.com/gregkh/linux/commit/7b0df6f4d498b1608afccfd6dffb264e6da91693) | perf tools: Use snprintf() for root_dir path construction |
| 3de09d681 | [7eb475e8a738](https://github.com/gregkh/linux/commit/7eb475e8a738ee6fd1260aa59ddccb610fdd4300) | sparc: led: avoid trimming a newline from empty writes |
| e3583b1c9 | [340372688bb8](https://github.com/gregkh/linux/commit/340372688bb87da45ff8d4e2f82ccfd1b64c65ff) | apparmor: put secmark label after secid lookup |
| d02535144 | [fea23bf73f0c](https://github.com/gregkh/linux/commit/fea23bf73f0cae8ccb1d0684e4a3003874771f41) | apparmor: aa_getprocattr free procattr leak on format failure |
| d4fc4c65c | [654fe7505dc6](https://github.com/gregkh/linux/commit/654fe7505dc6889724d4094fa64f89991afabfc3) | apparmor: aa_label_alloc use aa_label_free on alloc failure |
| 55caf7ddb | [9bc0bd961796](https://github.com/gregkh/linux/commit/9bc0bd9617964804dc02e6ee2413af42c4a50d6b) | sparc: Avoid -Wunused-but-set-parameter in clear_user_page() |
| 7b50fcbab | [acc56d3941fc](https://github.com/gregkh/linux/commit/acc56d3941fc2997a5a21ea9233a8ac3d87c4f2f) | perf symbols: Add bounds checks to elf_read_build_id() note iteration |
| d67cbb70f | [fd1f70776add](https://github.com/gregkh/linux/commit/fd1f70776add263f8ef38a87ae593c75303f1dcd) | tools lib api: Fix mount_overload() snprintf truncation and toupper range |
| 251b79075 | [9c74f0aab398](https://github.com/gregkh/linux/commit/9c74f0aab398cb32ab250401f323c0fdc9a3a496) | perf symbols: Bounds-check .gnu_debuglink section data |
| 432015b73 | [6eaa8ee3e2ab](https://github.com/gregkh/linux/commit/6eaa8ee3e2abe5112e80e94c27196bb175689469) | perf symbols: Fix signed overflow in sysfs__read_build_id() size check |
| 48aa22911 | [33035f7dd4e4](https://github.com/gregkh/linux/commit/33035f7dd4e49f3f117e70c5e36c8c1ae88d37f2) | perf pmu: Fix perf_pmu__parse_scale/unit() OOB access on empty sysfs file |
| 6d05035ce | [227a8748742f](https://github.com/gregkh/linux/commit/227a8748742f0263f1fe3131449b44563b77a209) | perf hists: Fix snprintf() in hists__scnprintf_title() UID filter path |
| 55346e467 | [0a012113bb3a](https://github.com/gregkh/linux/commit/0a012113bb3a44482c163f16f4db03ccaa37a339) | perf tools: Fix get_max_num() size_t underflow on empty sysfs file |
| 3845a71dc | [282305d7e9c0](https://github.com/gregkh/linux/commit/282305d7e9c0e27fd8b4df34b7cd5506a1eccdd6) | PCI: mediatek: Fix operator precedence in PCIE_FTS_NUM_L0 macro |
| 0eb022ded | [91668417d4e9](https://github.com/gregkh/linux/commit/91668417d4e925c98cae4a55b1b9860380ddbf16) | pNFS/filelayout: fix cheking if a layout is striped |
| 5a313ebf2 | [bb56147ea9fc](https://github.com/gregkh/linux/commit/bb56147ea9fce98ebde1d367335ba006cba61fbd) | clk: qcom: a53: Corrected frequency multiplier for 1152MHz |
| 34868afbe | [cda5a94ad918](https://github.com/gregkh/linux/commit/cda5a94ad9181cd60cbf04be11d524201bf489a2) | perf sched: Clean up idle_threads entry on init failure |
| 3d5336914 | [5bdff291d20c](https://github.com/gregkh/linux/commit/5bdff291d20c31b365d9ddfe9c426fbfb41da5bb) | iio: accel: mma8452: handle I2C read error(s) in mma8452_read() |
| 6c1211048 | [8c50a95ceb23](https://github.com/gregkh/linux/commit/8c50a95ceb230d17801758a9e41ffbbbe46f8b4d) | iio: light: si1133: prevent race condition on timeout |
| 88cb95d5f | [11b5c101e2fd](https://github.com/gregkh/linux/commit/11b5c101e2fd206104b05bc92554d356989423a8) | usb: host: max3421: Reject hub port requests for non-existent ports |
| e6d95245e | [7cb1c5b32a2b](https://github.com/gregkh/linux/commit/7cb1c5b32a2bfde961fff8d5204526b609bcb30a) | staging: most: video: avoid double free on video register failure |
| f1d6ecb49 | [91182741369b](https://github.com/gregkh/linux/commit/91182741369b261c441e63e6678893032a6d7e4c) | perf sched: Add missing mmap2 handler in timehist |
| 10abaa6fc | [113e86bc58a9](https://github.com/gregkh/linux/commit/113e86bc58a918f85d250723436a4d541a873358) | PCI: Introduce named defines for PCI ROM |
| 2611cec87 | [d37a5467709e](https://github.com/gregkh/linux/commit/d37a5467709e627370124d7346ef71ce605ababa) | perf dwarf-aux: Fix libdw segmentation fault in cu_walk_functions_at |
| 62b28234e | [26813881181d](https://github.com/gregkh/linux/commit/26813881181deb3a32fbb59eadb2599cbe8423f6) | staging: nvec: fix use-after-free in nvec_rx_completed() |
| 59441702e | [7d54894a1ee2](https://github.com/gregkh/linux/commit/7d54894a1ee265a72d70f7cae1da6cc774cccc71) | net/9p: fix race condition on rdma->state in trans_rdma.c |
| 4f7973be3 | [2bf43d0e2e6a](https://github.com/gregkh/linux/commit/2bf43d0e2e6a27d52a7d624e2d6b9116972e8a22) | tcp: ipv6: clamp default adverting MSS to avoid GSO_BY_FRAGS (0xFFFF) |
| 962a59983 | [f4c3d89fc986](https://github.com/gregkh/linux/commit/f4c3d89fc986b0da196ddfc6cfe0ea5d5d08bec6) | tipc: fix UAF in tipc_l2_send_msg() |
| 8d91045b3 | [c1201b37f666](https://github.com/gregkh/linux/commit/c1201b37f666f6466ab1fd3a381c2b7a4b7e9fee) | KEYS: Use acquire when reading state in keyring search |
| e311c74bc | [0ecd26e93e69](https://github.com/gregkh/linux/commit/0ecd26e93e698c8327521910fc6296f5b84a4b92) | powerpc/powernv: fix preempt count leak in pnv_kexec_wait_secondaries_down |
| c4b2d2e09 | [81e3a8603046](https://github.com/gregkh/linux/commit/81e3a86030462824a67d697739cf3f387f4ba350) | powerpc/perf: fix preempt count underflow in fsl_emb_pmu_del |
| 68d5293c6 | [a48802fb2cd2](https://github.com/gregkh/linux/commit/a48802fb2cd2d1e23651989f8ff4d15e9d5dad54) | bpf, sockmap: fix integer overflow in bpf_msg_pop_data() bounds check |
| 68ba74294 | [0c0a8ed85349](https://github.com/gregkh/linux/commit/0c0a8ed85349dae298712d79cb276acfeb794d82) | bpf, sockmap: reject overflowing copy + len in bpf_msg_push_data() |
| 697a057ed | [64d7d5abe216](https://github.com/gregkh/linux/commit/64d7d5abe2160bba369b4a8f06bdf5630573bab0) | netfilter: nf_conncount: callers must hold rcu read lock |
| 70840b483 | [47186409c092](https://github.com/gregkh/linux/commit/47186409c092cd7dd70350999186c700233e854d) | kcm: use WRITE_ONCE() when changing lower socket callbacks |
| 67447d963 | [52f1da34c9f4](https://github.com/gregkh/linux/commit/52f1da34c9f4d5bdc1e8b44242da5c7ba8db85f3) | net/sched: sch_codel: Do not call qdisc_tree_reduce_backlog during peek before restoring qlen |
| 66365ce18 | [47f3b5365536](https://github.com/gregkh/linux/commit/47f3b5365536e8c38f264824ab15fdb74454e066) | spi: xilinx: use FIFO occupancy register to determine buffer size |
| 803fbbb6f | [606ba888b98e](https://github.com/gregkh/linux/commit/606ba888b98e0d26a2c4e5c8dc0542e3ad8f0f3a) | crypto: rng - Free default RNG on module exit |
| df79f604f | [9dbf173bd32d](https://github.com/gregkh/linux/commit/9dbf173bd32d5f81b005008b682bfb50aa093455) | crypto: cavium/cpt - fix DMA cleanup using wrong loop index |
| 7a733003a | [90b662ea25f5](https://github.com/gregkh/linux/commit/90b662ea25f5e83bb3b8ccec5b93ced810b92fb8) | net/sched: sch_hfsc: Don't make class passive twice |
| 4bc0aaca0 | [e9361d0ca55c](https://github.com/gregkh/linux/commit/e9361d0ca55c4af12aac09e2572852fa91046229) | sctp: validate embedded address parameter length |
| f61001d79 | [f294fc71c4a0](https://github.com/gregkh/linux/commit/f294fc71c4a0fa4964f6428a1b4e7929c1d83125) | net/sched: cls_flow: Dont expose folded kernel pointers |
| f9836fd5b | [89009392c80d](https://github.com/gregkh/linux/commit/89009392c80da5da00876c8334ff20028e6e3eb6) | fs: efs: remove unneeded debug prints |
| 0b91f8cf3 | [7e161211f1dd](https://github.com/gregkh/linux/commit/7e161211f1dd5288b4ea802b30e70ef919ebc3da) | scsi: target: Fix hexadecimal CHAP_I handling |
| a330ec639 | [d3ec78f8f8d4](https://github.com/gregkh/linux/commit/d3ec78f8f8d48a04a9fac38d47275c34645e5103) | firmware_loader: Fix recursive lock in device_cache_fw_images() |
| 3cafb68ae | [7886054b06f7](https://github.com/gregkh/linux/commit/7886054b06f762f62054957a8f6de0f14e6b7541) | spi: ep93xx: fix double-free of zeropage on DMA setup failure |
| 3ceba76c9 | [03120e142526](https://github.com/gregkh/linux/commit/03120e1425262c7d11f93362a88e579a1720390b) | cpufreq: Documentation: fix conservative governor freq_step description |
| bdf24bf44 | [63320db6a5d8](https://github.com/gregkh/linux/commit/63320db6a5d84ec3fed8b3d36ba5244d07ddd108) | ACPI: IPMI: Fix message kref handling on dead device |
| 7969e37dd | [df2187acfca6](https://github.com/gregkh/linux/commit/df2187acfca6c6cca372c5d35f42394d9c270b09) | wifi: wcn36xx: fix OOB read from firmware count in PRINT_REG_INFO indication |
| 7ae9fa529 | [82d7d0adbc67](https://github.com/gregkh/linux/commit/82d7d0adbc678064543e9d254864f6b4ea4a388c) | bpf: Update transport_header when encapsulating UDP tunnel in lwt |
| c3266b89a | [9e37388b8070](https://github.com/gregkh/linux/commit/9e37388b8070afe73d4ab2d973b28593ed65f3ad) | netfilter: synproxy: protect nf_ct_seqadj_init() with conntrack lock |
| 7e57b02df | [a625c94144c9](https://github.com/gregkh/linux/commit/a625c94144c9b66d32e1f374f909f38db46161c1) | netfilter: nfnetlink_osf: fix mss parsing on big-endian architectures |
| a77bdf7bf | [1ec3cca2d8b6](https://github.com/gregkh/linux/commit/1ec3cca2d8b6b9ff6584ca626d4c8918bbf48d44) | ocfs2: fix out-of-bounds write in ocfs2_remove_refcount_extent |
| 1aba6b1ac | [57dcfd9049d4](https://github.com/gregkh/linux/commit/57dcfd9049d497c31151787a0696d59f0a98f8e6) | ocfs2: fix race between ocfs2_control_install_private() and ocfs2_control_release() |
| 29e239107 | [03ad858ce806](https://github.com/gregkh/linux/commit/03ad858ce8064861ea580021976dc19b7aabb549) | ocfs2/dlm: require a ref for locking_state debugfs open |
| 36d177520 | [6371a07148ee](https://github.com/gregkh/linux/commit/6371a07148ee979af22a9d6f4c277462953a9a4a) | ocfs2: fix buffer head management in ocfs2_read_blocks() |
| e221c0b15 | [8e0c2085c978](https://github.com/gregkh/linux/commit/8e0c2085c978ed6d9764d79fc785920360096f21) | lib/test_meminit: use && for bools |
| f6f1bedc8 | [3c56ee343f94](https://github.com/gregkh/linux/commit/3c56ee343f9412d81918635c3e25e22a5dd6d87e) | bpf: Reject exclusive maps for bpf_map_elem iterators |
| 810dba96b | [63c1a12bc0e0](https://github.com/gregkh/linux/commit/63c1a12bc0e09af7dee919c4fb4a300a719d5125) | sched: restore timer_slack_ns when resetting RT policy on fork |
| 689fcda6c | [5add3a4ad1a3](https://github.com/gregkh/linux/commit/5add3a4ad1a3bc15404e8bd338813ed0a636f5c9) | selftests/bpf: add verification for BPF_PROG_QUERY attr size boundaries |
| 758195c72 | [e1c9adabb268](https://github.com/gregkh/linux/commit/e1c9adabb268cc5d56723b7df1da49e59070f309) | media: qcom: venus: drop extra padding in NV12 raw size calculation |
| e1bc6a82a | [f5b1910e23f1](https://github.com/gregkh/linux/commit/f5b1910e23f1233c8d4185268b2e659df2bc5dbf) | ocfs2: kill osb->system_file_mutex lock |
| dcfb9f9ad | [c0438198c28b](https://github.com/gregkh/linux/commit/c0438198c28b1d22c272751af5e717c11d9fa8dd) | ocfs2: don't BUG_ON an invalid journal dinode |
| 064407120 | [fc15e3a30ddd](https://github.com/gregkh/linux/commit/fc15e3a30ddd950f009c76765331783b9af94a87) | rapidio/tsi721: prevent a bad dereference in tsi721_db_dpc() |
| 1b418e2a1 | [63a3998d792a](https://github.com/gregkh/linux/commit/63a3998d792ab5c45304bf879e385a31fa923b61) | drm/tegra: dc: Fix device node reference leak in tegra_dc_has_output() |
| c75484a13 | [507541c2a8ee](https://github.com/gregkh/linux/commit/507541c2a8eeb76c02bd2511958f73a8cfa3e1bc) | ipv6: guard against possible NULL deref in __in6_dev_stats_get() |
| 1cc91fae0 | [611583a76ea9](https://github.com/gregkh/linux/commit/611583a76ea97991b0f65ec1ff099eac7fe0bae4) | workqueue: drop spurious '*' from print_worker_info() fn declaration |
| 52ad88c47 | [8e0780d30b1b](https://github.com/gregkh/linux/commit/8e0780d30b1b51248e42895b7acc7a20f147b40b) | MIPS: Fix big-endian stack argument fetching in o32 wrapper |
| 975992a59 | [3855941f1e40](https://github.com/gregkh/linux/commit/3855941f1e4069182c895d5093c5fa589f5b38bd) | PM: sleep: Use complete() in device_pm_sleep_init() |
| 0dee96790 | [9a8826fdfbcd](https://github.com/gregkh/linux/commit/9a8826fdfbcd7ed2ccf745f5d54208358d939def) | IB/mlx4: Fix refcount leak in add_port() error path |
| 946324f2b | [61192938a587](https://github.com/gregkh/linux/commit/61192938a5870ac36edae81e4775b680dcf02c61) | bus: sunxi-rsb: Always check register address validity |
| 358e35110 | [3494dff89779](https://github.com/gregkh/linux/commit/3494dff89779b73a6c70481c982e0e96d336454a) | cpufreq: conservative: Simplify frequency limit handling |
| 74f065ebc | [85524e651d20](https://github.com/gregkh/linux/commit/85524e651d20944399322d46fb97960337831d43) | cpufreq: Documentation: fix sampling_down_factor range |
| 43392f980 | [454257f6d124](https://github.com/gregkh/linux/commit/454257f6d124a92342dcbb7710c03dd6ef96c731) | sysfs: clamp show() return value in sysfs_kf_read() |
| 67f3a3523 | [c2114dbda053](https://github.com/gregkh/linux/commit/c2114dbda05354dbcf4dfbb30a2c623e8611c43a) | thermal: hwmon: Fix critical temperature attribute removal |
| a9581801c | [c97e797a64cd](https://github.com/gregkh/linux/commit/c97e797a64cdfe4acecff831b4285418d2815893) | media: qcom: camss: vfe: fix PIX subdev naming on VFE lite |
| caadba149 | [f7dd32c5179d](https://github.com/gregkh/linux/commit/f7dd32c5179d7755de18e21d5674b08f9e5cb180) | crypto: asymmetric_keys - fix OOB read in pefile_digest_pe_contents |
| e4b4c8e68 | [0b74f1a03767](https://github.com/gregkh/linux/commit/0b74f1a037672980c477bbe6b3848fb5341eb4f1) | arm64: dts: rockchip: Add #{address,size}-cells to Chromium-based /firmware |
| b78e4d1b3 | [eae23ec14a9c](https://github.com/gregkh/linux/commit/eae23ec14a9c83b6af9bd616f3b86163688e2688) | ixgbe: fix unaligned u32 access in ixgbe_update_flash_X550() |
| 59e49a368 | [7ce2f118a238](https://github.com/gregkh/linux/commit/7ce2f118a2389e8f0a64068c6fe7cc7d40639be0) | wifi: ath9k: fix OOB access from firmware tx status queue ID |
| 14d2ee1fe | [e9506871a8ea](https://github.com/gregkh/linux/commit/e9506871a8ea304cde48ff4a57226df2aadddae3) | driver core: use READ_ONCE() for dev->driver in dev_has_sync_state() |
| 410e9b534 | [82f1d6042611](https://github.com/gregkh/linux/commit/82f1d6042611d45b8b9de423bbcb4e0ced9ec62b) | drm/radeon: fix memory leak in radeon_ring_restore() on lock failure |
| a7385648d | [9fc0da819162](https://github.com/gregkh/linux/commit/9fc0da81916250f343599a4dd259f097196bf0fb) | drm/rockchip: Test for imported buffers with drm_gem_is_imported() |
| 5b9bdde66 | [67a0332f442e](https://github.com/gregkh/linux/commit/67a0332f442ef07713cd2d9c13d59db0f1c23648) | rxrpc: Fix potential infinite loop in rxrpc_recvmsg() |
| 81c0b012b | [84a1a8a952ab](https://github.com/gregkh/linux/commit/84a1a8a952ab4b8c23c5dd1f2eea4049cb4914f5) | drm/amdgpu/gfx8: drop unecessary BUG_ON() |
| 511573bdb | [ba0533fc163f](https://github.com/gregkh/linux/commit/ba0533fc163f905fe817cfabdf8ed4058da44800) | tipc: clear sock->sk on the failed-insert path in tipc_sk_create() |
| 3239ea446 | [e9c238f6fe42](https://github.com/gregkh/linux/commit/e9c238f6fe42fb1b4dba3a578277de32cb487937) | pppoe: reload header pointer after dev_hard_header() |
| 895d99416 | [fd3a3f28ed60](https://github.com/gregkh/linux/commit/fd3a3f28ed60c6af4b2a39933b151d6b27842c3b) | mac802154: llsec: reject frames shorter than the authentication tag |
| bd229dd8b | [92d3817649df](https://github.com/gregkh/linux/commit/92d3817649df2b0b6a008a686c8275c88d7ef594) | ila: reload IPv6 header after pskb_may_pull in checksum adjust |
| 17c4873bc | [14fa65d10f56](https://github.com/gregkh/linux/commit/14fa65d10f5696b063a7d8d26e8291ea84a2c6ed) | net: hip04: fix RX buffer leak on build_skb failure |
| a7fd99e79 | [5499e0602d2f](https://github.com/gregkh/linux/commit/5499e0602d2faafd42c580d25f615903c3fbe11b) | net/x25: fix use-after-free in x25_kill_by_neigh() |
| c32317386 | [be7cc4656eb1](https://github.com/gregkh/linux/commit/be7cc4656eb1f54029610e82d1f0fdd3f9b5ec0a) | net/iucv: fix use-after-free of a severed iucv_path |
| cda1dffd6 | [47a5116e56a6](https://github.com/gregkh/linux/commit/47a5116e56a6b6fe1e909f244e39cd0fc26ceee4) | net/af_iucv: fix NULL deref in afiucv_hs_callback_syn() |
| b39e82c83 | [ee7f9bb9320a](https://github.com/gregkh/linux/commit/ee7f9bb9320add61f7b367d7e6cd55e3a3a4d65d) | net: slip: serialize receive against buffer reallocation |
| 145062335 | [0f71f852a96a](https://github.com/gregkh/linux/commit/0f71f852a96af9685858ce59fda34ecbf85c283d) | phonet: pep: fix use-after-free in pep_get_sb() |
| 032918126 | [b5fa40226e71](https://github.com/gregkh/linux/commit/b5fa40226e71c17847b9ff2816c6ca4133d0d994) | fscrypt: Add missing superblock check in find_or_insert_direct_key() |
| fa9bda68e | [4b9a5458d02e](https://github.com/gregkh/linux/commit/4b9a5458d02e214ef2b384124ca626e3e381d778) | fs: preserve ACL_DONT_CACHE state in forget_cached_acl() |
| c1357aafd | [3349ef6a366a](https://github.com/gregkh/linux/commit/3349ef6a366a61d631f6a263d12cea240957719d) | binfmt_elf_fdpic: only honour the first PT_INTERP |
| a0a93927b | [e4c804726c4a](https://github.com/gregkh/linux/commit/e4c804726c4afce3ba648b982d564f6af2cfa328) | libceph: remove debugfs files before client teardown |
| c1a928fcc | [05f902842233](https://github.com/gregkh/linux/commit/05f90284223381005d6bcddab3fda4a97f9c3401) | libceph: reject zero bucket types in crush_decode |
| bb34f240c | [937d61f86d37](https://github.com/gregkh/linux/commit/937d61f86d377a3aa578adae7a3dfcecdddf9d89) | libceph: refresh auth->authorizer_buf{,_len} after authorizer update |
| 2e63e839c | [d3c32939fa0e](https://github.com/gregkh/linux/commit/d3c32939fa0e3ee9b883b9a0fd1972c5c444e3d0) | libceph: bound get_version reply decode to front len |
| 9aefbbef9 | [4dbc71bcaf9a](https://github.com/gregkh/linux/commit/4dbc71bcaf9a30abf3920a4e2cc4ed33bba78c02) | ceph: fix pre-auth out-of-bounds read on snaptrace in ceph_handle_caps() |
| 9292f0605 | [9b2854f86f0b](https://github.com/gregkh/linux/commit/9b2854f86f0b56e9027d68e7a3fc909d1a9b566f) | sctp: don't free the ASCONF's own transport in DEL-IP processing |
| cbe8dda43 | [955b67c3ddf9](https://github.com/gregkh/linux/commit/955b67c3ddf9912a670ed80eae7769745b4f405e) | m68k: avoid -Wunused-but-set-parameter in clear_user_page() |
| 07dd24187 | [c1d87e724ae5](https://github.com/gregkh/linux/commit/c1d87e724ae55e781b7cc7ccafb34d9e668582b2) | tracing: Fix resource leak on mmiotrace trace_pipe close |
| b55082ed5 | [144f29e85702](https://github.com/gregkh/linux/commit/144f29e85702234b23d2a62abf723e6a17eb5427) | tracing: Fix mmiotrace possible NULL dereferencing of hiter->dev |
| fdb79b1ec | [8173f7e2ce67](https://github.com/gregkh/linux/commit/8173f7e2ce67e6ca1d4763f3da14e5b01ce77456) | rhashtable: clear stale iter->p on table restart |
| 4eb60d6d2 | [b27e195d4db8](https://github.com/gregkh/linux/commit/b27e195d4db8dea263050bdbeb11881b2999c9c6) | cdrom: fix stack out-of-bounds read in CDROMVOLCTRL |
| 5a17f9e39 | [c783399efc22](https://github.com/gregkh/linux/commit/c783399efc22d035443f1dfbf2a09bf9562aaa5e) | Bluetooth: RFCOMM: Fix session UAF in set_termios |
| 883608e91 | [538c51e9d124](https://github.com/gregkh/linux/commit/538c51e9d124cf656f2dd0c0394a8545efc7102d) | wifi: brcmfmac: make release_scratchbuffers idempotent |
| 3c9e53ffa | [c3d68e294cbb](https://github.com/gregkh/linux/commit/c3d68e294cbb6a4090bb219d3dcaca85a011809b) | wifi: mwifiex: fix NULL dereference when the AP has HT-cap but no HT-oper |
| 5df9c9506 | [44126b6994ee](https://github.com/gregkh/linux/commit/44126b6994eeb28f2103b638e698f40a1244f327) | wifi: ath6kl: fix OOB access from firmware ADDBA window size |
| be12172a0 | [70d28bfcd622](https://github.com/gregkh/linux/commit/70d28bfcd6224eed75986b3b987b997e59643fa4) | ALSA: timer: don't re-enter an instance callback that is still running |
| 5b548fc4a | [f86ed548386e](https://github.com/gregkh/linux/commit/f86ed548386e3050e5f8f25b450d09dc009d9a88) | media: saa7134: Fix a possible memory leak in saa7134_video_init1 |
| d5555ef69 | [33ca0aab6f4b](https://github.com/gregkh/linux/commit/33ca0aab6f4bd90921fc1395478f38f72c4d19af) | media: rtl2832_sdr: Return queued buffers on start_streaming() failure |
| 038fa9dcd | [680daf40a82d](https://github.com/gregkh/linux/commit/680daf40a82d483949f87f0d8f98639dc47e610c) | media: rtl2832: fix use-after-free in rtl2832_remove() |
| 4d0b4fadb | [436a693af04f](https://github.com/gregkh/linux/commit/436a693af04ffb889aaf87cb69ec1f2b21d3569c) | media: radio-si476x: Unregister v4l2_device on probe failure |
| a05784a4d | [975b2ee20e56](https://github.com/gregkh/linux/commit/975b2ee20e569d47821e4f6c9761b4664d48a6a4) | media: pwc: Return queued buffers on start_streaming() failure |
| 9bf0b5574 | [906e410dcffb](https://github.com/gregkh/linux/commit/906e410dcffbbd99fb4081abab817a830033aa28) | media: pwc: Drain fill_buf on start_streaming() failure |
| 6ad20f35c | [1a65db225b25](https://github.com/gregkh/linux/commit/1a65db225b25bb8c8febf16974c060e0cc242eb9) | media: pci: dm1105: Free allocated workqueue |
| 3e399300a | [7201c17786a4](https://github.com/gregkh/linux/commit/7201c17786a498497bca57752883b90914d405ac) | media: msi2500: Return queued buffers on start_streaming() failure |
| b35e2dbc5 | [a0701e387b46](https://github.com/gregkh/linux/commit/a0701e387b46e2481c05b47f1235b954bfc2af3e) | media: cx23885: add ioremap return check and cleanup |
| f77948f8d | [04344d0b4929](https://github.com/gregkh/linux/commit/04344d0b4929caa94c0df72f767752aa0935ef5d) | media: airspy: Return queued buffers on start_streaming() failure |
| 7cbc0384f | [a2f895f3c852](https://github.com/gregkh/linux/commit/a2f895f3c852063258d62e9f74b081de07ca95df) | drm/amdgpu: fix bo->pin leaking in amdgpu_bo_create_reserved |
| a3829ab03 | [db7e8108809a](https://github.com/gregkh/linux/commit/db7e8108809a2245f0a17ba323f027cac0941ffb) | drm/amdgpu: Fix VFCT bus number matching with soft filter |
| da4146a22 | [f896e86273db](https://github.com/gregkh/linux/commit/f896e86273dbbebb5eac966b4a201b5c62a02e9a) | drm/radeon: fix r100_copy_blit for large BOs |
| 5f3edcf75 | [46c31e1604d1](https://github.com/gregkh/linux/commit/46c31e1604d121221167cb09380de8c7d53290b9) | drm/rockchip: cdn-dp: add missing check in cdn_dp_config_video() |
| 9ef56726b | [2d66a033864e](https://github.com/gregkh/linux/commit/2d66a033864e27ab8d5e44cb36f31d9d2413bee4) | bpf, sockmap: Fix cork use-after-free in tcp_bpf_sendmsg() |
| c8dcf7d9d | [47f42ff521b4](https://github.com/gregkh/linux/commit/47f42ff521b4eeb46e82f9a46a4783a99f7570d7) | tipc: fix integer overflow in tipc_recvmsg() and tipc_recvstream() |
| 08d82023d | [9173e1d3c7c7](https://github.com/gregkh/linux/commit/9173e1d3c7c7d49a71eee813091f9e834ec7cee5) | net/mlx5e: Reject unsupported CB Shaper TSA in ETS validation |
| cf60e9b85 | [ffb1873b2df1](https://github.com/gregkh/linux/commit/ffb1873b2df11945b8c395e859169248675c91c5) | net/mlx5e: Report zero bandwidth for non-ETS traffic classes |
| 062d4f733 | [853e164c2b32](https://github.com/gregkh/linux/commit/853e164c2b321f0711361bc23505aaeb7dc432c3) | ipv4: icmp: fill flow parameters in icmp_route_lookup decoy lookup |
| 3f699fc9c | [34a71f5361fc](https://github.com/gregkh/linux/commit/34a71f5361fc3adb5b7138da78750b0d535a8252) | vmxnet3: fix BUG_ON in vmxnet3_get_hdr_len() for Geneve packets |
| 103949bc6 | [8e04823c120b](https://github.com/gregkh/linux/commit/8e04823c120b376ef7dab14b60ebf6823aa16c14) | sctp: auth: verify auth requirement when auth_chunk is NULL |
| 32784dc86 | [3529d75d6741](https://github.com/gregkh/linux/commit/3529d75d67411497341cd804a045185d6035dff2) | selftests: drv-net: increase timeout |
| ce468b210 | [61ac7049aaa8](https://github.com/gregkh/linux/commit/61ac7049aaa86ae044e8a5b94d852218163d5bf8) | selftests: ovpn: increase timeout |
| 1119cc76c | [441a820ccef9](https://github.com/gregkh/linux/commit/441a820ccef9af80a9ac5a4c85b9c396e595967c) | selftests: openvswitch: add config file |
| 327240be9 | [18ae07691d43](https://github.com/gregkh/linux/commit/18ae07691d43183d270de8be9dc8e027906015d9) | sctp: validate stream count in sctp_process_strreset_inreq() |
| 594adc204 | [ff04b26794a1](https://github.com/gregkh/linux/commit/ff04b26794a16a8a879eb4fd2c02c2d6b03850e9) | sctp: fix auth_chunk_list capacity check in sctp_auth_ep_add_chunkid |
| 2c1631de1 | [9c805e592a29](https://github.com/gregkh/linux/commit/9c805e592a29be9e4e61ff1bd567da04aa8fd6f9) | rds: Fix inet6_addr_lst NULL dereference when IPv6 is disabled |
| cd542f20e | [4bf22afe53a1](https://github.com/gregkh/linux/commit/4bf22afe53a1de4b44b04cf677fd5199089cbdff) | amd-xgbe: fix MAC_AUTO_SW handling in CL37 AN |
| 616199b7d | [a007a384c9eb](https://github.com/gregkh/linux/commit/a007a384c9eb17610f53a53e2f59944c31f1565a) | wifi: mac80211: recalculate TIM when a station enters power save |
| 3cb397dca | [91957b89da99](https://github.com/gregkh/linux/commit/91957b89da995607cb654b1f9a3c126ddbaee10f) | wan: wanxl: Only reset hardware after BAR mapping |
| ab285784f | [a61b4db34a75](https://github.com/gregkh/linux/commit/a61b4db34a753bdf5c9e77a7f3d3dddd41dcfacc) | nfp: Check resource mutex allocation |
| 091a2fe86 | [5521ae71e32a](https://github.com/gregkh/linux/commit/5521ae71e32a8069ed4ca6e792179dc57bc43ab2) | rds: drop incoming messages that cross network namespace boundaries |
| a2c801c46 | [50aff80475ab](https://github.com/gregkh/linux/commit/50aff80475abd3533eef4320477037e6fcc6b56e) | net/packet: avoid fanout hook re-registration after unregister |
| ff5687819 | [a1a21995c2e1](https://github.com/gregkh/linux/commit/a1a21995c2e1cc2ca6b2226cfe4f5f018370182a) | wifi: carl9170: fix buffer overflow in rx_stream failover path |
| a00bd54e4 | [a3f42f1049ad](https://github.com/gregkh/linux/commit/a3f42f1049ad80c65560d2b078ad426c3134f78d) | wifi: carl9170: fix OOB read from off-by-two in TX status handler |
| de3297a4c | [4cde55b2feff](https://github.com/gregkh/linux/commit/4cde55b2feff9504d1f993ab80e84e7ccb62791c) | wifi: carl9170: bound memcpy length in cmd callback to prevent OOB read |
| 1417d360b | [6b47b29730de](https://github.com/gregkh/linux/commit/6b47b29730de3232b919d8362749f6814c5f2a33) | wifi: ath6kl: fix OOB read from firmware IE lengths in connect event |
| 77163fcd9 | [3a21c89215cc](https://github.com/gregkh/linux/commit/3a21c89215cc18f1a97c5e5bfd1da6d4f3d44495) | wifi: ath6kl: fix OOB read from firmware num_msg in TX complete handler |
| fdcdeb19a | [d52a13adbb8c](https://github.com/gregkh/linux/commit/d52a13adbb8ccbab99cd3bad36804e87d8b5c052) | firewire: net: Fix fragmented datagram reassembly |
| 3e5b224a7 | [7362ba0f9c96](https://github.com/gregkh/linux/commit/7362ba0f9c96ac3ad6a2ca3995bd9fc9a28a8661) | watchdog: pretimeout: Fix UAF in watchdog_unregister_governor() |
| 495d8260c | [dad9f96945d7](https://github.com/gregkh/linux/commit/dad9f96945d77ecd4708f730c06ef54dcd8cc057) | wifi: ath9k: hif_usb: don't dereference hif_dev after re-arming firmware request |
| dd2eb29d5 | [faaddd811c50](https://github.com/gregkh/linux/commit/faaddd811c5099f11a5f52e68a6b31a5898cda4f) | USB: serial: io_edgeport: cap received transmit credits |
| 9795028c0 | [fad0fd120e29](https://github.com/gregkh/linux/commit/fad0fd120e29041b3e6cdf41bb12e3184fb524a2) | USB: serial: ftdi_sio: add support for E+H FXA291 |
| 0a509648c | [b70dc75e85ba](https://github.com/gregkh/linux/commit/b70dc75e85ba968b7b76eebfe5d63000080b875b) | usb: gadget: uvc: clamp SEND_RESPONSE length to the response buffer |
| 9eaf51964 | [6b874d00c466](https://github.com/gregkh/linux/commit/6b874d00c466e73c6448a89856407fe46b2f50e4) | USB: gadget: fsl-udc: fix device name leak on probe failure |
| 576e92aae | [29a142d3e8b3](https://github.com/gregkh/linux/commit/29a142d3e8b35ebc9e0bcc78f4bc26c9b6a9ac0b) | USB: gadget: snps-udc: fix device name leak on probe failure |
| cd15d4f19 | [5650c18d93a1](https://github.com/gregkh/linux/commit/5650c18d93a1db7e27cb5a40b394747eb4686d5b) | usb: gadget: f_midi: cancel pending IN work before freeing the midi object |
| af81d3af7 | [3b4ca2e01c1d](https://github.com/gregkh/linux/commit/3b4ca2e01c1dd8c00b675b794732945f460a471b) | USB: storage: add NO_ATA_1X quirk for Longmai USB Key |
| 5d5df978b | [61a799ffd1e5](https://github.com/gregkh/linux/commit/61a799ffd1e5a4fd3702d547828b7ff3d161468e) | wifi: at76c50x-usb: avoid length underflow in at76_guess_freq() |
| 4e1914ff3 | [e0b5252a5938](https://github.com/gregkh/linux/commit/e0b5252a59383b77d1b8dbeda00b7184dd95f4d3) | sctp: fix auth_hmacs array size in struct sctp_cookie |
| 4ecaed042 | [25957f7c3dac](https://github.com/gregkh/linux/commit/25957f7c3dac3265332d766b71233e3622f17e14) | powerpc/85xx: Add fsl,ifc to common device ids |
| 885e14059 | [66c4e310ad71](https://github.com/gregkh/linux/commit/66c4e310ad71f41e41736d33dd8a1fb5eaaec7f3) | ata: sata_dwc_460ex: fix clear_interrupt_bit() clearing all pending interrupts |
| 1a4256c88 | [4fa349156043](https://github.com/gregkh/linux/commit/4fa349156043dc119721d067329714179f501749) | net/iucv: take a reference on the socket found in afiucv_hs_rcv() |
| 00901b3cd | [2a665946e040](https://github.com/gregkh/linux/commit/2a665946e0407a05a3f81bd56a08553c446498e0) | wifi: brcmfmac: initialize SDIO data work before cleanup |
| 2b0b25245 | [f3858d5b1432](https://github.com/gregkh/linux/commit/f3858d5b1432098c1936e03d6e03dd0e33facf60) | wifi: mac80211: free AP_VLAN bc_buf SKBs outside IRQ lock |
| 055291178 | [ebd6d37fa94b](https://github.com/gregkh/linux/commit/ebd6d37fa94bee929e0b4c9ca19fdf9b1dcf6cea) | wifi: p54: validate RX frame length in p54_rx_eeprom_readback() |
| ae3dcedf8 | [63c2391deefb](https://github.com/gregkh/linux/commit/63c2391deefb31e1b801b7f32bd502ca4808639b) | wifi: libertas: fix memory leak in helper_firmware_cb() |
| 068d8b9d3 | [0d388f62031d](https://github.com/gregkh/linux/commit/0d388f62031dbabcba0f44bb91b59f10e88cac17) | wifi: ipw2100: fix potential memory leak in ipw2100_pci_init_one() |
| 63fdb6bd6 | [9f0f2d2121f1](https://github.com/gregkh/linux/commit/9f0f2d2121f16d420199a82ac5bbc242269133b3) | RDMA/hns: Fix potential integer overflow in mhop hem cleanup |
| 7de7e633d | [9b3d5a6d952c](https://github.com/gregkh/linux/commit/9b3d5a6d952c38bbcf07f903cbeadefdb56b9bc9) | can: peak_usb: peak_usb_start(): fix double free of transfer buffer on URB submit error |
| 61c102fb6 | [39132f166ca8](https://github.com/gregkh/linux/commit/39132f166ca8ce00ae60d8a9068e06a60943cc4b) | can: peak_usb: add bounds check for USB channel index |
| 28c81149b | [856d6cb04e54](https://github.com/gregkh/linux/commit/856d6cb04e5407523566b075841dcd6423757d1c) | can: softing: fw_parse(): validate firmware record spans |
| b8b4d17e3 | [0293dd153f9d](https://github.com/gregkh/linux/commit/0293dd153f9dbc1ddf5dacdccc76b363bce4a8ee) | can: kvaser_usb_leaf: kvaser_usb_leaf_wait_cmd(): validate received command extents |
| a7f4caf99 | [941eaf9a6d3b](https://github.com/gregkh/linux/commit/941eaf9a6d3b33dea49f2c0a1da7546a03b6ff71) | can: kvaser_usb: kvaser_usb_hydra_get_busparams(): fix memory leak in kvaser_usb_hydra_get_busparams() |
| 9f0307361 | [bc62e843bc48](https://github.com/gregkh/linux/commit/bc62e843bc48f933da765ce47079fd992e535794) | net: openvswitch: fix skb leak on flow key update failure during ct |
| 2dc74a53c | [e1cf066244da](https://github.com/gregkh/linux/commit/e1cf066244dad576221b7123a0e5005967f25a20) | net: openvswitch: fix skb leak on flow key update failure during recirculation |
| 0dd22ce47 | [d5f8e5f6040d](https://github.com/gregkh/linux/commit/d5f8e5f6040d052d44fcbf4f31dd35145c0c8d7d) | cpufreq: powernow-k8: Fix possible memory leak in powernowk8_cpu_init() |
| 5cc154e75 | [f27f6976ea26](https://github.com/gregkh/linux/commit/f27f6976ea269219c1259a7c2f8c6dfe782540a3) | hwmon: (npcm750-pwm-fan): stop fan timer on device detach |
| 33292ed51 | [8f6f9fd93cd7](https://github.com/gregkh/linux/commit/8f6f9fd93cd7a5dd607ad5cd910476dd68fff3ed) | selftests/clone3: fix wild pointer access of getline due to missing init |
| 1111c6725 | [c22c7b735f98](https://github.com/gregkh/linux/commit/c22c7b735f9810ad276014f788f9aa5c879ec238) | tracing/filters: Fix false positive match in regex_match_full() |
| b7b1c6483 | [af421e9aed39](https://github.com/gregkh/linux/commit/af421e9aed3920c7ac88c24daa48606c7112feca) | um: vector: fix use-after-free in vector_mmsg_rx() |
| ff2214b4b | [0bb024f11d12](https://github.com/gregkh/linux/commit/0bb024f11d120abff3e8db9144a585b9d7fb8459) | powerpc/ps3: Fix map failure path in dma_ioc0_map_pages() |
| 7b62f1063 | [8e85d50ba111](https://github.com/gregkh/linux/commit/8e85d50ba1117fd446bf9a250bd8a97d48384bdc) | binfmt_misc: reject a flag character as the field delimiter |
| 43d925cd3 | [fa5990ca8fd9](https://github.com/gregkh/linux/commit/fa5990ca8fd917003e526036bcc50413edb9722c) | binfmt_misc: use exe_file_deny_write_access() for the interpreter clone |
| 8ac485cf2 | [db1856ea9196](https://github.com/gregkh/linux/commit/db1856ea9196cf6e015d12199a34c0b9313c7bfa) | binfmt_misc: restore write access when removing an entry |
| 3cec65d53 | [99a948382af8](https://github.com/gregkh/linux/commit/99a948382af8a225e2d5e54a7052158cd6281cc6) | wifi: mwifiex: use the subframe length when parsing A-MSDU TDLS frames |
| ba61b854a | [f30415929be8](https://github.com/gregkh/linux/commit/f30415929be8aeb002d557c8d3f7ab2d2188003a) | netfilter: ipset: do not update comments from kernel-side hash adds |
| 79d7e08bd | [a63d2dbaeb50](https://github.com/gregkh/linux/commit/a63d2dbaeb50a85d4c976b15a36e6b0c7113db5b) | ipvs: do not propagate one-packet flag to synced conns |
| e6118defd | [0565052b7e2f](https://github.com/gregkh/linux/commit/0565052b7e2f436b7f1541f4849da96dc0aa7a0e) | igbvf: Fix leak in TX DMA error cleanup |
| c2e322b15 | [816419dfea5c](https://github.com/gregkh/linux/commit/816419dfea5c88126f35eb7a1b429a1bf546665e) | e1000: fix memory leak in e1000_probe() |
| 87c256872 | [867621ba2030](https://github.com/gregkh/linux/commit/867621ba203027338b525af6729719c544135336) | dmaengine: qcom: bam_dma: Fix command element mask field for BAM v1.6.0+ |
| a2a640f3a | [0970274613fb](https://github.com/gregkh/linux/commit/0970274613fb463d376211450cab066d34ebfe6a) | ALSA: usb-audio: fix OOB write in snd_usbmidi_akai_output() |
| 37059be3f | [21e196884334](https://github.com/gregkh/linux/commit/21e19688433452dfbbbe6b2bb670dea6eb92f0f6) | ALSA: seq: Fix division by zero in initialize_timer() |
| 7ac767e03 | [6437033bffe8](https://github.com/gregkh/linux/commit/6437033bffe8bd2af174d139af552d90d40c7ac6) | ALSA: lx6464es: fix period byte count for 16-bit streams |
| 0b40a30b1 | [a54bf16965f8](https://github.com/gregkh/linux/commit/a54bf16965f896415c3337bc4fbb40fb11941d99) | ALSA: 6fire: Fix UAF at error handling during probe |
| d6e38d341 | [34f53d27b81a](https://github.com/gregkh/linux/commit/34f53d27b81a16a02828c8fdfa4e02badc326f17) | Bluetooth: HIDP: validate numbered report payloads |
| fb84b8331 | [8f2f62855a41](https://github.com/gregkh/linux/commit/8f2f62855a41d1730fb9e8122912bd2c8d6bed5d) | Bluetooth: mgmt: fix pending command UAF in EIR updates |
| 04fcf2d73 | [246df90b5f1a](https://github.com/gregkh/linux/commit/246df90b5f1a8a6e6abbd2f058b029558720adec) | audit: fix potential use-after-free in audit_del_rule() |
| 3ae46ea99 | [f865c143629d](https://github.com/gregkh/linux/commit/f865c143629d4094866a811dba5f329250bad486) | audit: fix potential integer overflow in audit_log_n_string() |
| ce87e7dd1 | [74b21f52c5c5](https://github.com/gregkh/linux/commit/74b21f52c5c5a71a05c0ff70e513f4f04ff28b17) | sctp: validate Adaptation Indication parameter length |
| 5341eceb7 | [015b5bcbcb62](https://github.com/gregkh/linux/commit/015b5bcbcb622b32317642be91a7f79aa5413649) | pinctrl: devicetree: don't free uninitialized dev_name on error path |
| 2f7a9241d | [ed9adac35b8f](https://github.com/gregkh/linux/commit/ed9adac35b8fac635f40e28461505e2e5b6c8fcc) | net: dsa: mt7530: error out on failed reads in ATC/VTCR command polling |
| ae8c85b6f | [93cad1f6bd1e](https://github.com/gregkh/linux/commit/93cad1f6bd1e27c75c4a5ab000c2a2fc01181ccf) | ipv6: release fib6_null_entry on subtree failure |
| 9f292d9d6 | [51b093a7ba27](https://github.com/gregkh/linux/commit/51b093a7ba27476e1f639455f005e8d2e75390e4) | net: sxgbe: check descriptor ring allocation failures |
| 2e9060975 | [c870f7e2890b](https://github.com/gregkh/linux/commit/c870f7e2890b9f78ac84515a9809cc5c183c975e) | net: sxgbe: free TX rings on RX allocation failure |
| f4dc866f4 | [b24fc8278b70](https://github.com/gregkh/linux/commit/b24fc8278b70a9d27ec801a427ab4de9b769d69a) | powerpc/boot: Fix treeboot-akebono CPU node lookup check |
| 82cafb6c3 | [43863f6575d2](https://github.com/gregkh/linux/commit/43863f6575d2211e8c5157fefb83ad0ad046aab4) | powerpc/boot: Fix treeboot-currituck CPU node lookup check |
| 351a3c816 | [c824ab65685b](https://github.com/gregkh/linux/commit/c824ab65685bb119c6c6a3a200b3428c72862d5a) | powerpc/boot: Fix simpleboot CPU node lookup check |
| dc7918a2d | [a3850231521b](https://github.com/gregkh/linux/commit/a3850231521b06bbbb18c8ebea100320c14a08be) | hwmon: (adt7470) Fix swapped PWM3 and PWM4 auto mode masks |
| 086bd7768 | [cb0b7f9c43b0](https://github.com/gregkh/linux/commit/cb0b7f9c43b0abbd422a7e4c2c85e91db429207c) | hwmon: (adt7470) Fix busy-loop and I2C flooding in update thread |
| 66bb6c83c | [98b87885de4b](https://github.com/gregkh/linux/commit/98b87885de4b7f605533a2860685f5689fce8e82) | scsi: libiscsi: Fix stale-data leak into the SCSI sense buffer |
| 43678ff5f | [a82c8a05e86f](https://github.com/gregkh/linux/commit/a82c8a05e86f3f84e09698f65b4515b5d04633f6) | assoc_array: trim the final shortcut word using the current chunk end |
| f352bad47 | [a792ce0fad61](https://github.com/gregkh/linux/commit/a792ce0fad61a70793ec565743f11d6ca534de59) | ASoC: max98090: fix missing IS_ERR() before PTR_ERR() on mclk lookup |
| f1d0141df | [317e21532e6f](https://github.com/gregkh/linux/commit/317e21532e6ffa1de026bdbce5ba98e1b70ca5c6) | ASoC: max98095: fix missing IS_ERR() before PTR_ERR() on mclk lookup |
| d8bef0878 | [ab1150115e68](https://github.com/gregkh/linux/commit/ab1150115e68a46b687eb38c1ab92782018c9f2c) | dmaengine: sun6i-dma: Fix reclaim descriptors while terminating DMA |
| 7932da35e | [295dd295e213](https://github.com/gregkh/linux/commit/295dd295e2137e10e9a5b1891d97e0f08de76f03) | net: mpls: initialize rtm_tos in mpls_getroute() |
| cb1650fe9 | [d6764992f17b](https://github.com/gregkh/linux/commit/d6764992f17b23d91ff93ce905ab53c2aa7191f0) | thunderbolt: Bound the DROM dual link port number before indexing sw->ports |
| fb6f87c22 | [beb33f8ee1ca](https://github.com/gregkh/linux/commit/beb33f8ee1ca83acddb2a5ae80f3d22ec550b4c3) | sctp: clear new_transport when removing a peer |
| 724399aaf | [8c283e7b56ad](https://github.com/gregkh/linux/commit/8c283e7b56adce00193837f3311b06662466fb21) | sctp: fix use-after-free of cached ASCONF chunk |
| ca6f25e8a | [9f2cf069a9a7](https://github.com/gregkh/linux/commit/9f2cf069a9a72a2d6b97ca8b4c70e714aac99749) | sctp: keep chunk->transport in step with the list it is queued on |
| 87e4d1278 | [f803c086399d](https://github.com/gregkh/linux/commit/f803c086399da277b5d0ff36a107d0f162751800) | ip6_tunnel: clear skb2->cb[] in ip6ip6_err() |
| 4c374aa0f | [d1ad8fb2ac6a](https://github.com/gregkh/linux/commit/d1ad8fb2ac6a1afb71dc22d9ae8efb4dda96c824) | ipv6: fix Route Information option length validation |
| 3cc03a927 | [0e243671bc7b](https://github.com/gregkh/linux/commit/0e243671bc7b8eaf00f83dd2f4367436dc0cff98) | ipv6: prevent in6_dev_get() from resurrecting inet6_dev |
| 8e12241b8 | [91542863abad](https://github.com/gregkh/linux/commit/91542863abade2fd4f2b361991f5386ad9d19c8c) | ring-buffer: Fix crash passing ERR_PTR to kthread_stop() |
| c18032f58 | [6829665d0509](https://github.com/gregkh/linux/commit/6829665d050983907b560173e49dcc6c11cb2730) | staging: rtl8723bs: validate monitor transmit frame lengths |
| 1e3658f28 | [e2fe6a0efecb](https://github.com/gregkh/linux/commit/e2fe6a0efecbef00e3ecc2db64dd5afa8c212b41) | serial: 8250_dma: Clear stale RX state on shutdown |
| 43c11a361 | [30825970339c](https://github.com/gregkh/linux/commit/30825970339c107bacaf7f61af90fcdb1f597ca1) | netfilter: ebt_nflog: pin the NFLOG backend |
| b367e1e0a | [3b9a324e646d](https://github.com/gregkh/linux/commit/3b9a324e646d3657a8d9806dfbfe4f3e4066e882) | net: remove CAP_SYS_RAWIO zero-padding in dev_validate_header |
| 2c15fc5c9 | [5d1c224dd914](https://github.com/gregkh/linux/commit/5d1c224dd914579524a183a514c12b95095d12ce) | net: openvswitch: reallocate update replies for mismatched IDs |
| ccb803395 | [90f305f2c7a3](https://github.com/gregkh/linux/commit/90f305f2c7a30257c683e13f4bf7c798eea992a0) | Input: evdev - fix information leak in evdev_pass_values() |
| 814a82dc1 | [e25d47a52693](https://github.com/gregkh/linux/commit/e25d47a526939ad44b75f778b8a7500562b84fc1) | vt: stabilize tty reference in kbd_keycode with tty_port_tty_get |
| 2c99b9725 | [c2f811314be3](https://github.com/gregkh/linux/commit/c2f811314be351d86b6ab41e9297ae80d8da6f86) | usb: atm: cxacru: properly kill rcv_urb on error in cxacru_cm() |
| 3ba0a9929 | [69ee44e1a23b](https://github.com/gregkh/linux/commit/69ee44e1a23be62318189dc4b37fa4ad94053269) | ALSA: usb-audio: fix OOB write on Type II inbound URBs |
| 54275a053 | [3abd29c61d2e](https://github.com/gregkh/linux/commit/3abd29c61d2ef37c4102cf755b18be53bb9dbea6) | Input: evdev - sanitize event type index when fetching event masks |
| 3f5134a12 | [fddb5ceaf901](https://github.com/gregkh/linux/commit/fddb5ceaf901b050ed2a1a7deeecbf97e003435a) | hwmon: (ads7828) Fix external VREF regulator handling |
| 7d1e89333 | [7700a31039cd](https://github.com/gregkh/linux/commit/7700a31039cdc6715cb6cce7e7a664ee4e945f67) | ata: pata_sl82c105: fix bridge revision use-after-free |
| 51bbf0f95 | [31a420a822ff](https://github.com/gregkh/linux/commit/31a420a822ff92e2090bd5d65efe8e34e2d6d9b8) | bpf: Check sk_state before sk_protocol in bpf_tcp_*_syncookie |
| 9ae01ce32 | [aa2e13ae8d3c](https://github.com/gregkh/linux/commit/aa2e13ae8d3cbe2c15ef4f7e971b2de0832794aa) | sctp: fix addip_serial increment on ASCONF_ACK allocation failure |
| 464acd0c0 | [d0f86fb36eb2](https://github.com/gregkh/linux/commit/d0f86fb36eb260abd10007b62c9dcc1028e03e61) | udp: fix potential use-after-free in tunnel segmentation |
| a07514ae1 | [f307a7dc3209](https://github.com/gregkh/linux/commit/f307a7dc32097c11413178fca437a10d20890bc2) | net: hisilicon: hix5hd2_gmac: remove redundant NAPI delete |
| cca313a70 | [47d7f7051253](https://github.com/gregkh/linux/commit/47d7f7051253bdc02b1d245d87e38f16d31a74df) | net/sched: cls_route: fix fastmap use-after-free on filter |
| d4c93fe8d | [ec680ea4ba1b](https://github.com/gregkh/linux/commit/ec680ea4ba1bca92a767fb7e7869758bfdd886e3) | enic: fix tx_hang_reset use-after-free on device removal |
| 747a56d09 | [683c6ba6e58e](https://github.com/gregkh/linux/commit/683c6ba6e58e6ed1037831ea97dd58d9c0e76b8d) | bonding: alb: re-check primary_is_promisc under RTNL in bond_alb_monitor |
| e518a4c10 | [8eb052f48331](https://github.com/gregkh/linux/commit/8eb052f48331474c2789d07b7f11165c323bd2f9) | ARM: npcm: Fix OF node refcount leaks in SMP setup |
| 8b26924ce | [4cbd69766b35](https://github.com/gregkh/linux/commit/4cbd69766b35a089664cadb1f613bb85f7ef77a9) | netfilter: ipset: fix list type element drift bug |
| 8de537ba0 | [45f8dffc0714](https://github.com/gregkh/linux/commit/45f8dffc0714c3ef49c83e5bba4c56a4499bd5fc) | tick: Include ktime.h and jiffies.h in linux/tick.h |
| 2f1f8c397 | [1132c3892788](https://github.com/gregkh/linux/commit/1132c38927886259c694f77cd74fc577c2216eeb) | rhashtable: fix false-positive lockdep splat on rhltable destruction |
| f5035f255 | [438f4896f78f](https://github.com/gregkh/linux/commit/438f4896f78f69ec73d5f32d2c024193f1223569) | crypto: ccm - Set rfc4309 maxauthsize from child |
| ab455f177 | [6e7566ba4739](https://github.com/gregkh/linux/commit/6e7566ba4739dd573c331adde1c96690f7a567bd) | drm/amdkfd: Add bounds check for CRAT subtype length |
| 18465738d | [9fca434208f1](https://github.com/gregkh/linux/commit/9fca434208f1f9ab977feac62df8ebb1cc7ce893) | drm/amdgpu: Reject UVD message with invalid number of h265 refs |
| b50c26af3 | [cd22349e86fa](https://github.com/gregkh/linux/commit/cd22349e86faf6e15e6c622d70c0efc57d43201e) | drm/amd/display: fix BT.2020 YCbCr output CSC matrices for DCE |
| 7c0972e55 | [587be7a17358](https://github.com/gregkh/linux/commit/587be7a17358ef8c0106775fcedae5a7bef50735) | drm/radeon: fix autosuspend cleanup during teardown |
| 8ff4a54c1 | [f64ea900e4bd](https://github.com/gregkh/linux/commit/f64ea900e4bda3055ef24a2c906f8d049cf1c3bd) | mmc: omap_hsmmc: fix busy_timeout overflow in ns conversion on 32-bit |
| c4c44c76e | [3660b98d1204](https://github.com/gregkh/linux/commit/3660b98d1204b419f6a77e9a295f148dcf38d042) | libceph: Avoid using invalid osd indices from primary_temp |
| 11a5997a3 | [fbfd76746adc](https://github.com/gregkh/linux/commit/fbfd76746adc16d64be29ff113f673b70bc3f5c2) | Input: synaptics-rmi4 - block s_input when F54 queue is busy |
| bea46ca1c | [3a046db33bb9](https://github.com/gregkh/linux/commit/3a046db33bb9f28b43a951a7a090db771dc0f8b3) | Input: atkbd - skip deactivate for Xiaomi Book Pro 14's internal keyboard |
| 794c63c17 | [732f38c36059](https://github.com/gregkh/linux/commit/732f38c36059e68ba3b4b89c56911d777fd3185c) | Input: psxpad-spi - set driver data before use |
| 9a9706ce0 | [296736076b3f](https://github.com/gregkh/linux/commit/296736076b3fd078742651c719555a488624023a) | Input: focaltech - fix array out-of-bounds in focaltech_process_rel_packet |
| dcd06471f | [6058f0fea10f](https://github.com/gregkh/linux/commit/6058f0fea10f3caf63a435677358d1b8e9325114) | Input: synaptics-rmi4 - fix F55 transmitter electrode count typo |
| 540e6dbc4 | [649c10bff5cb](https://github.com/gregkh/linux/commit/649c10bff5cb7a514bf299094833ec8c9190aac3) | powerpc/pseries: pci - logic bug |
| d0d6e9682 | [e4fe3e046524](https://github.com/gregkh/linux/commit/e4fe3e046524e5de3c04c6eef3743780cbdc231c) | ASoC: cs4265: sort the register default table |
| 08b21bd1d | [28abce951343](https://github.com/gregkh/linux/commit/28abce951343fcec26e397610868efa4e1395c3f) | HID: core: fix number/pointer type confusion on long items |
| 04610a4bb | [a13cdb19fcb2](https://github.com/gregkh/linux/commit/a13cdb19fcb223ed41bdab3bab42b98dba87e90b) | HID: core: fix OOB read of field->usage in hid_set_field() |
| f654fff0e | [c0726f0caf8c](https://github.com/gregkh/linux/commit/c0726f0caf8c6b3208552949e17d23634a2f3129) | ipv4: reject undersized MTUs in ip_do_fragment() |
| 8ebb68556 | [2e65bafdfd3a](https://github.com/gregkh/linux/commit/2e65bafdfd3a8bba972b3d17b6a57816557530fc) | nfc: nci: free destination parameters when closing a connection |
| 37bcfd556 | [ac200079db50](https://github.com/gregkh/linux/commit/ac200079db50af81e6b04d058b33ec92901d8edd) | nfc: nci: fix out-of-bounds write in nci_target_auto_activated() |
| 8b6c7410b | [78b20c8eeacd](https://github.com/gregkh/linux/commit/78b20c8eeacd2e44a2d8a4cb5316d3c521d90911) | nfc: llcp: fix OOB read and u8 offset wrap in TLV parsers |
| 31a6a653d | [55c68ac93e7d](https://github.com/gregkh/linux/commit/55c68ac93e7dacc0f5f608b9c39dd4ff48cf28e8) | nfc: llcp: bound the connect_sn TLV walk to the skb |
| 5f2f549d9 | [25519469972e](https://github.com/gregkh/linux/commit/25519469972ef57c3edb1805dabd6c5612b90211) | nfc: microread: validate target discovery payload lengths |
| 1f3863e70 | [7ad21dcfeb51](https://github.com/gregkh/linux/commit/7ad21dcfeb5181af0c3ee2608808c0c0a5283aa1) | nfc: fdp: bound the device-reported read length and fix an skb leak |
| e8d1ca455 | [344a56d7c8e0](https://github.com/gregkh/linux/commit/344a56d7c8e0f3cbaff0bcb1bcd95a1a1db24b16) | nfc: digital: clamp SENSF_RES length to the destination buffer |
| 9abe4c3ba | [409a7f12a093](https://github.com/gregkh/linux/commit/409a7f12a0933ff2c617fa814c76cef0bd1d457a) | ext4: clear error before retrying inode xattr space fallback |
| 5290b54b6 | [54b6bd40898d](https://github.com/gregkh/linux/commit/54b6bd40898de7906acb2bccc9a96d1b8e6b4323) | ext4: stop retrying saturated xattr cache entries |
| 08ecb5050 | [0cdc7dde00ec](https://github.com/gregkh/linux/commit/0cdc7dde00ec63ac714271fa8b2918d630b8da1a) | ocfs2: fix missing metadata reservation for large xattrs |
| 05c3fdd08 | [965a251f23ff](https://github.com/gregkh/linux/commit/965a251f23ff69cfb4486974d4532e9bb551c7fc) | rndis_host: add overflow check in rndis_rx_fixup() |
| ecb92e681 | [43a556b2fd43](https://github.com/gregkh/linux/commit/43a556b2fd43f2df6dded59c2e26560a27874c24) | Bluetooth: RFCOMM: take rfcomm_mutex for the deferred setup accept |
| 10ed48c55 | [d5dc1e69fd72](https://github.com/gregkh/linux/commit/d5dc1e69fd7258ea605c9952e5d5947539159ae3) | inet: frags: strip GSO state from fragments before reassembly |
| 6da07a22d | [b1e24de475bf](https://github.com/gregkh/linux/commit/b1e24de475bf2d66fffc9103f3444b783527d55a) | USB: c67x00: fix use-after-free in c67x00_add_iso_urb() |
| fa8f70466 | [d37186bd95a0](https://github.com/gregkh/linux/commit/d37186bd95a07e334447f47274a38a311dad2172) | USB: serial: spcp8x5: drop broken carrier detect support |
| 63478d372 | [885d802f544c](https://github.com/gregkh/linux/commit/885d802f544ca7bfa8f3984d94233cce715bb6b3) | USB: serial: option: fix slab OOB read in interrupt URB callback |
| 128b25a27 | [1035a8f63bae](https://github.com/gregkh/linux/commit/1035a8f63bae28e498b0e7b5ac91d749844a7158) | ALSA: usb-audio: fix OOB write in snd_usbmidi_novation_output() |
| e5c85f33b | [a29496745aa3](https://github.com/gregkh/linux/commit/a29496745aa335d97f617385809583241e118610) | usb: core: Strengthen error handling in hub_hub_status() |
| c6e3335aa | [e263e18a9e7b](https://github.com/gregkh/linux/commit/e263e18a9e7b1ff3e7301f0801c6ff87c31adfb6) | usb: core: Add lock to usb_wakeup_notification() |
| cf67e9a63 | [ba199bdaa80b](https://github.com/gregkh/linux/commit/ba199bdaa80b09a7dd92f28751de7f3dbb06c510) | crypto: atmel-tdes - use scatterlist length before DMA mapping |
| 85523db01 | [4ef04bdc0c9f](https://github.com/gregkh/linux/commit/4ef04bdc0c9f98836d1638be516f6bf1bad55f69) | crypto: qcom-rng - Allow zero as a random number |
| fab0f1bd1 | [44930446dde4](https://github.com/gregkh/linux/commit/44930446dde45a7a90fe1446fa38eb0e2c561646) | ipv6: seg6: clear IPv4 control block on IPIP decapsulation |
| a11106780 | [7bad4bda74dc](https://github.com/gregkh/linux/commit/7bad4bda74dc4713f398d3b7624ff05478e3a568) | xfrm: ah6: validate routing header segments_left |
| c4e770a54 | [00e2071f6d56](https://github.com/gregkh/linux/commit/00e2071f6d5621a5ddea311a5e6b143ae6e474af) | usb: usbtest: disable dynamic ID support |
| dfc3a0b98 | adapted | irqchip/gic-v3-its: drop the leaked cpu_node reference by hand |
| d466672d4 | adapted | ftrace: protect direct_functions with explicit preempt/RCU calls |

### Not applied

The patches left out of v7.0.1 have no matching code in this tree: x86 and
KVM/SEV, ksmbd and CIFS (both disabled), vfio-xe, PCI endpoint vNTB,
drivers that are not built (6fire, usx2y, q6apm, bnge, vc4, powerz,
mediatek-vcodec, vidtv, rtl8723bs, sm750fb, fusb302, rtw88, bcache,
can-raw, ocfs2, usb-serial option, f_hid), and code that 4.19 predates
(next_event_forced, rodata=full large leaf mapping, folios,
alloc_large_system_hash min_size, usb port disable_store, wireguard
exit_rtnl). The userfaultfd hugetlb fix needs HUGETLBFS, which is off.

v7.0.2 also carries fixes for code that does not exist here: the
authencesn and fs-writeback patches depend on 6.x internals, the four
fuse patches use the folio-era fuse API, and the f2fs discard-timeout
and rename whiteout fixes describe behaviour that 4.19 does not have.

Most of v7.0.10 to v7.0.14 touches subsystems this kernel does not
build (x86, KVM, ksmbd, CIFS, bcache, nvme, RDMA, drm/amd, rust) or
6.x-only APIs (folio, guard(), fd_file(), mnt_idmap, scoped_guard).
The commits above are the ones whose target code is present and whose
context still matches.

Two further v7.0 fixes were applied and then reverted: "net: skbuff:
preserve shared-frag marker during coalescing" and "net: Avoid
checksumming unreadable skb tail on trim". Both depend on the netmem
era skb fields (skb->unreadable, skb_frags_readable(),
SKBFL_SHARED_FRAG) that 4.19 does not have, and the bugs they fix do
not exist here.
