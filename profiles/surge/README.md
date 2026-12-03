# Surge 主配置 Smart 权重

本文档对应当前活动入口 [profiles/surge/surge.conf](surge.conf)，当前版本为 `1.3.14`；权重来源是该入口 `[Proxy Group]` 段中 `Smart`、`Smart-Unlimited`、`Smart-US` 的实际 `policy-priority`。版本历史见 [CHANGELOG.md](CHANGELOG.md)，完整的命名约定与关键词清单见 [docs/operations/surge-smart-node-naming.md](../../docs/operations/surge-smart-node-naming.md)。

## 三条规则

1.3.14 起不再枚举「区域 × 档位 × IPv6」的组合，`Smart` 一组三行统一为：

```text
policy-priority="TX:0.3;<ISP 关键词>:0.4;<机场三字码>:0.5"
```

Surge 的 `policy-priority` 按从左到右首条匹配，且数值越小越优先，所以同时命中时取最小的那个，不存在相乘。未命中的节点权重为 `1.0`，只按延迟与稳定性择优。

| 权重 | 命中标签 | 说明 |
| ---: | --- | --- |
| `0.3` | `TX` | 腾讯线路，稳定且流量基本不限，默认首选 |
| `0.4` | ISP / 运营商关键词（`HKBN`、`HKT`、`NTT`、`Softbank`、`Singtel` 等 41 个） | 运营商自家线路 |
| `0.5` | 机场三字码（`HKG`、`NRT`、`SFO`、`LAX` 等 46 个） | 只用于定位，不代表线路质量 |
| `1.0` | 以上都不命中 | 纯延迟择优 |

关键词前后必须是非英文字母（`-`、`_`、空格、`|`、`.`、数字、emoji 均可），所以 `HKG-01` 命中而 `HKGX`、`LATX-01` 不命中。配置使用显式大小写字符类，不使用 `(?i)`、负向前瞻或非捕获组，正则中也不能出现 `:`。

## 三个组的候选池不同

| 组 | 候选池 | 实际效果 |
| --- | --- | --- |
| `Smart` | `All Nodes` | 三条规则都生效 |
| `Smart-Unlimited` | `TX`、`AWS`、`CFT`、`JP.*HY2` | 基本只有 `TX` 吃到 `0.3` |
| `Smart-US` | `LAX` | 候选名全带 `LAX`，全部落在 `0.5`，退化为纯延迟择优 |

## 维护边界

所有业务出口均直接提供完整的一级节点组候选；`Proxy` 仍保留为节点组聚合页，`All Nodes` 仅作为订阅入口和筛选组的内部来源，不直接作为业务出口选项。

## 改权重的方式

1. 改 `surge.conf` 里那三行的 `policy-priority`（三行保持一致，除非某组确实需要不同规则）；
2. 跑 `python3 tools/lint_surge_profiles.py` 与 `python3 tools/check-profile-versions.py`；
3. 升 `@version`、生成同版本快照、补 `CHANGELOG.md`，并同步更新本文与 `docs/operations/surge-smart-node-naming.md`。

不要把区域或协议档重新塞回权重里枚举一遍——那正是 1.3.14 之前 74 条规则失控的原因。
