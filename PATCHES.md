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
