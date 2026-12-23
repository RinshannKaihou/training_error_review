# 被拒 / 降级的候选

负结果。每日扫描和后续调研先查这里，避免再走一遍。

| 候选 | 拒绝理由 |
|---|---|
| 把 OOM 当故障模式 | 显存耗尽是容量/配置，不是静默正确性。记「已扫描未编目」。 |
| 把 NCCL timeout 当故障模式 | 活性失败，有明确信号。除非 timeout 之后 ckpt 已带毒且被当成成功 resume。 |
| 把「学习率太大」当独立故障 | 没有机制级出处时只是超参。有出处的尖峰机制见 `LOSS.01` / `LOSS.02`。 |
| 把 Apex+RMSNorm 崩当作静默故障 | 本实验室已核实：装 Apex 会让 mcore 强制 `FusedLayerNorm` 并对 RMSNorm **assert**。这是 fail-fast，写在 `foundation/notes/local_megatron.md`，不进主编目。 |
| 把 CE logits OOM 当静默故障 | `vocab_parallel_cross_entropy` 的 `.float()` 一次性分配，TP=1 时硬 OOM。容量问题。 |
| 推理 572 条整库搬迁 | 训练目录只收训练期机制。交叉条目写指针。 |
| `finite_value_sdc_dominance` 当可注入故障 | 这是统计 META（~99% SDC 是有限值）。写在 `NUM.04` 的来源里，不单独占检测目标编号。 |
| ms-swift #10078（2026-09-16）：GKD `--beta` 广义 JSD 在端点跳变、β 近端点退化为「信号强度旋钮」 | 维护者反证 + 文献反证：实现严格匹配 GKD 论文（arXiv:2306.13649）Eq.(1) 与 TRL 参考实现，论文本身注明 JSD 梯度只在**方向**上随 β→0/1 逼近 FKL/RKL、幅度按 ~β 缩放；β=0/1 端点是补充定义。「文档说插值」与「内公式极限为 0」的张力是文档表述问题，非静默错值故障。报告者的 27B β=0.9 实测（loss ~1/13）与该文档化语义一致。 |
| [DeepSpeed #8586](https://github.com/deepspeedai/DeepSpeed/issues/8586)（远程回填曾误列 OPT.16：重复清梯度导致静默漏更新） | 原 issue 明写 **“Numerics are unchanged”**：ZeRO-3 每个 sub-group 重复遍历全部参数并清理梯度引用，实测差异是优化器 step 耗时（GLM-4.5-Air 约 400→202 ms），不是已证实的梯度错值或漏更新；不得据远程速记推断静默训练错误。2026-09-24 跨分支合并时拒绝入主编目。 |
| [DeepSpeed #8608](https://github.com/deepspeedai/DeepSpeed/issues/8608)（universal ckpt 转换只认 Adam state 键，Muon `momentum_buffer` 转换即 `KeyError: 'exp_avg'` 崩） | fail-fast：转换在写出任何文件**之前**抛 KeyError（`ds_to_universal.py:149`/`:191`），无静默错状态产出；即使担心错缩放，报告者的实现选择是「拒绝转换」而非静默 carry。功能缺口（其他优化器 ckpt 无法转 universal）真实但不属静默正确性故障。2026-09-26 每日扫描拒收。 |
| [TRL #8352](https://github.com/huggingface/trl/issues/8352)（SDPO `--scale_rewards false` 字符串落入 group scaling）与 [#8344](https://github.com/huggingface/trl/issues/8344)（SDPO IterableDataset 不重复 `num_generations`） | 维护者 2026-11-14 明确以「批量代码扫描、没有真实运行命中」关闭（not_planned）并拒绝该类报告；#8344 的默认路径还是 TypeError fail-loud，只有 `dispatch_batches=False` 才静默不分组。2026-11-16 扫描拒收，不新建条目。 |
| [TRL #8356](https://github.com/huggingface/trl/issues/8356)（DPO/KTO `ref_model=None` 时按 config `_name_or_path` 重新加载参考模型，丢掉内存中对模型实例的改动）与 [#8359](https://github.com/huggingface/trl/issues/8359)（GRPO 带 `tools` 时 completion 被拆出 `reasoning_content`，`think_format_reward`/`reasoning_accuracy_reward` 恒返回 0） | 同一维护者 2026-11-14 以同一条理由关闭（not_planned）：「批量代码扫描开 issue、不是真实运行命中」，与 #8352/#8344 同批。沿用 2026-11-16 判定口径，不新建条目；若将来出现真实 run 复现或维护者自认，再按新证据重评。 |

| [cann/ops-transformer #6625](https://gitcode.com/cann/ops-transformer/issues/6625)（原 `TRN-0414` / `INF-2167`：SparseFlashMlaMetadata 丢弃 sequsedQ） | 上游报告者 2026-11-15 改标 `[已撤回]`：自建 C++ 探针脚本未将 `suVal` 与 `su=1` 开关联动，全部传入 `nullptr`；修正探针后分核与越界校验均正常。已将 `TRN-0414` 与 `INF-2167` 同步退役。 |
| 纯编译融合未命中或回退慢速备用核（如 [cann/ops-nn #8308](https://gitcode.com/cann/ops-nn/issues/8308)、[Ascend/pytorch #5855](https://gitcode.com/Ascend/pytorch/issues/5855)） | 计算精度与梯度完全无损，仅耗时或融合覆盖率退化，按纯性能问题退役（`TRN-0647`、`TRN-0627`），不占静默正确性故障编号。 |
| C++ `aclnn` 两段式直调契约外负向用例（如 `eps=-1`、`groupList` 负数、非大模型传统 CV/ML 算子） | 正常 PyTorch / LLM 训练路径在前端或契约层不可达的 GIGO 负向输入及脱离大模型训练路径的传统算子，2026-11-17 批量退役并不再收录。 |
| [cann/ops-nn #12024](https://gitcode.com/cann/ops-nn/issues/12024)（InplaceAddRmsNorm/AddRmsNorm arch35 混合 dtype 静默错值） | 上游 2026-12-05 以「非问题」关闭：公开 aclnn 路径的 executor 组合匹配对 x1=fp16+x2=fp32 直接以 161002 拒绝，ascend950 binary.json 注册组合全为同 dtype；静默错值只在 TTK 内核直调的内部测试路径复现，正常训练调用的公开路径不可达。 |
| [cann/ops-math #6325](https://gitcode.com/cann/ops-math/issues/6325)（aclnnPowTensorScalar A2 未校验 exponent 取值范围/整型负指数） | 契约外非法入参（负指数、超范围 exponent）未被拒绝的 GIGO 负向用例，正常 PyTorch/训练路径不接受这类 exponent，按 2026-11-17 GIGO 口径拒收。 |
| [cann/ops-transformer #10099](https://gitcode.com/cann/ops-transformer/issues/10099)（FlashAttentionScoreGrad keepProb=NaN 绕过 host 范围校验） | 非法入参校验缺口：keepProb 传 NaN 才触发，合法 dropout 概率路径不可达；修复 PR !20181 也只是拒绝 NaN，无静默错值，按 GIGO/校验口径拒收。 |
| [cann/ops-nn #13242](https://gitcode.com/cann/ops-nn/issues/13242)（clipped_swiglu_grad 未拦截 NaN/+Inf 及超 float 上界 limit） | 非法入参校验缺口：NaN/+Inf/超出 float 上界的 limit 属契约外输入，正常训练不会传入，无合法配置下的静默正确性证据，拒收。 |

| [cann/ops-math #6372](https://gitcode.com/cann/ops-math/issues/6372)（aclnnHistc RegBase min/max 标量校验缺口，修复 !9705 open） | RegBase 路径对 uint64>INT64_MAX、超出 float 值域的有限 double、complex 标量等契约外非法入参未返回 161002；正常合法标量路径无静默错误，按 GIGO 口径拒收。 |
| [cann/ops-nn #13298](https://gitcode.com/cann/ops-nn/issues/13298)（aclnnApplyAdamax CheckScalarValues 未拦截 NaN/Inf 标量，修复 !21064 open） | 非法入参校验缺口：epsilon/beta1Power/beta1/beta2/lr 传 NaN/Inf 才绕过范围校验，正常训练不会传入，按 GIGO 口径拒收。 |
| [cann/ops-math #6368](https://gitcode.com/cann/ops-math/issues/6368)（aclnnSilentCheckV2 CheckAttrParams NaN/Inf 阈值/beta1 绕过，修复 !9700 open） | 非法配置入参校验缺口：cThreshL1/cThreshL2/beta1 传 NaN/Inf 才绕过，合法配置下无静默失效证据，按 GIGO 口径拒收。 |
| [cann/ops-nn #13303](https://gitcode.com/cann/ops-nn/issues/13303)（InplaceApplyAddSign float32 精度比对，修复 !21045 open） | 单次乘加融合与两步舍入的结构差异，相消点相对误差被放大、多数元素为 ULP 级；属舍入差异/精度容差，未证实训练任务影响，不入编目。 |
| [cann/ops-nn #13284](https://gitcode.com/cann/ops-nn/issues/13284)（aclnnAddRelu alpha=NaN 被 `!(alpha>1||alpha<1)` 误判为 alpha==1，跳过缩放，2026-12-20 closed） | 契约外非法标量：alpha=NaN 不在合法取值域，正常训练不会传入，按 GIGO 口径拒收。 |
| [cann/ops-math #6376](https://gitcode.com/cann/ops-math/issues/6376)（aclnnDropoutDoMask CheckProbability 仅判 prob>1 或 prob<0，NaN 绕过） | 契约外非法入参：prob=NaN 才绕过校验，合法 dropout 概率路径不可达，按 GIGO 口径拒收。 |
| [cann/ops-math #6375](https://gitcode.com/cann/ops-math/issues/6375)（ReduceSumV2 axes=2 未拦截、返回成功并产出 [rows,0]） | 契约外非法 axes 输入；合法 axes 路径无静默错误证据，按 GIGO 口径拒收。 |
| [cann/ops-math #6399](https://gitcode.com/cann/ops-math/issues/6399)（DropOutDoMaskV3 arch35 keep_prob 区间校验漏过 NaN） | 契约外非法入参：keep_prob=NaN 才绕过校验，合法 dropout 概率路径不可达，按 GIGO 口径拒收。 |
| [cann/ops-nn #13476](https://gitcode.com/cann/ops-nn/issues/13476)（aclnnEluBackward 原地 alpha=NaN 绕过负值校验） | 契约外非法标量：alpha=NaN 不在合法取值域，正常训练不会传入，按 GIGO 口径拒收。 |
| [cann/ops-nn #13378](https://gitcode.com/cann/ops-nn/issues/13378)（CrossEntropyLoss host tiling label_smoothing 区间校验漏过 NaN） | 契约外非法配置：label_smoothing=NaN 才绕过校验，合法配置路径不可达，按 GIGO 口径拒收。 |
| [cann/ops-nn #13518](https://gitcode.com/cann/ops-nn/issues/13518)（DynamicQuant V4 dstTypeMax 为 NaN 时绕过校验） | 契约外非法配置：dstTypeMax=NaN 才绕过，合法量化配置不可达，按 GIGO 口径拒收。 |
| [cann/ops-nn #13470](https://gitcode.com/cann/ops-nn/issues/13470)（aclnnLogSigmoidBackward buffer dtype/shape 不一致时返回 0 继续计算） | 调用方自建不一致 buffer dtype/shape 的契约外非法入参校验缺口（资料要求 161002），合法路径不触发，按 GIGO 口径拒收。 |

| [cann/ops-nn #13602](https://gitcode.com/cann/ops-nn/issues/13602)（aclnnApplyAdamax 标量校验不拦截 NaN，closed，修复 !21407 merged） | 契约外非法标量：epsilon/beta1Power/beta1/beta2/lr 传 NaN 才绕过范围校验，正常训练不会传入，按 GIGO/校验缺口口径拒收。 |
| [cann/ops-nn #13603](https://gitcode.com/cann/ops-nn/issues/13603)（aclnnRmsNormHiF4Quant/AddRmsNormHiF4Quant 缺 gamma 长度、dtype 与 epsilon 校验，closed） | 非法入参校验缺口：gamma 长度/dtype/epsilon 非法时才触发，合法量化配置路径不可达，按 GIGO 口径拒收。 |
| [cann/ops-transformer #10204](https://gitcode.com/cann/ops-transformer/issues/10204)（UndGenQkvRmsNormRopeCache norm_eps 放行 NaN/Inf、mrope_section 求和溢出绕过校验，open） | 契约外非法配置：只有 norm_eps 为 NaN/Inf 或 mrope_section 求和溢出才绕过校验，合法配置无静默错值证据，拒收。 |
| [cann/ops-nn #13543](https://gitcode.com/cann/ops-nn/issues/13543)（aclnnForeachMaximumScalarV2 257 块 TensorList 应 161002 实测 561103，open） | 契约外超限输入校验缺口：257 块超过 256 上限才返回错误码不符，合法列表路径正常，按 GIGO/校验口径拒收。 |
| [cann/ops-nn #13570](https://gitcode.com/cann/ops-nn/issues/13570)（aclnnSigmoidBackward 非 ND 格式未返回 161002、部分格式静默按 ND 算，open） | 非 ND 格式属受支持范围之外的契约输入（文档/错误码约定应拒绝），合法 ND 路径无静默错值证据，拒收。 |
| [Ascend/pytorch #7074](https://gitcode.com/Ascend/pytorch/issues/7074)（clamp_max/min bool 输入 eager/编译均拒、div floor fp32 编译 NaN 边界失配，open） | 契约/极值边界用例：bool 输入本身被 aclnn 拒绝（fail-fast），div NaN 边界属极值契约测试，无训练合法路径静默错值，拒收。 |

种子期没有「引用被证伪后又恢复」的条目。出现时按日期追加（须附完整规范 URL）。

## 留观 · PrepareWyReprBwdFull 低精度尾块的 dg 出现 NaN（2026-12-23）

[flashserve/flash-linear-attention-npu #1554](https://github.com/flashserve/flash-linear-attention-npu/issues/1554)。报告方在 C=64 且低精度尾块未填满时观察到 26/164 例失败。维护者在 A2 和 A5 均未复现，A5 追加的 170 组测试也未复现。 缓冲宽读与脏位污染属于待证假设，关单原因是独立算子弃用。不能据此认定越界因果成立或已修复。

需板端 UB 取样或清零、掩码的单变量回归。检查替代融合算子是否存在问题。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1554#issuecomment-7976600881) · [源码 L453-L468](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd_full/op_kernel/arch35/prepare_wy_repr_bwd_full_vector.h#L453-L468)

## 留观 · GDN BwdFinalize 的 dk 与 dg 超差须拆开归因（2026-12-23）

[flashserve/flash-linear-attention-npu #1556](https://github.com/flashserve/flash-linear-attention-npu/issues/1556)。维护者复测 Case684 dk 对高精及分阶段参考分别为 96.88%、98.86%，Case805 dg 为 65.57%、91.52%。两例的分阶段参考与公开标杆在五项输出上均一致。 分阶段参考仍有偏差。dk 的 CAST_ROUND 与 dg 的 Stage8VF 写回位置需要分别验证。

分别跟进 G≤4 下的 dk 舍入模式与 dg 的 Stage8VF 写回位置，单独验收。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1556#issuecomment-7976800597) · [源码 L22-L33](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/chunk_gated_delta_rule_bwd_finalize/op_kernel/arch35/chunk_gated_delta_rule_bwd_finalize_vector.h#L22-L33) · [源码 L693-L724](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/chunk_gated_delta_rule_bwd_finalize/op_kernel/arch35/chunk_gated_delta_rule_bwd_finalize_vector.h#L693-L724)

## 留观 · KDA BwdV2 的前向缓存差异与反向截断需隔离（2026-12-23）

[flashserve/flash-linear-attention-npu #1569](https://github.com/flashserve/flash-linear-attention-npu/issues/1569)。A5 在相同前向中间量下反向误差明显缩小，dA_log 仍有越限点。beta 改为 FP32 后 dbeta 仍有部分超差。基线显示 dvLocal、dh、dvScan 用 BF16。 需先扣除前向差异，再核实剩余偏差是否超出精度契约。六处反向降精的因果贡献尚待隔离。

固定完全相同的前向缓存，分层隔离 dA_log 与 dbeta 路径和数据类型。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1569#issuecomment-7976595632) · [源码 L537-L554](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/kda/chunk_kda_bwd/op_host/op_api/aclnn_chunk_kda_bwd_v2.cpp#L537-L554)

## 留观 · ChunkBwdDqkwg 的中间写回与相消放大（2026-12-23）

[flashserve/flash-linear-attention-npu #1572](https://github.com/flashserve/flash-linear-attention-npu/issues/1572)。维护者在零均值随机输入的部分相消场景观察到 dg 偏差。源码存在向 GType 的 CAST_RINT。独立接口被弃用。 确认与高精参考有差异，尚未核清设计舍入与真实梯度错误的边界。关闭不代表已修复。

在推荐的融合反向路径复测，固定输入分布和中间写回口径。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1572#issuecomment-7976611679) · [源码 L597-L625](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/chunk_bwd_dqkwg/op_kernel/chunk_bwd_dqkwg_vector.h#L597-L625)

## 留观 · PrepareWyReprBwdFull 低精 KKT 写回与相消（2026-12-23）

[flashserve/flash-linear-attention-npu #1573](https://github.com/flashserve/flash-linear-attention-npu/issues/1573)。A5 在 BF16 且行列相消时观察到 dg 相对高精参考的偏差。源码 TileCopyKKT 使用 kType。独立接口因弃用关闭。 尚未证实额外舍入违反契约，也未证实融合替代算子存在相同故障。

对融合反向接口做 KKT 写回精度单变量试验，比较分阶段参考与梯度影响。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1573#issuecomment-7976617252) · [源码 L390-L426](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd_full/op_kernel/arch35/prepare_wy_repr_bwd_full_cube.h#L390-L426) · [源码 L617-L625](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd_full/op_kernel/arch35/prepare_wy_repr_bwd_full_cube.h#L617-L625)

## 留观 · PrepareWyReprBwd 的 Gate 差值语义与中间舍入混杂（2026-12-23）

[flashserve/flash-linear-attention-npu #1575](https://github.com/flashserve/flash-linear-attention-npu/issues/1575)。部分非单调 g 出现偏差。维护者对齐 Gate 差值后 dg 最大绝差从约 0.5506 降到 0.0073。源码 workspace 按 kType 字宽分配。独立接口因弃用关闭。 对齐后仍有残差，尚不能确定 BF16 workspace 的贡献。

先对齐 Gate 差值与输入约束，再在融合实现复核 dA/KKT 中间精度。 [维护者回复](https://github.com/flashserve/flash-linear-attention-npu/issues/1575#issuecomment-7976622483) · [源码 L382-L432](https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd/op_host/prepare_wy_repr_bwd_tiling_processor.h#L382-L432)

## 留观 · SmoothL1Loss 示例标杆先平方溢出（2026-12-23）

#435 的有限差值 1e20 和 sigma=Inf 触发 FP32 中间值上溢，参考结果由预期 0 变为 NaN。维护者限定为示例。 未证实实际算子测试集复用这段参考。

用高精度参考覆盖有限大差值和无限 sigma。

[ops-test-kit #435](https://gitcode.com/cann/ops-test-kit/issues/435)

## 留观 · 稀疏反向梯度回读中断（2026-12-23）

#701 中 torch.gather.backward 仅开启 sparse_grad 便在 COO 梯度回读时报错。 尚无丢梯度仍通过证据，与 #646 等分别处理。

在相同输入下核对稠密和稀疏梯度的逻辑值与产出数量。

[ops-test-kit #701](https://gitcode.com/cann/ops-test-kit/issues/701)

## 留观 · Qwen3.5 训练精度随 torch_npu 包变化（2026-12-23）

维护者建议改用相应测试版，报告者确认精度恢复。 尚未给出具体算子和缺陷提交。

固定输入与 FLA 版本，仅替换 torch_npu 核对首个偏差。

[flash-linear-attention-npu #21](https://github.com/flashserve/flash-linear-attention-npu/issues/21) · [#21 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/21#issuecomment-4644822791)

## 留观 · 旧版 GDN 训练梯度爆炸（2026-12-23）

用户反馈训练梯度异常，维护者怀疑 torch_npu 包缺少既有修复。 无实际升级对照和首个非有限算子记录，不合并到 #21。

核对版本、前向和反向第一个非有限值。

[flash-linear-attention-npu #105](https://github.com/flashserve/flash-linear-attention-npu/issues/105) · [#105 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/105#issuecomment-4888685802)

## 留观 · GVA 的 dq 与 dk 头数沿用了 value 头（2026-12-23）

PR 纠正 dq、dk 形状并修改接口、测试参考和适配层。 旧调用方是否自行规约、是否静默进入错误训练计算未确认。

比较旧适配层和新实现按 key 头归约后的梯度。

[flash-linear-attention-npu PR #106](https://github.com/flashserve/flash-linear-attention-npu/pull/106)

## 留观 · GVA 的 PrepareWyReprBwdFull 按 key 头而非 value 头读取 dw（2026-12-23）

主线 #111 与 v26.6.0 的 #117 均已合并。两条补丁把 dw 头维校验、Cube 读取偏移和 CPU 标杆同步从 KH 改为 VH。 新旧入口接受的 dw 形状不同。旧版可能直接拒绝 VH，旧调用方能否在合法约定下静默收到错误梯度缺少实例，不能单凭改动认定错算。

令 KH=1、VH=2，给两个 value 头不同的 dw，核验主机校验、每头实际读取和独立参考梯度，另以 KH=VH 对照。

[flash-linear-attention-npu PR #111](https://github.com/flashserve/flash-linear-attention-npu/pull/111) · [flash-linear-attention-npu PR #117](https://github.com/flashserve/flash-linear-attention-npu/pull/117) · [代码 prepare_wy_repr_bwd_full_cube.h#L402-L409](https://github.com/flashserve/flash-linear-attention-npu/blob/854d638b0957c81fbdc4df2c710cd8f1c5060937/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd_full/op_kernel/prepare_wy_repr_bwd_full_cube.h#L402-L409) · [代码 prepare_wy_repr_bwd_full_cube.h#L295-L309](https://github.com/flashserve/flash-linear-attention-npu/blob/b12c19102d309a05099f988fd5a22298714fda0a/fla/ops/ascendc/gdn/chunk_gdn_bwd/prepare_wy_repr_bwd_full/op_kernel/arch35/prepare_wy_repr_bwd_full_cube.h#L295-L309)

## 留观 · DQKWG 的 GVA 分组累加精度与 A5 流水时序（2026-12-23）

两条 PR 均开放。#177 报告 A3 固定种子和端到端测试通过，A5 仅构建。#402 在 A5 的 38 个用例中仍列有稀疏超阈元素，同时更改流水排空和 FP32 累加。 多个 value 头向同一 key 头累加 dq、dk 时反复写回 BF16 可能造成舍入误差。没有给出同一合法输入下仅切换该步骤的失败与恢复对照，无法切分时序影响。

固定各头贡献及种子，分开切换 FP32 累加和同步补丁，对照逐头高精度求和及重复执行稳定性。

[flash-linear-attention-npu PR #177](https://github.com/flashserve/flash-linear-attention-npu/pull/177) · [flash-linear-attention-npu PR #402](https://github.com/flashserve/flash-linear-attention-npu/pull/402)

## 留观 · A5 GDN 定长多批反向出现非有限梯度（2026-12-23）

BF16 BSND，B=4、H=32、T=8192。#191 同时调整 SolveTri 和 FwdH，报告联合回归恢复有限。#194、#195 仅合入 FwdH 部分。 原 #191 已关未合。#486 的直接 FwdH 重建测试通过，但缺少原始中间量，无法锁定独立原因。

回放原始保存量，分别替换 SolveTri、FwdH 和反向入口，记录最先失真的槽位。

[flash-linear-attention-npu #188](https://github.com/flashserve/flash-linear-attention-npu/issues/188) · [flash-linear-attention-npu PR #191](https://github.com/flashserve/flash-linear-attention-npu/pull/191) · [flash-linear-attention-npu PR #192](https://github.com/flashserve/flash-linear-attention-npu/pull/192) · [flash-linear-attention-npu PR #193](https://github.com/flashserve/flash-linear-attention-npu/pull/193) · [flash-linear-attention-npu PR #194](https://github.com/flashserve/flash-linear-attention-npu/pull/194) · [flash-linear-attention-npu PR #195](https://github.com/flashserve/flash-linear-attention-npu/pull/195) · [flash-linear-attention-npu #486](https://github.com/flashserve/flash-linear-attention-npu/issues/486) · [#188 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/188#issuecomment-4942080784)

## 留观 · A2 GDN 长序列 TND 反向非有限（2026-12-23）

v26.6.0、BF16、T=32768、H=8。#233 更换 WY intra 计算链后两种损失下前向和五路梯度均有限。 提案未合入，一起替换多步计算且包括求逆，尚不能排除与 #242 同源。

保留原 cu_seqlens，分别应用 #284 尾块补丁和 WY 公式改动。

[flash-linear-attention-npu #232](https://github.com/flashserve/flash-linear-attention-npu/issues/232) · [flash-linear-attention-npu PR #233](https://github.com/flashserve/flash-linear-attention-npu/pull/233) · [#232 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/232#issuecomment-5028460861)

## 留观 · 多块 DHU 的 FP16 小值误差计数失败（2026-12-23）

原报告 dv2 小值计数异常。维护者在 A2 910B3 同规格未复现。 需统一输入与二进制。

取得原种子、输入和双标杆缓存后分段复检。

[flash-linear-attention-npu #307](https://github.com/flashserve/flash-linear-attention-npu/issues/307) · [#307 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/307#issuecomment-5740094132)

## 留观 · DV Local 精度通过率偏低（2026-12-23）

报告整体通过率约九成，回复建议采用双标杆。 缺少固定失效样本和标杆交叉复核。

对照相同输入下的设备输出与高低精参考。

[flash-linear-attention-npu #308](https://github.com/flashserve/flash-linear-attention-npu/issues/308) · [#308 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/308#issuecomment-5664243163)

## 留观 · DV Local 在 A2 和 A5 的精度复检失败（2026-12-23）

报告提供两架构的精度统计。 未核实头映射、累计门控契约及单点失效机制。

先排除 #305、#456 涉及的测试问题，保留原始样本复测。

[flash-linear-attention-npu #529](https://github.com/flashserve/flash-linear-attention-npu/issues/529)

## 留观 · KDA 反向重算非对齐尾块可能读到前块遗留行（2026-12-23）

#735 的 arch35 改动为不足 64 行的尾块按 16 行对齐补零，同时保存并重算部分 q、k 数据。原始描述仅为模板，未给出复现输入或原错误值，PR 仍开放。 补丁支持尾块数据污染的假设，但不足以独立证明现场错算。与 #873 已有的累加门控读写时序问题不能直接等同。

固定末尾有效行，仅改变前一个完整块的数据，比较尾长 1、15、16、17 时 w、qg、kg 的独立参考。

[flash-linear-attention-npu PR #735](https://github.com/flashserve/flash-linear-attention-npu/pull/735) · [flash-linear-attention-npu #873](https://github.com/flashserve/flash-linear-attention-npu/issues/873)

## 留观 · 融合 GDN 反向少量泛化用例超差（2026-12-23）

原问题关单回复为验证通过。 没有能够锁定算子或参考修正的材料。

补原始种子、设备二进制和失败槽位。

[flash-linear-attention-npu #736](https://github.com/flashserve/flash-linear-attention-npu/issues/736) · [#736 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/736#issuecomment-6077805379)

## 留观 · KDA 融合反向尾块精度及确定性投诉（2026-12-23）

#791 和 #798 已分别合入 main 和 v26.9.1。维护者补充 A2 原 200 例双标杆通过，A5 另有复测请求。 多个独立修改同时生效，现有材料未把特定错误梯度归到某一处改动。

保留 A3、A5 原样本做分步替换，分别核对误差和重复性。

[flash-linear-attention-npu #760](https://github.com/flashserve/flash-linear-attention-npu/issues/760) · [flash-linear-attention-npu PR #791](https://github.com/flashserve/flash-linear-attention-npu/pull/791) · [flash-linear-attention-npu PR #798](https://github.com/flashserve/flash-linear-attention-npu/pull/798) · [flash-linear-attention-npu #820](https://github.com/flashserve/flash-linear-attention-npu/issues/820) · [#760 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/760#issuecomment-6093449343)

## 留观 · GDN Finalize 过早降精使门控残差非零（2026-12-23）

单 token 的 dg 预期为零，A5 报告最大残差 8.60e-5。维护者认可舍入差异，未观察到实际训练影响，#1295 暂按同类处理。 #923 仍开放，当前精度契约及模型影响待定。

按 FP32 点积、BF16 点积进行单变量对照，记录训练影响。

[flash-linear-attention-npu #921](https://github.com/flashserve/flash-linear-attention-npu/issues/921) · [flash-linear-attention-npu PR #923](https://github.com/flashserve/flash-linear-attention-npu/pull/923) · [flash-linear-attention-npu #1295](https://github.com/flashserve/flash-linear-attention-npu/issues/1295) · [#921 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/921#issuecomment-7365276649)

## 留观 · A5 KDA Finalize 的 dq 小值计数超限（2026-12-23）

case192、199 的小值误差计数比为 11 和 15。 维护者指出 #1390 使用另一组判据，不能当作这两个 CT 用例已修复。

复用原始双标杆和两种布局核验。

[flash-linear-attention-npu #963](https://github.com/flashserve/flash-linear-attention-npu/issues/963) · [#963 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/963#issuecomment-7665430132)

## 留观 · A5 重算门控的指数截断与单位不一致（2026-12-23）

#1523 去除 qg/kg 的指数裁剪与 FP16 窄化，修正 exp2 回退路径门控单位。报告修改后 A5 回归通过。 #1523 已关未合，包含多个不同修正。需核对主线原始输入上的独立误差。

分别固定门控打开和关闭场景，按 FP64 指数核实各处误差。

[flash-linear-attention-npu PR #1324](https://github.com/flashserve/flash-linear-attention-npu/pull/1324) · [flash-linear-attention-npu PR #1523](https://github.com/flashserve/flash-linear-attention-npu/pull/1523)

## 留观 · 融合短卷积的 SiLU 梯度中间舍入口径不同（2026-12-23）

拟增加一个保留 BF16 舍入的模式以对齐分开执行的 PyTorch 路径，作者称两项回归原先不通过。 原有模式使用 FP32 中间值。仅凭拆分实现与融合实现不逐位一致无法判定原梯度错误。与极负输入产生 NaN 的 #1550 分开。

在同一输入上比较两种中间类型以及高精度导数，独立检查极值是否有限。

[flash-linear-attention-npu PR #1335](https://github.com/flashserve/flash-linear-attention-npu/pull/1335)

## 留观 · A5 GDN GVA3 梯度统计偏差（2026-12-23）

100 个不同输入的单轮测试通过 95 个，五个失败来自 dg。报告中 dq、dk 也有统计疑点。 缺少需求前基线的同输入结果。

在 2fb57c34 用同一批数据重放，分开核对单轮和置信区间。

[flash-linear-attention-npu #1385](https://github.com/flashserve/flash-linear-attention-npu/issues/1385)

## 留观 · GDN 五路梯度对中间 BF16 舍入敏感（2026-12-23）

A2 的两组长序列中，延后 15 处转换可降低相对 CPU FP64 的五路误差。例如 T=46048 时 d_g 从 0.6333% 降至 0.4701%。 误差下降有 A/B 数据，未见原先超过验收线或训练出现异常的证据。提案尚未合入。

固定正向保存值及精度合同，比较训练曲线与控制变量下的五路误差。

[flash-linear-attention-npu PR #1412](https://github.com/flashserve/flash-linear-attention-npu/pull/1412)

## 留观 · A5 GDN 前向对齐但反向幅值偏大（2026-12-23）

报告者称 Ascend950DT 上前向接近参考，反向多路梯度幅值高出约三到四个数量级。 未核实前向缓存、缩放与反向参数是否逐一对应，未见独立复现。

固定缩放、归一化和保存值，按反向阶段同时对照解析导数与实现。

[flash-linear-attention-npu #1494](https://github.com/flashserve/flash-linear-attention-npu/issues/1494)

## 留观 · A5 GDN Intra 尾块清零和搬入顺序待验证（2026-12-23）

多个方案补充搬入前的同步。#1730 的修复后定向测试默认精度仅 13/24 通过。 未有单一操作前后的数值差异证据，不能从同步检查直接认定实测错算。

同一输入逐块对比修改前后输出，单独核对 dg 的精度判据。

[flash-linear-attention-npu #1601](https://github.com/flashserve/flash-linear-attention-npu/issues/1601) · [flash-linear-attention-npu #1731](https://github.com/flashserve/flash-linear-attention-npu/issues/1731) · [flash-linear-attention-npu PR #1730](https://github.com/flashserve/flash-linear-attention-npu/pull/1730) · [flash-linear-attention-npu PR #1740](https://github.com/flashserve/flash-linear-attention-npu/pull/1740) · [flash-linear-attention-npu PR #1741](https://github.com/flashserve/flash-linear-attention-npu/pull/1741) · [flash-linear-attention-npu PR #1742](https://github.com/flashserve/flash-linear-attention-npu/pull/1742)

## 留观 · A5 反向准备阶段的 dq_raw 累加精度（2026-12-23）

提案将长度 128 的点积分成四段，以 FP32 补偿求和。 提案未附原始失败样本和复测数据，无法确认原路径超过精度约定。

用固定输入比较拆分前后的绝对误差和相对误差，并核对阈值。

[flash-linear-attention-npu PR #1619](https://github.com/flashserve/flash-linear-attention-npu/pull/1619)

## 留观 · GDN 反向 Finalize 的 WY 临时区存在复用次序风险（2026-12-23）

维护补丁在输出转换后补向量屏障。 原文为潜在冲突，未给出可归因的真实梯度错误。

相同输入分别检验屏障前后数值和重复性。

[flash-linear-attention-npu #1674](https://github.com/flashserve/flash-linear-attention-npu/issues/1674) · [flash-linear-attention-npu PR #1631](https://github.com/flashserve/flash-linear-attention-npu/pull/1631) · [flash-linear-attention-npu PR #1671](https://github.com/flashserve/flash-linear-attention-npu/pull/1671) · [#1674 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1674#issuecomment-7829370241)

## 留观 · A3 长序列 KDA 保存路径的 dA 单个种子超差（2026-12-23）

用户报告平均误差比 2.18，阈值 1.5。A2 百种子复测仅原种子超限，汇总 CT 全通过。 #1681 已关闭未合。尚未证实 A3 的系统性偏差。

回到 A3 固定单头输入复核原种子与多种子统计。

[flash-linear-attention-npu #1680](https://github.com/flashserve/flash-linear-attention-npu/issues/1680) · [flash-linear-attention-npu PR #1681](https://github.com/flashserve/flash-linear-attention-npu/pull/1681) · [#1680 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1680#issuecomment-7808468259)

## 留观 · Bailing 微调时 KDA 的 WY 乘法顺序与舍入次数不同（2026-12-23）

A3 的 26.10.0.post1 在 RhsK 上先将 K 与指数因子的乘积降成 BF16，再乘 beta。#1682 提议把两次乘法放在 FP32 中，只在末尾转换一次。 作者称逐层误差有改善，没有给出独立的精度阈值、损失或同一输入的误差表，提案尚未合入。

固定权重与输入，分别只改运算顺序和只去掉中间舍入，测量前向、反向及损失。

[flash-linear-attention-npu #1683](https://github.com/flashserve/flash-linear-attention-npu/issues/1683) · [flash-linear-attention-npu PR #1682](https://github.com/flashserve/flash-linear-attention-npu/pull/1682)

## 留观 · DQKWG 多组组合的四路梯度系统性超差（2026-12-23）

131 条用例都有偏差，维护者答复按日落计划处理。 未给出计算链与标杆差异的独立定位。

优先排除 #1558 造数问题，核验门控和累计尺度。

[flash-linear-attention-npu #1692](https://github.com/flashserve/flash-linear-attention-npu/issues/1692) · [#1692 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1692#issuecomment-7829100041)

## 留观 · PrepareWyReprBwd 的 BF16 dbeta 临界超差（2026-12-23）

报告仅 BF16 的 dbeta 超差，其他槽通过。 未确认是否使用 #1557 指出的存在额外窄化的参考。

在同一组输入上比较修正参考前后的逐槽误差。

[flash-linear-attention-npu #1694](https://github.com/flashserve/flash-linear-attention-npu/issues/1694) · [#1694 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1694#issuecomment-7829097420)

## 留观 · PrepareWyReprBwdFull 的两路梯度批量超差（2026-12-23）

报告 125 条 dbeta、dg 失败，维护者按日落计划处理。 尚未隔离输入分布与参考实现差异。

使用实际训练保存量复查，分离归约相消与参考偏差。

[flash-linear-attention-npu #1695](https://github.com/flashserve/flash-linear-attention-npu/issues/1695) · [#1695 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1695#issuecomment-7829091965)

## 留观 · A5 GDN 反向 Finalize 两个用例精度失败（2026-12-23）

维护者确认现有日志仅显示 case 9、19 整体失败。 缺少逐项指标，不能确认和 #921 同源。

补各输出误差、种子和高低精参考。

[flash-linear-attention-npu #1711](https://github.com/flashserve/flash-linear-attention-npu/issues/1711) · [#1711 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/1711#issuecomment-7935408229)

## 留观 · A5 重算从片上缓冲区过早读取 A_log（2026-12-23）

检测工具报告先写后读的时序风险。修复说明指出 gate 开、exp2 关时会失败。#1717、#1716、#1715 分别合入 main、v26.11.0 和 v26.12.0。 代码已补标量读取前的 MTE2_S 等待，现有报告未给出可核实的错误梯度或运行输出。

用非零 A_log 重放慢路径，同时检查梯度和时序报告。

[flash-linear-attention-npu #1713](https://github.com/flashserve/flash-linear-attention-npu/issues/1713) · [flash-linear-attention-npu PR #1717](https://github.com/flashserve/flash-linear-attention-npu/pull/1717) · [flash-linear-attention-npu PR #1716](https://github.com/flashserve/flash-linear-attention-npu/pull/1716) · [flash-linear-attention-npu PR #1715](https://github.com/flashserve/flash-linear-attention-npu/pull/1715)

## 留观 · 因果卷积反向 FP32 线性累加在相消时放大 db 误差（2026-12-23）

两条 activation=0 的用例中 db 误差比是 6.65 和 6.18，换树形归约后降至 1.00 和 0.40。 与 TRN-1123 的导数 NaN 不同。当前仍可能属于合法归约顺序误差，缺少独立复核。

复查误差阈值、原始输入及更大样本的双标杆统计。

[flash-linear-attention-npu PR #1735](https://github.com/flashserve/flash-linear-attention-npu/pull/1735) · [flash-linear-attention-npu PR #1736](https://github.com/flashserve/flash-linear-attention-npu/pull/1736)

## 留观 · A5 因果卷积反向两条 CT 复检失败（2026-12-23）

两条用例在 200 次复检后仍失败。 没有明确的 PR 引用，不按同名算子直接归入 #1736。

核对失败输出、激活模式、用例编号与输入指纹。

[flash-linear-attention-npu #1739](https://github.com/flashserve/flash-linear-attention-npu/issues/1739)

## 不收录 · 三维网格采样反向空输入可能保留旧输出（2026-12-23）

!2009 已合入针对空张量时非空梯度输出的修订。#1252 提供算子级触发条件。 与二维反向的 Host 早退机制相近。未找到三维调用进入大模型训练的实例，二维 SAM3 报告不足以证明三维路径。

如补到实际大模型调用栈和合法空网格回归，再复核关联。

[ops-cv #1252](https://gitcode.com/cann/ops-cv/issues/1252) · [ops-cv !2009](https://gitcode.com/cann/ops-cv/merge_requests/2009)

## 不收录 · 强化学习训练在 FwdH 工作区查询阶段失败（2026-12-23）

#272 跟进记录显示属性索引超出运行时可用数量，A2 对照未复现原场景。未见计算完成后的错误梯度。 调用在前向工作区查询阶段中止。维护者建议核对实际加载的 tiling 和 OPP 版本，尚不能确定同一环境下的唯一原因。

核对实际加载的接口、属性数量和分支，先确认能运行到反向。

[flash-linear-attention-npu #272](https://github.com/flashserve/flash-linear-attention-npu/issues/272) · [#272 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/272#issuecomment-5190212934)

## 不收录 · CausalConv1dBwd 的 ctypes 参数表缺少可选输出（2026-12-23）

#289 及合并补丁 #292 显示 GetWorkspaceSize 漏掉 dh0OutOptional，后续参数错位，抛出 ctypes.ArgumentError。 错误在内核启动前显式触发，不能据此认定反向计算发生静默数值偏差。

按声明顺序校验 ctypes 参数表并覆盖有无 dh0 两种调用。

[flash-linear-attention-npu #289](https://github.com/flashserve/flash-linear-attention-npu/issues/289) · [flash-linear-attention-npu PR #292](https://github.com/flashserve/flash-linear-attention-npu/pull/292)

## 不收录 · 原始 DHU 状态形状报告包含超出支持范围的维度（2026-12-23）

#312 的原始复现包含 V=20。#393 同时提出状态形状和非空 dht 初始化的修改。 该形状超出提案说明的支持范围。非空末态梯度的独立证据归入 #924。

在 K=V=128 下固定其他输入，分别传空、零和非零 dht，核对 dh、dh0、dv2 以及 CPU 标杆是否参与该输入。

[flash-linear-attention-npu #312](https://github.com/flashserve/flash-linear-attention-npu/issues/312) · [flash-linear-attention-npu PR #393](https://github.com/flashserve/flash-linear-attention-npu/pull/393)

## 不收录 · A5 DQKWG 性能优化未提供独立精度退化样例（2026-12-23）

#409 和 #420 标题提及精度，正文引用 #408 的性能提升目标。补丁涉及大量流水与测试调整，未给出能定位的原错值。 仅凭标题和改动规模无法确认独立梯度错误或认定解决了 #177、#402 的问题。

若补充固定输入的实测失败和对应修复，可回查 DQKWG 分组累加。

[flash-linear-attention-npu #408](https://github.com/flashserve/flash-linear-attention-npu/issues/408) · [flash-linear-attention-npu PR #409](https://github.com/flashserve/flash-linear-attention-npu/pull/409) · [flash-linear-attention-npu PR #420](https://github.com/flashserve/flash-linear-attention-npu/pull/420)

## 不收录 · DFX 列表参数和顺序不一致（2026-12-23）

PR 补齐四个接口的参数并纠正其他接口顺序，原单没有计算复现。 没有同键异值调用错算的证据，不能据同类宏遗漏并入 TRN-1124。

保留记录，出现真实计算结果异常时复核。

[flash-linear-attention-npu #445](https://github.com/flashserve/flash-linear-attention-npu/issues/445) · [flash-linear-attention-npu PR #464](https://github.com/flashserve/flash-linear-attention-npu/pull/464) · [#445 讨论](https://github.com/flashserve/flash-linear-attention-npu/issues/445#issuecomment-5538891838)

## 不收录 · KDA 反向长序列容量限制与短尾策略验证（2026-12-23）

#508 反映 packed 超过 1024 块时工作区查询返回 561103。#849 跟踪分支修复后的短尾性能和超长工作区边界验证。 两条都不构成运行成功后的梯度超差证据。#569 的状态更新精度问题已另列。

区分 1024 和 1025 个完整块，先验证工作区分配能否成功，再统计真实执行的数值结果。

[flash-linear-attention-npu #508](https://github.com/flashserve/flash-linear-attention-npu/issues/508) · [flash-linear-attention-npu #849](https://github.com/flashserve/flash-linear-attention-npu/issues/849) · [flash-linear-attention-npu PR #699](https://github.com/flashserve/flash-linear-attention-npu/pull/699) · [flash-linear-attention-npu PR #843](https://github.com/flashserve/flash-linear-attention-npu/pull/843)

## 不收录 · A6 的 GDN 反向扩充 BSND 和 TND 布局（2026-12-23）

旧入口在 Host 拒绝这两类布局。补丁同时调整跨 token 的地址和行距，随后放开入口。 原入口提前拒绝了请求，未证实可运行的既有路径返回错误数值。

对新布局用逐头参考核对跨步读写。

[flash-linear-attention-npu PR #1529](https://github.com/flashserve/flash-linear-attention-npu/pull/1529)
