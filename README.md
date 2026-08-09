# OpenWrt 瀹夎 TCP Brutal锛氬師鐞嗕笌瀹屾暣鏂规

鏈枃鎬荤粨 TCP Brutal 鍦?OpenWrt 涓婄殑瀹夎鍘熺悊銆佸畬鏁存楠や笌韪╁潙璁板綍锛岄€傜敤浜庣粷澶у鏁?OpenWrt 24.10 / 鍐呮牳 6.6 绯诲垪鍥轰欢銆?
## 椤圭洰绠€浠?
**椤圭洰鍚?*锛歄penWrt TCP Brutal 閮ㄧ讲鎸囧崡

**瑙ｅ喅浠€涔堥棶棰?*锛?
鍥介檯绾胯矾锛堝挨鍏惰法澧冧唬鐞嗗満鏅級鏅亶瀛樺湪"涓㈠寘鐜囬珮銆佸甫瀹藉厖瓒?鐨勭壒鐐癸紝浼犵粺鎷ュ鎺у埗锛圕ubic/BBR锛変竴閬囧埌涓㈠寘灏遍檷閫燂紝瀵艰嚧浠ｇ悊閫熷害杩滀綆浜庡疄闄呭甫瀹姐€俆CP Brutal 閫氳繃搴旂敤鎸囧畾鐩爣閫熺巼銆佺敱鍐呮牳涓诲姩鎺у埗绐楀彛鍜屽彂閫佽妭濂忥紝鍙互鏃犺涓㈠寘鎶婄嚎璺甫瀹借窇婊°€備絾瀹冨湪 OpenWrt 涓婂畨瑁呭苟涓嶇畝鍗曪細鍐呮牳妯″潡蹇呴』涓庡浐浠朵弗鏍煎尮閰嶏紝瀹氬埗鍥轰欢杩樺瓨鍦?ABI 甯冨眬涓嶄竴鑷寸殑娣卞潙锛岀綉涓婄己涔忓畬鏁淬€佸彲澶嶇幇鐨勪腑鏂囨柟妗堛€傛湰椤圭洰鐢ㄤ竴濂楃粡杩囧疄鎴橀獙璇佺殑娴佺▼锛岃В鍐?瑁呬笉涓娿€佽涓婁簡涓嶇敓鏁堛€佺敓鏁堜簡鍙堝亣姝?涓夌被闂銆?
**椤圭洰鎬濊矾**锛?
1. 鍏堣娓呯畻娉曞師鐞嗭紙Brutal 涓?BBR/Cubic 鐨勬湰璐ㄥ樊寮傘€侀€熺巼鎹㈢畻鏈哄埗銆佸弻鍚戝彂閫佹柟鍚戯級锛?2. 姊崇悊涓夌瀹夎璺緞锛堣蒋浠舵簮鐩磋 / SDK 缂栬瘧 / 鍥轰欢闆嗘垚锛夛紱
3. 閲嶇偣鍓栨瀽瀹氬埗鍐呮牳鐨?ABI 鍏煎鎬ч棶棰橈紙缁撴瀯浣撳竷灞€宸紓鐨勬娴嬩笌淇锛夛紱
4. 缁欏嚭浠ｇ悊绔紙PassWall / sing-box锛夌殑瀵圭О閫熺巼閰嶇疆锛?5. 鎻愪緵楠岃瘉鏂规硶涓庡父瑙侀棶棰樻帓鏌ャ€?
**瀹炵幇璺緞**锛?
```text
鍘熺悊鐞嗚В 鈫?SDK 缂栬瘧 brutal.ko 鈫?BTF 瀵规媿妫€娴?ABI 鈫?琛ラ綈缁撴瀯浣撳瓧娈?鈫?淇 this_module
鈫?鎵撳寘瀹夎 鈫?鍔犺浇楠岃瘉 鈫?浠ｇ悊绔厤缃?鈫?娴嬮€熷姣?鈫?涓婄嚎
```

