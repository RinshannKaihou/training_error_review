# 2026-12-23 NPU 定向补查 · 训练

本次逐条复核 10 个公开问题。主库候选 2 条，测试盲区 2 条，留观 6 条。本轮不改变日扫水位，也不代表全量历史覆盖。

按完整链接在推理和训练编目中查重，再比对算子、触发条件与机制。以下硬件结果来自原报告或维护者跟进，本次未在 NPU 上复跑。新编号均为 `pending_audit`，须经日常审计后才可进入公开检索快照。

## 主库候选

| 来源 | 去向 | 判断依据 | 后续核查 |
|---|---|---|---|
| [flashserve/flash-linear-attention-npu #1550](https://github.com/flashserve/flash-linear-attention-npu/issues/1550) | [TRN-1123](../../catalog/entries/TRN-1123.yaml) | A5 CausalConv1dBwd 极负激活下 SiLU 导数溢出污染梯度。A5 上 BF16、FP16、FP32 都复现反向 NaN，A2 同组正常。原报告 30/1000 次失败，dx、dw、db 均受影响。源码先算 exp(-y)，再形成 (d+y*e)/d²，存在中间溢出。 | 核实极负区间内乘积和指数各自的溢出边界。与 TRN-0283 区分，后者的梯度仍有限。 |
| [flashserve/flash-linear-attention-npu #1552](https://github.com/flashserve/flash-linear-attention-npu/issues/1552) | [TRN-1124](../../catalog/entries/TRN-1124.yaml) | 同进程切换 scale 后 PreProcessBwdKernelMerged 的 dhm 异常。A2、A5 均能复现，交换顺序亦然。正式 23 例失败全在同键异 scale 的 60 例中，940 非碰撞例通过。源码 GetWorkspaceSize 接收 scale、chunkSize，但 DFX_IN 未列这两项。 | 分别禁用缓存和补齐键参数，对照验证旧缩放复用假设。另测 chunkSize。 |

## 测试盲区

| 来源 | 去向 | 判断依据 | 后续核查 |
|---|---|---|---|
| [flashserve/flash-linear-attention-npu #1557](https://github.com/flashserve/flash-linear-attention-npu/issues/1557) | [blindspots.md](../../catalog/blindspots.md) | PrepareWyReprBwd 的 dbeta 标杆累加时两次降精。独立接口因弃用而关闭，融合反向接口的标杆需另测。 | 冻结内核输出，分别用全精度累加和逐次降精的标杆打分，单独追踪移除两次降精后仍失败的样例。 |
| [flashserve/flash-linear-attention-npu #1558](https://github.com/flashserve/flash-linear-attention-npu/issues/1558) | [blindspots.md](../../catalog/blindspots.md) | ChunkBwdDqkwg 测试两侧造数不一致。独立接口因弃用而关闭。剩余 dg 偏差单列于 #1572。 | 生成一次原始输入并回放给两条路径，先逐张量比对，再独立评估 dg 的相消偏差。 |

## 留观

| 来源 | 去向 | 判断依据 | 后续核查 |
|---|---|---|---|
| [flashserve/flash-linear-attention-npu #1554](https://github.com/flashserve/flash-linear-attention-npu/issues/1554) | [rejected.md](../../catalog/rejected.md) | PrepareWyReprBwdFull 低精度尾块的 dg 出现 NaN。缓冲宽读与脏位污染属于待证假设，关单原因是独立算子弃用。不能据此认定越界因果成立或已修复。 | 需板端 UB 取样或清零、掩码的单变量回归。检查替代融合算子是否存在问题。 |
| [flashserve/flash-linear-attention-npu #1556](https://github.com/flashserve/flash-linear-attention-npu/issues/1556) | [rejected.md](../../catalog/rejected.md) | GDN BwdFinalize 的 dk 与 dg 超差须拆开归因。分阶段参考仍有偏差。dk 的 CAST_ROUND 与 dg 的 Stage8VF 写回位置需要分别验证。 | 分别跟进 G≤4 下的 dk 舍入模式与 dg 的 Stage8VF 写回位置，单独验收。 |
| [flashserve/flash-linear-attention-npu #1569](https://github.com/flashserve/flash-linear-attention-npu/issues/1569) | [rejected.md](../../catalog/rejected.md) | KDA BwdV2 的前向缓存差异与反向截断需隔离。需先扣除前向差异，再核实剩余偏差是否超出精度契约。六处反向降精的因果贡献尚待隔离。 | 固定完全相同的前向缓存，分层隔离 dA_log 与 dbeta 路径和数据类型。 |
| [flashserve/flash-linear-attention-npu #1572](https://github.com/flashserve/flash-linear-attention-npu/issues/1572) | [rejected.md](../../catalog/rejected.md) | ChunkBwdDqkwg 的中间写回与相消放大。确认与高精参考有差异，尚未核清设计舍入与真实梯度错误的边界。关闭不代表已修复。 | 在推荐的融合反向路径复测，固定输入分布和中间写回口径。 |
| [flashserve/flash-linear-attention-npu #1573](https://github.com/flashserve/flash-linear-attention-npu/issues/1573) | [rejected.md](../../catalog/rejected.md) | PrepareWyReprBwdFull 低精 KKT 写回与相消。尚未证实额外舍入违反契约，也未证实融合替代算子存在相同故障。 | 对融合反向接口做 KKT 写回精度单变量试验，比较分阶段参考与梯度影响。 |
| [flashserve/flash-linear-attention-npu #1575](https://github.com/flashserve/flash-linear-attention-npu/issues/1575) | [rejected.md](../../catalog/rejected.md) | PrepareWyReprBwd 的 Gate 差值语义与中间舍入混杂。对齐后仍有残差，尚不能确定 BF16 workspace 的贡献。 | 先对齐 Gate 差值与输入约束，再在融合实现复核 dA/KKT 中间精度。 |

## 审核口径

关单可能源于独立接口弃用。补丁合入、正式发布、实机复测分别核实。标杆与设备应使用相同输入，先检查分阶段参考，再比较高精度结果。留观项出现机制证据后按完整链接复核。
