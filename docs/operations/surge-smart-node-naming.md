# Surge Smart 节点命名与权重对照

当前版本：`2.0.0`（2026-12-03 重写，对应 `profiles/surge` 1.3.14）。

这份文档描述「节点显示名」如何影响 `Smart`、`Smart-Unlimited`、`Smart-US` 三个策略组的选路权重。权威定义永远是 [profiles/surge/surge.conf](../../profiles/surge/surge.conf) 的 `[Proxy Group]` 段；本文只做说明，不参与渲染。

## 1.3.14 为什么重写

1.3.13 及以前，权重是「基础档 × 区域倍率 × IPv6」的乘积，并且全部事先枚举成组合写死在 `policy-priority` 里：`Smart` 74 条、`Smart-Unlimited` 43 条、`Smart-US` 10 条。这套写法的三个硬伤：

1. Surge 的 `policy-priority` 是 `正则:数值` 的平铺列表，**首条匹配生效，不能相乘、不能取变量**。所谓「倍率」其实是手工算好的常数，改一个数要重算一整片。
2. 只有被枚举到的组合才生效。节点名里没有档位词的 `HKG-01`、`NRT-02` 拿不到任何区域倍率，`LAX`、`SJC` 这类机场码也从未被枚举过。
3. 节点名一变（换机场、换标签、加 emoji），枚举表就和现实脱节，而且没有任何机制会发现这种脱节。

1.3.14 起改成三条规则，不再有乘法，也不再枚举组合。

## 现在的三条规则

```text
policy-priority="TX:0.3;<ISP 关键词>:0.4;<机场三字码>:0.5"
```

三个组共用同一条。Surge 里**数值越小越优先**，且**首条匹配生效**，所以同时命中多条时自然取最小的那个，不需要相乘。

| 顺序 | 数值 | 命中条件 | 举例 |
| ---: | ---: | --- | --- |
| 1 | `0.3` | 名字里出现独立的 `TX` | `TX-01`、`LacusClyne [TX] [ss]`、`HKG-TX` |
| 2 | `0.4` | 名字里出现 ISP / 运营商关键词 | `HKBN-01`、`HKT [hy2]`、`Vultr Softbank`、`NTT-01` |
| 3 | `0.5` | 名字里出现机场三字码 | `HKG-01 [VOL]`、`SFO-02`、`LAX-01 [CN2]` |
| — | `1.0` | 以上都没命中 | `Tokyo 01`、`AWS-01`、`HK-02`、`Seattle DMIT` |

`TX` 排第一是因为腾讯线路稳定、流量基本不限，适合当默认出口；ISP 关键词排第二，因为运营商自家线路（家宽、专线）通常比转售线路稳；机场码排第三，只用来识别「这是哪里」，不代表线路质量。

## 关键词清单

### ISP / 运营商（41 个）

沿用 `HomeProxy` 组里已有的运营商清单，两边保持一致：

```text
hkbn  hkt  pccw  netvigator  wtt  icable  smartone  hgc  cmhk
hinet  chunghwa  seednet  fetnet  fareastone  twmbroadband
softbank  docomo  nuro  iij  biglobe  plala  rakuten  ocn
singtel  starhub  myrepublic  viewqwest
verizon  comcast  xfinity  spectrum  charter  frontier  centurylink  optimum  tmobile  att
cht  ntt  cox  m1
```

### 机场三字码（46 个）

与地区策略组里用的码保持一致：

```text
香港    hkg
新加坡  sgp  sin  xsp
日本    jpn  nrt  hnd  kix  itm  ngo  fuk  cts  oka  sdj  hij  okj  osa
美国    lax  sfo  sjc  sea  jfk  ewr  ord  dfw  atl  mia  iad  bos  las
        phx  hnl  den  pdx  aus  san  slc  msp  dtw  phl  clt  bna
台湾    twn  tpe  tsa  khh
```

`jpn`、`twn` 是地区码而不是机场码，保留它们是为了和地区组的关键词一致。

## 匹配细节

- **边界**：两条规则都用 `(^|[^A-Za-z])` 和 `([^A-Za-z]|$)` 包住关键词。也就是说，关键词前后只要不是英文字母就算命中——`-`、`_`、空格、`|`、`.`、数字、emoji 都算分隔符。
  因此 `HKG-01`、`🇭🇰HKG-03`、`HKG|01`、`SFO.02` 都能命中，而 `HKGX`、`LATX-01`、`Sinopec`、`Seattle`、`TXT-02` 不会。
