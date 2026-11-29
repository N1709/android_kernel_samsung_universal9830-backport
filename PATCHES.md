# Stable backport patches

Fixes are taken from upstream 6.18.y (`v6.18.50` to `v6.18.64`),
7.0.y (`v7.0.1` to `v7.0.14`), 7.2.y (`v7.2.1` to `v7.2.15`) and
7.3.y (`v7.3.1` to `v7.3.6`).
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

## 7.2.y

Fixes taken from upstream 7.2.y stable releases (v7.2.1 to v7.2.15).
The 7.2 sweep ran after 7.3 and skipped patches already present from
that queue, so only what was still missing was applied.

| Release | Applied | Failed | Skipped |
|---|---|---|---|
| v7.2.1 | 9 | 59 | 15 |
| v7.2.2 | 0 | 0 | 1 |
| v7.2.3 | 7 | 52 | 12 |
| v7.2.4 | 144 | 565 | 2 |
| v7.2.5 | 94 | 463 | 0 |
| v7.2.6 | 220 | 1586 | 9 |
| v7.2.7 | 84 | 646 | 6 |
| v7.2.8 | 88 | 344 | 5 |
| v7.2.9 | 82 | 366 | 9 |
| v7.2.10 | 71 | 350 | 4 |
| v7.2.11 | 31 | 249 | 4 |
| v7.2.12 | 2 | 10 | 0 |
| v7.2.13 | 44 | 185 | 2 |
| v7.2.14 | 0 | 79 | 9 |
| v7.2.15 | 1 | 10 | 1 |

### v7.2.1

| Local | Upstream | Subject |
|---|---|---|
| 3322b2a82 | [5d95286b6d6e](https://github.com/gregkh/linux/commit/5d95286b6d6e8f1d304da7522bfa6860fc017e48) | Bluetooth: MGMT: reject HCI_CMD_SYNC params_len above 255 *(reverted aa58602be)* |
| 2866d2bcd | [934b7778aa7b](https://github.com/gregkh/linux/commit/934b7778aa7b7c8f6bb073d2a73ba3674885bae0) | HID: hyperv: validate initial device info bounds |
| 9d4afc982 | [27b376b945c0](https://github.com/gregkh/linux/commit/27b376b945c0aac46fcdfcc950b14a85b874b557) | HID: nintendo: fix out-of-bounds read in joycon_ctlr_read_handler() |
| f4c09af05 | [ad8fb82b0442](https://github.com/gregkh/linux/commit/ad8fb82b04422f49530d2aa2753cc81d1c60102c) | HID: sensor: custom: Fix use-after-free in enable_sensor |
| 2b61fda6d | [d0d48d999b0e](https://github.com/gregkh/linux/commit/d0d48d999b0eee6bb176ef4e39d9be868fa80f7e) | ipv6: fix use-after-free in ip6_finish_output2() |
| d5c87033d | [95674f506c63](https://github.com/gregkh/linux/commit/95674f506c6376d6722a23144c9acd26609771ed) | nfc: llcp: reject PDUs shorter than the LLCP header |
| c7cb42fba | [5718fc62198c](https://github.com/gregkh/linux/commit/5718fc62198c38c2de5316020a90506f9e75e0bb) | nfc: pn533: purge fragmented skbs during cleanup |
| ea36466d6 | [5cdcca5d62a6](https://github.com/gregkh/linux/commit/5cdcca5d62a66eda6b774110a44cba67bc1a8d1d) | nfc: st21nfca: validate ATR_REQ length against the received frame |
| c2504c709 | [ba98d6796d12](https://github.com/gregkh/linux/commit/ba98d6796d12258e837ece065d2ecb59d76ce4ff) | nvmet-fc: fix invalid free in LS IOD error path |

### v7.2.3

| Local | Upstream | Subject |
|---|---|---|
| 25a1976dc | [c5bcb084a987](https://github.com/gregkh/linux/commit/c5bcb084a9871e5b62afb5f48b60adfa13b5d9f8) | crypto: mxs-dcp - fix source scatterlist length access |
| 2f2f597f4 | [c310a8932a31](https://github.com/gregkh/linux/commit/c310a8932a3107c9bc8f01d473e9d085f8aa9c98) | mm/swap: reject swapon() on filesystem-level encrypted files |
| 4c9f3ce9e | [6f7014237405](https://github.com/gregkh/linux/commit/6f7014237405e7f032b5c53a82d9eccf6161c291) | RDMA/rxe: Fix responder UAF on IB_QP_MAX_DEST_RD_ATOMIC modify_qp |
| 14bd93611 | [c39d0916da47](https://github.com/gregkh/linux/commit/c39d0916da47d94909391876c9e5bd429ea7b1b9) | usb: gadget: f_tcm: keep port count until LUN teardown completes |
| 89e080fb9 | [0dd68b5d01d0](https://github.com/gregkh/linux/commit/0dd68b5d01d022fc9c5e71c82a82b0a94d3d0671) | usb: usbfs: fix use-after-free of usb_device in usbdev_release() |
| 28bfc2c11 | [3e91ec3e7d80](https://github.com/gregkh/linux/commit/3e91ec3e7d80a327fb558207613c80415d3bf756) | usb: xhci: Handle USB3 port events when there is one roothub *(reverted 8ae838d1e)* |
| 41a9209ee | [c12cbf56320f](https://github.com/gregkh/linux/commit/c12cbf56320fb633484ee0ca1fb7d68d6b64b213) | xfrm: fix xfrm_state_construct() auth-trunc leak |

### v7.2.4

| Local | Upstream | Subject |
|---|---|---|
| e02faee15 | [bcfe3187412e](https://github.com/gregkh/linux/commit/bcfe3187412e342b4619efb92c945f073855ebc0) | alpha: don't leak hardware-fabricated FP exception bits to user space |
| 1a3752375 | [49672d026cc4](https://github.com/gregkh/linux/commit/49672d026cc4773608e1222b69b29fd70f41336b) | alpha: fix ieee_swcr_to_fpcr setting FPCR_DNOD unconditionally |
| cfaac953a | [3a3ac1f6c6a6](https://github.com/gregkh/linux/commit/3a3ac1f6c6a67b3803f2643584310f78301e58a8) | alpha: marvel: Fix irq_set_status_flags to use correct IRQ number |
| 1f9d570f5 | [24d68db713d6](https://github.com/gregkh/linux/commit/24d68db713d63dfe3660c56b50e887784844baea) | alpha: marvel: Fix lock ordering in init_io7_irqs() |
| ddca5cb7c | [651fb94aaf24](https://github.com/gregkh/linux/commit/651fb94aaf245430590216d497fb8b02dd73d5f9) | alpha/PCI: Fix I/O port accessor argument order in pci_legacy_write() |
| 9556d946f | [a478893b59e3](https://github.com/gregkh/linux/commit/a478893b59e36cfe7d77a76b352f2db55502e879) | ALSA: 6fire: bound the MIDI event length from the device |
| 648dcb927 | [459d3a64766f](https://github.com/gregkh/linux/commit/459d3a64766f5ca2f1886daeaf24582831a5f5ab) | ALSA: bcd2000: clear the URB pointers on disconnect |
| 3d5dd231e | [f7dcecb92ed1](https://github.com/gregkh/linux/commit/f7dcecb92ed192ff5fcf842918fb1aaea84b5bdd) | ALSA: mpu401: Check card index validity at probe |
| 8b71d70f9 | [d18a260720f8](https://github.com/gregkh/linux/commit/d18a260720f86a5f8b5fcfefc4ba2e9dd01c10f8) | ALSA: mts64: Check card index validity at probe |
| b8b7d81e4 | [3690ef20469d](https://github.com/gregkh/linux/commit/3690ef20469d5959378260e2752f2314a2572913) | ALSA: portman2x4: Check card index validity at probe |
| 18e4f9231 | [e0fb960b227f](https://github.com/gregkh/linux/commit/e0fb960b227fcdebe22e4f26c9486d60943c0424) | ALSA: serial-u16550: Check card index validity at probe |
| 0d2938c5c | [9f1e40193eef](https://github.com/gregkh/linux/commit/9f1e40193eef7f047e6b77cfb4b4cafdecd7a123) | apparmor: fix out-of-bounds write when null terminating a label vec |
| bc7004de0 | [79cce911e623](https://github.com/gregkh/linux/commit/79cce911e623c0baa0fde307ce3a434e084b881a) | ata: libata-scsi: fix DSM TRIM for sector sizes larger than 2048 bytes |
| bad0036ed | [783f0f0974c1](https://github.com/gregkh/linux/commit/783f0f0974c156aca630f4ffff248671082a098d) | audit: avoid dropping live tree ref on fsnotify rule autoremove |
| be510ccab | [980084de4d9b](https://github.com/gregkh/linux/commit/980084de4d9b25193398d89a1c0430ba3501b683) | Bluetooth: btusb: Add ASUS USB-BT540 for Realtek 8761CU |
| 1eea1c3f9 | [6f0624b4427e](https://github.com/gregkh/linux/commit/6f0624b4427e38c3bb63a951c536cf8adaee1238) | Bluetooth: btusb: Add ASUS USB-BT600 for Realtek 8761CU |
| e22c5024c | [dc6b7c771a96](https://github.com/gregkh/linux/commit/dc6b7c771a963e20aedf4a21ffa22543b9837ba8) | Bluetooth: hci_bcm: fix usage_count leak when autosuspend_delay is negative |
| d693a661d | [941929abe5fe](https://github.com/gregkh/linux/commit/941929abe5feaed672b9a52e330e547d333240c6) | Bluetooth: hci_event: clear HCI_LE_ADV only on a created connection |
| b7b9837f7 | [c7e9a8cb6918](https://github.com/gregkh/linux/commit/c7e9a8cb6918656884a0757c92465075c7555ffa) | Bluetooth: hci_intel: fix usage_count leak when autosuspend_delay is negative |
| 3e2e48563 | [a9355799343e](https://github.com/gregkh/linux/commit/a9355799343e10014f2acfd4b6844d2335ecafea) | Bluetooth: hci_uart: Fix false success return in hci_uart_setup() |
| 879d5e3ad | [759c185d0bbd](https://github.com/gregkh/linux/commit/759c185d0bbdb131357408f50b8735e04ed3caff) | Bluetooth: RFCOMM: serialize security confirmation handling |
| 57fc733fc | [d2796ffe38cb](https://github.com/gregkh/linux/commit/d2796ffe38cb4155afe0eab23636295b096c27a5) | bnx2x: fix double free in bnx2x_init_firmware() error path |
| fcb9ef599 | [68d541754d6c](https://github.com/gregkh/linux/commit/68d541754d6cd3bb98d1fd8314f57e5eb533557d) | ceph: bound xattr value length in __build_xattrs() |
| fda65e53b | [7af4c4f01305](https://github.com/gregkh/linux/commit/7af4c4f01305b0935adf6d4301b1ec407025485d) | ceph: fix UAF in __kick_flushing_caps() on cf entry freed during unlock |
| f588b1283 | [4538a287bdf5](https://github.com/gregkh/linux/commit/4538a287bdf5d0f9a379c678e5262b9f5783f547) | dm array: reject an array block whose value size is not the caller's |
| bc0540f96 | [39c5aa3bd8ec](https://github.com/gregkh/linux/commit/39c5aa3bd8ec3912d2cd0b3fe092642b0d2b0713) | dm-era: fix shadowed superblock leak on take-snap failure |
| 1743548ae | [73c37fe54cd0](https://github.com/gregkh/linux/commit/73c37fe54cd056d07461b142ab0b8b81e1ef6ad8) | dm raid1: reserve space for NUL-terminator in build_constructor_string() |
| e729f78fd | [cc87e26d9cce](https://github.com/gregkh/linux/commit/cc87e26d9cce22061dc21e51e11afef29dbbc36a) | dm-stats: fix a crash if allocation of per-cpu data fails |
| 95f0fc7d8 | [c7391ebe3316](https://github.com/gregkh/linux/commit/c7391ebe33162c7962b313caea4d8e6b0bc2a671) | dm-switch: use WRITE_ONCE() in switch_region_table_write() |
| 742b6ef42 | [95540462e630](https://github.com/gregkh/linux/commit/95540462e630edbc8504e9537d16453d6942d143) | eCryptfs: bound the packet-length peek to the user buffer |
| 992e6ab36 | [8b2ec0f56f55](https://github.com/gregkh/linux/commit/8b2ec0f56f55477f547d332526c9ae2a8fabc0a5) | ecryptfs: fix tag 11 packet exact-fit size check |
| deeac4cb0 | [779972513c2f](https://github.com/gregkh/linux/commit/779972513c2fa8c7938e54976f686091dafff22f) | ecryptfs: hold msg ctx list lock when cleaning daemon queue |
| 279f968c7 | [5babe9c177c3](https://github.com/gregkh/linux/commit/5babe9c177c364521e3e682b949c5a8c47f4a441) | ecryptfs: reject oversized encrypted_key_size in parse_tag_3_packet |
| ce0327685 | [e97bbe1b2bd8](https://github.com/gregkh/linux/commit/e97bbe1b2bd82ec2ae37ad2e4965b4d3e78bbf7f) | ecryptfs: reject too-small tag 70 packets |
| 12338bcf2 | [219644a3ad55](https://github.com/gregkh/linux/commit/219644a3ad5518217b2d62cad6d2c36a2308c949) | ecryptfs: release message context on send failure |
| b7de157a8 | [64d9183203ee](https://github.com/gregkh/linux/commit/64d9183203eebe33de6188b70a8c1e91f52885db) | fat: restore original value when fat_ent_write failed |
| a2246b1ec | [f8e43fe0f22b](https://github.com/gregkh/linux/commit/f8e43fe0f22b7137ce456e6fe3581d3098174f74) | fbdev: omapfb: panel-dsi-cm: initialize lock before registering display |
| 74148d53f | [5dc2e70dd74b](https://github.com/gregkh/linux/commit/5dc2e70dd74b1f03e2e13bfb6922111d9e0adf90) | fbdev: pvr2fb: correct user pointer annotation and sentinel initializer |
| 2269c286e | [de8db23aa7c3](https://github.com/gregkh/linux/commit/de8db23aa7c337e606fca9faf48b3ba72968597a) | fbdev: uvesafb: unregister connector callback on init failure |
| f1a803d5e | [9393f1d656a7](https://github.com/gregkh/linux/commit/9393f1d656a79693e0c123ff7bc7c5c0f708046d) | forcedeth: fix off-by-one when saving/restoring non-PCI config space |
| 0207be60e | [e9c667395ac1](https://github.com/gregkh/linux/commit/e9c667395ac1f8024f623250b32bae4c7af9caa0) | HID: picolcd: clamp eeprom debugfs read to bytes actually received |
| 7253e41e3 | [bbff0ccbff36](https://github.com/gregkh/linux/commit/bbff0ccbff360a5498075525005f6a913239a3d7) | HID: roccat: free buffered reports when destroying device |
| 0d62b9b89 | [3789d0802ddb](https://github.com/gregkh/linux/commit/3789d0802ddb4b3be04062caf4bfadd23496e9a7) | HID: sensor: custom: Fix field sysfs group cleanup on failure |
| 7f49f6a60 | [c92693f3ed09](https://github.com/gregkh/linux/commit/c92693f3ed099401d0383ef35ca1fe1e6ba033de) | HID: sensor-hub: Fix out-of-bounds write in sensor_hub_get_feature |
| d862ee6dc | [e81250ec6b69](https://github.com/gregkh/linux/commit/e81250ec6b69248b00d38c523dc6a13efaf38aab) | hsi: omap_ssi_core: fix missing DMA mask setup for SSI controller device |
| db3f7c235 | [acc52bd431e2](https://github.com/gregkh/linux/commit/acc52bd431e2d8698fae8d82a74ac45d79b62e0a) | hwmon: (max6621) fix negative temperature offset and crit readings |
| a74146969 | [24fbeb83d9b7](https://github.com/gregkh/linux/commit/24fbeb83d9b750a36da42cb835a154d80fd3d495) | hwmon: (max6621) fix temperature clamp range |
| 2ccc3355d | [2780860eddec](https://github.com/gregkh/linux/commit/2780860eddecba9ffe210bb9436eee3cf22bfcdd) | include/linux/list.h: mark list_add and __list_add as __always_inline |
| ecc9c3ec1 | [505b6d296c48](https://github.com/gregkh/linux/commit/505b6d296c486ef7d1274f279d4c43a172f63224) | ip6_gre: fix hardware header length for NBMA tunnels |
| 0bb1177df | [87f21b59ddc6](https://github.com/gregkh/linux/commit/87f21b59ddc618eff9670c174842964ad65fdade) | ip6_tunnel: use skb_cow_head() in ip6_tnl_xmit() |
| ae76b54ea | [6d920a75df9a](https://github.com/gregkh/linux/commit/6d920a75df9a83ab096b3cde7a643b656e4fdfeb) | ipmi: si: Fix NULL pointer dereference after failed registration |
| 68e73c709 | [cec0d03fe785](https://github.com/gregkh/linux/commit/cec0d03fe785380540dc1b4d07c80f67ae2ffc78) | lib/ucs2_string.c: fix out-of-bounds read in ucs2_strnlen() |
| b264f2ac0 | [3cde4a830230](https://github.com/gregkh/linux/commit/3cde4a8302301679937474a5f7a851394cc1bd11) | libceph: reject buckets with mismatched CRUSH ids |
| 8154b73fd | [037770686126](https://github.com/gregkh/linux/commit/037770686126155eafc44501312989e2837b9659) | libnvdimm/labels: Prevent integer overflow in __nd_label_validate() |
| fbce80a07 | [25f52e812168](https://github.com/gregkh/linux/commit/25f52e81216884a7444bf07a606691feb09a94e3) | mm/vmscan: report RCU-tasks quiescent states in shrink_lruvec() |
| 86619ecfc | [088eaa92fceb](https://github.com/gregkh/linux/commit/088eaa92fcebaa6b957ccf9635afdf39643a577d) | mmc: via-sdmmc: stop card-detect handling on probe failure |
| f0f695882 | [29e63b8d9fc1](https://github.com/gregkh/linux/commit/29e63b8d9fc150cc191b1c6eb7e16e1247e1b650) | mpls: reload header after pskb_may_pull() |
| 3e72c7a02 | [43b0213529c6](https://github.com/gregkh/linux/commit/43b0213529c6ae2fd4cbf8dbb9baff87a34c27d7) | net: ibm: emac: mal: fix NAPI locking |
| 5e0e67a08 | [80230a18c164](https://github.com/gregkh/linux/commit/80230a18c164a4b5bbc048fe2768b219ac17bc5a) | net/iucv: filter frames in afiucv_hs_rcv() by ingress device |
| 42142727f | [82e15be2d8b9](https://github.com/gregkh/linux/commit/82e15be2d8b9efa6fb1750528d9b6f40e6a8eea7) | net: ntb_netdev: Avoid double-accounting netif_rx() drops |
| c2a9b461a | [f9de5db270a4](https://github.com/gregkh/linux/commit/f9de5db270a4c2641de87ee558c16a9bc6eb4cd8) | net: openvswitch: fix nf_connlabels leak in ovs_ct_init |
| d3127bb4b | [b395dd319cea](https://github.com/gregkh/linux/commit/b395dd319cea422239cb45b998fb38d7e373af87) | net/smc: do not dereference an unset send buffer on the SMC-D teardown path |
| e9b245cff | [c924884743e9](https://github.com/gregkh/linux/commit/c924884743e948e25625b7fbf3ee2a9325a204a7) | net/smc: fix use-after-free in smc_rx_pipe_buf_release() |
| 904247ef6 | [1056e79fffd0](https://github.com/gregkh/linux/commit/1056e79fffd0841f43c6a1b25664b196b3caf1c6) | net: usb: qmi_wwan: add Telit Cinterion FE990D50 composition |
| 4617165a7 | [ae4c38555e81](https://github.com/gregkh/linux/commit/ae4c38555e81563b8dc5eae55ffd70f0ea97aa5a) | nfsd: clear opcnt on compound arg release to prevent OOB read |
| b2f84ad5d | [8b989aaec85e](https://github.com/gregkh/linux/commit/8b989aaec85e1293a871d602590c951fe44b8647) | nfsd: fix XDR padding calculation in ff_encode_getdeviceinfo |
| ba2b6893f | [5e2fa29d223a](https://github.com/gregkh/linux/commit/5e2fa29d223a9a1e6a948e40b109d09081d1decd) | NFSD: Prevent lock owner use-after-free during client teardown |
| c87b930e9 | [2327ba1d9546](https://github.com/gregkh/linux/commit/2327ba1d9546727a35b17888777e991f68a9b305) | nfsd: reject reclaim LOCK after RECLAIM_COMPLETE |
| eec7f09c7 | [aa0cf48a448c](https://github.com/gregkh/linux/commit/aa0cf48a448c5a9fe1a1e880899ecd589ce39e6e) | NFSD: remove flawed WARN_ON_ONCE from nfsd_mode_check |
| 93787fd21 | [45b06a75086f](https://github.com/gregkh/linux/commit/45b06a75086f331f52cbb81223a59421d43f8809) | nfsd: return NFS4ERR_NOTSUPP for unsupported netloc4 types |
| 7c532034b | [650d370cfbc6](https://github.com/gregkh/linux/commit/650d370cfbc66a96dd14d517bd704689b5bda4e5) | nfsd: set SC_STATUS_FREED in nfsd4_drop_revoked_stid for delegations |
| fdae8c075 | [45662dedb8f2](https://github.com/gregkh/linux/commit/45662dedb8f272ef7f16e69f13424c4bd0399240) | nilfs2: fix slab-out-of-bounds in nilfs_direct_propagate after truncation |
| bd150d992 | [873ce713fef5](https://github.com/gregkh/linux/commit/873ce713fef5dde0939220f04f3484ec86a16fba) | NTB: ntb_transport: Fail TX enqueue when the QP link is down |
| d91549f97 | [256496397287](https://github.com/gregkh/linux/commit/256496397287334a19ed80ec7be92bffcae76b9d) | NTB: ntb_transport: Recycle TX entries before client callbacks |
| d2d2e974f | [a4f2387db6f1](https://github.com/gregkh/linux/commit/a4f2387db6f1cc2f03abba7f3a6807ad61e26ff7) | NTB: ntb_transport: Reject oversized TX buffers |
| 21ea2ca07 | [19cac7902a8a](https://github.com/gregkh/linux/commit/19cac7902a8ab748e15f98ddaafcf5f8882be21d) | ntfs: bound the free-cluster bitmap scan to the volume |
| 7b289dc48 | [bededeaaeff4](https://github.com/gregkh/linux/commit/bededeaaeff404978a5a8e2a605a6c3017cddd3e) | nvme: zero the discard fallback page |
| 9241a8474 | [82ea9d4fc05f](https://github.com/gregkh/linux/commit/82ea9d4fc05fb7a387db547c6a7c0aa6a3719616) | ocfs2: always run deallocs on copy-on-write completion |
| e916708ec | [ea5b5609305a](https://github.com/gregkh/linux/commit/ea5b5609305a8437bc955a0834a530c12246d78f) | ocfs2: bound namelen in dlm_migrate_request_handler |
| ebd74fffc | [af09df89db9a](https://github.com/gregkh/linux/commit/af09df89db9a68a1d76df0f75667998135bc8d65) | ocfs2: cluster: don't sleep while holding o2hb_live_lock in o2hb_region_pin() |
| ebb9213ae | [a63308ab426f](https://github.com/gregkh/linux/commit/a63308ab426f3a3c7e33b02c150ea59054620261) | ocfs2: fix readdir position truncation on 32-bit kernels |
| fd9936ec6 | [bc70726ddad5](https://github.com/gregkh/linux/commit/bc70726ddad53c7e9a9a85915bf2415b0d4f42f9) | ocfs2: validate directory-index entry counts when reading metadata |
| 87b9281cb | [b54e03d9b369](https://github.com/gregkh/linux/commit/b54e03d9b3697d25f4a0063cf717d459c5e3ad94) | ocfs2: validate lengths in dlm_mig_lockres_handler |
| 6cc6a7fcb | [4ca62df6bc07](https://github.com/gregkh/linux/commit/4ca62df6bc0708947b48da3f6a712ecb8e73929c) | ocfs2: validate rl_used against rl_count in refcount block validator |
| 9fac2b305 | [5bb01c657ff9](https://github.com/gregkh/linux/commit/5bb01c657ff9fc807c2c592ca18af34c4fc3bc6f) | of: fix out-of-bounds read in of_alias_scan() stem parser |
| 8c3e9c255 | [78004e9a87f2](https://github.com/gregkh/linux/commit/78004e9a87f240df03e2f73120d291763c32e0a7) | openrisc: fix arbitrary kernel memory access via or1k_atomic syscall |
| 6aafb4250 | [0dbc2398fca3](https://github.com/gregkh/linux/commit/0dbc2398fca3bb33eda963849f865ddb1b3aa05e) | openvswitch: only skb_tx_error() a packet we are about to drop |
| befe4713a | [f574296be7f4](https://github.com/gregkh/linux/commit/f574296be7f46eb60beca851240b526df232f480) | orangefs: fix double-free of trailer_buf on readdir copy failure |
| b8b3c8251 | [d410cd5303ec](https://github.com/gregkh/linux/commit/d410cd5303ec59c7cf23dd61423752ce8e9ecb59) | orangefs: skip leading spaces before parsing client debug masks |
| 9851681a2 | [1017599755b8](https://github.com/gregkh/linux/commit/1017599755b8b578a671f8fac175bce56189d01c) | PCI/AER: Fix mapping of errors to agent & layer |
| 3ca148a7e | [ec3d987fcaf9](https://github.com/gregkh/linux/commit/ec3d987fcaf92516d13ee18c305c82281557046d) | PCI/ASPM: Avoid L0s for Realtek RTS525A |
| e6f5c8ee4 | [23d7eed59749](https://github.com/gregkh/linux/commit/23d7eed5974989de56273c964d7e510e4aad91e8) | PCI: Fix 32-bit config write in Intel PCH Root Port MPC ACS quirk |
| 23c81df90 | [4ff664a81d72](https://github.com/gregkh/linux/commit/4ff664a81d729b37f2eb65de80a670abfb61c9a0) | PCI/proc: Avoid spurious runtime PM wakeup on config space accesses |
| f997ec216 | [f82f53e75eff](https://github.com/gregkh/linux/commit/f82f53e75eff382fc8f56b73279b54f7cf5a5c65) | PCI/proc: Use file_ns_capable() when checking config space read access |
| fb8d34132 | [b14b2bab88d7](https://github.com/gregkh/linux/commit/b14b2bab88d7099ab4447560cbe4b40945e5c069) | PCI/sysfs: Avoid spurious runtime PM wakeup on config space accesses |
| ab7cd495f | [dc76258d0132](https://github.com/gregkh/linux/commit/dc76258d0132df1d831a5a29758bd448ca9c566e) | PCI/sysfs: Fix out-of-bounds read in pci_write_legacy_io() |
| a39345aa8 | [5b95212de6dc](https://github.com/gregkh/linux/commit/5b95212de6dcd7e0275cea7f894fe7226c7d9f29) | PCI/sysfs: Fix read byte order in pci_read_legacy_io() |
| 43aef4028 | [329f10d8be19](https://github.com/gregkh/linux/commit/329f10d8be193bf36af124e00b9dd6644cd71724) | platform/x86: panasonic-laptop: Fix sentinel write past pcc->sinf[] |
| 820b146dc | [ceb6ac43b0f5](https://github.com/gregkh/linux/commit/ceb6ac43b0f591722401922ceb958ce2616935e0) | power: supply: lp8727: fix use-after-free in lp8727_release_irq() |
| 156c07b9c | [6eba34732524](https://github.com/gregkh/linux/commit/6eba34732524067da2aad5ddfdfbc641ded10e9e) | power: supply: twl4030_charger: cancel workers via devm |
| a7de45274 | [bd0abfe6b013](https://github.com/gregkh/linux/commit/bd0abfe6b013aeb2a1aebc5fbc7ceeb50355bda3) | powerpc/powermac: fix OF node refcount |
| d52fb7260 | [06aa3d26327f](https://github.com/gregkh/linux/commit/06aa3d26327f24edd039ff249672fdf6f2ba5695) | qede: Fix NULL pointer dereference in TPA fragment processing |
| 35f281b66 | [5cbef379a94b](https://github.com/gregkh/linux/commit/5cbef379a94b161726c5f504598bf4791d45cedc) | rapidio: mport_cdev: fix use-after-free in dma_req_free() |
| d51b83b69 | [a7100601aa1a](https://github.com/gregkh/linux/commit/a7100601aa1a39f799a566acce10db20eaf4b7f2) | RDMA/cxgb4: Cancel reg_work before freeing device on remove |
| 145c3749b | [ecbe7d36dc2d](https://github.com/gregkh/linux/commit/ecbe7d36dc2de07e5dfbb4a8ff5b315ab43de820) | RDMA/ucma: Lock the handler in ucma_set_ib_path() |
| cccba3721 | [f9324d670ae0](https://github.com/gregkh/linux/commit/f9324d670ae0b88cbfb0aa48fcaefa5baeb8da4c) | regulator: as3722_get_regulator_dt_data: fix premature of_node_put leaving dangling of_node pointer |
| 2a4bd1c0d | [7c8cc25d8d86](https://github.com/gregkh/linux/commit/7c8cc25d8d86f9eb3979255935cfdc7d062ad746) | regulator: max8998_pmic_dt_parse_pdata: of_node_put on reg_np after ownership transferred to rdata |
| 665494080 | [e7600f5cee5d](https://github.com/gregkh/linux/commit/e7600f5cee5de14065f950807931d6e6d40fb2d7) | Revert "media: v4l2-dev: fix error handling in __video_register_device()" |
| 50a0f319c | [234b1a72e970](https://github.com/gregkh/linux/commit/234b1a72e9706fe20c08c96f4374ec8e83b934cb) | ring-buffer: Free cpu_buffer::free_page with subbuf_order *(reverted 9da740e18)* |
| d931dc25e | [786439ad5876](https://github.com/gregkh/linux/commit/786439ad58763e04b91bc2ec5f590e463939f197) | rpmsg: glink: smem: order FIFO read after availability check |
| fe02e30da | [6fb5ba2e7e43](https://github.com/gregkh/linux/commit/6fb5ba2e7e43173a3761e46f091070a8185efa14) | s390/dasd: Propagate partial completion length across ERP recovery |
| a158b351f | [63f44178f0a0](https://github.com/gregkh/linux/commit/63f44178f0a0f86060c9b576d6efab8a3ffa403e) | sctp: distinguish sequence zero from wildcard in reconf lookup |
| 5dd742697 | [03a9d10ecf71](https://github.com/gregkh/linux/commit/03a9d10ecf71f54b2af8020935f2033d4a132be5) | sctp: drop a chunk if its transport was removed |
| 7b59759c8 | [2db9bfa3e27b](https://github.com/gregkh/linux/commit/2db9bfa3e27bdea15e05ea70b56bad3d21e570ec) | sctp: fix NULL deref on untransmitted RECONF completion |
| 169bd927c | [3faf13aff243](https://github.com/gregkh/linux/commit/3faf13aff243ca9f78d08b1a2956ef5a6fc77b6e) | sctp: fix stream->outcnt underflow on duplicate RECONF responses |
| 5eb0c695b | [47e15a8d12e3](https://github.com/gregkh/linux/commit/47e15a8d12e366d0d261bcbc394394f44418938d) | sctp: stop processing a packet once its association is deleted |
| 0e9986889 | [f967455fb2a5](https://github.com/gregkh/linux/commit/f967455fb2a5a2079b9eb5823e9ccf359174bf9f) | seg6: reset IP6CB after IPv6 decapsulation |
| 5b1917e54 | [2c4e7c42d77e](https://github.com/gregkh/linux/commit/2c4e7c42d77e78ad595dbb9e4b5886b58b45d89d) | slip: fix use-after-free in sl_sync() |
| 9e4c7d9ea | [fedc88e38ce9](https://github.com/gregkh/linux/commit/fedc88e38ce979a720cd2de042578cb5df3dc8de) | smack: fix cred UAF in smack_file_send_sigiotask() |
| 016572079 | [6d45195a9626](https://github.com/gregkh/linux/commit/6d45195a9626d8aaaaed212c55638829a9c624a3) | staging: greybus: hid: fix SET_REPORT return value |
| 4d6626edf | [f42d0fda0c67](https://github.com/gregkh/linux/commit/f42d0fda0c67695db6bc704b04b7c10240805377) | SUNRPC: always drain cache_cleaner before destroying a cache_detail |
| f5bcfe8b6 | [f8870b9b75af](https://github.com/gregkh/linux/commit/f8870b9b75afb77986bc65940a231d54068ff2b1) | SUNRPC: Guard svcauth_gss_release() dispatch on rq_auth_stat |
| dcb243ce5 | [5ce1ed615973](https://github.com/gregkh/linux/commit/5ce1ed6159731a41fdd0b03eedbed4e147036a5a) | sunrpc: init gssp_lock before publishing proc entry |
| 6e55d33d1 | [2e4ce62385c1](https://github.com/gregkh/linux/commit/2e4ce62385c1b8a887c5370af058ac7b52a8eaf9) | SUNRPC: reject duplicate CREDS_VALUE options |
| e8c35e508 | [ad484748eec0](https://github.com/gregkh/linux/commit/ad484748eec0a66eac0f13ab53b3fbedb7333c91) | SUNRPC: Reject krb5 v2 wrap tokens with oversized ec field |
| 106de5fb7 | [b94f6719dcd9](https://github.com/gregkh/linux/commit/b94f6719dcd9f7a609bc5f459f85795900e77d25) | SUNRPC: Reject short RFC 4121 MIC tokens in gss_krb5_verify_mic_v2 |
| ee7806f4f | [3f491306dcb6](https://github.com/gregkh/linux/commit/3f491306dcb673ff5e78e1044ba450c58978774e) | SUNRPC: xdr_buf_trim: clamp buf->len to avoid underflow |
| 0e03e30da | [c793bbfc4a0a](https://github.com/gregkh/linux/commit/c793bbfc4a0a9f5a66978fc91559e9681748dbeb) | timer: Keep debugobjects state consistent in migrate_timer_list() |
| bab09a2c9 | [8700a4761beb](https://github.com/gregkh/linux/commit/8700a4761beb219873956666cf91776a2c61e698) | tools/compiler: match glibc 2.42 definition of __attribute_const__ |
| 41263900d | [705c4ed06433](https://github.com/gregkh/linux/commit/705c4ed0643366963547b2616d53165f2519c81f) | tpm: tpm_i2c_nuvoton: disable IRQ on wait timeout |
| 3d48932bd | [649bc7df3e5d](https://github.com/gregkh/linux/commit/649bc7df3e5d7be6f7996a95084037dbf3cad1e5) | tracing: Fix crash passing ERR_PTR to kthread_stop() |
| c035c6759 | [a5a5ed23b134](https://github.com/gregkh/linux/commit/a5a5ed23b1340ff0f32a14a7ca8585f7c4e9b2e2) | udf: Fix i_lenExtents truncation on 32-bit kernels |
| 02868bbf2 | [cac0cb07f29c](https://github.com/gregkh/linux/commit/cac0cb07f29ccfb373fd4a36c81e908ef3ce608c) | udf: reject VAT indexes equal to the entry count |
| 0ef2312e7 | [bf1e90189a98](https://github.com/gregkh/linux/commit/bf1e90189a98ca4a824fd64b4f3c6043d13c98ea) | usb: dwc2: gadget: Exit partial power down state when changing USB pull-up |
| 4b3316c7c | [569dd7e5dcff](https://github.com/gregkh/linux/commit/569dd7e5dcffe1e1c6b26ca2cd3be57eb433e082) | usb: gadget: f_fs: Prevent deadlock during ep0 read loop |
| 209bcf60e | [9dbf74f4022f](https://github.com/gregkh/linux/commit/9dbf74f4022f80f7669d2b3c22c5deb46c1b5674) | usb: gadget: f_tcm: fix deadlock in usbg_make_tpg() |
| 682f49db4 | [886338ea7d40](https://github.com/gregkh/linux/commit/886338ea7d40e4ba5123c58204d7f7e53d825825) | usb: gadget: snps_udc_plat: clean up PHY on probe deferral |
| ecfcb57e0 | [80574c40598a](https://github.com/gregkh/linux/commit/80574c40598aedbc1751c528e414d7e224bc6313) | USB: phy: fsl-usb: fix missing static keywords |
| 1b9b0c811 | [169ae5e65e5a](https://github.com/gregkh/linux/commit/169ae5e65e5aaf213b6a578f6478a9fd2e523606) | w1: ds28e17: reject an oversize length on an I2C block read |
| d7586fc7c | [3bbd05723d15](https://github.com/gregkh/linux/commit/3bbd05723d15dd06f0560bcd94fbf9a91b5f5613) | wifi: ath6kl: clamp assoc request/response lengths before subtracting IE offsets |
| d26e4070e | [0d10db8e94fc](https://github.com/gregkh/linux/commit/0d10db8e94fcb23a799789aaa696b4d8f937e207) | wifi: brcmfmac: Fix memory leak in brcmf_sdio_read_control() |
| 5247af0ad | [ef06882c7d8a](https://github.com/gregkh/linux/commit/ef06882c7d8a7400b67d0d003b1008093dd589ed) | wifi: mwifiex: Detach sync cmd buffer on interrupted wait |
| e32ef5763 | [799b5f45cb81](https://github.com/gregkh/linux/commit/799b5f45cb8194ebd06c9c89e0afdad5bedd2cc5) | wifi: rtl818x: initialize eeprom_93cx6 struct to zero |
| f38b7600e | [1fe104b048d7](https://github.com/gregkh/linux/commit/1fe104b048d77d6cb25bd938e6a67450fb50e61d) | x86/insn-eval: Move assign_register() out of KVM as insn_assign_reg() |

### v7.2.5

| Local | Upstream | Subject |
|---|---|---|
| 0e21d74aa | [acac7b5e0734](https://github.com/gregkh/linux/commit/acac7b5e07349a9d10d78873afb4b93cd1dc721f) | ALSA: pcm: Fix race between non-atomic ops and trigger-start |
| 0b1598c73 | [f4a23e17d84f](https://github.com/gregkh/linux/commit/f4a23e17d84fd2a152d9e12369761934e1af0ee8) | ALSA: rawmidi: Return the error from snd_rawmidi_input_params() |
| 03cfe8cbc | [e4637ce34607](https://github.com/gregkh/linux/commit/e4637ce34607f1733a34a57294966d26b263e626) | ALSA: usb-audio: fix OOB write in snd_usbmidi_us122l_output() |
| 5b9686f51 | [e074c12c428c](https://github.com/gregkh/linux/commit/e074c12c428c633e079154301207a6079a208583) | ASoC: cs35l33: drain threaded IRQ before runtime suspend |
| e30d6b868 | [4105a4c0678b](https://github.com/gregkh/linux/commit/4105a4c0678b2808fc8046b60321b4f1cc7dae75) | ASoC: cs35l34: drain threaded IRQ before runtime suspend |
| a83f4a5fa | [3a89ddcf0c3d](https://github.com/gregkh/linux/commit/3a89ddcf0c3d9a068631e8c24d5c9e81d1e6512a) | ASoC: fsl: mpc5200-i2s: Free DMA resources on probe failure |
| 10dc13016 | [016f29997ebd](https://github.com/gregkh/linux/commit/016f29997ebd29d6ab59c8162ce0e7f73bd1e517) | AsoC: intel: sst: fix PCI device reference leak on probe failure |
| 45f887194 | [5c4cf173b7eb](https://github.com/gregkh/linux/commit/5c4cf173b7eba9bd1e8824b75380412cae2e026b) | ASoC: max9860: sort the register default table |
| 0e2e18ac7 | [d4d0e6e2355a](https://github.com/gregkh/linux/commit/d4d0e6e2355a6fe6517e5a0c3d9a0b8ab073b0b6) | ASoC: ml26124: sort the register default table |
| d0782a5e6 | [6a147d177819](https://github.com/gregkh/linux/commit/6a147d177819b0d831831d19fbb9c23f08a03734) | ASoC: rt274: sort the register default table |
| bbbc0f46f | [c30771968b53](https://github.com/gregkh/linux/commit/c30771968b5355617843a0ddfa0b9dcbcfd3ea84) | ASoC: rt286: sort the register default table |
| 6f9581f80 | [aa4c472b0f4a](https://github.com/gregkh/linux/commit/aa4c472b0f4a469c2e4599406fa4cff9de3e02bd) | ASoC: rt298: sort the register default table |
| 5deb686a6 | [437fbdeb6069](https://github.com/gregkh/linux/commit/437fbdeb60693b8f2e8250d44d29e513a95df298) | ASoC: sgtl5000: sort the register default table |
| 45c5af2c1 | [bbd73fb224ca](https://github.com/gregkh/linux/commit/bbd73fb224caa1badfe2aa338fe9c9dcf40a6e96) | ASoC: sti-sas: sort the register default table |
| b2aa2f567 | [1cc0cb62d306](https://github.com/gregkh/linux/commit/1cc0cb62d306bb7c42e3d4649863df7c279ac850) | ASoC: tas2552: sort the register default table |
| 5b6029dad | [dc3565a4ae53](https://github.com/gregkh/linux/commit/dc3565a4ae538e584e5e63b3b3cd1eaf502593c1) | ata: ahci: work around lost interrupts on Marvell 88SE61xx |
| 418e9c9cf | [8d128c932bce](https://github.com/gregkh/linux/commit/8d128c932bced74e3b1625ba3d7c78ef122a88a7) | batman-adv: bla: fix freeing of claims on meshif deletion |
| b59f33aab | [89f3502ff687](https://github.com/gregkh/linux/commit/89f3502ff6878798be96461b2eebd64ba3c3874c) | batman-adv: bla: prevent CRC corruptions after claim flush |
| c45941372 | [ad46c907d7d9](https://github.com/gregkh/linux/commit/ad46c907d7d9975a285c1e89a4adde652eaa93f5) | batman-adv: fix stale receive device on merged fragments |
| aa7434267 | [f63aecdb45e9](https://github.com/gregkh/linux/commit/f63aecdb45e9dd19c340fd62df698374d95b9024) | clk: mediatek: mt8196: Select REGMAP_MMIO for vlpckgen |
| 3f95ffb9e | [c5339edc6abb](https://github.com/gregkh/linux/commit/c5339edc6abb601ea10df910ea0b1592fa1016f3) | clk: qcom: gcc-msm8916: Fix enable_reg for gcc_blsp1_sleep_clk |
| daf8c06d4 | [44b43ec132f1](https://github.com/gregkh/linux/commit/44b43ec132f1cf3275ecc182d0c82f50c3c4c3d5) | dm: fix resume-vs-remove race |
| e82fa9d88 | [4f40873f8a41](https://github.com/gregkh/linux/commit/4f40873f8a4107df2b9c8e68c947c4fd0cd519d2) | drm/amd/display: avoid divide-by-zero in __is_lut_linear() |
| 9aa194b3a | [d6e16df7df4d](https://github.com/gregkh/linux/commit/d6e16df7df4d2c39e2b04b355d0434fb90e2d62c) | drm/amdgpu: use AMDGPU_GPU_PAGE_SHIFT instead of PAGE_SHIFT |
| a053beca6 | [09b195a7bb23](https://github.com/gregkh/linux/commit/09b195a7bb23df56269cd2a95d01ba3a5533af13) | drm/bridge: dw-hdmi: fix i2c adapter leak on probe failure |
| 73bd77520 | [eb197f7d60f0](https://github.com/gregkh/linux/commit/eb197f7d60f00d0f5b1b3505dfc86a7e36045a3e) | drm: fix race between partial drm_dev_register() failure and ioctl |
| a3cd54818 | [0e682e136c46](https://github.com/gregkh/linux/commit/0e682e136c466ae37c62f18099f591c096260ee0) | drm/hibmc: Fix list of formats on the primary plane |
| e0674cf9d | [f7a56ff6240e](https://github.com/gregkh/linux/commit/f7a56ff6240e6fd0cb36a3c0a911a1cd54789ce2) | drm/sun4i: fix refcount leak in sun4i_backend_init_sat() |
| b9f281bc9 | [1b4db09b7f10](https://github.com/gregkh/linux/commit/1b4db09b7f10895dc1a0bc32704c7de05188fb1d) | f2fs: fix to avoid move_range and defragment on device_alias file *(reverted c0e11e9be)* |
| 7c7581b39 | [28c1ef094e7c](https://github.com/gregkh/linux/commit/28c1ef094e7c86977d9bf570dc0362fc54e36437) | f2fs: reject overlapping move range after len expansion *(reverted e0d53b312)* |
| c7c131790 | [a2c73a7a677a](https://github.com/gregkh/linux/commit/a2c73a7a677afdaa8b16d775188f9ef5cfbfd8b2) | f2fs: return symlink writeback errors |
| 158219424 | [4956993bb3be](https://github.com/gregkh/linux/commit/4956993bb3befdf791d71a4952d8d13bcfd44c7b) | HID: rmi: fix OOB access with undersized RMI reports |
| b766e183e | [a8e04f3f894c](https://github.com/gregkh/linux/commit/a8e04f3f894ccb52cfcd7e60125a9f35da4a616d) | HID: wacom: validate report length in wacom_intuos_pro2_bt_irq |
| bf0eb10bf | [b15b548d52b4](https://github.com/gregkh/linux/commit/b15b548d52b43ba8ac4652bc2c7244a8dd1e9622) | i2c: core: fix debugfs UAF on adapter removal |
| 9a157b10d | [62edb8ca0aa4](https://github.com/gregkh/linux/commit/62edb8ca0aa44517cc23cfa26cd8a51f15ea92fe) | i2c: mux: demux-pinctrl: fix OF node leak on kstrdup failure |
| 0e4517791 | [385c7af4e3b9](https://github.com/gregkh/linux/commit/385c7af4e3b95d0769fd211831674e83b16a2ebf) | i2c: mux: Fix channel node leak on adapter add failure |
| 76c507405 | [b7c969d0d445](https://github.com/gregkh/linux/commit/b7c969d0d445c415b8e9f32627d7e8f092c7e916) | iio: adc: max14001: add missing 'select REGMAP' to Kconfig |
| d1ca315ad | [947f1079074a](https://github.com/gregkh/linux/commit/947f1079074a260ba200419d5cba6b8549d5ac0c) | iio: adc: max34408: add missing 'select REGMAP_I2C' to Kconfig |
| 7a0330d49 | [a130404ce0b6](https://github.com/gregkh/linux/commit/a130404ce0b69ca1438126bd81c1985d3b4d2e6f) | iio: dac: m62332: Fix regulator reference count imbalance |
| e156ae8a9 | [739aac87638f](https://github.com/gregkh/linux/commit/739aac87638f06fcf851df41ecd52d30ab7b0570) | iio: dac: mcp47feb02: add missing 'select REGMAP_I2C' to Kconfig |
| db4303deb | [06fab97602fe](https://github.com/gregkh/linux/commit/06fab97602fe400bea843176f485bbac07a668e2) | iio: gyro: mpu3050: fix sign of raw angular velocity readings |
| 00aa2e50a | [8756acd30919](https://github.com/gregkh/linux/commit/8756acd30919a3e9f547ea4a1d4b7f7895f4d340) | iio: light: cm32181: return zero after writing calibscale |
| 15135ca3c | [967d066f5334](https://github.com/gregkh/linux/commit/967d066f5334740f656577bc51c381a1bb707b61) | iio: temperature: hid-sensor-temperature: switch to non-devm iio_device_register() |
| 24f18a61a | [121ea1de927c](https://github.com/gregkh/linux/commit/121ea1de927c8b9bfdf53c31cad27b86d5de0293) | KVM: s390: Fix memory leak in guest debug handling |
| 7341d1275 | [aa9c8e8baf1e](https://github.com/gregkh/linux/commit/aa9c8e8baf1e765fa65b93212522c636f25d846f) | KVM: s390: Fix old_data leak in guest debug error path |
| 289a89e3a | [e7f698b09d4a](https://github.com/gregkh/linux/commit/e7f698b09d4a7c36b299acf680fc50fe868e2bcd) | KVM: s390: Free guest debug data on vcpu destroy |
| 3581b7810 | [c44d36d8e650](https://github.com/gregkh/linux/commit/c44d36d8e6501c4934412d9014e5e02da9efdb8f) | KVM: s390: Restore sigset on error path |
| 0db50dd1a | [a4e482def853](https://github.com/gregkh/linux/commit/a4e482def8533ebace517d9f67f1465841b1f982) | KVM: s390: Take srcu when importing watchpoint data |
| fd8a511a0 | [b239410c7653](https://github.com/gregkh/linux/commit/b239410c7653ff6781d4cf1d63cfc52a1bb71788) | KVM: s390: Zero initialize irq in reinject_machine_check |
| 07de6594a | [0ca49fbd2883](https://github.com/gregkh/linux/commit/0ca49fbd2883cd53d32d85b50feef17fa04d0fbf) | KVM: x86: hyper-v: Clamp stimer deadline to avoid livelock |
| d6872a106 | [2f378dc45e68](https://github.com/gregkh/linux/commit/2f378dc45e685fc825d2dd08e7864666d6fcc009) | media: airspy: use vb2_video_unregister_device() on disconnect to fix NULL deref |
| c83a85712 | [3a7d6b9c4cb5](https://github.com/gregkh/linux/commit/3a7d6b9c4cb5ac18cbd3f1c7f8c7b159c42ba0b1) | media: cobalt: Avoid freeing ALSA private data twice |
| 4abbe28e1 | [4e143d662ca9](https://github.com/gregkh/linux/commit/4e143d662ca94888b494b2427fc9e34494eb933a) | media: cx23885: cancel NetUP CI work before teardown |
| 38a73ab96 | [95f76f51937f](https://github.com/gregkh/linux/commit/95f76f51937fdfb0fc1e14cae606b1ef574a56f3) | media: em28xx: defer audio-only extension registration |
| 576f2403d | [826915b6b65e](https://github.com/gregkh/linux/commit/826915b6b65e2d3251e7248ea54289a22d748c84) | media: em28xx: fix use-after-free of dev_next->devlist on disconnect |
| e4e2e9ecc | [1bd456afeb8a](https://github.com/gregkh/linux/commit/1bd456afeb8a515137e567967069fce6f8fcd23e) | media: go7007: defer the ALSA v4l2 put until card release |
| 56184603a | [5d1b3dea5a44](https://github.com/gregkh/linux/commit/5d1b3dea5a44124bab6c14a2d71b977dabed54e7) | media: i2c: ov7740: fix use-after-destroy in remove |
| cde8c03eb | [fe50cdaebf12](https://github.com/gregkh/linux/commit/fe50cdaebf12cd32ff9a44d92bfd6fbc2300dbd4) | media: rtl2832_sdr: release URBs and stream buffers on start_streaming() failure |
| 1a5daa254 | [dabb047c6266](https://github.com/gregkh/linux/commit/dabb047c62668f280998e29117c55e41aabac336) | media: rtl2832_sdr: use vb2_video_unregister_device() on remove to fix DMA leak |
| 935f52ec9 | [e504cc888f42](https://github.com/gregkh/linux/commit/e504cc888f42999dd76b6a43788c422610f2aad2) | media: s2255: bound JPEG frame size before copying into the buffer |
| ea8419238 | [330f2936ab76](https://github.com/gregkh/linux/commit/330f2936ab768c7215322a476f033143e8891d28) | media: s2255: check firmware size before reading trailing marker |
| 03bbe0698 | [6dd8e257f7ca](https://github.com/gregkh/linux/commit/6dd8e257f7cafda7fbf10d81b3c55c9bba4825f4) | media: tda18250: fix possible integer overflow |
| c1b16d938 | [a6e86efd7f85](https://github.com/gregkh/linux/commit/a6e86efd7f85e519bf48417f41923f8bd51f1597) | media: v4l2-fwnode: Fix fwnode leak in v4l2_fwnode_parse_link |
| e952852bc | [956e7da12c11](https://github.com/gregkh/linux/commit/956e7da12c114f13c63d126ab1d79c3b6a819060) | mtd: mtdoops: free page bitmap when the backing MTD is removed |
| 8daa90c4a | [8ece90615012](https://github.com/gregkh/linux/commit/8ece906150128d5ec2462aabcc978c568433eca4) | net: skbuff: don't skb_tx_error() the source skb in skb_zerocopy() |
| 5b0f11c5d | [2330b788d732](https://github.com/gregkh/linux/commit/2330b788d732f43668b965b3105b37ceb276dfea) | NFSD: Prevent client use-after-free during close_lru reaping |
| 30f5baae0 | [6a1f2e5ed926](https://github.com/gregkh/linux/commit/6a1f2e5ed9267ca19187038ac635393c165213ac) | nvdimm/btt: reject an arena whose nfree is below the lane count |
| c04ff187d | [8b585431a16c](https://github.com/gregkh/linux/commit/8b585431a16cfb9d8f2955a9fa0787ce3dceb3c2) | parisc: eisa: Fix infinite loop when parsing invalid IRQ value |
| 1de3de5ff | [04cf68c9a76e](https://github.com/gregkh/linux/commit/04cf68c9a76e3c6b67ad056a66a14923abf85925) | parisc: Fix alignment of asm statements in head.S |
| aa08c610f | [e67091609cf8](https://github.com/gregkh/linux/commit/e67091609cf85962f64391c1b0f93d4cbfcd4e22) | Revert "irqchip/mbigen: Fix mbigen node address layout" |
| 0867ec770 | [3f92a6454516](https://github.com/gregkh/linux/commit/3f92a64545165bdbb36dee8fa35626b295463313) | scsi: pm8001: Use rollback index when freeing MSI-X vectors |
| 2b4fc3387 | [bb45bc4bd53c](https://github.com/gregkh/linux/commit/bb45bc4bd53c95a7bf6f782577b5ede94c0f8aa8) | scsi: qla2xxx: Avoid double completion in async IOCB timeout |
| 5a64340e1 | [deb8abde83a7](https://github.com/gregkh/linux/commit/deb8abde83a799d2501f3977f6d6051000253f5e) | scsi: qla2xxx: Avoid req_q_map double-read in qla2x00_error_entry() |
| 8b00e5fc0 | [0918ee2c0eeb](https://github.com/gregkh/linux/commit/0918ee2c0eeb4d7f45b82b3dc11e65c2d9b7ad59) | scsi: qla2xxx: Bound i2c->length in I2C bsg handlers |
| 5794d2e84 | [de62cf265dbe](https://github.com/gregkh/linux/commit/de62cf265dbe309f34f144a6cdbca9240317727e) | scsi: qla2xxx: Bound image count in qla2x00_update_fru_versions() |
| b160a952e | [ca6d880d6c70](https://github.com/gregkh/linux/commit/ca6d880d6c70cb7946e7b3e05d7285f271b6d99e) | scsi: qla2xxx: Bound rsp_info_len to avoid OOB sense-data read |
| 52c92882f | [9101c51649f5](https://github.com/gregkh/linux/commit/9101c51649f5b6773a97bf5271785c948589ea1d) | scsi: qla2xxx: Check entry_status in qla24xx_modify_vp_config() |
| 0fede8047 | [ebfd35c64433](https://github.com/gregkh/linux/commit/ebfd35c64433821bd5619a6d07ccc2df8b5b1de3) | scsi: qla2xxx: Clamp MSI-X derived queue counts to avoid truncation |
| aa9e018f4 | [33d102102d92](https://github.com/gregkh/linux/commit/33d102102d925357c5fd172dd6672a27d74b3215) | scsi: qla2xxx: Fix cs84xx use-after-free on host teardown |
| e517076a1 | [eb137255fd7a](https://github.com/gregkh/linux/commit/eb137255fd7aa834c4d639ae7b5e9e8ecf3a4fb2) | scsi: qla2xxx: Fix Name Server logout detection on FWI2 adapters |
| bce9b903b | [793cedee296f](https://github.com/gregkh/linux/commit/793cedee296fd819bfadc2a7ec4d52faf9c09a0a) | scsi: qla2xxx: Hold vport reference in qla24xx_report_id_acquisition() |
| d5a3df2ee | [0f41d07d72f2](https://github.com/gregkh/linux/commit/0f41d07d72f2245208c45374ca8d0a1846cad667) | scsi: qla2xxx: Reject non-SCSI SRB on status IOCB fast path |
| d9296ddd6 | [f606ed93de0c](https://github.com/gregkh/linux/commit/f606ed93de0c4f1e7e3618779e9fad731455314a) | scsi: qla2xxx: Serialize flash version read in reset handler |
| a3a41705e | [7c4f3f50d83a](https://github.com/gregkh/linux/commit/7c4f3f50d83af4545efaa99b3d0d46fb8d52031e) | scsi: qla2xxx: Use coherent DMA buffer for D_Port diagnostics |
| c6fc5424c | [b93d3bb3afe1](https://github.com/gregkh/linux/commit/b93d3bb3afe1b44489927de1eb4e66e8536a5935) | scsi: qla2xxx: Zero-init bsg stack buffers to avoid info leak |
| 7fc4bf123 | [9efaa782845b](https://github.com/gregkh/linux/commit/9efaa782845b4d5fb3e01242be0d06ebc7428d8f) | scsi: qla2xxx: Zero mailbox struct in qla2x00_get_firmware_state() |
| d6ac3b675 | [f4825922d2fb](https://github.com/gregkh/linux/commit/f4825922d2fb371e2b969697d792077f1b62b62c) | scsi: target: iscsi: Reserve a terminator byte for the login payload |
| 8c31d1542 | [ff917923f4fb](https://github.com/gregkh/linux/commit/ff917923f4fb9c83717ba135ee47d7e4c1567bb7) | staging: rtl8723bs: fix OOB read in rtw_action_frame_parse() |
| 7c799be2c | [f2951ebd15c3](https://github.com/gregkh/linux/commit/f2951ebd15c36a1ea4820a7f0cbb0b5f1c028b73) | tracing: Take trace_array reference when opening options file |
| 52b02583f | [9f6f095beec8](https://github.com/gregkh/linux/commit/9f6f095beec82a80daa666a3b2186a5b95841e9a) | usb: f_mass_storage: Bump local buffer size in fsg_common_create_luns() |
| dfc7dd178 | [dd0eed9e165b](https://github.com/gregkh/linux/commit/dd0eed9e165b1a6292f49e622e3dd0b7d99b106d) | USB: gadget: fix NULL pointer dereference in gadget_dev_ioctl() |
| fbf046d15 | [6e74ac5c596f](https://github.com/gregkh/linux/commit/6e74ac5c596fd246e37eadfc354567179ccbe9aa) | usb: gadget: fix null pointer dereference in usb_put_function_instance() |
| d417b7fdc | [2430eb81e441](https://github.com/gregkh/linux/commit/2430eb81e44111b30eeb5273bbcf8b24ca517ef9) | usb: image: mdc800: change kmalloc() to kzalloc() |
| f8576d461 | [445fc368c6bc](https://github.com/gregkh/linux/commit/445fc368c6bc73eff0aeb3818cf5f355facfbb16) | usb-storage: ene_ub6250: fix race between scan work and probe |

### v7.2.6

| Local | Upstream | Subject |
|---|---|---|
| 262e67eac | [cb7643b78d35](https://github.com/gregkh/linux/commit/cb7643b78d35392f0f434774d78b4c77b80f677f) | 8139cp: fix Rx and Tx not being disabled in cp_suspend |
| 049c47f10 | [8a742141f7ab](https://github.com/gregkh/linux/commit/8a742141f7ab84975aa758b775567ef4740ef0cf) | ACPI: PCI: Clear driver_data on all paths that free the acpi_pci_root |
| 6c54f3a31 | [06f32dd67e6b](https://github.com/gregkh/linux/commit/06f32dd67e6b23a05bef0d8183c5335af91c0c3b) | ACPI: processor: Unregister cpufreq notifier on init failure |
| 0e3c27eec | [2c50ffdc73f3](https://github.com/gregkh/linux/commit/2c50ffdc73f3a70d745d249f509fc290754121e6) | ACPI: processor: validate MADT IOAPIC entry bounds |
| 85929b53d | [cc15c329663e](https://github.com/gregkh/linux/commit/cc15c329663e3ef1aeed0b68e49a5d5ce4ae0d5c) | ALSA: hpi: Check transport errors during HPI6000 adapter |
| 8305776ea | [cd3447e1b642](https://github.com/gregkh/linux/commit/cd3447e1b6425efd1704ed07f1f245c842927eb0) | ALSA: via82xx: Remove unreachable branch in snd_via686_pcm_pointer() |
| c370639b0 | [936407c3563a](https://github.com/gregkh/linux/commit/936407c3563ac745cbbb9953c0cf2472128a22f4) | ARM: imx: fix device_node refcount leak in imx_src_init() |
| 7d03f6df2 | [7acac0cabaac](https://github.com/gregkh/linux/commit/7acac0cabaac6967e1f987bfedd4418204c813a7) | ARM: tegra: Fix OF node reference leaks in IRQ init |
| 0e61d1356 | [5eaec4cf41a8](https://github.com/gregkh/linux/commit/5eaec4cf41a8f5ac1a0c69a607cdc5035a797f73) | arm64: Disable KCSAN instrumentation in delay.o |
| c4738bf3d | [684bde100117](https://github.com/gregkh/linux/commit/684bde100117931f4c51c644a95f42f2dab041bc) | arm64: hibernate: mask DAIF before restoring hibernated kernel |
| 875be99d7 | [88b839ce497c](https://github.com/gregkh/linux/commit/88b839ce497ccb1ff92f7ae742c78dd2937ba572) | arm64: ptrace: Keep 'orig_x0' in-sync with x0 on syscall entry *(reverted 59059d5e8)* |
| 8c1530772 | [14511c9b54ce](https://github.com/gregkh/linux/commit/14511c9b54ceeeef487409d73947c89ee8563590) | ASoC: dapm: Fix off-by-one check on the second enum channel |
| 6a6240f12 | [72cc574aa379](https://github.com/gregkh/linux/commit/72cc574aa3791aa4f05d247b4e884cdbd135819a) | ASoC: fix unmet dependencies on PPC_BESTCOMM and SND_SOC_AC97_BUS |
| a341aa90d | [0286324da660](https://github.com/gregkh/linux/commit/0286324da660875dc504fd65b3be87e9c8b9a547) | ASoC: fsl-asoc-card: defer probe when the CPU DAI device is not ready |
| 624ded02a | [6ec64d757af9](https://github.com/gregkh/linux/commit/6ec64d757af9b75a3c64f9f7dad76bdc1efc06ca) | ASoC: pxa: Use devm_clk_get_optional() for extclk clock |
| 145088afa | [e6de568d3eda](https://github.com/gregkh/linux/commit/e6de568d3eda3e3c01c868fabd7a9535d5ee4a73) | batman-adv: dat: atomically update mac addresses |
| 37a470eff | [5e9220389920](https://github.com/gregkh/linux/commit/5e9220389920f33b6a804d50c548cd0cd1b04634) | blk-cgroup: skip dying blkg in blkcg_activate_policy() |
| 19510c987 | [9d617828cfc4](https://github.com/gregkh/linux/commit/9d617828cfc4d9a4d385daa2cd61f9db0592c53f) | block/blk-stat: drain per-cpu callback stats over possible CPUs |
| e18ba2b82 | [68940f841d01](https://github.com/gregkh/linux/commit/68940f841d013192086a0f6d7cfbac2cd079e228) | block: mtip32xx: synchronize ioctls with device removal |
| 91901468c | [d4bfa78fd679](https://github.com/gregkh/linux/commit/d4bfa78fd67929b62b02013c107973e0c5b7aa9a) | Bluetooth: L2CAP: reject accept queue add unless BT_LISTEN |
| 0a3e578a0 | [44c98fd082ea](https://github.com/gregkh/linux/commit/44c98fd082eafd49d55a8a4077ff488175b2fe24) | Bluetooth: RFCOMM: Validate MTU in rfcomm_apply_pn() to prevent |
| 5a39d2561 | [8ccc9bf9afee](https://github.com/gregkh/linux/commit/8ccc9bf9afeeb46a437081c07154fbf5964682b2) | bonding: initialize err for empty target lists |
| b4d9975f0 | [6ff5b56a50c5](https://github.com/gregkh/linux/commit/6ff5b56a50c5351aeeb180e34327736576c038fa) | bpf: Fix pending_pos walk on 32-bit ring position wrap |
| b196a33cd | [5c5997836381](https://github.com/gregkh/linux/commit/5c5997836381010fc5907b36bc17d3b19407e933) | bpf: Fix potential UAF in bpf_netns_link_update_prog |
| a96137085 | [36ffa86c42f9](https://github.com/gregkh/linux/commit/36ffa86c42f91c8a57071e024afc4ffb51a8958f) | bpf: Fix security_bpf_map_create error handling |
| 287d2d4db | [92863e678070](https://github.com/gregkh/linux/commit/92863e678070f57c17c868e4bfa2441a5c61ad2b) | bpf: Fix vmlinux BTF prep race in bpf_get_btf_vmlinux |
| eb19b1fd3 | [3513ea9dab6c](https://github.com/gregkh/linux/commit/3513ea9dab6c1a3d2dc8e6160c41f690206948b6) | bpf: Sync tail_call_reachable with callee state on entry |
| 2fb283aba | [6342de0aed21](https://github.com/gregkh/linux/commit/6342de0aed216b6df460b492ddb532b3e0ed16f1) | bus: ti-sysc: Fix /chosen node reference leak |
| fc0fdd040 | [d2a8d446a09c](https://github.com/gregkh/linux/commit/d2a8d446a09c74c8ddfe108b50dd791c889983fc) | ceph: revalidate ki_pos for O_APPEND writes after cap acquisition |
| 7bc80a9a4 | [e7e12b4cc0f0](https://github.com/gregkh/linux/commit/e7e12b4cc0f0c3a2782aea084d4215e23f5512b3) | char: xilinx_hwicap: unregister class on init errors |
| 33c6e4732 | [a8036f459154](https://github.com/gregkh/linux/commit/a8036f4591542de4b38ec81d3e2ba47bc0b2652b) | clk: hisilicon: reset: Use devm_kzalloc to initialize |
| 3aa02df22 | [9f275f2ee9ca](https://github.com/gregkh/linux/commit/9f275f2ee9ca60ea4c092bdc0195987945ad8ad8) | clk: moxart: remove unused variables, fix refcount leak |
| f90ea3e0f | [ccda84fcbf3a](https://github.com/gregkh/linux/commit/ccda84fcbf3a972973f772384935928f41817b3a) | clk: palmas: Manage external-control prepare with devm |
| 21b6a2757 | [22d9257f0891](https://github.com/gregkh/linux/commit/22d9257f08913b6eec3e8ece4d13d9c41f14428b) | clk: qcom: Return expected ENOMEM error on dynamic allocation failure |
| 6d61651ba | [18e9d14cbac3](https://github.com/gregkh/linux/commit/18e9d14cbac33db1c1fb933c26a736eef53dd538) | clk/x86: pmc_atom: add kasprintf return value check |
| 795084e1e | [8b4127f6db40](https://github.com/gregkh/linux/commit/8b4127f6db40381229f3564d34ac35f36311c201) | clocksource/drivers/armada: Unwind timer clock on init failure |
| 3ae51b259 | [3dee6537e728](https://github.com/gregkh/linux/commit/3dee6537e728bd8137fda6eaf859f26e685943f7) | clocksource: Unregister subsystem on device registration failure |
| b59a5b981 | [22c23c72c3b2](https://github.com/gregkh/linux/commit/22c23c72c3b21fa3ec3db5070dfc0582794e0ef9) | cpufreq: imx6q: fix devres accumulation across driver rebind |
| 4902df65d | [8c3afcf27fa4](https://github.com/gregkh/linux/commit/8c3afcf27fa4582c1ab912503dc8a4ebb8dc0f82) | cpufreq: imx6q: fix out-of-bounds write when probed more than once |
| 77522e98f | [db6a017c91b7](https://github.com/gregkh/linux/commit/db6a017c91b774c15b1b890db45981eacfff540e) | cpufreq: schedutil: Fix self-contradictory comment in |
| 9d55111da | [6a9e0e0f7592](https://github.com/gregkh/linux/commit/6a9e0e0f7592313ace66303cf5eca68e04c10f30) | cpufreq: spear: Fix an IS_ERR() vs NULL bug in |
| 059e3132a | [4deb3edead0c](https://github.com/gregkh/linux/commit/4deb3edead0c0e172cc7349e8855d741d3c5e162) | cuse: wait for pending RCU callbacks on module exit |
| e8253b54a | [78db93943210](https://github.com/gregkh/linux/commit/78db93943210df61c8446aae35af6836e2cf04aa) | dcache: keep shrink_dcache_for_umount() making progress on busy roots *(reverted 58d816566)* |
| 9626036fb | [a50184171235](https://github.com/gregkh/linux/commit/a50184171235045d96104811414b25cf5338cf86) | dmaengine: qcom-bam-dma: fix autosuspend cleanup during removal |
| 360e28ed8 | [aa99c4d1d63b](https://github.com/gregkh/linux/commit/aa99c4d1d63bbc26a5fc4c667d89b2595743c19d) | dmaengine: xilinx_dma: Fix CPU stall in xilinx_dma_poll_timeout |
| 5e123a522 | [45dfa004893d](https://github.com/gregkh/linux/commit/45dfa004893dfeae182ec27eddbd153c6d4ddbf9) | driver core: soc: Unregister bus on early device registration failure |
| dd984fee2 | [104f20616d72](https://github.com/gregkh/linux/commit/104f20616d72825fdcf56cfdc5f89f4e96fd8dbe) | drm/rockchip: analogix_dp: Enable hclk for RK3588 |
| dc356b7d4 | [7061ff05ed4a](https://github.com/gregkh/linux/commit/7061ff05ed4a3cf16e83f7e3ad09cbd212508a32) | drm/sun4i: crtc: Propagate layer initialization error |
| d00d4bd53 | [08a91f2a0664](https://github.com/gregkh/linux/commit/08a91f2a0664b73c2af9295ecbd441e852abe33c) | drm/sun4i: Drop node references while building component list |
| b715d6404 | [d2a242e5688a](https://github.com/gregkh/linux/commit/d2a242e5688a17b79c89cd966cd31820c5096d80) | drm/sun4i: dw-hdmi: Drop TCON TOP port reference |
| 73496b750 | [3f77e4072630](https://github.com/gregkh/linux/commit/3f77e4072630e2301efdbe521e7fca10311043ec) | drm/sun4i: tcon: Drop remote endpoint reference |
| 3c25745e1 | [62bac3202042](https://github.com/gregkh/linux/commit/62bac3202042a8cfd4d4969a6d057cebd8b7cc1a) | drm/sun4i: tcon-top: Keep mixer routes distinct |
| 9c52e0a32 | [27a58cc1a9c7](https://github.com/gregkh/linux/commit/27a58cc1a9c7bbe92a43fb5045bd17e148c8a022) | drm/tegra: dsi: Re-add clear enable register if DSI was powered by |
| a159d4367 | [b6c3585f2058](https://github.com/gregkh/linux/commit/b6c3585f2058e0fbfa8cb403458f5cc6cf5c5e06) | drm/tve200: add OF module alias for autoloading |
| 8e3c88fa9 | [21697720ff43](https://github.com/gregkh/linux/commit/21697720ff43b8dfa25b8e8d9ca7f56f4597fc80) | esp: do not unref managed frag pages in esp_ssg_unref() *(reverted eba73f59f)* |
| 15bf0002b | [68615158c12d](https://github.com/gregkh/linux/commit/68615158c12de36220446dfea5cfdf9ba6c19690) | fanotify: report full event length for FIONREAD |
| fad598381 | [83e98dbf19ab](https://github.com/gregkh/linux/commit/83e98dbf19ab64e8528e101e20f8d50e1aaa68a8) | fat: release buffer head after rebuilding parent |
| a54d21846 | [7b5c7bc55e13](https://github.com/gregkh/linux/commit/7b5c7bc55e13e7f5ac7b1eaf5c6d690389ea5ee3) | fbdev: kyro: Validate overlay viewport coordinates |
| 2c062412a | [95a627143a69](https://github.com/gregkh/linux/commit/95a627143a696f70e17be5ed3b1e733bb6724b46) | fbdev: tdfxfb: fix PCI enable cleanup with pcim_enable_device() |
| cbbec603d | [f6bb2daa4584](https://github.com/gregkh/linux/commit/f6bb2daa4584229af155c2488b83151999315293) | firmware: qcom: scm: add trace events for the SMC call interface |
| 3f8d65158 | [b48373c90195](https://github.com/gregkh/linux/commit/b48373c901951fad1a26bd7c33ad91172b3945b5) | firmware_loader: do not queue completed sysfs fallback requests |
| c606994b4 | [cfa9178ce2e5](https://github.com/gregkh/linux/commit/cfa9178ce2e5b4f2e2a9e8b577a6cff841665aa0) | forcedeth: stop the tx_timeout register dump past the requested |
| c623adead | [bc17ac285fb7](https://github.com/gregkh/linux/commit/bc17ac285fb708f22a8fa2c0ed32eceb1d37e6d6) | gpu: host1x: Avoid stack over-read in debug output helpers |
| 3d65e8ef1 | [eb896850964d](https://github.com/gregkh/linux/commit/eb896850964d3dfce291b4fdff9c2d42d85e564b) | gpu: host1x: Fix offset calculation in trace_write_gather |
| 716ed5964 | [33d8c7b794d2](https://github.com/gregkh/linux/commit/33d8c7b794d2a30637c9d3fcb478f1d3222bef1e) | greybus: audio: bound the topology section sizes against the fetched |
| 2c64ffba0 | [d989e22ae980](https://github.com/gregkh/linux/commit/d989e22ae9802c52c56ad4284d0caf26696cf6ae) | gtp: add synchronize_net() in gtp_newlink() error path to prevent |
| e96d9f4e4 | [a4bc41504690](https://github.com/gregkh/linux/commit/a4bc41504690b7d7064931909874f5b98cd148b6) | HID: core: quiesce input in hid_hw_stop() to prevent use-after-free |
| cf366d135 | [be00988cce4e](https://github.com/gregkh/linux/commit/be00988cce4ed44db1e61231d0ab71a64bab44cd) | HID: lg4ff: validate report length before fixed offsets |
| bc568e4ee | [463f7cc26ce3](https://github.com/gregkh/linux/commit/463f7cc26ce3ccc8fb76d6194f83214be7105e2f) | HID: tmff: Use 64-bit arithmetic for force feedback scaling |
| 362ed124e | [308ab73e97c8](https://github.com/gregkh/linux/commit/308ab73e97c87bd0e142b11758faab7f88d82854) | hugetlbfs: release subpool on fill_super failure |
| 4d04f2006 | [1c17b601fafb](https://github.com/gregkh/linux/commit/1c17b601fafb09c9ec074fd097737d20eafe7d63) | hwrng: ks-sa - Fix runtime PM cleanup on registration failure |
| 9bbd94068 | [e088ffa9a00e](https://github.com/gregkh/linux/commit/e088ffa9a00eaaaf90da74763e774ca160969c26) | hwspinlock: propagate errno when registering single lock |
| f950fbc67 | [464f5afa92d0](https://github.com/gregkh/linux/commit/464f5afa92d071a226f88424803b0fcf88093ede) | IB/isert: delay the final Login Response until the session is |
| 51a574265 | [5247dde9daac](https://github.com/gregkh/linux/commit/5247dde9daac7e107853b6fea043f7f47be033f7) | IB/isert: post the full-feature receive buffers after session |
| 487f88b6e | [2488b5b4827e](https://github.com/gregkh/linux/commit/2488b5b4827e5415768afc8daf097e8eb83c98df) | IB/isert: reject login PDUs declaring more data than was received |
| cedf4f9fa | [957f92ea4022](https://github.com/gregkh/linux/commit/957f92ea4022fb6af4618271615a2a21a7b5bef9) | IB/isert: reject PDUs declaring more data than was received |
| 5b07d41a5 | [aa58ecc73466](https://github.com/gregkh/linux/commit/aa58ecc73466d0cb8c418de98e2225490bf600e3) | iio: accel: dmard09: Implement IIO_CHAN_INFO_SCALE |
| ff03b0e93 | [55b756228297](https://github.com/gregkh/linux/commit/55b75622829779223b9e32aa9600a8651d3e2df4) | iio: light: isl29028: return zero in write_raw() on success |
| 7387b8fac | [42e8791841e0](https://github.com/gregkh/linux/commit/42e8791841e0677418a3ccc97fa5c22a1455f417) | iio: light: tsl2583: return zero in write_raw() on success |
| 82acb0a10 | [ac75550ab5b5](https://github.com/gregkh/linux/commit/ac75550ab5b5d73649bffea245c2075fd9249bd0) | iio: light: tsl2772: fix ALS calibscale readback |
| f2feddb3b | [b0d50c9016c4](https://github.com/gregkh/linux/commit/b0d50c9016c4c2959dfa61bf9549cf98f9aa19cd) | iommu/msm: Return -ENOMEM on memory allocation failure in probe |
| 0229919e4 | [e625a9477d12](https://github.com/gregkh/linux/commit/e625a9477d12baaff4025c5f9989184a907ea8fc) | ipvs: fix integer overflow in ftp helper port/address parsing |
| de9c9f45b | [1efffab6fe33](https://github.com/gregkh/linux/commit/1efffab6fe336a5c4fd3c2886f255cd2f998e65f) | irqchip/gic-v3-its: Fix memleak in its_probe_one() |
| ca14a3347 | [325ff3e78c64](https://github.com/gregkh/linux/commit/325ff3e78c64cd619d52b99f7c8b09a3f31e1495) | irqchip/gic-v3-its: Prevent leak in its_vpe_irq_domain_alloc() |
| e1af68af5 | [616dd89d81ad](https://github.com/gregkh/linux/commit/616dd89d81ad9a3cf1cfff4088a4c43e4e00d6ba) | irqchip/renesas-irqc: Fix generic interrupt chip leak on remove |
| 7af33f0fb | [2f7dd9b86fe4](https://github.com/gregkh/linux/commit/2f7dd9b86fe4076059e6a4a2a2c5d565afd76b9e) | isofs: release zisofs block pointer buffer head |
| 60b4d4cf9 | [65a38a28a0b0](https://github.com/gregkh/linux/commit/65a38a28a0b04af19a5e1fbf3869051412eeac96) | leds: pca9532: Fix inverted GPIO output polarity |
| 4ff632e92 | [8d6b6c05b8e3](https://github.com/gregkh/linux/commit/8d6b6c05b8e33d11e3fb3203309385e1a9cceecd) | leds: pca9532: Fix phantom device registration on missing hardware |
| 232a98bbc | [c04cffb8c516](https://github.com/gregkh/linux/commit/c04cffb8c51618538f0c05c478a931eb6e1a806b) | lib/string: fix memchr_inv() for large ranges |
| b1a501c2c | [18f9124248ed](https://github.com/gregkh/linux/commit/18f9124248ed7a9da1c31973b629dceef76a9b0c) | libnvdimm/labels: Bound the on-media label size before the shift |
| 03e24aa56 | [09f71dbeb287](https://github.com/gregkh/linux/commit/09f71dbeb287e367beea56d9ac8a3d356ef5e02a) | m68k: Fix backtraces for non-running tasks |
| 765430256 | [ded48fcbdc1e](https://github.com/gregkh/linux/commit/ded48fcbdc1e3ed1dc8e1974b7fe9639fcea6dd6) | mailbox: rockchip: disable pclk on probe failure and unbind |
| fb202c74b | [dc386aa0ac0a](https://github.com/gregkh/linux/commit/dc386aa0ac0a3ec06c9a3ea9b064b073fb72a916) | md/raid1: don't set array_frozen in raid1_takeover() |
| 52ec48376 | [371f7a1b392e](https://github.com/gregkh/linux/commit/371f7a1b392edc8b7cf449cc7713179b588f2d0e) | md/raid5-ppl: fix use-after-free in ppl_do_flush() |
| 8b0a2fd5c | [0be718b5451b](https://github.com/gregkh/linux/commit/0be718b5451bd83865d6e2a8d750ca7886c4772a) | mfd: rave-sp: validate received frame payload lengths |
| 5f4d66ffe | [210854a96ef1](https://github.com/gregkh/linux/commit/210854a96ef18b09b45a2a59ff14ca06dfe5ad4d) | misc: vmc_vmci: Fix potential memory leak in vmci_event_subscribe() |
| 426849110 | [779aa4c66a96](https://github.com/gregkh/linux/commit/779aa4c66a96bf43d2d62982ea1a9096a9128d87) | mtd: mtdswap: Avoid freeing registered blktrans device twice |
| d921853e0 | [b759d5bb6265](https://github.com/gregkh/linux/commit/b759d5bb6265419344ee9729fd0dc07ad85719d8) | mtd: part: reject MTDPART_OFS_RETAIN in mtd_add_partition() |
| 94f801101 | [31dd710cd84d](https://github.com/gregkh/linux/commit/31dd710cd84d5dd63c49f640d3a9f36c9699ca95) | mtd: ubi: Release device reference on busy detach |
| 9babbc215 | [b74a072d8fb7](https://github.com/gregkh/linux/commit/b74a072d8fb71d3c9ffba4a17d5943e63266fb38) | net: bridge: Reject descending VLAN tunnel ranges |
| 9744f11a4 | [4f1d06cf8aaa](https://github.com/gregkh/linux/commit/4f1d06cf8aaa9d2cb18e5ee8835aff6177256bc6) | net: dsa: b53: fix error propagation from b53_fdb_dump() |
| 04c11cad1 | [991c2be78257](https://github.com/gregkh/linux/commit/991c2be78257cba5bf53cf935fe70f8836964288) | net: ethernet: sun4i-emac: Fix IRQ error handling |
| 17aa45fbd | [dd890ae29299](https://github.com/gregkh/linux/commit/dd890ae29299636fb037276fc1b5238698d08b03) | net: fec: only stop PTP if it was initialized |
| 5722a0d50 | [5e8076e4e412](https://github.com/gregkh/linux/commit/5e8076e4e4124dae75a3e080ddc20404700d7585) | net: qlcnic: validate unified ROM sections before loading |
| accc9316c | [a66734a1c5e3](https://github.com/gregkh/linux/commit/a66734a1c5e36525ea07e9f4547fddc51e916de3) | net: qualcomm: rmnet: restore skb->dev on deaggregated frames |
| 3f6045d83 | [d4f484661961](https://github.com/gregkh/linux/commit/d4f484661961636eb90d287050959e613795f73a) | net/rds: use wq_has_sleeper() in rds_cong_map_updated() |
| d6dd267db | [d9ebd8f9aa8b](https://github.com/gregkh/linux/commit/d9ebd8f9aa8b2773235889cb903fafd61f2d8585) | net/sched: fq_codel: clamp default quantum and mtu |
| 74a7510a0 | [6439461f1618](https://github.com/gregkh/linux/commit/6439461f1618ae176c048673ad28bdb6c68efbfc) | net/sched: sch_codel: clamp default mtu to avoid disabling CoDel |
| 2feb32b9a | [dc4b95b8fee9](https://github.com/gregkh/linux/commit/dc4b95b8fee95113587e93ca116356032d271371) | net/sched: sch_teql: restore skb->dev on the slave failure path |
| 749e3e3ec | [9698b6da3714](https://github.com/gregkh/linux/commit/9698b6da3714fd2ef47846cb63098d2b2d252e25) | net: stmmac: dwmac1000: Account for the primary MAC address for UC |
| dfeab4189 | [82187f42c014](https://github.com/gregkh/linux/commit/82187f42c014d22520b9c3c4e2cfb519223fb29b) | net: stmmac: dwmac4: Account for the primary MAC address for UC |
| f69789c89 | [d9c56501c72f](https://github.com/gregkh/linux/commit/d9c56501c72fdac937e8b770f31655c46832f1a5) | net: tcp: block mixing readable and unreadable frags *(reverted e76d57ff6)* |
| 9e5a44c42 | [137b8ae233ca](https://github.com/gregkh/linux/commit/137b8ae233cabe7fc77cce86f5ba33bf1b369e26) | net_sched: sch_fq: fix pacing delay underflow with pacing offload |
| 7a2d9cc86 | [322371b09058](https://github.com/gregkh/linux/commit/322371b09058ad10d0282a0e7ec8eaa764e6aaac) | netfilter: ctnetlink: do not expose expectation DEAD flag *(reverted c9243806d)* |
| dee5c89e3 | [16aecbe3036f](https://github.com/gregkh/linux/commit/16aecbe3036f6097c26b51b12e4c1cf207769690) | netfilter: nf_nat_sip: rewind offset when NAT shrinks the packet |
| 8e1fa392c | [1c7dd70c0adf](https://github.com/gregkh/linux/commit/1c7dd70c0adfa58fd66b5cbd03efb747ad6d8d8d) | nfc: digital: Do not dump a NULL response in command completion |
| d4da4e027 | [99985bfa8336](https://github.com/gregkh/linux/commit/99985bfa8336fadcc69190ba2dcbd5386af3d661) | nfc: llcp: avoid userspace overflow on invalid optlen |
| 4bf618541 | [f4c7f37f0ab9](https://github.com/gregkh/linux/commit/f4c7f37f0ab990952539dc68d931d65c3657600a) | nfc: llcp: bound SNL TLV parsing to the skb and add length checks |
| a78872c4f | [36812527052c](https://github.com/gregkh/linux/commit/36812527052c5bfb1ec6c1e292d67a5bf76b750f) | nfc: llcp: read llcp_sock->local under the socket lock in getsockopt |
| a9d9702c1 | [47792358a624](https://github.com/gregkh/linux/commit/47792358a624ea066455ef86b744159928cd7716) | nfc: pn533: hold a reference to the request skb during send_frame |
| 2777d603b | [61461050da42](https://github.com/gregkh/linux/commit/61461050da42401b484d03e0fdac02878d235fe6) | nfs: replace atomic bitops sequence with clear_and_wake_up_bit helper |
| 3ee6a4df1 | [d05c2007b3d8](https://github.com/gregkh/linux/commit/d05c2007b3d84ccba11dc6e9cb3202768cc72f14) | NFSv4: remove callback IDR entry on client allocation failure |
| 35db60716 | [c75ef2137e74](https://github.com/gregkh/linux/commit/c75ef2137e749f2673f0617cfdaae53b2bb7195a) | NFSv4.2: fix LAYOUTSTATS send buffer exhaustion |
| 273afad4d | [ce5a5ad1a833](https://github.com/gregkh/linux/commit/ce5a5ad1a8330a2fcfdd9ec2ab341be739e89a18) | nilfs2: fix infinite loop in nilfs_clean_segments() |
| 09f7dd49a | [7cb2f76a6a2b](https://github.com/gregkh/linux/commit/7cb2f76a6a2ba2130b577cb8ac13e1e46c4fc689) | nilfs2: prevent out-of-bounds read in super root block parsing |
| 96f79aaf3 | [98716c9fce21](https://github.com/gregkh/linux/commit/98716c9fce21f6c8a9d71e08cf53e7504fa562f4) | ntfs: fix off-by-one page overflow in ntfs_decompress() |
| 50d3a7176 | [c644a2f8fef5](https://github.com/gregkh/linux/commit/c644a2f8fef5618fcf453c591177700fd07dd024) | nvdimm: pmem: keep PREFLUSH before data writes |
| 538ee6357 | [6b7108712a4b](https://github.com/gregkh/linux/commit/6b7108712a4b1c37cac69815aede1dde202b3187) | nvdimm: preserve flush callback -ENOMEM |
| d62cd0267 | [811808761e19](https://github.com/gregkh/linux/commit/811808761e19fdea1c25b7c76734b8945f758f27) | nvdimm: virtio_pmem: always wake -ENOSPC waiters |
| 3724666d0 | [f49d0c3a8d56](https://github.com/gregkh/linux/commit/f49d0c3a8d56a7cda1628ae17341a4a42063563c) | nvme-fc: unmap cmd_iu DMA on rsp_iu mapping failure in init_request |
| 53b55ba6e | [0114dd303b37](https://github.com/gregkh/linux/commit/0114dd303b373522dea06053aabae34bdd33a7c4) | nvmet-rdma: fix response resource leak on queue teardown |
| f9ffd2c8f | [bd7c05fb4a47](https://github.com/gregkh/linux/commit/bd7c05fb4a4776dff5a87b19008d28458647d15d) | ocfs2: fix circular locking dependency in ocfs2_init_acl() |
| a9a953567 | [bb88131c9831](https://github.com/gregkh/linux/commit/bb88131c9831075b8dc08cdd375743e5d44c7ca2) | ocfs2: validate DIO orphan slot during inode read |
| c75801faf | [fcc5eaea2d23](https://github.com/gregkh/linux/commit/fcc5eaea2d234162dfb8258372dd897bc2a1b862) | perf: arm_spe: Make wakeup range check overflow safe |
| d5714c292 | [96fcc9ea5f18](https://github.com/gregkh/linux/commit/96fcc9ea5f18c083a1fa73da23afef7e953f7dca) | perf auxtrace: Fix queue grow overflow and old array leak |
| 077a84fae | [dbd250506134](https://github.com/gregkh/linux/commit/dbd2505061349bbee9c3282472f14ae27da8adfd) | perf build: Fix a build error on 32-bit x86 |
| 2c3fc61ce | [390a9461cd73](https://github.com/gregkh/linux/commit/390a9461cd73bdd13acc0f6d763618ae1ff8fa17) | perf dso: Guard against cache underflow on short reads in |
| a41bd198c | [10f452dc2de4](https://github.com/gregkh/linux/commit/10f452dc2de401be76ae8e7395c9663313df8b53) | perf dso: Guard close() against invalid fd in |
| a021702b2 | [2ec3b9858725](https://github.com/gregkh/linux/commit/2ec3b985872594031cc1000b830344de5c26633d) | perf hists browser: Increase MAX_OPTIONS to prevent stack buffer overflow |
| 3ef65396c | [cc6abe0012bf](https://github.com/gregkh/linux/commit/cc6abe0012bf8c04af8275266f8ed7c55ba4a5fb) | perf machine: Check snprintf truncation in machines__findnew() |
| 5c63fa6a4 | [b687e1a418fb](https://github.com/gregkh/linux/commit/b687e1a418fb819ef83c362d84c216a6a841e3b0) | perf machine: Don't abort guest map creation on first inaccessible |
| 7b9b926b5 | [f53bf58dcd11](https://github.com/gregkh/linux/commit/f53bf58dcd11e1cb088d3b91a035fef77062094b) | perf machine: Free scandir entries in guest kernel map creation |
| d779a5c45 | [e27b96d0a34e](https://github.com/gregkh/linux/commit/e27b96d0a34e1dc87affecf221a99fee8f6c5afc) | perf machine: Guard against NULL strlist in machines__findnew() |
| 0078a9268 | [29ec46e43f6c](https://github.com/gregkh/linux/commit/29ec46e43f6ca7d6a6651db724d4ffd820f46e8b) | perf machine: Reset errno before strtol in guest kernel map creation |
| 14b88f2cd | [1ec13016ba36](https://github.com/gregkh/linux/commit/1ec13016ba36f1bf7dc61e054068fe00f2f628c7) | perf python: Fix memory leak in pyrf__metrics_cb |
| 7d26705f9 | [1121a7af1833](https://github.com/gregkh/linux/commit/1121a7af1833f8b5723f1e32685b461614353d5d) | perf trace-event: Fix buffer overflow in read_string() |
| fda71b46d | [c108c1391be0](https://github.com/gregkh/linux/commit/c108c1391be0826920991d24532fbae8f6373ddc) | perf trace-event: Fix integer truncation in do_read() and skip() |
| 19ae973e0 | [d5fdde1c4269](https://github.com/gregkh/linux/commit/d5fdde1c426922efabe86a515f0782b3eba40577) | perf ui hists: Fix uninitialized stack memory free on pstack |
| 37fbd54f9 | [edda9051e267](https://github.com/gregkh/linux/commit/edda9051e267b7390c7ce24b1b71434414ad156e) | perf/x86/amd/uncore: Add group validation |
| ff1005504 | [77e5eb0e192a](https://github.com/gregkh/linux/commit/77e5eb0e192aec6710c03ca8144582fd2af36ca4) | phonet: pep: do not write beyond optlen in getsockopt |
| b0cbfa65b | [b780b8929c75](https://github.com/gregkh/linux/commit/b780b8929c759cfa7a892d58625a5ad46cb1cbd2) | phy: renesas: rcar-gen2: Fix double of_node_put on phy creation |
| f2d9e2d70 | [32711f77db06](https://github.com/gregkh/linux/commit/32711f77db0641e57fd96fdc013bf1286b9f2514) | pinctrl: bcm2835: Don't remove an unregistered GPIO chip |
| 752b437e5 | [5b695c191cc8](https://github.com/gregkh/linux/commit/5b695c191cc85f0fd62eec885b55d01468dc9f2c) | pinctrl: rockchip: Reset the pin count when recalculating SoC data |
| 1df2d9ab9 | [5d187600c460](https://github.com/gregkh/linux/commit/5d187600c4603b8f7812b12ce359a11ad7a7fd3a) | platform/chrome: cros_ec_debugfs: Clean up console log on probe |
| 0c97e1291 | [e5954d3031fb](https://github.com/gregkh/linux/commit/e5954d3031fb55dd31aa59bae477d63c68e941c0) | platform/chrome: cros_ec_debugfs: Unregister panic notifier |
| eb3993944 | [c774a623c821](https://github.com/gregkh/linux/commit/c774a623c821a173c950e1297f8e8c85a89455be) | power: supply: bq27xxx: bq27520g4: fix REG_TTES address |
| 35470a2ae | [2da28b059e0d](https://github.com/gregkh/linux/commit/2da28b059e0ddcd2e1956eeae383246207965573) | power: supply: bq27xxx: bq27z561: fix invalid AverageEnergy address |
| 0fd44bef8 | [e9387e9ab512](https://github.com/gregkh/linux/commit/e9387e9ab5121f330d313afb90430c02200f9782) | power: supply: bq27xxx: bq28z610: fix invalid AverageEnergy address |
| d30dd57d8 | [60c5b8a9ef4d](https://github.com/gregkh/linux/commit/60c5b8a9ef4dbc5d69bbc1a960fe55826cb3b643) | power: supply: isp1704_charger: cancel work on remove |
| 5720afec5 | [3921cfc2e815](https://github.com/gregkh/linux/commit/3921cfc2e8155a767235801be88cbd0e4c73508d) | powerpc/configs: enable CONFIG_RAS to fix EDAC support |
| 00eef27ce | [ca16219e9bab](https://github.com/gregkh/linux/commit/ca16219e9babc874349a6ac307d56523871a9137) | powerpc: implement get_direction() in cpm2 |
| d51dd6003 | [5aabc192702d](https://github.com/gregkh/linux/commit/5aabc192702defb8950e7c81b05c3f4ca8ee43ec) | powerpc/smp: add NULL guard for cause_ipi in |
| 0a68c3242 | [3c0cf801ea2f](https://github.com/gregkh/linux/commit/3c0cf801ea2fa40daa5e7d1e6d32adca5ff75ad9) | ppdev: prevent overflow when setting port timeout |
| 6fd3da025 | [92c1bf630abf](https://github.com/gregkh/linux/commit/92c1bf630abf0af646562398eaa36f80b5ff677d) | pppox: drain queued packets on channel handoff |
| 3de204142 | [45217e98987a](https://github.com/gregkh/linux/commit/45217e98987a87ff2372386dbf82fd5325db28ea) | pps: don't try to wait for negative timeouts in PPS_FETCH |
| 6a96cd25e | [5146e0688d86](https://github.com/gregkh/linux/commit/5146e0688d86f0654263e4b0e4ff1719b4072f16) | prctl: fix PR_SET_MM_AUXV losing the forced AT_NULL terminator |
| 90d175c25 | [b74030fbf187](https://github.com/gregkh/linux/commit/b74030fbf187b43c1f85b66a7082e9946511cb5d) | rapidio: clear mport->net when rio_add_net() fails |
| 327f665d9 | [a833ce42d056](https://github.com/gregkh/linux/commit/a833ce42d05624f27ac9b32e939df9caa7b06af3) | RDMA/core: Add ib_no_udata_io() helper |
| c607c7f79 | [fe5c16bb6252](https://github.com/gregkh/linux/commit/fe5c16bb6252dea6025b748257ddc3b2665495b0) | RDMA/cxgb4: Free debugfs on registration failure |
| 112c40f92 | [fdfb5cea4bf0](https://github.com/gregkh/linux/commit/fdfb5cea4bf070cdb31d997efd87bb684df041fd) | RDMA/cxgb4: free STAG index when TPT entry write fails |
| 006d15dc5 | [bb18740b302f](https://github.com/gregkh/linux/commit/bb18740b302f6f222ce3d5a7e5c45a52a90df805) | RDMA/hfi1: Initialize debugfs after probe completes |
| 4f81f91f0 | [091c6162c022](https://github.com/gregkh/linux/commit/091c6162c022cbdfb64219708a71728cfd1d4600) | RDMA/hfi1: Propagate sdma_txinit_ahg() errors |
| f82f66a12 | [d43b1c17f9e1](https://github.com/gregkh/linux/commit/d43b1c17f9e1b9d34a0d742f569c00d84147ebc0) | RDMA/hfi1: Stop flushing the global IB workqueue |
| e3448add7 | [31b7c7006708](https://github.com/gregkh/linux/commit/31b7c700670830a0e8a4cdcd451c88a13cc5dc48) | RDMA/ipoib: Drain RCU callbacks during module teardown |
| fb7a75c11 | [03826bc1fa6c](https://github.com/gregkh/linux/commit/03826bc1fa6c90405bf05831f2b501a8368dcd27) | RDMA/mlx5: Fix stack out-of-bounds read in cc_params debugfs |
| 32d62574d | [961ac0f0c5e4](https://github.com/gregkh/linux/commit/961ac0f0c5e414abdd6b33fae84b311d9fde0bd0) | RDMA/srp: fix heap information leak on a truncated SRP_CRED_REQ |
| 2cfdeb5f0 | [b38f98e17605](https://github.com/gregkh/linux/commit/b38f98e176050850f41bb6415f3a71400056623e) | RDMA/srpt: Fix srpt_alloc_rw_ctxs() unwind counters |
| de361eb19 | [8049741ac93a](https://github.com/gregkh/linux/commit/8049741ac93acd3a590dac070e12571fddf0e294) | RDMA/ucma: Allow path records to exactly fit the output buffer |
| d27dbd682 | [03eab318cedd](https://github.com/gregkh/linux/commit/03eab318cedd6ae34ecd34533cd986edf5237164) | regulator: core: use system_freezable_wq for init complete work |
| eba73f59f | [0fda52de8bbd](https://github.com/gregkh/linux/commit/0fda52de8bbd4ca9a852c8a7ef6536cf82bd71fd) | Revert "esp: do not unref managed frag pages in esp_ssg_unref()" |
| 06507e6ab | [d9b5e22bf24d](https://github.com/gregkh/linux/commit/d9b5e22bf24d5c82522475306cd332b287ac43bc) | ring-buffer: Remove trace_buffer::cpus |
| e68a93319 | [9c48a5368504](https://github.com/gregkh/linux/commit/9c48a53685040bb0de45a640b34055cbbfc69d4f) | rtc: pcf8563: fix clock provider leak on unbind |
| 1ee88e84e | [666a32836c8f](https://github.com/gregkh/linux/commit/666a32836c8f9daf9b0067c49b04d5201fb8f3ba) | sched/topology: Add a cpus_read_lock to rebuild_sched_domains() |
| 0406cca64 | [b9f679dfe629](https://github.com/gregkh/linux/commit/b9f679dfe629004b593f018df33b330d799bcee4) | scsi: mpt3sas: Avoid freeing unallocated PCIe SGL buffers |
| c67f5d9bd | [11e48f5201fd](https://github.com/gregkh/linux/commit/11e48f5201fd86ffa038809dd9c41144d43ee2e4) | scsi: qla2xxx: Fix an loop timeout test |
| 7fd7cab3a | [b4b66151a714](https://github.com/gregkh/linux/commit/b4b66151a71445f3a71574136ddc82968c7b175e) | selftests: timers: leap-a-day: Fix -w option and update usage comment |
| 2585ec3cb | [649ba27dfac7](https://github.com/gregkh/linux/commit/649ba27dfac784427a01f9c95c09ecbcb88900d8) | selftests/zram: fix kernel_gte() for POSIX sh |
| 516238f7f | [7f93da9d78d4](https://github.com/gregkh/linux/commit/7f93da9d78d433c37836d85de475c5d884ad58ed) | serial: amba-pl011: unprepare console clock on unregister |
| 55ac9d94b | [e2414b289c2b](https://github.com/gregkh/linux/commit/e2414b289c2b68afab361def612ca3791cd70d12) | soc: fsl: qe: properly scan GPIO nodes at startup |
| ffe9ae42c | [e300eb500292](https://github.com/gregkh/linux/commit/e300eb5002925b29be803d2661af07266cfa267e) | Squashfs: check block offset is not negative |
| bd98a1f75 | [221192a784c2](https://github.com/gregkh/linux/commit/221192a784c25e28b489a7e75fabf59be4f63d57) | staging: fbtft: Use sysfs_emit_at() to print to sysfs file |
| 8c176351b | [f883fa1a0a02](https://github.com/gregkh/linux/commit/f883fa1a0a0212f63acb18c50e5f900301f3bb1e) | staging: greybus: audio: correct sscanf() return value check |
| 175200af6 | [c0a9a8586a63](https://github.com/gregkh/linux/commit/c0a9a8586a63fda49e61a6b83360feac2a60d898) | staging: octeon: add missing napi_disable in cvm_oct_rx_shutdown |
| 25f7a3d7b | [b9af44b0d20b](https://github.com/gregkh/linux/commit/b9af44b0d20b2247c4eb0ea5cfca907d643eea50) | staging: octeon: add missing tasklet_kill in cvm_oct_tx_shutdown |
| 64c657057 | [264676418b72](https://github.com/gregkh/linux/commit/264676418b726baca7be49171e306b6aa05cceb0) | staging: rtl8723bs: fix mismatched free of HalData in |
| 032fe1212 | [da8fd33e7d6a](https://github.com/gregkh/linux/commit/da8fd33e7d6af4c069668c2d42234b969f706885) | staging: sm750fb: Add missing Kconfig dependency |
| 4ddffd23d | [d352778979d2](https://github.com/gregkh/linux/commit/d352778979d2eed09e266ed0f3a5e3ccd3983940) | staging: sm750fb: gate dualview dataflow using g_dualview |
| ef760096a | [fd22370226a0](https://github.com/gregkh/linux/commit/fd22370226a0d8109045d0831fd5aaadee921693) | SUNRPC: check rpc_sockaddr2uaddr() return value in |
| 57410f5cd | [ce2b807f42ed](https://github.com/gregkh/linux/commit/ce2b807f42ed5e55567b8864ab72963f90779270) | tcp: fix corruption of urgent data on multi-segment retransmit |
| 1e4f0f7c1 | [b7befd6d9120](https://github.com/gregkh/linux/commit/b7befd6d91207cf3f4cecd68fea0c212093906cf) | timekeeping: Account for monotonicity adjustment in ntp_error |
| 44d73e213 | [75f9481e0479](https://github.com/gregkh/linux/commit/75f9481e0479c3faadf4d88baffe84b3d23d5763) | tlclk: if sscanf() fails, fall back to 0, not random value |
| 6cb9991d4 | [7a1f400ff5e5](https://github.com/gregkh/linux/commit/7a1f400ff5e57f41e23c8145a54ea084039b023c) | tools: Ensure tools copy of linux/filter.h exports the UAPI |
| 74e69f6fa | [8b92687708f5](https://github.com/gregkh/linux/commit/8b92687708f5ef980de01c2042dbd76d11f78547) | tpm: st33zp24: Return zero on status read failure |
| a91244cd6 | [264216889d39](https://github.com/gregkh/linux/commit/264216889d39df509b9c8045df53529480b0b718) | tpm: st33zp24: Validate locality read result |
| d823f2da5 | [6645856f0df3](https://github.com/gregkh/linux/commit/6645856f0df3aeecd45519cb611415b4b89c2223) | tty: clear cdev pointer after cdev_add() failure |
| cea6bb8a1 | [5b0a6b554e12](https://github.com/gregkh/linux/commit/5b0a6b554e12a97f9771a9a9f4ea1f5457373c73) | ubi: Fix rollback for explicit UBI device numbers |
| 957c3fb9e | [d23eb7380d15](https://github.com/gregkh/linux/commit/d23eb7380d1594cda31a5dc8487dd2a5c8def8c7) | UDF symlink pathComponent header OOB read |
| 59b81be97 | [67b6fc084b03](https://github.com/gregkh/linux/commit/67b6fc084b034a91c3ec7907a3fed89a2450f30b) | uio: Fix stale info pointer in failed registration path |
| 21bf3a714 | [a60fd8c6dbaa](https://github.com/gregkh/linux/commit/a60fd8c6dbaa76da4163cf225ed2b9e982540f39) | usb: atm: usbatm: fix invalid ci_range initialization |
| df2090223 | [41d541e3718d](https://github.com/gregkh/linux/commit/41d541e3718db01668a4cd29815ee4b3b55f76d2) | usb: gadget: r8a66597: avoid double free of ep0_req in probe error |
| a4a4674d7 | [dc77acfeb979](https://github.com/gregkh/linux/commit/dc77acfeb979dded39b247b60fef0399536bfa77) | vfio/pci: clear vdev->msi_perm after freeing it on init failure |
| 34b637a7a | [7e17eef04600](https://github.com/gregkh/linux/commit/7e17eef04600c399c7e0f5ce765da5cf9d40d8e1) | virtio_balloon: quiesce balloon work before device shutdown |
| 2da889cea | [96cbf8999309](https://github.com/gregkh/linux/commit/96cbf89993091a163bfedec52a3bd683dc94b3b4) | vsock: use sock_error() to consume sk_err after a failed connect |
| 8b19e49bb | [4d3721b204f9](https://github.com/gregkh/linux/commit/4d3721b204f961e905714954ff95633337b768e3) | w1: ds2482: Fix signedness bug in ds2482_w1_triplet() |
| 4656c567c | [f57314aade9d](https://github.com/gregkh/linux/commit/f57314aade9d74d30f3360ec5ef85a83654748be) | wifi: ath6kl: avoid buffer overreads in WMI event handlers |
| 8aa33ef96 | [6c5fc504d0d6](https://github.com/gregkh/linux/commit/6c5fc504d0d6934132637aa3db4b9b58148eaa78) | wifi: cfg80211: stop PMSR before P2P and NAN teardown *(reverted 36f14d88c)* |
| 43277ee26 | [3c2999d13eeb](https://github.com/gregkh/linux/commit/3c2999d13eeb222ae56631aeb7ca248090f2b210) | wifi: rtlwifi: pci: fix error path in rtl_pci_probe() |
| 37d32d7cd | [0e4532ec6586](https://github.com/gregkh/linux/commit/0e4532ec658606f76f62eb277e7a933919d36cbb) | wifi: zd1211rw: reject secondary interfaces to prevent conflicts |
| aedebaf0e | [dee87e09b0dd](https://github.com/gregkh/linux/commit/dee87e09b0dd63da9b1e1876167ccae37842dfd0) | x86/pkeys: Fix pkey_alloc() return value when pkeys are not supported |
| d661c2968 | [d330fb86a717](https://github.com/gregkh/linux/commit/d330fb86a7170f845123ae82d95df440fad9b707) | xenbus: Unregister reboot notifier on init failure |

### v7.2.7

| Local | Upstream | Subject |
|---|---|---|
| c320d583a | [402a9d6aab7a](https://github.com/gregkh/linux/commit/402a9d6aab7ac787ab075adeb562c3db8b8f564b) | ALSA: caiaq: Decoupling ep1_in_urb in caiaq dev |
| 4a0712498 | [3b26ceef88c1](https://github.com/gregkh/linux/commit/3b26ceef88c110f4d188387cffa0df78657be904) | ALSA: caiaq: Fix potential double-free at error path |
| 14fdcb90a | [b26a7a80e6bb](https://github.com/gregkh/linux/commit/b26a7a80e6bbf8dd17dacb127d12435d79375cf2) | ALSA: ctxfi: Fix CA20K2 S/PDIF passthrough |
| d17f5468e | [103fe1a37f04](https://github.com/gregkh/linux/commit/103fe1a37f040ef6ac9ed1cf33be786149d2bb15) | ASoC: ab8500: Repair the DAPM capture graph |
| 7871c46b3 | [8e839bca7793](https://github.com/gregkh/linux/commit/8e839bca7793a0b03c005f4b2b0825464290d425) | ASoC: ab8500: Reset the audio block before configuring it |
| d1c1dcf6a | [85cef7e2004e](https://github.com/gregkh/linux/commit/85cef7e2004ef5c1a715feaddb55d3f3d27bac0a) | ASoC: ab8500: Validate and program TDM slots correctly |
| 0391c1d0a | [350b7eae8e8b](https://github.com/gregkh/linux/commit/350b7eae8e8b2bd3885a3e2424381494d6bde038) | ASoC: codecs: ab8500: Use guard() for mutex locks |
| 40d68f93f | [d112159df5c6](https://github.com/gregkh/linux/commit/d112159df5c6cc5ee6ab91cc32bf6ed29939df38) | ASoC: Intel: SST: Publish the PCI module aliases |
| 31c9242e5 | [9c3882ec1039](https://github.com/gregkh/linux/commit/9c3882ec10399c14c59b7e4599d33c4395367c37) | ASoC: mt6351: Publish the OF module alias |
| f428cc3e1 | [04405aeef4f8](https://github.com/gregkh/linux/commit/04405aeef4f8d7bcac6dcb1947acafdb4420c2c3) | ASoC: sti: initialize IRQ lock before requesting IRQ |
| 386c7bdac | [94c18cea657c](https://github.com/gregkh/linux/commit/94c18cea657c48680e4ee20b635b6c01f3eb352e) | ASoC: ux500: Correct MSP frame and bit clock setup |
| 26d5e6539 | [c37ba8fe00f2](https://github.com/gregkh/linux/commit/c37ba8fe00f264eee2fd18b0bff7c5f188136c51) | ASoC: ux500: Fix MSP stream lifecycle handling |
| de6a885eb | [2519439b4b5f](https://github.com/gregkh/linux/commit/2519439b4b5f6ee95879b1a44fc373127291b1e4) | ASoC: ux500: Program the MSP FIFO watermarks |
| 071f13782 | [9ccbacf5a012](https://github.com/gregkh/linux/commit/9ccbacf5a0120964fc1ffacb8151e3347bee9287) | ASoC: ux500: Validate MSP DAI configuration |
| 8c9d99396 | [2deb76c21b81](https://github.com/gregkh/linux/commit/2deb76c21b81e42b3282224f7dd2046fe73fd1e0) | Bluetooth: hci_mrvl: Fix wrong return value check of |
| 935c9404e | [8e6a850c0746](https://github.com/gregkh/linux/commit/8e6a850c0746bb4be167aedf1ee57469fcda09a9) | bnxt_en: Propagate RX ring init failures in bnxt_init_nic() |
| 2380b1b57 | [af602c7aa5fe](https://github.com/gregkh/linux/commit/af602c7aa5fedc9be3043244017aef4f26c96b70) | bonding: do not clear curr_active_slave prematurely when releasing |
| d4cf24de9 | [5403a383f52f](https://github.com/gregkh/linux/commit/5403a383f52fc0905703b488f7c3db4b2447dc58) | bpf: Fix NULL-ptr-deref in btf_var_show() |
| 7749b45be | [4ea508b9ebd7](https://github.com/gregkh/linux/commit/4ea508b9ebd78bce7f212166d2e2cba66b875f08) | bpf: Fix NULL-ptr-deref when showing a void BTF type |
| 3c833c868 | [150aeba624e8](https://github.com/gregkh/linux/commit/150aeba624e8b7cac51c39440d7e8e1fd11de9a0) | bpf: Fix REG INVARIANTS VIOLATION on speculative pointer arithmetic |
| 3ff913433 | [9d02927fdf4e](https://github.com/gregkh/linux/commit/9d02927fdf4e930893c92e35fed01a2704496900) | bpf: Mark faultable stack helpers as sleepable |
| 2ef0af5ef | [374b2c5561db](https://github.com/gregkh/linux/commit/374b2c5561db80fcdd7cdce44af37a49416f61c7) | bpf: reject BPF_PSEUDO_FUNC reference to the main program *(reverted 8cfb2819c)* |
| f5cd5fad2 | [e7d28823c662](https://github.com/gregkh/linux/commit/e7d28823c662128caae63f14e16bd394916c139b) | bpf: Reject legacy packet loads from callbacks *(reverted 30ffea010)* |
| 3e9a7010a | [c93b3c43df56](https://github.com/gregkh/linux/commit/c93b3c43df561cd9f592cee20ae058b563f9e5b6) | btrfs: detach failed sprout device from transaction update list |
| 66683153e | [36f9aafa46f5](https://github.com/gregkh/linux/commit/36f9aafa46f5b9fecf92d9218c5574f1ef6b4907) | btrfs: fix unnecessary transaction commit fallback from |
| ac6ed9129 | [e0b54613aabe](https://github.com/gregkh/linux/commit/e0b54613aabeb8e9da597f23b90c6a03d0981986) | btrfs: restore active device pointers after failed sprout |
| b228e0379 | [54d37bcf2f49](https://github.com/gregkh/linux/commit/54d37bcf2f497140b9207968557ddb484058e749) | cpufreq: zero-initialize policy cpumask before sysfs publication |
| e4ed4eba7 | [622b4e8505aa](https://github.com/gregkh/linux/commit/622b4e8505aa7453a53d17fa3a288871f270fc8b) | dm/amdgpu: fix malformed link_settings debugfs output |
| 877034367 | [66cc9dec919d](https://github.com/gregkh/linux/commit/66cc9dec919dd63d8e4b3d386f7aed3ae684e645) | EDAC/device_sysfs: Use kstrtouint() for poll_msec to prevent |
| e67cfff6e | [0701995aaf8f](https://github.com/gregkh/linux/commit/0701995aaf8fc2281154db829ca85e231951e51d) | function_graph: Use the saved entry's size when reprinting it |
| 20b3aefa1 | [5a0aacaa2d59](https://github.com/gregkh/linux/commit/5a0aacaa2d593d7582ecfe289529b937b6dc5d3c) | hwmon: (applesmc) fix key backlight workqueue leak on register failure |
| 1e9f40c2a | [09a9e1746a87](https://github.com/gregkh/linux/commit/09a9e1746a87845d7d8e2b4e23bb613306effdff) | hwmon: (aspeed-pwm-tacho) Propagate reset deassert errors |
| 586bac8b6 | [a2471ed17b0e](https://github.com/gregkh/linux/commit/a2471ed17b0e6ff7bfb6b2ea8e6e5b04c309d293) | hwmon: (gpio-fan) Fix use-after-free in alarm work |
| 681c6b471 | [bf79662bc85e](https://github.com/gregkh/linux/commit/bf79662bc85e820ac3b846e2f347da29fbf6ac95) | ieee802154: 6lowpan: fix NULL dereference in lowpan_newlink |
| 5d473e084 | [19b4ed644d68](https://github.com/gregkh/linux/commit/19b4ed644d68098cc62ab612727f40d30f43476c) | ipv6: fix fib6 walker UAF on seq stop |
| be582eeea | [975b5b067f52](https://github.com/gregkh/linux/commit/975b5b067f525a1b1338c4a3bee1c46545801518) | ipv6: sr: restore network header before routing and forwarding |
| 497a59bbc | [b04578b74f2d](https://github.com/gregkh/linux/commit/b04578b74f2d3755548fe9e829e3b2a6c6f966a1) | ipvs: fix reversed sequence option serialization |
| 2adfef203 | [74cb39735b6c](https://github.com/gregkh/linux/commit/74cb39735b6cd0aff4b5584158f09376fd97aadf) | ipvs: reject invalid states in connection template sync records |
| 4620d01b0 | [1144454ea222](https://github.com/gregkh/linux/commit/1144454ea22290d7c6998a2af6239e5995476afc) | KVM: PPC: Book3S HV: Set irqfd->producer only on success |
| 965a4813e | [592dd4f8442a](https://github.com/gregkh/linux/commit/592dd4f8442a13bed6e946d73d3164ba38b33bbd) | media: hevc: add bounded tile-count helpers |
| 242a815a7 | [ac8d6b28d48c](https://github.com/gregkh/linux/commit/ac8d6b28d48c5d951dcd923d33e461588e762a6d) | net: amd-xgbe: discard rx packets with bad FCS |
| abb44dc0c | [66ab4c59b74d](https://github.com/gregkh/linux/commit/66ab4c59b74db7ab53a1c9083feaaede393a96a0) | net: cap tx_queue_len at S16_MAX to prevent oversized ring |
| b8e028788 | [cdb719f4b859](https://github.com/gregkh/linux/commit/cdb719f4b8596d9ccee2d56d204c2c4dce982f46) | net: dsa: bcm_sf2: bound the CFP rule dump by the caller's buffer |
| dcbdbfff7 | [baa26841cb9a](https://github.com/gregkh/linux/commit/baa26841cb9a2cdc7e0e99d6854a4e3359bf7393) | net: ethernet: cortina: Finish RX updates before NAPI completion |
| d1405b638 | [00f9fbc12320](https://github.com/gregkh/linux/commit/00f9fbc12320253bfc576fb7539d860029c82d0f) | net: hso: fix TIOCMIWAIT race |
| b466ef380 | [199271ebc71c](https://github.com/gregkh/linux/commit/199271ebc71c1e0913b2fad988a7bff330a8828a) | net: ipv6: Clamp to IP6_MAX_MTU in ip6_dst_mtu_maybe_forward |
| 11057fc35 | [7d059f390750](https://github.com/gregkh/linux/commit/7d059f390750152b9bd69df934198651b94fc26d) | net: macb: destroy the phylink instance on the probe error path |
| 722450382 | [382a373d9ea7](https://github.com/gregkh/linux/commit/382a373d9ea7a6ac4de9c022385b6217f65ae3cc) | net: macb: put the "mdio" child node reference on success |
| 021bf4e69 | [e7ee89740800](https://github.com/gregkh/linux/commit/e7ee89740800a1cf253713e9249c3ee9203ebe91) | net/mlx5e: Fix ETS zero BW reporting when one TC holds 100% |
| 810764211 | [78a86d75a70e](https://github.com/gregkh/linux/commit/78a86d75a70e1e227711c72865c59b1422d0a5ae) | net: mpls: clear inner_protocol when the last label is popped *(reverted f655c582e)* |
| fe47ebb60 | [103c4b13c4f5](https://github.com/gregkh/linux/commit/103c4b13c4f50322910078d1c02f29334a574122) | net/rds: clear cp_flags bits individually in rds_conn_path_reset() |
| f1da3df21 | [e8e60d74fec4](https://github.com/gregkh/linux/commit/e8e60d74fec49ccae2aea9b04a6eb162feb8d9af) | net/rds: tcp: don't force RDS_CONN_RESETTING over a concurrent |
| 5755fc1c2 | [17c4476dbb9c](https://github.com/gregkh/linux/commit/17c4476dbb9c3bfd34193a6c22f2c3da8747134a) | net/rds: use clear_bit_unlock() in release_refill() |
| 6a62214be | [6d0c8b707391](https://github.com/gregkh/linux/commit/6d0c8b7073913011459cf968cbbadd341e166bc3) | net/rds: use wq_has_sleeper() in release_in_xmit() |
| fab9c983e | [e9ca46ebc326](https://github.com/gregkh/linux/commit/e9ca46ebc3262b498626c4095826b8fa034bbf21) | net/sched: act_api: size the RTM_GETACTION reply from the actions |
| 0ea4695cd | [6b8fed2675fb](https://github.com/gregkh/linux/commit/6b8fed2675fb75d23e6cf2b7e49c94926e884b34) | net: stmmac: reconfigure RX packet parser table in stmmac_hw_setup() |
| ba8b4663e | [af406abfecad](https://github.com/gregkh/linux/commit/af406abfecad2f48d8f1fc646d3994f0982bac62) | net: sun4i-emac: fix missing of_node_put() for phy_node |
| 94e72f3cf | [5d50e90add8b](https://github.com/gregkh/linux/commit/5d50e90add8b4a978395e893e81954d19d58a7c5) | net: usb: cx82310_eth: drop URB after 0xffff reboot sentinel to |
| f2ff5d917 | [da4afc5a956d](https://github.com/gregkh/linux/commit/da4afc5a956d407443988e97a4d4ca14c2e999c7) | netfilter: ip6_tables: set F_PROTO when proto value is nonzero |
| 656a9a30f | [e8f8231824b5](https://github.com/gregkh/linux/commit/e8f8231824b5815f57ce62cba116e511b10196de) | netfilter: nf_conntrack_sip: fix OOB read in sip_skip_whitespace() |
| 3b08eb136 | [387d744fa7e4](https://github.com/gregkh/linux/commit/387d744fa7e499d2c3748a4e60e02ebb24e7fb16) | netfilter: nfnetlink_log: cope with concurrent instance destruction |
| e3934ce0f | [7a099b347fef](https://github.com/gregkh/linux/commit/7a099b347fef536a84068076e2d384f044e5cfc5) | netfilter: report NLM_F_DUMP_FILTERED when all is filtered out *(reverted 5fe82d9b6)* |
| c66d7e173 | [e11811a55225](https://github.com/gregkh/linux/commit/e11811a552252740bd396ec38378e9570ee16578) | OPP: of: Fix potential multiplication overflow when calculating freq |
| 7281c1819 | [c5e687065279](https://github.com/gregkh/linux/commit/c5e68706527968282e49de205cc2b935823cb88a) | powerpc/eeh: Fix recursive locking on devices without EEH sensitive driver |
| a5f7be6a5 | [8dc5d98a16fa](https://github.com/gregkh/linux/commit/8dc5d98a16fa23c00999aecf10018c9f69fa5bf4) | ppp_async: drop the errored frame instead of resetting its headroom |
| 7cf3f3471 | [8aaeb56aff2a](https://github.com/gregkh/linux/commit/8aaeb56aff2a557a88f83ae866da2c91ad247e59) | ppp_synctty: ensure a writeable skb header |
| c82eed8e4 | [34a40e0dff94](https://github.com/gregkh/linux/commit/34a40e0dff940ac5eba494a69b553ea571e24873) | scsi: qla2xxx: Fix queue teardown NULL dma_free and bitmap locking |
| 7b56a9c27 | [19788a55cab6](https://github.com/gregkh/linux/commit/19788a55cab61d78e33e0914a5a31d27843e8a4a) | scsi: qla2xxx: Fix use-after-free of qpair work on queue teardown |
| 40a81c702 | [23582731afa3](https://github.com/gregkh/linux/commit/23582731afa35031c94fadb71a4f3b4afd094649) | scsi: qla2xxx: Skip vport under deletion in report ID acquisition |
| a375f6c17 | [2188569e7e1b](https://github.com/gregkh/linux/commit/2188569e7e1b0bc3f3b557dc97ab7a02befc11c8) | sctp: fix a TOCTOU race in SCTP_CMD_TIMER_START |
| cce78be6b | [2cb0b0b1ed69](https://github.com/gregkh/linux/commit/2cb0b0b1ed69430bf73740377ea0a1c44c50db63) | sctp: fix soft lockup from unpadded ASCONF-ACK parameter iteration |
| d356670fa | [ed28b16eab70](https://github.com/gregkh/linux/commit/ed28b16eab705071d28edaace47189c2eb3aa108) | selftests/powerpc/tm: Fix tcheck() reading uninitialised CR value |
| 91914bf48 | [0c6da21fa35e](https://github.com/gregkh/linux/commit/0c6da21fa35e03fc74f09895433ccd6d4a9c3530) | sunvdc: unmap LDC cookies when the descriptor send fails |
| c9dae36c8 | [516001d53e6b](https://github.com/gregkh/linux/commit/516001d53e6b2ea95a251ee2ef54a1a689a3fd58) | tracing: Free histogram the var ref when its initialization fails |
| 9c92bdffc | [911002e99e15](https://github.com/gregkh/linux/commit/911002e99e15f640f1fdc6d276206beaef59e790) | tracing: Restore :mod: trailer after parsing in ftrace_set_clr_event() *(reverted c180c5f42)* |
| b88633832 | [55a4c98abb96](https://github.com/gregkh/linux/commit/55a4c98abb9694b067c6a031d11501f06b6b523c) | ufs: create the root dentry after loading cylinder metadata |
| 56eca1014 | [c9d263be2680](https://github.com/gregkh/linux/commit/c9d263be26806d388129fab8c6904bed197fc6af) | ufs: validate cylinder group metadata before caching it |
| 4742f8fa2 | [934e1322f18c](https://github.com/gregkh/linux/commit/934e1322f18c1b58bca431c0d5d01e002060c990) | usb: serial: spcp8x5: don't store usb_device_id |
| 2babf0945 | [fc045acec1a5](https://github.com/gregkh/linux/commit/fc045acec1a501c97f84ae184aadce9dae4ba9b2) | usb: usbtmc: don't store usb_device_id |
| 0b8719bfe | [eb6cd6d3d8ab](https://github.com/gregkh/linux/commit/eb6cd6d3d8abeac5d7e8251b898067184afdad8a) | usb: xusbatm: don't rely on id table pointer arithmetic |
| 15befa0d8 | [93fa09455fb1](https://github.com/gregkh/linux/commit/93fa09455fb1a9624b73d42ac1f83771f4818e80) | virtio-pci: return IRQ_HANDLED after non-zero ISR |
| 54ebd1234 | [14d2ac442d66](https://github.com/gregkh/linux/commit/14d2ac442d660e112efc0ce87ad10085013ed2b1) | wifi: ath9k_htc: don't store usb_device_id |
| b0e7fc733 | [1ee2ce797c36](https://github.com/gregkh/linux/commit/1ee2ce797c360785a3813fef62c90f427f3aed34) | xfs: actually check internal-rtdev fields in the superblock |
| 006e01211 | [3bdbf472a608](https://github.com/gregkh/linux/commit/3bdbf472a608aeb7e8e4dc70ee86738ad5256356) | xfs: fix rtrmap cross-referencing elision logic |

### v7.2.8

| Local | Upstream | Subject |
|---|---|---|
| f28f46236 | [221253723dc5](https://github.com/gregkh/linux/commit/221253723dc58bb901c3f27a7659823e63fc598c) | ALSA: bcd2000: Fix race between rawmidi and disconnect |
| 827a7b17a | [955d86e5f3b9](https://github.com/gregkh/linux/commit/955d86e5f3b95b731991fdb84966c50b16314629) | arm64: hibernate: pass HVC_SET_VECTORS args to the resume hvc |
| 41c494d30 | [11fc0048a693](https://github.com/gregkh/linux/commit/11fc0048a6930f4fca44fe3bd16a0023e78846a2) | ASoC: ux500: Parenthesize MSP_{RX,TX}_CLKPOL_BIT() arguments |
| c8b01324a | [82e47533221d](https://github.com/gregkh/linux/commit/82e47533221d4746947b74d2e79a478c36c6433a) | ata: libahci: clear PxCLBU and PxFBU for AHCI_HFLAG_32BIT_ONLY |
| a8ed1f118 | [0d1cb83337f1](https://github.com/gregkh/linux/commit/0d1cb83337f13af082afb68b28d3fdfe29cde7fb) | ata: libahci_platform: Fix device reference leak in ahci_platform_get_resources() |
| f6c33f4c8 | [2b50adefed98](https://github.com/gregkh/linux/commit/2b50adefed9808a56d84d1de803cad882cc787fa) | Bluetooth: btusb: fix NXP IW610 composite device handling |
| de518f5bb | [555cd2bd860e](https://github.com/gregkh/linux/commit/555cd2bd860e7c4bdc3f4e4405b05515b0d9bc87) | Bluetooth: keep dst_type with dst when reusing an LE connection |
| a6c281017 | [057dac23d329](https://github.com/gregkh/linux/commit/057dac23d329d5c5ed62352f2659a39fd46c6d4a) | cgroup: Avoid iteration of dying tasks with zero refcount |
| 2cbb8356f | [70f4b78d560e](https://github.com/gregkh/linux/commit/70f4b78d560e592cbf3325b162424737d032fc1d) | clk: scpi: bound-check DVFS index in scpi_dvfs_recalc_rate |
| 06199ec41 | [ab06cf8152da](https://github.com/gregkh/linux/commit/ab06cf8152dace327cd873188e4a036c4e0b5944) | clk: scpi: register scpi-cpufreq once and clear on failure |
| c4bfac6c1 | [075bc7b1d3dd](https://github.com/gregkh/linux/commit/075bc7b1d3dde5ed43fbaabbc1a69f09b7fc3a47) | dmaengine: mmp_pdma: fix wrong sg length in mmp_pdma_prep_slave_sg() |
| ece33b218 | [a7df136ec529](https://github.com/gregkh/linux/commit/a7df136ec529ee49a789c5029bc37b98b0d4bedd) | dmaengine: sprd: Fix runtime PM reference leak in probe |
| c40048230 | [c90b6973daa3](https://github.com/gregkh/linux/commit/c90b6973daa37f4c283342dff881ae001dea4fe6) | dmaengine: sun6i: fix non-atomic read of DMA position registers |
| a82620219 | [9096bdc8d930](https://github.com/gregkh/linux/commit/9096bdc8d930147f7c39a493a859acbd3a8485d8) | dmaengine: sun6i: fix undefined behaviour in sun6i_dma_tx_status |
| b62ea4d77 | [cee9c863ee68](https://github.com/gregkh/linux/commit/cee9c863ee68cb27d66745eb03f60e357f4f8ad2) | dmaengine: xilinx_dma: Fix hardware buffer descriptor reuse order |
| 269770828 | [7ed1e3070c9b](https://github.com/gregkh/linux/commit/7ed1e3070c9b4bbd67d5519e14711038dd53ab13) | dmaengine: xilinx_dma: Fix hardware buffer descriptor chain after |
| 3352448f6 | [073a30d75f30](https://github.com/gregkh/linux/commit/073a30d75f309812ed61af134f24ffef4107b13a) | drm/vc4: Use managed KMS polling to fix UAF on unbind |
| 25bc292ac | [439f392084f8](https://github.com/gregkh/linux/commit/439f392084f8f7f59ab9d47a9579185accefe1d8) | drop_monitor: fix out-of-bounds write in reset_per_cpu_data() |
| 663c56d54 | [f89416eb3db1](https://github.com/gregkh/linux/commit/f89416eb3db151170a6f3c6dfc5239d26cdce4d2) | esp: downgrade zerocopy managed frags before mutating skb frags *(reverted 27f49fd1e)* |
| e83bf0d3b | [32471d84a487](https://github.com/gregkh/linux/commit/32471d84a487c7fd74532bc96be56f8028cf4a3f) | firmware: arm_scpi: reject DVFS OPP count above MAX_DVFS_OPPS |
| 3a4f443fa | [0baad6f9b997](https://github.com/gregkh/linux/commit/0baad6f9b9970c6e3f1d33dbfd17d1a77702771d) | fs/super: skip non-memcg-aware nr_cached_objects in memcg slab shrink |
| 0998279d1 | [bdf5f731957d](https://github.com/gregkh/linux/commit/bdf5f731957de48acada392f28e82bc019713adb) | hwmon: (gpio-fan) return IRQ_HANDLED from the shared alarm IRQ |
| c6044ae0d | [0ff9c7775e51](https://github.com/gregkh/linux/commit/0ff9c7775e51ac6d47b1bb5c46f06b1434fe58a8) | hwmon: (w83791d) remove fan/pwm 4-5 sysfs group on remove |
| d1e9204f7 | [c702a5f18b78](https://github.com/gregkh/linux/commit/c702a5f18b780e477eccbbab558e590e9673e4cb) | hwmon: (w83793) release probe data through kref |
| ec1d5d741 | [e9f03b9625e2](https://github.com/gregkh/linux/commit/e9f03b9625e2eeaca357b065c92d5b14064a1583) | i2c: imx: release DMA channels on probe error |
| 38fec8b16 | [9a141d3dc869](https://github.com/gregkh/linux/commit/9a141d3dc869d18b2eab35e999f4790a9b84e40f) | IB/IPoIB: Avoid restoring OPER_UP after multicast flush |
| 756080570 | [1af874e9f4ce](https://github.com/gregkh/linux/commit/1af874e9f4ce22ccf8b10ab5462f32c70d3be21a) | IB/mlx4: Fix use-after-free on pkey sysfs registration failure |
| a99ec30a4 | [aefbda23eeba](https://github.com/gregkh/linux/commit/aefbda23eeba234c3ff0f135dc5be6e294bd25a6) | Input: atkbd - skip deactivate for Xiaomi Redmi Book Pro 16 2026 |
| 0d97d22dd | [a52ae68a937e](https://github.com/gregkh/linux/commit/a52ae68a937efc353251aec27fc995ff66cbe1ca) | Input: eeti_ts - publish the OF module alias |
| 1731ce9a9 | [8b852965b8ea](https://github.com/gregkh/linux/commit/8b852965b8eaf910c314dc346967ed82c8d4f235) | Input: evdev - zero absinfo before partial copy in EVIOCSABS |
| 6089e4886 | [51cfe54f815a](https://github.com/gregkh/linux/commit/51cfe54f815ae175c7d1126b983d4d7c89715004) | Input: rmi_smbus - fix out-of-bounds read in rmi_smb_write_block() |
| c8153b186 | [fb5022278b6e](https://github.com/gregkh/linux/commit/fb5022278b6ea7f1838e3ef78028d5d5e3375f65) | Input: soc_button_array - check btns_desc->package.count |
| 2c79957c0 | [26eb3d92c7a4](https://github.com/gregkh/linux/commit/26eb3d92c7a4d7adb1ae1740ca6e8e100b11d1ec) | Input: synaptics - disable InterTouch on ThinkPad T440p (board id 2722) |
| fb087627d | [fe10579b6dc3](https://github.com/gregkh/linux/commit/fe10579b6dc3f0dac61e51e1797cacbba5039ac2) | Input: synaptics-rmi4 - fix GPF in suspend and resume when unbound |
| 019aa7673 | [971fa7ea8621](https://github.com/gregkh/linux/commit/971fa7ea8621e123feb9c8d7dc61be1c656bd945) | Input: xpad - add support for Victrix Pro BFG Controller |
| 937db3ab4 | [7bc369cb3d3f](https://github.com/gregkh/linux/commit/7bc369cb3d3f3656eb77285628ee264264d28ad4) | Input: xpad - fix PDP Marvel Xbox 360 controller |
| 98b82e129 | [f84819ef8d66](https://github.com/gregkh/linux/commit/f84819ef8d66931ee3998fee3c4f03230f4cb6cc) | Input: zero ff_effect before compat copy in input_ff_effect_from_user |
| f66f5446b | [6973a21ee73c](https://github.com/gregkh/linux/commit/6973a21ee73c5567f883813c8ef414774b45892f) | ipv6: xfrm: use full sockets in local error paths |
| f5f789e7b | [8697c431e297](https://github.com/gregkh/linux/commit/8697c431e297eb0d0ab13dda6bc172b48a34f05c) | KEYS: encrypted: fix integer overflow of datablob_len |
| 7ea5af422 | [2725ab3f5ad1](https://github.com/gregkh/linux/commit/2725ab3f5ad1c5f375c7c9fee4af02a9b138f701) | keys: fix lost wakeup when reaping a dead key type |
| a908c0a24 | [0d6a4268b060](https://github.com/gregkh/linux/commit/0d6a4268b06084baafd8ee5d66955c7e1c2e053b) | keys: translate request_key_auth pid for the reading procfs instance |
| 320f84246 | [126f16e0a1b3](https://github.com/gregkh/linux/commit/126f16e0a1b353c2ba5c7e2c8626cfa865934f9f) | MIPS: Octeon: apply USB FDT fixups also when USB is modular |
| bdc416c49 | [08b54e16d547](https://github.com/gregkh/linux/commit/08b54e16d547d5c1aa61bf7a3595bb1620975eeb) | mmc: core: Fix OF node reference leak on card add failure |
| 74d0c6b9c | [2b19cf3e50cd](https://github.com/gregkh/linux/commit/2b19cf3e50cddaff07b657dae1a8f30f06032852) | mmc: mmci: Fix use-after-free in busy-timeout work |
| b5d9606fd | [d3a421c82412](https://github.com/gregkh/linux/commit/d3a421c82412344022982d5b91ba23194a0a6f29) | mmc: mxcmmc: cancel data work and watchdog on remove |
| 861bcdf88 | [53823e25793a](https://github.com/gregkh/linux/commit/53823e25793a97d07e6e98e0904bbf74cac8bc76) | mmc: sdio_uart: fix xmit_fifo leak when the port table is full |
| 9386ba28f | [d5ea0d226e8f](https://github.com/gregkh/linux/commit/d5ea0d226e8f0801d78702142a124d78c317d822) | mmc: sh_mmcif: initialize IRQ-thread mutex before requesting interrupt |
| fbdb65cc7 | [8b0cc8707f65](https://github.com/gregkh/linux/commit/8b0cc8707f65e0f51912e764e1b309b2559db1ec) | mmc: spi: reset bytes_xfered before retrying CRC failures |
| 5cb15678f | [1dd85662fee6](https://github.com/gregkh/linux/commit/1dd85662fee6e2ac580b1c4f9a0c0a7ae6e31f0e) | net: ethernet: cortina: Ack RX overrun interrupt correctly |
| e0d53d162 | [7c8810c2e69c](https://github.com/gregkh/linux/commit/7c8810c2e69c3d9ca6df870b40ae9218e50b4fb1) | net: fddi: skfp: fix NULL deref when setting the MAC address while |
| 7f24bde64 | [5ae916fabca1](https://github.com/gregkh/linux/commit/5ae916fabca141b79b32e2e57f3c915c0f1e1b2e) | net: netsec: fix device_node reference leak on phy_np |
| c1185e4a9 | [a5117e1eccac](https://github.com/gregkh/linux/commit/a5117e1eccac6ee3bd4aed7cacf8ebcb6b3eb309) | net: skbuff: do not leave stale header offsets after pskb_carve() |
| 4ebdfd7b7 | [f76017a7663c](https://github.com/gregkh/linux/commit/f76017a7663c4ce5e379f8a8d39f032bdb1fd865) | nfsd: fix handling of NFSEXP_PNFS in the netlink codepath |
| 6c1ffcc37 | [3f118c8217c1](https://github.com/gregkh/linux/commit/3f118c8217c109fd13ca61caa301d72c483897ef) | openvswitch: avoid reallocating confirmed conntrack labels |
| b539ae6cc | [0b271f7d7f5e](https://github.com/gregkh/linux/commit/0b271f7d7f5ed45bc498a03ce0aa9cfd8402fc71) | powerpc/iommu: Fix the overflow validation in iommu_tce_check_ioba |
| 2dfa2c206 | [ecc7253683a3](https://github.com/gregkh/linux/commit/ecc7253683a3c55caa868ce0ee530fcb0044bd3c) | pppoatm: ensure a writable skb header and linear data |
| 01747ca88 | [33fb59da49c4](https://github.com/gregkh/linux/commit/33fb59da49c4c3f5c2ec9f9d4447a56857a02c02) | RDMA/core: fix refcount bug in iwpm_get_nlmsg_request() |
| 7f600666c | [ef9fbe1b93f3](https://github.com/gregkh/linux/commit/ef9fbe1b93f3b617b96e86d5cd76b3fa44514cb5) | RDMA/core: Reject unregistering netdevs in ib_get_eth_speed |
| e6cd126ae | [7616242a2b37](https://github.com/gregkh/linux/commit/7616242a2b37883f7322aaa1d2bd6cd0fed28315) | seg6: set IPSKB_L3SLAVE from IP6SKB_L3SLAVE on IPIP decapsulation |
| 41e47b788 | [aba7b41faeec](https://github.com/gregkh/linux/commit/aba7b41faeecb7692458095ce6fafc341fe0b80e) | soundwire: cadence_master: wait and cancel cdns->work before clock |
| 7ef757540 | [e922bad8b2d5](https://github.com/gregkh/linux/commit/e922bad8b2d5028c51a096d083fea41cd0987154) | spi: spi-zynqmp-gqspi: stop the controller on shutdown |
| 8081c9e51 | [8e759cd1f644](https://github.com/gregkh/linux/commit/8e759cd1f6444a946bd1fd2b2b29eea582eea1d5) | tcp: Don't call skb_clone_and_charge_r() for close()d listener in |
| 97a352f41 | [f81e6c3fb063](https://github.com/gregkh/linux/commit/f81e6c3fb06327bc49cdd6e559845293ba06a704) | tcp: exclude old ACKs from tcp fast path |
| 8dab8280f | [400cb663ca01](https://github.com/gregkh/linux/commit/400cb663ca019bae6eb878f06f1094ddf7c0b0df) | watchdog: digicolor: Avoid division by zero |
| 1ef790344 | [88f113634028](https://github.com/gregkh/linux/commit/88f113634028ca90a857031837d8061d1a9e1a7b) | watchdog: sp5100_tco: Fix pci_dev reference leak in sp5100_tco_init() |
| 903fbc47a | [621d90169cef](https://github.com/gregkh/linux/commit/621d90169cef6c8da5b6134db5c0c4e23cdd09ce) | wifi: brcmfmac: fix lost 802.1x TX completion wakeup |
| 4f1e70e02 | [1eeca1d5e092](https://github.com/gregkh/linux/commit/1eeca1d5e0920fbdad6449768fd2d4364e714180) | wifi: brcmsmac: fix UAF in brcms_free_timer() |
| 96b84cd4f | [48b2c5c628b0](https://github.com/gregkh/linux/commit/48b2c5c628b09cf36cbeca53e0432fc2a7518be7) | wifi: cfg80211: check IP header size in cfg80211_classify8021d() |
| 4f83a1282 | [068843ed0902](https://github.com/gregkh/linux/commit/068843ed0902c552a13860c5ec6b2ca65b57a065) | wifi: cfg80211: only group hidden BSSes with beacon entries |
| 08cba35be | [b5526b780f8b](https://github.com/gregkh/linux/commit/b5526b780f8b297a76030410b96ba29153afb98f) | wifi: iwlegacy: fix broadcast stations deallocation |
| 51aa28b00 | [adb7118b7d2c](https://github.com/gregkh/linux/commit/adb7118b7d2cfd7e8213c17d7d2829f353017754) | wifi: libipw: reject too-short association responses |
| 467cebeff | [5ce5721e8cbe](https://github.com/gregkh/linux/commit/5ce5721e8cbe3e80db8f43851cc2a2a92485ef4b) | wifi: libipw: reject too-short beacon and probe responses |
| c00098405 | [ac7472a24bd4](https://github.com/gregkh/linux/commit/ac7472a24bd433b81c06582835dd1d5547c10da9) | wifi: mac80211: abort chanswitch when leaving a mesh |
| a74041e29 | [da2ca406f45a](https://github.com/gregkh/linux/commit/da2ca406f45a6e21760243152ed8d2e8e72915c2) | wifi: mac80211: avoid WARN in set_bitrate_mask when sdata not in driver |
| 9465a6dc8 | [0b1de9feeb86](https://github.com/gregkh/linux/commit/0b1de9feeb8651f7a3bb53ed7c9006e3b5298c01) | wifi: mac80211: don't access the TSF of a down interface |
| b7ca161cb | [b481e64e4498](https://github.com/gregkh/linux/commit/b481e64e4498e2c053d5954f546ee02338f6ab63) | wifi: mac80211: don't RCU-dereference the mesh CSA settings we just |
| 11041bce5 | [ae97fff6495a](https://github.com/gregkh/linux/commit/ae97fff6495a8764bc0ef281cfe5444f701e527f) | wifi: mac80211: mesh: release the channel if start fails |
| 055dd1488 | [4504f3960dc4](https://github.com/gregkh/linux/commit/4504f3960dc4501c73be9f99eabda2e26e9db41e) | wifi: mac80211: reset the AP_VLAN tailroom counter on ifdown |
| 778f297ba | [eee2efd82867](https://github.com/gregkh/linux/commit/eee2efd82867b623982ac51925b5a1812a74c50d) | wifi: mac80211: unlist vifs when their netdev is unregistered |
| 9f6441d1f | [e667aee1c192](https://github.com/gregkh/linux/commit/e667aee1c192d67d27c803007bfa9c6e0873e959) | wifi: mwifiex: bound the pairwise-cipher OUI walk to the IE length |
| 01e26e046 | [a3d722190cde](https://github.com/gregkh/linux/commit/a3d722190cdef18da4878b5efc27c3c386dda248) | wifi: mwifiex: fix IRQ leak using wrong index in MSI-X error path |
| edac29aca | [1c25bfad93e6](https://github.com/gregkh/linux/commit/1c25bfad93e69ce13f744a2fb919f02ea396a985) | wifi: mwifiex: validate action frame fixed fields |
| 08dac5d44 | [3687d7d48070](https://github.com/gregkh/linux/commit/3687d7d48070838cc2953431b3a27717cab0aaf6) | wifi: mwifiex: validate scan response extents |
| 3a7f60e1d | [d8efd84f4937](https://github.com/gregkh/linux/commit/d8efd84f49379ed28624098821f80e992657d935) | wifi: p54: require a full exp_if record in PDR_INTERFACE_LIST |
| ada0515a6 | [ce858fa6b8a2](https://github.com/gregkh/linux/commit/ce858fa6b8a214dee5adb82358885fa024cdd887) | wifi: p54: validate curve data length in the calibration curve converters |
| 2ab156070 | [8a1f3cf89ddc](https://github.com/gregkh/linux/commit/8a1f3cf89ddcc700e25afe42cfad333059adcc94) | wifi: wlcore: release runtime PM ref on regdomain config failure |
| f7f760a9e | [42d100f5232f](https://github.com/gregkh/linux/commit/42d100f5232f39b8ea7b00a7c2482325c7f032a4) | xfrm: add missing RCU read lock in xfrm_send_migrate_state() |
| b0cd064a8 | [9fa903b24b1f](https://github.com/gregkh/linux/commit/9fa903b24b1f46b4ff5443bcd4aca23e5c57f9c1) | xfrm: hold net_device reference under RCU in bundle creation |

### v7.2.9

| Local | Upstream | Subject |
|---|---|---|
| 3ae3dc01a | [80320b278fea](https://github.com/gregkh/linux/commit/80320b278fea07ffcda3f57b67b61658e0a4e1ca) | ata: libata-scsi: bound the ATA passthru sense descriptor writes |
| bb92bcc8e | [aa5e44b29ffe](https://github.com/gregkh/linux/commit/aa5e44b29ffe4eaa08cc2237fd65bc2596bc023e) | autofs: fix sbi->pipe file reference leak in autofs_kill_sb() |
| 7eb1a3d60 | [e93fad891c72](https://github.com/gregkh/linux/commit/e93fad891c72deb84cae49430163b384ebcc92b1) | Bluetooth: hci_sock: reject out-of-range OCF values |
| 3a124dfd7 | [b0a6cf99afd5](https://github.com/gregkh/linux/commit/b0a6cf99afd57a39598b1beca0e86ef5004980de) | Bluetooth: hci_sock: validate event length before filtering |
| ab32bda7e | [6d91041bb38b](https://github.com/gregkh/linux/commit/6d91041bb38b97e2feb625123cc0529d7b83a0e1) | Bluetooth: RFCOMM: Reject short EA=0 frames in rfcomm_recv_frame() |
| e3d38ac6c | [85136bf22404](https://github.com/gregkh/linux/commit/85136bf22404474a815fc0ed26ec0d1cbc1bc3f9) | bpf: Avoid soft lockup in __htab_map_lookup_and_delete_batch() |
| 0929152ca | [e4a62833adff](https://github.com/gregkh/linux/commit/e4a62833adff6ef0fe7c0b90393204fe3c26b5c5) | bpf: Disallow bpf_skb_pull_data() for LWT_SEG6LOCAL |
| b1f28bf82 | [3b55f350c68a](https://github.com/gregkh/linux/commit/3b55f350c68a0aceff108f47f9d31f47ebffaf7b) | bpf: Fix bpf_skb_change_tail wrt csum partial skbs |
| 074717309 | [4a4852376e3a](https://github.com/gregkh/linux/commit/4a4852376e3a2727ea40e61143d6d7c22bb6dfad) | bpf: Fix bpf_sock context code generation |
| 7663ab6da | [75f8cf22463d](https://github.com/gregkh/linux/commit/75f8cf22463d82bb1fb0239a3d485fc8f4c8ef03) | bpf: Fix out-of-bounds read of rtt_min in sock_ops |
| 7eebabd9e | [953824e508b2](https://github.com/gregkh/linux/commit/953824e508b27d12837e32ef37ef6248e1f6fc7a) | bpf: Fix u32 overflow issue in map batch operations |
| 0921b6a7f | [6db1ce73e985](https://github.com/gregkh/linux/commit/6db1ce73e9853f533eb7f413f14ba00f8ec6f80d) | bpf: Reject dev-bound-only programs on other devices |
| dd5f79a84 | [490a83d6386e](https://github.com/gregkh/linux/commit/490a83d6386eec1d29f470c8d7331677fb46c3b7) | bpf, sockmap: Fix self-redirect copied_seq double-counting |
| bf302395f | [814a81c842bd](https://github.com/gregkh/linux/commit/814a81c842bd88f6bd8a4ce550d560df071a5d03) | bpf, sockmap: Reject max_entries > INT_MAX in sock_map_alloc |
| 8d9923ab7 | [ac704ff08e51](https://github.com/gregkh/linux/commit/ac704ff08e511c87643799c385f55ecd69b85e03) | bridge: check llc_mac_hdr_init() return value in br_send_bpdu() |
| 7455c3b70 | [e5cccdafc855](https://github.com/gregkh/linux/commit/e5cccdafc855cd5f96f4b51d38114a0360b075d7) | drm/nouveau/clk: don't clobber reclock status when restoring volt/fan |
| 84ebf1116 | [aff09d9e37e0](https://github.com/gregkh/linux/commit/aff09d9e37e02dc60bde79035ac15b136d602259) | drm/nouveau/clk: fix list cursor use after loop in |
| 81f24454e | [fefd9480ec36](https://github.com/gregkh/linux/commit/fefd9480ec361969f1a836df46326a1801062c26) | drm/nouveau: fix autosuspend cleanup during teardown |
| fce8dc435 | [67b4411538c8](https://github.com/gregkh/linux/commit/67b4411538c8341692548429d43256f25be99f7a) | drm/nouveau: Fix bridge reference leak in nv1a_ram_new() |
| 9965c7d1c | [5ea72f7b7139](https://github.com/gregkh/linux/commit/5ea72f7b7139b123713a7983448f910bc4514d9e) | drm/nouveau: Fix gem reference leak in validate_init() |
| 09f39f8b6 | [477bc3068fc3](https://github.com/gregkh/linux/commit/477bc3068fc3777b9d8ffd79e265b0dfdf2d3a6b) | drm/virtio: fix object leak in virtio_gpu_resource_create_ioctl() |
| b7106c883 | [7459c0218742](https://github.com/gregkh/linux/commit/7459c021874246c196f397686e100702f059b9e7) | fs: avoid repeated scans in evict_inodes() |
| c122edb11 | [a644f09b2090](https://github.com/gregkh/linux/commit/a644f09b2090ad22a13fbcf9d141084f573108ef) | fsl/fman: Fix clk reference leak in read_dts_node() |
| bdfaf991b | [e9d810279f84](https://github.com/gregkh/linux/commit/e9d810279f84b30738f7790c0ed15f8dd5b9024a) | gpio: arizona: Fix runtime PM leak in arizona_gpio_direction_out() |
| 9320e2356 | [e9438ab5328a](https://github.com/gregkh/linux/commit/e9438ab5328a177c9c0e5df87eb92a7162841e98) | gpio: zynq: fix runtime PM leak on request error path |
| 891982b25 | [d3aba3442798](https://github.com/gregkh/linux/commit/d3aba3442798ce4a4c8ce3104d7b286d61e605f9) | HID: alps: fix use-after-free on input2 registration failure |
| 95b2ce8a1 | [cdb669a3b8f8](https://github.com/gregkh/linux/commit/cdb669a3b8f844aca71fc3224990157d61562165) | HID: quirks: add ALWAYS_POLL quirk for SDINNOVATION gaming keyboard |
| 5866f70f5 | [9aa237cf6649](https://github.com/gregkh/linux/commit/9aa237cf66495b2426ddde8532e9b08a0ed83aaa) | HID: wacom: fix OOB read in wacom_wac_pen_serial_enforce() |
| bf6342527 | [dd47bcf279f1](https://github.com/gregkh/linux/commit/dd47bcf279f1083f09bf5266890b26263361022b) | ip6_gre: Call ip6erspan_tunnel_unlink_md() in ip6erspan_changelink(). |
| 51265292e | [a3f315be9d30](https://github.com/gregkh/linux/commit/a3f315be9d30eeb6938d11fa17fd4b32d52f7c42) | ip_gre: Reject enabling collect metadata through changelink |
| 0a3899685 | [ee319bd3a0e9](https://github.com/gregkh/linux/commit/ee319bd3a0e976af5087cbe59ebc50a66f31d202) | ipv6: do not let ipv6_find_hdr() return an offset past the packet end |
| 234a90d24 | [2d959c75c27f](https://github.com/gregkh/linux/commit/2d959c75c27f90e9ec489d18ce5ee6b852ad4741) | ipv6: sr: enforce exact attribute length for SEG6_ATTR_DST |
| 13e69e2a5 | [d343407b728a](https://github.com/gregkh/linux/commit/d343407b728a80b74be3c24b59f15e60289ea527) | KVM: s390: Fix IRQ injection with SIGP Stop and Store Status |
| 5d4a3dbe9 | [72f9dd522f8d](https://github.com/gregkh/linux/commit/72f9dd522f8d6c5a00be9695c7bb74631eb5069e) | llc: fix skb UAF and leaks on llc_mac_hdr_init() failure |
| 30603bc58 | [72b5b9a28b99](https://github.com/gregkh/linux/commit/72b5b9a28b996e09b8b5b944370c79851bb68f52) | llc: reserve device headroom for allocated frames |
| 4856c276f | [43e746821f5f](https://github.com/gregkh/linux/commit/43e746821f5f5afbbf68e388bf9fbe221e03bfca) | net: atl1: fix soft lockup on out-of-range cmb_tpd_next_to_clean read |
| d10f8e24b | [36c2009d90f2](https://github.com/gregkh/linux/commit/36c2009d90f2210ef92e6f4f2850e8b57b09e754) | net: atl1c: fix soft lockup on out-of-range tpd_cons read |
| 58c374704 | [374bf9e4b90f](https://github.com/gregkh/linux/commit/374bf9e4b90f979e052332c4faca2d745c491a12) | net: atl1e: fix soft lockup on out-of-range hw_next_to_clean read |
| ffb00da3d | [ac4334522e4b](https://github.com/gregkh/linux/commit/ac4334522e4ba4a3b6710dd5d4cc98092824b8ca) | net: ethernet: ti: netcp: fix pm_runtime usage counter leak on error |
| ce276da8e | [2566866fc309](https://github.com/gregkh/linux/commit/2566866fc30965d915d0b52b5c3323b362619f0e) | net: gue: reject invalid REMCSUM offsets |
| 53f41f1f0 | [999e8295bc41](https://github.com/gregkh/linux/commit/999e8295bc41d6ce45b8e54f88150efa96f3f01e) | net: hisilicon: hns_dsaf_mac: fix mdio device leak in hns_mac_register_phy() |
| 68f4d25c7 | [26b2bd70d224](https://github.com/gregkh/linux/commit/26b2bd70d22457556e2fa01cbf1192cb1a94d619) | net: openvswitch: conntrack: avoid modifying shared unconfirmed ct entry |
| 773f0ea47 | [ba3d1f480c7a](https://github.com/gregkh/linux/commit/ba3d1f480c7a3fba963e7867ad6cc557c197acbc) | net/rds: size a connection's path set by the transport it ends up |
| b90a8c934 | [0a5f5d9e94de](https://github.com/gregkh/linux/commit/0a5f5d9e94dead312d32c366b917c64e552b72f7) | net/sched: cls_u32: fix manual hash table handle IDR aliasing *(reverted c8c763e97)* |
| 335f62d11 | [8a60ade2277e](https://github.com/gregkh/linux/commit/8a60ade2277e1f0e0d0578d565354e52292fa46d) | net/sched: sch_hfsc: bound the classify inner-filter walk with a |
| 1199406d8 | [907b978e82cb](https://github.com/gregkh/linux/commit/907b978e82cb4c1c245fc2985bb27c5d5c88c8f6) | net/sched: sch_teql: fix shadowed err in __teql_resolve() |
| 8bdd3abd1 | [3b4e0b0c008a](https://github.com/gregkh/linux/commit/3b4e0b0c008a8c1b474730248cd5b873026c74bd) | net: skbuff: fix pull-bound underflow in skb_checksum_setup_ipv6() |
| 7714b18f8 | [9d565b6b72fe](https://github.com/gregkh/linux/commit/9d565b6b72fe3f41fd43636e143072848105189f) | net: usb: catc: bound the RX packet length in catc_rx_done() |
| 94dedc69f | [f75f21ef3628](https://github.com/gregkh/linux/commit/f75f21ef36285e5f56ee0c428bd2909ee81165b9) | net: usb: cdc_mbim: add MeiG Smart SRM821 to ZLP whitelist |
| f175644ce | [c06bde80ae7a](https://github.com/gregkh/linux/commit/c06bde80ae7a7b595732f7cabcb92cf08db9d56a) | net: usb: sr9700: include receive overhead in the length check |
| 6d10e3282 | [1b9b5323725e](https://github.com/gregkh/linux/commit/1b9b5323725e458906c7620a3bc10398b51ad954) | netfilter: ip6t_rpfilter: reject routes without inet6_dev |
| dbd5c54dc | [273f9d667cde](https://github.com/gregkh/linux/commit/273f9d667cde649f8de9d72b1303cc2f4b658c50) | nfc: llcp: drop truncated I/RR/RNR PDUs in nfc_llcp_recv_hdlc() |
| f3ebf9a63 | [bf1460acdf8c](https://github.com/gregkh/linux/commit/bf1460acdf8cf5a07c819f59785d40f20d113099) | nfc: llcp: Fix list corruption / refcount desync in |
| 01d03d6c0 | [7dcf371a3563](https://github.com/gregkh/linux/commit/7dcf371a35632f035baf77bcf2c129165f772ce4) | nfc: llcp: fix slab-out-of-bounds reads when logging service names |
| 99633ecac | [408cff6bd606](https://github.com/gregkh/linux/commit/408cff6bd60636df201274d320edfdfde9ed41db) | nfc: llcp: fix WKS SAP hijacking via prefix match in |
| 9c44f6e0c | [686f942332b1](https://github.com/gregkh/linux/commit/686f942332b1667f13f3b8d6a2f50bcfbf42e277) | nfc: nfcmrvl: validate helper command length before pull |
| 49dbc9091 | [b61732f47316](https://github.com/gregkh/linux/commit/b61732f47316d45f27706db7812950145d3327b5) | nfc: pn533: fix OOB read in pn533_acr122_is_rx_frame_valid() |
| 1b2453997 | [092c6a605cbd](https://github.com/gregkh/linux/commit/092c6a605cbd6414ef499834c2e0da69c2c3388e) | nfc: port100: reject frames whose declared length exceeds the received data |
| 7a4227254 | [7f2ea5ed588c](https://github.com/gregkh/linux/commit/7f2ea5ed588c03d481f0301e6c3d4240132383fb) | nfc: st21nfca: validate ISO15693 inventory length |
| 7128100ae | [a653c01ce447](https://github.com/gregkh/linux/commit/a653c01ce447f10c36b901646888c0330363af4f) | nfc: st21nfca: validate received frame size |
| 1ca988790 | [525c0edc032b](https://github.com/gregkh/linux/commit/525c0edc032b3297d0c1056cf1fa20cf1f9e6184) | ocfs2: make ocfs2_calc_xattr_init() return void |
| fb6489708 | [94b7e3a7e871](https://github.com/gregkh/linux/commit/94b7e3a7e871ae27d4935c76959dfc61829f27f9) | parisc: Increase kernel stack size to 32kb |
| 2607672ef | [289e99e7a263](https://github.com/gregkh/linux/commit/289e99e7a263c6fd6a5d07d6d8f2156b70f3a9d5) | parisc: parse early parameters in setup_arch() |
| 1b033e058 | [1d9bb9c87063](https://github.com/gregkh/linux/commit/1d9bb9c870632adea249cfdec49ac37e6f069164) | pinctrl: single: free the IRQ on domain creation failure |
| 112b18f10 | [58eb1b3325ed](https://github.com/gregkh/linux/commit/58eb1b3325edac42dc6df72c80962bd53a3c8ca7) | rds: ib: Clear the sg list when mapping an MR fails |
| 1b84a7433 | [f6f2985eabdb](https://github.com/gregkh/linux/commit/f6f2985eabdb2bfdc82ce90a1ea3ec53ba795f34) | s390/cio: Check pmcw.dnv before pmcw.ena in I/O entry points |
| 5eb15e09f | [5b76268dac96](https://github.com/gregkh/linux/commit/5b76268dac968612f7283d59b539036de955b7d9) | s390/cio: Fix NULL pointer dereference in ccw_device_get_util_str() |
| f3f7977c3 | [f4d04425e66a](https://github.com/gregkh/linux/commit/f4d04425e66af2ecee9d1a49ae0484436f3c2fd1) | s390/cmf: Fix virtual vs physical address confusion |
| fbaf8404d | [012bfcd5a510](https://github.com/gregkh/linux/commit/012bfcd5a51082d5a65f096dfb9ca652b5267965) | s390/debug: Fix NULL pointer dereference in debug_info_copy() |
| 6bf6ea3de | [bce07e2f37b5](https://github.com/gregkh/linux/commit/bce07e2f37b5e4a427d36fd6b1c14067b27591db) | scsi: libiscsi_tcp: Check the data direction of a Data-In PDU |
| 0b5a5752c | [42d1221d321e](https://github.com/gregkh/linux/commit/42d1221d321e55afc7bba9109a77aaf5a817c8a3) | scsi: megaraid_sas: Protect megasas_get_ctrl_info() in |
| 67705621d | [d2c31b837406](https://github.com/gregkh/linux/commit/d2c31b837406395e576afeb25958c98e9938f3f6) | sctp: avoid livelock while updating retransmit path |
| 53ef5ef79 | [4498467a8af0](https://github.com/gregkh/linux/commit/4498467a8af06cfa3d71cb04bd7c4170dec8f449) | sctp: discard the rest of the packet on a stale-cookie error |
| 99cba723a | [d22c3e0088e8](https://github.com/gregkh/linux/commit/d22c3e0088e85be8131f7a9283f759cdbb20726d) | selftests/ftrace: Fix unique symbol check in |
| 14f0e8c91 | [1f7745fb3580](https://github.com/gregkh/linux/commit/1f7745fb3580152ca902ef181b605f33cabfb1d0) | squashfs: Add dictionary size range check to prevent |
| efee409cb | [eaab8cab451b](https://github.com/gregkh/linux/commit/eaab8cab451b9502ce224cd202550375b894a467) | tcp: Skip cond_resched() in inet_csk_listen_stop() under BPF context *(reverted bf363e7ed)* |
| 4c2706dc1 | [a92e1a412c53](https://github.com/gregkh/linux/commit/a92e1a412c53dc0d9ad639e7abf8b3fc70a5b6ad) | tg3: clean up PHYLIB resources on probe failure |
| 115e31b8b | [8e1937fed673](https://github.com/gregkh/linux/commit/8e1937fed6738460554ec123c64839e2445e7d53) | tipc: Fix a data race on mon->peer_cnt in mon_timeout() |
| a155a065f | [cd5dd68267c4](https://github.com/gregkh/linux/commit/cd5dd68267c4238795fadaf02b3575ca3f8a6500) | vlan: ensure sufficient headroom in vlan_dev_hard_header() |
| 7e8e332f9 | [db6365ced4d5](https://github.com/gregkh/linux/commit/db6365ced4d5855e321f772b240c0e473bcfcdd5) | workqueue: Fix NULL current_pwq deref in flush dependency check |
| a9ad26865 | [4fde44822512](https://github.com/gregkh/linux/commit/4fde448225123442c5796f54b7a4400e2d3cbaf6) | x86/PCI: Disable enhanced atomics on AMD NBIO 7.7 and 7.11 |
| ed8ad9c33 | [70504de0bb62](https://github.com/gregkh/linux/commit/70504de0bb627848667207bec7ccfd647deb8814) | xsk: Use a 32-bit compare in xsk_map_gen_lookup |

### v7.2.10

| Local | Upstream | Subject |
|---|---|---|
| 046bbf6d0 | [0b7bd20f6379](https://github.com/gregkh/linux/commit/0b7bd20f6379bc5e431fd74d866390f5b5b63f3c) | ALSA: caiaq: unregister the input device when probe fails |
| 508b859be | [f1d565dc9295](https://github.com/gregkh/linux/commit/f1d565dc92955f05383794e0fa27e61ee0555027) | ALSA: core: Define auto-cleanup for snd_card_free() |
| f9da80d39 | [4fa0c91c2c4c](https://github.com/gregkh/linux/commit/4fa0c91c2c4c604e6080690a698d4c6405ba96ca) | ALSA: ctxfi: Fix silent playback on Titanium HD (SB1270) |
| 4d11b1481 | [61b0a5a114fa](https://github.com/gregkh/linux/commit/61b0a5a114fa4552892da5c0ff2f42e63bf08c6b) | ALSA: line6: reject oversized playback packets |
| f6452a588 | [95b2e0361c88](https://github.com/gregkh/linux/commit/95b2e0361c88753afa030c10698be0a1a5b67650) | ALSA: seq: Serialize compat port-info ioctls |
| 8b8b29acf | [86f86e6fdedc](https://github.com/gregkh/linux/commit/86f86e6fdedc33c5b8d38b9208b350f8accf57ee) | ALSA: ua101: reject mismatched capture/playback packet sizes |
| 8a5b0e20b | [6eda8938a790](https://github.com/gregkh/linux/commit/6eda8938a790f65bd24fcfaae7b40ad4613fb7a2) | ASoC: codecs: rt274: Fix format setting for 44100 rate |
| 373818d60 | [e31ae4aeb049](https://github.com/gregkh/linux/commit/e31ae4aeb049983fe3be0cf1e12c8074811a7685) | ASoC: wm8903: Move the DRC QR threshold to the register that holds it |
| ff6facdcf | [40eb4b18ad16](https://github.com/gregkh/linux/commit/40eb4b18ad167b63644c27fa67a7400ba050379a) | Bluetooth: btintel: fix buffer over-read in btintel_hw_error() |
| dcb9f8ed5 | [c9c15d4d8956](https://github.com/gregkh/linux/commit/c9c15d4d8956df8c564f7c210e4dc5b9b820d97a) | Bluetooth: btintel: validate DDC record lengths |
| 18bb7cbdd | [f4845ab191a4](https://github.com/gregkh/linux/commit/f4845ab191a4f686a5da481fbba90ed73bb693b0) | Bluetooth: hci_core: Serialize ACL scheduling with channel deletion |
| 118bef33f | [de1eab13efef](https://github.com/gregkh/linux/commit/de1eab13efef83fd2b76f4688de5bf672644596f) | drm/radeon: Read the VRAM VBIOS signature with readb() |
| 3541a063e | [dd30c10ff60d](https://github.com/gregkh/linux/commit/dd30c10ff60d2b30386c23bb7c61cc97f2385c97) | iio: accel: kxcjk-1013: reject duplicate event disable |
| cf71e1066 | [d380bf5f94a8](https://github.com/gregkh/linux/commit/d380bf5f94a892e546d9a94e8557ad866b043a2a) | iio: accel: sca3000: fix frequency divider condition check |
| e40806332 | [91908c0a78ba](https://github.com/gregkh/linux/commit/91908c0a78baddc8572aa3ab69e62ee2eb496ba4) | iio: adc: max1363: sign-extend bipolar differential channel reads |
| 5e4c8b86a | [2cdc7ef31827](https://github.com/gregkh/linux/commit/2cdc7ef31827db4fbc6283750420639569e1f0e9) | iio: adc: sun4i-gpadc-iio: clean up on thermal zone registration failure |
| e48558408 | [8b958dd214ad](https://github.com/gregkh/linux/commit/8b958dd214ad0c003f56549e9e039cb8067dc1a2) | iio: adc: sun4i-gpadc-iio: drop underflowing pm_runtime_put() calls |
| 0058cecdd | [84bb0fc46ccf](https://github.com/gregkh/linux/commit/84bb0fc46ccf6a545b8fdf57cda83770186ed8dd) | iio: buffer: serialize buffer teardown with mode claims |
| 796e353c6 | [63213927b141](https://github.com/gregkh/linux/commit/63213927b141085b6c8719b8037dab3074b7e0fe) | iio: light: gp2ap020a00f: drain irq_work after free_irq |
| 67c2b658e | [e8dd273d199f](https://github.com/gregkh/linux/commit/e8dd273d199f5bbe295a8e3d8b777c5505b6b2e1) | iio: proximity: isl29501: Fix return type of isl29501_register_write |
| d2587f58a | [4daa9ca557b4](https://github.com/gregkh/linux/commit/4daa9ca557b4b98ae1ad38a6d1deaa3e31eb8edf) | iio: proximity: pulsedlight: fix iio_device left registered on PM setup failure |
| 6b7488691 | [2a57b9246cec](https://github.com/gregkh/linux/commit/2a57b9246cecd5dd797a42eb310d6c8816f26d9e) | iio: trigger: cancel reenable_work before freeing trigger |
| a42cb2be0 | [3bf8d603fd45](https://github.com/gregkh/linux/commit/3bf8d603fd45649c106cae6290a10f20b1bbb569) | Input: atkbd - skip deactivate for Lenovo IdeaPad Slim 3 15IWC11 |
| 74eacafed | [a215720959c5](https://github.com/gregkh/linux/commit/a215720959c5450b3699e243904b39c3f8f68888) | Input: s6sy761 - fix resume ordering and restore sensing |
| bc2123a0d | [8ec454dcd00c](https://github.com/gregkh/linux/commit/8ec454dcd00ce3375119111c6394964455b36d0d) | ipv6: sr: use skb_get_hash_net() in seg6_make_flowlabel() |
| d00116929 | [616cf5c06934](https://github.com/gregkh/linux/commit/616cf5c06934364ab1002b420ebe975850b4b208) | ipvs: do not create invisible templates |
| 0a5e1e76b | [f96e91748f63](https://github.com/gregkh/linux/commit/f96e91748f6304668fe647e686d199d7207d36f1) | ipvs: filter some flags received in the backup server |
| 47b5950bb | [bdac17779f46](https://github.com/gregkh/linux/commit/bdac17779f46817f60103baf09f0370546c3f023) | ipvs: fix missing counter decrement in lblc |
| 1689ea9f1 | [22ab0647764c](https://github.com/gregkh/linux/commit/22ab0647764c38924669673634ae333578d77768) | kasan: unpoison task stack below watermark only in generic mode |
| 795aa95bd | [242935adfeb0](https://github.com/gregkh/linux/commit/242935adfeb096f09b29fb2cfcf12f9eb2911fc6) | net: systemport: Fix RUNT MIB counter register offset calculation |
| 8e35c913c | [0f2fd31f63c6](https://github.com/gregkh/linux/commit/0f2fd31f63c65c409bd336af3a42d478a9207c1f) | net: usb: qmi_wwan: add Quectel EG120K-EA |
| 02a04c547 | [a442c8a89fb9](https://github.com/gregkh/linux/commit/a442c8a89fb9c531f9d6ab86120c31decd778d51) | netfilter: ipset: do not update comments from kernel-side adds |
| e00dac27d | [747928b5d4ff](https://github.com/gregkh/linux/commit/747928b5d4ff8c8de55138a54c13980e4bb88578) | netfilter: nft_flow_offload: drop flowtable reference on init error path |
| 5a7010df5 | [30724547b221](https://github.com/gregkh/linux/commit/30724547b221e0e670ddfef140fc7d816b2aaec6) | of/irq: Fix remaining refcount leaks in of_irq_init() |
| 710fcf5cc | [21c89ff1fc86](https://github.com/gregkh/linux/commit/21c89ff1fc86ffa517f3a9ca1ba5c48e9e37c1ba) | of/overlay: don't create "//" paths for fragments targeting the root |
| af1cc7c81 | [1d62f0f2bc7e](https://github.com/gregkh/linux/commit/1d62f0f2bc7edb12ed09f71203df0e47fa4efca4) | of/overlay: don't leak fragment references when changeset init fails |
| e02e9860d | [814f2da69957](https://github.com/gregkh/linux/commit/814f2da6995772c07a7c9c2cc6028b6e3f3ecc9c) | of/overlay: put property on deadprops only after changeset add succeeds |
| 47b7c024e | [3cdeaef1754a](https://github.com/gregkh/linux/commit/3cdeaef1754ab8155cdd828c958ada3d36e9ad9a) | r8169: disable EEE on RTL8168h/8111h |
| d5b6fc618 | [6a4117eee82d](https://github.com/gregkh/linux/commit/6a4117eee82dd85f11bf898bf66026764011eeb6) | rtc: ac100: Assign .num before accessing .hws |
| cfce90c20 | [4f1da630d13d](https://github.com/gregkh/linux/commit/4f1da630d13de0370e2f6361f961f1c8b384af1c) | sctp: check RCV_SHUTDOWN after the sendmsg connect wait |
| aeb85557d | [9d8955281d92](https://github.com/gregkh/linux/commit/9d8955281d9229a899e2041659a59b389027b711) | serial: vt8500: Fix clock reference leak in vt8500_serial_probe() |
| a3cbcafb8 | [1b92780ae4fc](https://github.com/gregkh/linux/commit/1b92780ae4fc3be64f05d97ed8833c445e73b0cf) | tcp: refresh TS.Recent for accepted old ACKs |
| c377ce4b2 | [80756e263846](https://github.com/gregkh/linux/commit/80756e263846ab694984e749e8c626897331438f) | thunderbolt: Reject oversized XDomain properties responses |
| 951dca6e7 | [9b522400bf5c](https://github.com/gregkh/linux/commit/9b522400bf5c082feb9a0037a053ea822a2c7e4d) | tpm: fix off-by-four bounds check in tpm2_get_random() |
| 13184036e | [615f35fd5aee](https://github.com/gregkh/linux/commit/615f35fd5aee169cc4881a8594f2fa234a4d0bb8) | tty: amiserial: fix broken TIOCMIWAIT |
| 14095a606 | [03b49c991abb](https://github.com/gregkh/linux/commit/03b49c991abb8d021ca6fe51cd173447236b0552) | tty: vcc: hold port lock when clearing tty pointer in vcc_cleanup |
| 63ca43e08 | [1f71f565e358](https://github.com/gregkh/linux/commit/1f71f565e3585da1098ff19ca3c24687dab59185) | tty: vcc: zero-initialize control packet in vcc_send_ctl() |
| 6b1bfb773 | [5b114bfc1dfd](https://github.com/gregkh/linux/commit/5b114bfc1dfd88f9d50822d532f7f1fce0f7388a) | tty: vt: fix memory leak in vc_allocate() |
| 7d644f02d | [be4219dd9860](https://github.com/gregkh/linux/commit/be4219dd98608736e13e0b790ef742b76a13254d) | USB: cdc-acm: fix racy TIOCMIWAIT implementation |
| 8a8fb55dd | [dc614d6bc991](https://github.com/gregkh/linux/commit/dc614d6bc991740d41d5a99ac7765c4b675dda88) | USB: cdc-acm: skip URB restart in port_shutdown if disconnected |
| 9629096d1 | [9062d50e75c2](https://github.com/gregkh/linux/commit/9062d50e75c24dc7911be05c9b1719b3b256af15) | usb: gadget: f_uac1_legacy: validate bRequest index in generic_{set,get}_cmd |
| fefb71c2d | [901197dd4c7d](https://github.com/gregkh/linux/commit/901197dd4c7dcffbf97426487d4c047555c98554) | usb: ohci-da8xx: disable controller wakeup on cleanup |
| f40b57a4e | [8dd8451c527e](https://github.com/gregkh/linux/commit/8dd8451c527e2a723bca20da5a6d724b8592551f) | usb: ohci-s3c2410: disable controller wakeup on removal |
| f78bbfffb | [08b2ccd7eb7e](https://github.com/gregkh/linux/commit/08b2ccd7eb7e41f77a04a09112ca3edcc588e3f0) | usb: ohci-st: disable controller wakeup on removal |
| 849881047 | [d84e27d87738](https://github.com/gregkh/linux/commit/d84e27d87738634b92001500435ae4dadba10a13) | USB: serial: cp210x: add Corsair AX1500i Power Supply |
| d94179a9c | [63594e8ffe09](https://github.com/gregkh/linux/commit/63594e8ffe097bc0b7639936f33799a7653dded2) | USB: serial: fix dynamic id driver deregistration race |
| a2196ad44 | [7f11480cda08](https://github.com/gregkh/linux/commit/7f11480cda081de78a05d8c97073df66326b50b3) | USB: serial: option: add Compal EXM-G1x support |
| 18c38edda | [cd2434019948](https://github.com/gregkh/linux/commit/cd243401994880b8b6810c53177bce56eebaece5) | USB: serial: option: add Quectel EG060W |
| fc24e8b64 | [6177bcd94be8](https://github.com/gregkh/linux/commit/6177bcd94be83f80a032c2e69a06606d325335b9) | USB: serial: option: add Quectel RG660QB |
| 6becd5027 | [35c950c9ec2c](https://github.com/gregkh/linux/commit/35c950c9ec2c4c4d45dc9b63cfe8fca774ce33a0) | USB: serial: option: add support for SIMCom SIM8260C |
| 46bceb99b | [ec06546b43b6](https://github.com/gregkh/linux/commit/ec06546b43b612cefc851558981b4955c0ef9e46) | USB: serial: quatech2: fix baud rate overflow |
| bee99134a | [afc235a21736](https://github.com/gregkh/linux/commit/afc235a217360c6859068d2e37a4df305c4d1be2) | USB: serial: ssu100: fix baud rate overflow |
| 65c59b593 | [8a0200d14acd](https://github.com/gregkh/linux/commit/8a0200d14acd9db388b85cd016e68a4e60d900ec) | usb: storage: sierra_ms: reject short SWoC info transfers |
| 60bbbe97a | [6c51f09c6db5](https://github.com/gregkh/linux/commit/6c51f09c6db5868a5090e8dd4d7764660c87f1ad) | usb: typec: ucsi: Get the connector fwnode based on reg value |
| 9ac5f9a5b | [0928ed9bd794](https://github.com/gregkh/linux/commit/0928ed9bd7946baee911efa401088697836e3b1e) | vt: skip screen update for DEC alignment test on backgroup consoles |
| 61c6df4ad | [93ce8ea70451](https://github.com/gregkh/linux/commit/93ce8ea70451e800601bc9444aa33043de15d67b) | wifi: ath9k: reject short WMI command responses |
| f982180cd | [f8ebe286394c](https://github.com/gregkh/linux/commit/f8ebe286394c0bbb4a6dbacb182a34ab6376922d) | wifi: iwlegacy: 3945: free EEPROM data on remove |
| b36f1db4a | [67a9e80c3ca2](https://github.com/gregkh/linux/commit/67a9e80c3ca20c9044cd6ee72cd6278dd19b5023) | wifi: mac80211: drain PS delivery work during station teardown |
| 816d86a01 | [5bfd4b0b40b7](https://github.com/gregkh/linux/commit/5bfd4b0b40b79781d900cb2f7da0685070f53c67) | wifi: mac80211: handle empty FILS association request payload |
| dbcaff6e7 | [7325a44474f2](https://github.com/gregkh/linux/commit/7325a44474f20c1393a1c114c6811abce6ddfaf4) | wifi: mac80211: release mesh path quota on failed additions |
| baed38a40 | [089e58805c45](https://github.com/gregkh/linux/commit/089e58805c452e52179482b1025a8e309a57f801) | xen/netfront: drop RX packets with a short Ethernet header |

### v7.2.11

| Local | Upstream | Subject |
|---|---|---|
| c17b029c9 | [a9cd14bfb0c1](https://github.com/gregkh/linux/commit/a9cd14bfb0c113f1cd77be4349784663bec71bb4) | arm64: irq: exclude the softirq stack switch from KCOV |
| 0dea15c49 | [381a0925c556](https://github.com/gregkh/linux/commit/381a0925c556a8d91a80a9b9e3e86651d60ffee3) | Bluetooth: hci_sock: Serialize dead-device detachment |
| 06b1b6b38 | [86ef0f58bdec](https://github.com/gregkh/linux/commit/86ef0f58bdecdedb3a1240971c56d71b7e4ce3fc) | Bluetooth: MGMT: Fix status of pending commands flushed on power off *(reverted 37098ed7b)* |
| 351dbd5c4 | [1fd742c74799](https://github.com/gregkh/linux/commit/1fd742c7479961da6d0bb794ef8ac6b7b9442847) | btrfs: scrub: fix local_root reference leak in scrub_print_warning_inode() |
| 68a6469ff | [75f4197f1e11](https://github.com/gregkh/linux/commit/75f4197f1e11d2eb75c2d6f916a7d4764db621e5) | dcache: don't put a mountpoint on a dentry that's being removed |
| 94972216c | [3195e0daf590](https://github.com/gregkh/linux/commit/3195e0daf590683992edb4eed32269e569e04924) | dm-crypt: reject the lmk IV mode with AEAD ciphers |
| 6da4819db | [9b3fcf519d37](https://github.com/gregkh/linux/commit/9b3fcf519d370df94a56f3b272d9eddffffa5be8) | dm ioctl: don't let data_start run past the buffer |
| ab8a0920e | [fcbde6227fcc](https://github.com/gregkh/linux/commit/fcbde6227fcc53c73f08c56b2539e462d545cac6) | dm-snap: reject the transient exception store for snapshot-merge |
| 0d0c83246 | [b41ff8b52927](https://github.com/gregkh/linux/commit/b41ff8b529278216cba22a5dcdc93fea2a3a9619) | drm/vc4: Free the BO cache size list on teardown |
| 461d04c48 | [f202578efc73](https://github.com/gregkh/linux/commit/f202578efc738b883cfa04889eb97328914265a7) | flow_dissector: avoid u16 truncation of hlen in bpf_flow_dissect() |
| 2f68267af | [99bda1ecbd56](https://github.com/gregkh/linux/commit/99bda1ecbd56905f8bd934b9cdccd3bd251192b1) | flow_dissector: avoid u16 truncation of skb->len when computing thoff |
| 71bb32cd5 | [af0524bf4ce1](https://github.com/gregkh/linux/commit/af0524bf4ce1a4cbd2946aa81751582951cfcab5) | ibmveth: h_free logical LAN on open-fail after register |
| 343e7decc | [f321cc430c49](https://github.com/gregkh/linux/commit/f321cc430c49b6c1be0d53f2ef19d8342d8029cc) | Input: ati_remote2 - fix type confusion in device attribute handlers |
| 66690e58e | [c97426ec649d](https://github.com/gregkh/linux/commit/c97426ec649d99596d8969e1a052c16b14b7b485) | ipv6: do not warn on route notification size race |
| dfeccd9c4 | [dd3ea3fcba7c](https://github.com/gregkh/linux/commit/dd3ea3fcba7c75493760cdbccd35f029597e8d5e) | KEYS: Fix add_key() race with keyring restriction |
| f192c2203 | [0f4d4424fc1d](https://github.com/gregkh/linux/commit/0f4d4424fc1d651ec3fa63a0a8060ba9087eb0ec) | mmc: cavium-octeon: destroy slot platform devices on remove |
| 95c292c9b | [29ee8cf18a21](https://github.com/gregkh/linux/commit/29ee8cf18a21b02cd0b2e35f741b61cd1fe3e14e) | mmc: cavium-thunderx: destroy slot platform devices on remove |
| a2601e103 | [32bf92416614](https://github.com/gregkh/linux/commit/32bf92416614a1e3ff3524fc6b780259c7aad3ef) | namespace: check a submount for references right before unmounting it |
| 989f79c73 | [3c6a4b11330f](https://github.com/gregkh/linux/commit/3c6a4b11330fe424557538a98fca9f0a4c5bf313) | net: openvswitch: validate transport header presence in set_ipv6_addr |
| 39b364677 | [64a6b36b0e18](https://github.com/gregkh/linux/commit/64a6b36b0e1855288080bc5f89769f27d6dc03c8) | net/smc: protect clcsock lifetime in smc_getname |
| dfca97534 | [c63ce7b9c7e7](https://github.com/gregkh/linux/commit/c63ce7b9c7e7b68267899e4a0fc14b35d2c1dfcc) | net: stmmac: Do not advertise S-VLAN stripping when it is disabled |
| 494796a99 | [489114c9ecae](https://github.com/gregkh/linux/commit/489114c9ecae44e523361a4b3e610ee5ebd9189c) | net: team: free skb when broadcast has no txable port |
| 343cac7ee | [9b6c20f78847](https://github.com/gregkh/linux/commit/9b6c20f788472d2042717a3c2f1bc60b2b77083e) | net: usb: ax88179_178a: fix rx frame length for non-last packets |
| 2a080c64b | [aaaaf87ea99b](https://github.com/gregkh/linux/commit/aaaaf87ea99b8766c9a8aa0e71aa42e6bc8a5320) | openvswitch: fix soft lockup in the netlink flow dump |
| 17203947a | [85de8b3a5eaa](https://github.com/gregkh/linux/commit/85de8b3a5eaa23d153aff4c7c83dddbc949064c9) | scsi: qedi: Initialize callback state before registration |
| 6b76b2302 | [538b529509c7](https://github.com/gregkh/linux/commit/538b529509c7ab0d909cb65bb7264edca1788d30) | sctp: copy zeroed stats to user in sctp_getsockopt_pr_streamstatus() when !streamoute |
| d0c8259b1 | [28b7260548af](https://github.com/gregkh/linux/commit/28b7260548af3d35773477993ad4e4de41578dd7) | selinux: preserve NATIVE_LABELS on already-initialized sb in set_mnt_opts |
| e6a89484a | [3acdd44385bc](https://github.com/gregkh/linux/commit/3acdd44385bc7e2e57605e073691ce69cc5a960d) | tipc: destroy topsrv workqueues before closing connections |
| 02655a803 | [d0305f8d9002](https://github.com/gregkh/linux/commit/d0305f8d90029556260c6824b61c493c424eba9e) | wireguard: noise: reject response consumption after intermediate initiation |
| 1a08536c8 | [980db94e3eee](https://github.com/gregkh/linux/commit/980db94e3eeefdd8a1c46f86412c33a7f7806f51) | workqueue: Fix NULL current_pwq deref in chained work check |
| 220df27fd | [93ccaf1c26e2](https://github.com/gregkh/linux/commit/93ccaf1c26e2133396173b76a071e59024daa622) | xen/netfront: don't leak the skb when xennet_fill_frags() fails |

### v7.2.12

| Local | Upstream | Subject |
|---|---|---|
| 8236bc7b6 | [b3e6212dea2e](https://github.com/gregkh/linux/commit/b3e6212dea2e4328a841ceb37f377583176dc735) | KVM: x86: Use active memslots for the per-vCPU MMIO cache |
| 6f2e642b5 | [90201351a862](https://github.com/gregkh/linux/commit/90201351a862182bdabfc1ad1c97b1e1b6ed5931) | wifi: atk9k: Revert "wifi: ath9k: reject short WMI command responses" |

### v7.2.13

| Local | Upstream | Subject |
|---|---|---|
| 482b0011e | [bcec7fc2e224](https://github.com/gregkh/linux/commit/bcec7fc2e224088daf94448d663b02e0d0b9c717) | 9p: free the session after a grace period |
| 804ffe770 | [59e483739f2f](https://github.com/gregkh/linux/commit/59e483739f2fd14327ece3f60c4995d060ca46b7) | afs: free the super info after a grace period |
| 91fcb199a | [8b08b98796d2](https://github.com/gregkh/linux/commit/8b08b98796d2da103f2432550c14a7c687e72080) | ASoC: cs42l52: Fix the NG Type Switch bit |
| 08456e6b7 | [203436d2aeb7](https://github.com/gregkh/linux/commit/203436d2aeb7093290459e344e1912a418a6ebfd) | ASoC: cs42l56: Put the Limiter Cushion control on the limiter |
| 16c4f1a23 | [f7934340c56a](https://github.com/gregkh/linux/commit/f7934340c56a84fc1b246ebf6b2e806d775f3b54) | ASoC: max98371: Fix the Speaker DHT Min Volume bits |
| d55d042bc | [b26edc925c1c](https://github.com/gregkh/linux/commit/b26edc925c1cfa0184cd270ed81d4833db045ce0) | ASoC: pcm3168a: Fix the DAC zero flag polarity bit |
| ae5b2e280 | [d0567ca9a2fa](https://github.com/gregkh/linux/commit/d0567ca9a2faa33efbe5ae84ef7b86423a93bffd) | ASoC: wm8978: Fix the 128x oversampling switch bits |
| 480ce9b87 | [8070ed578b6b](https://github.com/gregkh/linux/commit/8070ed578b6b9134e045627fb745c887a806d46e) | calipso: keep BIG TCP payload_len in calipso_skbuff_setattr() |
| 3adcf6f6f | [2ccb8878c149](https://github.com/gregkh/linux/commit/2ccb8878c149443c6acf628b438c9c942c20abb2) | dm cache: fix demotion stats in passthrough mode |
| bd271d159 | [bc9781c0247d](https://github.com/gregkh/linux/commit/bc9781c0247de107876f32929f1637db93a42b34) | dm cache: fix issue with background work locking |
| b4613eacf | [2ee9836545e6](https://github.com/gregkh/linux/commit/2ee9836545e690c9e66ec203445d7705959fd7a8) | drm/amdgpu: Fix VCE 3 ring align_mask |
| 80b36c823 | [752480ad6296](https://github.com/gregkh/linux/commit/752480ad62964edf0254e151110d3e53a7cb37de) | drm/amdgpu/sdma3: Work around POLL_REGMEM / FENCE hang |
| 4b72dd599 | [5046d2880fec](https://github.com/gregkh/linux/commit/5046d2880fec7d49ebed2fd2866747ee1d06ad71) | ipv4: avoid divide by zero in fib_rebalance |
| c44764408 | [beabbafdd0f6](https://github.com/gregkh/linux/commit/beabbafdd0f6779813a7656baa1b412b19bda911) | net: au1000: move setting of netops to fix crash |
| 93021fb70 | [89771ce4f8f6](https://github.com/gregkh/linux/commit/89771ce4f8f67dcffae561b2ccac95c0f6e3aa01) | net: bcmgenet: unshare the skb before writing the control block |
| 68c509290 | [d71483f0716e](https://github.com/gregkh/linux/commit/d71483f0716e7ae98578817bfdc8a5b822d250f8) | net: ethernet: aeroflex: move setting of netops to fix crash |
| 1d7d1327f | [c9f8ce62a5fa](https://github.com/gregkh/linux/commit/c9f8ce62a5faa73515ff5457716bd7306d20fd93) | net: ethoc: move setting of netops to fix crash |
| 98848f505 | [0d9342701f14](https://github.com/gregkh/linux/commit/0d9342701f14ec0a9465772b7cd5d515c1ecd818) | net: hisilicon: hip04_eth: Move setting of netops to fix crash |
| 64a4785b4 | [444889dfa27b](https://github.com/gregkh/linux/commit/444889dfa27b54b39026e962464b1f8f9093e1ea) | net: hisilicon: hisi_femac: Move setting of netops to fix crash |
| e38bd89f4 | [a3eef3d2cca0](https://github.com/gregkh/linux/commit/a3eef3d2cca032d8768b5eb07aab0f46b79bfd8a) | net: mv643xx: move setting of netops to fix crash |
| 45dfee708 | [1d2929d0850f](https://github.com/gregkh/linux/commit/1d2929d0850fff683b8aff051275945e65f082c8) | net: psp: do not inherit the Rx association on clone |
| 09c1fb1c0 | [aa07285705f8](https://github.com/gregkh/linux/commit/aa07285705f8d5bac464eb1c5b7412f8e88b91e1) | net: stmmac: dwmac1000: clear the RGMII status interrupt |
| f9c2d9af8 | [f88bb3606e4b](https://github.com/gregkh/linux/commit/f88bb3606e4bd11ee035b682cddc2999e604609a) | netlink: avoid hashing the network namespace pointer |
| a5f395f8e | [b963f2345fa2](https://github.com/gregkh/linux/commit/b963f2345fa20417401c51a69dedb6a58eea33a9) | nios2: fix __wsum type degradation in csum_fold() |
| c64ccdb59 | [a79899ca38af](https://github.com/gregkh/linux/commit/a79899ca38af4ce5518a59a22f0eb1f59f7e6089) | ntfs: fix undefined behavior in mft/index record size calculation |
| 1ff05837a | [0f8b5d90d179](https://github.com/gregkh/linux/commit/0f8b5d90d179b9639be1dbeff59d6d971e6b0527) | PCI: Ignore Immediate Readiness on Samsung 990 PRO and 990 EVO Plus *(reverted 30a2f95c7)* |
| 349d5a05f | [1cca81a683da](https://github.com/gregkh/linux/commit/1cca81a683da7f0ef2fbaf34442376044cbbad22) | pinctrl: amd: Clear S4 wake bits when firmware has _AEI |
| 46fe1ce2e | [40bb03d3ea6f](https://github.com/gregkh/linux/commit/40bb03d3ea6f6a915218508819ecc4d7a7fa260d) | pipe: preserve existing fasync readers on writer setup failure |
| f712e7071 | [a58cbc8b36ec](https://github.com/gregkh/linux/commit/a58cbc8b36ec0cd00d2ba3de7d003de818a27523) | power: supply: ds2780: Fix ds2780_get_capacity() returning raw value |
| d97a9f7b3 | [b264d8422779](https://github.com/gregkh/linux/commit/b264d8422779d69febce914efc47a92a85cc382c) | s390/ctcm: Prevent XID null dereference |
| 1b7f116a4 | [8ac60ae2a307](https://github.com/gregkh/linux/commit/8ac60ae2a307a50b599bf5d300b448d638f3ba29) | s390/pci: Fix leak of uninitialized kernel data in SCLP report |
| 9eb4485ed | [8ee2a09a1dbb](https://github.com/gregkh/linux/commit/8ee2a09a1dbb257c9e828ad2497f8e4832dfb142) | scsi: libiscsi: Reject a negative task index from parse_pdu_itt |
| dd9ebc5fc | [c5958c770b2a](https://github.com/gregkh/linux/commit/c5958c770b2a0ee492414e26b07da9164a0d1f5d) | scsi: libiscsi: Validate the ITT reflected in a Reject PDU |
| cff232e51 | [11bffcd9cb34](https://github.com/gregkh/linux/commit/11bffcd9cb346732eab2914ef44fe777a3f0b585) | scsi: libiscsi: Validate the task named by a management response |
| cae43d05d | [c9e9f024dd4f](https://github.com/gregkh/linux/commit/c9e9f024dd4f61f0f6636c9f2ed0830f87060e11) | scsi: st: Save the visited block for the partition the drive is in |
| 4c05a61e4 | [e15b81f602ed](https://github.com/gregkh/linux/commit/e15b81f602edbdee39c335546f25486a1747f3f0) | scsi: target: iscsi: Fix race in discovery auth updates |
| 3ea156793 | [b7ad72414c67](https://github.com/gregkh/linux/commit/b7ad72414c673ce1fa1f463e807cd4f34f8be9bf) | sctp: revalidate output stream after association connect wait |
| 625bc2f73 | [6cfc1b90cb86](https://github.com/gregkh/linux/commit/6cfc1b90cb86f4aabc69fb8e30128e07e2cdfa3a) | sctp: validate chunk length in the inqueue parser |
| 3251f577a | [8980bc573ae2](https://github.com/gregkh/linux/commit/8980bc573ae2d2b9d86d76aeb86c76e1597070bf) | spi: tegra114: assert CS GPIO for every transfer in a message |
| 71e835a61 | [52336337f1a0](https://github.com/gregkh/linux/commit/52336337f1a01ad803c7f3ddb23f40222e9ad58d) | tools: gpio: fix building from the top level with O= |
| 3ccd5a486 | [c47a7b11bcb3](https://github.com/gregkh/linux/commit/c47a7b11bcb3d45e29723afcf6336866476b1d08) | tracing: Check operator stack capacity before pushing |
| 8be2c92f5 | [647c2f97fcb9](https://github.com/gregkh/linux/commit/647c2f97fcb94bc642cefe6db004999974563f06) | tracing: Fix the shift out of bounds in the log2 histogram modifier |
| 7796bf082 | [ad9a7da3fa39](https://github.com/gregkh/linux/commit/ad9a7da3fa39c2d616ec0dd3cf6e30531d032fe7) | vsock/vmci: validate packet source for connected sockets |
| b58504bdb | [db7b86bd97b3](https://github.com/gregkh/linux/commit/db7b86bd97b380ece8fa39cfdd7502a9fd35e56f) | wifi: p54: validate firmware record lengths |

### v7.2.15

| Local | Upstream | Subject |
|---|---|---|
| adb98aa86 | [79dc34beb1fd](https://github.com/gregkh/linux/commit/79dc34beb1fdb3da79753e51e15c68591a2561fe) | net: skbuff: propagate shared-frag marker in skb_zerocopy() *(reverted 9d8b10d47)* |

## 7.3.y

Fixes taken from upstream 7.3.y stable releases (v7.3.1 to v7.3.6),
taken in release order with `git am`. Patches whose upstream context
does not exist in 4.19 were skipped and are counted below.

| Release | Applied | Failed | Skipped |
|---|---|---|---|
| v7.3.1 | 9 | 30 | 0 |
| v7.3.2 | 91 | 456 | 0 |
| v7.3.3 | 2 | 1 | 0 |
| v7.3.4 | 216 | 1037 | 0 |
| v7.3.5 | 94 | 420 | 0 |
| v7.3.6 | 382 | 2276 | 0 |

### v7.3.1

| Local | Upstream | Subject |
|---|---|---|
| ce06012f1 | [86b55991d3cd](https://github.com/gregkh/linux/commit/86b55991d3cd690e73c5ef8d20b75ae4905b357a) | Bluetooth: L2CAP: refuse __l2cap_chan_add if chan already has conn *(reverted 492f09d0d)* |
| 3c7bbf47f | [66877a312ae3](https://github.com/gregkh/linux/commit/66877a312ae3c2c3d849e82e882f642ffd4ec3e2) | tracing: Hold trace_types_lock when updating modules in persistent instances |
| 27297cab7 | [1fdc4164e488](https://github.com/gregkh/linux/commit/1fdc4164e488916402badddbb1f51e9380dabb91) | tracing: Reject incomplete event filter expressions |
| d71fc38e1 | [d5c42664fc09](https://github.com/gregkh/linux/commit/d5c42664fc094899af9aae5300b27fe8fdb658ef) | tracing: Save the event file instead of the compatible histogram |
| ba3270702 | [443d23176812](https://github.com/gregkh/linux/commit/443d23176812803d0fa182b8d05ef066a7b8271f) | tracing: Fix 64-bit and signed histogram fields on 32-bit kernels |
| 3aedc47cb | [fced7238b7e8](https://github.com/gregkh/linux/commit/fced7238b7e80cf8aa688d5af976e4aa6e33c329) | keys: Protect the type name while describing a key |
| 567a7a6e4 | [925c84e3cc21](https://github.com/gregkh/linux/commit/925c84e3cc21caf09de92d9bcafab0147790debf) | keys: Protect the read method check against type removal |
| 0720f3b18 | [c0e659511d4f](https://github.com/gregkh/linux/commit/c0e659511d4f49087da095a95799edb5b775a705) | signal: don't retarget shared signals in a dying thread group |
| c0339a60d | [cabc249e6560](https://github.com/gregkh/linux/commit/cabc249e6560bee7bdfee9fbcb7ce4e951dcfd41) | ptrace: refuse to change the signal mask of a user worker *(reverted b1f652570)* |

### v7.3.2

| Local | Upstream | Subject |
|---|---|---|
| 7ffac7d75 | [aa118c8f61d5](https://github.com/gregkh/linux/commit/aa118c8f61d59387961d58ffae831c5259a9f222) | ALSA: line6: Clear prev_fbuf on capture buffer release |
| fc7e79cd2 | [3889a5fcd091](https://github.com/gregkh/linux/commit/3889a5fcd091d2154861c19e9c581f9f04aabd0e) | Bluetooth: forget a peer's RPA once it advertises its identity address |
| 7ba124970 | [1eb87d8f7737](https://github.com/gregkh/linux/commit/1eb87d8f77379d4e4b279487b8c859fb64bd1afb) | ARM: 9524/1: mm: align hugetlb mappings to the huge page size |
| 5a8fe7515 | [728c856d7da0](https://github.com/gregkh/linux/commit/728c856d7da04fb79f7aa00e974ffb6f55e55995) | ceph: fail readdir when the MDS reply carries no dirfrag |
| 3c2de79b0 | [c1338aae7b40](https://github.com/gregkh/linux/commit/c1338aae7b4054e26f322155423f6aba90aeea23) | fuse: don't BUG when the copy buffer is exhausted |
| e6a442f5b | [f5263bee9eb8](https://github.com/gregkh/linux/commit/f5263bee9eb84d2388fd7555a18d518e17226894) | kcov: ignore an out-of-range comparison count in write_comp_data() |
| 9f72ada44 | [62b41a16d860](https://github.com/gregkh/linux/commit/62b41a16d8603d4d809fda212f15c3e9c783a82b) | libceph: bound mon_command ack decode to front len |
| 99c5589e1 | [80494a83223b](https://github.com/gregkh/linux/commit/80494a83223bc972145c23890b083d20651512bd) | media: cx88: Disable PCI device on MPEG initialization failure |
| caf6bc283 | [aebfe430ba88](https://github.com/gregkh/linux/commit/aebfe430ba885d2f8fc882d7a6d60a7fdbe535d8) | media: em28xx: reject audio endpoint with zero packet size |
| f4d7fdc2f | [2eacf058d2db](https://github.com/gregkh/linux/commit/2eacf058d2dbb0ae3aaf576459da9e5f2b6bbfbd) | media: go7007: only set audio_enabled if go7007_snd_init() succeeded |
| b220a635b | [363c8c79220d](https://github.com/gregkh/linux/commit/363c8c79220d0db4d65dcd570529ddda15067cb5) | net: ipv4: add zero check for snd_cwnd_clamp |
| b838089bc | [ee62dc03a69e](https://github.com/gregkh/linux/commit/ee62dc03a69ee57855de35da1a8ab53b51d30b32) | nfsd: fix race between client_info_show() and free_client() |
| 5a1332ef6 | [28f366d84023](https://github.com/gregkh/linux/commit/28f366d84023651e50e32e29931401ba0df3e679) | ocfs2/dlm: drain join handlers before releasing module text |
| 091cbece9 | [b584c45b6066](https://github.com/gregkh/linux/commit/b584c45b6066fd9799c44ffb9badcb5db351c8a6) | ocfs2: drain quorum work before removing the cluster |
| 360eb31a0 | [26d7e34b4226](https://github.com/gregkh/linux/commit/26d7e34b4226709084461a07bf28d9066fa96d8c) | ocfs2: pin owning modules for open debugfs files |
| 3a682d67b | [e062baf56808](https://github.com/gregkh/linux/commit/e062baf5680845705d21df415c8f0751c96b0792) | ocfs2: publish the filecheck owner before adding sysfs attributes |
| 6c6378fab | [498c631f9c6d](https://github.com/gregkh/linux/commit/498c631f9c6d74aad4bf43039fa3ce70ae9a8bb7) | net/sched: act_ife: do not consume the inner header on egress |
| fe8eba673 | [1d287c17cc5b](https://github.com/gregkh/linux/commit/1d287c17cc5bfd6386fe0770999be410b248d021) | Drivers: hv: vmbus: Bounds check the shared ring buffer indices |
| b3575d300 | [c2124f80be4c](https://github.com/gregkh/linux/commit/c2124f80be4ceb6ec566ca3b5fc87f84ea9c36e0) | vlan: restore HW VLAN tag insertion with reorder_hdr off |
| 5fedec898 | [c6c8bc355657](https://github.com/gregkh/linux/commit/c6c8bc355657115664131b38c53c5ddf7d93b072) | wifi: b43: fix use-after-free in b43_bcma_remove() |
| 69c4161b5 | [e7a8721b7edb](https://github.com/gregkh/linux/commit/e7a8721b7edb54a157623f9e31d71345333b5fb9) | SUNRPC: fix netns use-after-free in write_gssp() |
| b42367fd2 | [0f2cd84858e6](https://github.com/gregkh/linux/commit/0f2cd84858e67cf8e02438bf28243bcdc67aa49a) | rapidio: mport_cdev: fix use-after-free in mport_mm_close() |
| 4cc28f502 | [639bc2254816](https://github.com/gregkh/linux/commit/639bc2254816b7c4e7a9801a7b3aa71bfa3f915c) | platform/x86: asus-wmi: fix use-after-free unregistering kbd_led led |
| 6a2b8dc09 | [2c29f8c9b9e5](https://github.com/gregkh/linux/commit/2c29f8c9b9e598c09fa50aa02200136a107f6b3f) | nvmet-fc: fix use-after-free in nvmet_fc_ls_create_connection() |
| bde671eb3 | [f5b7634f0f21](https://github.com/gregkh/linux/commit/f5b7634f0f213299a07b461fb10385c8639a4ab8) | lockd: Fix use-after-free in nlmsvc_retry_blocked |
| 328ad1452 | [521030837bee](https://github.com/gregkh/linux/commit/521030837bee352515d5ea57cc6a29581db3506e) | media: au0828: fix use-after-free in bulk_timeout timer on disconnect |
| c0bc3a94b | [75016a992d9b](https://github.com/gregkh/linux/commit/75016a992d9b03f5cc6df1414d1da35840d4feeb) | media: cx23885: Fix use-after-free in cx23885_finidev due to race condition |
| 4a96ad172 | [6802ad4b6b26](https://github.com/gregkh/linux/commit/6802ad4b6b267dda02209b5811edac7825c8a5f6) | media: hackrf: fix use-after-free in hackrf_alloc_urbs() error path |
| c60e04e56 | [118a3590a408](https://github.com/gregkh/linux/commit/118a3590a4080c71c565265b05b3f92e814d7647) | media: imon: fix use-after-free in display_close via dev_dbg |
| 6542d72a2 | [f292873ceb4b](https://github.com/gregkh/linux/commit/f292873ceb4bd3a1a0f75f884361cd556e457692) | apparmor: fix a use-after-free in aa_lookupn_ns() |
| 52acb362d | [70b1196740d6](https://github.com/gregkh/linux/commit/70b1196740d61aabda13b2ad0e9c1dfa2ef9cfa3) | ata: sata_fsl: Fix use-after-free of host_priv on probe() failure |
| 0b03bc1c6 | [d7ccab11a134](https://github.com/gregkh/linux/commit/d7ccab11a13475e656b9d2277900422c1bfc12c5) | s390/probes: Fix wrong opcode for cgrb fixup |
| bc58a6005 | [732e3e10234c](https://github.com/gregkh/linux/commit/732e3e10234cbe302d0dcbaa98c91c66628209cb) | klist: avoid accesses after waking klist_remove() |
| 1ed82ae34 | [20b3b97cf89c](https://github.com/gregkh/linux/commit/20b3b97cf89cb381bf07516090d99399cc9b91fd) | fbdev: atmel_lcdfb: Prevent FIFO work after removal |
| 647a85e78 | [ac9cfa552102](https://github.com/gregkh/linux/commit/ac9cfa552102b8e80e88c2872e80dc9cb5f07dda) | fbdev: udlfb: don't rebuild the mode list while the framebuffer is in use |
| ca95739d2 | [03f449b5de36](https://github.com/gregkh/linux/commit/03f449b5de36a25fc5eba7dabf2b4494389bdb91) | HID: hiddev: keep state alive through disconnect unlock |
| 376e4ea84 | [3dbbbc3cafa2](https://github.com/gregkh/linux/commit/3dbbbc3cafa2de377d9b97af4e35b8b6b5282047) | media: gspca: use vb2_video_unregister_device() on disconnect |
| f9af3fda4 | [af452b9e0133](https://github.com/gregkh/linux/commit/af452b9e01331b5338a1e5141624f17607239207) | media: redrat3: fix UAF in probe error path leaving rc device registered |
| 0abcbf004 | [810d467c11f0](https://github.com/gregkh/linux/commit/810d467c11f0c85107874d08dfdd11acba6aa0c0) | serial: core: shut down initialized port on removal |
| c615b5546 | [81394dfb9a79](https://github.com/gregkh/linux/commit/81394dfb9a7905472957628b560ae894eae3a30f) | wifi: ath9k: delete channel-context timers on deinit |
| 854956159 | [cb3b441f2698](https://github.com/gregkh/linux/commit/cb3b441f2698455a48e9a023d5f7f4e3fcb94c73) | usb: gadget: fix refcount underflow in gadgetfs_bind() error path |
| 355b7cd62 | [1eff23433e73](https://github.com/gregkh/linux/commit/1eff23433e73d7da4f9e3529d2701e34962b161f) | ufs: use u64 for directory size in ufs_last_byte |
| 2e5268531 | [d2f7bdfdeac8](https://github.com/gregkh/linux/commit/d2f7bdfdeac8137e942b32e0badc40e181127d7b) | resource: report a devm_request_resource() conflict under the lock |
| b0f7998ae | [5c1c602463d5](https://github.com/gregkh/linux/commit/5c1c602463d597c5189ddc5a73dece588ba2c57a) | power: supply: sbs-battery: disable polling before supply teardown |
| 8dd4fcef9 | [61c7ca95d248](https://github.com/gregkh/linux/commit/61c7ca95d2483c77dfdde1b007cbe846f145dec4) | media: rc: Ensure that rc_unregister_device() does not free input device |
| 8ccc2b363 | [d1febef1bcfa](https://github.com/gregkh/linux/commit/d1febef1bcfa7bbc401729f994c375b91a833911) | media: rc: fintek-cir: process a full RX buffer instead of overflowing it |
| ca4d1787b | [29ee25fa9beb](https://github.com/gregkh/linux/commit/29ee25fa9beb3232808e6d0b3e8ebfb0427cb820) | media: rc: mce_kbd: Fix inconsistent locking of keylock |
| 11802c208 | [ef41a67979ae](https://github.com/gregkh/linux/commit/ef41a67979aed4d7d4f393c56c1e25b6754e2b78) | media: rc: After rc_unregister_device() timers can be re-armed |
| c71f44aa3 | [3ccd24c3f7a5](https://github.com/gregkh/linux/commit/3ccd24c3f7a577b84a532cb027f1378385b82ef6) | ocfs2/heartbeat: unlink live slots when their node is missing |
| b443667c2 | [71743471204e](https://github.com/gregkh/linux/commit/71743471204e21113295c786e5cfa570294234a4) | ocfs2/dlm: hold a lock reference across grant AST enqueue |
| 1ef58e335 | [125fe08ff6cf](https://github.com/gregkh/linux/commit/125fe08ff6cfa064e1212f586f01993ee45c0330) | ocfs2/dlm: hold the lookup reference across convert AST enqueue |
| 141b5e7a8 | [1dd1f005026d](https://github.com/gregkh/linux/commit/1dd1f005026d52642b994d63baa16b0b31f3b14f) | ocfs2: cancel quota sync work before freeing quota info |
| d552602ee | [4effccfd50ba](https://github.com/gregkh/linux/commit/4effccfd50baee4f325694964aeee997dca7bd96) | ocfs2: fix chunk number of the first chunk in a local quota file |
| 1cdec0701 | [8c714a074074](https://github.com/gregkh/linux/commit/8c714a074074af7ae59233c1fa6ef9d7aa710462) | ocfs2: pin refcount trees before dropping the lookup lock |
| 019aa39f6 | [2001cd7ca556](https://github.com/gregkh/linux/commit/2001cd7ca5560198131e46c6ca3c3472b06145c2) | ovl: fix a torn path in ovl_get_redirect() |
| 406f22015 | [43030b72a11a](https://github.com/gregkh/linux/commit/43030b72a11a532e7e3c21ac84a8625425b4201b) | xfs: check fork type against dabtree block magic number |
| b60731800 | [15ccd92a782a](https://github.com/gregkh/linux/commit/15ccd92a782a0253f4a17895f3d3f71e5c1d1973) | xfs: reject remote xattr entries with an out-of-range value length |
| 29907d683 | [3df5e5aaa3bc](https://github.com/gregkh/linux/commit/3df5e5aaa3bc0913236c48ab29b7df3a785aa29f) | xfs: bound da-node entry count against the correct geometry |
| 1fe153225 | [95e213c1ddb4](https://github.com/gregkh/linux/commit/95e213c1ddb40dfb0a8178ed35c9f29992a320e1) | xfs: check for fragments when full-extent sharing matches |
| 4b184d25d | [634b63baf050](https://github.com/gregkh/linux/commit/634b63baf05062988456a0bd5df2696c14ea2949) | xfs: only written file data blocks can be shared |
| cdb54329b | [4ce244b234c2](https://github.com/gregkh/linux/commit/4ce244b234c251963fca6dff9de6edf26a209d08) | xfs: opportunistically skip btree block checks |
| 71b111a8d | [a0cb76dc3b29](https://github.com/gregkh/linux/commit/a0cb76dc3b2919af8257fc08b4f9a79a35442483) | pNFS: Fix CB_NOTIFY_DEVICEID CHANGE to consume ndc_immediate |
| c89759f1b | [2a25cc8e9846](https://github.com/gregkh/linux/commit/2a25cc8e984610828a526086313b8a7aeefe507d) | pnfs/blocklayout: Complete a device upcall when the pipe is closed |
| 18a10170f | [28c950413605](https://github.com/gregkh/linux/commit/28c950413605fb5b6cb3863c5e3274ea69701097) | NFSv4.1/pnfs: suspend pNFS on NFS4ERR_TOOSMALL from LAYOUTGET |
| e45529ea0 | [7f2d221b01f3](https://github.com/gregkh/linux/commit/7f2d221b01f356b6bb3bb6efef998f8b28339824) | NFSv4/filelayout: Anchor page coalescing on pattern_offset |
| a840530f1 | [298783831750](https://github.com/gregkh/linux/commit/2987838317501ff67b672ac2a441fe34b7729f3d) | nfsd: don't modify a session slot when replaying its cached reply |
| d8f09b54b | [e27c63245903](https://github.com/gregkh/linux/commit/e27c63245903402ccfdb46c576462981a7e032e3) | NFSD: Fail a pool_threads read whose reply does not fit |
| d4ca373c0 | [8ca3b74c0c44](https://github.com/gregkh/linux/commit/8ca3b74c0c447af17d0e27e76658a3d4cae3c5ba) | nfsd: Fix id-to-name cache entry leak in idtoname_parse() |
| a36ef9117 | [5336899b5491](https://github.com/gregkh/linux/commit/5336899b5491eaa2ac22c2925d87daab2b140eb3) | nfsd: hold cl_lock in client_has_openowners() |
| 9baf1912d | [f913d5d2130a](https://github.com/gregkh/linux/commit/f913d5d2130a584d1a027ffe3dfd88b6be2e0540) | NFSD: Map flex file layout IDs through the request's user namespace |
| ac6f39c8b | [35ff1a7a7e38](https://github.com/gregkh/linux/commit/35ff1a7a7e3835c3e974bc5c45d335897564ceae) | nfsd: preflight SEQUENCE replies before accepting a slot |
| 5362d82a9 | [3f1181cb09c8](https://github.com/gregkh/linux/commit/3f1181cb09c85499286c7f462d93530b0ebcafcc) | nfsd: zero NFSv4 COMPOUND tag padding |
| ec1a97037 | [b64d21116374](https://github.com/gregkh/linux/commit/b64d21116374688c33302a6704387c27d1156d72) | sunrpc: pin gss module across auth_domain RCU free |
| c496bf95a | [0995447b8059](https://github.com/gregkh/linux/commit/0995447b8059c4d23853cdcddbe789c4a2b6bb88) | SUNRPC: Reject a socket that already has an svc_sock attached |
| ebdd600af | [a12cc0930235](https://github.com/gregkh/linux/commit/a12cc0930235b86b934ade7c077a1935c2ac333d) | sunrpc: treat empty auth.unix.gid replies as negative entries |
| 5bd363dab | [31895b0ff967](https://github.com/gregkh/linux/commit/31895b0ff96778b524c74b43a108090581271603) | KVM: PPC: Fix get_d_signext() 12-bit displacement for paired-single D-form |
| 423a88f50 | [4563e596bd91](https://github.com/gregkh/linux/commit/4563e596bd913fb2d5b10b2ef306c754cf97ced2) | HID: usbhid: skip interrupt IN polling for devices with no input reports |
| f3917baf2 | [5fe63b415c63](https://github.com/gregkh/linux/commit/5fe63b415c636c7f4f6848a8e53bdd4bbf0c300d) | HID: core: Fix out-of-bounds left shift by 32 in s32ton() |
| 2101e3e2a | [c6c0df8a4b73](https://github.com/gregkh/linux/commit/c6c0df8a4b73a0d563c5e64de640ef5ff525fc82) | HID: cougar: reject short special-key reports |
| ee2a9b762 | [fc54e71a063c](https://github.com/gregkh/linux/commit/fc54e71a063c0dcc4bceba6d0f71805a9b84082d) | HID: cp2112: validate response report lengths |
| 9e4de333d | [1cb92fcb2ac3](https://github.com/gregkh/linux/commit/1cb92fcb2ac344d78737e3c5cb7b061dfb2850b1) | HID: elo: reject short touchscreen reports |
| aeba1af3d | [feade898fc95](https://github.com/gregkh/linux/commit/feade898fc958ff355101adf12d5632272e64220) | HID: picoLCD: check for fb_deferred_io_init() error |
| b7cb40404 | [cbc13a78a89d](https://github.com/gregkh/linux/commit/cbc13a78a89d087252947d0a51048e576cfcb3ef) | HID: quirks: Always poll the Anne Pro 2 with product ID a292 |
| 880695892 | [93e5f7f6189a](https://github.com/gregkh/linux/commit/93e5f7f6189af76a2b2e2dfe647838a7b9f99d21) | HID: roccat: isku: reject short button reports |
| e08dd625d | [d879e17a8b4c](https://github.com/gregkh/linux/commit/d879e17a8b4c572c0b53b4e42a36849484e8f00c) | HID: roccat: koneplus: reject short button reports |
| 5693fa436 | [1590b7c9bea0](https://github.com/gregkh/linux/commit/1590b7c9bea0abe7a5d25dbfe06287c48c238a6f) | HID: roccat: konepure: reject short button reports |
| 113bc730e | [e95917a606f4](https://github.com/gregkh/linux/commit/e95917a606f486e46f5136fc1b72190742a091d6) | HID: roccat: kovaplus: reject short button reports |
| 55c4bf927 | [493268f459bb](https://github.com/gregkh/linux/commit/493268f459bb6aeeecbc77f2204c11ad74d05213) | HID: roccat: pyra: reject short button reports |
| ecf92e94e | [02f3607d0beb](https://github.com/gregkh/linux/commit/02f3607d0beb82e76481568bf631235e6a319b47) | HID: roccat: ryos: reject short special reports |
| b9fd37e4b | [76c51fdc825a](https://github.com/gregkh/linux/commit/76c51fdc825a0486f8d88ff896d39acec8f377b4) | HID: roccat: savu: reject short special reports |
| 75cf13451 | [ffdf678dd166](https://github.com/gregkh/linux/commit/ffdf678dd16610e3f006dac904bd37c09684673c) | tun: Require CAP_NET_ADMIN to attach to an ownerless device |

### v7.3.3

| Local | Upstream | Subject |
|---|---|---|
| 4b43f231d | [5fb756f1bbec](https://github.com/gregkh/linux/commit/5fb756f1bbec7a3862dda5d79028bf656271804c) | xen-netback: Fix UAF when reading statistics data |
| 1f6c7d287 | [bfddc420afe8](https://github.com/gregkh/linux/commit/bfddc420afe827d9f06458cdf8087cd602f8c9cb) | xen-netback: defer xenvif_mcast_addr_list_free() |

### v7.3.4

| Local | Upstream | Subject |
|---|---|---|
| f1691c35f | [e4b4aa413cc2](https://github.com/gregkh/linux/commit/e4b4aa413cc2e48a261c8c513ced964a3390c0cf) | media: rc: Replace open coded krealloc() for keymap |
| d348fb1ef | [38125d38d850](https://github.com/gregkh/linux/commit/38125d38d850bd2fdd5d7840c3bd52d9d208995b) | drm/nouveau: reject zero-size notifier object allocation |
| d9ea583e7 | [cd49f62f4161](https://github.com/gregkh/linux/commit/cd49f62f4161c7340d9c9f53b67757575900c0bc) | media: redrat3: Ensure we don't read beyond the end of the packet |
| d3d57ca11 | [1582f545273f](https://github.com/gregkh/linux/commit/1582f545273f2aa4eb4ee6f3a89b433f5c85c68f) | media: redrat3: Ensure all urbs are suspended |
| 7e4760f4c | [f7509d2567cf](https://github.com/gregkh/linux/commit/f7509d2567cf92eeccc31c363a2e2ae43188930c) | media: ir-hix5hd2: Ensure rdev is setup before interrupts are enabled |
| 108b4dca7 | [a61fb39759d7](https://github.com/gregkh/linux/commit/a61fb39759d719a4f4966742b4d28387e33d81c4) | udf: Make sure there's enough space for LVID implementation use field |
| 7d89418e2 | [eb85469f0dd6](https://github.com/gregkh/linux/commit/eb85469f0dd69ca145d63117450e14c31f67f698) | ipc/mqueue: release notification resources during inode eviction |
| adb9bba3d | [9a2390959685](https://github.com/gregkh/linux/commit/9a2390959685ac35a58c80c8016120849a2babf6) | udf: validate the device specification EA before using it |
| 525e4339a | [c5947d28c209](https://github.com/gregkh/linux/commit/c5947d28c20955de897eeb98430f96db0494f7d7) | microblaze: reserve the ABI argument-home area in the signal frame |
| 5a6044478 | [da6829138a39](https://github.com/gregkh/linux/commit/da6829138a39fa3b9ec318ca54ff89af9d94d350) | microblaze: don't clobber r3/r4 restored by rt_sigreturn |
| 9fa971467 | [ca35dd21a5f8](https://github.com/gregkh/linux/commit/ca35dd21a5f8343f47a23e4e5b3f0ffccf76a4ae) | microblaze: preserve the MSR carry flags across signals |
| f9be98f42 | [802a30c5db72](https://github.com/gregkh/linux/commit/802a30c5db726639df7f93b3a1982ecc64202abe) | bpf: Fix queue/stack map u32 index overflow |
| 9dd14155c | [a691c5498641](https://github.com/gregkh/linux/commit/a691c54986412e1fa87f036d2577d5a78a75e658) | media: cx231xx-audio: drain wq_trigger before audio fini |
| 9e9a67a71 | [6e30287eaf3e](https://github.com/gregkh/linux/commit/6e30287eaf3e41b86dfb86df3b811526693d74b4) | media: cx231xx: Fix cleanup path on failure |
| f3ebfb0d8 | [b8dd133d96a4](https://github.com/gregkh/linux/commit/b8dd133d96a40012f4b67fd48d8ddd7306a3e024) | media: au0828: Free URBs when starting DVB streaming fails |
| 0d4e4d6d1 | [cb37e83f1bbd](https://github.com/gregkh/linux/commit/cb37e83f1bbdf0964ed0a9524ce45a0694f98205) | media: i2c: tc358743: add missing color-space strings |
| 3033dbb66 | [816c4628b23e](https://github.com/gregkh/linux/commit/816c4628b23e8c3d925978433f4dd1a13620c01b) | media: go7007: bound EZ-USB I2C transfers to the usb_buf size |
| b49cff946 | [e07c75a6bc4a](https://github.com/gregkh/linux/commit/e07c75a6bc4adf1ed09ede31756261e2c6bdede5) | media: saa7146: Initialize interrupt lock before requesting IRQ |
| 24089f699 | [4ee3ebede5d0](https://github.com/gregkh/linux/commit/4ee3ebede5d01efdcdd88c94f9df271d2eb237de) | media: m2m-deinterlace: fix default capture field |
| 59eae58b7 | [a3c84084a73e](https://github.com/gregkh/linux/commit/a3c84084a73e170374b7dd493947efdef4ee57bc) | mtd: rawnand: sunxi: reject ECC maximization on small pages |
| c8a7673b1 | [10d8dfda1c08](https://github.com/gregkh/linux/commit/10d8dfda1c08f6788049aa100685e223d857f901) | media: adv7604: avoid negative array index in log_status when cp_read |
| aecb8f694 | [bad6ce6e0856](https://github.com/gregkh/linux/commit/bad6ce6e0856f344910ba95b006e6c0ebee2d9c8) | media: stv090x: bound DiSEqC reply length to msg[] size |
| a2bcb4d9a | [6d7e70111b9c](https://github.com/gregkh/linux/commit/6d7e70111b9c80a9e4cb17fe6a6c4f5470847722) | media: stv0900: bound DiSEqC reply length to msg[] size |
| de01e917a | [e22872703386](https://github.com/gregkh/linux/commit/e22872703386c3885d8c6bd595124587bc4e5081) | media: require two-byte Cypress type 04 records |
| c3deb2748 | [02f569dd66c9](https://github.com/gregkh/linux/commit/02f569dd66c94dd67b2586f776235cf4177409ed) | drm/bridge: analogix_dp: Restore mandatory samsung DP DT properties |
| c393afd3f | [e81ee0630837](https://github.com/gregkh/linux/commit/e81ee06308379a5f2ededf997bcf17551bce5db7) | sched/fair: Reset NUMA fault locality after scan period update |
| e2413651f | [a19c9502a69b](https://github.com/gregkh/linux/commit/a19c9502a69bbd42c18816b09cbefdeb4cb68066) | media: cx231xx: preserve I2C transfer length |
| d9b3a9f6d | [0dd8cded0e6f](https://github.com/gregkh/linux/commit/0dd8cded0e6f8c9635fe1d79d60dc7b2599b099b) | crypto: atmel-aes - fix AADLENR for standalone GHASH |
| 5050f24a0 | [38ed7182f349](https://github.com/gregkh/linux/commit/38ed7182f3491ec1449ff246551e11ad82adba45) | lib/842: reject output overflows from index and short data |
| 05c5a4cca | [deb631649882](https://github.com/gregkh/linux/commit/deb631649882bbf43f7c2fc79b5990139fd744ba) | lib/842: require a complete history block for repeat templates |
| 5c0023594 | [78ea2058abf3](https://github.com/gregkh/linux/commit/78ea2058abf3ee053c0bd9c1b9a77304cb4ae58b) | affs: validate blocks before freeing them |
| f2968b018 | [c0337e331b06](https://github.com/gregkh/linux/commit/c0337e331b065074ce20e4258a578e07dd7e4083) | f2fs: compress: fix to handle race between truncate and writeback |
| b6bb2bdcd | [c74ee9230a8d](https://github.com/gregkh/linux/commit/c74ee9230a8d1d2f6fcbceff55f56f7dd9b9cccd) | ata: ahci_st: Do not ignore errors when getting the reset controls |
| ca986dfca | [a38fdcb9c944](https://github.com/gregkh/linux/commit/a38fdcb9c944525ca71e6aaf35e708586d0ae87d) | crypto: atmel-tdes - sync output bounce buffer before DMA |
| e382898ae | [480a5528cb62](https://github.com/gregkh/linux/commit/480a5528cb6268d626632d45d4a1f29b4c0c11df) | ASoC: wm8994: Fix runtime PM imbalance in wm8994_component_probe() |
| c77c284f5 | [1de1206a4274](https://github.com/gregkh/linux/commit/1de1206a42741adfb72ca8b37dc71a6bc80cb074) | iio: accel: kxcjk-1013: Disable autosuspend on remove |
| 9b6779c78 | [8061720f6be1](https://github.com/gregkh/linux/commit/8061720f6be1811478914f8b6143778d70f6033f) | iio: accel: mma9551: disable autosuspend on remove |
| 6c28a1d7c | [4dda1f9d25fb](https://github.com/gregkh/linux/commit/4dda1f9d25fb889649e81bbf015809daa512a049) | iio: accel: mma9553: disable autosuspend on remove |
| 473f87352 | [5028ceee173b](https://github.com/gregkh/linux/commit/5028ceee173bfcf844469cfb0d1c151d3f6d0296) | md/raid5: track disks array size to fix extra_page leak on error |
| 313aeb444 | [41742e35268d](https://github.com/gregkh/linux/commit/41742e35268d6a45161b187f51f42bc2ade14d0d) | md/raid5: fix NULL pointer dereference in raid5_free_percpu |
| 8b7a9e55b | [0fa55c553917](https://github.com/gregkh/linux/commit/0fa55c5539173bceaeb400c69b1974aaa0cdb8dc) | cpufreq: conservative: Restrict deferred downscaling to low load |
| 57a618d17 | [195bbe5e1c29](https://github.com/gregkh/linux/commit/195bbe5e1c29aa1349655a6162958149c1176034) | regulator: core: Fix rdev reference leak in |
| 09ff3cf96 | [b2c0e5bf750e](https://github.com/gregkh/linux/commit/b2c0e5bf750e33b0e1dcdfbb2df8103a06c7caab) | ASoC: codecs: wm8994: Fix runtime PM leak in wm8994_mic_detect() |
| cf36233b5 | [ac02245b0ca2](https://github.com/gregkh/linux/commit/ac02245b0ca28388ba16273f2fa683c90da2e5dc) | fpga: Fix of_fpga_mgr_get() reference in fpga_mgr_lock() docs |
| 899239152 | [a4b9f1137b76](https://github.com/gregkh/linux/commit/a4b9f1137b76faab6891ce0bd3f5c02dda7c392d) | iio: accel: adis16201: fix channel order for buffer mode |
| b64ec2a50 | [3bab8c7e0c6b](https://github.com/gregkh/linux/commit/3bab8c7e0c6ba187a47163a1f71477213a278c48) | ata: libata-scsi: abort multi-sector pass-through commands when |
| 3d9952afa | [73ef663c7568](https://github.com/gregkh/linux/commit/73ef663c75688168e31dbe9c585b939be410a945) | drm/mali-dp: Fix runtime PM leak in malidp_crtc_atomic_enable() |
| c2e0d4b25 | [2cb947450e0e](https://github.com/gregkh/linux/commit/2cb947450e0e5a88bb6bb5fca6dbfda1910e74b0) | nilfs2: fix checkpoint root lifetime on sysfs errors |
| 1022b3351 | [ae5f89b23cb8](https://github.com/gregkh/linux/commit/ae5f89b23cb88667cfa1273b42d6a551db9c651e) | md: validate bblog_size when loading v1.x badblocks metadata |
| 9f4b31e17 | [14165cd16fa7](https://github.com/gregkh/linux/commit/14165cd16fa7c233aec6a407b56b304e7a283911) | media: go7007: unregister the I2C adapter on USB probe failure |
| 88ca9b443 | [2aefbc297656](https://github.com/gregkh/linux/commit/2aefbc29765641e1e1a26b96cee194ac7d34ff49) | media: cx18: Disable PCI device on probe failure |
| 1a928c529 | [fc02261fdca3](https://github.com/gregkh/linux/commit/fc02261fdca3ea95e4dcb6b38ab77f0f197c3750) | media: tw68: balance PCI enable on cleanup |
| 2fdfa7c25 | [9d46d17a65e8](https://github.com/gregkh/linux/commit/9d46d17a65e86010b1f5604e5cf61ce1e197f77a) | media: adv7180: Initialize mutex before ancillary clients |
| 8c8ea469e | [7b7a69c91c05](https://github.com/gregkh/linux/commit/7b7a69c91c0537d48150942d9707614a4fdd3766) | media: au0828: Fix media device leak in au0828_usb_probe() |
| 94df8cee2 | [ff1227f70eea](https://github.com/gregkh/linux/commit/ff1227f70eead8704ecfec69259fb4c041f92cda) | nilfs2: fix deadlock between nilfs_evict_inode() and find_inode() |
| 283916788 | [d516455c9405](https://github.com/gregkh/linux/commit/d516455c940555566642b975d1835c67f08136b3) | kobject: fix out-of-bounds access in kobject_action_type() |
| b93c7b5c3 | [dcc36d766dc8](https://github.com/gregkh/linux/commit/dcc36d766dc82bc57cd730915d484119befcfca8) | ASoC: Intel: atom: Fix platform device leak on probe failure |
| 36be40542 | [f58c16056f85](https://github.com/gregkh/linux/commit/f58c16056f8585ebafb0f1f5d90c23085443a4b9) | hwmon: (lm95245) Fix negative temperature conversion |
| a56acd624 | [94edcda45d88](https://github.com/gregkh/linux/commit/94edcda45d888c3bb1310de11e10e4537c166f00) | mtd: rawnand: atmel: Fix MCK clock leak in |
| f19a8dda4 | [3be16e5d4990](https://github.com/gregkh/linux/commit/3be16e5d4990bf96309ac5ba35cb369c6015bce7) | mtd: maps: pci: balance PCI enable on cleanup |
| 5c5ddce42 | [cfc5ebc9540e](https://github.com/gregkh/linux/commit/cfc5ebc9540e29f8f96db88bbfa261139e5afedb) | mtd: cfi_cmdset_0002: cap the write-buffer chunk at 256 bytes on an |
| 015e3e7e3 | [1a122f5fecba](https://github.com/gregkh/linux/commit/1a122f5fecbabd47b81b1be3f0934f57b78aad42) | mtd: amd76xrom: Fix PCI device reference leak in amd76xrom_init_one() |
| 485dba169 | [521ad948e049](https://github.com/gregkh/linux/commit/521ad948e04934b2d70ae899bc016bbb38802e90) | mtd: maps: l440gx: Fix double put of the ISA bridge in init_l440gx() |
| 1ed8213dc | [e6ca524ee5b2](https://github.com/gregkh/linux/commit/e6ca524ee5b2705be30ea19ce2e55122d9f9ed8f) | mtd: maps: l440gx: Fix double put of the PM device in init_l440gx() |
| 7c08c450f | [e463cd582ca1](https://github.com/gregkh/linux/commit/e463cd582ca125e359ad1a66cb076434c14638b2) | hwmon: (coretemp) Refresh the temperature on the first read |
| bf8a7a5b4 | [975d4a6a6d4d](https://github.com/gregkh/linux/commit/975d4a6a6d4d23a39e2f49cafcc082d937960bc4) | MIPS: mm: align hugetlb mappings in arch_get_unmapped_area() |
| b880a9e28 | [0cb17268887e](https://github.com/gregkh/linux/commit/0cb17268887e1df5c425ea052f5146b42d126323) | MIPS: mm: do not write a huge TLB entry when the probe misses |
| 2325add3f | [af3d225b639c](https://github.com/gregkh/linux/commit/af3d225b639c6f9fb8fd5e1e27f11672d56724b6) | ALSA: sgio2audio: Only free successfully requested IRQs |
| b59c18ff8 | [fa2e77ac5bf8](https://github.com/gregkh/linux/commit/fa2e77ac5bf81a60864e71fc72196227692d7162) | m68k: dmasound: Keep the Q40 IRQ handler registered |
| 50f4affda | [6faad04a0026](https://github.com/gregkh/linux/commit/6faad04a002603d800134398fcd042b403b32d35) | nilfs2: clear dirty flag on bdev buffers on log write failure |
| 0a3bf1cb5 | [ab91ba61871a](https://github.com/gregkh/linux/commit/ab91ba61871a896ca2ecc6e048d80a152136da44) | drm/msm/dsi: Fix VM leak in dsi_tx_buf_alloc_6g() |
| b08a3def7 | [e94cda6551d4](https://github.com/gregkh/linux/commit/e94cda6551d4716b17353fc458baa9e85ddea9ff) | staging: greybus: uart: fix racy TIOCMIWAIT implementation |
| a2a50da9a | [c52929073fcc](https://github.com/gregkh/linux/commit/c52929073fccbc149267a2fd7458626a7e9abcfc) | staging: rtl8723bs: fix RX buffer OOB write from device-reported |
| 7d73cc8b5 | [ce6c6dd632b3](https://github.com/gregkh/linux/commit/ce6c6dd632b3b4a2c2bfc9efd8f656f4d2137dbd) | media: tw686x: fix V4L2 device lifetime on probe failure |
| fad0137cc | [02421d7278e4](https://github.com/gregkh/linux/commit/02421d7278e4a62c3daf37ad6c45d4af96ee4252) | media: pvrusb2: Fix USB parent device leak in class_dev_create() |
| 812ccab6f | [083a92996598](https://github.com/gregkh/linux/commit/083a92996598a5080965f1baa84175082e14a45b) | media: rtl28xxu: fix SDR platform device leak |
| 297cb4a48 | [fd427b8adae4](https://github.com/gregkh/linux/commit/fd427b8adae437cac78a2332241a03cac56e95c2) | media: em28xx: fix double free in em28xx_alloc_urbs |
| 9d818cbd6 | [8a0cc5f3446a](https://github.com/gregkh/linux/commit/8a0cc5f3446a324b13f62020eeddb32d6ba1c2db) | dm-writecache: fix uncommitted_blocks underflow |
| 6994daf5d | [daa379e2b74d](https://github.com/gregkh/linux/commit/daa379e2b74d6c10ba4e3b56eeca5aa8c8704fca) | media: uvcvideo: Fix NULL deref on events for uninitialized controls |
| aad988664 | [e7f5ce911efb](https://github.com/gregkh/linux/commit/e7f5ce911efb2017381f28bbedb6243a74a9c285) | hwrng: amd - report partial reads in non-blocking mode |
| 5163a5e51 | [7e7be8815143](https://github.com/gregkh/linux/commit/7e7be8815143751c20260f80cb4e7fe14dd24b74) | hwrng: core - reject unknown RNG names |
| b1d6f1b03 | [b5c2df429773](https://github.com/gregkh/linux/commit/b5c2df42977390a71f1940def5be9bd5c69ac2e0) | crypto: nx - validate 'ignore' before subtracting in decompress |
| c4a3f496a | [a92ed345422c](https://github.com/gregkh/linux/commit/a92ed345422cd66329b5e9d4e82b0452e185f36f) | drm/panel: simple: Add Raystar RFF500F-AWH-DNN enable delay |
| 5ba1efc86 | [4d40dba1815d](https://github.com/gregkh/linux/commit/4d40dba1815d46c6ef9019ed80e3b998b0fc443d) | power: supply: ab8500_fg: Report sub-percent charge changes |
| 31765fe0c | [66be62ee5d64](https://github.com/gregkh/linux/commit/66be62ee5d64b6ad1285978644798d8611add931) | floppy: don't store a stack buffer in timeout_message |
| 1adf00684 | [f7463a9c99a5](https://github.com/gregkh/linux/commit/f7463a9c99a506b3308a852f9aaaf2a26b659e95) | wifi: brcmsmac: Adjust txpwrindex value in |
| 1a750f45f | [405c00e43a9c](https://github.com/gregkh/linux/commit/405c00e43a9c72a0b9b318cc2d2e298386ffb58e) | resource: fix lost wakeup when waiting for a muxed region |
| fa8f99655 | [ceb43516a9aa](https://github.com/gregkh/linux/commit/ceb43516a9aae0d969a4ec5ab40d45bd09e64229) | fault-inject: fix dentry leak |
| c5cccf2d8 | [a156148976ea](https://github.com/gregkh/linux/commit/a156148976eac47bee7210097afbb609cafe88b6) | USB: gadgetfs: do not WARN about excessively large memory allocations |
| dbd5593d4 | [9decb604dc06](https://github.com/gregkh/linux/commit/9decb604dc064099a6249150f0c4909525ed657c) | fork: honor task_struct's declared alignment |
| 323596926 | [6a3ed6b29051](https://github.com/gregkh/linux/commit/6a3ed6b290513859bd27d9fcb67739347d6315fa) | ocfs2: skip uninitialized lockres in ocfs2_mark_lockres_freeing() |
| 8d892a6c8 | [277e5657237a](https://github.com/gregkh/linux/commit/277e5657237a92e279ee28da2f5c07902cc6aa0b) | clocksource/drivers/fttmr010: Fix clk reference leak in error paths |
| 1892b9c61 | [9cc2e18b32f1](https://github.com/gregkh/linux/commit/9cc2e18b32f12d26ae6729c62a03640423956b17) | clocksource/drivers/digicolor: Fix clk reference leak on request_irq |
| 18408b997 | [e1274a6bc40a](https://github.com/gregkh/linux/commit/e1274a6bc40a4618f6fbaebbdc51cca865d51bed) | aoe: pull in the headers each received packet type reads |
| 6f6958e3d | [af5ca2d75147](https://github.com/gregkh/linux/commit/af5ca2d75147bf283239e8ef0fbf6e5e0488ca91) | PCI/sysfs: Pass the device name length in UTF-16 code units |
| 1a617100e | [de7f49c12566](https://github.com/gregkh/linux/commit/de7f49c12566cc5c7437a2f26c6c754b9d4d5648) | nilfs2: validate directory position after llseek in readdir |
| 62a355e07 | [51a8de81fd2e](https://github.com/gregkh/linux/commit/51a8de81fd2edbf87d8046e352060329bb216fad) | mm/nommu: reject wrapping ranges in access_remote_vm() |
| 546e36974 | [2176dea8d8c1](https://github.com/gregkh/linux/commit/2176dea8d8c19cb43a9b3651bfa1cb21eab1b31a) | xen/gntdev: prevent private mappings from becoming writable |
| 8b34354ab | [45ecea8c5552](https://github.com/gregkh/linux/commit/45ecea8c55521d424513178fb612cefffb09a9f5) | soc: fsl: dpio: Fix cleanup on IRQ registration failure |
| 9efa6b16a | [1c8f6308e557](https://github.com/gregkh/linux/commit/1c8f6308e557f32412e9d4678b3f029f47f6d9aa) | iommu/dma: Catch scatterlist length overflows |
| d965864b9 | [648b08aa37c1](https://github.com/gregkh/linux/commit/648b08aa37c1b24a61662ad78964f2bca659ca26) | USB: cdc-acm: fix urb leak on disconnect |
| b3a626226 | [c78dd373b5c5](https://github.com/gregkh/linux/commit/c78dd373b5c56a5a02da591b583c6b48d0d62954) | USB: serial: usb_wwan: fix urb leak on disconnect |
| 7da2340d3 | [c26cc979e28f](https://github.com/gregkh/linux/commit/c26cc979e28f5193310e4379e14aa6417375c565) | slimbus: messaging: fix leaked PM vote on tid allocation failure |
| b60a600d7 | [8f0d16174102](https://github.com/gregkh/linux/commit/8f0d16174102863936d583c90258ea02bf06205c) | usb: core: don't set drvdata to NULL in usb_unbind_interface() |
| 165411297 | [ddbddee6592e](https://github.com/gregkh/linux/commit/ddbddee6592ecf6cf6c24d888780f9ad45a3e30b) | USB: cdc-acm: add VeriFone VX820 device ID |
| acfcac8cf | [40224df29729](https://github.com/gregkh/linux/commit/40224df29729618ecd88c5c0077e71b1e82c7a3a) | USB: quirks: add USB_QUIRK_WINDOWS_CONFIG_REQ_SIZE for GameSir G7 SE *(reverted 40562851e)* |
| 8217baa06 | [fd616dc74e8f](https://github.com/gregkh/linux/commit/fd616dc74e8f58f351f2b295620027116cd6e92e) | xhci: Prevent invalid vdev dereference during sideband unregister *(reverted 2ead1d499)* |
| 8adf7418c | [e7daa54802c5](https://github.com/gregkh/linux/commit/e7daa54802c566ed3f22e81513f84c8c9197c5d1) | USB: serial: sierra: fix urb leak on write completion |
| 9ee036a4d | [829c4d21148a](https://github.com/gregkh/linux/commit/829c4d21148a205eca864429e06530319e1f92d5) | dm-snapshot: fix crash if dm_io_client_create fails |
| 6a72863d3 | [215d7b662273](https://github.com/gregkh/linux/commit/215d7b6622733603751f546b9faf9b84b0c281d4) | arm64/efi: Clear PTE_WRITE when applying EFI_MEMORY_RO |
| 6d4c60b23 | [9985f1643ac3](https://github.com/gregkh/linux/commit/9985f1643ac3f8595862e2f82108f0ccae4cf959) | btrfs: return -ENOTTY for unknown ioctls on the control device |
| 5fabaaad3 | [8e923e51892c](https://github.com/gregkh/linux/commit/8e923e51892c7da91687dd5b8081ddb1f0fb395a) | PCI: Avoid D3 on PLX PEX 8532/8533/8548 downstream ports |
| d46e417b2 | [81ae1f9a6c85](https://github.com/gregkh/linux/commit/81ae1f9a6c850efab3e5dec6b7c9aa5c587f92b7) | fbdev: ssd1307fb: check for fb_deferred_io_init() error |
| 8f9b6531a | [5b234b0dd29d](https://github.com/gregkh/linux/commit/5b234b0dd29d79207c059c7b40851dd1e934fa3a) | fbdev: xen-fbfront: check for fb_deferred_io_init() error |
| 84c8cb448 | [eae055f33e41](https://github.com/gregkh/linux/commit/eae055f33e41e1d3e1a7e905bdcb1e9f196ed31d) | fbdev: udlfb: check for fb_deferred_io_init() error |
| 799ead809 | [8ea6c6e77ccf](https://github.com/gregkh/linux/commit/8ea6c6e77ccf887f3e68c64f4c261071a345da1e) | fbdev: smscufx: check for fb_deferred_io_init() error |
| 88140e686 | [5192201aaac2](https://github.com/gregkh/linux/commit/5192201aaac2a923ff98306e3ccda58718ee395f) | fbdev: sh_mobile_lcdc: check for fb_deferred_io_init() error |
| 4886bfcfb | [171be684bfa3](https://github.com/gregkh/linux/commit/171be684bfa3020f81bf0b85bc7ac42024575fbf) | arm64/mm: Treat faults taken by EFI runtime firmware as kernel faults *(reverted f1653d689)* |
| 15242d6cd | [2b23952d70d4](https://github.com/gregkh/linux/commit/2b23952d70d43321a90dd8a06bcaab04a1a73118) | misc: tifm: don't clear dev->driver in tifm_device_remove() |
| d3fb63efd | [909307cea08a](https://github.com/gregkh/linux/commit/909307cea08aff4e486cdb7491de5c76a2c31341) | nvme-rdma: don't complete a request after a bogus remote invalidation |
| 4cf9d4b13 | [94a219eda3b5](https://github.com/gregkh/linux/commit/94a219eda3b5fb1d1753a5ecf28b171c8f308a27) | sh: intc: Sort the prio and sense lists after filling them |
| b5e21201f | [69919be2b93e](https://github.com/gregkh/linux/commit/69919be2b93ef3922f646729ff42b4bd9a30846b) | lib/decompress_bunzip2: fix off-by-one in run-length bounds check |
| 0b7b20a6b | [b822ad8d702d](https://github.com/gregkh/linux/commit/b822ad8d702df0be9fe3f24f71caeb0522d72319) | lib: decompress_bunzip2: fix integer overflow in run-length decoding |
| 41c8c382a | [cd6920b6f3e5](https://github.com/gregkh/linux/commit/cd6920b6f3e5c6402d49e1128d0e53ee1c7c9b55) | ocfs2: update xattr count before moving bucket entries |
| 8b4ab1649 | [fd65108f5001](https://github.com/gregkh/linux/commit/fd65108f5001ffb416dc9bd37ec1893f55cff24a) | ALSA: cs46xx: fix unit mismatch in DSP code area bounds check |
| ddd740f5f | [8276a44f0a0b](https://github.com/gregkh/linux/commit/8276a44f0a0b68c07b2331cc0058036ac4c4190d) | serial: 8250_omap: set priv->line before enabling the IRQ |
| 46838f072 | [f3dc727da3af](https://github.com/gregkh/linux/commit/f3dc727da3af64abc12b625bbf1eb68d55d882cc) | serial: pmac_zilog: push received data to the port that received it |
| 8280595cb | [80dafbcb705c](https://github.com/gregkh/linux/commit/80dafbcb705cead6d25cb821cf29c47da8860c8c) | ARM: 9491/1: alignment: restore uaccess state on emulation fault |
| f1a67f821 | [8368f0c2cde4](https://github.com/gregkh/linux/commit/8368f0c2cde48c09ed70644059f24172b0c59f52) | Bluetooth: 6lowpan: Pin module for 6lowpan_control debugfs file |
| 7ebfb6e65 | [64aabf94eccc](https://github.com/gregkh/linux/commit/64aabf94ecccb1120a63b4ee5a6761871a181a41) | Bluetooth: selftest: Pin module for selftest debugfs file operations |
| ddbbe6bb3 | [c1398cf11b31](https://github.com/gregkh/linux/commit/c1398cf11b31a94c27ed810ba69515e0df5ce379) | Bluetooth: L2CAP: Reject mode changes on connected channels |
| b4040f24f | [226fa3b676cb](https://github.com/gregkh/linux/commit/226fa3b676cbf2236f803bccd347462433ffc2c8) | Bluetooth: L2CAP: Use default TxWindow for zero socket option |
| d73152c55 | [0473a5b06636](https://github.com/gregkh/linux/commit/0473a5b0663663b75573bf284beb77459e07c461) | mfd: tps65217: Fix NULL pointer dereference on IRQ init failure |
| 925956286 | [66ed12c1e5a9](https://github.com/gregkh/linux/commit/66ed12c1e5a986bee1dc63f9bd9c7f068138a69a) | mfd: tps65217: Check return value when masking interrupt sources |
| 0ff85ccef | [453d0f47b174](https://github.com/gregkh/linux/commit/453d0f47b174cac387af48d303c503b84f82212e) | ring-buffer: Take cpus_read_lock() when changing the subbuf order *(reverted af8f18dcb)* |
| fdc896d51 | [2d36ec73836e](https://github.com/gregkh/linux/commit/2d36ec73836e83175deb467fd494c61006107e5d) | net: erspan: set lltx to avoid sch_direct_xmit deadlock |
| abdf27b86 | [56453199d28f](https://github.com/gregkh/linux/commit/56453199d28f0072a8196fba14b2d702632e2219) | net: skbuff: don't BUG() on a bad csum_start in |
| 508051d69 | [50f2103fce43](https://github.com/gregkh/linux/commit/50f2103fce43922b6e562937b2d2fc62089ff7ec) | rds: fix out-of-bounds conn_path walks via handshake exthdrs |
| f139d7ce1 | [5dfa91a5ec53](https://github.com/gregkh/linux/commit/5dfa91a5ec53cfbf907a1fca095ac3ac7a4e94c9) | ipv6: defrag: orphan skb before queuing |
| c91105e86 | [65cf6863606b](https://github.com/gregkh/linux/commit/65cf6863606b0507a7c3bd1711317e4f5d6b8b7e) | RDS/IB: validate receive fragment completions |
| 0e462dcc3 | [ac1f6e58cb77](https://github.com/gregkh/linux/commit/ac1f6e58cb77bb66b8811f7d98703e0f076a8f65) | net: bgmac: enable interrupts only after NAPI is ready |
| 07d9e325e | [68d4a6ea6cc6](https://github.com/gregkh/linux/commit/68d4a6ea6cc6091a05836f783bc17d525d266d0b) | ALSA: seq: oss: Skip events until fully initialized |
| 7847bc8d9 | [4bef20bbb9e0](https://github.com/gregkh/linux/commit/4bef20bbb9e02568a009efa4d404ce2621289be5) | alpha: handle VM_FAULT_HWPOISON in do_page_fault() |
| 59fae39bd | [020d2e70b753](https://github.com/gregkh/linux/commit/020d2e70b7538b66eee3c3480d2b8921fb182f0c) | alpha: run check_mmu_context() from finish_arch_post_lock_switch() |
| b29c4d455 | [0d92845ac5db](https://github.com/gregkh/linux/commit/0d92845ac5dbc79e4ac4810b33c673f4c1c227e3) | alpha: only use a targeted tbi() when the target mm is really current |
| 515bc3a53 | [c0db730bf05e](https://github.com/gregkh/linux/commit/c0db730bf05eb3c10c1fae64b19f6913dce129fc) | alpha: invalidate the local context in flush_tlb_page() |
| 4a2500e68 | [32f4dd420d62](https://github.com/gregkh/linux/commit/32f4dd420d626f96128fcfeea2ab24760b4f21a6) | alpha: fix the local TLB invalidate in flush_tlb_page() |
| 28dba4bf0 | [c825bf802a7a](https://github.com/gregkh/linux/commit/c825bf802a7a43fd302c879ef25c975e067a2e94) | alpha: fix the local TLB invalidate in the UP flush_tlb_page() |
| 0fb5b48f6 | [721bb7a12977](https://github.com/gregkh/linux/commit/721bb7a129771f0ff9cef1dd5abfc106ef65feba) | alpha: invalidate the local context in flush_tlb_mm() |
| 46d8d98e6 | [4244c555ac44](https://github.com/gregkh/linux/commit/4244c555ac440a445cc168f860b2677099d761f9) | alpha: invalidate the local context in flush_icache_user_page() |
| 630246662 | [1869c47e5d59](https://github.com/gregkh/linux/commit/1869c47e5d59c6940823a58d58b647645cb69017) | ALSA: usb-audio: Fix missing sample-rate control for PreSonus |
| 8c64af7fb | [a6ede4054551](https://github.com/gregkh/linux/commit/a6ede405455106bf42164ec96fd84008c5aabdd9) | f2fs: flush SIT journal during filesystem resize |
| c77a13edf | [3f67038df8b5](https://github.com/gregkh/linux/commit/3f67038df8b5cba07254d1cff60d73e988b49ab7) | rtc: cmos: Disable ACPI RTC event before handling it |
| d6039d463 | [817ac527100c](https://github.com/gregkh/linux/commit/817ac527100c8e20684211eb919ffd6d875adc7a) | hwmon: (sht3x) Return the consumed count for heater writes |
| b7259f5b8 | [5820ca58b409](https://github.com/gregkh/linux/commit/5820ca58b409402505b9e904d1ded4908e0b6b81) | netdevsim: reject cls_bpf programs bound to another device |
| a15b6570f | [931f5714b792](https://github.com/gregkh/linux/commit/931f5714b7921290cd1a4742e185aeeae7270ee6) | ALSA: compress: add missing OPEN-state gate to SET_METADATA |
| e170d9dab | [569f514f0ec7](https://github.com/gregkh/linux/commit/569f514f0ec74c4162241e10b7893bff109f8aca) | ntfs: flush the block device when syncing a directory |
| 6459e08f0 | [095f634ea0aa](https://github.com/gregkh/linux/commit/095f634ea0aa5b9da19495520b5fc1a155b2c137) | drm/amdgpu: reset CIK ASIC on Apple boards with VRAM at 0 |
| 50f2a5d64 | [6ace56ed7b13](https://github.com/gregkh/linux/commit/6ace56ed7b13a9c6d4cb7ef0d82d3a3d53324a63) | ipv6: remove ifaddr from hash during ifdown list cleanup |
| 71602bd45 | [ed7f278812e5](https://github.com/gregkh/linux/commit/ed7f278812e540db507f683e5bf9b6d0a1f5bc1e) | ipv6: initialize temporary ifaddr before publication |
| 1eb61f76c | [ffb668669ce4](https://github.com/gregkh/linux/commit/ffb668669ce4144347973d8b2fad449e9be0563d) | ipv6: do not restart DAD for a dead ifaddr |
| 8e90beeb7 | [f6fa1d60ec3c](https://github.com/gregkh/linux/commit/f6fa1d60ec3ceb7e6c26aa91eadfef34f94014e1) | net/rds: ib: don't enable IRQs in rds_ib_conn_free() |
| ac56329f9 | [c0703534b223](https://github.com/gregkh/linux/commit/c0703534b223a5c6993e0f000fd1c3abe621fb65) | net/smc: queue the copied chunk when smc_tx_sendmsg() faults |
| a7f212db2 | [b74843b38da8](https://github.com/gregkh/linux/commit/b74843b38da8f1186fd7d447646c835b47096a15) | alpha: determine tininess after rounding in the FP emulation |
| 2969625f0 | [8ad5fa0c1124](https://github.com/gregkh/linux/commit/8ad5fa0c11246d260d7b12c9672e604b1f431b2e) | ocfs2: reserve metadata for a new xattr block and its value tree |
| 9d49f47ed | [f5aee8ae5f85](https://github.com/gregkh/linux/commit/f5aee8ae5f85f8dfa78160e5c4963494319cdd64) | ocfs2: reserve value tree metadata when moving an xattr into the |
| 75ddc532d | [d1b49d5ea1bf](https://github.com/gregkh/linux/commit/d1b49d5ea1bf43cce2b0e249a7f7a30dde133907) | ocfs2: deal with legacy signed dir index name hash values |
| 399a94421 | [e39baff18b85](https://github.com/gregkh/linux/commit/e39baff18b85cf8956aee138d7944b6581e8ba36) | ocfs2: use the stored hash when checking xattr bucket collision |
| 7a40cf5c7 | [824d26d11448](https://github.com/gregkh/linux/commit/824d26d11448b4d4f19677bce27c7fe5e962f4c6) | ocfs2: deal with legacy signed xattr name hash values |
| 46e63d9f5 | [e3ef44e77b40](https://github.com/gregkh/linux/commit/e3ef44e77b40e3cecfb34757ff3c15ecceea0309) | sh: maple: Use the matching IRQ cookie when invoking free_irq() |
| 24fff930e | [49184daab016](https://github.com/gregkh/linux/commit/49184daab01674ca400cbef58ee101dba6dbbb9d) | exportfs: Release the get_name() directory file synchronously |
| 8a780b9f2 | [8dc4116041e2](https://github.com/gregkh/linux/commit/8dc4116041e2b377e5e1b62ba98b37636f9f3968) | fs: don't lose inodes that another LRU walker is isolating *(reverted 5fbae84ba)* |
| 90663e2ee | [0ffc7534a210](https://github.com/gregkh/linux/commit/0ffc7534a210105ba973167a5b86d5ab39d4031f) | cpufreq: intel_pstate: cancel HWP notify work in driver cleanup |
| 5700017c5 | [1900449684cf](https://github.com/gregkh/linux/commit/1900449684cf71427a51e0bb1d7914c0c8b39152) | tpm: tpm_nsc: fix NULL pointer dereference on init failure |
| 864c50fb4 | [df0ef2710876](https://github.com/gregkh/linux/commit/df0ef271087623439a1e900f323ed2a57204706d) | tpm: tpm_nsc: stop using the cleanup callback as dev.release |
| 31e69264f | [6fc1b05077b8](https://github.com/gregkh/linux/commit/6fc1b05077b8ac7c3193616f0bc419f6185988c6) | tpm: fix zero-length read discarding the pending response |
| e7e321c36 | [c0a3e153804f](https://github.com/gregkh/linux/commit/c0a3e153804f0c14f4159ddbd2b73483c9cb3577) | parisc: eisa_enumerator: Fix out-of-bounds reads of the EEPROM buffer |
| ccffb0e0d | [6541fbc942f3](https://github.com/gregkh/linux/commit/6541fbc942f3b63bb8bd44e34eee6223e0abe719) | timekeeping: Update offsets on sequence counter retry in |
| 26e9e2304 | [6b30c39a5e33](https://github.com/gregkh/linux/commit/6b30c39a5e333cfb1475acf0f73de6ef954eea8a) | compat: avoid double rounding in times() |
| 2577e1cca | [5898987d4a92](https://github.com/gregkh/linux/commit/5898987d4a92b70ae73fd8355cc3a388b4dfa4e6) | ocfs2: snapshot the dentry name while tracing file release |
| 6f7526d2c | [5dd57e77eff4](https://github.com/gregkh/linux/commit/5dd57e77eff4ba3e85b3df126a55417c88245708) | ocfs2/cluster: remove zero-address nodes from IP tree on teardown |
| 443c82870 | [e387ebe5cd31](https://github.com/gregkh/linux/commit/e387ebe5cd31720b1e0281fd045be4eef36fadb3) | ipc/shm: fix RSS accounting for hugetlb shared memory |
| d96c5bfc6 | [a5e894bc87b7](https://github.com/gregkh/linux/commit/a5e894bc87b76fd980075892ba77e6bdeeb5e4d0) | ext4: reject encrypted inodes when block size > page size *(reverted 7836652bb)* |
| febea4952 | [01d1204582f1](https://github.com/gregkh/linux/commit/01d1204582f16e8b7bfce29648e5cf77a585d962) | fbdev: atmel_lcdfb: fix list_first_entry() on possibly empty modelist |
| 0113e3eb6 | [ef60f61208a3](https://github.com/gregkh/linux/commit/ef60f61208a30eb5b941b707debdf04517271b4f) | timers/itimer: Keep a nonzero value at CPU timer expiry |
| bbef1421e | [e389ae428847](https://github.com/gregkh/linux/commit/e389ae428847a2e6a3b698b5967df68ccf90361c) | tick/nohz: Reevaluate the tick for kicks flushed outside hardirq |
| f27cd2677 | [979b7ed4457a](https://github.com/gregkh/linux/commit/979b7ed4457a04c5a41c36f86052ecc6b76c67d9) | ceph: avoid pending truncate during nonblocking cap acquire |
| 22412b51f | [0405670e50f2](https://github.com/gregkh/linux/commit/0405670e50f213594366ab7eddc07002bd7f84c0) | libceph: Fix unsafe decode in ceph_redirect_decode() |
| e3bc97d1d | [10655007b9b6](https://github.com/gregkh/linux/commit/10655007b9b679e46a9e383202c7bb791e5d1d13) | libceph: Fix multiple unsafe decodes in ceph_oloc_decode() |
| 276b9bfde | [d8fc89b5bfe4](https://github.com/gregkh/linux/commit/d8fc89b5bfe4cb3aebe4c8a818247d11291b841c) | libceph: reject mismatched CRUSH weight-set sizes |
| 00abf485b | [94dbce2ae4fd](https://github.com/gregkh/linux/commit/94dbce2ae4fdb57bdb53ffa3456da777a5cfb981) | libceph: reject an initial monmap with no monitors |
| 0c9341c52 | [569a9bb1e561](https://github.com/gregkh/linux/commit/569a9bb1e5615c2b88b8d76f03a4ab82e65a673e) | libceph: fix out-of-bounds reads from repeated CRUSH bucket entries |
| baea115f4 | [ec8d583469ed](https://github.com/gregkh/linux/commit/ec8d583469ed64b4973192a21b5a41c33219721f) | ceph: clamp MDS reply result code to the errno range |
| a132242c3 | [7f702e1703c9](https://github.com/gregkh/linux/commit/7f702e1703c9648fcb02a217d66c880d00417150) | ceph: bound name skips in ceph_mdsmap_decode() by the message end |
| 6b0580add | [a81513bf5bdf](https://github.com/gregkh/linux/commit/a81513bf5bdf29cf00c0a11f56be515c1ec260f4) | bonding: fix out-of-bounds read of arp_ip_target |
| d04079303 | [134351edc28e](https://github.com/gregkh/linux/commit/134351edc28e083c61012b6c69e8e54dd7fa5bcc) | ipmr: fully initialize the synthetic IP header in ipmr_get_route() |
| 38fc0fe72 | [aa1799e93f5e](https://github.com/gregkh/linux/commit/aa1799e93f5ebb973252aec649d84d12d9c7fd1c) | ipmr, ip6mr: validate packets injected into the register vif on xmit |
| 070e2902c | [87409eedc543](https://github.com/gregkh/linux/commit/87409eedc543d288cdd49c2174f7d61eca7b8db5) | loop: check for read-write open mode on LOOP_SET_STATUS in |
| 17aa94f66 | [c3fed6272bb4](https://github.com/gregkh/linux/commit/c3fed6272bb4771a849c33c781af99afa90e90ad) | drm/amdgpu: guard VCE/UVD sched entity teardown on failed probe |
| f0b455376 | [b6743653d134](https://github.com/gregkh/linux/commit/b6743653d134c9ef8436e2db1be1ad4c1e0d0091) | macvlan: fix passthru promiscuity accounting while down |
| 5e098ef1d | [d54b21d82430](https://github.com/gregkh/linux/commit/d54b21d824302af52d06574870817fbe14774dab) | net: hisilicon: hisi_femac: Stop the receiver before releasing the RX |
| 9d1d10f9c | [1e860f42f41c](https://github.com/gregkh/linux/commit/1e860f42f41c6fbf3304f6a52be38245b9394982) | ppp: fix stale pointer access after pskb_may_pull in ppp_ccp_peek |
| c0f8c01a7 | [635e760169a8](https://github.com/gregkh/linux/commit/635e760169a87abf03874cd4636cd91b580cb427) | nvmet-rdma: reject short connection requests |
| 712f043e6 | [d1512773a0d5](https://github.com/gregkh/linux/commit/d1512773a0d539669440bd9f6d050b8e12923b5f) | nvmet-rdma: fix out-of-bounds write in nvmet_rdma_map_sgl_inline() |
| 5c110ae95 | [94f93c61b1a5](https://github.com/gregkh/linux/commit/94f93c61b1a5dd08d011be58172ce4392b849008) | nvmet-fc: only send read data for successful commands |
| 33d4f2520 | [11db8ab55e1a](https://github.com/gregkh/linux/commit/11db8ab55e1a7533e9cfe57687ab142ba67d3c84) | nvmet-fc: Tear down the association when the admin queue allocation |
| 601bbf39f | [ac0159129e2c](https://github.com/gregkh/linux/commit/ac0159129e2cb99a70c4b80cfbf58d03e092dc7b) | kgdb: Fix buffer overflow in the 'm' packet handler |
| 6e95cc590 | [9ca9e8c857b5](https://github.com/gregkh/linux/commit/9ca9e8c857b55a081d5a1f8039b27cbb4d646b49) | kgdb: Fix buffer overflow in the qRcmd packet handler |
| 06c307183 | [d7314b51341c](https://github.com/gregkh/linux/commit/d7314b51341c037973ce022f12c6009fd07b021e) | tg3: Invert restart quirk logic to restrict SNP power-down bypass |
| 7aeeac429 | [948e604aca8a](https://github.com/gregkh/linux/commit/948e604aca8af30490accf7d46d44814ffa26f80) | mount: refuse setns() with a shared fs_struct again |
| a085608d0 | [dda51b737216](https://github.com/gregkh/linux/commit/dda51b73721684637ab8e9bd97c78228b99c4bd2) | tcp: check congestion control restriction first |
| d519f043e | [6ec46f8f1977](https://github.com/gregkh/linux/commit/6ec46f8f1977d218bf2494ce276152b2d01424af) | apparmor: remove fs entries created by a failed policy load |
| c4e5bda22 | [f48151da595e](https://github.com/gregkh/linux/commit/f48151da595e74efdc23d83d8d6d142207b8c731) | ocfs2: read the xattr entry hash before defragmenting the bucket |
| f7ce91366 | [97ba44a2aa4c](https://github.com/gregkh/linux/commit/97ba44a2aa4c7ab011a93ce94cb595200fe4ea4f) | apparmor: on failed load ensure profile files are removed before |
| 4d1753572 | [dc6d814562b6](https://github.com/gregkh/linux/commit/dc6d814562b65813556933dbda1015cef61dabf8) | xen-netback: Fix XenBus connection failure cleanup |
| 8f5dc65b4 | [f96f16592a32](https://github.com/gregkh/linux/commit/f96f16592a32430a0582309d73a873b6d3ee2bdb) | xen-netback: Zero out sring pointers on unmap |

### v7.3.5

| Local | Upstream | Subject |
|---|---|---|
| e85eee698 | [2a83fcb50f3c](https://github.com/gregkh/linux/commit/2a83fcb50f3c25c493cc4389619340fefe9d6ac4) | NFSD: Complete a cld upcall when the daemon closes the pipe |
| 9ccc73057 | [6fff9de5c5b4](https://github.com/gregkh/linux/commit/6fff9de5c5b425817588eeed42bd56d665751c13) | wifi: brcmfmac: cfg80211: Report port_authorized for 4-way HS offload |
| 1f185c0e8 | [b79251c881bb](https://github.com/gregkh/linux/commit/b79251c881bb39f70c6f6fb30ad5d454b78c9f4a) | media: uvcvideo: Add autosuspend quirk for AVerMedia Live Gamer HD 2 |
| 2bd07f821 | [65444446f0c5](https://github.com/gregkh/linux/commit/65444446f0c595c0e250368cde88735b59ccc446) | media: uvcvideo: Force UVC version for Avermedia GC515 |
| 7f08ec335 | [5bfef2b6dafe](https://github.com/gregkh/linux/commit/5bfef2b6dafe83fe2d8d210d54093a8f48cfc97e) | 9p/trans_virtio: reject mount tags longer than NAME_MAX at probe |
| db0e569e1 | [4d183e6f1532](https://github.com/gregkh/linux/commit/4d183e6f153245aca2534e372152583b868dd925) | 9p/xen: fix refcount leak in p9_xen_response() on wrong tag |
| 4ebd18212 | [86de3a1118a1](https://github.com/gregkh/linux/commit/86de3a1118a16dbbbe5fabe9aa20ffb93c072ed5) | xfrm: interface: validate the IP header on xmit |
| 5d71fcc2e | [3be436cbd3d2](https://github.com/gregkh/linux/commit/3be436cbd3d265fe4fcfbb5b650edad7b2108443) | drm/drm_crtc: ensure dma_fence_ops remain valid during device unbind |
| 030b755dd | [35c5a5ea4418](https://github.com/gregkh/linux/commit/35c5a5ea4418571997a7e7af3e7e8922b136f6e6) | wifi: mac80211: reload TDLS header pointer after skb_linearize() |
| 54a99fb70 | [7ed5dce55fa8](https://github.com/gregkh/linux/commit/7ed5dce55fa8393972b1bf2bf5af1c818c5e7dc2) | wifi: brcmfmac: map msgbuf RX packet IDs bidirectional |
| 09188f9e4 | [71f756a4c064](https://github.com/gregkh/linux/commit/71f756a4c064b0312f46617c20893ecc17c332e4) | wifi: rsi: Skip TX aggregation setup for non-QoS frames |
| a42fc31ae | [9d8ec0b5b529](https://github.com/gregkh/linux/commit/9d8ec0b5b5295bd23d979d1b2b905de25c36fff2) | wifi: cfg80211: fix out-of-bounds read in valid_rule() |
| 66fec32e6 | [9ee552a42c39](https://github.com/gregkh/linux/commit/9ee552a42c3905b4547e83173d46413137ec329a) | drm/vc4: Publish the output fence outside of job_lock |
| 0683c7707 | [5def91015ba7](https://github.com/gregkh/linux/commit/5def91015ba7b59de62a81384572da7281b8a033) | xfrm4: use a full socket for local errors |
| 96461e3a6 | [f057a8bfeb6f](https://github.com/gregkh/linux/commit/f057a8bfeb6ff89c65e95540b8700a53c66d4a31) | scsi: aic79xx: Fix NULL pointer dereference in device reset |
| 6781f2ab1 | [6a6e7d7230cd](https://github.com/gregkh/linux/commit/6a6e7d7230cd4e0a6c003bae5b85bf37a1e77b94) | scsi: target: Fix demo-mode dynamic ACL dev-entry UAF vs LUN teardown |
| 95c9d7eaa | [9b4cf60c6b73](https://github.com/gregkh/linux/commit/9b4cf60c6b739461c5b4ec9c52587da6b2608786) | 9p/xen: validate the response size from the backend |
| 371454979 | [4e915aa85661](https://github.com/gregkh/linux/commit/4e915aa8566173b44146bc46177c85afbe6bdf96) | 9p: don't decrement a server-owned zero nlink |
| 8ca2151f6 | [f91f64a91682](https://github.com/gregkh/linux/commit/f91f64a91682c07e6c5f059804e709656364e8a6) | batman-adv: Close OGM aggregation before transmission |
| 486e6826d | [4eb19a389d74](https://github.com/gregkh/linux/commit/4eb19a389d74f06901b4cd6f24b996b2e84eaefc) | batman-adv: dat: initialize orig_node of unfilled candidate slots |
| 7bd3b85c9 | [522e4aece2e9](https://github.com/gregkh/linux/commit/522e4aece2e96cacbb8a6ae1eec0d4c0dd6f4fed) | batman-adv: fix skb leak when hard_iface is being released |
| 48bd27155 | [f89eda5a9ccf](https://github.com/gregkh/linux/commit/f89eda5a9ccf82cba06b085b42ebc4886b8dfe9e) | batman-adv: stop originator purge worker before freeing TT |
| cda224da0 | [66dfb2cacda7](https://github.com/gregkh/linux/commit/66dfb2cacda7faae614d688943d85e75abf7f586) | ipv6: raw: fix use-after-free in rawv6_send_hdrinc() |
| 4c152733b | [ed6c53b27be4](https://github.com/gregkh/linux/commit/ed6c53b27be492643da2017c6f8e2732be5edf1a) | sctp: account for chunk padding in sctp_init_cause() |
| be936e2c2 | [16b8f07d1ed5](https://github.com/gregkh/linux/commit/16b8f07d1ed50d4a8da468b56484873784dd8f4a) | btrfs: fix chattr failing on nodatasum files that have the compress |
| 9eee39b2c | [1960146913b3](https://github.com/gregkh/linux/commit/1960146913b31b288ed2cd607d103ee3b41681d4) | btrfs: prevent deleting the wrong subvolume by ID |
| 82b56e857 | [f5d3eb483fed](https://github.com/gregkh/linux/commit/f5d3eb483fed59fc0f3b059b8b6a32cedc922360) | ALSA: us122l: Add missing NULL check in usb_stream_hwdep_mmap() |
| 1efa97e1a | [ceb0d8c22473](https://github.com/gregkh/linux/commit/ceb0d8c22473933099b46cec70639d0f1f7c68ad) | ALSA: usx2y: Initialize idle URBs before submitting streams |
| a5854bdd2 | [23503acb214c](https://github.com/gregkh/linux/commit/23503acb214cbefaf3945d05ab9667ff11ae3de9) | bpf: Fix skb_pull() BUG in __bpf_redirect_neigh() |
| 2263726cd | [f01a394fe2a0](https://github.com/gregkh/linux/commit/f01a394fe2a00d3cb4cf2cda279c58604a2540ad) | x86/csum: Relax the len and proto constraints in 32-bit |
| 992188464 | [c4ba1716853d](https://github.com/gregkh/linux/commit/c4ba1716853de5178a9df785844ebb5e397a80e6) | net: atl1c: drop oversized RX frames instead of panicking |
| 1635cac47 | [68b2aa37afa3](https://github.com/gregkh/linux/commit/68b2aa37afa390f08de13bc0bac61a9ded3318bc) | mm/mempolicy: charge shared policy nodes |
| dec57d911 | [59511d630a69](https://github.com/gregkh/linux/commit/59511d630a6942356ac4b6984797998a8f3a9017) | mm/shmem: fix truncation of files containing only swapin-error |
| 473e13ecb | [5426cd43a4d2](https://github.com/gregkh/linux/commit/5426cd43a4d28f1041c9ca45955121b921f29548) | mm/memfd: make f_pos accesses atomic |
| 29aa4e31a | [f898439ace7f](https://github.com/gregkh/linux/commit/f898439ace7f89922e853b43bcbfcd26ea2e0a98) | vringh: bound top-level re-entry into indirect tables |
| 11c22fb6e | [60a792b97933](https://github.com/gregkh/linux/commit/60a792b97933a686316737838cd007d27963011e) | vringh: reject empty / undersized indirect descriptor tables |
| 4236be9b2 | [5b51ff0887b9](https://github.com/gregkh/linux/commit/5b51ff0887b9f88d042b92dd07fcdda4132f0ebc) | hwmon: (lm87) Fix drvdata type confusion in vrm_show() and |
| 5c0e95fd8 | [c4a01c2a80b2](https://github.com/gregkh/linux/commit/c4a01c2a80b203ab5f80885f6994346fe217f19c) | hwmon: (nct6683) Fix incorrect struct cast in show_pwm() and |
| 117f2e34f | [7d8746d7dc9c](https://github.com/gregkh/linux/commit/7d8746d7dc9cc4003661011424e5880ea7ae364b) | mm/migrate: untag addresses when querying page nodes |
| 5f4757aac | [f8f9cbc34a30](https://github.com/gregkh/linux/commit/f8f9cbc34a309a388c052706f3329d1b52985aa3) | mm/cma: accept memory of CMA areas reserved at a fixed address *(reverted 09e3f86ab)* |
| 090830a50 | [8ff981aa283a](https://github.com/gregkh/linux/commit/8ff981aa283a0ce516c2dc65a48a185ed336c657) | openrisc: export __mulsi3 for modules |
| 1d300dc03 | [9a40c050f583](https://github.com/gregkh/linux/commit/9a40c050f58344615a0604701b5d299519833163) | ocfs2: find the xattr entry again after defragmenting a bucket |
| 68349779c | [9c191a7a4488](https://github.com/gregkh/linux/commit/9c191a7a44882487e291e09f095d2ae4d7cca146) | ocfs2: find the xattr entry again after converting a block to a |
| 1bf29135d | [e8de099f2958](https://github.com/gregkh/linux/commit/e8de099f2958c84aa23186c5481e69f7ffd39355) | ocfs2: do not read the entry array of an empty xattr bucket |
| 9921f4d12 | [7133a0d0954c](https://github.com/gregkh/linux/commit/7133a0d0954c109f1764ebf8ab32d7e757a6c587) | ocfs2: do not index before the entry array when dividing an empty |
| c99974350 | [cd7c3563a98f](https://github.com/gregkh/linux/commit/cd7c3563a98fe8c984463d83772e518cb7e68356) | ocfs2: do not read the entry array of an empty xattr block |
| e4a425cee | [7b90009546f5](https://github.com/gregkh/linux/commit/7b90009546f5d3f3ac9428040cd7ffbdfd60f2eb) | fat: hold truncate_lock in fat_write_failed() |
| 8f090e38c | [61469249aab0](https://github.com/gregkh/linux/commit/61469249aab03799b0d3294b7a0cd25dd303017a) | ocfs2/dlm: serialize migration MLE cleanup on failure |
| 44dfb9f24 | [126429e2f503](https://github.com/gregkh/linux/commit/126429e2f503ade63502978beb0c519066442250) | ocfs2: stop recovery before shutting down local allocators |
| fb79a4c19 | [0988f0c0c7c9](https://github.com/gregkh/linux/commit/0988f0c0c7c908f0ff77fd8b90ce9918a1f41479) | ocfs2/cluster: unlink socket containers before releasing resources |
| 26af09e34 | [a25c02af29c3](https://github.com/gregkh/linux/commit/a25c02af29c3e95128e4343fceb4bdace8e480a0) | ocfs2: wait for filecheck kobject release after a failed add |
| 811d9f8f1 | [b7eb276a39b1](https://github.com/gregkh/linux/commit/b7eb276a39b14e685c2fe578f8ac22fc48ff9e6c) | xfs: fix wrong compat fields in xfs_ioctl32_bstat_copyin() |
| 35143f008 | [d8c2bc88460f](https://github.com/gregkh/linux/commit/d8c2bc88460f89e543ab3af622fc8f34c7011d71) | xfs: clamp a pNFS LAYOUTCOMMIT extent before computing its end |
| 79753e277 | [29f3c1be4e55](https://github.com/gregkh/linux/commit/29f3c1be4e554c9dbc66e13333034e0947477cb6) | xfs: clamp the pNFS layout range to the maximum file size |
| 861ad449a | [30bb61651d2d](https://github.com/gregkh/linux/commit/30bb61651d2da5a502cf504bcdad16c093c1bb08) | xfs: fix recovery of partial attr removals |
| f58e4813f | [64ae7959a1df](https://github.com/gregkh/linux/commit/64ae7959a1df8af8eec504e31df2ec9670424a4e) | mm/mmu_gather: fix flushing ranges with 4 GiB or larger |
| 52bd86cbf | [b4417d08034a](https://github.com/gregkh/linux/commit/b4417d08034a7b4a3083e0e2d95429d4542524f2) | mm/mremap: use pudp_huge_get_and_clear() when moving huge PUDs |
| 917941aba | [22d043c1da48](https://github.com/gregkh/linux/commit/22d043c1da48d6c7274f9dd900714b6d58b7b9c6) | mm/madvise: fix data loss from MADV_FREE on a KSM page |
| 64df2f90e | [7a81bc23dade](https://github.com/gregkh/linux/commit/7a81bc23dade8082187be6d9cc36e4be4b7207e2) | mm: fix unmap_mapping_range() beyond 4 GiB on 32-bit |
| 1f8a7b510 | [890e118e95bf](https://github.com/gregkh/linux/commit/890e118e95bfc2aae4432ec2a95192d6f9193211) | mm/ksm: reset the unstable trees of all nodes |
| 0b68840e9 | [466d6844c8f1](https://github.com/gregkh/linux/commit/466d6844c8f19fba16b668b49861bdb8d7ded282) | mm/huge_memory: set the mmu_gather page size in zap_huge_pud() |
| 2edbc00d4 | [bc53aab4881a](https://github.com/gregkh/linux/commit/bc53aab4881adc134f495092034e9e7c0791d84c) | ipv6: fix device binding after failed datagram connect |
| 31e4cd733 | [0de95c96655c](https://github.com/gregkh/linux/commit/0de95c96655c8a12df62e47871016f49e5cd8618) | drm/amdgpu: Only enable HDMI audio if display supports it |
| 1184bdc99 | [29b8758b4700](https://github.com/gregkh/linux/commit/29b8758b4700357909f06705a0c48c7a60c556d5) | nvmet: don't return memory contents beyond valid data when reading |
| ad77ac41c | [b0958b1397fb](https://github.com/gregkh/linux/commit/b0958b1397fb5ffdb995c0ccc74349841929c08d) | arm64: mm: validate /dev/mem mmap ranges without overflow |
| 3877ef411 | [a1f7f37417ba](https://github.com/gregkh/linux/commit/a1f7f37417bacf2eaf80a8ce6b598b1fa56f8906) | drm/nouveau/nvkm: clear use.enabled when subdev init fails |
| dda8df1c1 | [2139cb633d48](https://github.com/gregkh/linux/commit/2139cb633d48ebbbaec88d2e5a8ebe8e774df4fb) | drm/nouveau/devinit/gf100-: try to avoid double-running vbios scripts |
| 365585c05 | [023d3e117620](https://github.com/gregkh/linux/commit/023d3e1176202339cd94a3d732e3aec74e36ba22) | ALSA: cs46xx: Handle SCB creation failures before dereferencing |
| 89c5082a2 | [db51425c9eb0](https://github.com/gregkh/linux/commit/db51425c9eb038a8e40e09b837afde015ae9e3ec) | ALSA: line6: Reject capture buffers smaller than two packets |
| 6a33fcb69 | [d21746bafdb8](https://github.com/gregkh/linux/commit/d21746bafdb8e1a5fc9bdcb86f603d827a500a62) | ALSA: caiaq: free the EP4 URB when input setup fails |
| 51ecfc1bf | [4cbb826b3b36](https://github.com/gregkh/linux/commit/4cbb826b3b36df6c275454287ba1df4564a5370b) | ALSA: usx2y: Require a buffer of two URBs |
| 7919766f1 | [8288ba942cfd](https://github.com/gregkh/linux/commit/8288ba942cfd20621c05e16978b7c3da91513ae1) | net/smc: don't spin in smc_rx_recvmsg() while a pipe holds spliced |
| 266c237b0 | [da582d84fcf5](https://github.com/gregkh/linux/commit/da582d84fcf5f2f0c1d7760e1a899ca7cedb80fc) | udf: don't let the extent type hide an exhausted free-space table |
| edec6d4b8 | [e614c3e35a66](https://github.com/gregkh/linux/commit/e614c3e35a6699ed691b4d17e1ec4230e34aa3eb) | udf: check the unallocated space table when it is loaded |
| ce9dedaa0 | [94401199df90](https://github.com/gregkh/linux/commit/94401199df90e1c2a50c6e4b73618ac5a4ba83ba) | udf: don't use eloc after the end of the unallocated space table |
| 7572569aa | [30b76362f80d](https://github.com/gregkh/linux/commit/30b76362f80d39d80f1197c88b284d9fa7952356) | MIPS: mm: Fix the cache error vector jump for XKPHYS kernels |
| 3cac65208 | [4e65c502b897](https://github.com/gregkh/linux/commit/4e65c502b8975e7c3c3d84aba59cd04af1dd6b8a) | MIPS: sgi-ip32: Mask MACE PCI interrupts in CRIME only |
| e7e3515f4 | [a55a7df2cf78](https://github.com/gregkh/linux/commit/a55a7df2cf788234850d9053ecc25a5470175929) | MIPS: sgi-ip32: Leave MACE PCI control alone in config accesses |
| 306500af0 | [cf399d4abbed](https://github.com/gregkh/linux/commit/cf399d4abbeddc317f8160a79fefb4016c469862) | nvmet: bound the traddr and trsvcid configfs writes |
| 7740a4fc3 | [6f083fbccd5f](https://github.com/gregkh/linux/commit/6f083fbccd5f06889bc08e1182bd02c0383b9121) | perf/core: Don't send SIGTRAP after exec removed the event *(reverted 7d8f70386)* |
| 7dd88cba5 | [ade63af6cfb7](https://github.com/gregkh/linux/commit/ade63af6cfb7b3ca19ced28730fd6461e8d1d410) | x86/nmi: Ignore negative NMI handler durations |
| 2948c11fc | [6b67cdb463b0](https://github.com/gregkh/linux/commit/6b67cdb463b006e57f15e3fe4ea03b00f0ac9ee5) | ata: libata-pmp: disable the SEMB port on Marvell 88SM9705 |
| 1c04e019c | [9c1d14d3b66b](https://github.com/gregkh/linux/commit/9c1d14d3b66b3e1dd96ee664c0dd2548f2b77a52) | ceph: clamp the inline data length in ceph_fill_inline_data() |
| 999a16f58 | [aff4d5d10f2d](https://github.com/gregkh/linux/commit/aff4d5d10f2dcb4a9b604e27414dafa1d51b6406) | batman-adv: tt: send ROAM_ADV on each roamed back client |
| 9450fcb38 | [2e4c9ab2574e](https://github.com/gregkh/linux/commit/2e4c9ab2574eeaa7b893c7d35b4a9f60fd681ddd) | ALSA: usb-audio: keep MIDI input running for Roland TD-11 |
| d4d0b57b1 | [ad1320865b18](https://github.com/gregkh/linux/commit/ad1320865b1826ffa2e81e37c49535751e81335c) | sctp: hold shkey across socket migration |
| 06bb25828 | [52ffeaa358d1](https://github.com/gregkh/linux/commit/52ffeaa358d1f3d91aa87a26ad90d77769cff74b) | sctp: re-point retained control chunks on association migration |
| aa0ff18e1 | [3cee6f795532](https://github.com/gregkh/linux/commit/3cee6f79553202d7d3954555560ac38d719344b8) | dmaengine: qcom: bam_dma: Defer IRQ trigger type to device tree |
| dbe207530 | [82eed160cfa7](https://github.com/gregkh/linux/commit/82eed160cfa7a296ae4eb5acb8dd8f493323eea7) | dmaengine: qcom: bam_dma: free interrupt before the clock in error |
| f82d3f223 | [2a62c32760a8](https://github.com/gregkh/linux/commit/2a62c32760a8fbf464a7388853d19bc62c5cc423) | assoc_array: don't lose objects when a shortcut is split on a word |
| 4b3171465 | [20b436c1ae8d](https://github.com/gregkh/linux/commit/20b436c1ae8d37032f888c725915729830dc52f2) | assoc_array: don't lose objects when a root shortcut is split at |
| 7ddbbf99e | [a624a7ce7d85](https://github.com/gregkh/linux/commit/a624a7ce7d85b514d949b6c7a049f43ac96f3257) | assoc_array: move in-place insertion into a function of its own |
| 698d69c3e | [1159eaf9acb3](https://github.com/gregkh/linux/commit/1159eaf9acb3de1417fb86b382b5e41b46eb17a4) | assoc_array: fill the segment cache in one place |
| 5d2308443 | [3c99a07bc82b](https://github.com/gregkh/linux/commit/3c99a07bc82b051771ce0eb69274aceb9abf1eb7) | assoc_array: move node splitting into a function of its own |

### v7.3.6

| Local | Upstream | Subject |
|---|---|---|
| 2928b4d52 | [c06fcc258db0](https://github.com/gregkh/linux/commit/c06fcc258db0c0c7f607e64a7ce6a157bb2414b1) | serial: max310x: schedule tx_work directly from the IRQ handler |
| 9ca27bafa | [003e99cf33e3](https://github.com/gregkh/linux/commit/003e99cf33e344a380ba10b3e04ccb862f3d9dc3) | iio: humidity: hts221: report available values via read_avail() |
| 803efac02 | [b573f7966695](https://github.com/gregkh/linux/commit/b573f7966695470dd9f5659d32681e7e2821d426) | selftests/filesystems: Add .gitignore for fscontext_ns_test |
| 1dd4f254d | [c711461303af](https://github.com/gregkh/linux/commit/c711461303af9f796b293b5ac06f49a885e46e71) | kexec_file: stop the top-down search before it underflows |
| 9afb715b2 | [598e90593138](https://github.com/gregkh/linux/commit/598e905931380f0714d5fd50cecfac615a1ec742) | perf jitdump: Fix extended header read that always fails |
| 9e66ae26c | [2bd967f3adcb](https://github.com/gregkh/linux/commit/2bd967f3adcba1d3e54f10b0d8b25f950e4f03fd) | perf jitdump: Fix debug_data and unwinding_data leaks |
| 5f005381c | [06c7cf7a072f](https://github.com/gregkh/linux/commit/06c7cf7a072fcd52e68471628c56630d2bdcc650) | perf jitdump: Validate code_size against total_size in code load |
| 90ee3dd9d | [dfe8fe96efca](https://github.com/gregkh/linux/commit/dfe8fe96efca3c32979dc0859f88e15b677d25f1) | perf jitdump: Prevent integer underflow in debug info size |
| c0933e762 | [ede3cd815167](https://github.com/gregkh/linux/commit/ede3cd8151675c2983cd49104b1e9b25a3712ed8) | perf jitdump: Bounds-check debug entry byte-swap loop |
| 9be26f14f | [0155f05ea6e1](https://github.com/gregkh/linux/commit/0155f05ea6e133c18a04b8b5945cac59870da156) | perf jitdump: Check snprintf return before computing header size |
| 83a7c421f | [51e14e495f0c](https://github.com/gregkh/linux/commit/51e14e495f0cea061bbad33e7635f7fd857113ad) | perf jitdump: Validate debug entries on native (non-swap) path |
| 003f5dcaf | [98bfe1142ccb](https://github.com/gregkh/linux/commit/98bfe1142ccbaa5ffdca5dcdddd26f238ad33585) | perf jitdump: Validate sym string NUL-termination in code load |
| ed1b8f9fa | [5f01cb141169](https://github.com/gregkh/linux/commit/5f01cb141169fe422c42279f7d502479b1ff9fd2) | spi: omap2-mcspi: Remove unbalanced pm_runtime_put_sync() calls |
| 811b5602a | [db57f6517bf6](https://github.com/gregkh/linux/commit/db57f6517bf65523968ae29cd34a790bfa7d32af) | staging: octeon: schedule the TX cleanup tasklet every 1024th packet |
| bf7cc0612 | [aeedf85beac5](https://github.com/gregkh/linux/commit/aeedf85beac51c7cd8f7bf4c918a0104dfdb8b78) | microblaze: CCF: fix refcount leak |
| 27287ac2e | [8518fd17ccef](https://github.com/gregkh/linux/commit/8518fd17ccef4a7d77877ccb0403b722106ad1a4) | microblaze: prevent ptrace writes to MSR and pt_mode |
| 2f857ae96 | [62c267ce9744](https://github.com/gregkh/linux/commit/62c267ce97444f8a381f2bb3cd5d534eb362c540) | dmaengine: fsl_raid: don't invoke client callback under desc_lock |
| 8f2efdd11 | [d805aa5b6088](https://github.com/gregkh/linux/commit/d805aa5b6088b193debabaa80cc0991bfa2bd057) | dmaengine: fsl_raid: avoid free_q underflow in free_chan_resources |
| e5a0a73d0 | [aeebb4884f0e](https://github.com/gregkh/linux/commit/aeebb4884f0e8feb9929f013067488b7f2081f33) | selftests/clone3: tighten CLONE_CLEAR_SIGHAND conflict test |
| 64e74a155 | [37d550172c2d](https://github.com/gregkh/linux/commit/37d550172c2d3cdb3a5ace3e6cb0625967d86349) | crypto: asymmetric_keys - fix OOB read in pefile_parse_binary |
| dbe310447 | [25f3f2ff88ae](https://github.com/gregkh/linux/commit/25f3f2ff88ae604a3b473b501fc55d58fcb0f5eb) | wifi: mac80211: fix swapped fq_overlimit/fq_overmemory in aqm debugfs |
| 096b9e83b | [e61c1a1103e2](https://github.com/gregkh/linux/commit/e61c1a1103e2617e8f86288368911a8591e35c1e) | memory: brcmstb_dpfe: validate firmware section sizes |
| 97d68b54a | [41e25ef5e417](https://github.com/gregkh/linux/commit/41e25ef5e417c62eb7bf39b187242b283b3ef9f1) | efi/cper: Reject an error status block length that wraps a u32 |
| ccdc12825 | [e1fd582a8134](https://github.com/gregkh/linux/commit/e1fd582a8134150aa10c1f0286dbce00cf63b086) | ACPI: extlog: Validate elog record length before walking sections |
| 6c912a50a | [02f6847e1822](https://github.com/gregkh/linux/commit/02f6847e1822714a4201b87e42f92b0d43e8549d) | perf evsel: Validate RAW sample before byte swapping |
| 43a86707d | [32c7f7f80e5f](https://github.com/gregkh/linux/commit/32c7f7f80e5f7f2764682fd456054478fc11c8d9) | gpio: crystalcove: add missing MODULE_ALIAS() |
| 39291e228 | [e967d479b65c](https://github.com/gregkh/linux/commit/e967d479b65c778cd2394ab185e289beefcf996d) | ASoC: mediatek: mt6797: fix wrong unwind order and error code in |
| d10fe8c29 | [17dbb6938d3a](https://github.com/gregkh/linux/commit/17dbb6938d3ab444cd6be1c95506450595a8800d) | pwm: lp3943: fix NULL pointer dereference for an unconfigured channel |
| 05e838e61 | [f10d96b1c549](https://github.com/gregkh/linux/commit/f10d96b1c549a2f43506e9bf847196839808b8dc) | dmaengine: mediatek: hsdma: fix runtime PM leak on init failure |
| 1fefe06dc | [4a1a2d8b8529](https://github.com/gregkh/linux/commit/4a1a2d8b8529cc569b769b92fcd71c53805cbeb2) | dmaengine: img-mdc: Fix runtime PM usage counter leak |
| 4894181d6 | [08f04d5ab868](https://github.com/gregkh/linux/commit/08f04d5ab868bc28d3115f7406499e8e5d1d1765) | dmaengine: zynqmp_dma: drop redundant label |
| 8c4e7ad51 | [f16c512a07b9](https://github.com/gregkh/linux/commit/f16c512a07b954aa3b0b3c580e7abb5dd4f5e703) | ACPI: button: Add lid_init_state quirk for Razer Blade Stealth 13 |
| eb1e42cef | [ece9baab2a6e](https://github.com/gregkh/linux/commit/ece9baab2a6e79224d3f591893be23b540b1625f) | power: supply: bq24190_charger: use the wake irq API |
| a899ebd0c | [b9022584ebba](https://github.com/gregkh/linux/commit/b9022584ebbae81f7bbe4a61bd1df0d0a95e1a99) | PCI: xgene: Use managed clock for PCIe controller |
| c362439f3 | [d937ca39cc44](https://github.com/gregkh/linux/commit/d937ca39cc44a01ce64865dd25b1e205a05ae3a0) | usb: image: microtek: stop SG processing after transfer errors |
| 2e001fb06 | [0c6cae0f5623](https://github.com/gregkh/linux/commit/0c6cae0f56239e3274b30dbe5b362cd297ccacc7) | USB: usbmon: fix null-ptr-deref in mon_bus_remove() when |
| 726207908 | [e93731c29f74](https://github.com/gregkh/linux/commit/e93731c29f749d5b2495a67109d1f0804ab3b89d) | USB: pci-quirks: Release EHCI device reference |
| f7635ec57 | [ec67dacb75eb](https://github.com/gregkh/linux/commit/ec67dacb75ebd11fbe6d727e6f37c0ef5e3d3431) | usb-storage: alauda: do not do DMA from the stack |
| 39f35ec7a | [eb882419790c](https://github.com/gregkh/linux/commit/eb882419790c6710646904c6b25132189152cf33) | usb-storage: alauda: check the return value of alauda_read_map() |
| 730421027 | [c4542993c071](https://github.com/gregkh/linux/commit/c4542993c071fcafe7335698bf52650dee7e3555) | usb-storage: alauda: fix out-of-bounds zone index |
| a5bb0d416 | [4b30c89fb369](https://github.com/gregkh/linux/commit/4b30c89fb36924983be652bb24fc49e20390bf27) | usb: musb: da8xx: depopulate OF children on remove |
| 2e7bbb40c | [8d70a378e702](https://github.com/gregkh/linux/commit/8d70a378e702141424e27e0b8341e421f058635d) | usb: musb: da8xx: depopulate OF children on probe failure |
| db4732db6 | [d09cd5e8bbc9](https://github.com/gregkh/linux/commit/d09cd5e8bbc98969b5333015b45c525078ac0f6f) | dmaengine: sprd: use clk_bulk API to fix clock imbalance |
| 46eed6e19 | [048884b782b1](https://github.com/gregkh/linux/commit/048884b782b137229399b9f727b6437d9b4f1071) | usb: gadget: composite: avoid warning on aborted delayed status |
| 33343d86d | [e84caed6e7f5](https://github.com/gregkh/linux/commit/e84caed6e7f58d96ea2e4aaa0b947ab05faa451b) | usb: gadget: f_mass_storage: ignore class requests while inactive |
| 710d078e4 | [26d48e9fb699](https://github.com/gregkh/linux/commit/26d48e9fb6997f4026dd86daecf8d2c12258f698) | dmaengine: fsl_raid: zero CF descriptor pool allocations |
| a1f3909ad | [86420fe30931](https://github.com/gregkh/linux/commit/86420fe3093161971b4064e05be11ffff1df76aa) | drm/amd/display: Exit IPS before connector detection on resume |
| 808c7f43e | [dfdfda2a9584](https://github.com/gregkh/linux/commit/dfdfda2a95843706428a9d95ab546cb10983e684) | regulator: ab8500: Fix AB8505 VANA voltage selectors |
| bd7461179 | [4ec4df7e5418](https://github.com/gregkh/linux/commit/4ec4df7e54182edb6955caace37684e535e462dc) | regulator: ab8500: Handle AB8505 VINTCORE selector 7 |
| 7d73524c2 | [b9fc8a8d31b9](https://github.com/gregkh/linux/commit/b9fc8a8d31b914b09329240f532ff0e9c00cd727) | regulator: ab8500: Treat cut 1.0 VAUX3 as fixed |
| a786a1eb0 | [a5ee78846015](https://github.com/gregkh/linux/commit/a5ee78846015512b4d3d32f8aa463024a23234ce) | regulator: ab8500: Test dedicated enable bits only |
| ead336426 | [71ac88785730](https://github.com/gregkh/linux/commit/71ac8878573058e2b85210760ccaeaac90796c35) | regulator: ab8500: Propagate mode enable read errors |
| 58819f28c | [5145bb6a2c26](https://github.com/gregkh/linux/commit/5145bb6a2c2683d541828f86d5321e0565f2e30c) | sit: fix UAF in ipip6_tunnel_del_prl() |
| df93434fc | [88b84cae6b94](https://github.com/gregkh/linux/commit/88b84cae6b94087d3a9679845fe28ad19c7bef8b) | ip_tunnel: use WRITE_ONCE in ip_tunnel_encap_setup |
| 2e9c72eac | [a52652efd8f9](https://github.com/gregkh/linux/commit/a52652efd8f985397e87669f505af83f06e335cf) | gfs2: Fix journaled truncate range end offset |
| 8f00e6ea6 | [1418b5633ca9](https://github.com/gregkh/linux/commit/1418b5633ca973723fd20db5c394e5b031f2bd85) | block: cap atomic write size by PI buffer size constraints *(reverted cc79bfb52)* |
| 14a62d862 | [0a6cf2b7adcb](https://github.com/gregkh/linux/commit/0a6cf2b7adcbd362039e9d282f73aff3f24022ca) | firewire: cdev: Fix FW_CDEV_IOC_CREATE_ISO_CONTEXT references in |
| ab6531feb | [00d4d31e4fdf](https://github.com/gregkh/linux/commit/00d4d31e4fdfe51312f0184f8d162b8d4de172dc) | firewire: core: remove unused link field in fw_packet structure |
| fbf405bde | [9d4c98219598](https://github.com/gregkh/linux/commit/9d4c98219598e77ca7044c453ae6994519ac0a96) | drm/pl111: drop alpha formats the hardware cannot scan out |
| 197b66319 | [c5991239b148](https://github.com/gregkh/linux/commit/c5991239b148d40d4981901968b3a6a838ff517b) | x86/svm: Avoid sign extension of SVM_EVTINJ_VALID in 64-bit |
| 4d0a1045e | [3742867ce965](https://github.com/gregkh/linux/commit/3742867ce96539100ed5f4c754f04273d8aa00d7) | spi: Fix the return value in spi_new_ancillary_device() kernel-doc |
| db752f55a | [5915ab523e33](https://github.com/gregkh/linux/commit/5915ab523e33057224a0240e27b88c6c2798b919) | ata: libata-scsi: Fix ata_scsi_hotplug() reference in kernel-doc |
| 5da40f01f | [700a0a6892f7](https://github.com/gregkh/linux/commit/700a0a6892f7c0c541d5d23837cfab98cc744d17) | gfs2: Fix the return value in gfs2_get_link() kernel-doc |
| b80b2c9a9 | [46577d366119](https://github.com/gregkh/linux/commit/46577d36611953d1b99e86493289cfc824116ad2) | ACPI: video: Fix backlight unregistration ordering |
| 505cc6997 | [b9eababe8c0b](https://github.com/gregkh/linux/commit/b9eababe8c0b9f71ce7f35f903879a7fcb6daebe) | microblaze: Pass -m{big,little}-endian through KBUILD_CPPFLAGS |
| c5bcdd497 | [65221358b6a6](https://github.com/gregkh/linux/commit/65221358b6a6ea5128accbaa6117565ab8e24aa1) | dma-fence: Fix dma_fence_enable_signaling() reference in kernel-doc |
| 9569f94e9 | [5c7b043cb1ef](https://github.com/gregkh/linux/commit/5c7b043cb1ef4bca9aa2e793dab862c0989d59c3) | wifi: mac80211: Fix the return value in mesh_path_add() kernel-doc |
| aafffac2c | [e23eab619b0d](https://github.com/gregkh/linux/commit/e23eab619b0d2dd796618406ba25da62f4d539a2) | remoteproc: core: Set trace buffer name for diagnostics |
| 4c0fb5b2d | [bcb4d469b19d](https://github.com/gregkh/linux/commit/bcb4d469b19d53dc21e4a1da12d4438e7489e150) | dmaengine: mv_xor: kill tasklet on channel add error path |
| c581cc7e5 | [047c834d939d](https://github.com/gregkh/linux/commit/047c834d939df75386cfc0603c7ddeaa23a349a4) | ACPI: tables: handle failed initrd override mappings |
| 88e4d5302 | [cdc97921de02](https://github.com/gregkh/linux/commit/cdc97921de02a0c1a8324afa03e8b3e30a72bbe6) | scsi: pm8001: Fix SATA FIS offset in struct hw_event_resp |
| c33b7ae35 | [1a33a379e678](https://github.com/gregkh/linux/commit/1a33a379e67853d6d778e6e80b214bdf1208f6f8) | md: reject v0.90 arrays with too many devices |
| 885b0ca94 | [0669c7dbd1d3](https://github.com/gregkh/linux/commit/0669c7dbd1d375f279e607a24addc2f1dae2d4f3) | md/raid5: don't BUG() on an inconsistent reshape state from the |
| 1268fa1d9 | [0d9bbbb6fafa](https://github.com/gregkh/linux/commit/0d9bbbb6fafa22659ccd4d7ab94329a43c2632d0) | md/raid5: reject raid4/5 arrays with too few disks |
| 45a839797 | [cb6a133bc75b](https://github.com/gregkh/linux/commit/cb6a133bc75bc4c5b25f7c278b6c74bf46a3d71b) | drm: bridge: dw_hdmi: Fix constant truncation warning on phy_mask |
| c6a6b58bf | [a9a2152d292f](https://github.com/gregkh/linux/commit/a9a2152d292fd0bc73814eb4a127278ee7dd3f6a) | crypto: atmel-sha - reject initialization without a device |
| 7e445b551 | [fb345025f161](https://github.com/gregkh/linux/commit/fb345025f161d17fe7c8a6048c7e80e467fa8ddf) | ACPI: CPPC: Validate the _CPC package header |
| a17aa49cd | [c42da1d3ba9d](https://github.com/gregkh/linux/commit/c42da1d3ba9d5067cf3f0676b98bcb3f5f9e3ce1) | bpf, lsm: Reject writes into the BPF LSM program context *(reverted a7a649d6d)* |
| 2dc765e49 | [70fec428c845](https://github.com/gregkh/linux/commit/70fec428c845216da98041b1ae9f16a8f54b3d68) | pstore: don't leave an ERR_PTR in the ramoops zone pointer |
| ffed25157 | [1b30df8662ac](https://github.com/gregkh/linux/commit/1b30df8662ac85a6759be4332f3bec7e3cb28efc) | pstore: reject persistent RAM zones too small for the buffer header |
| 0a2f8aac2 | [67beeb562105](https://github.com/gregkh/linux/commit/67beeb5621051eda74ca2171ea576c9602bb6cce) | randstruct: fix container_of() false positives after __mptr removal |
| a4491130c | [d229695f2162](https://github.com/gregkh/linux/commit/d229695f2162a41bfa614f175798fa56a5f1c969) | leds: flash: Prevent using uninitialized variable in |
| 793763782 | [5eb6ecb61284](https://github.com/gregkh/linux/commit/5eb6ecb612841927b5ede554a0e9d88240934282) | RDMA/cxgb4: Fix skb reference leak in rx_pkt() |
| 45f8a3701 | [65f3eab43194](https://github.com/gregkh/linux/commit/65f3eab431944415bbe5e3af1bbb2736d4bb1523) | RDMA/mlx5: Fix RQ resource reference leak in mlx5_ib_wq_event() |
| 2a9fc2c13 | [b72a639bdee6](https://github.com/gregkh/linux/commit/b72a639bdee6e07d8091718ac3e451d9c5cba1b5) | crypto: ccp - kill v3 IRQ tasklet during teardown |
| b061d380d | [67aefeccc410](https://github.com/gregkh/linux/commit/67aefeccc4101a93627f36abbd049f191b54f903) | crypto: ccp - kill v5 IRQ tasklet during teardown |
| ee3dbe107 | [adcc410bfb41](https://github.com/gregkh/linux/commit/adcc410bfb41715fef198a0975db4ed594a49bb7) | swim: Assert strobe with stable outputs |
| 9f484c823 | [a2d22b3f25c3](https://github.com/gregkh/linux/commit/a2d22b3f25c388f9fbce7bf36a45a8900dce4aa3) | swim: Select appropriate drive once only |
| 551cedfbe | [57d88c8f4ea3](https://github.com/gregkh/linux/commit/57d88c8f4ea34a4dd7c5351bd026e225c7283f3f) | swim: Enable the drive when probing |
| ffbf2dc0b | [05a7c4b19727](https://github.com/gregkh/linux/commit/05a7c4b197279cfb3ec3df26146ce085a2438aec) | swim: Don't disable drive after every sector |
| 52987d910 | [52981bb358d1](https://github.com/gregkh/linux/commit/52981bb358d1b5c38040b00f81e2cf973f9148ad) | swim: Perform ISM/IWM mode switching according to specs |
| 2faab5741 | [994a778d9665](https://github.com/gregkh/linux/commit/994a778d966592d0e211deaf6e436fcb21413935) | swim: Configure parameter memory |
| 5bcf69baa | [dbbaaae83cb2](https://github.com/gregkh/linux/commit/dbbaaae83cb277d76e70426c0f0ce289e867ed77) | swim: Don't start motor until medium is present |
| bdbdb448e | [ba087774a149](https://github.com/gregkh/linux/commit/ba087774a1493ade524f8a783461fa8be9c75039) | swim: Recalibrate when drive is probed |
| 69faeb365 | [b9c109504853](https://github.com/gregkh/linux/commit/b9c1095048537cc9563f12d0a24f2f0df129e4d5) | swim: Add track zero recalibration delay |
| 9e9a55ee4 | [2e9bcbecee68](https://github.com/gregkh/linux/commit/2e9bcbecee68431b689d16b23bc5529db686f8d4) | swim: Handle FIFO timeout error |
| 1a3690676 | [01bff87152e6](https://github.com/gregkh/linux/commit/01bff87152e6748fbac9ccd645d3d5f490d75ddc) | swim: Check for CRC errors |
| f9ee5b83c | [385a44e78702](https://github.com/gregkh/linux/commit/385a44e78702762e2fce796cf37b6f465d86a87f) | swim: Simplify return value initialization |
| 2bf15ab79 | [d66bdef0a308](https://github.com/gregkh/linux/commit/d66bdef0a3083fed1a0fc4f0ee1c85b26476b21c) | swim: Check error register during sector read |
| ee161ea2f | [cb7923133ec1](https://github.com/gregkh/linux/commit/cb7923133ec18e67e2d6718e29426a4423af6b73) | swim: Don't use the mark register to read data |
| 113ceeb84 | [a54870a4ae49](https://github.com/gregkh/linux/commit/a54870a4ae4962acf341eb6ca010cae02af1a6ea) | swim: Fix buffer overflow |
| 9d7078730 | [abae04f5bed9](https://github.com/gregkh/linux/commit/abae04f5bed924590e98fe1519566a6e0144e6b5) | swim: Check drive ready bit |
| fbc5c0f27 | [79eafa4ccb74](https://github.com/gregkh/linux/commit/79eafa4ccb74be023fd2cae87d75425d6eb903bb) | swim: Don't search beyond the first data mark |
| 0bccf235d | [1c305d5f1daa](https://github.com/gregkh/linux/commit/1c305d5f1daabd317a60b6a2e2ac6b1aff7e05df) | serial: 8250_mid: wait for LSR tx empty before setting termios |
| 105f519c4 | [ef464f82f3ae](https://github.com/gregkh/linux/commit/ef464f82f3aecad4071af71074b2ceb77ffbb609) | mfd: da9150: Balance IRQ wake on teardown |
| 3803c1e5d | [72233aabc78c](https://github.com/gregkh/linux/commit/72233aabc78cd0415c850641bc2a6e4fea23173f) | NFS: use TCP for MOUNT when xprtsec= selects TLS |
| a0d88734f | [8ca84987c11d](https://github.com/gregkh/linux/commit/8ca84987c11d11e0ba60f202e3199b3b80c87721) | ASoC: adau17x1: return cache sync errors from resume |
| c9a2432e9 | [7142c34ed92f](https://github.com/gregkh/linux/commit/7142c34ed92fddca7038787b8695d22c661dc6ec) | ASoC: ak4642: return cache sync errors from resume |
| ba02208d8 | [0bf2b3411537](https://github.com/gregkh/linux/commit/0bf2b3411537e8e4d9c03702646a9fc87198d4b1) | ASoC: nau8540: return cache sync errors from resume |
| 072e76f3b | [30858325aa90](https://github.com/gregkh/linux/commit/30858325aa90380c6bcdde605214f1ebdbec568c) | ASoC: rt1305: return cache sync errors from resume |
| 6f6f13e15 | [8fc9d353d537](https://github.com/gregkh/linux/commit/8fc9d353d5371a946d9a9952278b96c09070374c) | ASoC: rt5616: return cache sync errors from resume |
| 0220b7257 | [3a9b5bce85a1](https://github.com/gregkh/linux/commit/3a9b5bce85a1baff95463a2bb021efac64bcf83f) | ASoC: rt5659: return cache sync errors from resume |
| c287f8861 | [70fe8997b030](https://github.com/gregkh/linux/commit/70fe8997b03078ff8253d985a161fef310f7c346) | ASoC: rt5660: return cache sync errors from resume |
| dbd3f9ca1 | [9f2933d9a437](https://github.com/gregkh/linux/commit/9f2933d9a437302d5ae32eb9022efef049d8ab22) | ASoC: rt5665: return cache sync errors from resume |
| 7dd78424e | [b36a6f180baa](https://github.com/gregkh/linux/commit/b36a6f180baad35a962677ae181681ca60dda35b) | perf c2c: Fix documented default coalesce fields |
| 25027ac8b | [dce0e0248205](https://github.com/gregkh/linux/commit/dce0e0248205bb3dc5b4c6793cd2ecb453152259) | hfs/hfsplus: serialize B-tree close against folio release |
| 9d5376436 | [f1dd1f0c8d59](https://github.com/gregkh/linux/commit/f1dd1f0c8d595a019be503d40060d25721313b4a) | MIPS: Octeon: size the swiotlb for a modular OHCI platform driver |
| b0b2af5e2 | [6cdbe63badcb](https://github.com/gregkh/linux/commit/6cdbe63badcb524c88f2c8b3cee08f2ffc099a1b) | m68k: apollo: Fix interrupt setup |
| a7382e491 | [128a0edde507](https://github.com/gregkh/linux/commit/128a0edde50780ed9eb93ab5d2e18ca24c1f1c43) | drm/msm/a6xx: Fix secondary rail vote in ARC votes |
| b50db49fa | [6571b6a24cc3](https://github.com/gregkh/linux/commit/6571b6a24cc37c650a1815b1c320e30db5de466f) | wifi: mac80211: Fix a race when expiring a mesh path |
| cd3d22d8f | [28c559d1e25d](https://github.com/gregkh/linux/commit/28c559d1e25de46bb6dd39e6fa1e93ea6abdf1f6) | RDMA/mlx5: Set WQ event handler before firmware RQ insertion |
| a8d436a64 | [a4fa6497002c](https://github.com/gregkh/linux/commit/a4fa6497002c80b55ebe597242a1bba2ff268886) | RDMA/mlx5: Set RQ event handler for raw-packet QP |
| 5921d60c9 | [aee7c43126e3](https://github.com/gregkh/linux/commit/aee7c43126e3184d7eefde6545b3b88628e5591a) | ALSA: via82xx: use helper to activate DXS controls |
| edb93a61b | [f901c9b986b6](https://github.com/gregkh/linux/commit/f901c9b986b6355716822d5c6ad34ae5edd71085) | drm/exynos/fimd: fix register offset type in fimd_trigger() |
| cdb601cf2 | [465bdce79a9f](https://github.com/gregkh/linux/commit/465bdce79a9fe140a4b46b95f6bdfd880d197148) | iio: dac: ad5758: Fix alignment for DMA safety |
| fbf42e22f | [ebc026be1b71](https://github.com/gregkh/linux/commit/ebc026be1b719e47bd7f2f1e72fabc875b590f87) | iio: dac: ad5758: Reject out-of-range raw values |
| bf08d2d72 | [a3b3580713f3](https://github.com/gregkh/linux/commit/a3b3580713f3ac5a32dc2874ee546828977a1d68) | iio: dac: ad5758: Fix the offset calculation |
| 67de666ab | [a718fd03e1e0](https://github.com/gregkh/linux/commit/a718fd03e1e00211cf4662f5ab82d33f4c18e2a7) | ALSA: caiaq: Serialize access to the EP1 command buffer |
| 2145c927f | [c0508fc68951](https://github.com/gregkh/linux/commit/c0508fc6895137f9e2dd43c1a09cc834254cc149) | ALSA: caiaq: Fix the Kore controller key map |
| 432a76de1 | [c76b93df9ae6](https://github.com/gregkh/linux/commit/c76b93df9ae61d8ddebf6aa3bc218252f85e80c6) | swim: Fix FDEJECT ioctl for exclusive open |
| acb6ceced | [ce054fbe9a4b](https://github.com/gregkh/linux/commit/ce054fbe9a4bf4ffefef0f8e2504ea54da058ed2) | swim3: Fix FDEJECT ioctl for exclusive open |
| 3345f4d72 | [4d8168a3b7c9](https://github.com/gregkh/linux/commit/4d8168a3b7c93385c11dc836df569d337089b218) | RDMA/bnxt_re: Initialize wqe.flags in bnxt_re_post_srq_recv() |
| eff27f375 | [8921f6da06fd](https://github.com/gregkh/linux/commit/8921f6da06fd869b6f1aa8d02e40a4e2e2a45fe4) | media: venus: Drop session events without an instance |
| 69509ff4e | [90e9b6357bec](https://github.com/gregkh/linux/commit/90e9b6357bec75f627cde1a85b5887215c80aad8) | IB/mad: fix UAF and double-free in RMPP receive reassembly |
| 39a8cab03 | [4c943ddfc243](https://github.com/gregkh/linux/commit/4c943ddfc24340f1b899762b1ff35c38306b7a35) | clk: ti: adpll: unregister OF clock provider on remove |
| 5ce884a6c | [b6685c30d15c](https://github.com/gregkh/linux/commit/b6685c30d15cd7f28c40b2daaeacc00f21b2f12a) | clk: si5351: fail prepare when PLL reset times out |
| 814069193 | [2dc2126e6902](https://github.com/gregkh/linux/commit/2dc2126e690203d6adbddc7675927a242d810e43) | RDMA/mad: Reject receive completions shorter than GRH |
| c66a448a5 | [33db1d9683b8](https://github.com/gregkh/linux/commit/33db1d9683b8fb00bc233d0bea093e694ed9afc5) | RDMA/mlx4: Do not allow the user to write to the clock page |
| d84ec6f35 | [420bed9131db](https://github.com/gregkh/linux/commit/420bed9131dbbe37abe9d6b32af51219875811e0) | vfio/platform: prevent read-only region mappings from becoming |
| 9c04e7d7c | [348f54c435bf](https://github.com/gregkh/linux/commit/348f54c435bf3177baa78201952810b255d44b30) | selftests/timers: clocksource-switch: Fix unchecked open()/read() |
| 510c7e860 | [a1c9d476c231](https://github.com/gregkh/linux/commit/a1c9d476c2316685f85fffb6450ad88d01836357) | RDMA/hfi1: shut down the trap timer before unregistering |
| 12b7a3cf3 | [e95d076bc1fc](https://github.com/gregkh/linux/commit/e95d076bc1fca7cc36fc8f2f0e9687f79fd314bd) | RDMA/hfi1: quiesce SDMA asynchronous cleanup on exit |
| 9ccd5a477 | [09bd92ba15bd](https://github.com/gregkh/linux/commit/09bd92ba15bd00d937deea38a10a439458393043) | kconfig: tests: Provide defconfig outfile for savedefconfig |
| f20b28ce4 | [7566fec606d2](https://github.com/gregkh/linux/commit/7566fec606d233f803e61f5ce37c54fbcdb00010) | f2fs: reject device aliasing without a multi-device configuration *(reverted 46ea33097)* |
| d0f6c005f | [76e67df8bc1c](https://github.com/gregkh/linux/commit/76e67df8bc1cb72157368c3669119e64cdb0a6a6) | ARM: mvebu: fix Cortex-A9 errata selection for Armada 38x |
| e2c8fcfe1 | [b7c885194b81](https://github.com/gregkh/linux/commit/b7c885194b81a0376d1fdb457eac40d21d6fb65f) | staging: sm750fb: free cmap on framebuffer release |
| 99e66155f | [706081c6b932](https://github.com/gregkh/linux/commit/706081c6b9327dd611dd72b20130a77f0f059b6e) | OPP: Fix the return value in dev_pm_opp_get_of_node() kernel-doc |
| e40cc69d4 | [789f52f83305](https://github.com/gregkh/linux/commit/789f52f83305032ecfaaf7efae9a8ba75815c01b) | serial: 8250_mid: Add missing module namespace import for SERIAL_8250 |
| 04111acf0 | [0f3b12bab74e](https://github.com/gregkh/linux/commit/0f3b12bab74e13a2b8686a49c5b83099da61e032) | misc: enclosure: fix UAF on device_register() failure |
| fd8007576 | [ccbd95b3efbc](https://github.com/gregkh/linux/commit/ccbd95b3efbc0580b6abde2a905823417ca56022) | crypto: atmel - handle authenc requests without plaintext |
| dc24524d3 | [a0590c556cdb](https://github.com/gregkh/linux/commit/a0590c556cdbf88373d38494a23f1503d39b0ab2) | hwrng: intel - return -ENOMEM when kmalloc_obj() fails |
| fb8b8afc4 | [32f04694fa87](https://github.com/gregkh/linux/commit/32f04694fa87b8ac9fa58f9ceb2dc6cbc476e2a1) | rtc: ftrtc010: fix integer overflow in time calculation |
| a00e829ce | [8f30b035a667](https://github.com/gregkh/linux/commit/8f30b035a6676e292ee8e54334711d9905dd0495) | clocksource/drivers/dbx500-prcmu: Check timer register mapping |
| 14ac77300 | [b8253bcf92d6](https://github.com/gregkh/linux/commit/b8253bcf92d6365b20eea6465f5a93c9fc4aa029) | isofs: return long Joliet names whole |
| b528bf57e | [d532e2f5c288](https://github.com/gregkh/linux/commit/d532e2f5c288556075dc429941861391118787a0) | ASoC: dwc: Use OF match data again for StarFive JH7110 |
| 71172ae68 | [4eaed7ea6ab3](https://github.com/gregkh/linux/commit/4eaed7ea6ab36e1160d660b05551702c36dfed6c) | soc/tegra: flowctrl: Release OF node reference on error |
| 0c928efe3 | [76b21c25a5f7](https://github.com/gregkh/linux/commit/76b21c25a5f7701ded1386952bb37a29d3ab69c8) | coresight: etm4x: prohibit modifying cntr_val while session is |
| 7f17c0c03 | [88eaf963853d](https://github.com/gregkh/linux/commit/88eaf963853d557957a9dcbff6b33d1626c91cb7) | coresight: etm3x: Prohibit modifying cntr_val while session is |
| 02bc82e34 | [a349876633f7](https://github.com/gregkh/linux/commit/a349876633f7a583429367daf16f9a4282118255) | scsi: scsi_debug: Refuse a negative physblk_exp |
| ca78e0efc | [63cb3900be26](https://github.com/gregkh/linux/commit/63cb3900be261fccc05cadcf3402058418a5fada) | scsi: scsi_debug: Enforce physical block alignment of zoned writes |
| 0b1f34448 | [a6c339feb830](https://github.com/gregkh/linux/commit/a6c339feb830daa097ccc4c50c339c1733c12d42) | scsi: scsi_debug: Validate the access parameters of WRITE ATOMIC (16) |
| a379d4b7a | [8d1cc285194d](https://github.com/gregkh/linux/commit/8d1cc285194dbcba88c136e1ff7c25cb10e38a5b) | scsi: st: Restore changed drive settings after reset also for MTLOAD |
| db51cef47 | [54ee0ee9bdeb](https://github.com/gregkh/linux/commit/54ee0ee9bdeb7e9d3b70cc5c2bdf7e58c4423e8d) | scsi: st: Record the tape position after a successful MTLOAD |
| 0d3a4f601 | [77a0e6ae5dec](https://github.com/gregkh/linux/commit/77a0e6ae5dec54fb6049e3ab88288bc40c81f9fd) | phy: qcom: qmp-pcie: Select MFD_SYSCON for the multi-PHY driver |
| b25025126 | [900bf42e0ff8](https://github.com/gregkh/linux/commit/900bf42e0ff8009f66ffd4a679c56264957019dd) | md: take reconfig_mutex when enabling PPL on an inactive array |
| d767ed161 | [af560e357a81](https://github.com/gregkh/linux/commit/af560e357a81964544be40c549e241b032ef7565) | md/raid5: drain released_stripes before destroying the cache |
| 0301a8a36 | [73b0df929494](https://github.com/gregkh/linux/commit/73b0df929494522acf9ccc8dafea4f721166965b) | md/raid5: protect big_stripe_tree lookup with RCU |
| f110d81ec | [95990cda8e42](https://github.com/gregkh/linux/commit/95990cda8e42dda4bd3f1475d578323981bd8579) | power: supply: ab8500_btemp: Fix event temperature reporting |
| 23e1b0978 | [1098c619ce75](https://github.com/gregkh/linux/commit/1098c619ce7595a77a8c2e366a703e9fc5f29bf7) | power: supply: ab8500_charger: Handle detection errors |
| 4a3a8d3b5 | [edafb2e4642b](https://github.com/gregkh/linux/commit/edafb2e4642b72b0f86ce5990d5c29c116bb642b) | power: supply: ab8500_fg: Avoid reserved AB8505 CCConf bit |
| 469c12f5c | [9416a641cfe5](https://github.com/gregkh/linux/commit/9416a641cfe5b75dd9178c15960ee741c1091b45) | arm64: dts: rockchip: disable unused i2s0 on rk3399-firefly |
| 2074d16e7 | [e5b33fa47792](https://github.com/gregkh/linux/commit/e5b33fa47792375ca7fc49ccadee87d8e4b72929) | cpufreq: sparc-us2e: fix frequency table index copy-paste error |
| ea343b4ca | [fdbe4cae71c8](https://github.com/gregkh/linux/commit/fdbe4cae71c8196cd7681ad47254b5b0560d3c1e) | cpufreq: sti: avoid NULL dereference in dev_err() |
| 416aaa901 | [9b6cb072f924](https://github.com/gregkh/linux/commit/9b6cb072f9249e2cdb7c32be2b8069774c7e01e6) | wifi: b43: don't pass unterminated string to sscanf() |
| 089363aba | [f94595252b31](https://github.com/gregkh/linux/commit/f94595252b318a9ae3c01d78b3bcd33b01b1c082) | wifi: b43legacy: debugfs: NUL terminate string in debugfs |
| 6de0c72f7 | [ece30e1daf6a](https://github.com/gregkh/linux/commit/ece30e1daf6a9c95d6f9d0518534a0b9c8c7fd42) | wifi: carl9170: NUL terminate string in debugfs |
| aca92df36 | [9ba13ef0e3ad](https://github.com/gregkh/linux/commit/9ba13ef0e3ad033d3ddbaeb740b12d135a88363d) | NFS: filelayout: calculate dense stripe width in 64 bits |
| 9cce057d3 | [74c2e2eeb7e5](https://github.com/gregkh/linux/commit/74c2e2eeb7e51cdeb5e3eceaf324cfcf8dcd0d32) | floppy: flush pending work before releasing resources on init failure |
| 6c66d426c | [11101a8e3e42](https://github.com/gregkh/linux/commit/11101a8e3e42273a5910a149f6324040b88f4747) | dmaengine: ste_dma40: Fix physical cyclic capability |
| edc56ae92 | [12787e3f2f93](https://github.com/gregkh/linux/commit/12787e3f2f93f3af59769b08ee4fcb044531120b) | dmaengine: ste_dma40: Check runtime PM in IRQ |
| 36e9af9ed | [b96967644c52](https://github.com/gregkh/linux/commit/b96967644c524d34b2fdd2e58c31e7b36e3469e6) | dmaengine: ste_dma40: Return IRQ_NONE when no interrupt is pending |
| 669e72e3e | [7d4dc355c574](https://github.com/gregkh/linux/commit/7d4dc355c574d414d2402ac481a2fc4ee51e2771) | dmaengine: ste_dma40: Fix LCLA allocation order |
| 840daccc0 | [750dfcdb7a40](https://github.com/gregkh/linux/commit/750dfcdb7a406bdd52d604099a631bbe96ddda91) | dmaengine: ste_dma40: Fix probe LCLA free |
| 624032aaf | [c96e9f056095](https://github.com/gregkh/linux/commit/c96e9f056095825b5f8d4a11f4107fc174892f92) | dmaengine: ste_dma40: Validate disabled channel indexes |
| 468d84b7b | [9f1064ebe17c](https://github.com/gregkh/linux/commit/9f1064ebe17cf3ab65ac6eb166398e02678aea33) | dmaengine: ste_dma40: Validate DMA specifier length |
| 2b53a4e33 | [57938e0c2a24](https://github.com/gregkh/linux/commit/57938e0c2a24f9f792fe9f611391ef6b58d1aa21) | dmaengine: ste_dma40: Fix logical channel bounds check |
| 399201caf | [e66a9dbe04c7](https://github.com/gregkh/linux/commit/e66a9dbe04c71249cfb2a544c9c25d1b3b761fba) | dmaengine: ste_dma40: Fix event group bounds |
| 4a547a45e | [b36f8fce7314](https://github.com/gregkh/linux/commit/b36f8fce7314fed53563c60e683ff86deb8a51ae) | dmaengine: ste_dma40: Fix V4B event group mapping |
| e00a69fb1 | [884e01160bc7](https://github.com/gregkh/linux/commit/884e01160bc727509b4fdf04e763a86b936df464) | dmaengine: ste_dma40: Validate fixed physical channel indexes |
| c35a3e884 | [9b65dcd94222](https://github.com/gregkh/linux/commit/9b65dcd94222c37febf98127b1ac5452c94a16d0) | sh: defconfig: Enable the current M66592 UDC symbol |
| 3d3bf967f | [f3ce7a3ca82b](https://github.com/gregkh/linux/commit/f3ce7a3ca82bd9cda9ef61250aeff65fe6b44809) | spi: spi-sun4i: sun4i_spi_transfer_one(): fix transfers for |
| 14ab544d1 | [ee109e2bbea0](https://github.com/gregkh/linux/commit/ee109e2bbea0986f6ad34bfbcba90fce36f17538) | spi: spi-sun4i: sun4i_spi_fill_fifo(): always apply A10 FIFO fill |
| f161b43fd | [4fdfe2312cbe](https://github.com/gregkh/linux/commit/4fdfe2312cbed99b1438dcf20b348e72393f9633) | NFS: return DENIED in decode_lock_denied if we cannot decode owner |
| 999a6fc59 | [814f5a53b472](https://github.com/gregkh/linux/commit/814f5a53b4724798795b15690ff3d1c1d9ac1eb6) | nilfs2: fix link count underflow when removing corrupted directory |
| c183b938c | [d41ebc7f9e2c](https://github.com/gregkh/linux/commit/d41ebc7f9e2cc80cb57139c05e71415a79582ab0) | checkpatch: skip CamelCase cache for --no-tree without root |
| 17556c649 | [b82ed0e3a1da](https://github.com/gregkh/linux/commit/b82ed0e3a1dafe41577b095318a3ea6c0eec6f46) | init/main: fix off-by-one in argv_init cleanup |
| 1f32cd0c7 | [bd40b997f045](https://github.com/gregkh/linux/commit/bd40b997f04542869afeabe94f2cf1a016fc9bfa) | ocfs2: reject inconsistent xattr bucket during defrag |
| 23a5433c3 | [c8dd1aa0274d](https://github.com/gregkh/linux/commit/c8dd1aa0274d8ad3df82ec1b064065f410ce99ed) | gen_init_cpio: stop parsing on lines with a missing argument list |
| 06effa9e1 | [e873c665e503](https://github.com/gregkh/linux/commit/e873c665e503ebfb6dafaf9346c3956695686226) | pinctrl: sprd: free maps on DT map failure |
| d3b48b7d5 | [e9eb1854d161](https://github.com/gregkh/linux/commit/e9eb1854d16136006c6fe94c927b54b2b264b429) | ASoC: rockchip: rockchip_i2s: Handle runtime PM resume failures in |
| 1dd5a2d95 | [72a61a7fef95](https://github.com/gregkh/linux/commit/72a61a7fef954152abd9df9def4f94816eb344ca) | checkkconfigsymbols.py: Parse Git status output line by line |
| bb5364436 | [5fcdb40a4776](https://github.com/gregkh/linux/commit/5fcdb40a4776cc6f8d3179aa9cf9663fc18c7861) | ASoC: mediatek: common: Handle constraint return value in FE startup |
| a55ac8642 | [22185ffd7b31](https://github.com/gregkh/linux/commit/22185ffd7b31885d03fdeb20055a8707779a70f9) | ALSA: usb-audio: Check mixer matrix size for UAC2/3 at parsing |
| db5107d55 | [c01fb2ed90c0](https://github.com/gregkh/linux/commit/c01fb2ed90c0770560ea9cc1644f205956b26a70) | ALSA: usb-audio: Fix invalid UAC2/3 mixer unit matrix evaluation |
| 23d974973 | [ef2ccb1554df](https://github.com/gregkh/linux/commit/ef2ccb1554df254eb4066171ce93e6d5fb1af2e3) | nilfs2: reject non-regular inodes in dsync recovery |
| 39b3c30f4 | [9b4df0baa2aa](https://github.com/gregkh/linux/commit/9b4df0baa2aa03d22310e59846ca628f7afd4115) | xen/blkback: Prevent missed completion when draining I/O |
| 7a585ba7e | [52b1213e2a08](https://github.com/gregkh/linux/commit/52b1213e2a086f2828500ab9c8bac45b213429bb) | ALSA: caiaq: Fix races at MIDI URB and trigger accesses |
| 8d1bae231 | [589fccbe1e9d](https://github.com/gregkh/linux/commit/589fccbe1e9dd8aaf075cc073a7489c0c015ee49) | ALSA: usb: us16x08: Fix racy accesses of mixer elements |
| 1b60cb095 | [d69798357b5d](https://github.com/gregkh/linux/commit/d69798357b5d562bcda1af488cda3ead4d039f8f) | ALSA: line6: Fix potential OOB write in line6_capture_copy() |
| 984c01dcb | [97aab70a03df](https://github.com/gregkh/linux/commit/97aab70a03df478ffefcf890ed4be258c0240bcb) | wifi: ath6kl: don't take RTNL in del_virtual_intf |
| 2713fa574 | [f3d29dc9224b](https://github.com/gregkh/linux/commit/f3d29dc9224b0881d10d34664456adf113bc4777) | wifi: mac80211: clear fragment cache entry 'is_protected' |
| fe946c351 | [8ea4f50c3426](https://github.com/gregkh/linux/commit/8ea4f50c3426aaaf3f4c118ee2c2876326ca5db5) | wifi: mac80211: kill wake_txqs_tasklet on unregistration |
| 3149e75e6 | [07c57022afb3](https://github.com/gregkh/linux/commit/07c57022afb3afc0d7c20efef45a4d3c7389b1c0) | rtc: abx80x: fix error check after i2c_smbus_read in read_alarm() |
| 3bc531fff | [52f26261e27d](https://github.com/gregkh/linux/commit/52f26261e27dbdb7c6dea75d8f1a92ea805b2c58) | kconfig: fix infinite loop in conf_choice() when no choice value is |
| 97466b66e | [42c31fec1ca7](https://github.com/gregkh/linux/commit/42c31fec1ca76b8b5f7759def122d418dff2cd4b) | dmaengine: ste_dma40: Preserve the LCPA I/O address space |
| ed6bb4158 | [645ae2edd559](https://github.com/gregkh/linux/commit/645ae2edd5597501b4af3837a644877fbe194227) | mailbox: ti-msgmgr: Read exact number of trailing message bytes |
| 2b0bce70b | [691c33289b4d](https://github.com/gregkh/linux/commit/691c33289b4d7a50b6fe1e03918bfbc21d4641c5) | ACPI: PCI: pci_link: clear driver_data before free |
| 3e8bf2927 | [dd906477cc2c](https://github.com/gregkh/linux/commit/dd906477cc2c33c82ec17e6301bd4be4ea588565) | btrfs: qgroup: do not treat "ret > 0" as error when deleting a qgroup |
| 3a27899cd | [c1e321bd5ce6](https://github.com/gregkh/linux/commit/c1e321bd5ce6ae3702db65837cfe0c792634d603) | ASoC: codecs: rt5659: propagate GPIO errors |
| e71efc420 | [1fe88b1741ff](https://github.com/gregkh/linux/commit/1fe88b1741ff655bb59e4fd78178fe2c557b9185) | platform/olpc: Reserve space for a string terminator |
| 135417fb9 | [b71e0bb7ad40](https://github.com/gregkh/linux/commit/b71e0bb7ad40c005b167e9b48be3af5a3fa51974) | fbdev: gxt4500: Release WC setup on probe failure |
| 2b4af276b | [8c3529f0a8fa](https://github.com/gregkh/linux/commit/8c3529f0a8faaac7d73333486f69da1617ecc579) | ALSA: rawmidi: Drain input work before freeing the runtime |
| 8cb203616 | [d538cc3ec0bc](https://github.com/gregkh/linux/commit/d538cc3ec0bc4cb7b40981b3213a6c6671959ed5) | calipso: hash the cache key, not the option start, in |
| 2d7299be4 | [8496a1d234e8](https://github.com/gregkh/linux/commit/8496a1d234e8cf9cb15c4282cb3a11c6550bd242) | clocksource/drivers/timer-mediatek: Fix random crash at boot |
| d6c98eb15 | [c49f54fd2abf](https://github.com/gregkh/linux/commit/c49f54fd2abff08964677db8fdc1674c713ab42c) | wifi: mac80211: fix encryption tailroom |
| 68b3c39b3 | [8edbf6c23363](https://github.com/gregkh/linux/commit/8edbf6c23363563e508a61f3f26f4e4b6eec9dd5) | tcp_bic: fix divide by zero on max_increment == 0 |
| ec53e8e38 | [f09eb97322b1](https://github.com/gregkh/linux/commit/f09eb97322b16a6f709a47599c95b62f786905f9) | tcp_hybla: fix divide by zero on rtt0 == 0 |
| ab3c42854 | [3b2de448ec03](https://github.com/gregkh/linux/commit/3b2de448ec0332c1cb8c38b4c5ff0c8e860befbc) | serial: max310x: don't clobber the TX break bit in set_termios |
| 19a69c55c | [05b5019b01fb](https://github.com/gregkh/linux/commit/05b5019b01fb9443b09ae4ed34af1135a80a84c8) | net: alacritech: fix dma_free_coherent() in error path |
| 9a9075e08 | [fe26c195c265](https://github.com/gregkh/linux/commit/fe26c195c265c033e474d015061a0183c7a02193) | char: scx200_gpio: check cdev_add() return value |
| da45a1ff8 | [41d6c0fcd4d7](https://github.com/gregkh/linux/commit/41d6c0fcd4d75bf78c304c6660d60fcf757885ce) | bus: arm-cci: Drop CPU node reference in cci_ace_init_ports() |
| f3ee98312 | [810ccc792193](https://github.com/gregkh/linux/commit/810ccc792193909ba9bbb4246e0eb0de14dad724) | bus: arm-cci: Drop cci-control-port node reference in |
| f7676af50 | [7cb2d65286b8](https://github.com/gregkh/linux/commit/7cb2d65286b817d8d7e26f454a9c374d65e87072) | clk: qcom: mmcc-msm8996: Fix FD AHB clock register offset |
| 4e8ef5482 | [342db3b6cf7b](https://github.com/gregkh/linux/commit/342db3b6cf7bad2a53ccd5e2d844faf260953d9d) | clk: qcom: mmcc-msm8960: Configure PLL15 only on APQ8064 |
| fb9b482d0 | [8c0f93e10fa9](https://github.com/gregkh/linux/commit/8c0f93e10fa9e34009817bd37bb75c1b5a691fa2) | clk: qcom: rcg2: Propagate force-enable status errors |
| 8195c3977 | [d4e8c6b9aef4](https://github.com/gregkh/linux/commit/d4e8c6b9aef42d06cf5755543ad10097b2217990) | clk: qcom: rcg2: Clear force enable after rate failure |
| 128b064ff | [2ba01cf7b259](https://github.com/gregkh/linux/commit/2ba01cf7b2598571486425a0605f1434909b532d) | s390/uprobes: Fix off-by-one bug in emulated PER handling |
| e85bc089c | [d83b5cf355ca](https://github.com/gregkh/linux/commit/d83b5cf355ca762ef19aa3a424af44e3e275ff52) | s390/percpu: Use percpu code section for this_cpu_xchg() |
| cd15e8be0 | [45b0097302d8](https://github.com/gregkh/linux/commit/45b0097302d87a42189abe0b33d69fe18f6c7cb0) | s390/percpu: Use percpu code section for this_cpu_cmpxchg() |
| 2c0c36087 | [50aaca643038](https://github.com/gregkh/linux/commit/50aaca643038774b6779c911c4f96bc7e0d607e9) | ASoC: atmel: atmel-pcm-pdc: Fix atmel_pcm_close() being skipped on |
| dbc7361f0 | [e3bb57581104](https://github.com/gregkh/linux/commit/e3bb575811042ca30ac9b7b4dacc74aab8efa512) | ASoC: intel: atom: Fix .shutdown() being skipped on rollback |
| f34e1c13a | [2e2da92de9bf](https://github.com/gregkh/linux/commit/2e2da92de9bffd2cdbb9a2558fe60de7f1bb09e3) | ASoC: atmel-i2s: fix MCK generator error handling |
| 77a1a6fb0 | [b431a055fb76](https://github.com/gregkh/linux/commit/b431a055fb7688c0d3725fa3c55aeef852991178) | ASoC: atmel-i2s: use optional API for gclk |
| caa9445dd | [3b8386ffc0c3](https://github.com/gregkh/linux/commit/3b8386ffc0c33b6b5a6a8e64e1487c1adec57dc9) | sh: sh7785lcr: Register the PCA9564 controller as I2C bus 0 |
| b153667aa | [138a84817df0](https://github.com/gregkh/linux/commit/138a84817df01eda67bb23032ab49c23fe2ffc16) | lib: validate in-memory LZ4 chunk length |
| 52b56e9a3 | [169bc4d16a8e](https://github.com/gregkh/linux/commit/169bc4d16a8efa7852b101fdaa4c028505cd6750) | ocfs2: fix possible deadlock between nfs_sync_rwlock and fs_reclaim |
| e72d1c2c7 | [b10ef5d2c208](https://github.com/gregkh/linux/commit/b10ef5d2c2083ea4c40e963c10a73a154793c5d4) | ocfs2: validate chunk and block counts of the local quota file |
| 7074ab081 | [f421be924fec](https://github.com/gregkh/linux/commit/f421be924fec67f74bb0b6988ea8f0a3480df2a7) | ALSA: jack: Fix kctl free at error in snd_jack_kctl_new() |
| 86d4f5065 | [9ec633573c1d](https://github.com/gregkh/linux/commit/9ec633573c1d162bfc82cae52d14c220c875612f) | ALSA: line6: Use kzalloc() for PCM buffer allocation |
| 8cb345cef | [a68a688ce220](https://github.com/gregkh/linux/commit/a68a688ce220f1b359bec53fa38d1504314dc70f) | ALSA: usb-audio: Use fixed control index for us16x08 mixer elements |
| 14742f95a | [602da762f7a7](https://github.com/gregkh/linux/commit/602da762f7a7c494a95cb204ac005965b214e556) | tools/thermal/tmon: Fix string truncation warning in optarg copy |
| 587e1f1b8 | [82bb005cd9cf](https://github.com/gregkh/linux/commit/82bb005cd9cf5a9df4cfe4a52db90346ac5fd17a) | thermal: ti-soc-thermal: Fix the return value in |
| 172ebe2d7 | [3e3fe49e8678](https://github.com/gregkh/linux/commit/3e3fe49e8678c1a3d535ed02f32a9a6e80674263) | ipvs: fix buffer overflow when sending sync messages |
| a22cb055d | [4733f2966433](https://github.com/gregkh/linux/commit/4733f2966433b7f926f70c9dc461c33cd5c10835) | dma-debug: Skip cacheline tracking for MMIO mappings |
| 036f0d60d | [8db79ea07a67](https://github.com/gregkh/linux/commit/8db79ea07a67b126c773da6efdc00066000daeb8) | serial: pmac_zilog: report received breaks |
| 577d337d1 | [5bd6d05197af](https://github.com/gregkh/linux/commit/5bd6d05197affaf5a2d7fae0e06e7373fd839b7c) | ASoC: codecs: wm8990: Fix definition of right input PGA controls |
| ef2d796b9 | [75e0b607e345](https://github.com/gregkh/linux/commit/75e0b607e3456c9eb15dfb783984f814a89cbcaf) | ASoC: codecs: wm8990: Fix definition of LOMIX AINLMUX Bypass Volume |
| cd02b7d70 | [2dfecdc25d49](https://github.com/gregkh/linux/commit/2dfecdc25d4937a36675c0c36ee0addc99e1e7f9) | ASoC: codecs: wm8991: Fix definition of right input PGA controls |
| dc7a7d664 | [fee722db39c2](https://github.com/gregkh/linux/commit/fee722db39c2a1f18c944f747271fd1e131910a6) | ASoC: codecs: wm8991: Fix definition of LOMIX AINLMUX Bypass Volume |
| 56589faad | [c1af9e2272f0](https://github.com/gregkh/linux/commit/c1af9e2272f025ff75be76e03413074d5e7801c9) | ASoC: codecs: wm8983: Fix definition of ADC 128x Oversampling control |
| 042803a8d | [a747ec6e12cf](https://github.com/gregkh/linux/commit/a747ec6e12cf7a71e42567a479af18b930890d9d) | ASoC: codecs: wm8985: Fix definition of ADC 128x Oversampling control |
| bf1fd1fee | [291d81d628f3](https://github.com/gregkh/linux/commit/291d81d628f3453026b029507a26b856056e4fdc) | ASoC: codecs: wm8994: Fix definition of WM8958 noise gate hold time |
| 2c54ed7a2 | [71911bf5bb3f](https://github.com/gregkh/linux/commit/71911bf5bb3fe97da2124d17fc1dd3dbb9379e03) | ASoC: codecs: wm8955: Fix definition of Treble Cutoff control |
| 0c50760e5 | [22bfcedd3feb](https://github.com/gregkh/linux/commit/22bfcedd3febd6acc63ecf8bfd9638210e4b9a5e) | ASoC: codecs: wm_hubs: Fix definition of MIXINR to MIXOUTR volume |
| d56365b01 | [121963197200](https://github.com/gregkh/linux/commit/121963197200ca89050f05a704f53c281702ec16) | ASoC: codecs: wm8737: Fix definition of zero cross switches |
| 3953019f0 | [96d30816a9a4](https://github.com/gregkh/linux/commit/96d30816a9a4fa6b3cc470f82d0f53e8a6425ab9) | ASoC: codecs: wm5100: Fix definition of EQ3 Band 1 Volume control |
| 71137ad00 | [8c299077c787](https://github.com/gregkh/linux/commit/8c299077c787c151c5c88928467d8e8d85cebdb7) | ASoC: codecs: wm8750: Fix definition of ALC Capture NG Type control |
| 6f579112d | [22d50113078d](https://github.com/gregkh/linux/commit/22d50113078dfbeff0d005d64fd9cc680249831c) | ASoC: codecs: wm8510: Fix definition of ADC Inversion Switch control |
| 4e978ce8b | [7dd4cffdf4c2](https://github.com/gregkh/linux/commit/7dd4cffdf4c2a496ccf783303a03d687a2127baf) | rpmsg: virtio: fix error handling in TX buffer wait |
| a6f795359 | [9f878a6c2207](https://github.com/gregkh/linux/commit/9f878a6c2207f0c12f34a715a6a05cfc95f47460) | ARM: 9492/1: alignment: fix LSR #32 and ASR #32 offset decoding |
| 304ce317a | [74f793658397](https://github.com/gregkh/linux/commit/74f79365839720bdb0c6bb4fe85c5b2a929ff5d1) | ARM: 9519/1: dma-mapping: Fix wrong free function in |
| e2b9cc82e | [6aaa3f42e341](https://github.com/gregkh/linux/commit/6aaa3f42e3410ea8e26c857477260159f724cb1d) | PCI: Fix out-of-bounds MMIO read in nvme_disable_and_flr() |
| 8dd136155 | [115e6a21c88a](https://github.com/gregkh/linux/commit/115e6a21c88a5f708b2b025f7567ab78a782a74f) | Bluetooth: L2CAP: hold l2cap_conn::lock in l2cap_connect_cfm() *(reverted 56b19a9a5)* |
| 1c9fefc2b | [5548fb51aa3c](https://github.com/gregkh/linux/commit/5548fb51aa3cc24545029a286882d261a8e77d8a) | Bluetooth: MGMT: Fix pending state of instances added without HCI *(reverted 79757d4d7)* |
| 9982d4dea | [8c27d7d06e21](https://github.com/gregkh/linux/commit/8c27d7d06e21ba9455ddae4e14f364c57f095cba) | Bluetooth: 6LoWPAN: Use RCU-safe device list removal |
| 1a7c248ac | [ebba800d140b](https://github.com/gregkh/linux/commit/ebba800d140b580540ad55f670d943e4a7edaffd) | Bluetooth: 6lowpan: Drain RCU readers on registration failure |
| fd4c08257 | [16fb7aa6955a](https://github.com/gregkh/linux/commit/16fb7aa6955a0af9f67ca42a61d9be58dfc9382a) | net/mlx5e: use skb_share_check() in the loopback selftest hook |
| df413b024 | [4d7f9c3fdce7](https://github.com/gregkh/linux/commit/4d7f9c3fdce773f6c69d17c1d4a05bd5e17f4b99) | scsi: libsas: Fix out-of-bounds memcpy() in sas_ssp_task_response() |
| ff91b5b5d | [23eab9e87749](https://github.com/gregkh/linux/commit/23eab9e877497397a0e2394ee9174d576816209e) | ata: libahci: re-enable FBS after error handling on a port multiplier |
| 5049af4b3 | [66196a559be5](https://github.com/gregkh/linux/commit/66196a559be5963b1ced18418c876caf9bfb76e6) | IB/IPoIB: Cancel normal flush work on device stop |
| d00df540a | [0d604b1e4617](https://github.com/gregkh/linux/commit/0d604b1e4617d18dbb5573290ba447d7369251d1) | irqchip/gic-v3-its: Clear vpt_page after freeing the pending table |
| a4a64e9a9 | [6a21693b97ee](https://github.com/gregkh/linux/commit/6a21693b97ee5cb0a21d04bfd051a05dde5aa783) | irqchip/gic-v3: Don't register a redistributor that was never counted |
| 894fa7b05 | [47a9c0338f2e](https://github.com/gregkh/linux/commit/47a9c0338f2e0d4178d77b0d2f529fe1fde84642) | RDMA/rxe: validate inline sge_offset in finish_packet() before |
| d67a54cfe | [c887e53e1c85](https://github.com/gregkh/linux/commit/c887e53e1c852b88bd5442d1bf4717ee3e7aadda) | RDMA/rxe: bound the WQE opcode before indexing rxe_wr_opcode_info[] |
| b5e183c9b | [223ec2a93bec](https://github.com/gregkh/linux/commit/223ec2a93bec6c5ee859094c826fec78516a0bb3) | ASoC: ops: Fix return value in snd_soc_limit_volume() |
| 7ecf37b25 | [fc081cdfc6b3](https://github.com/gregkh/linux/commit/fc081cdfc6b370f6b6853cdeb4313f92561770d1) | ASoC: soc-ac97: Fix error handling in snd_soc_new_ac97_component() |
| 8cb8e9dc9 | [f6f8f34480c7](https://github.com/gregkh/linux/commit/f6f8f34480c78eade6542faea6386c47c9b4c6b3) | f2fs: quota: fix quota flush failure during filesystem freeze *(reverted a93c60379)* |
| cde4003b5 | [d3e0dfc1ba49](https://github.com/gregkh/linux/commit/d3e0dfc1ba49a0ab6aeddbb4bcde4bfc0e171a02) | tracing: Print a signed histogram key as signed |
| 09605b4ec | [9272297df141](https://github.com/gregkh/linux/commit/9272297df14124fe603c81e40b52ff0c5dd88652) | net: usb: lan78xx: reject invalid EEPROM write requests |
| dca3206da | [31b564f70d88](https://github.com/gregkh/linux/commit/31b564f70d8819a1c11d0fd504fe582fc0e0f0cf) | net: use the full socket in sk_mc_loop() |
| cca051649 | [fcceb7da9465](https://github.com/gregkh/linux/commit/fcceb7da94659695d6cba97190e18e87d9cce82c) | sched/cache: Avoid publishing partial LLC utilization *(reverted 7cacd86a1)* |
| 44fa3cbab | [0be03caba6c0](https://github.com/gregkh/linux/commit/0be03caba6c002385e74d60be934b961aa5e88dc) | HID: logitech-hidpp: cancel reset_hi_res_work on probe failure |
| e8d9c591f | [2f985de0afbe](https://github.com/gregkh/linux/commit/2f985de0afbe9366af9d322ea20589712c1dc8fe) | HID: wacom: fix wacom_intuos_irq NULL pen_input deref |
| 8f447a36c | [ceb24c7052cc](https://github.com/gregkh/linux/commit/ceb24c7052cc4649e3b52a51a7cca7dfe4896cec) | ima: reject a kexec buffer whose declared size exceeds the buffer |
| 86def4753 | [d030561d53cb](https://github.com/gregkh/linux/commit/d030561d53cb272bb55ba2dd11aaa609e8240b7e) | ALSA: 6fire: take stream_mutex in the Digital Thru control |
| f79ded07b | [ebef9212cb46](https://github.com/gregkh/linux/commit/ebef9212cb469706e28002a20f9d48307d1fd867) | ASoC: codecs: da732x: Fix definition of ADC2 EQ Overall Volume |
| 368822b22 | [ea53ab9003d8](https://github.com/gregkh/linux/commit/ea53ab9003d8655cf7e94428de3006e86fbd06a0) | ASoC: codecs: sta32x: Fix definition of Ch2 and Ch3 Volume Bypass |
| c7ada25fd | [7308ce7c8459](https://github.com/gregkh/linux/commit/7308ce7c8459e994a36a22607e974e3e132a9275) | ASoC: codecs: sta350: Fix definition of Ch2 and Ch3 Volume Bypass |
| 27d409194 | [00accbd9d502](https://github.com/gregkh/linux/commit/00accbd9d5021b942a16078bd5717d7865f6971c) | calipso: update payload_len when removing the CALIPSO option |
| 3fa0a6e87 | [d347ab5cf809](https://github.com/gregkh/linux/commit/d347ab5cf809365e7b3749dc91d77e89e4b7ec3f) | ptp: qoriq: fix support for PTP_EXTTS_REQUEST2 ioctl |
| 019f7f368 | [718f364a20ec](https://github.com/gregkh/linux/commit/718f364a20ecee4f25986789c25550cf4da73b4c) | gre: keep the UDP tunnel GSO type when completing GRO |
| 7a5764451 | [458575e1f2dd](https://github.com/gregkh/linux/commit/458575e1f2ddea944d679fe778c92e370a9b61a4) | bpf: Don't echo user-supplied map info fields back to userspace *(reverted 1a3dbf65a)* |
| 6c048569b | [ba8c3d5fc27a](https://github.com/gregkh/linux/commit/ba8c3d5fc27ac3f86962641dd3b6600906234bab) | ALSA: jack: Protect the index scan against control removal |
| ff28dbdf0 | [af873495cbcb](https://github.com/gregkh/linux/commit/af873495cbcb066ab029f7f63b94410d4db47628) | bpf: Fix verifier WARN on narrow read of bpf_tcp_sock u64 fields |
| 176d0be56 | [e8b084646b94](https://github.com/gregkh/linux/commit/e8b084646b946cc6f7976365588035947a296184) | bpf: Validate the SRH which End.DT6 uncovers in End.BPF |
| 95c25ec1b | [434324c611a9](https://github.com/gregkh/linux/commit/434324c611a98bc76dc850d45d67756dae5622cf) | bpf: Pull the inner header for End.DT6 in End.BPF |
| 88ed92501 | [427e751a231a](https://github.com/gregkh/linux/commit/427e751a231aa781441d51c42e716905ee348099) | bpf: Update the SRH state if End.B6 fails late |
| e201fc045 | [22f100bd0134](https://github.com/gregkh/linux/commit/22f100bd013458836c3d0eaf8050b854d7534a66) | bpf: Clear sk_refcnt of a clone before its storage is linked |
| ed565802c | [13ac7c05bc45](https://github.com/gregkh/linux/commit/13ac7c05bc45d3445b580da186548dd3487fae4e) | bpf: Bound the nesting that the BTF show code follows |
| af6307ec4 | [7cc639dc45c5](https://github.com/gregkh/linux/commit/7cc639dc45c5d3b69acb2a2fc834e9eec51e0214) | bpf: Don't take an extension for an iterator program |
| c39998ea1 | [9836164821a4](https://github.com/gregkh/linux/commit/9836164821a46af07428bb2a5e14137bf0c7bd6e) | netfilter: conntrack: fix unlikely UaF in gc worker |
| 0bbe3d600 | [ac364eb4d6d7](https://github.com/gregkh/linux/commit/ac364eb4d6d747b15df17e5fc9e442c318afaaac) | netfilter: nft_compat: restrict raw table targets/matches |
| 00abadaeb | [b83bacf2161d](https://github.com/gregkh/linux/commit/b83bacf2161d0f8583e3f1e9c90402638992ad82) | bpf: Don't take a program with a target program for an iterator |
| 87eebc126 | [fcbfa99aa657](https://github.com/gregkh/linux/commit/fcbfa99aa657627528b75e7dc1023bcb0b84e558) | bpf: Don't let an extension reach further into the context than its |
| e2249fc39 | [1db084f42884](https://github.com/gregkh/linux/commit/1db084f42884c5af881fedf3df4777fe2095b20b) | bpf: Use memmove() to store bytes in an skb |
| 35d8802bb | [e68f245bcb1f](https://github.com/gregkh/linux/commit/e68f245bcb1f863aeb8eab617bd06878c078029a) | usb: gadget: dummy_hcd: fix SuperSpeed ep0 maxpacket |
| acbb53a6b | [d01ee4c84193](https://github.com/gregkh/linux/commit/d01ee4c84193196b6e4be4caf1ff8fdcc441ed96) | RDMA/core: Preserve the selected source GID on failed AH modification |
| 8cf1562ac | [4b8f20dc8d25](https://github.com/gregkh/linux/commit/4b8f20dc8d25f575e8b8bb5abb09ab803a7e1a3f) | RDMA/srp: Avoid reading uninitialized has_port on srp_parse_in() |
| 736544028 | [e06bf60ee5bf](https://github.com/gregkh/linux/commit/e06bf60ee5bffa9eeacff0bf8b03d4572b04f67d) | ASoC: codecs: sta32x: Fix definition of limiter threshold controls |
| e5bdb1f75 | [77623752c156](https://github.com/gregkh/linux/commit/77623752c156763d7a80414afe5b769ba4532bd3) | ASoC: codecs: sta350: Fix definition of limiter threshold controls |
| cf0dd2751 | [9dd8b9a337af](https://github.com/gregkh/linux/commit/9dd8b9a337af844291edcd9139c927d0f7958dbe) | RDMA/usnic: Bound buffer size to sizeof(buf) in flowinfo_read() |
| 880a0b378 | [8cebaa3be829](https://github.com/gregkh/linux/commit/8cebaa3be829c88a59957900f8de98fed09daefe) | locking/atomic: arc, hexagon, openrisc: Define arch_cmpxchg_local() |
| ecfc6e0f8 | [680be9f82d49](https://github.com/gregkh/linux/commit/680be9f82d4977d3410c513d3bfe912d100f64fc) | ALSA: pcm: Protect the unregister notifier traversal |
| d70424b38 | [48d522b65fb0](https://github.com/gregkh/linux/commit/48d522b65fb0ce2bd54f8f5838d77b48afcf1f3e) | netfilter: nf_conntrack: avoid truncating IPv6 nexthdr offset |
| 837d46b4f | [2180d11e06fb](https://github.com/gregkh/linux/commit/2180d11e06fb56fd13643ae59964f144896870be) | nios2: ksyms: Declare __mulsi3 export |
| 73c31aa7b | [f67b3ed1308d](https://github.com/gregkh/linux/commit/f67b3ed1308d7a282e2d6202d61af052ab0da39e) | net/sched: act_api: reject duplicate actions in a batch |
| 9cba357a2 | [0fe31052d948](https://github.com/gregkh/linux/commit/0fe31052d948a3a993bb2f58cd5886f7ec279ea7) | RDMA/mlx5: Fix CQ resize destination index mask |
| 78492fa70 | [0c3f2944e906](https://github.com/gregkh/linux/commit/0c3f2944e9060c31a221f32906267b827659b0c7) | ntfs: wait for the bitmap scan before MFT bitmap extension |
| ccf7f7316 | [b05a67615b98](https://github.com/gregkh/linux/commit/b05a67615b982cfaa903df8a6fb055d18ebafe11) | ntfs: do not give a contiguous cluster allocation a second run |
| b116639e7 | [ff404ef11b97](https://github.com/gregkh/linux/commit/ff404ef11b975baf38c4472c51a6674c239e8021) | ASoC: cs42l56: Remove the ADC Mute Switch control |
| c56a9bb8c | [14c0350142ab](https://github.com/gregkh/linux/commit/14c0350142ab0a10ebeefed03b779df23749e16a) | net: openvswitch: skip IPv4 later fragments on TCP/UDP set actions |
| bda7ce919 | [4d0d8f491307](https://github.com/gregkh/linux/commit/4d0d8f491307f22aea34b22f73351e1cd2ede735) | net: openvswitch: drop IP fragments on SCTP set action |
| e15ceff2f | [87cce46329a8](https://github.com/gregkh/linux/commit/87cce46329a811ea3fe108ac721e0a2400d0a3bb) | net: hix5hd2: serialize timeout recovery with interface teardown |
| d8aca03e0 | [8ff017b891e8](https://github.com/gregkh/linux/commit/8ff017b891e89276c15f06dfd7155981d572af77) | ipv6: account route exceptions to the netns of their dst |
| 0280c3420 | [82e31923c055](https://github.com/gregkh/linux/commit/82e31923c0553fdbfcddcd910ca07952880ca9b9) | tcp_bpf: propagate error code in tcp_bpf_sendmsg() |
| f30100b96 | [5365f1f417b3](https://github.com/gregkh/linux/commit/5365f1f417b36627f825aacf9844ae24b671b525) | ocfs2: reserve xattr value tree metadata only once |
| cf04d689f | [f6bfa6c45828](https://github.com/gregkh/linux/commit/f6bfa6c458288d72948af95391b205f3eb775721) | ocfs2: initialize status waiters before publishing them |
| 6b7acac23 | [758d8928d2c5](https://github.com/gregkh/linux/commit/758d8928d2c5d6703da827577cef86d643155236) | gtp: set a valid genl command in PDP context get and dump replies |
| 6a06609b6 | [fe3e1a42fb7e](https://github.com/gregkh/linux/commit/fe3e1a42fb7eb18d8c55d714b50a3d51f8cd6ffe) | gtp: hold RCU for the device lookup when adding a PDP context |
| bd058a785 | [f16b8c6a656e](https://github.com/gregkh/linux/commit/f16b8c6a656e62bfa7bb6a3b876f9ccdaf53bd43) | veth: schedule the peer's NAPI after XDP_TX when only GRO is enabled *(reverted ae41634ca)* |
| 091105cb3 | [ea5a5af9159c](https://github.com/gregkh/linux/commit/ea5a5af9159cc89e8bcb7a95336e02c8b70aa3d2) | ata: libata-core: Ignore forced transfer modes the host does not |
| ec850441f | [b713b69cf79e](https://github.com/gregkh/linux/commit/b713b69cf79ef52b1737a1a6c09df2522ff875af) | ntfs: fix u16 truncation of the update sequence array count check |
| c586fc082 | [9f2b8f4a452d](https://github.com/gregkh/linux/commit/9f2b8f4a452db79741c06e6ea91448347f4a975c) | eventpoll: propagate wakeup source creation failure in ep_modify() |
| 97fa06e94 | [ec696f34774d](https://github.com/gregkh/linux/commit/ec696f34774db985841bac9a2df179c0040ef073) | ACPICA: Initialize parser_state.aml_end in acpi_install_method() |
| 67fdd0823 | [0d01f90b07e8](https://github.com/gregkh/linux/commit/0d01f90b07e877ef31f9959e9b0bc6bcca9b99df) | ALSA: sh: aica: Fix spu_memset() stride |
| ad10e6401 | [3fe64a5f670d](https://github.com/gregkh/linux/commit/3fe64a5f670dbd6c7c84c2345b0b9726b3b79b31) | net/rds: keep the connected peer's scope id apart from the bound one |
| 2faf711bb | [7076f684d513](https://github.com/gregkh/linux/commit/7076f684d5132e6a6145e1da2fa74771ecd052e5) | net/sched: etf: initialise the sock_exterr_skb before filling it |
| a48a91c83 | [fb2b27d214c3](https://github.com/gregkh/linux/commit/fb2b27d214c3b88d926a303267dd83cfdb428b13) | bpf: Propagate btf_add_type() errors in btf_check_all_metas() |
| 26737258e | [66644b992f25](https://github.com/gregkh/linux/commit/66644b992f25f6a33775788c8b69a8bb3d41ad67) | kernel/reboot: avoid potential deadlocks during suspension |
| 0668a9739 | [b1d68946a083](https://github.com/gregkh/linux/commit/b1d68946a08313895f352af5336623d29739c299) | profiling: fix sampling step on 64-bit big-endian systems |
| e33faa64d | [6430fb7f1cc4](https://github.com/gregkh/linux/commit/6430fb7f1cc4e329e386521b7b208df443de92f2) | netlink: fix out-of-bounds bitmap access clearing stale mc groups |
| d10c2deae | [a200e12135c9](https://github.com/gregkh/linux/commit/a200e12135c96893f7c29bdf97f46868132f695d) | ceph: remove unused field `i_cap_migration_resv` |
| 127be071c | [4785d5faa935](https://github.com/gregkh/linux/commit/4785d5faa935a828a04743c5a7d279baf454c723) | PM: suspend: Do not call suspend_ops->begin()/end() for s2idle |
| cc545c101 | [dacb77e32e2b](https://github.com/gregkh/linux/commit/dacb77e32e2bba78f90a8637fd27e13e2c9775dd) | net: usb: lan78xx: avoid NULL PHY dereference in WoL setup |
| f7d729b61 | [e9e6b4dc303d](https://github.com/gregkh/linux/commit/e9e6b4dc303dff637ef725aca4f4968d7600798b) | clk: cdce925: Size the PLL child name buffer for any int |
| f1e620847 | [5308a2049b76](https://github.com/gregkh/linux/commit/5308a2049b764aa55513c90c68933abf596c51d2) | tipc: fix refcount panic in tipc_rcv() when receiving shared skb |
| 9d081c653 | [406bf2dc8d6d](https://github.com/gregkh/linux/commit/406bf2dc8d6d3e93fdae0b66d2ae99b6b62e479c) | pppoe: drop discovery frames with no MAC header |
| 72034b35a | [108ca34cf4b4](https://github.com/gregkh/linux/commit/108ca34cf4b453f6375a70079e32b11866b02601) | net: usb: cdc_ncm: don't enable BHs in tx_fixup under netpoll |
| 6d3fd9ce2 | [bfd7ced012c7](https://github.com/gregkh/linux/commit/bfd7ced012c7857b5ab5edf7e416c2789b652702) | net: usb: cdc_mbim: don't enable BHs in tx_fixup under netpoll |
| 95e2507fb | [6c799b4998c8](https://github.com/gregkh/linux/commit/6c799b4998c87bb44574bb090b8728bb3b3dbc47) | net: tun: hold napi_mutex when deleting NAPI in tun_detach_all() |
| 64d7ff5f2 | [0177067d195a](https://github.com/gregkh/linux/commit/0177067d195a4757149f6702af191987377c71c3) | x86_energy_perf_policy: Fix optarg keyword matching |
| dd1aa55ab | [22d59ccad293](https://github.com/gregkh/linux/commit/22d59ccad2935b7dea7f818793b739343de433a8) | kdb: fix memory leak in kdb_setenv() when environment is full |
| 41b2455ed | [2a052074582d](https://github.com/gregkh/linux/commit/2a052074582d976bfa81e41a0337d8ae6dd1dc65) | kdb: unify CMD_BUFLEN definition into kdb_private.h |
| 3db5f5ca0 | [2b646788ee24](https://github.com/gregkh/linux/commit/2b646788ee24d895b8862514e12a95ce5d72d6cc) | nvmet-rdma: flush nvmet-wq on module exit |
| 451598cfb | [14e4e09443ac](https://github.com/gregkh/linux/commit/14e4e09443ac2b5cd90c1e313ee3c0bdd4928e0d) | nvmet-rdma: disable interrupts under rsp_wr_wait_lock |
| e77f4a46a | [7d96874ba80b](https://github.com/gregkh/linux/commit/7d96874ba80ba7a2ab578ea9139c2af79c353b88) | blk-throttle: don't truncate the cgroup v1 iops limits |
| b7d121ada | [ca87a2dffbb5](https://github.com/gregkh/linux/commit/ca87a2dffbb550fc934647d5e8d1c4ae85590132) | net: dcb: initialize PFC value before calling getpfccfg |
| dfd030191 | [d93f29e41089](https://github.com/gregkh/linux/commit/d93f29e41089bbb14637289fe77bdd72b71e9ac5) | rtc: s35390a: Fix alarm not disabling |
| 3c92a3ead | [6c55f9431724](https://github.com/gregkh/linux/commit/6c55f94317249bc195e197f6a8730c843e72ea8c) | block: partitions/mac: compute the sectors in 64 bits |
| 230479535 | [bf7fff620c89](https://github.com/gregkh/linux/commit/bf7fff620c890a7ee0b444f1c7e9f0d1263a30ac) | drbd: take req_lock to skip the initial sync as peer |
| 8022d4e19 | [07aee062c6ec](https://github.com/gregkh/linux/commit/07aee062c6ecaa7199be583c83a1c74ae9885f03) | apparmor: report a label allocation failure as -ENOMEM |
| 57e9e4504 | [8f1f7f664c18](https://github.com/gregkh/linux/commit/8f1f7f664c1822af34c5465f9820b4e39146786b) | apparmor: Fix namespace reference leak in __aa_find_or_create_ns() |
| 4537f5ec5 | [364b88b54fc2](https://github.com/gregkh/linux/commit/364b88b54fc260d22ee318bae862c2d7d8c31dc6) | eth: bnxt: hand XDP frags over to the copybreak skb |
| 75402843a | [4f45e97b3aac](https://github.com/gregkh/linux/commit/4f45e97b3aac2282f2b436d97338c9c2c484d093) | net: bgmac: fix TX DMA unmapping and slot cleanup |
| 4f71b5e44 | [2519a6fe7a8b](https://github.com/gregkh/linux/commit/2519a6fe7a8bba57a961eb804e43e7df35ac40fe) | net: add eth_type_trans_careful() |
| 375c05d33 | [093a28998374](https://github.com/gregkh/linux/commit/093a28998374f4007ffe67cc661f8192c1b062a9) | loopback: use eth_type_trans_careful() |
| 4e14e90b8 | [b45d37740cfb](https://github.com/gregkh/linux/commit/b45d37740cfb4bdfccef3fbd9fd970fd3224438f) | netlink: check sk_rcvbuf before charging the dump skb |
| f9cc5f7d6 | [f3a6dae67c9c](https://github.com/gregkh/linux/commit/f3a6dae67c9ca3d913cbb42fe324c9b47c8d9e53) | fs_pin: do not trust the pin after a spurious wakeup in pin_kill() |
| 885b609d6 | [fc9577079df8](https://github.com/gregkh/linux/commit/fc9577079df8a44ccbf39d2f06634017d286e4f0) | minix: reject rmdir of a directory with a corrupted link count |
| 00b1ef2fa | [c2373bcd50d9](https://github.com/gregkh/linux/commit/c2373bcd50d9654b76eac585c7c98105665b3321) | rtc: ds1685: arm the wake-up alarm at power-off only if an alarm is |
| 5484a22bf | [21a829af60a7](https://github.com/gregkh/linux/commit/21a829af60a7f5c7456f1f0ff9b6b0eff0ceb738) | rtc: ds1685: do not sleep in the power-off handler |
| 995f7c300 | [608e0b7a675b](https://github.com/gregkh/linux/commit/608e0b7a675b2affbbf38167cad0fa63d8e064f7) | Bluetooth: L2CAP: add l2cap_chan_close_unlocked() and locking helpers *(reverted bd91eea69)* |

## Reverted after integration

These 7.x commits applied cleanly but did not build on 4.19, either
because they use an API that only exists in 6.x or because the reduced
context put the hunk in the wrong function. They are reverted rather
than forced, so the tree keeps the 4.19 behaviour for those paths.

| Local | Reverted patch |
|---|---|
| 2ead1d499 | xhci: Prevent invalid vdev dereference during sideband unregister |
| 8ae838d1e | usb: xhci: Handle USB3 port events when there is one roothub |
| 40562851e | USB: quirks: add USB_QUIRK_WINDOWS_CONFIG_REQ_SIZE for GameSir G7 SE |
| 30a2f95c7 | PCI: Ignore Immediate Readiness on Samsung 990 PRO and 990 EVO Plus |
| ae41634ca | veth: schedule the peer's NAPI after XDP_TX when only GRO is enabled |
| 36f14d88c | wifi: cfg80211: stop PMSR before P2P and NAN teardown |
| c8c763e97 | net/sched: cls_u32: fix manual hash table handle IDR aliasing |
| c9243806d | netfilter: ctnetlink: do not expose expectation DEAD flag |
| 5fe82d9b6 | netfilter: report NLM_F_DUMP_FILTERED when all is filtered out |
| 27f49fd1e | esp: downgrade zerocopy managed frags before mutating skb frags |
| 492f09d0d | Bluetooth: L2CAP: refuse __l2cap_chan_add if chan already has conn |
| 56b19a9a5 | Bluetooth: L2CAP: hold l2cap_conn::lock in l2cap_connect_cfm() |
| bd91eea69 | Bluetooth: L2CAP: add l2cap_chan_close_unlocked() and locking helpers |
| bf363e7ed | tcp: Skip cond_resched() in inet_csk_listen_stop() under BPF context |
| 58d816566 | dcache: keep shrink_dcache_for_umount() making progress on busy roots |
| c0e11e9be | f2fs: fix to avoid move_range and defragment on device_alias file |
| e0d53b312 | f2fs: reject overlapping move range after len expansion |
| 09e3f86ab | mm/cma: accept memory of CMA areas reserved at a fixed address |
| 59059d5e8 | arm64: ptrace: Keep 'orig_x0' in-sync with x0 on syscall entry |
| a7a649d6d | bpf, lsm: Reject writes into the BPF LSM program context |
| 7d8f70386 | perf/core: Don't send SIGTRAP after exec removed the event |
| 7cacd86a1 | sched/cache: Avoid publishing partial LLC utilization |
| 30ffea010 | bpf: Reject legacy packet loads from callbacks |
| 8cfb2819c | bpf: reject BPF_PSEUDO_FUNC reference to the main program |
| c180c5f42 | tracing: Restore :mod: trailer after parsing in ftrace_set_clr_event() |
| af8f18dcb | ring-buffer: Take cpus_read_lock() when changing the subbuf order |
| 9da740e18 | ring-buffer: Free cpu_buffer::free_page with subbuf_order |
| 9d8b10d47 | net: skbuff: propagate shared-frag marker in skb_zerocopy() |
| e76d57ff6 | net: tcp: block mixing readable and unreadable frags |
| f655c582e | net: mpls: clear inner_protocol when the last label is popped |
| aa58602be | Bluetooth: MGMT: reject HCI_CMD_SYNC params_len above 255 |
| 37098ed7b | Bluetooth: MGMT: Fix status of pending commands flushed on power off |
| 79757d4d7 | Bluetooth: MGMT: Fix pending state of instances added without HCI |
| cc79bfb52 | block: cap atomic write size by PI buffer size constraints |
| 46ea33097 | f2fs: reject device aliasing without a multi-device configuration |
| a93c60379 | f2fs: quota: fix quota flush failure during filesystem freeze |
| 7836652bb | ext4: reject encrypted inodes when block size > page size |
| 1a3dbf65a | bpf: Don't echo user-supplied map info fields back to userspace |
| 5fbae84ba | fs: don't lose inodes that another LRU walker is isolating |
| f1653d689 | arm64/mm: Treat faults taken by EFI runtime firmware as kernel faults |
| b1f652570 | ptrace: refuse to change the signal mask of a user worker |
| eba73f59f | esp: do not unref managed frag pages in esp_ssg_unref() |
| aa08c610f | irqchip/mbigen: Fix mbigen node address layout |
| 665494080 | media: v4l2-dev: fix error handling in __video_register_device() |