鍏ㄦ枃鍐呭鍩轰簬 OpenWrt 24.10 / Linux 6.6 绯诲垪鍥轰欢鐨勫疄闄呴儴缃茬粡楠岋紝鍙洿鎺ユ寜姝ラ澶嶇幇銆?
## 涓€銆乀CP Brutal 鏄粈涔?
TCP Brutal 鏄?[Hysteria](https://github.com/apernet/hysteria) 椤圭洰鎻愬嚭鐨勬嫢濉炴帶鍒剁畻娉曪紝琚Щ妞嶄负 Linux 鍐呮牳妯″潡锛坄brutal.ko`锛夊悗锛屽彲浠ュ湪 OpenWrt 涓婄洿鎺ヤ綔涓?TCP 鎷ュ鎺у埗绠楁硶浣跨敤锛坄setsockopt(TCP_CONGESTION, "brutal")`锛夈€?
瀹冧笌 BBR / Cubic 鐨勬湰璐ㄥ尯鍒細

| 绠楁硶 | 鎺у埗鏂瑰紡 | 瀵归珮涓㈠寘绾胯矾 |
| --- | --- | --- |
| Cubic | 涓㈠寘鍙嶉锛堢獥鍙ｅ噺鍗婏級 | 涓㈠寘鍗抽檷閫燂紝鍥介檯绾胯矾琛ㄧ幇宸?|
| BBR | 鍩轰簬鐡堕甯﹀/RTT 鎺㈡祴 | 鎶椾涪鍖呰緝濂斤紝浣嗘敹鏁涘亸淇濆畧 |
| **Brutal** | **鎸夌洰鏍囬€熺巼涓诲姩鎺у埗 cwnd / pacing** | **鏃犺涓㈠寘锛岀ǔ瀹氳窇婊¤瀹氬甫瀹?* |

Brutal 鐨勬牳蹇冩€濇兂锛?*涓嶅啀鎶婁涪鍖呭綋浣?缃戠粶鎷ュ"淇″彿锛岃€屾槸鐢卞簲鐢ㄧ洿鎺ユ寚瀹氱洰鏍囬€熺巼锛屽唴鏍告寜閫熺巼鎹㈢畻 cwnd 鍜?pacing rate 鎸佺画鍙戦€?*銆傝繖鍦?绾胯矾涓㈠寘鐜囬珮浣嗗甫瀹藉厖瓒?鐨勫浗闄呴摼璺紙灏ゅ叾鏄唬鐞嗗満鏅級闈炲父鏈夋晥銆?
## 浜屻€佸伐浣滃師鐞?
### 1. 妯″潡娉ㄥ唽

`brutal.ko` 鍔犺浇鍚庡悜鍐呮牳娉ㄥ唽涓€涓嫢濉炴帶鍒剁畻娉曪細

```c
static struct tcp_congestion_ops tcp_brutal_ops = {
    .flags = TCP_CONG_NON_RESTRICTED,
    .name  = "brutal",
    .init  = brutal_init,
    .cong_control = brutal_main,
    .ssthresh = brutal_ssthresh,
    .undo_cwnd = brutal_undo_cwnd,
};
```

### 2. 閫熺巼鎹㈢畻

`brutal_main()` 鍦ㄦ瘡涓?ACK 鍒拌揪鏃惰璋冪敤锛岄€氳繃 `rate_sample` 缁熻 ACK 閫熺巼鍜屼涪鍖呯巼锛岀劧鍚庢寜鐩爣閫熺巼鎹㈢畻锛?
```c
cwnd = rate / 1000 * rtt_ms / mss * cwnd_gain;
tcp_snd_cwnd_set(tp, min(cwnd, tp->snd_cwnd_clamp));
WRITE_ONCE(sk->sk_pacing_rate, min(rate, sk_max_pacing_rate));
```

- `rate`锛氬簲鐢ㄩ€氳繃 `TCP_BRUTAL_PARAMS`锛?3301锛変笅鍙戠殑鐩爣閫熺巼锛堝瓧鑺?绉掞級锛?- `cwnd_gain`锛氬鐩婄郴鏁帮紙榛樿 20 = 2.0锛夛紝鍙皟锛?- 姣忔 ACK 鍚庨兘**鐩存帴璁剧疆 cwnd 鍜?pacing rate**锛岃€屼笉鏄儚浼犵粺绠楁硶閭ｆ牱鎸?ACK 绱缂撴參澧為暱銆?
### 3. 鍙戦€佹柟鍚?
TCP 鎷ュ鎺у埗鍙綔鐢ㄤ簬**鏈鍒板绔殑鍙戦€佹柟鍚?*锛?
- 涓嬭浇鏂瑰悜锛堝绔?鈫?鏈満锛夛細鐢?*瀵圭**鍚敤 brutal 鎺у埗锛?- 涓婁紶鏂瑰悜锛堟湰鏈?鈫?瀵圭锛夛細鐢?*鏈満**鍚敤 brutal 鎺у埗锛?
鍥犳浠ｇ悊鍦烘櫙闇€瑕?*涓ょ閮藉惎鐢?*锛堝鎴风璁剧疆涓婅/涓嬭閫熺巼锛屾湇鍔＄璁剧疆瀵圭О閫熺巼锛夛紝鎵嶈兘瀹炵幇鍙屽悜鍔犻€熴€?
## 涓夈€丱penWrt 瀹夎鏂规

### 鏂规鎬昏

| 鏂规 | 閫傜敤鍦烘櫙 | 闅惧害 |
| --- | --- | --- |
| A. 鍥轰欢/杞欢婧愯嚜甯?kmod-brutal | 婧愰噷鏈夌幇鎴愬寘 | 鏈€浣?|
| B. 鐢?SDK 缂栬瘧 ipk锛堟湰鏂囬噸鐐癸級 | 缁濆ぇ澶氭暟鑷紪璇?绗笁鏂瑰浐浠?| 涓?|
| C. 缂栬瘧鍥轰欢鏃堕泦鎴?| 鑷繁缂栬瘧鍥轰欢 | 涓珮 |

### 鏂规 B锛氱敤 SDK 缂栬瘧锛堟帹鑽愶級

#### 1. 鍓嶆彁

- 涓€鍙?Debian/Ubuntu 鏈哄櫒锛堢紪璇戞満锛夛紱
- 鍥轰欢鐗堟湰瀵瑰簲鐨勫畼鏂?OpenWrt SDK锛坄openwrt-sdk-<鐗堟湰>-<鐩爣>`锛夛紱
- 璺敱鍣ㄥ浐浠朵俊鎭細

```bash
cat /etc/openwrt_release   # DISTRIB_RELEASE / DISTRIB_TARGET
uname -r                   # 鍐呮牳鐗堟湰锛屽 6.6.93
opkg print-architecture    # 鏋舵瀯锛屽 x86_64
```

#### 2. 缂栬瘧 brutal.ko

```bash
# 閰嶇疆 feed
echo "src-git tcp_brutal https://github.com/haruue-net/openwrt-tcp-brutal.git;master" > feeds.conf.default
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make package/feeds/tcp_brutal/tcp-brutal/compile -j$(nproc)
```

浜х墿锛歚bin/targets/<鐩爣>/packages/kmod-brutal_*.ipk`

#### 3. 瀹夎鍒拌矾鐢卞櫒

```bash
opkg install --force-reinstall --force-depends kmod-brutal_*.ipk
modprobe brutal
cat /proc/sys/net/ipv4/tcp_allowed_congestion_control
# 杈撳嚭搴斿寘鍚?brutal锛歳eno cubic bbr brutal
```

> `--force-depends` 鐢ㄤ簬缁曡繃鍐呮牳鐗堟湰鍝堝笇涓嶅尮閰嶏紙绗笁鏂瑰浐浠跺父瑙侊級锛屽墠鎻愭槸妯″潡涓庤繍琛屽唴鏍哥湡瀹炲吋瀹癸紙瑙佷笅鏂?ABI 涓€鑺傦級銆?
#### 4. PassWall / sing-box 閰嶇疆

浠?vless + reality + mux + brutal 涓轰緥锛堝鎴风锛夛細

```json
{
  "type": "vless",
  "server": "<SERVER_ADDRESS>",
  "server_port": 443,
  "uuid": "<UUID>",
  "tls": {
    "enabled": true,
    "server_name": "<SNI>",
    "reality": {
      "enabled": true,
      "public_key": "<PUBLIC_KEY>",
      "short_id": "<SHORT_ID>"
    }
  },
  "multiplex": {
    "enabled": true,
    "protocol": "h2mux",
    "brutal": {
      "enabled": true,
      "up_mbps": 115,
      "down_mbps": 300
    }
  }
}
```

**閫熺巼蹇呴』涓ょ瀵圭О**锛?
| 鏂瑰悜 | 瀹㈡埛绔?| 鏈嶅姟绔?|
| --- | --- | --- |
| 涓婁紶锛堝鎴风鍙戦€侊級 | `up_mbps` | `down_mbps` |
| 涓嬭浇锛堝鎴风鎺ユ敹锛?| `down_mbps` | `up_mbps` |

瀹㈡埛绔?`up=115 / down=300` 鏃讹紝鏈嶅姟绔簲閰嶇疆 `up=300 / down=115`锛屽惁鍒欓檺閫熷紓甯搞€?
## 鍥涖€佸叧閿俯鍧戯細瀹氬埗鍐呮牳鐨?ABI 鍏煎鎬?
杩欐槸鏈€瀹规槗缈昏溅鐨勫湴鏂广€?*OpenWrt 瀹樻柟 SDK 缂栬瘧鍑虹殑 brutal.ko锛屽湪绗笁鏂瑰畾鍒跺浐浠讹紙濡?openwrt.ai 绯汇€丩ean 绯伙級涓婂彲鑳?鑳藉姞杞戒絾瀹屽叏鏃犳硶宸ヤ綔"**锛岃〃鐜颁负锛?
- 瀹㈡埛绔缃?brutal 鍚庤繛鎺ュ亣姝伙紙鏈嶅姟绔彂鏉ョ殑鏁版嵁鏀朵笉鍒般€丷TO 鏃犻檺閫€閬匡級锛?- 鎶撳寘鐪嬪埌瀹㈡埛绔?ACK 鍋滃湪 `ack 1`銆佹椂闂存埑鍥炴樉寮傚父锛?- dmesg 鍑虹幇 `tcp_undo_cwnd_reduction` 鐩稿叧 WARNING銆?
### 鏍瑰洜锛氬唴鏍哥粨鏋勪綋甯冨眬涓嶄竴鑷?
閮ㄥ垎瀹氬埗鍐呮牳缁?`struct timer_list` 澧炲姞浜?`cust_data` 瀛楁锛? 瀛楄妭锛夛紝瀵艰嚧锛?
| 缁撴瀯 | 瀹樻柟 SDK 瑙嗚 | 瀹氬埗鍐呮牳鐪熷疄锛圔TF锛?|
| --- | --- | --- |
| struct sock | 768 | 776 |
| struct inet_connection_sock | 1392 | 1416 |
| struct tcp_sock | 2232 | 2256 |

`struct sock` 鏈?1 涓?timer銆乣inet_connection_sock` 鏈?2 涓?timer锛屽悎璁″樊 24 瀛楄妭銆傚畼鏂?SDK 缂栬瘧鐨勬ā鍧楄闂?`tp->snd_cwnd` 绛夊瓧娈垫椂锛屽疄闄呭啓鍒颁簡閿欒浣嶇疆锛屾妸 TCP 鐘舵€佸啓鍧忋€?
### 楠岃瘉鏂规硶锛欱TF 瀵规媿

瀹氬埗鍐呮牳閫氬父寮€浜?BTF锛坄/sys/kernel/btf/vmlinux`锛夛紝鍙互鐩存帴璇诲彇鐪熷疄甯冨眬锛?
```bash
opkg install bpftool
bpftool btf dump file /sys/kernel/btf/vmlinux format raw > /tmp/btf.txt
grep -A2 "STRUCT 'tcp_sock'" /tmp/btf.txt   # size 搴斾负 2256
grep -A5 "STRUCT 'timer_list'" /tmp/btf.txt # size 搴斾负 48锛屽惈 cust_data
```

### 淇锛氱紪璇戞椂琛ラ綈 ABI

鍦?SDK 鍐呮牳鏍?`include/linux/timer.h` 涓粰 `struct timer_list` 琛ヤ笂 `cust_data`锛?
```c
struct timer_list {
    struct hlist_node entry;
    unsigned long expires;
    void (*function)(struct timer_list *);
    u32 flags;
    unsigned long cust_data;   /* 瀹氬埗鍐呮牳 ABI 鍏煎 */
#ifdef CONFIG_LOCKDEP
    struct lockdep_map lockdep_map;
#endif
};
```

鍚屾椂闇€瑕佹妸 `this_module` 娈靛ぇ灏忎慨姝ｄ负涓庤繍琛屽唴鏍镐竴鑷达紙閫氳繃鍐呮牳閰嶇疆閫夐」缁勫悎鍑戝埌鐩爣鍊硷紝渚嬪寮€鍚?KPROBES/BTF/TRACING 绛夛級銆俙this_module` 涓嶅尮閰嶄細鐩存帴鎶ワ細

```
module brutal: .gnu.linkonce.this_module section size must match the kernel's built struct module size at run time
```

缂栬瘧鏃舵敞鎰忥細**涓嶈鐢?`make package/.../compile` 鐩存帴缂?*锛孫penWrt 浼氬厛 `clean-build` 閲嶆柊瑙ｅ帇婧愮爜銆佽鐩栨墜宸ヨˉ涓侊紱搴旂洿鎺ュ湪鍐呮牳鏍戜笂 kbuild锛?
```bash
make -C <鍐呮牳鏍? M=<鍖呮簮鐮佺洰褰? modules
```

## 浜斻€侀獙璇?
```bash
# 妯″潡鍔犺浇
lsmod | grep brutal
cat /proc/sys/net/ipv4/tcp_allowed_congestion_control

# 璧颁唬鐞嗕笅杞芥祴閫燂紙brutal 鐢熸晥鏃朵笅杞芥湁鏄庢樉鎻愬崌锛?curl -x socks5h://127.0.0.1:<SOCKS_PORT> -o /dev/null \
  -w "%{speed_download}B/s\n" https://speed.cloudflare.com/__down?bytes=20000000
```

瀹炴祴瀵规瘮锛堝悓涓€鍙版湇鍔″櫒銆佸悓涓€绾胯矾锛夛細

| 鏂瑰悜 | 鏈紑 brutal | 寮€鍚?brutal |
| --- | --- | --- |
| 涓嬭浇 20MB | 绾?10 MB/s | 绾?19 MB/s |
| 涓婁紶 20MB | 绾?4.6 MB/s | 绾?9.1 MB/s |

> 鍏蜂綋鏁板€奸殢绾胯矾娉㈠姩锛屾彁鍗囩害 1.5~2.5 鍊嶅睘姝ｅ父銆?
## 鍏€佸父瑙侀棶棰?
### Q1锛氳浜嗘ā鍧椾絾 `tcp_allowed_congestion_control` 閲屾病鏈?brutal

妫€鏌ユā鍧楁槸鍚﹀姞杞斤細`lsmod | grep brutal`銆傝嫢鍔犺浇澶辫触锛岀湅 `dmesg` 鏄惁鏈?`this_module section size` 鎶ラ敊锛圓BI 闂锛岃绗洓鑺傦級銆?
### Q2锛氳兘鍔犺浇浣嗚繛鎺ュ亣姝?
浼樺厛鎬€鐤?ABI 甯冨眬涓嶅尮閰嶏紙灏ゅ叾绗笁鏂瑰畾鍒跺浐浠讹級銆傜敤 BTF 瀵规媿 `tcp_sock` 澶у皬锛屾寜绗洓鑺備慨澶嶅悗閲嶆柊缂栬瘧銆?
### Q3锛歚setsockopt TCP_CONGESTION brutal: no such file or directory`

瀹㈡埛绔紙sing-box锛夋壘涓嶅埌 brutal 绠楁硶锛岃鏄庢ā鍧楁湭鍔犺浇鎴栧浐浠舵病鏈夎 CC銆傚厛 `modprobe brutal` 骞剁‘璁ゅ垪琛ㄥ寘鍚?brutal銆?
### Q4锛氶€熺巼涓婁笉鍘?
妫€鏌ヤ袱绔?brutal 閫熺巼鏄惁瀵圭О锛堣绗笁鑺傦級锛涘彟澶栫‘璁ゆā鍧楃増鏈笌鍐呮牳鍖归厤锛堝崌绾у浐浠跺悗蹇呴』鐢ㄦ柊 SDK 閲嶇紪锛夈€?
## 涓冦€佸弬鑰?
- [apernet/tcp-brutal](https://github.com/apernet/tcp-brutal)
- [haruue-net/openwrt-tcp-brutal](https://github.com/haruue-net/openwrt-tcp-brutal)
- [Hysteria 鏂囨。](https://v2.hysteria.network/)

---

*鏈枃鍩轰簬 OpenWrt 24.10 / Linux 6.6 绯诲垪鍥轰欢鐨勫疄鎴樼粡楠屾€荤粨銆?