- **大小写**：全部用 `[Hh][Kk][Bb][Nn]` 这种显式字符类实现，不用 `(?i)`。
- **不能用复杂构造**：正则可以包含 `|`、`()`、`^`、`$`、`[]`，但不能含 `:`，也不能含 `(?`（负向前瞻、非捕获组都会让 lint 报错，Surge 也可能把整条策略组判为无效）。
- **两字母不算机场码**：`HK-02`、`JP-01` 这类只有地区缩写的名字落在 `1.0`，只有三字码才算。想让它们也加权，就把词加进清单，而不是放宽边界。

## 三个组各自的候选池

三条规则相同，但每个组的 `policy-regex-filter` 不同，所以实际效果不同：

| 组 | 候选池 | 实际效果 |
| --- | --- | --- |
| `Smart` | `include-other-group=All Nodes` | 三条规则都生效，区分度最大 |
| `Smart-Unlimited` | 只留 `TX`/`AWS`/`CFT`/`JP.*HY2` | 基本只有 `TX` 会吃到 `0.3`，其余名字不含 ISP/机场码，落在 `1.0` |
| `Smart-US` | 只留 `LAX` | 候选节点名全都带 `LAX`，于是**全部落在 `0.5`**，等于没有区分度，退化为纯延迟择优 |

`Smart-US` 这一条是已知取舍：如果希望美国组内部也有层次（例如 `EB` 优先于普通节点），就得给它单独加规则，而不是指望机场码。

## 怎么验证某个节点名的权重

直接从入口配置里读出规则并试算，不用进 Surge：

```bash
python3 - <<'PY'
import re
conf = open("profiles/surge/surge.conf", encoding="utf-8").read()
line = next(l for l in conf.splitlines() if l.startswith("Smart ="))
rules = re.search(r'policy-priority="([^"]*)"', line).group(1).split(";")
pairs = [(r.rsplit(":", 1)[0], float(r.rsplit(":", 1)[1])) for r in rules]
for name in ["TX-01", "HKBN-01", "HKG-01 [VOL]", "SFO-02 [TX]", "Tokyo 01"]:
    hit = next((f for p, f in pairs if re.search(p, name, re.I)), 1.0)
    print(f"{name:16} -> {hit}")
PY
```

输出应该是 `0.3`、`0.4`、`0.5`、`0.3`、`1.0`。其中 `re.I` 只是模拟配置里的大小写字符类。

## 维护方式

1. 想调整优先级：改 `profiles/surge/surge.conf` 里那三行的 `policy-priority`（三行要一致，除非某组确实需要不同规则）。
2. 想增减关键词：直接改对应规则里的 `|` 列表，注意保持 `[Aa]` 式大小写写法，不要引入 `:` 或 `(?`。
3. 改完跑 `python3 tools/lint_surge_profiles.py`（会检查每对 `regex:factor` 的合法性）和 `python3 tools/check-profile-versions.py`。
4. 发布要升 `@version`、生成快照、更新 `CHANGELOG.md`，见 [Profile 版本化](profile-versioning.md)。
5. 本文件与 `profiles/surge/README.md` 同步更新，避免两份说明再次分叉。

## 命名模板

地区已经不再产生权重，命名只需要覆盖「线路类型」和「位置」两件事：

```text
# 0.3 —— TX 线路，优先
Singtel [TX] [snell]
LacusClyne [TX] [ss]
HKG-TX

# 0.4 —— 运营商线路
HKBN [vol] [ss]
HKT [hy2]
NTT-01
Vultr Softbank

# 0.5 —— 机场码定位
HKG-01 [VOL]
SFO-02 [CN2]
LAX-01

# 1.0 —— 认不出来，纯按延迟
Tokyo 01
AWS-01
AnyTLS
```

## 已知取舍

- **地区不再参与权重**。`HK`、`JP`、`SG` 这些两字母地区缩写不再有特殊含义；想要区域偏好，请用机场码或 ISP 关键词表达。
- **协议档不再参与权重**。`VOL`、`HY2`、`AWS`、`CFT`、`EB`、`CN2` 都不再改变数值，只有 `TX` 例外。
- **没有 IPv6 分支**。1.3.13 里那套 `V6 ×0.8` 的组合规则全部移除。
- **不命中的节点不加偏好也不歧视**，仍然参与测速，只是权重为 `1.0`。
