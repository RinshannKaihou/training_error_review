# LLM 训练故障模式编目（结构化视图）

> 本文件由 `python3 tools/catalog_tool.py build` 从 `catalog/entries/*.yaml` 生成，**不要手改**。
> 字段说明见 `catalog/SCHEMA.md`，受控词表见 `catalog/vocab.yaml`。

共 1199 条；状态：active 1132、merged 4、pending_audit 31、retired 32

| 原因子系统 | 条数 |
|---|---|
| 硬件 | 9 |
| 算子/内核 | 438 |
| 编译器 | 91 |
| 运行时/执行 | 23 |
| 集合通信 | 26 |
| 并行切分 | 47 |
| KV缓存 | 2 |
| 调度/服务 | 2 |
| 输出解析 | 2 |
| 解码/采样 | 4 |
| 量化 | 56 |
| 位置编码 | 16 |
| 分词/模板 | 19 |
| 模型定义 | 22 |
| 权重/检查点 | 60 |
| 数据管线 | 54 |
| 优化器 | 62 |
| 损失计算 | 44 |
| MoE路由 | 38 |
| 重计算/卸载 | 24 |
| RL训练回路 | 130 |
| 观测/评测 | 24 |
| 配置/参数 | 4 |
| 构建/发布 | 1 |
| 待定 | 1 |

## 硬件

### TRN-0001 `training_sdc_unhealthy_node_optima_shift` 训练 SDC：不健康节点把模型推向另一局部最优

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.01

- **原因对象**：硬件 / 硬件 / 生产集群不健康节点的计算单元
- **原因行为**：被自动化清扫出的不健康节点仍在跑训练，其静默数据损坏扰动子模块计算与单次 optimizer step，且故障往往不在矩阵乘单元。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 Xid、无 NaN 也能训下去，权重轨迹分叉进入另一局部最优，最终 ckpt 与健康节点同配置不同权重；部分节点打出 loss spike，微调阶段可见不同幅度 spike；ABFT 对 GEMM 的覆盖大多失败。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2502.12340

### TRN-0002 `llama3_sdc_job_interrupt_fraction` Llama 3 预训练 GPU SDC 占意外中断 1.4%

`统计` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.02

- **原因对象**：硬件 / 硬件 / GPU 计算硅
- **原因行为**：GPU 发生静默数据损坏（SDC）；约 78% 的意外中断归因于确认或疑似的硬件问题。
- **影响对象**：可用性/进度；梯度（报错）
- **影响详情**：16K GPU Llama 3 预训练 54 天：466 次 job 中断中 419 次意外，其中 GPU SDC 单独记 6 次（占意外中断 1.4%）；集群层表现为未计划中断，未被抓住的同类事件会以坏梯度/坏权重进入后续 step。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2407.21783

### TRN-0003 `fleet_sdc_cpu_base_rate` 大规模 CPU fleet 静默计算错误基率约 1/1000 器件

`统计` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.03

- **原因对象**：硬件 / 硬件 / fleet 中的缺陷 CPU 器件
- **原因行为**：超大规模 CPU fleet 中部分器件产生静默计算错误，实测基率约 1/1000 器件，远高于宇宙线软错误；并非 LLM 特有机制。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：单 step 几乎看不见，长跑中以极低频率污染一次更新；检测须在 fleet/设备尺度进行，而非 per-step 语义探针。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2102.11245

### TRN-0004 `gemini_weekly_sdc_cadence` Gemini 训练中 SDC 约每 1–2 周发生一次

`统计` · `active` · `pretrain` · `documented` · `var` · 发现 2026-08-17 · 旧号 HW.04

- **原因对象**：硬件 / 硬件 / 大规模训练集群加速器
- **原因行为**：大规模训练中硬件静默数据损坏反复发生：公开转述 Gemini 训练约每 1–2 周一次，与 Llama 3 的 54 天 6 次同量级。
- **影响对象**：训练轨迹；训练信号（不可复现）
- **影响详情**：长跑中周期性出现无法短时复现的轨迹异常或 NaN；停机诊断时窗口往往已错过故障器件。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2502.12340
- **关联**：var:TRN-0002

### TRN-0005 `training_sdc_checkpoint_inherit` 训练期 SDC 坏更新被发布检查点继承

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.05

- **原因对象**：硬件 / 硬件 / 训练期加速器计算
- **原因行为**：训练期一次静默坏更新（SDC）未被发现，进入发布检查点。
- **影响对象**：模型权重；输出内容（质量退化）
- **影响详情**：之后任何 serving 前向都是干净的，但发布模型 perplexity 略差、偶发更糟答案；单模型自参照监控原理上看不见，需干净参照 ckpt 做流形对比。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2502.12340；https://arxiv.org/abs/2604.00726
- **关联**：cross:INF-0006

### TRN-0006 `llm_prism_permanent_gpu_fault` LLM-PRISM：GPU 永久性故障在训练中转为 SDC

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.06

- **原因对象**：硬件 / 硬件 / GPU 永久性故障器件
- **原因行为**：GPU 存在永久性故障（非单次 SEU），故障器件在每个 step 都执行同一类错误计算；研究以 RTL 级仿真随机注入刻画哪些层/位/算子会把它变成 SDC。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：比瞬态 SDC 更容易把权重推离正常轨迹，也更容易被重复模式抓到。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2604.10390

### TRN-0007 `scout_pretrain_consensus_outlier` SCOUT：用 DP 副本共识离群检测定位故障 rank

`方法` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 HW.07

- **原因对象**：硬件 / 硬件 / 数据并行副本所在故障设备
- **原因行为**：预训练中某数据并行副本所在设备发生故障，该副本的计算被污染。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：被污染的 DP 副本在共识统计上离群；若无副本间对照，故障会均进 AllReduce 后成为共识错误梯度，只能等 loss 炸掉才暴露。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2608.11034

### TRN-0008 `sdc_forward_qk_backward_grad_exponent` TrainSDC：前向 Q/K 路径与反向梯度指数的 SDC 易损性

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-02 · 旧号 HW.08

- **原因对象**：硬件 / 硬件 / 加速器计算（Q/K 路径、反向梯度）
- **原因行为**：瞬态 SDC 落在前向 Q/K 路径时产生持续性训练偏差而非局部噪声；反向易损性主要由梯度指数分布尾部支配，与计算位置基本无关。
- **影响对象**：训练轨迹；隐状态；梯度（静默错误）
- **影响详情**：单次瞬态 SDC 是否演化为轨迹级偏差由落点决定：Q/K 路径、大梯度指数位的故障无 Xid、无 NaN 地把训练推离原轨迹；对计算接口均匀设防的 ABFT 类方案对这两类热点覆盖差。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2608.30769

### TRN-0009 `fp_sketch_post_hoc_gemm_sdc_localization` FP-Sketch：免改 kernel 的 GEMM SDC 事后检出与定位

`方法` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-19 · 旧号 HW.09

- **原因对象**：硬件 / 硬件 / tensor core GEMM（半精度操作数）
- **原因行为**：半精度（fp16/bf16）操作数、FP32 累加的 tensor core GEMM 发生 SDC，输出中出现损坏条目。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：坏 GEMM 输出无报错地进入梯度，未设防时可把训练推入另一局部最优（HW.01）；FP-Sketch 在未修改的 GEMM 之后每次调用都能检出损坏，并给出损坏条目的坐标与幅度。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.19758

## 算子/内核

### TRN-0012 `fp_reduction_order_training_nondeterminism` 浮点归约顺序随 batch/tile 变化致训练梯度不可复现

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 NUM.03

- **原因对象**：算子/内核 / 通用 / GEMM/归约 kernel 的归约树
- **原因行为**：浮点加法非结合，归约树随 batch/tile 变化，同一输入两次 backward 得不到 bitwise 一致的梯度。
- **影响对象**：训练信号；梯度（不可复现）
- **影响详情**：同 seed 重跑曲线漂移；做 A/B、重算 oracle 或 RL 的 π_old 时成为正确性故障，trainer 重算的 logprob 与 rollout 对不齐。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6521；https://arxiv.org/abs/2611.37869

### TRN-0040 `hybridep_intermittent_bad_gradients` HybridEP 梯度范数间歇放大/NaN，疑 GEMM 与 NCCL 并发

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-17 · 旧号 PAR.12

- **原因对象**：算子/内核 / cuda / cublasLt GEMM 与 NCCL 异流并发
- **原因行为**：BF16 GEMM（beta=0）与 NCCL all-gather/reduce-scatter 异流并发时，本应覆写的输出元素残留预填旧值；根因尚未最终定位，已提交 NVIDIA 内部 bug。
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：MFSDP v2+HybridEP+专家 optimizer sharding 下梯度范数间歇放大或 NaN（3254.10@step2）；clip 关时日志打印 grad norm 0，需 PRE_OPT 仪器才可见；对插桩敏感，换 alltoall dispatcher 健康。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7400；https://nvbugspro.nvidia.com/bug/6798870；https://github.com/NVIDIA/Megatron-LM/issues/7232

### TRN-0091 `swa_branch_overwrites_caller_attention_mask` Megatron 融合 softmax 的 SWA 分支覆写调用方 mask

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-03 · 旧号 DATA.09

- **原因对象**：算子/内核 / megatron-lm / 融合 softmax 的 SWA 分支
- **原因行为**：forward_torch_softmax 的 sliding-window 分支无条件用滑窗因果 mask 覆写调用方传入的 mask；相邻 plain-causal 分支有 mask is None 守卫，SWA 分支没有。
- **影响对象**：跨请求/跨样本数据；数值结果（静默错误）
- **影响详情**：SWA 层走 torch fallback（未开 softmax 融合）时，padding mask（mbs>1）或 packing 文档 mask 被丢弃，pad/跨文档 token 参与注意力；无异常无警告，loss 被静默污染，仅部分层出错。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7039

### TRN-0132 `fa_backward_mantissa_truncation` FA backward 对 O/dO 尾数截断致梯度系统性偏移

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-08-17 · 旧号 KER.01

- **原因对象**：算子/内核 / 待定 / FA backward 保存的 O 与 dO
- **原因行为**：在 FlashAttention backward 里对保存的 O 和/或 dO 做尾数截断（bitshift）或就近舍入（round2nearest），污染 softmax_d = rowsum(dO⊙O)，前向保持干净。
- **影响对象**：梯度；训练轨迹（质量退化）
- **影响详情**：dq/dk/dv 系统性偏移但不出 NaN；QK 谱先升后塌、realized_var 抬升、MoE per_token_entropy 先塌，之后才出现 grad norm 或 loss spike；本实验室作为低精度注意力的可控阳性注入。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：`opensource_training_megatron` `fault_injected_attention.py` / `fault_injection.py`；

### TRN-0133 `fa_backward_dual_site_O_and_dO` FA backward 的 O 与 dO 是两个不同注入点

`故障` · `active` · `pretrain` · `verified` · `var` · 发现 2026-08-17 · 旧号 KER.02

- **原因对象**：算子/内核 / 通用 / FA backward O 与 dO 注入点
- **原因行为**：同一 FA backward kernel 上 O 与 dO 两处低精度注入机制不同：O 经 softmax_d 间接污染梯度，dO 直接进入 backward GEMM；bitshift 与 round2nearest 环境变量互斥。
- **影响对象**：梯度；训练轨迹（质量退化）
- **影响详情**：同样剂量下 O 与 dO 两个注入点的谱与鞅时钟曲线不同，对照实验不声明注入点则结果不可比。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：同 KER.01；
- **关联**：var:TRN-0132

### TRN-0141 `dsa_cudnn_packed_cp_wrong_values_flaky_masked` DSA cuDNN packed+CP 错值被 flaky 掩盖

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-09 · 旧号 KER.10

- **原因对象**：算子/内核 / megatron-lm / DSA cuDNN 路径 THD+CP；观测/评测 / megatron-lm / DSA parity 单测 flaky 标记
- **原因行为**：DSA cuDNN real-kernel 路径在 packed-THD + CP>1 下 top-k 索引整体错位、融合输出错值，根因分层未定；对应单测自 #5099 起带 flaky 标记，掩盖了真实数值失败。
- **影响对象**：数值结果；测试判定（静默错误）
- **影响详情**：张量全部有限、训练不崩，单测中 top-k 索引 8/8 全错、输出与参考 cosine 仅 0.365，CI 因 flaky 标记永远报绿；GB200/SM100 上 packed+CP 配置触发，生产形状 loss 暂未见差异，中招形状未定位。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7105；https://github.com/NVIDIA/Megatron-LM/issues/7463

### TRN-0143 `cudnn_sdpa_backward_padded_tile_scores_zero` cuDNN SDPA 反向 padding 半区计 0 分致 dQ NaN

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-13 · 旧号 KER.12

- **原因对象**：算子/内核 / cudnn / cuDNN SDPA bwd padding 半区
- **原因行为**：cuDNN SDPA backward 在显式 mask、L%128==64 且有 lse<−88.7 的行时，把末个 key tile 的 padding 半区打 0 分而非 −inf，exp 溢出后 inf×0 得 NaN 进 dQ。
- **影响对象**：梯度（数值异常）
- **影响详情**：DPO/KTO 带 padding mask（全 True 也触发）约 60 步内 grad_norm 永久 NaN；lse 未过阈时 dQ 带有限错值而静默；前向正确，换 EFFICIENT/MATH 后端或 is_causal=True 则干净。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7181

### TRN-0147 `triton_int32_offset_wraparound_oob_rw` DeepSpeed Triton int32 偏移回绕为负致越界读写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-19 · 旧号 KER.16

- **原因对象**：算子/内核 / deepspeed / swiglu/AutoEP Triton 偏移
- **原因行为**：swiglu 与 AutoEP fused kernel 用 int32 算元素偏移，元素数超 2^31 时回绕为负；掩码 offsets<n_elements 不拒绝负偏移，kernel 对张量起始前的内存 load/store。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：元素数 >2^31（bf16 即 >4 GiB 张量，MoE 大 hidden 或长序列可达）时触发；本报告 repro 表现为 CUDA illegal memory access，若负偏移落在合法映射区则静默写坏别的张量、读取侧把垃圾当梯度。现有单测规模过小未覆盖。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8590
- **关联**：var:TRN-0140

### TRN-0248 `veomni_chunked_logprob_backward_drops_decoder_grads` VeOmni 分块 log-prob 反向静默丢失 decoder 梯度

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-10 · 旧号 RL-RO.26

- **原因对象**：算子/内核 / verl / VeOmni 分块 log-prob 反向
- **原因行为**：chunked log-prob backward 从保存的 reshaped hidden states 读 requires_grad 决定梯度流，别名张量的梯度标志未跟随 ctx.needs_input_grad。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：仅 VeOmni 0.1.11 下触发，无 crash；RL 打分阶段 decoder 参数拿不到（部分）梯度，表征学习静默退化，loss 与指标正常。仅 CPU 回归闭合，CUDA 与分布式 FSDP2 路径未验证。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/8108

### TRN-0271 `index_put_v2_stride_u32_overflow` IndexPutV2 大 stride 偏移 uint32 溢出写错地址

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-15

- **原因对象**：算子/内核 / cann / IndexPutV2 偏移计算整型宽度
- **原因行为**：非连续（大 stride）目标张量上索引偏移以 uint32 计算：idx×stride ≥ 2^32 时回绕，写入落到 (idx×stride) mod 2^32 的错误地址。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend 950DT、CANN 9.2.0：uint8 大张量切片视图（stride(0)=228352 > size(1)=16896）view[18816]=0x5A，期望写行 18816，实际写在行 7/偏移 105472；数据布局静默破坏，无报错。
- **改进措施**：检测 写入后读回校验目标位置；触发条件为非连续大张量 + 越界乘积超 2^32，可静态排查 stride×max_idx。；修复 待定（issue 未附修复 MR，未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/6523
- **关联**：var:TRN-0147

### TRN-0273 `fa_grad_sink_dsink_uninitialized` NPU FA 反向 sink 场景 dsink 工作区未清零致梯度爆炸

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：算子/内核 / cann / FA 反向 dsink 工作区清零
- **原因行为**：FlashAttentionScoreGrad 的 dsink 工作区仅在 IS_ATTEN_MASK 或 IS_TND 模板清零；causal 等稀疏无 mask 模式对应槽位永不写入，post 阶段累加读未初始化内存。
- **影响对象**：梯度（数值异常）
- **影响详情**：带可学习 sink 的网络用 causal 注意力（无 attenMask 张量、BNSD/BSH）训练若干 step 后，sink 参数被垃圾梯度更新、随后全网梯度爆炸；去掉 sink 输入或换无条件清零实现（arch22）训练稳定。
- **改进措施**：检测 对 dsink 输出与 -Σ(P·dP)·P_sink 参考对账；训练期监控 sink 参数值与梯度范数突变。；修复 修复 MR !13822（open 未合入、未发布）：sink 使能即无条件清零 dsink 工作区，与 arch22 实现对齐。https://gitcode.com/cann/ops-transformer/merge_requests/13822
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6148；https://gitcode.com/cann/ops-transformer/merge_requests/13822

### TRN-0275 `aclnn_empty_input_early_return_unwritten` aclnn 空输入早退不写非空出参返回脏数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：算子/内核 / cann / aclnn 空张量早退分支
- **原因行为**：aclnn 两段式接口早退条件覆盖输入空×出参非空组合：不写出参即返回 ACLNN_SUCCESS；CheckShape 未绑定出参空性随输入联动。
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：pad 系反向/UnfoldGrad 的 gradInput、Multinomial 的 out、MedianDim 输出、DynamicQuant 的 scaleOut 残留未初始化内存（实测哨兵/NaN），接口返回成功无报错。
- **改进措施**：检测 出参预填哨兵值做 round-trip 校验；PyTorch 参考语义为空 grad_output 回全零，可对账。；修复 待定：同机理先例 ops-math #3360（aclnnCdistBackward）已闭环；本批 #3553/#3560/#6582/#6605 暂未见已合入修复（各 issue 关联 MR 状态未逐一核实）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3553；https://gitcode.com/cann/ops-math/issues/3560；https://gitcode.com/cann/ops-nn/issues/6582；https://gitcode.com/cann/ops-nn/issues/6605；https://gitcode.com/cann/ops-math/merge_requests/6366；https://gitcode.com/cann/ops-nn/issues/7246；https://gitcode.com/cann/ops-math/issues/3840；https://gitcode.com/cann/ops-math/issues/3841；https://gitcode.com/cann/ops-math/issues/3838；https://gitcode.com/cann/ops-math/issues/3846；https://gitcode.com/cann/ops-nn/issues/12341；https://gitcode.com/cann/ops-nn/merge_requests/21061
- **关联**：cross:INF-1794；cross:INF-1478

### TRN-0276 `add_rms_norm_gamma_mul_order_overflow` Ascend 950 AddRmsNorm 先乘 gamma 致 FP32 溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：算子/内核 / cann / AddRmsNorm trans 模板乘法顺序
- **原因行为**：Ascend 950 regbase 的 AddRmsNorm/InplaceAddRmsNorm trans 模板按 (x1+x2)*gamma*rstd 计算，先乘 gamma 可使 FP32 中间结果提前超范围，输出 Inf。
- **影响对象**：数值结果（数值异常）
- **影响详情**：输入与 gamma 均有限、归一化结果也应有限时输出 Inf：x1=2^32、gamma=2^100 期望 2^100 实得 Inf；24 条 trans 溢出用例修复前全 FAIL、修复后全 PASS。
- **改进措施**：检测 对 AddRmsNorm 输出做有限性抽检；固定输入回归用例（x1=2^32、gamma=2^100）。；修复 修复 MR !11953 已合入（2026-10-15 批次快照确认 merged），issue #6679 已 closed：先以 FP32 计算 xSum*rstd 再乘 gamma，两次乘法间不转回低精度；两算子 arch35 ST CSV 各加固定输入回归用例。https://gitcode.com/cann/ops-nn/merge_requests/11953
- **来源**：https://gitcode.com/cann/ops-nn/issues/6679；https://gitcode.com/cann/ops-nn/merge_requests/11953

### TRN-0279 `torch_npu_oob_index_silent_wrong` torch_npu 索引/损失算子越界输入静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：算子/内核 / torch_npu / gather/scatter/CE 越界校验缺失
- **原因行为**：torch_npu 对 gather/scatter/index_put/cross_entropy/nll_loss 缺 host 越界校验：越界读拿垃圾、越界写被丢弃，无异常；CPU/CUDA 会 raise。
- **影响对象**：数值结果（静默错误）
- **影响详情**：A3 真机确定性复现：cross_entropy 越界 target 返回数值不报错；gather 越界返回垃圾；scatter_ 越界写被静默丢弃。数据侧 bug 被无声吞掉。
- **改进措施**：检测 训练前对 index/target 做范围断言；与 CPU 参考实现对账。；修复 待定（F.embedding、Tensor.select 越界在 NPU 仍会 raise，说明该校验可实现；issue 建议 host 端补齐对齐 CPU/CUDA 语义，未见修复 MR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5296
- **关联**：cross:INF-1378

### TRN-0282 `add_rms_norm_tiling_mode_bypass_silent` AddRmsNorm tiling 不拦 PRE/POST 模式静默算错越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：算子/内核 / cann / AddRmsNorm tiling 分派校验
- **原因行为**：Ascend 950 regbase 仅支持普通模式，aclnn 层已拦截但 tiling 层分派时不校验 norm_key：绕过 aclnn 的路径（GE 直构/TTK 直调）传 PRE/POST 形态不被拒。
- **影响对象**：数值结果（静默错误）
- **影响详情**：regbase tiling 未剥离 PRE/POST 模式 gamma 前导 1，numRow 少算（(B,S,H) 只算 B 行），输出大半为未初始化内存；kernel 无条件写 rstd/xOut 越界写；全程不报错。aclnn 公开接口与 A2/A3 不受影响。
- **改进措施**：检测 TTK/GE 直调路径下对输出与参考对账；PR #11564 反例 UT（pre/post_mode_rejected）可作探针。；修复 已修复：PR #11564（merged）tiling 层拒绝 PRE/POST 模式返回 GRAPH_FAILED，修复后 ophost UT 30/30、opapi UT 18/18、950+910b 定向 CI 全过。https://gitcode.com/cann/ops-nn/pull/11564
- **来源**：https://gitcode.com/cann/ops-nn/issues/6482；https://gitcode.com/cann/ops-nn/pull/11564
- **关联**：cross:INF-1382

### TRN-0283 `silu_grad_exp_intermediate_overflow_flag` SiluGrad 指数中间溢出置硬件溢出标志，AMP 持续跳过更新

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：算子/内核 / cann / SiluGrad sigmoid 实现的中间指数
- **原因行为**：SiluGrad 各浮点及混合类型路径直接计算 exp(-x)，大负有限输入的中间指数超出 FP32 有限范围产生溢出并置硬件浮点状态；FP16/BF16 转 FP32 路径同样存在。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：输入与最终梯度均有限的正常训练 step 被浮点状态检测判为 overflow，AMP 持续跳过参数更新；输出值本身可能仍正确，无 NaN 无报错。
- **改进措施**：检测 观察 AMP 每步跳过率与 loss 长期不动；固定 x=-100/-109 等梯度用例检查硬件溢出标志。；修复 修复 MR !12059（open 未合入）：sigmoid 改用非正指数稳定形式 exp(min(x,0))/(1+exp(-|x|))；CANN 9.1.0-beta.1 + Ascend910B1 显式饱和模式下三种 dtype 有限梯度用例溢出标志 true→false。https://gitcode.com/cann/ops-nn/merge_requests/12059
- **来源**：https://gitcode.com/cann/ops-nn/issues/6737；https://gitcode.com/cann/ops-nn/merge_requests/12059；https://gitcode.com/cann/ops-nn/issues/12652

### TRN-0284 `matmulv3_mode4_uninit_k_tail_nan_pollution` MatMulV3 mode4 读同 stream 前序残留 NaN 污染输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：算子/内核 / cann / MatMulV3 A 尾部
- **原因行为**：FORCE_GRP_ACC_FOR_FP32（mode4）下 A 的 K 尾部未被输入覆盖的加载区不初始化也不屏蔽，NaN×0=NaN 把残留 NaN 扩散进整块归约；mode0 不受影响。
- **影响对象**：数值结果；训练轨迹（数值异常）
- **影响详情**：输入矩阵全部有限且逐位不变时输出 16/16 NaN；训练中同 stream 任意前序 NaN fill 可让后续正常 matmul 间歇性全 NaN，随内存历史变化，难以稳定复现。
- **改进措施**：检测 输入有限性检查无法发现（输入本就有限）；对 matmul 输出抽查非有限值；用零历史 vs NaN 历史对照定位；issue 附常量矩阵脚本在原安装包 10/10 触发。；修复 待定（issue open；最强根因判断为 TO_MUL 路径 A 的 K 尾部未初始化，参考实现仅增加 A 清零后 5/5 恢复正确，维护方未回应；正确修法应为初始化或屏蔽尾部而非只补零乘法侧）
- **来源**：https://gitcode.com/cann/ops-nn/issues/6698
- **关联**：cross:INF-1397

### TRN-0291 `hinge_loss_grad_boundary_gate_decay` HingeLossGrad hinge 边界附近正梯度被错误缩小

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：算子/内核 / cann / epsilon 平滑门函数
- **原因行为**：kernel 把 margin>0 门函数实现为 (margin+|margin|)/(2*(|margin|+1e-7))，margin 为很小正数时系数<1，有效梯度被错误衰减；文档/注释/golden 均定义为严格阈值。
- **影响对象**：梯度（静默错误）
- **影响详情**：预测值紧邻 hinge 边界且 margin 为极小正数（如 5.96e-8）时，梯度幅值被静默压低，最严重约 0.37 倍，更新方向对但步长错；无报错无 NaN，边界样本学习偏慢、收敛质量受损；远离边界样本无差异。
- **改进措施**：检测 对紧邻边界的 margin（nextafter(1,0) 等）构造梯度对照用例。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12150（2026-10-17 open）：Compares(GT)+Select 硬阈值替代软门，float32 与 fp16/bf16 路径都改；910B1 三 dtype UT 全绿，未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/6730；https://gitcode.com/cann/ops-nn/merge_requests/12150

### TRN-0296 `conv3d_backprop_filter_uint_underflow_oob_write` conv3d 反向 uint 下溢回绕致 Fixpipe 越界写

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：算子/内核 / cann / baseNIter 无符号下溢
- **原因行为**：baseNIter 在 c1hkwk+head_<hwK_ 时 uint64 下溢回绕（≈2.05e18），j 循环越界写 L0C/GM；host 侧 3D DW L1 估算另有 int64→int32 截断致分支选路错误。
- **影响对象**：数值结果；可用性/进度（报错）
- **影响详情**：Ascend 950 特定形状输入必现：3D 卷积反向 tail 块 c1hkwk+head_<hwK_ 时 Fixpipe 循环越界写 L0C/GM，后续算子读到损坏数据或设备崩溃，报错点远离根因；大 shape 下 host 侧 L1 超限判断失真致 tiling 分支选错，症状混杂。
- **改进措施**：检测 conv3d 反向后校验输出与相邻内存；触发面为特定 tail 块形状组合。；修复 修复 MR !12006 状态 closed（2026-10-16 关闭，非 merged，原因未核实；issue #6706 仍 open）：复用 117-119 行条件保护写法替换 :182/:241 两处；host 侧统一 int64_t/uint64_t。https://gitcode.com/cann/ops-nn/merge_requests/12006
- **来源**：https://gitcode.com/cann/ops-nn/issues/6706；https://gitcode.com/cann/ops-nn/merge_requests/12006

### TRN-0297 `radix_top_k_ws_sync_missing_int64_overflow` RadixTopK WS 变体 V→MTE3 失同步与 int64 索引越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：算子/内核 / cann / radix_top_k WS 同步与索引
- **原因行为**：V写tileTopK、MTE3读同块UB，原SToMTE3Sync覆盖不到V→MTE3，可读旧值；i64多段且tileNum_超UB上限，无符号下溢越出6144元素缓冲区；跨核前缀和可超2^31而累加器int32；UT未测int64主路径
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B/910_93上，超大sortLen（>2^31，约21亿元素）的int64 topk（MoE大词表/超长序列采样）输出k配额错乱（少选/多选）、索引越界写破坏相邻内存或跨核前缀和溢出错值，均无报错；普通规模正常，仅int64大shape且K配额需末轮边界补齐时触发。
- **改进措施**：检测 对 topk 输出做配额/去重校验；触发面为 sortLen>2^31 或 K 需末轮边界补齐的大 shape。；修复 修复 MR !6396 已 merged（2026-10-16，批次快照核实）；issue #3604 已 closed。VToMTE3Sync 替换、CreateVecIndex4TopK 前置防御、ComputeCumSumPrev 统一 int64、static_assert、host UT 补 bit3 编码。https://gitcode.com/cann/ops-math/merge_requests/6396
- **来源**：https://gitcode.com/cann/ops-math/issues/3604；https://gitcode.com/cann/ops-math/merge_requests/6396

### TRN-0300 `ragged_bincount_deterministic_switch_ignored` RaggedBinCount 显式确定性开关未生效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：算子/内核 / cann / RaggedBinCount 确定性 tiling
- **原因行为**：host tiling 未消费 GE 确定性选项：非二值加权场景显式开启 ge.deterministic=1 后仍可能走浮点 atomic 累加。
- **影响对象**：数值结果（不可复现）
- **影响详情**：Ascend 950 非二值加权 RaggedBinCount 显式开启 ge.deterministic=1 后，本地以同一冻结输入重复执行，输出位模式仍不同（3 次 MD5 不一致），无报错。
- **改进措施**：检测 冻结输入重复执行 3+ 次比较输出 MD5；GEIR 显式 --pc=1 --dl=1；修复 修复 MR !6428（open，多轮受测）：非二值输出加确定性 key 8/9，固定线程扫描/固定分块固定顺序合并/有界精确整数直方图+RNE 舍入；本地冻结输入各 10 次 MD5 一致、A100 三方 200/200、ST36；线上 CI 仍在跑（run5154 ABI 问题已修）。issue #3626 附完整回归账本。https://gitcode.com/cann/ops-math/merge_requests/6428
- **来源**：https://gitcode.com/cann/ops-math/issues/3626；https://gitcode.com/cann/ops-math/merge_requests/6428

### TRN-0301 `scatteraddwithsorted_fp32_missing_sync_stale_row` ScatterAddWithSorted FP32 缺向量同步偶发混入前行累加

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：算子/内核 / cann / ScatterAddWithSorted FP32
- **原因行为**：FP32 路径初始化累加缓存后缺少向量流水同步，当前行可读到前一行残留值，相同输入重复执行 scatter_add_ 偶发错果
- **影响对象**：数值结果（不可复现）
- **影响详情**：910B3/CANN 9.1.0 上 FP32 scatter_add_ 使用行广播索引（由一维 expand 得 stride [1,0]）时，相同输入重复执行偶发输出与 CPU 参考不一致；首次差异轮次不固定，输入未变，无报错
- **改进措施**：检测 循环比对 NPU 输出与 CPU 参考（逐字节）；出错轮次不固定，单次校验不足；修复 部分修复：ScatterAdd 标量 updates 路径修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21002 已 merged（2026-12-19，Fixes #13231，发布未核实）；#6782 的 ScatterAddWithSorted FP32 路径修复仍未提交/未见 PR
- **来源**：https://gitcode.com/cann/ops-nn/issues/6782；https://gitcode.com/cann/ops-nn/merge_requests/12144；https://gitcode.com/cann/ops-nn/issues/13231；https://gitcode.com/cann/ops-nn/merge_requests/21002
- **关联**：cross:INF-2949

### TRN-0302 `conv3d_dx_enlarge_partial_tail_oob_read` Conv3D 反向 enlarge 尾组越界读致尾通道系统性错

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：算子/内核 / cann / Conv3D dx ENLARGE tiling
- **原因行为**：ENLARGE下multiple_extend不整除groups产生不完整尾放大组，尾组K轴C0对齐后A矩阵加载越界读dedy外内存；tailN为singleShapeN_正整数倍时%取余把尾组最后N块有效列数误置0致漏算
- **影响对象**：梯度（静默错误）
- **影响详情**：Ascend950分组转置卷积反向，groups不被enlarge整除（如24/16）时梯度输出尾放大组对应通道96-143系统性错误，原失败规格10/10随机种子33.3%元素超差，其余通道正确；相邻内存恰为零侥幸正确、脏数据则错，无crash、无告警
- **改进措施**：检测 按输出通道分组比对梯度（尾放大组通道整体超差是签名）；比对相邻内存清零与否会翻转结果的即为数据依赖错；修复 修复 MR !12064（open）：CalRealG 在 enlarge 不整除 groups 时回退 multiple_extend=1（ORIGIN 分组，无尾放大组）；CalBasicBlockCnt 尾块改减法式。实机 10/10 种子由 33.3% 元素超差转 bit-exact，11 例结构变体通过。https://gitcode.com/cann/ops-nn/merge_requests/12064
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/12064

### TRN-0303 `conv3d_dx_vec_fp32_refactor_precision_regression` Conv3D 反向 vec FP32 行计算重构后精度回归

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：算子/内核 / cann / Conv3D dx vec FP32 行累加
- **原因行为**：9.2.0 为消行数告警把 FP32 专用 ComputeRowBf16Vec 合并进共享函数并改运行期分支+三元缓冲选择，FP32 行累加路径被破坏
- **影响对象**：梯度（静默错误）
- **影响详情**：Ascend910B 上 FP32 NCDHW dx 用例最大绝对误差达 4.03e7~6.95e8（A_max）/1.68e5~6.21e5（A_rms），如 dx[1,7,32,32,256]/w[7,1,9,9,9]/p4 g7 规格整体梯度错误；bf16 不受影响；无报错，判例靠精度比对
- **改进措施**：检测 FP32 conv3d 反向用例 A_max/A_rms 比对（回归用例矩阵在 PR 内）；CI ST 白名单不含本算子（仅 mat_mul_v3/batch_mat_mul_v3），门禁测不到；修复 修复 MR !12084（open）：恢复 FP32 独立函数与显式分派（与整改前逐字一致），行数目标靠搬文件不改逻辑；修复后 3 例由 2.34e7/4.03e7/6.95e8 降到 0.04/0.02/1.56，14/145/169 判否转通过、213 例逐位不变、16 个内核 .o 与直接回退版逐字节一致。https://gitcode.com/cann/ops-nn/merge_requests/12084
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/12084

### TRN-0305 `foreach_list_pair_tiling_x2_unvalidated` arch35 foreach 二元 list tiling 不校验 x2 列表

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：算子/内核 / cann / foreach list tiling
- **原因行为**：arch35 foreach 二元 list tiling 仅按 x1 求取 tensorCount、偏移、totalElements，未获取 x2 信息；kernel 用 x1 偏移/dtype 索引 x2。
- **影响对象**：数值结果（静默错误）
- **影响详情**：图模式下 x2 列表与 x1 不匹配（长度短、tensor 小、dtype 不同）的 foreach 二元算子越界访存或结果静默错误，tiling 层无 GRAPH_FAILED 拦截（arch22 与 aclnn 入口均有校验）
- **改进措施**：检测 调用前自检两个张量列表逐项长度/dtype/shape 一致（框架层）；tiling 层无拦截；修复 修复 MR !12121（open）：共享 validator 新增 ValidateTensorListPair 一次性校验实例个数、逐 tensor dtype 与 storage shape，六个算子 arch35 tiling 接入并补失败/匹配四类单测；本机无昇腾工具链，host UT 未跑（-fsyntax-only 语法检查过），以仓库 CI 为准。https://gitcode.com/cann/ops-nn/merge_requests/12121
- **来源**：https://gitcode.com/cann/ops-nn/issues/6781；https://gitcode.com/cann/ops-nn/merge_requests/12121

### TRN-0313 `aten_gelu_approximate_attr_ignored_tanh_only` torch_npu ATen gelu 静默走 tanh 近似

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：算子/内核 / pytorch / ATen gelu 分发
- **原因行为**：ATen gelu 分发到无 approximate 参数的 tanh-only aclnnGelu，未按 'none' 路由到带 attr 的 aclnnGeluV2；正确的 erf 路径已在 CANN 包内存在但未被选用。
- **影响对象**：数值结果（静默错误）
- **影响详情**：F.gelu(none) 与 F.gelu(tanh) 在 NPU 逐位相同；4096 点 fp32 统计 |NPU(none)−CPU_erf|max=4.735e-4（vs CPU_tanh 仅 2.9e-7 噪声级）；fp16/bf16 同样按 tanh 式计算；无任何告警
- **改进措施**：检测 对比 F.gelu(x, approximate='none') 与 F.gelu(x, approximate='tanh') 是否逐位相同（相同即中招）；x=2.0 处 erf 期望 1.9544998；修复 用户侧 workaround 已核实：torch_npu.npu_gelu(x, approximate='none') 走正确 erf 路径（vs CPU erf 4.8e-7）；根治=ATen gelu 分发按 approximate 路由到 aclnnGeluV2 TPL_NONE（未实施，闭源二进制分发无法直接落 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/6841；https://gitcode.com/cann/ops-nn/issues/8962；https://gitcode.com/Ascend/pytorch/issues/6158；https://gitcode.com/Ascend/pytorch/issues/7158
- **关联**：cross:INF-1439

### TRN-0314 `op_plugin_conv_family_hf32_silent_precision_loss` op-plugin fp32 conv 全族静默 HF32 降精度且污染梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：算子/内核 / pytorch / conv 族 aclnn 出口精度模式选择
- **原因行为**：fp32 conv 四算子的 aclnn 出口按 HF32 类低位宽执行，不遵循 high_precision 配置，前向与梯度同偏离；set_option（已废弃）与 jit_compile 均无法绕开。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：fp32 conv 前向 rel 误差 6.0e-4~1.8e-3（≈2^-10.5 量级），梯度同样被污染；双芯逐位相同（确定性非随机），无告警；fp16 同形态正常；matmul/bmm/einsum 同机达标可排除平台普遍性
- **改进措施**：检测 同机 matmul/bmm/einsum fp32 对照（逐位或 <2.7e-6 达标）排除平台普遍性；conv 形态矩阵与 CPU 双端逐位比对；修复 待定（issue open：要求 op-plugin 确认 conv 族 aclnn 出口选择是否遵循精度模式配置并文档化；high_precision 选项已废弃不生效）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/593
- **关联**：cross:INF-1434

### TRN-0315 `megamoe_sync_count_missing_dsb_barrier` MegaMoE 同步轮次 count 写后读缺 DSB 屏障致挂起

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：算子/内核 / 通用 / MegaMoE 同步轮次 count 旁路写
- **原因行为**：同步轮次旁路 GM 写后无 asc_sync_data_barrier(DSB_DDR)；后续重读同一 sequence 时 MTE3 事件不保证 Scalar 旁路写已完成，维测打点改变时序曾掩盖该依赖。
- **影响对象**：可用性/进度（挂起）
- **影响详情**：关闭维测（MC2_ENABLE_EXCEPTION_DUMP=0）后八卡 Static 停在 count epoch 校验：预期 0xE9，一个槽仍为 0xE8000012 旧值，接收端持续等待、Cube 等待 countReady；无报错、无 NaN，图整体挂起。
- **改进措施**：检测 复现配置 EP8、每卡 BS72、H5120、I2304、3 路由专家+1 共享、topk6、预量化 A8W4/共享 A8W8；关闭维测编译后观察 count epoch 校验停滞；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/14046 （WIP open，未合入）：IncrementSyncCount 旁路写后补 asc_sync_data_barrier(mem_dsb_t::DSB_DDR)，反汇编确认 ST_DEV.b32 后、跨核通知前增加 DSB #1；八卡 1260 次调用与 30/30 用例通过，但 ON/OFF 数值对照未完成
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/14046

### TRN-0320 `op_plugin_cross_entropy_oob_target_silent` op-plugin cross_entropy 越界 target 静默吞掉

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / cross_entropy 入口校验
- **原因行为**：cross_entropy NPU 入口缺少主机端 target 边界校验，越界值直接下发设备端；reduction=mean 时越界样本被静默排除，reduction=none 时越界槽位为真实越界读。
- **影响对象**：训练信号；数值结果（静默错误）
- **影响详情**：训练 batch 含越界/污染 target 时，NPU 上 loss 静默少算一个样本（mean）或该槽位返回跨芯不一致垃圾值（none：npu:0=0.624 vs npu:1=1.797）；CPU 同代码抛 IndexError。双芯一致复现。
- **改进措施**：检测 训练前在 host 侧断言 0<=target<C 且 target 无 NaN；或对照 CPU 前几个 batch 的 loss。；修复 待定（issue 2026-10-19 open 建议入口加主机端 target 边界校验对齐 CPU 抛 IndexError；无修复 MR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/598；https://gitcode.com/Ascend/op-plugin/merge_requests/6055
- **关联**：cross:INF-1471；cross:INF-1470

### TRN-0321 `op_plugin_embedding_bag_last_offset_double_count` op-plugin embedding_bag 末包重复累加致错值与梯度污染

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / embedding_bag 转换层
- **原因行为**：embedding_bag 转换层在 2D 输入 + include_last_offset=True 时末包偏移处理错误，最后一个 bag 被重复累计：sum/mean 末包输出=正确值+末包真实和，梯度同污染；max 正确。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：2D embedding_bag（include_last_offset=True）训练时每个样本最后一个 bag 的 sum/mean 前向输出错值、对应梯度同错；无报错，错值随训练静默传播。max 模式与不含 include_last_offset 的调用不受影响。双芯一致。
- **改进措施**：检测 对含末包的样本用 CPU embedding_bag 对照 forward/backward；或抽验末 bag 输出是否等于「正确和 + 末包和」的二倍关系。；修复 待定（issue 2026-10-19 open 建议核对 include_last_offset 偏移处理；无修复 MR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/599

### TRN-0322 `op_plugin_pack_padded_pad_dirty_residual` op-plugin pad_packed_sequence 残留原输入脏数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / pad_packed_sequence 转换层
- **原因行为**：op-plugin 的 pad_packed_sequence 输出转换层对 pad 区域不清零，pack→pad 往返后 pad 填充区残留原输入同位置的旧值（恒等拷贝级错误）；索引面（sorted_indices 等）全对。
- **影响对象**：数值结果；跨请求/跨样本数据（静默错误）
- **影响详情**：变长序列训练/RNN 路径中，pad 位若参与池化或 loss 累计，pad 区旧值会静默污染训练数值，无报错。双芯一致复现。
- **改进措施**：检测 pack→pad 往返后断言 pad 区恒为 0；或对往返输出与 CPU 实现逐元素对照。；修复 待定（issue 2026-10-19 open 建议 pad_packed_sequence 输出转换层对 pad 区域清零；无修复 MR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/604

### TRN-0326 `op_plugin_mul_cpu_scalar_premature_round` op-plugin mul CPU 标量提前舍入 1 ulp 偏差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / mul 入口标量上卡
- **原因行为**：mul/mul_out 在 result_type 为 half/bfloat16 时，将 CPU 0-dim 浮点标量按输出 dtype 上卡，H2D 时被提前舍入到 half/bf16。
- **影响对象**：数值结果（静默错误）
- **影响详情**：GPU/NPU 混合精度精度对齐训练中，CPU 0-dim 浮点标量乘卡上 half/bfloat16 张量时，mul 结果与 GPU 差 1 个 bf16 ulp（0.8476 vs 0.8515）；无报错、无 NaN，逐层 dump 比对暴露。
- **改进措施**：检测 跨设备标量乘法与纯 CPU/GPU 参对照逐元素比对；精度对齐 dump 中 mul 节点单算子复测。；修复 修复 MR https://gitcode.com/Ascend/op-plugin/merge_requests/6062 （open 未合入未发布）：浮点标量且 result_type 为 Half/BFloat16 时改按 Float 上卡；mul(Tensor,Scalar) 与 mul_ 路径不受影响。910B2 + CANN 9.2.0 实测。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5392；https://gitcode.com/Ascend/op-plugin/merge_requests/6062

### TRN-0327 `op_plugin_masked_scatter_small_src_oob_garbage` op-plugin masked_scatter src 不足静默填越界垃圾

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / masked_scatter 入口校验
- **原因行为**：masked_scatter 两条入口（opapi 与 aclops 兜底）都不校验 src 容量是否 ≥ mask 真值数，src 不足时静默接受，越界读设备内存垃圾填入结果。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：src.numel() < mask 真值数时，NPU 上 masked_scatter_ 不报错，超出 len(src) 的槽位填入越界读到的设备内存垃圾（确定性值、非 NaN），垃圾值随前向/反向传播扩散；双芯一致、上下文存活、无告警。
- **改进措施**：检测 入口断言 src.numel() >= mask.sum()；或与 CPU 实现对照。；修复 修复 MR https://gitcode.com/Ascend/op-plugin/merge_requests/6055 （open 未合入）：两条入口插入 check_source_capacity（快路径 numel 比较零同步、慢路径真值计数 TORCH_CHECK，报错语义与 CPU 对齐）；静态核验通过，真机验证未做（作者无本地 NPU）。
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/602；https://gitcode.com/Ascend/op-plugin/merge_requests/6055
- **关联**：cross:INF-1470

### TRN-0338 `mindspeed_te_rowparallel_noseq_ignores_gaf` 非序列并行 RowParallel 忽略梯度累积融合

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspeed / RowParallelNoSeq wgrad
- **原因行为**：非序列并行分支 RowParallelNoSeq 的 forward 未保存 gaf，backward 恒走分离 matmul；只有序列并行分支才按 gaf 走 fp32 融合累加。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：gaf=True 时 linear_proj/linear_fc2 的 wgrad 由 aclnnMatmul 产出 bf16 中间张量再累加，与融合路径的 fp32 累加差约 1e-4，经优化器传播后出现可见精度发散；另 patch 对 mcore 0.16 间接引用未生效。
- **改进措施**：检测 对比 gaf=True/False 两条路径同名参数的 wgrad 范数与差异量级；或检查 TERowParallelLinear patch 是否真的替换了 TESpecProvider 返回的类。；修复 issue 建议 RowParallelNoSeq 对齐 RowParallelSeq：forward 保存 ctx.gradient_accumulation_fusion、backward 增加走 npu_matmul_add_fp32 的分支；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/231
- **关联**：var:TRN-0118

### TRN-0343 `opsnn_bn_grad_kahan_inf_nan_accumulator` BN 梯度 Kahan 补偿位 Inf-Inf 成 NaN 毒化累加器

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / cann / KahanAdd/KahanAddReg 累加路径
- **原因行为**：部分和为 ±Inf 时 Kahan 补偿位 c=(t-sum)-y 算得 Inf-Inf=NaN，y=src-c 变 NaN 并跨调用毒化累加器；无 NaN lane 防护。
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：含 ±Inf 极值的 BN 反向梯度输入下，NPU 输出 NaN 而 golden/GPU 输出 ±Inf；该算子是 BN 训练梯度路径，输出 NaN 传播进反向梯度。
- **改进措施**：检测 三方校验 cross_check 对含 Inf 用例比对（golden/GPU ±Inf vs NPU NaN）。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12373（open）：c!=c 自比检出 NaN lane 并 Select 清零，非有限路径退化为 IEEE 普通加法（对齐 golden/torch.sum）；有限路径行为不变。
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/12373
- **关联**：cross:INF-1792

### TRN-0344 `opsnn_gns_twopass_cross_call_x_buffer_race` GroupNormSwish 大 shape 跨调用 x 缓冲竞态输出不定

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / cann / TWOPASS_PERF 模板 V_MTE2 握手
- **原因行为**：每核多次调用 CalNormalize 时 chunk 复用同一 x ping/pong UB 缓冲，但 V_MTE2 事件握手只在单次调用内配对，下一次调用的 MTE2 覆写与上一调用尾部 V 读并发。
- **影响对象**：数值结果；隐状态（不可复现）
- **影响详情**：N×G>114688 的大 shape（触发每核多次 CalNormalize）下 y 输出不确定：同输入多次执行二进制不一致，对 golden matched_ratio 约 98.99%（max_abs_err 5.74）；mean/rstd 不受影响。
- **改进措施**：检测 固定 seed 多次执行比对输出 MD5（修复前 5 次全不同）；TTK 逐位比对。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12395（merged 2026-11-27）：新增 isFirstNormalizeCall/isLastNormalizeCall 使跨调用 V_MTE2 握手成对（Wait/SetFlag 两侧同改）；修复后 5 次 MD5 全同、精度 PASS 100%（max_abs_err 0.00195），小 shape 零影响。
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/12395

### TRN-0360 `msllm_li_cp_kvallgather_double_transpose` CP 融合 LI 算子重复转置致 S/B 互换

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / mindspeed-llm / fused LI CP KV 包装
- **原因行为**：CP 的 compress+KV-allgather 分支先把 q/k/weights 从 SBND 转成 BSND 再调 npu_lightning_indexer，而该算子本身收 SBND 并在内部转 BSND，S 与 B 因此互换。
- **影响对象**：可用性/进度；数值结果（报错）
- **影响详情**：mbs=1、CP=2、S=4096 时 sub-chunk [1024,1,N,D] 被算子读成 B=1024，metadata 校验 batch_size 与 cmp_residual_k 的 1 不符即刻失败；CP=1 不走该分支故正常。
- **改进措施**：检测 开融合 LI 前先做 CP=1/CP=2 精度对齐；对传入 npu_lightning_indexer 的 q/k/weights 打印 shape 与 layout，确认上层没有再转置；修复 issue 标题即修复动作：去掉上层预转置、直接把 SBND 传入并让算子内部 rearrange（closed，正文为修复的根因说明，未附 MR 链接，未核实合入版本）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1564

### TRN-0365 `opsnn_cegrad_label_smoothing_uninit_out` CELossGrad label_smoothing 非 0 返回未初始化内存

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / CELossGrad 写回路径
- **原因行为**：kernel 在 labelSmoothing!=0 时无任何输出写回与拒绝路径，外层 CopyOutLog 把未初始化 UB 数据当结果写出；tiling/aclnn 层均未校验该取值。
- **影响对象**：梯度（不可复现）
- **影响详情**：labelSmoothing!=0 的 CE 反向输出为随机字节，同输入多次调用结果互不相同；直接污染训练梯度。
- **改进措施**：检测 出参预填哨兵值（如 12345）重跑比对；同输入连续 3 次调用比对原始字节是否一致。；修复 待定（issue open，期望非 0 时返回 161002 或实现 smoothing 项）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7135

### TRN-0366 `opsnn_cegrad_weight_dtype_reinterpret` CELossGrad weight dtype 未校验按 fp32 重解释

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / CELossGrad weight 读取
- **原因行为**：weightOptional 非法 dtype 不被 161002 拦截，kernel 固定按 float* 解释缓冲并按 C 个 float 读取，越界读且字节重解释成错值。
- **影响对象**：梯度（静默错误）
- **影响详情**：weight 传半精度（实测 fp16，bf16 常见）时梯度静默缩小 4~5 个量级（-0.268941→-8.22247e-06），loss 仍下降但收敛变慢或失效，无报错无日志；fp32 路径正常，仅 dtype 传错时触发且无拦截。
- **改进措施**：检测 对 weight dtype 做 fp32 断言或调用前自查；比对同输入 CPU 参考梯度量级。；修复 待定（issue open，期望 dtype 白名单返回 161002）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7134

### TRN-0367 `opsnn_cegrad_target_oob_weight_oobread` CELossGrad target 越界静默错值并越界读 weight

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / CELossGrad target 处理
- **原因行为**：target 越界/负值仅处理「负且等于 ignoreIndex」，其余直接当下标做 one-hot 减法，weight 路径 weightGm.GetValue(target) 越界读 GM。
- **影响对象**：梯度（静默错误）
- **影响详情**：target 含 padding(-1)/越界标注时 CE 反向不中断、梯度按错误位置计算，weight 越界读读到其他显存。
- **改进措施**：检测 训练侧在 loss 前断言 target∈[0,C) 或 ==ignoreIndex；golden 比对含越界 target 用例。；修复 待定（issue open，期望取值校验；关联 #7047 aclnnNLLLoss、#4837 同类不同算子）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7136；https://gitcode.com/cann/ops-nn/issues/11047

### TRN-0368 `opsnn_bcegrad_target_weight_broadcast_missing` BCE 反向 target/weight 广播未生效越界读错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / BCEBackward 广播处理
- **原因行为**：aclnn CheckShape 只校验可广播性不 expand，下游 TBE 动态内核只 broadcast grad_output，target/weight 按元素总数读取越界。
- **影响对象**：梯度（静默错误）
- **影响详情**：target=[1x4]/weight=[N] 等文档支持的广播输入下 BCE 反向输出 4/8~7/8 元素错，fp32 最大超容差 1.8e6 倍。
- **改进措施**：检测 训练前用小张量 CPU 对照 BCE 反向；检查 target/weight 是否为广播形状。；修复 待定（issue open，修复方向：aclnn 层 expand 后下发或 kernel 补广播）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7132；https://gitcode.com/cann/ops-nn/merge_requests/13119

### TRN-0369 `opsnn_flceg_maskedtarget_oob_gm_rw` 融合CE梯度 maskedTarget 越界 GM 读写静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / FusedLinearCEGrad 下标
- **原因行为**：高性能分支直接用 maskedTarget 值算目标下标，op_api 只校验长度不校验取值；-1 等越界值在 softmaxOptional 缓冲区外 4 字节非法读写。
- **影响对象**：梯度（静默错误）
- **影响详情**：maskedTarget 含 -1（词表并行惯例）时 inputGrad/weightGrad 各一整行与 CPU 标杆不符（maxabs≈1.5），rc=0。
- **改进措施**：检测 msSanitizer memcheck 检出 illegal read/write；golden 用例应覆盖 maskedTarget=-1。；修复 待定（issue open；仓内 golden 自身写 clamp(0,V-1)，实现需对齐夹取或显式校验）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7115

### TRN-0370 `opsnn_bn_backward_saveinvstd_as_variance` BN 反向把 saveInvstd 当方差致梯度静默偏差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / BNBackward saveInvstd
- **原因行为**：kernel 把入参 saveInvstd 直接当方差参与梯度公式，与资料/参数名定义的 1/sqrt(Var+eps) 口径相反；无校验。
- **影响对象**：梯度（静默错误）
- **影响详情**：按 torch save_invstd 口径传入时 gradInput 偏 4.77%、gradWeight 偏 8.10%（fp64 参考对照），rc=0。
- **改进措施**：检测 分别传 invstd 与 var 跑 BN 反向，与 fp64 参考比对（偏差>4% 即命中）；对齐口径后再用。；修复 待定（issue open，实现改口径或资料/校验对齐）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7035

### TRN-0371 `opsnn_bnelemtgrad_counter_reducesum_divisor` None

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-22

- **原因对象**：算子/内核 / cann / BNElemtBackward 除数
- **原因行为**：MeanByCounter() 对 counter 先全轴 ReduceSum 再作除数，把资料公式的逐元素除法改成按总和除，多元素 counter 时除数放大 C 倍。
- **影响对象**：梯度（静默错误）
- **影响详情**：counter 多元素（如 [2,2]）时 gradInput 整体再除一次 2（实测 -1 vs 期望 -2），rc=0 无告警。
- **改进措施**：检测 多元素 counter 用例与 CPU 参考比对；检查 counter 形状是否 >1 维。；修复 待定（issue open，改逐元素除法）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7093

### TRN-0372 `opsnn_gns_grad_tiling_init_dropped_fp16bf16` GroupNormSwishGrad tiling 失败被丢弃梯度未写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / GroupNormSwishGrad tiling
- **原因行为**：GetDataTypeSize 对 fp16/bf16 按 6 字节虚增 3 倍，UB 预算算错使 tiling Init 返回 GRAPH_FAILED，但返回值被丢弃仍下发半初始化 tiling 并报成功，kernel 空转
- **影响对象**：梯度；训练信号（数值异常）
- **影响详情**：C/G=4000（3999 亦命中）、HxW=1 且 fp16/bf16 时，dx 11360/12000 未写、dgamma/dbeta 出现 NaN，返回码仍为 0；host 日志有告警但未传到返回码；C=256000、G=64 时触发 507035 vector core 异常进程退出。
- **改进措施**：检测 训练侧对 GroupNorm+Swish 反向输出做 NaN/零占比抽检（dgamma NaN 计数、dx 零元素占比）；fp32 路径正常可作对照；修复 待定（issue 给出修复建议：检查 Init() 返回值失败即 GRAPH_FAILED；GetDataTypeSize 对 fp16/bf16 返回 2；无修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7081
- **关联**：var:TRN-0344

### TRN-0373 `opsnn_ctc_loss_backward_blank_nonzero_grad_misplaced` CtcLossBackward blank!=0 修正项错写 c=0 梯度错

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / CtcLossBackward kernel
- **原因行为**：blank 属性非 0 时 kernel 把 blank 修正项写到 c=0 而非 c=blank，相当于把 blank 当 0 使用，梯度分布整体错位
- **影响对象**：梯度；训练信号（静默错误）
- **影响详情**：blank!=0 的 CTC 训练每个 (t,n) 的梯度行和偏离 0 约 0.327（应≈2.8e-7 浮点噪声），log_probs 梯度错位分布，返回码 0 无告警；blank=0 时正确
- **改进措施**：检测 对 CTC 反向输出按行求 sum_c 验证 ≈0（softmax+CTC 自洽不变式，与标杆无关）；blank=0 对照；修复 待定
- **来源**：https://gitcode.com/cann/ops-nn/issues/7162

### TRN-0374 `opsnn_logit_grad_double_eps_narrowed_fp32` LogitGrad double eps 被窄化 float32 边界判错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / LogitGrad 入口与 tiling 链路
- **原因行为**：原型声明 double eps 但实现链路按 float32 承载（static_cast<float>(eps)），eps 与 x 的边界比较在比较前被舍入到 float32，次正规 eps 下溢为 0
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：eps=x+ulp32/8（double 下严格大于 x）时按资料应输出 0，实测输出与 eps==x 完全相同；eps=1e-320 输出与 eps=0.0 逐字节相同，x=0 时输出 inf 而非 0，返回码 0
- **改进措施**：检测 对 eps 邻近 x 的边界点做 fp64 标杆对拍（x+ulp32/8 / 1e-320 两档）；修复 待定（issue 建议 eps 全程 double 或把原型/资料改 float 二选一）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7163
- **关联**：cross:INF-2342

### TRN-0375 `opsnn_thnn_fused_lstm_cell_global_state_mt_race` ThnnFusedLstmCell 全局状态多线程竞态错果崩进程

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / ThnnFusedLstmCell 全局状态
- **原因行为**：aclnn 入口 AclnnParams/AclnnInfo/BaseOpOutputs 与 tiling 的 info/TilingData 均为文件作用域全局对象、被隐式共享，host 侧并发不安全；根因未钉死为串写
- **影响对象**：数值结果；可用性/进度（不可复现）
- **影响详情**：8 线程×60 次并发调用（含同 shape 对照）出现 hy 输出失配 max_diff≈0.937、第一段 561103 共 61 次、段错误 rc=139；单线程 160 次全正常
- **改进措施**：检测 并发压测同算子（交替 shape + 同 shape 对照）；DoOpTiling 首尾加 atomic 计数 peak>1 即证重入；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12590（open，2026-10-22）：全局对象改栈上 context/局部 tiling，辅助函数显式传参；MR 自述未附并发测试，需按 #7007 脚本验证
- **来源**：https://gitcode.com/cann/ops-nn/issues/7007；https://gitcode.com/cann/ops-nn/merge_requests/12590

### TRN-0376 `opsnn_kldiv_target_backward_overflow_empty_unwritten` KlDivTargetBackward 中间量溢出 inf 且空输入不写输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / KlDivTargetBackward
- **原因行为**：公式改写为 g*log t - g*s + (g*t)/t，(g*t) 在 fp32 下先溢出再除回；空输入分支两段返回 0 但完全不去写 gradTarget 输出
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：g=1e10、t=1e30 时 gradTarget=inf（真值 7.00776e11 有限）；合法空输入形态 self=[0,3] 时 gradTarget 保持预填 NaN 原样未被写入，返回码 0
- **改进措施**：检测 对极端幅度输入做有限性检查；空输入路径用 NaN 金丝雀预填输出验证写行为；修复 待定（issue 建议：避免 g*t 中间量/改 fp64 中间量/先除后乘；空输入写 0 或报 161002）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7168；https://gitcode.com/cann/ops-nn/merge_requests/13635；https://gitcode.com/cann/ops-nn/issues/13634；https://gitcode.com/cann/ops-nn/issues/13635

### TRN-0377 `opstransformer_sparse_flash_mla_grad_oob_write_legal_input` SparseFlashMlaGrad 合法输入 GM 越界写 1060 处

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / SparseFlashMlaGrad arch22
- **原因行为**：A2 的 post.h 与 sfag_basic.h/smlag_basic.h 里 DataCopyPad 目标地址按 tile 步进直接计算，尾块/对齐无越界保护，写越界落在已映射内存时静默、落在未映射内存时 AI Core 异常
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：合法基线返回 0、结果可用，但 mssanitizer memcheck 报 1060 处 GM 写越界（单笔最大 896B），--padding 1024 后仍同样报；同族 #6534/#6535 在边界形态表现为 507057/507015 崩核
- **改进措施**：检测 mssanitizer -t memcheck --padding 1024 包住训练进程，统计 out of bounds 计数；越界落在未映射页时提前表现为 AI Core 异常；修复 待定（master 复核 arch22 post.h/sfag_basic.h 未见尾块越界保护，未修）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6537；https://gitcode.com/cann/ops-transformer/issues/6534；https://gitcode.com/cann/ops-transformer/issues/6535；https://gitcode.com/cann/ops-transformer/issues/6536

### TRN-0380 `triton_ascend_gather_rows_ep_rank_device_fault` Triton gather_rows EP 前向 rank1 设备越界静默楔死

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / triton / gather_rows kernel
- **原因行为**：Triton gather_rows 做 AutoEP token 重排，2-rank 下 rank1 两形态故障：多为前向静默楔死（3/3 复现），偶发 host 同步报 MTE 访问 DDR 越界（多核同 PC）；单进程不复现
- **影响对象**：可用性/进度；数值结果（挂起）
- **影响详情**：多数形态（3/3）为 rank1 流静默楔死、rank0 在下一个 collective 挂起约 600s 后 ACL ERR00100 超时；少数形态 host 同步直接报设备异常 dump。切回 torch fallback 同负载 29.87s 全通过
- **改进措施**：检测 EP 前向加 per-rank 心跳/进度探针区分静默楔死；设备异常 dump 的同 PC 多核特征；修复 规避：DeepSpeed permute 路径切回 torch fallback（issue 已验证因果对照）；上游修复待定（open，0 评论）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/2648

### TRN-0383 `opstransformer_mrs_v2_attrs_silently_ignored` MatmulReduceScatterV2 非法 reduceOp 静默按sum

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / MatmulReduceScatterV2 校验
- **原因行为**：V1 有 reduceOp/commTurn 校验（非法值返回 561002），V2 缺失：reduceOp=max 或 commTurn=1 两段返回 0、执行成功，输出与 sum/0 逐元素一致——两个属性被静默忽略
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：同一输入 V1 返回 561002、V2 返回 0；max 与 sum 输出不同元素数 0/2048。资料规定 reduceOp 仅支持 sum、commTurn 仅支持 0
- **改进措施**：检测 V2 调用前在框架层显式断言 reduceOp=sum/commTurn=0；对拍 V1 行为；修复 待定
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6524
- **关联**：cross:INF-2137

### TRN-0386 `opsnn_clipped_swiglu_group_rows_uninit_training` ClippedSwiglu 组外输出行未初始化显存残影

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：算子/内核 / cann / ClippedSwiglu 适配层
- **原因行为**：传 group_index 且 sum(gi)<batch 时 kernel 只写 min(sum(gi),batch) 行，适配层用 at::empty 分配输出——范围外行是显存池残影，同一输入有时全 0 有时脏值
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：MoE group 场景 batch=8、sum(gi)=5 时行 5-7 输出 32/32 非零残影（e-12~e-7 量级）；需先污染显存池才复现，干净环境碰巧全 0——随机复现的未定义行为
- **改进措施**：检测 预热污染显存池后对 group 场景输出范围外行做非零断言（仓内 golden 语义：范围外应为 0）；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12603（open，2026-10-22）：has_group 时 at::zeros 初始化输出，非 group 路径保持 at::empty 零开销；12 项金标准对拍 PASS，group 场景修复后范围外行恒 0
- **来源**：https://gitcode.com/cann/ops-nn/issues/7223；https://gitcode.com/cann/ops-nn/merge_requests/12603
- **关联**：cross:INF-2136

### TRN-0388 `opstransformer_mhc_pre_sinkhorn_backward_fd_bias_race` mhcPreSinkhornBackward 梯度系统偏差与并发输出污染

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / MhcPreSinkhornBackward 归约
- **原因行为**：大 shape 反向梯度与前向有限差分存在 ~2e-2 系统偏差（偏差在 backward 侧）；kernel 侧归约读与清零构成跨调用 WAR 并伴 UB 越界读，共享 context 并发调用时输出被跨调用污染。
- **影响对象**：梯度（静默错误）
- **影响详情**：M·K≥2M 起 gradBias/gradPhi 与有限差分偏差达 1e-2~3e-2 且符号可反；8 线程共享 context 并发重放不同 shape 时 74 次输出位模式与单线程基准不一致（部分稳定错、部分随机错），单线程串行不可见。
- **改进措施**：检测 反向梯度与前向有限差分对拍（多 eps 平滑外推）；mssanitizer racecheck 检同 block WAR；并发多 shape 重放与单线程基准比位模式。；修复 待定（issue open 2026-10-23；master arch22 kernel 与 9.2.0 零功能改动，缺陷同存）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6619

### TRN-0389 `opsnn_matmul_bf16_fp16_mixed_nd_silent_low_precision` aclnnMatmul BF16×FP16 ND 路径静默低精度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / aclnnMatmul ND 路径校验
- **原因行为**：self/mat2 分别为 BF16 与 FP16/FP32 且均 ND 时，校验只在 mat2 为 NZ 时拦截混用，ND 路径无校验，两段返回 0 静默出结果；文档明确该组合应返回 161002。
- **影响对象**：数值结果（静默错误）
- **影响详情**：A2/910b 与 A3 文档均声明不支持 BF16+FP16/BF16+FP32 推导，实际 ND 路径静默执行；实测 16x16 cubeMathType=KEEP_DTYPE 返回 0/0 出结果，结果 dtype 语义未按文档拒绝。
- **改进措施**：检测 调用前在框架层断言两输入 dtype 一致；对拍文档约束矩阵。；修复 待定（issue open 2026-10-23，根因定位至 aclnn_matmul.cpp CheckInputParams/CheckWeightNzDtype 校验缺口）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7237

### TRN-0390 `opstransformer_block_sparse_attention_grad_leading_tokens_unwritten` BSA-Grad 首 blockShapeX/2 token 梯度未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / BSA-Grad 反向输出搬运
- **原因行为**：BNSD+fp16 下 dq/dk/dv 每个 head 前 blockShapeX/2 个 token 行的梯度从未被写入，输出缓冲保留调用方传入内容；两段接口均返回 0，未写比例恒等于 blockShapeX/256。
- **影响对象**：梯度（静默错误）
- **影响详情**：稀疏注意力反向后，dq/dk/dv 每 head 头部 6.2%~50% 元素是输出缓冲残留（复用缓冲时为上一张量内容），无报错无 NaN；已写区域与标杆一致，错值集中在未写区间。
- **改进措施**：检测 输出缓冲预填互异 canary 两次调用比对；按未写比例=blockShapeX/256 抽查首 token 梯度。；修复 待定（issue open 2026-10-23，master e6106909 复现，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6620

### TRN-0392 `opsnn_softplus_grad_sigmoid_overflow_inf_times_zero_nan` SoftplusGrad 大负输入 sigmoid 下溢 inf×0 出 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / SoftplusGrad sigmoid 计算
- **原因行为**：sigmoid=1/(1+exp(-features)) 在大负 features 时中间量溢出为 inf、sigmoid 下溢为 0；特定窗口内遇 inf 梯度时 inf×0=NaN，正确应为 ±inf。
- **影响对象**：梯度（数值异常）
- **影响详情**：softplus 反向在深负激活区（约 -103~- -89）遇到 inf 梯度时输出 NaN 而非 ±inf；修复前 375 条旧用例 374 PASS、唯一失败即此边界。
- **改进措施**：检测 对 features∈(-103.28,-88.73] × gradients=±inf 组合做边界单测；已写修复。；修复 对冲修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13592（merged 2026-11-05）：回退 !12612 的稳定双分支、恢复 TF 公式 1/(1+exp(-features)) 并按输入 dtype 传播溢出/NaN（feature=-100 有限梯度→0、Inf 梯度→NaN）；未核实发布版本
- **来源**：https://gitcode.com/cann/ops-nn/issues/7268；https://gitcode.com/cann/ops-nn/pull/12612

### TRN-0394 `opsmath_clamp_max_scalar_wraps_bit_pattern` aclnnClampMax 标量越界按位环绕静默改写输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / aclnnClampMax 标量类型转换
- **原因行为**：A2 分支 promoteType 直接取 out dtype，标量转换无范围校验无饱和：整数越界按补码截断（1000→-24），「上界」变小负数后 min(x,max) 静默算成另一结果；原地入口直接改写入参缓冲。
- **影响对象**：数值结果（静默错误）
- **影响详情**：int8 上界 1000 时全表输出 -24（期望原值）；反向 -200 时原样返回输入（期望全 -200），语义完全相反；uint8 300 时输出 0,44,44；原地入口把调用方输入数据直接覆盖，无法从返回值或输出察觉。PyTorch 同类调用直接 RuntimeError 拒绝。
- **改进措施**：检测 调用前校验标量在目标 dtype 可表示范围；对拍 CPU clamp 语义。；修复 待定（issue open 2026-10-23，根因定位至 conversion/clip_by_value_v2/op_api/aclnn_clamp.cpp:345-362 A2 分支，master efff3523 在位）
- **来源**：https://gitcode.com/cann/ops-math/issues/3849；https://gitcode.com/cann/ops-math/issues/3850；https://gitcode.com/cann/ops-math/issues/6438
- **关联**：cross:INF-2217；cross:INF-2648

### TRN-0395 `opsmath_exp_segsum_tail_stripe_column_calcount_oob_read` ExpSegsum 末条带误用列向长度 GM 越界读

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / ExpSegsum arch22 末条带搬运
- **原因行为**：末条带 CopyInBatch 搬运长度取列向钳位 calCount，搬运起点却按行向 inOffset 计算，两者不同源；tailDimSize>slideSize 且不整除时读窗口越过 x 张量末尾，末 batch 越出整块 GM。
- **影响对象**：数值结果（静默错误）
- **影响详情**：mssanitizer memcheck 实测 self=(1,1,13000) 报 illegal read fp16 22944B / fp32 45952B；多读数据不被消费，数值结果仍正确，属静默越界读。
- **改进措施**：检测 mssanitizer -t memcheck 扫 ExpSegsum kernel；T>slideSize 且 T%slideSize≠0 的形状单测。；修复 待定（issue open 2026-10-23；master efff3523 缺陷行原样在位，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/3845

### TRN-0400 `opsnn_lightning_indexer_kl_loss_example_nan_cross` LightningIndexerKLLoss 官方 example 输出 NaN

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / LightningIndexerKLLoss
- **原因行为**：官方 example 输入完全合法却输出 nan：最小用例 y=[2.0]、Y=[1.0]、K=1 期望 ≈-0.81 实测 nan；dtype/K/B/eps/weightType/确定性开关全维度排查均 nan，金丝雀排除未初始化内存。
- **影响对象**：训练信号（数值异常）
- **影响详情**：Lightning Indexer（Kimi K2 类 MoE 深层索引器）KL loss 训练损失恒为 nan，训练起步即坏；截至 2026-10-13 master 未见修复提交，若已修待告知 PR。
- **改进措施**：检测 首 step loss 断言有限；官方 example 作为冒烟金丝雀。；修复 修复 MR !15015（merged 2026-10-31）：根因定位为 ACLNN eps(double) 与 op_def 注册 Float 类型错配——OP_ATTR 传 double 按 float 读位模式错误致 kernel 用异常 eps 输出 NaN。修复=入口 static_cast<float>(eps) 并统一 INFER_SHAPE/launcher 两处 + Torch C++ eps 改 double 对齐签名 + eps>0/空指针校验（非法返回 161002）。修复后官方 example 549.777222 与 Torch 一致，UT 20 项全过。发布版本未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6614；https://gitcode.com/cann/ops-transformer/merge_requests/15015

### TRN-0402 `opstransformer_fa_grad_v3_deterministic_dsink_unwritten` FA-Grad V3 确定性路径 dsink 输出未写出

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-24

- **原因对象**：算子/内核 / cann / FA-Grad V3 确定性 tiling
- **原因行为**：确定性计算=1 且 attenMask 为空时，非确定性 tiling 读 SINK_IN 判断 sink 维，确定性 tiling 无任何 sink/dsink 处理，dsinkOut 完全不写；sinkIn 非空时资料要求必须写出。
- **影响对象**：梯度（静默错误）
- **影响详情**：sinkInOptional 非空（fp32[headNum]）+确定性开关=1 时 dsinkOut 保持预填金丝雀 0xA5A5A5A5（重复执行同），开关=0 同输入正常写出；无报错，两段返回 0。
- **改进措施**：检测 确定性开关下对 dsinkOut 预填金丝雀 round-trip；与开关=0 的输出对拍。；修复 待定（issue open，master 复核确定性 tiling 无 sink 处理，未修）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6521
- **关联**：var:TRN-0273

### TRN-0405 `ops_math_concat_tree_desc_missing_silent_wrong` Concat >512 拆树缺树形 desc 推导真机静默算错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / Concat 拆树 desc 推导
- **原因行为**：输入分支数 >512 触发拆树时缺少树形 desc 推导，真机静默计算错误（修复 MR 标题自述，open）。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：超过 512 个输入的 Concat（典型如超长 MoE 专家/分片汇聚路径）在真机上静默输出错误拼接结果，接口无报错；下游以错误张量继续训练。
- **改进措施**：检测 超多输入 Concat 与 CPU 参考 golden 对拍；>512 边界扫描用例。；修复 修复 MR https://gitcode.com/cann/ops-math/pull/6660（open，未合入未发布，未核实）。
- **来源**：https://gitcode.com/cann/ops-math/pull/6660
- **关联**：cross:INF-2206

### TRN-0406 `ops_transformer_msa_index_score_kv_head0_only` MsaIndexScore N2>1 只读 KV head0 输出静默错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnMsaIndexScore KV hea
- **原因行为**：key 的 N2>1 时算子对所有 query head 都只读取第 0 个 KV head，未按 n2=n1/(N1/N2) 取对应 KV head，输出对 head1 以后的数据完全不敏感。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：GQA/MQA 形态（N2>1，每 KV head 服务多个 query head）调用 MsaIndexScore 时，只改 head1 及以后的 KV 数据输出逐位不变（max|diff|=0 bitwise），其余 head 的信息全部丢失；接口返回 0 无报错。训练侧该算子输出直接作为前向结
- **改进措施**：检测 扰动单个非 0 KV head 数据检查输出是否变化（bitwise 对照）；与 CPU GQA 参考对拍。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6639
- **关联**：cross:INF-2161

### TRN-0407 `ops_transformer_chunk_kda_fwd_tail_rows_scale_missing` ChunkKdaFwd 尾块 33~47 行输出放大 sqrt(K) 倍

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnChunkKdaFwd 行块截断 sca
- **原因行为**：尾块长度落在 33~47 行时，chunk-relative row 32..l_c-1 的 aqkOut/attnOut 尾行块丢失 scale 乘法，被整体放大 sqrt(K) 倍（K=64 时恰 8 倍），比值随 1/scale 变化
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：chunked KDA/DeltaRule 线性注意力前向：尾块 l_c∈(32,48)（33~47 行）时，chunk 内 row 32..l_c-1 的 aqkOut/attnOut 放大 sqrt(K) 倍，其余行正常；单 chunk 与全长+尾块排布均复现，接口返回 0 无报错。
- **改进措施**：检测 尾块行数 33~47 的用例与 fp64 CPU 参考逐行比值对拍（比值恒 = 1/scale 即命中）。；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-transformer/pull/15605（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6657；https://gitcode.com/cann/ops-transformer/pull/15605

### TRN-0408 `ops_transformer_mhc_pre_alpha2_hres_unwritten` MhcPre alpha=(2) 且 hRes 非空时返回未写显存

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnMhcPre alpha=(2) 分支
- **原因行为**：alpha=[2]（无残差分支语义，资料称 hRes 输出为 0）且调用方给 hRes 传非空张量时，两段接口返回 0 但 hRes 一个字节都不写，保持调用方原有内容；alpha=[3] 对照组正常写满。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：alpha=(2) 配置下消费 hRes 的下游读到调用前显存残留值（canary -777 原样保留），静默脏数据进入后续计算；接口无报错。训练侧残差分支张量被未初始化值污染。
- **改进措施**：检测 hRes 预填 canary 后调用检查是否被改写；alpha=(2) 分支读回对拍。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6658
- **关联**：cross:INF-2163

### TRN-0409 `ops_transformer_nsa_compress_grad_weightgrad_256_boundary` NsaCompressGrad weightGrad 乘积≥256 边界静默算错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnNsaCompressGrad weig
- **原因行为**：compressBlockSize*headNum≥256 时 weightGradOut 归约行/头索引错位，输出为别的 (row,head) 的归约值；同用例 inputGradOut 始终正确，两段与同步均返回 0。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：NSA（Native Sparse Attention）压缩算子反向，compressBlockSize 与 headNum 乘积≥256 时 weightGrad 静默错值（错误结构为其他行列的归约值，非全零），240 及以下全对；训练中权重梯度错误进入优化器。
- **改进措施**：检测 blockSize*headNum 跨 240/256 边界的梯度对拍 CPU 标杆；扫描 49 组配置（报告者已做）。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6666

### TRN-0411 `ops_math_addcmul_nan_value_treated_as_one` Addcmul 把标量 value=NaN 判为 1 静默输出有限值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnAddcmul IsEqualToOne
- **原因行为**：IsEqualToOne 判据 !(value>1 || value<1) 在 IEEE-754 下 NaN 比较恒 false，取反为 true，NaN 被判为等于 1，进入 AxpyV2 快路径不做 value 乘法，输出退化为 sel
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：标量 value=NaN 时按公式 out=self+value×t1×t2 应输出全 NaN，实际静默输出看似正常的有限值；训练中 value 来自已变 NaN 的量（如 loss scale、权重系数）时，本应立即暴露的 NaN 被吞成静默错值，训练继续但更新已错。
- **改进措施**：检测 对含 NaN 标量的 addcmul 调用检查输出是否 NaN；训练侧监控 value 来源（loss scale 等）是否为 NaN。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3894
- **关联**：cross:INF-2160

### TRN-0412 `ops_math_tan_large_input_stale_nan_guard` Tan |x|≥1e7 遗留 NaN 保护输出全 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / tan_simt.h LARGE_THRESHOL
- **原因行为**：arch35 tan_simt.h 保留旧手写 Cody-Waite 约化时代的 LARGE_THRESHOLD=1e7f 保护，|x|≥1e7 的有限输入被直接置 NaN；fb7fd5371 换 SIMT tanf 高精度范围约化后该保护
- **影响对象**：数值结果；训练信号（数值异常）
- **影响详情**：大参数 tan 输入（|x|≥1e7，如大坐标/未归一化特征）在 GEIR/aclnnTan/aclnnInplaceTan 三条通路输出全 NaN，torch/numpy 同输入输出有限值、同算子 aicpu fp64 通路亦输出有限值；训练中该位置激活/梯度变 NaN 传播。
- **改进措施**：检测 大值输入（1e7~FLT_MAX、±2^31）21 点精度探针对拍 torch.tan（修复 PR 已含）。；修复 修复 MR https://gitcode.com/cann/ops-math/pull/6661 （open，未合入未发布；删除 guard 后 21 点探针全 PASS、精准回归 71 例 FAIL→PASS 6/PASS→FAIL 0，未核实发布版本）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3871；https://gitcode.com/cann/ops-math/pull/6661

### TRN-0414 `ops_transformer_sparse_flash_mla_metadata_ignores_sequsedq` SparseFlashMlaMetadata 丢弃 sequsedQ 按满长调度

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / SparseFlashMlaMetadata
- **原因行为**：A2 上 sequsedQOptional（每 batch Q 侧有效 token 数）数据通路被丢弃，metadata 与不传逐字节相同；同签名 sequsedOriKvOptional 生效，唯独 sequsedQ 未生效。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：Q 侧有效长度被无视、分核按 maxSeqlenQ 满长切分（sequsedQ=0 仍产出满长 105 元素调度），下游 SparseFlashMla 按满长任务搬 KV 多算；接口返回 0 无报错。
- **改进措施**：检测 变 sequsedQ 值（1024/256/64/2/1/0）比对 metadata 指纹是否变化（应变化而不变）；与 KV 侧对照。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6625
- **关联**：cross:INF-2167

### TRN-0415 `ops_math_concat_empty_sorter_invalid_iterator` SearchSorted 空 sorter 空序列解引用末迭代器

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / SearchSortedKernel::Compu
- **原因行为**：GetInputAndCheck 在空张量短路前执行；sorted_sequence 与 sorter 均为空时 size 检查通过（0==0），对空范围取 std::max/min_element 返回的 end 迭代符立即解引用，读出有
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：sorted_sequence 与 sorter 元素数均为 0（文档允许空 shape 如 {2,0}）时带 sorter 调 SearchSorted，host 侧解引用空范围迭代器读到越界/null：可能段错误，或把垃圾值当边界输出错误结果；空 batch 偶发。无实机崩溃日志，训练面较窄。
- **改进措施**：检测 空序列 + sorter 用例回归；ASan/memcheck 落点 SearchSortedKernel:127-128。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3863

### TRN-0416 `ops_nn_layer_norm_unknown_rank_infershape_misjudge` layer_norm 未知秩 InferShape 误拒或矛盾输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / layer_norm/layer_norm_v3
- **原因行为**：gert::Shape 以「1 维、值 -2」表示未知秩，GetDimNum() 返回 1，IsDimValid(1,axis) 按 [-1,0] 校验把合法多维 axis 判越界拒收；axis 恰过校验时 mean/var 被推导为 [1
- **影响对象**：可用性/进度；数值结果（报错）
- **影响详情**：动态图下 layer_norm/layer_norm_v3 收到未知秩（-2）输入（TTK geir 实测）：合法多维 axis 被判越界，构图失败并报 axis 非法；或构图通过但 mean/var 被推为 [1]，与 y 的未知秩矛盾仍放行至执行，训练后期才以形状错乱暴露。
- **改进措施**：检测 TTK geir 模式未知秩 4 组对照用例（修复 PR 已含 33 例/27 场景上板验证）。；修复 修复 PR head 567b4846（issue 附验证：未知秩时三输出统一置未知秩、marker 命中，真非法 axis 仍拒收；修复 MR 状态未核实）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/7281

### TRN-0417 `ops_transformer_concat_final_tile_overrun` ops-transformer concat 末 tile 全量拷贝越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / concat kernel 末 tile 长度 c
- **原因行为**：TilingFunc 设 tileNum=ceil(posPerBlock/posPerTile)、tileLength=posPerTile*headDim，kernel 对每个 tile 恒用完整 tileLength 的 CopyIn
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：shape 使 posPerBlock 不能整除 posPerTile 时末 tile 必越界：相邻核数据被越界读写、末核读写越过张量边界上万元素（如 x[1,1024,128]、196608B UB 下末核越写 16128 元素），输出悄悄错或进程崩溃，随 shape 与 UB 容量浮动。
- **改进措施**：检测 memcheck/保护带定量（报告者给出越界元素数计算）；tile 边界 shape 扫描用例。；修复 待定（issue open；修复方向为末 tile 按剩余量 clamp）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6627

### TRN-0419 `ops_transformer_moe_backward_missing_value_range_validation_family` MoE 反向算子族缺值域校验静默吞错输入

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / MoE 反向算子 host 值域/枚举校验
- **原因行为**：MoeGatingTopKBackward、MoeTokenPermuteWithEpGrad、MoeTokenUnpermuteWithEpGrad、MoeTokenPermuteGrad、MoeTokenUnpermuteGrad 等
- **影响对象**：梯度；可用性/进度（静默错误）
- **影响详情**：上游路由产物被错配/改写时，越界或负的专家索引、负 numTopk、非法枚举、空张量、start>end 区间进入 MoE 反向算子：host 第一段校验不报参数错误，轻则接口成功返回 0、该项梯度被当 -1 静默丢掉，重则设备侧向量核异常 507035 打断作业；上游路由正常时不触发。
- **改进措施**：检测 上游路由产物 idx/numTopk 加值域断言；跨边界输入对拍 CPU 标杆（skip/clamp/mod 三语义）。；修复 待定（各 issue open，未见统一修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6690；https://gitcode.com/cann/ops-transformer/issues/6659；https://gitcode.com/cann/ops-transformer/issues/6672；https://gitcode.com/cann/ops-transformer/issues/6685；https://gitcode.com/cann/ops-transformer/issues/6693；https://gitcode.com/cann/ops-transformer/issues/6674；https://gitcode.com/cann/ops-transformer/issues/6691
- **关联**：var:TRN-0410

### TRN-0421 `ops_math_searchsorted_cuSeq_shape_validation_family` 索引/可选输入 shape 与值域缺校验静默越界族

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / 搜索/元数据算子 host shape·值域校验
- **原因行为**：可选输入只校验非空不校验长度/值域：cuSeqLengths 未与 B 校验即按 b+1 索引越界读；argmax 零长归约轴返回成功；MaxDim indices dtype 未校验放行；LeScalar out dtype 白名单误用
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：变长/检索类算子收到 shape 与值域外的可选输入：越界读相邻显存当序列长度（total_task_num 33554432 垃圾值）静默产出错误调度/检索结果，或对非法输入返回成功、合法输入反被拒；无 host 拦截。
- **改进措施**：检测 可选输入长度与主维度的关系断言；metadata 字段与 CPU 标杆对拍。；修复 部分有修复：ArgMax !6667（open）、MaxDim !6668（open）；cuSeqLengths 校验未见修复 MR。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6647；https://gitcode.com/cann/ops-math/issues/3890；https://gitcode.com/cann/ops-math/issues/3879；https://gitcode.com/cann/ops-math/issues/3880；https://gitcode.com/cann/ops-transformer/issues/6643；https://gitcode.com/cann/ops-transformer/issues/6678；https://gitcode.com/cann/ops-transformer/issues/6634；https://gitcode.com/cann/ops-transformer/issues/6700
- **关联**：cross:INF-2652

### TRN-0423 `ops_math_tiling_overflow_and_rank_guard_family` Tiling int64 溢出与 infershape rank 守卫缺失族

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / TileWithAxis/fatrelu_mul
- **原因行为**：tiling 乘积链缺 int64 溢出守卫、batchSize=前导维乘积无溢出保护；CeilDiv 空张量除 0/负回绕；infershape 无 rank 校验；rank=0 标量 tiles 超单缓冲容量 UB 越界写
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：极端 shape（乘积近 INT64_MAX）、空张量、rank<2 输入下：tiling 回绕致切分错乱、输出错值或越界写；rank=1 末维静默折半使输出 shape 错误；正常训练规模不触发
- **改进措施**：检测 2^63-1 邻域构造的溢出 UT（修复 PR 已含 RED→GREEN 3 例）；rank 0/1/未知秩 infershape UT 11 例。；修复 fatrelu_mul 修复 PR https://gitcode.com/cann/ops-nn/pull/12501 （open，含 UT 证据）；TileWithAxis 关联 PR https://gitcode.com/cann/ops-math/pull/6647 （open，未核实）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3874；https://gitcode.com/cann/ops-nn/issues/7274；https://gitcode.com/cann/ops-math/issues/3967

### TRN-0424 `ops_transformer_ffn_worker_batching_nullptr_ids_zero_output` FfnWorkerBatching 二级指针未填静默返回空批

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnFfnWorkerBatching Ff
- **原因行为**：FfnArea 的 expert_ids_buf/session_ids_buf/micro_batch_ids_buf/layer_ids_buf 四个二级指针未填 device 地址时，host/tiling 校验放行、两段返回 0，k
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：FFN worker 批处理算子在框架看不到内层缓冲的二级指针场景下静默产出空 token 批（actualTokenNum=0、空 groupList），接口成功返回；下游以为无活可干，训练 token 静默丢失或流水线空转。
- **改进措施**：检测 actualTokenNum 与预期 token 数对账；二级指针非空断言。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6670
- **关联**：cross:INF-2604

### TRN-0425 `ops_math_replication_pad_negative_padding_device_fault` ReplicationPad 负 padding 设备侧 507035 假绿

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / ReplicationPad1d/2d/3d 负
- **原因行为**：op_api 的 SafePadSum() 明确实现负值裁剪语义并在 host 侧放行负 padding，但 FLOAT32/FLOAT16 负 padding 路径 kernel 存在缺陷：两段接口返回 0，aclrtSynchroniz
- **影响对象**：可用性/进度；数值结果（报错）
- **影响详情**：fp32/fp16 负 padding（裁剪，torch F.pad mode='replicate' 常用）在 A2 上作业崩溃于设备侧 507035，host 侧无拦截；三接口（1d/2d/3d）一致，复现 2/2。
- **改进措施**：检测 负 padding × dtype(fp32/fp16/int32) 矩阵回归；ASCEND_LAUNCH_BLOCKING=1 定位。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3878

### TRN-0426 `ops_transformer_nsa_compress_grad_overlap_nondeterministic` NsaCompressGrad overlap 输入梯度非确定违反默认确定性

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / aclnnNsaCompressGrad inpu
- **原因行为**：compressBlockSize>compressStride（overlap）时 inputGradOut 经原子累加，同输入重复 10 次几乎每次位模式都不同（8~9/9）；资料明确写「默认确定性实现」，实测冲突。
- **影响对象**：梯度；数值结果（不可复现）
- **影响详情**：compressBlockSize>compressStride（overlap）时 inputGradOut 每次运行不一样：同输入连跑 10 次几乎次次位模式不同；无 overlap（stride=64）0/9 全稳定。梯度对拍、数值验收、断点续训比对随机失败。
- **改进措施**：检测 同输入 10 次重复调用位模式比对（overlap vs 无 overlap 对照）。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6667

### TRN-0427 `ops_transformer_sla_kl_grad_metadata_numheads_boundary_delayed_aicpu` SLA KL Grad Metadata 边界头数假绿后异常

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / IndexerKLLossGradMetadata
- **原因行为**：A2 资料「numHeadsQ 仅支持 8/16/32/64」，取 1/7/128 时第一段不按 161002 拒绝而返回 0，第二段也返回 0，错误延迟到 aclrtSynchronizeStream 以 507018（AICPU 异常）
- **影响对象**：数值结果；可用性/进度（报错）
- **影响详情**：Lightning Indexer KL loss 反向 metadata 算子在不支持的头数下假绿：调用方拿到成功返回，metadata 未写（哨兵全残留），错误迟到同步点；训练在 loss 反向处崩或拿到未写 metadata。
- **改进措施**：检测 numHeadsQ 边界值（0/1/7/128/129）矩阵回归；metadata 预填哨兵校验写出。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6653

### TRN-0428 `ops_nn_bn_training_update_grad_kahan_determinism` BN 确定性归约跨核 1 ULP 偏差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：算子/内核 / cann / bn_training_update_grad 跨
- **原因行为**：Phase2 确定性归约路径的跨核合并存在 1 ULP 偏差，修复 MR 改用 Kahan 累加消除（MR !12678，merged）。
- **影响对象**：梯度；数值结果（不可复现）
- **影响详情**：BN 训练梯度在确定性归约路径上存在 1 ULP 级跨核偏差：确定性对拍/双实现校验在该算子上随机失败，梯度值本身偏差有限。
- **改进措施**：检测 确定性归约路径 bit-exact 对拍（修复 MR 引入 Kahan 后消除）。；修复 修复 MR https://gitcode.com/cann/ops-nn/pull/12678 （merged，2026-10-24；发布版本未核实）。
- **来源**：https://gitcode.com/cann/ops-nn/pull/12678

### TRN-0431 `opsnn_deep_norm_meanout_rstdout_tail_dim_unchecked` DeepNorm meanOut/rstdOut 尾维形状不校验致越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnDeepNorm
- **原因行为**：aclnnDeepNorm 的校验（CheckDeepNormShapeValue）只校验 meanOut/rstdOut 的前导维与维数，不校验归约维（尾维）为 1；尾维非 1 或 0 时接口不报参数错误，仍继续执行输出写入。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：meanOut=[3,1,2] 时只写 3/6；=[3,1,0] 时 0 元素声明仍被写入；mssanitizer 报 6 次 illegal write of size 4（DeepNorm_03_high_performance_18）。
- **改进措施**：检测 mssanitizer memcheck；出参形状变异扫描。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/7296

### TRN-0432 `opsmath_addlora_result_written_to_input_y` AddLora 结果写回输入 y 而 out 未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnAddLora
- **原因行为**：kernel 结果写回输入 yGm_（add_lora_base.h:653），输出 youtputGm_ 仅有声明(:96)与绑定(:207)、无写回；310P 路径同样。
- **影响对象**：数值结果（静默错误）
- **影响详情**：两段返回 0：out[0] 保持金丝雀 7.0 未写，输入 y[0] 从 1.0 被改写为 257.0（结果正确值）；调用方读到未初始化内存。
- **改进措施**：检测 out 预填金丝雀 + 调用后校验输入 y 逐字节不变。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3902

### TRN-0433 `opsmath_isinf_tail_block_32b_oob_write` IsInf 尾块 32B 整块搬运越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnIsInf
- **原因行为**：尾块按 32 字节整块搬运，越过 out 的逻辑大小：numel=1（BOOL 1 字节）越界写 31 字节、numel=7/15 分别 25/17 字节，恰好写到 32B 边界；同形 aclnnIsNegInf 无此问题。
- **影响对象**：数值结果（静默错误）
- **影响详情**：out 逻辑区外被改写；mssanitizer 同 kernel 报 illegal read 28 / illegal write 31，与实测字节数吻合。
- **改进措施**：检测 out 缓冲预填哨兵统计越界改写；mssanitizer memcheck。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3925

### TRN-0434 `opsmath_all_uint8_truncates_not_bool` aclnnAll out=UINT8 输出数值截断非布尔真值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnAll
- **原因行为**：out dtype=UINT8（资料列为支持）时输出不是布尔真值 0/1，而是把 self 的数值截断成 UINT8 写入：[100,200,300,400]→[100,200,44,144]（300%256=44）。
- **影响对象**：数值结果（静默错误）
- **影响详情**：fp16[2x4] dim=0 归约：1..8→[1,2,3,4]，100..400→[100,200,44,144]，0.1..0.8→[0,0,0,0]；BOOL 出参正确 [1,1,1,1]。FLOAT/BF16/BOOL/INT32/INT64 等 self dtype 同样错，静默脏数据。
- **改进措施**：检测 out dtype 变异对照 BOOL vs UINT8，全非零输入结果必须全 1。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3963
- **关联**：cross:INF-2176

### TRN-0436 `opsmath_randperm_dtype_boundary_whole_output_unwritten` Randperm n=dtype 上限输出整块未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnRandperm
- **原因行为**：n 等于输出 dtype 上限值（INT8 128/UINT8 256/INT16 32768）时两段返回 0 但输出整块不写；n≤上限-1 全部正常，边界规律为 n==dtype_max+1 触发。
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：INT8 n=128、UINT8 n=256、INT16 n=32768 均返回 0/0/0 且写入字节=0（预填 0xFF 全保留）；INT8 127、UINT8 255、INT16 32767、FP16 2049、BF16 257、FP32 5000 全部正确，缺陷值在资料声明支持面内。
- **改进措施**：检测 n 扫 dtype 边界 {max-1, max, max+1} + 金丝雀统计写入字节。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3911

### TRN-0438 `opstransformer_gbsa_metadata_maxqseqlen_mismatch_507018` BlockSparseAttnMetadata maxQSeqLen 设备错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / BlockSparseAttnMetadata
- **原因行为**：TND 下 maxQSeqLen 传非负但小于每 batch Q 存储长度时两段返回 0，kernel 以错误长度寻址，同步段报 507018 设备内存错误；资料允许该取值，校验缺失。
- **影响对象**：可用性/进度；数值结果（报错）
- **影响详情**：TND 下 maxQSeqLen 传非负但小于每 batch Q 存储长度时，两段均返回 0，同步报 507018 设备内存错误；传 -1 或 8（=每 batch 存储长度）则 0/0/0 且 metadata 头 magic 正常。batch=1、totalQBlocks=8 最小化仍复现。
- **改进措施**：检测 maxQSeqLen 扫 { -1, 1, 正确值 } 三点对照同步返回码。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6713

### TRN-0439 `opstransformer_gmm_v5_grouplist_last_value_unchecked` GroupedMatmulV5 groupList 末值越界不校验

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnGroupedMatmulV5
- **原因行为**：Tensor 版 groupList 末值不校验：V5/V4/V3/WeightNz 分支只查长度/dtype 后直接 return SUCCESS，末值≤x 第一维的约束只在 int-array 分支；末值>M 仍两段 0 并执行。
- **影响对象**：数值结果（静默错误）
- **影响详情**：groupList 末值 40>M=32 时 0/0 且输出被写出；kernel 按 groupList 取行区间越过 x 末行，同用例 memcheck 已见合法输入下 illegal read of size 256。
- **改进措施**：检测 groupList 末值变异扫描 + mssanitizer memcheck。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6708

### TRN-0440 `opsmath_randint_negative_from_bucket_shift` 整数随机 from<0 取值域整体右移一位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / InplaceRandom/Uniform
- **原因行为**：整数 dtype 且 from<0 时取值域整体右移一位：from 桶计数 0、0 桶翻倍、均值抬高；多个整数 dtype 与 out-of-place 变体一致，负 from 未做映射修正。
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：[-5,5) 采样 8192 次：from 桶 0、0 桶 1605（其余约 819）；[-1,0) 全部输出 0（期望全 -1）；均值 0.073 vs 期望 -0.50。
- **改进措施**：检测 from<0 直方图三桶对照（from 桶/0 桶/其余桶）+ 均值检验。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3910；https://gitcode.com/cann/ops-math/issues/3919

### TRN-0442 `opstransformer_dense_lightning_indexer_softmax_lse_bsnd_tail_unwritten` LightningIndexerSoftmaxLse BSND 尾部未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / DenseLightningIndexer
- **原因行为**：BSND 分支在 actualSeqLengthsQuery[b]<S1 时不写 softmaxMaxOut/softmaxSumOut 尾部；同语义 TND 分支已补零，BSND 缺该行为。
- **影响对象**：数值结果（数值异常）
- **影响详情**：出参预填 NaN 后调用，尾部 8/16（asq=8）或 15/16（asq=1）元素保持 NaN；两段返回 0；TND 对照组正确补零。
- **改进措施**：检测 出参预填 NaN，对照 TND/BSND 两 layout 的尾部写入。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6711

### TRN-0443 `opsmath_cumsum_default_nondeterministic_bitpatterns` Cumsum 默认路径位模式非确定违反资料承诺

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnCumsum
- **原因行为**：默认确定性配置下同一输入连续 5 次执行输出 5 种位模式（FNV 哈希各不相同）；ACL_OPT_DETERMINISTIC=1 后 5 次同一哈希。资料约束写明「aclnnCumsum默认确定性实现」。
- **影响对象**：数值结果；数值结果（不可复现）
- **影响详情**：fp32[1024,8] dim=0 默认配置 5 次输出哈希 b336efea…/539fed0d…/e8a3a534…/3ed6d0f3…/7ef87852… 全不同；det=1 后 375ece58… ×5。
- **改进措施**：检测 同输入重复执行哈希比对（≥5 次）；确定性开关对照。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3907；https://gitcode.com/cann/ops-math/issues/3908

### TRN-0444 `op_plugin_foreach_noncontig_view_silent_noop_training` torch_npu _foreach_ 非连续视图静默不生效（训练侧）

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / torch_npu / _foreach_* 快路径门控
- **原因行为**：foreach 快路径门控只检查 is_non_overlapping_and_dense、不检查连续性，转置等非连续视图穿透进入 aclnn 快路径后就地加法静默不执行；修复 MR 收紧门控为非连续走慢路径。
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：_foreach_add_ 对转置张量无报错、存储不变、maxabs 3.38；下游 fused 优化器/AMP 对非连续权重视图的更新静默丢失（权重冻结）；三芯逐位同错。
- **改进措施**：检测 非连续视图 foreach 前后 allclose 断言；95 格矩阵探针（修复 PR 附带 probe_foreach_nc.py）。；修复 修复 PR https://gitcode.com/Ascend/op-plugin/merge_requests/6099 （open，未合入）：门控加 is_contiguous 合取，非连续走上游慢路径；三芯验证 17/19 成员转置列转绿。
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/640；https://gitcode.com/Ascend/op-plugin/merge_requests/6099
- **关联**：cross:INF-2169

### TRN-0445 `op_plugin_sdpa_bool_mask_full_masked_row_uniform` SDPA bool 掩码全遮行输出均匀分布而非 0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / torch_npu / SDPA bool 融合 kernel
- **原因行为**：bool 融合 kernel 对整行 max=-inf 做 clamp，softmax 退化为对该行 key 的均匀分布（≈v.mean）；CPU 语义为输出全 0 行。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：bool attn_mask 有全遮 query 行（padding 等）时，NPU 该行输出非零实值＝对该行 key 的均匀 softmax（v.mean，allclose 5.96e-08），CPU 为全 0 行；加性 -inf 掩码遮 query 行两端一致全 0，仅 bool 路径受影响。
- **改进措施**：检测 构造全遮 query 行四象限对照（bool/additive × query/key）。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/642；https://gitcode.com/Ascend/op-plugin/issues/896
- **关联**：cross:INF-2190

### TRN-0446 `opsmath_divmod_double_mode01_fp32_downgrade` DivMod DOUBLE mode=0/1 静默降级 FP32 计算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：算子/内核 / cann / aclnnDivMod
- **原因行为**：CompatibleInferDivModeDtype 只有 FLOOR 分支保留 DOUBLE，mode=0/1 落入不含 DOUBLE 的白名单降到 DT_FLOAT：DOUBLE 输入被降级 FP32 计算，无报错。
- **影响对象**：数值结果（静默错误）
- **影响详情**：mode=0/1 时 1/3 输出 0.33333334（fp32 值）而非双精度 0.33333333333333331，与 fp32 结果逐位相同、与 fp64 差 1e-8 量级；同一接口 mode=2（floor）时 DOUBLE 结果正确。
- **改进措施**：检测 非整除用例（如 1/3）与 fp64 参考对拍；同一接口跨 mode 对比。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/3946
- **关联**：cross:INF-2646

### TRN-0454 `groupnorm_fp32_illconditioned_rstd_nan` GroupNorm 族 fp32 病态输入 rstd 抵消致整块 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：算子/内核 / cann / GroupNorm/GroupNormSilu
- **原因行为**：fp32 下组内方差远小于均值平方时，方差计算灾难性抵消成负或 0，rstdOut 变 NaN 或 1/sqrt(eps)，out 整块 NaN，两段接口返回 0 无错误码。
- **影响对象**：数值结果；隐状态；训练信号（数值异常）
- **影响详情**：合法 fp32 输入（如 x=1000±0.01，满足资料全部约束）下 GroupNorm/GroupNormSilu 输出整块 NaN 且无任何报错；同形状良态输入正常，激活分布漂移到病态区间即静默产出 NaN。
- **改进措施**：检测 监控 norm 层 mean²/var 比与输出 NaN；上游用例（50±0.001、1000±0.01）可作探针；修复 待定（#7334/#7347 均 open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7334；https://gitcode.com/cann/ops-nn/issues/7347
- **关联**：cross:INF-2203

### TRN-0455 `batchnorm_extreme_numeric_accuracy` BatchNormExt2/BN3D 极端数值三精度缺陷

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：算子/内核 / cann / BatchNormExt2、BN3DUpdate
- **原因行为**：三缺陷：rstd 中间量 v∈(8.5e37,3.4e38] 下 denormal 被 FTZ 清零；Welford 归约 x 与 mean 相等（含 ±inf）时 NaN 污染累加；BN3D 方差直接相减量级接近时抵消放大。
- **影响对象**：数值结果；隐状态；训练信号（静默错误）
- **影响详情**：极端数值输入下 BN 前向/训练更新精度崩坏：rstd 清零后输出 y 精确等于 offset；inf 输入把 NaN 写进滚动统计扩散到后续 batch；方差抵消使更新结果与 golden 不一致。无报错。
- **改进措施**：检测 BN 输出 golden 对拍覆盖 var+eps∈(8.5e37,3.4e38]、x==mean（含 ±inf）、square_sum≈(sum/num)² 三类输入；修复 修复 MR https://gitcode.com/cann/ops-nn/pull/12611 已 merged（2026-10-26，随 ops-nn 后续发布，版本未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7314；https://gitcode.com/cann/ops-nn/pull/12611；https://gitcode.com/cann/ops-nn/merge_requests/14219；https://gitcode.com/cann/ops-nn/issues/10174；https://gitcode.com/cann/ops-nn/issues/10498；https://gitcode.com/cann/ops-nn/issues/12729

### TRN-0456 `inplace_adagrad_v2_tail_accum_and_tiling_overflow` AdagradV2 尾块 accum 错值与 tiling 溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：算子/内核 / cann / InplaceApplyAdagradV2
- **原因行为**：kernel 端 accum UB 搬运用裸三参 DataCopy（按 32B 向下取整），numel%8≠0 时尾部元素被丢弃、回写取到错误数据；tiling 端 coreNum 计算另有有符号乘法溢出。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：参数元素数非 8 对齐时 accum（二阶矩）输出尾部 numel%8 个元素为错值（135/135 用例零例外，var 输出恒正确），单元素张量即触发；优化器状态静默错位后训练轨迹偏离。
- **改进措施**：检测 对 numel%8≠0 参数检查 accum 尾部与 golden；TTK/GEIR 双通路失败集逐名一致可定位 kernel；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-nn/merge_requests/12905（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7427；https://gitcode.com/cann/ops-nn/issues/7428；https://gitcode.com/cann/ops-nn/merge_requests/12905

### TRN-0458 `block_sparse_mask_offset_uint32_wrap` BlockSparseAttention 超大掩码偏移回绕错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：算子/内核 / cann / block_sparse 偏移计算
- **原因行为**：超大 blockSparseMask 时偏移计算使用 32 位整型，掩码规模使偏移超过 2^32 后按模回绕，掩码索引错位、注意力输出精度劣化；修复 MR 提升整型宽度。
- **影响对象**：数值结果（静默错误）
- **影响详情**：超长序列/超大稀疏块掩码下 block_sparse_attention 输出精度劣化，无报错；训练使用长序列稀疏注意力时前向/反向静默错。
- **改进措施**：检测 大掩码 shape 与 golden 对拍；监控偏移量是否接近 2^32；修复 master !14632 已合入；9.2.0 同步修复 !15196 已 merged（2026-11-03）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6766；https://gitcode.com/cann/ops-transformer/merge_requests/14632；https://gitcode.com/cann/ops-transformer/issues/9386
- **关联**：cross:INF-2197

### TRN-0459 `acos_grad_tiling_dtype_check_and_wraparound` acos_grad tiling 混 dtype 错读与块参数回绕

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：算子/内核 / cann / acos_grad tiling（arch35）
- **原因行为**：tiling 只校验输入 y 的 dtype，dy/z 一致性未校验，kernel 按 y 的模板类型解引用 dy/z，混合 dtype 错读；块参数先运算后窄化 uint32，超大 shape 回绕只覆盖前 512 元素。
- **影响对象**：梯度（静默错误）
- **影响详情**：y=fp32、dy=fp16 的 AcosGrad 被静默放行产出错梯度；元素总数 ~2^41 量级时只算前 512 个元素其余保持旧值，均无报错。同族 asin_grad 已正确校验且全程 int64 可对照。
- **改进措施**：检测 对 dy/z dtype 组合与超大 totalLength 构造负例校验 tiling 拒绝；对照 asin_grad；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-math/merge_requests/6747（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/4085；https://gitcode.com/cann/ops-math/issues/4087；https://gitcode.com/cann/ops-math/merge_requests/6747
- **关联**：cross:INF-2201

### TRN-0474 `ascend_pytorch_scatter_add_race_loss` aclnnScatterAdd 多对一累加偶发丢失贡献

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / torch_npu / aclnnScatterAdd 多对一累加
- **原因行为**：NPU 上 Tensor.scatter_add_（aclnnScatterAdd）在多对一冲突写时偶发输出错误：固定种子输入多数运行通过、偶发失败（66519 用例 1 次）；根因为推断，竞态类最可能、设备级偶发计算错误次之，待复现确认。
- **影响对象**：梯度；数值结果（不可复现）
- **影响详情**：Embedding grad_sample 偶发整行 15 维偏差 0.0405，超容差约 400 倍，远超 ~1e-6 的累加顺序差；算子日志无 ERROR。触发：A3/CANN 9.2.0/torch_npu 77169f23 的 scatter_add_ 多对一冲突写，并发关联未证实。
- **改进措施**：检测 固定种子循环跑 per-sample 梯度对照（batch=1 循环 vs 整 batch）统计失败率；线上可对 embedding 梯度行做和校验；修复 待定（issue open 2026-10-27；CI 偶发 1/66519，未定位到算子提交）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5667

### TRN-0475 `opstransformer_block_attn_res_prepare_subnormal_nan` BlockAttnResPrepare eps 次正规数时输出全 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / aclnnBlockAttnResPrepare
- **原因行为**：eps 为 fp32 次正规数（0<eps<1.17549435e-38）且 blockRes 全 0（均合法、通过第一段校验）时三个输出全 NaN、两段返回 0；eps 下溢为 0 时第一段不报 161002 而 workspaceS
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：0<eps<fp32 最小正规数时输出静默全 NaN（实测 1.1e-38/1e-40/1e-45 三档均 NaN、1.2e-38 正常），ACLNN_SUCCESS 返回，NaN 沿下游 softmax/残差扩散。
- **改进措施**：检测 eps 接近 1e-38 的调用点对输出做 NaN 断言；两段返回 0 不代表输出正确；修复 待定（issue open 2026-10-27，master 2026-10-23 版本仍含此实现）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6785
- **关联**：cross:INF-2221

### TRN-0476 `opstransformer_fcel_vocab0_ub_overlap` FusedCEWithMaxSum 词表维 V=0 静默错值

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / fused_ce_with_max_sum
- **原因行为**：V=0 时 InitParams 的 else 分支只申请 sumExpLogits/predictedLogits 的 UB buffer、漏申请 logitsMax；BtCompute 仍无条件 GMToUB 搬 logitsMax
- **影响对象**：训练信号（静默错误）
- **影响详情**：V=0 时 lossOut = ln(logitsMax) - predictedLogits：实测 ln(0.5)-0.25=-0.943 而非期望 ln(2.0)-0.25=0.443（logitsMax 数值被当 sumExpLogits 用）；两段均返回 0，无告警。
- **改进措施**：检测 词表维为 0 的分片（VP 空分片）对 lossOut 抽查与解析公式对照；修复 待定（issue open 2026-10-27；第一段应返回 161002 或修 UB 分配）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7446；https://gitcode.com/cann/ops-nn/pull/13086；https://gitcode.com/cann/ops-nn/issues/7447
- **关联**：cross:INF-2289

### TRN-0480 `opsmath_pdist_p_inf_all_nan_legacy_tbe` aclnnPdist p=+inf 返回 0 输出全 NaN（legacy 

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / pdist legacy TBE 内核
- **原因行为**：A2+CANN 9.2.0 只带 ops_legacy/pdist 旧 TBE 实现：pdist_sum_process 用 ln(sum)*(1/p) 收尾，p=+inf 时 1/inf=0、ln(sum)=inf
- **影响对象**：数值结果（数值异常）
- **影响详情**：p=+inf（切比雪夫距离，资料声明值域 [0,+∞] 内的合法语义）时 out 全 NaN、两段返回 0 无任何报错/日志；同输入 p=2 结果正确。NaN 向聚类/异常检测/loss 下游扩散。
- **改进措施**：检测 p=inf 调用后对 out 做 NaN 断言；torch_npu 2.14 交叉验证同现象；修复 待定（master AscendC 内核 ReduceMax 分档已存在，未随 9.2.0 发布到 A2；issue open 2026-10-27）
- **来源**：https://gitcode.com/cann/ops-math/issues/4104

### TRN-0481 `opsmath_floor_divides_int_float_silent_precision_loss` InplaceFloorDivides 整型配浮点标量静默降精度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / aclnn_floor_divide dtyp。
- **原因行为**：InferFloorDivTensorScalarDtype 在非 RegBase 平台返回 PromoteType(int,fp32)=fp32；CalcFloorDivides 先把整型输入 Cast 到 fp32（大整数降精度）、
- **影响对象**：数值结果（静默错误）
- **影响详情**：整型张量 floor_divide 浮点标量：int32 ±1 偏差、int64 偏差最大 89478485（相对 2^-25，恰落 fp32 表示精度）；同值整型标量精确。PyTorch CPU 对该组合抛 RuntimeError 前置拒绝，NPU 选择接受并降精度；两段返回 0 无告警。
- **改进措施**：检测 整型输入配浮点标量的 floor_divide 输出与整数下取整参考对照（|err| 检查）；修复 待定（issue open 2026-10-27；建议对齐 CPU 前置拒绝或按整型精度计算）
- **来源**：https://gitcode.com/cann/ops-math/issues/4123

### TRN-0482 `opsmath_pdist_forward_tail_oob_write` PdistForward 出参非 32B 对齐尾部越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / pdist_forward 尾块搬运
- **原因行为**：aclnnPdistForward 在出参字节数非 32B 对齐时尾部越界写（最多 20 字节），写坏 out 之后分配的内存；无报错。
- **影响对象**：数值结果（静默错误）
- **影响详情**：out 尾元素数使总字节数非 32B 对齐时，越界写最多 20 字节——静默破坏 out 之后分配的张量数据；无报错。
- **改进措施**：检测 out 缓冲后放置 canary 张量对比；非 32B 对齐 out 案例对照 CPU；修复 待定（issue open 2026-10-27，详情以正文为准）
- **来源**：https://gitcode.com/cann/ops-math/issues/4106

### TRN-0483 `opsmath_round_decimals_int_negative_wrong` InplaceRoundDecimals 整型负 decimals 结果错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / round_decimals 整型通路
- **原因行为**：aclnnInplaceRoundDecimals 在整数 dtype+负 decimals 下未按四舍五入到指定位数执行：INT32 通路忽略 decimals（输出恒等），INT64 通路输出不等于恒等/截断/半偶舍入且正负不对称。
- **影响对象**：数值结果（静默错误）
- **影响详情**：整型输入配负 decimals 的原地 round 结果静默错误：int32 恒等（该舍入的没舍）、int64 错值且正负不对称；无报错。
- **改进措施**：检测 整型+负 decimals 组合与 Python round 参考对照；修复 待定（issue open 2026-10-27）
- **来源**：https://gitcode.com/cann/ops-math/issues/4121

### TRN-0486 `opstransformer_pfa_310p3_fp16_o_acc_overflow` PFA 310P3 fp16 高性能模式 O 累加溢出 +Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / prompt_flash_attention。
- **原因行为**：fp16+HighPerformance 下 mmOutputType/computeType 为 half，O 累加（未归一化加权和）超 FP16 上限 65504 溢出为 +Inf（实测 position 1871 处 1872×3
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：长序列（累加元素数×幅值超 65504）时 O 输出 +Inf，经 softmax 归一化扩散为 NaN/错值；无报错。
- **改进措施**：检测 fp16 高性能模式 + 长序列时对 O 输出 Inf/NaN 断言；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/14683（open，2026-10-27）——新增 oAccType：非 MSD 且 T==half 时为 float；O 累加迁 FP32 独立缓冲（oAccBuff_/oAccTmpF_），补两处 seed 与输出 cast，tiling 两处 UB 预算新增
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/14683

### TRN-0487 `op_plugin_oob_index_family_no_indexerror` op-plugin 越界索引族无 IndexError 静默丢/污染

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / torch_npu / index_put_/embedding/ga。
- **原因行为**：越界索引在 torch 语义应抛 IndexError；NPU 全芯全族无一例同型抛错——写侧 index_put_(idx=99) 在 950PR/2.9.1 无异常且载荷凭空消失（哨兵 20/20 未触）
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：用户常见笔误（索引越界）在 2.9.1（950PR）上=写侧载荷静默丢失，读侧=静默读回表外内存实值/静默零/张量内错位值；2.7.1 附加 index_select 设备死；embedding 越界三芯一致 NO-RAISED 返回表外实值；语法糖路径不受影响。
- **改进措施**：检测 数据管线入口对 index 做 min/max 断言（CPU/NPU 行为分叉）；embedding 输出抽样与权重行对照；修复 待定（issue open 2026-10-27，三芯×六变体证据矩阵；修复方向=API 路径对齐语法糖的边界检查）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/651
- **关联**：cross:INF-2219

### TRN-0488 `op_plugin_maxpool_indices_int8_wraparound` max_pool indices int8 三芯分裂环绕溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / torch_npu / max_pool1d/2d indices d。
- **原因行为**：max_pool1d/2d(return_indices=True) indices dtype 三芯分裂：CPU 契约 int64、950PR/2.9.1 int32、2.7.1 双芯 int8。
- **影响对象**：数值结果（静默错误）
- **影响详情**：2.7.1 双芯 64×64 输入 kernel2 下负索引 512/8320（6.2%，双芯 log 逐字一致）；224×224 输入几乎全部索引损坏；indices 是公开契约输出，检测头反查/特征定位拿到负索引引发错位或越界读，全程无报错。
- **改进措施**：检测 indices dtype 与 CPU 对照断言（int64）；大输入负索引计数；修复 A5 修复 PR https://gitcode.com/Ascend/op-plugin/merge_requests/6104（open，2026-10-27）——Ascend950 max_pool1d/2d indices 改 int64（前向 values/indices/反向梯度与 CPU 一致验证）；A2/A3 维持 int32、2.7.1 int8 未覆盖；同源 A5 issue #647
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/652；https://gitcode.com/Ascend/op-plugin/issues/647；https://gitcode.com/Ascend/op-plugin/merge_requests/6104
- **关联**：cross:INF-2220

### TRN-0490 `opsmath_sinc_subnormal_nan` sinc 算子 subnormal 输入产生 NaN 输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / sinc SIMT kernel
- **原因行为**：950PR SIMT kernel（SincSimtCompute）原实现只对 x==0.0f 输出 1；当 |x| < 2^-126/π 时 PI*x 下溢为 fp32 次正规数
- **影响对象**：数值结果（数值异常）
- **影响详情**：接近 0 的次正规输入（|x|<2^-126/π）得到 NaN 而非 1.0；无报错，NaN 沿下游扩散。
- **改进措施**：检测 sinc 输出 NaN 断言（输入含极小值时）；修复 已修复：https://gitcode.com/cann/ops-math/pull/6625（关联 PR；issue #4096 已 closed，2026-10-27）
- **来源**：https://gitcode.com/cann/ops-math/issues/4096；https://gitcode.com/cann/ops-math/pull/6625

### TRN-0491 `opsmath_xlog1py_precision_uninit_const` xlog1py 精度问题与 constantValue 未初始化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / xlog1py kernel
- **原因行为**：ops-math xlog1py 算子存在精度问题与 constantValue 未初始化问题（修复 PR 自述勾选 Bug 修复；细节未在正文展开）。
- **影响对象**：数值结果（静默错误）
- **影响详情**：xlog1py 输出精度偏差；constantValue 未初始化意味着特定路径下参与计算的常量可能是未定义值——静默错值风险。
- **改进措施**：检测 xlog1py 输出与 libm 参考对照（边界输入区）；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/6723（open，2026-10-27）——修复精度问题与 constantValue 未初始化；细节未在 PR 正文展开
- **来源**：https://gitcode.com/cann/ops-math/merge_requests/6723

### TRN-0492 `opsmath_remainder_fractal_nz_silent_accept` Remainder 静默接受 FRACTAL_NZ 按 ND 解释

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / cann / remainder 格式校验
- **原因行为**：aclnnRemainderTensorTensor 资料声明「数据格式支持 ND」，实测 FRACTAL_NZ 被静默接受并按 ND 线性解释——NZ 分块布局内存被线性读取，输出系统性错值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：NPU 上向 aclnnRemainderTensorTensor 传入 FRACTAL_NZ 布局张量时不报错不拒绝，接口返回成功，但分块布局内存被按 ND 线性语义解释计算，输出系统性错值；文档声明仅支持 ND，与实现分叉。
- **改进措施**：检测 NZ 布局输入的输出与稠密参考对照；调用前显式断言 format==ND；修复 待定（issue open 2026-10-27，Documentation 类但实测行为缺陷：要么校验拒绝要么文档声明支持）
- **来源**：https://gitcode.com/cann/ops-math/issues/4114；https://gitcode.com/cann/ops-math/issues/4126

### TRN-0493 `op_plugin_stft_gelu_error_over_budget` conv/Stft 融合内核近似致 gelu/stft 误差超预算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：算子/内核 / torch_npu / conv/Stft 融合内核近似
- **原因行为**：op-plugin conv/Stft 融合内核采用近似实现，gelu→stft 级联累计误差超预算；eager 纯 stft 主路径 72/72 PASS（maxabs≤2.67e-05）不受影响。
- **影响对象**：数值结果（静默错误）
- **影响详情**：gelu/stft 级联输出误差超出容差预算，音频/谱特征类训练特征值偏差；无 crash。
- **改进措施**：检测 gelu→stft 链路输出与 CPU 参考逐点误差监控；修复 待定（issue open 2026-10-27，与 !6097（stft eager 注册+组合内核）关系为「正交」；数值策略待上游定夺）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/649

### TRN-0500 `trl_chunked_logprob_support_underflow_inf_grad` TRL chunked logprob 支持集远低于最大 logit 时下溢

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-10-29

- **原因对象**：算子/内核 / trl / ChunkedLogProbFunction
- **原因行为**：support_ids 的 support_sum_exp 相对全词表行最大值累加；support 全部远低于行最大值时 exp(z-max) 在 fp32 下溢为 0，log 项成 -inf。
- **影响对象**：训练信号；梯度（数值异常）
- **影响详情**：行内 support 全部远低于最高 logit（约 90+）时该行 logprob 输出 0.0 而非正确值（如 -log2=-0.6931），weight.grad 含 -inf/nan；梯度按全行累加，单行即污染整个 LM 头梯度。
- **改进措施**：检测 对 support_ids 输入统计 support 内最大 logit 与全词表最大值差距；监控 fused LM head 梯度 finite 检查；修复 修复 PR https://github.com/huggingface/trl/pull/7983（open，2026-10-28）——track 支持的最大值？以 issue 正文与 PR 标题 Track the support maximum in the chunked log-prob kernel 判定，状态 open 未合入，细节未逐行核
- **来源**：https://github.com/huggingface/trl/issues/7982；https://github.com/huggingface/trl/pull/7983
- **关联**：var:TRN-0451

### TRN-0501 `opsmath_fmod_remainder_large_magnitude_collapse` CANN fmod/remainder 大数值域结果塌 0 或 -inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：算子/内核 / cann / Fmod/Remainder 标量核
- **原因行为**：fp32/bf16/int32 路径大数值域精度塌陷：|self| 约 2^24 起出错、≥2^25 整片塌 0；other 极小时返回 -inf。fp16/int64/double 正确，910B 走 ops_legacy 内置实现。
- **影响对象**：数值结果（静默错误）
- **影响详情**：fmod 是 IEEE-754 精确运算，|self|≥2^25 后结果全 0（期望交替 2/1）；16128 点阶梯扫描 other=3 失败 10068、other=5 失败 11883；x=1e30/other=1e-20 返回 -inf 违反 |out|<|other| 与符号不变量。
- **改进措施**：检测 对含大数值取模的算子输出与 CPU torch.fmod/remainder 对照（2 的幂×小 other 是敏感探针）；修复 待定（两 issue 均 open；remainder 侧 ops-math 仓库 floor_mod 的 SUPPORT_COMPUTE_UNIT 不含 ascend910b，缺陷在 CANN 内置 ops_legacy 交付路径，仓库源码修复不覆盖 A2）
- **来源**：https://gitcode.com/cann/ops-math/issues/4181；https://gitcode.com/cann/ops-math/issues/4006
- **关联**：cross:INF-2205

### TRN-0502 `opstransformer_dense_lightning_kl_grad_ws_overflow` Lightning Indexer KL 反向 workspace 越界写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-29

- **原因对象**：算子/内核 / cann / KL loss 反向 workspace 尺寸
- **原因行为**：第一段返回的 workspaceSize 小于 kernel 实际用量，kernel 写到 workspace 之外；越界写无报错（两段接口与同步均返回 0）。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：B=1 S2=5 实测越界写 96 字节（首个偏移 32，连续 3 次一致）；越界量与 S2/B 相关：S2=1→28B、S2=2→56B、S2=5→140B（B=3），S2=8（8 对齐）→0B；mssanitizer memcheck 同配置报 GM 越界写命中本算子。
- **改进措施**：检测 按 workspaceSize+4096 分配、尾部预填 0x5A 哨兵执行后回读（issue 附 C++ 一键复现）；mssanitizer --tool=memcheck；修复 待定（issue open 2026-10-28；触发量与 S2/B 相关、S2 8 对齐时不越界——短期可按对齐规避，未核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6847
- **关联**：var:TRN-0377

### TRN-0503 `opsnn_bn_training_update_v2_ftz_subnormal_nan` BNTrainingUpdateV2 次正规域 FTZ 输出 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：算子/内核 / cann / BN 更新 arch35 预计算
- **原因行为**：arch35 预计算原生 vsqrt 把次正规方差 flush 为 0（multiplier=inf、addend=NaN）、vdiv 把次正规商 flush 为 0（y=inf×0=NaN）；IEEE 参考给有限值或 ±inf。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：次正规域（batch_variance≈6.53e-40、商≈1e-39~1.5e-40）y 输出全 NaN，ttk 报 NaN/Inf mismatch；L0_045/L1_505 seed=1234 稳定复现，L1_154 数据依赖偶发（随机 square_sum 落点决定商是否入次正规区）。
- **改进措施**：检测 ttk kernel 通路 seed=1234 跑 L0_045（稳定复现）；对 batch_variance 分布做次正规域检查；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/12961 已 merged（2026-10-29T07:13Z 批次快照）：sqrt/div 关闭 FTZ 消除次正规域 NaN/Inf，48/48 PASS→已合入，发布状态未核实
- **来源**：https://gitcode.com/cann/ops-nn/issues/7578；https://gitcode.com/cann/ops-nn/merge_requests/12961

### TRN-0514 `verl_fused_kernels_skip_lm_head_logit_scaling` verl fused kernel 丢 lm_head logit 缩放

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / verl / fused 线性 CE 路径
- **原因行为**：use_fused_kernels=True 时绕过 CausalLM.forward，取 pre-lm_head hidden states 与 lm_head.weight 直接调融合核，不执行模型自带的 logit 缩放/bias
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：Granite（logits_scaling 3~16×）/Cohere（logit_scale 0.0625~0.8333）/Falcon-H1（1/25.6~1/51.2）等家族的 logprob、PPO/GRPO loss 与 KL 全部按错误尺度的 logits 计算，无报错
- **改进措施**：检测 对比 fused 与非 fused 路径的 logprob/loss；检查模型 config 中 logits_scaling/logit_scale/lm_head_multiplier 是否非默认；修复 修复 PR https://github.com/verl-project/verl/pull/8441（open，未合入）：把缩放因子折进 fused 核的 temperature 并拒绝带 lm_head.bias 的模型
- **来源**：https://github.com/verl-project/verl/pull/8441

### TRN-0517 `meg_te_fused_mlp_ignores_clamp_options` Megatron TE 融合 MLP 静默忽略 SwiGLU clamp 配置

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / megatron-lm / TEFusedMLP 系激活构造
- **原因行为**：TEFusedMLP/GroupedLinear/FusedSharedExpertMLP 构造激活时不读 clamp 选项，配置了 clamp 也静默按普通 SwiGLU 运行
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：DeepSeek-V4（clamp=c 的 silu(min(g,c))*clamp(u,±c)）与 Kimi-K3 SiTU-GLU 配置在三个融合类下输出与参考实现不同，模型 MoE/MLP 输出错且训练不报错；routed experts 路径行为正确
- **改进措施**：检测 对融合与非融合路径做同权重数值对比；检查模型输出 vs transformers 参考实现；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8640（open，未合入）：TEFusedMLP/GroupedLinear 用 TE clamped SwiGLU 算子，三类对 SiTU-GLU 显式 raise ValueError
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8640

### TRN-0518 `op_plugin_batch_norm_inference_saved_stats_uninitialized` torch_npu BN 推理保存量未初始化污染 backward

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-30

- **原因对象**：算子/内核 / torch_npu / native_batch_norm 保存量
- **原因行为**：推理模式保存量值未按 mean/rstd 填充；no_stats 未注册 NPU 内核走 CPU 回退返回 rstd，而 NPU backward 按 variance 消费
- **影响对象**：梯度（静默错误）
- **影响详情**：混合精度/推理态 BN 前向后接反向时梯度数值错误；修复前 8 项保存量检查全失败（fp16/fp32 × default/out × JIT 两设置）
- **改进措施**：检测 对 BN 前向保存量与 running_mean/rsqrt(running_var+eps) 对拍；CPU 参考对比梯度；修复 见 issue 修改方案（ACL/OpAPI 推理调用后填充保存量、低精度 fp32 中间计算、新增 no_stats NPU 内核并拒绝 training=True 以外的推理请求）；op-plugin 原生回归 20/20、torch-npu 严格编译回归 42/42 通过（issue 报告，未见独立修复 PR 链接）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/661；https://gitcode.com/Ascend/pytorch/issues/6816
- **关联**：var:TRN-0149；cross:INF-2790

### TRN-0519 `fast_gelu_grad_fp32_large_input_nan` CANN FastGeluGrad fp32 大有限输入返回 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / fast_gelu_grad arch35
- **原因行为**：arch35 反向实现先算 -1.702*x 再乘 sigmoid(x)-1，有限 fp32 输入接近最大值时中间量上溢 ±Inf，0*Inf 得 NaN，而该处导数数学上仍有限可表示
- **影响对象**：梯度（数值异常）
- **影响详情**：x=±finfo(float32).max、dy=1 时输出 NaN（参考值 1/0）；331 元素实测 150 个数值不符；训练梯度被 NaN 污染
- **改进措施**：检测 对激活值大的样本监控梯度 NaN；golden 对拍（golden.py 同样运算顺序会漏检，需修 golden）；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/13091（open）：先形成有界乘积 s*(s-1) 再乘有限 x 和 -1.702，并同步修 golden 与 UT 生成顺序；修复树 96 用例通过（报告者验证）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7727；https://gitcode.com/cann/ops-nn/pull/13091；https://gitcode.com/cann/ops-nn/merge_requests/13567；https://gitcode.com/cann/ops-nn/issues/12614

### TRN-0521 `aclnn_rsub_int64_alpha_int32_narrowing` CANN Rsub int64 alpha 窄化丢系数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / aclnnRsub IsScalarOne 判等
- **原因行为**：IsScalarOne 对整型 alpha 用 ToInt32()==1 判等，ACL_INT64 alpha 数值超 int32 范围但低 32 位恰为 1 时返回 true，算子走快路径丢弃 alpha，输出塌成 other-self
- **影响对象**：数值结果（静默错误）
- **影响详情**：误差量级 self_i*(alpha-1)，实测 1.29e11；A2 910B2、CANN 9.2.0、ops-math 1b415030
- **改进措施**：检测 int64 alpha 大值调用后与参考对比；扫描调用侧 alpha 来源；修复 待定（issue open；同文件 #4247 Rsubs 变体同病，待修）
- **来源**：https://gitcode.com/cann/ops-math/issues/4254；https://gitcode.com/cann/ops-math/issues/4247
- **关联**：cross:INF-2277

### TRN-0524 `gelu_mul_noncontiguous_out_silent_wrong_write` GeluMul 非连续 out 静默错写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / gelu_mul 输出布局处理
- **原因行为**：aclnnGeluMul 的 out 传非连续 Tensor（资料声明不支持）时不拒绝也不转换，kernel 按连续布局写入，调用方按自己的 stride 读回错位值；两段接口均返回 0
- **影响对象**：数值结果（静默错误）
- **影响详情**：out stride=[16,2] 时 max|diff|=1.556（strided[1]=contig[2]、strided[2]=contig[4] 模式对上）；Ascend910B3、CANN 9.2.0
- **改进措施**：检测 以非连续 out 调用后按原 stride 读回与连续基线对比；修复 待定（issue open：期望第一段 161002 或先转连续；当前行为是两者之外最差的第三种）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7668；https://gitcode.com/cann/ops-nn/issues/13629；https://gitcode.com/cann/ops-nn/issues/12593；https://gitcode.com/cann/ops-nn/issues/12586；https://gitcode.com/cann/ops-nn/issues/13817；https://gitcode.com/cann/ops-nn/issues/12620；https://gitcode.com/cann/ops-nn/merge_requests/21806
- **关联**：cross:INF-2261

### TRN-0529 `fa_score_v4_undeclared_attr_silent_default` FA Score V4 未声明属性静默默认

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / FA ScoreV4 参数校验
- **原因行为**：sparseMode=-1、innerPrecise=3 等未声明值第一段返回 0 不拒绝，-1 按 dense 执行、3 按默认处理，输出与调用意图不符
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：传错/越界属性值时注意力按默认语义静默执行：稀疏模式意图不生效（-1→dense）、精度模式不生效（3→默认），结果无报错但与调用意图不同；Ascend950PR、CANN 9.2.0-beta.2
- **改进措施**：检测 对非法属性值探针调用（sparseMode=7 应 161001）验证校验链路；比对预期稀疏/精度行为；修复 待定（issue open，期望第一段返回 161002）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6879

### TRN-0533 `ops_math_std_mean_correction_zero_var_inf` CANN StdMeanCorrection 零方差返 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / StdMeanCorrection 零方差分支
- **原因行为**：N<=correction 且归约段方差为 0 时 stdOut 返回 +Inf；资料公式与 PyTorch 同输入均为 NaN（0/0 语义），算子把 0/0 处理成 +Inf
- **影响对象**：数值结果（数值异常）
- **影响详情**：N<=correction 且方差为 0 的归约段输出 +Inf 而非 NaN；下游把 Inf 当有效值继续算，符号语义错（NaN 可被 isnan 捕获、Inf 会静默传播）
- **改进措施**：检测 构造 N=1/correction=0 方差 0 用例对拍 torch.std；修复 待定（issue open）
- **来源**：https://gitcode.com/cann/ops-math/issues/4246
- **关联**：cross:INF-2285

### TRN-0534 `reduce_mean_leaves_vector_mask_register_dirty` ReduceMean 残留 VECTOR_MASK 污染后核

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / ReduceMean high_precision
- **原因行为**：4 个 high_precision aiv kernel 结束后不复位 VECTOR_MASK 寄存器（残留 1/16/0），后续复用该 core 的 kernel 其余 lane 被屏蔽
- **影响对象**：数值结果（静默错误）
- **影响详情**：msSanitizer memcheck 每个变体稳定检出（910B3、CANN 9.2.0、master ebc07f7b9）；同仓 #4223/#4201 同型已两单，疑族级问题
- **改进措施**：检测 msSanitizer memcheck 检出 VECTOR_MASK 未复位；对 mean 后接向量算子的输出对拍；修复 待定（issue open；建议 kernel 结束前复位到默认全掩码并排查族级问题）
- **来源**：https://gitcode.com/cann/ops-math/issues/4259；https://gitcode.com/cann/ops-math/issues/4223；https://gitcode.com/cann/ops-math/issues/4201

### TRN-0535 `fa_prefill_310p_fp16_softmax_sum_overflow_inf` PromptFA 310P fp16 归一化前溢出 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / prompt FA UpdateOutput
- **原因行为**：310P fp16 高性能路径先把未归一化 fp32 累加 O cast 成 fp16 再除，均匀 softmax 时 O=n*35 超 fp16 上限溢出 +Inf
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：长序列均匀注意力下注意力输出变 +Inf（tiling key QINT8_KVFP16_OUTBF16_BSH_HIGHLEVELAPI_MDL_310TILING 触发路径）
- **改进措施**：检测 均匀 softmax 长 seq fp16 路径对拍 fp32 参考；监控注意力输出 Inf；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/14827（open）：先广播 l 在 fp32 域完成 O/l 归一化再 cast 回 fp16
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/14827

### TRN-0536 `mhc_sigmoid_one_minus_catastrophic_cancellation` CANN mhc 1-σ(z) 灾难性消去

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / mhc sigmoid 互补计算
- **原因行为**：mhc 相关 kernel 用 1-σ(z) 直接相减，大 z 时 σ(z)→1、1-σ(z) 有效位大规模丢失（灾难性消去）；数学等价式 σ(-z) 无此损失
- **影响对象**：数值结果（静默错误）
- **影响详情**：大 z 输入下泛化用例精度失败；修复改用 σ(-z) 后原失败输入通过（PR 泛化用例验证）
- **改进措施**：检测 大 z 输入泛化用例对拍 fp64 参考；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/14812（merged 2026-10-29）：1-σ(z) 替换为 σ(-z)
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/14812
- **关联**：var:TRN-0510

### TRN-0537 `topk_v2_multicore_template_flaky_precision` CANN TopkV2 多核模板偶现精度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / topk_v2 多核模板
- **原因行为**：TopkV2 多核模板存在偶现精度问题（标题级信息；PR !6831 模板未填根因细节，open 待合入）
- **影响对象**：数值结果（不可复现）
- **影响详情**：多核场景下 topk 输出偶现错值（训练侧 MoE 路由/top-p 采样依赖 topk）；具体触发面与错误形态 PR 未述
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-math/pull/6831（open，模板未填细节）
- **来源**：https://gitcode.com/cann/ops-math/pull/6831

### TRN-0540 `pytorch_npu_masked_load_padding_zero_maxpool` torch_npu masked load 补 0 坏 maxpool

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / torch_npu / NPU masked load 填充值
- **原因行为**：NPU masked load 忽略上游传入的填充值、固定补 0，最大池化 padding 应使用 -inf 却拿到 0，窗口内全 padding 时最大值与索引计算错误
- **影响对象**：数值结果（静默错误）
- **影响详情**：maxpool 边界窗口含 padding 时输出与索引静默错（-inf 哨兵被 0 替代）；PR 标题与叙事为修复描述
- **改进措施**：检测 对含 padding 的 maxpool 与 CPU 参考对比；边界窗口全 padding 用例；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/48730（open，未合入）：masked load 尊重上游填充值使 padding 用 -inf
- **来源**：https://gitcode.com/Ascend/pytorch/pull/48730

### TRN-0541 `dynamic_stitch_cross_tensor_waw_race` CANN DynamicStitch 跨张量散射 WAW

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / dynamic_stitch arch35 散射写
- **原因行为**：y 写地址由 indices 决定而核按输入张量切分，无原子操作，跨张量重复 index 由不同核并发写同一地址产生 WAW，结果取决于写序
- **影响对象**：数值结果（不可复现）
- **影响详情**：跨张量重复 index + usedCoreNum>1 时输出非确定（同输入多次运行可不同）；越界 index 造成任意偏移写；arch35 dynamic_stitch_scatter_simd.h:100-130
- **改进措施**：检测 同输入多次运行对比；构造跨张量重复 index 用例验证 WAW；修复 待定（issue open，建议加原子或按 dst 划分核；越界校验一并补）
- **来源**：https://gitcode.com/cann/ops-math/issues/4226

### TRN-0552 `opsmath_kldiv_empty_input_none_out_unwritten` KlDiv 空输入 none 模式 out 未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / aclnn_kl_div 空输入早退分支
- **原因行为**：输入为空 tensor 且 reduction=none 时走 aclnn_kl_div.cpp:190 早退分支，整段跳过 out 形状校验（仅存在于非空路径 :264），两段均返回 0 而 out 一个元素都不写
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：调用方按「返回 0 即成功」读 out 拿到未初始化/上次残留 device 内存（非 0 非 NaN 的任意值）；空 batch（尾批、动态切片）常见边界；非空对照正确返回 161002
- **改进措施**：检测 空 batch 用例读回 out 并断言全零/与 CPU 一致；监控空批次后 loss 突变；修复 待定（issue open：早退分支应同样校验 out 形状或显式写零）
- **来源**：https://gitcode.com/cann/ops-math/issues/4331

### TRN-0553 `opsnn_squaredrelu_out_contract_missing` SquaredRelu out 契约缺失错写越界

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / squared_relu out 校验/布局
- **原因行为**：out 与 input shape 不一致（[4x8]→[4x4]）不校验不拒绝，内核按 input 32 元素写完越界 16/24 元素；out 非连续（strides [8,1]）被放行且按连续写，逻辑视图 4 元素未写
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B3/CANN 9.2.0/master 59c0720c：out=[4x4]（16 元素）时两段返回 0，内核写 32 元素越界 16（out=[1x8] 越界 24）；out [2,4]/strides [8,1] 返回 0，按连续写 8 元素，第二行 4 元素仍为初始化哨兵
- **改进措施**：检测 out shape/strides 契约用例 + msSanitizer；非连续视图读回对拍；修复 待定（issue open：期望第一段 161002 或按 stride 写）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7756；https://gitcode.com/cann/ops-nn/issues/7757
- **关联**：var:TRN-0524；cross:INF-2305

### TRN-0554 `opsnn_swiglu_small_out_oob_write` SwiGlu 偏小 out 越界写 64B

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / swi_glu out 形状校验
- **原因行为**：out 形状小于由 x 推导的输出形状时无任何校验：GetWorkspaceSize 与 Execute 均返回 0，kernel 仍按 x.numel()/2 写 out 的 GM 地址越过缓冲尾部
- **影响对象**：数值结果（静默错误）
- **影响详情**：x=[2,32] dim=-1、out=[2,8]（16 元素，应 32）：msSanitizer illegal write of size 64（SwiGlu_2_high_performance_0）；out 偏大时只写前段、其余保持调用前内容，同样 rc=0；910B2/CANN 9.2.0
- **改进措施**：检测 msSanitizer memcheck；out numel 与推导值断言；修复 待定（issue open：第一段应校验 out 与推导形状一致）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7760
- **关联**：var:TRN-0524

### TRN-0555 `opsnn_scewithlogits_mismatch_labels_oob_write` SCEWithLogits labels 不一致越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / SCEWithLogits 入参校验
- **原因行为**：features/labels 形状不一致时两段接口均返回 0（非法入参被接受），内核按 labels 的行数计算，向按 features 分配的 loss/backprop 缓冲越界写
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：labels=fp32[109x1]、features=fp32[1x47] 时向 4B/188B 的 loss/backprop buffer 越界写，msSanitizer 报 72 处 illegal_write（最大 564B）（P0）；相邻内存（其他张量）被静默破坏
- **改进措施**：检测 msSanitizer memcheck；对 labels/features shape 断言一致；修复 待定（issue open，P0；期望第一段返回 161002）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7747
- **关联**：cross:INF-2298

### TRN-0556 `opsnn_swiglu_odd_split_axis_flat_offset` SwiGlu 奇数切分轴静默扁平半切

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / swi_glu_tiling 奇偶校验
- **原因行为**：切分轴奇偶校验判的是「切分轴×后续所有轴乘积」：切分轴奇数但乘积偶数被放行，kernel 按扁平化 numel/2 偏移切分（B 半起点落在行中间），与资料「按 dim 轴对半切」不符且返回 0
- **影响对象**：数值结果（静默错误）
- **影响详情**：x=[3,4] dim=0 实测 out=silu(x[0..3])*x[6..9]（应按行对半）；x=[2,3,32] dim=1 同样扁平半切；奇乘积输入被拒但错误码 561002≠资料 161002；910B2/CANN 9.2.0
- **改进措施**：检测 奇数切分轴用例对拍 CPU 参考；校验 out 与按 dim 切分语义一致；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20347（open WIP，未合入；按原分割轴检查奇偶与反向推形）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7763；https://gitcode.com/cann/ops-nn/issues/12807

### TRN-0558 `opstransformer_prompt_fa_fp16_softmax_numerator_inf` PromptFA fp16 softmax 分子溢出 inf

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / PromptFA fp16 分子累加
- **原因行为**：fp16 + HighPerformance 模式 softmax PxV 分子用 fp16 累加存储：Q/K 全零（logits≈0、softmax 均匀、exp=1）时分子=(i+1)*V 随序列长线性增长，超 65504 溢出 inf
- **影响对象**：数值结果（数值异常）
- **影响详情**：退化输入（Q/K 全零+causal+长 V 序列）输出连续 inf；修复 MR 验证 V∈{1000..16} 8 档全恢复正确值；与 TRN-0535（310P 归一化前溢出）同面不同根因
- **改进措施**：检测 Q/K 全零退化用例回归；输出有限性断言；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/14989（open：tiling 层把 fp16 输入强制切 HighPrecision fp32 累加，V 8 档验证无 inf）
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/14989
- **关联**：var:TRN-0535；cross:INF-2299

### TRN-0559 `opsmath_reducesum_bool_int64_negative_axis_missing` ReduceSum bool→INT64 负轴丢末位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / reduce_sum 负轴 promote
- **原因行为**：BOOL→INT64 分支 reduceDims 累乘未做负轴归一，负索引 size_t 越界得错值 → 误判 <2^24 → promoteType 选 fp32 累加 1670 万级布尔计数，超 2^24 后丢末位
- **影响对象**：数值结果（静默错误）
- **影响详情**：dims 用负轴（如 [-2,-1]）时和 16785409 实测 16785408；bool→int64 正轴对、负轴错；bool→int32、int32→int64 不走分支全对；和为偶数或 2^24 附近可精确表示时错误被掩盖；keepDims 无关；重复 3 次一致
- **改进措施**：检测 bool→int64 归约用正/负轴双写对拍；和大数时断言精确；修复 待定（issue open：循环内对 (*dims)[i] 做 GetPosDim 归一）
- **来源**：https://gitcode.com/cann/ops-math/issues/4298
- **关联**：cross:INF-2295

### TRN-0562 `opsmath_amp_update_scale_fp16_growth_overflow_inf` AmpUpdateScale fp16 增长溢出输出 inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / amp_update_scale fp16 溢出
- **原因行为**：fp16 增长分支（tracker+1==interval）currentScale*growthFactor 超 fp16 范围时 updatedScale 输出 inf；资料要求保持当前 scale（≥32768 一律 inf）
- **影响对象**：数值结果；优化器状态；训练轨迹（数值异常）
- **影响详情**：fp16 currentScale≥32768 且 tracker+1==interval 时 updatedScale 输出 inf，此后每步 scale 判定与梯度 skip 都在 inf scale 下运行，训练突然大面积丢梯度/回退且无明确报错，日志仅 scale 数值异常（A3 实测）
- **改进措施**：检测 监控 updatedScale 有限性；growth 分支断言输出≠inf；修复 修复 MR https://gitcode.com/cann/ops-math/merge_requests/6903（open WIP：对存储用 half 转换后检查 finiteness，CPU 差分 6 用例通过、NPU 资格待做）
- **来源**：https://gitcode.com/cann/ops-math/issues/4344；https://gitcode.com/cann/ops-math/merge_requests/6903
- **关联**：cross:INF-2307

### TRN-0563 `opstransformer_compressor_autograd_grad_all_garbage` compressor 公开入口反向梯度全错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / compressor autograd 中间量
- **原因行为**：autograd.Function.forward 内 is_grad_enabled() 恒 False，判据结构性恒 False → kernel 不写 softmax_score/kv 中间量 → backward 消费未初始化显存
- **影响对象**：梯度（静默错误）
- **影响详情**：经公开入口训练态梯度为垃圾值/NaN（实测 rel 1.1~2.8 或大形状 nan；直调内部 op rel 2.5e-3~3.5e-3 正常）；引入于 MR !13855；A3/910_93 bf16
- **改进措施**：检测 公开入口 vs 内部 op 双调用梯度对拍；backward 输出有限性断言；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/15041 （merged 2026-11-02，双缺陷同笔修复：Python grad_enabled 判据 + arch35/92 tiling GRAD_ENABLED 位）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6962；https://gitcode.com/cann/ops-transformer/merge_requests/15041

### TRN-0564 `opsnn_bn3dtrainingreduce_fp16_kahan_loss` BN3DTrainingReduce FP16 归约丢补偿量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：算子/内核 / cann / BN3DTrainingReduce 归约
- **原因行为**：FP16 短行（N≤64、R0=1）直接累加无补偿；分核路径只传 FP32 部分和、补偿量在根核合并前丢失——跨核相消输入下求和/平方和精度塌陷
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend 950 FP16 下，53×5 固定输入稳定超三方 L1 RMSE 比值门槛（比值超判据 2~3 倍，相消求和差 2e-3 量级）；相消输入 NPU=-1 vs CPU/GPU=-0.998046875；仓内 Golden 平方和另有独立参考累加误差
- **改进措施**：检测 FP16 相消输入（±1 对称）对拍 GPU；短行 N∈[53,64] RMSE 比值回归；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13131（merged：短行复用 TwoSum 补偿、分核 K=8 双链并传主值+补偿量；扩展 32 条 30 PASS/2 FAIL（1 ULP 既有问题未解））
- **来源**：https://gitcode.com/cann/ops-nn/issues/7762；https://gitcode.com/cann/ops-nn/merge_requests/13131
- **关联**：cross:INF-2308

### TRN-0565 `ascend_310p_fp32_gemm_silent_fp16_input_path` 310P fp32 GEMM/conv 静默按 fp16 输入精度计算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：算子/内核 / torch_npu / 310P Cube 路径 fp32 精度降级
- **原因行为**：310P3 上 fp32 声明的 matmul/addmm/linear/einsum/conv2d 在 Cube 路径被降为 fp16 输入+fp32 累加；allow_hf32=False 确认生效后输出逐位不变，无警告。
- **影响对象**：数值结果（静默错误）
- **影响详情**：310P3：fp32 matmul/addmm/linear/conv2d 对真 fp32 参照误差 1.995e-4~4.215e-4，超容差 4~6 倍且无报错；matmul vs fp16in 参照仅 1.471e-7，余者同形态；einsum 13/16 超差 1.9e-3~8.0e-3。
- **改进措施**：检测 fp32 GEMM 与 CPU 真 fp32 参照对拍（fp16in 参照=输入降 fp16 再升回 fp32 精算）；观察输出是否恰为 fp16 舍入值。；修复 待定（issue open：无修复 MR；A3 上 allow_hf32 开关有效、310P 失效，用户侧无规避手段）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5785
- **关联**：cross:INF-2323

### TRN-0566 `torch_npu_950pr_index_put_oob_silent_memory_corruption` 950PR index_put_/scatter_ 越界写静默腐蚀邻接内存

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：算子/内核 / torch_npu / index_put_/scatter_ 越界无校验
- **原因行为**：950PR 上 index_put_/scatter_ 的越界索引写全程无异常（call/sync/read 三相静默，8/8 档零 raise），写指针按线性偏移裸走出界、真实落到目标张量之外的物理内存。
- **影响对象**：数值结果；跨请求/跨样本数据（静默错误）
- **影响详情**：哨兵实证：越界偏移精确落到邻接缓冲（S3[871]/[65407]，值逐位相同）；scatter_ 列越界回卷覆盖靶内 63 个未触碰行；落点恰进 512B 分配隙时完全无痕。复机重跑逐位复现，紧邻目标张量（1MB 内）布置的其他张量被逐位写入用户值而无声毁掉。
- **改进措施**：检测 对 index/target 做范围断言（host 侧）；目标张量邻接布哨兵缓冲区检测写穿透；CPU 同码对照（CPU 7/7 立即 raise）。；修复 待定（issue open：期望对齐 CPU/CUDA 抛 IndexError；跨芯谱系 A3/910B3 延迟抛、310P3 全抛，唯 950PR 全静默，未见修复 MR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5786
- **关联**：cross:INF-2324

### TRN-0567 `ops_nn_embeddingbag_includelastoffset_boundary` aclnnEmbeddingBag includeLastOffset 聚合越界

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / embedding_bag offsets 边界
- **原因行为**：includeLastOffset=true 时最后一个 offset 未被当作 bag 结束边界，bag 一直聚合到 indices 末尾，把应被标记掉的尾部索引也算进去；同二进制只改该 bool 即触发。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：910B：indices={0,5,9,5,5,77,3}、offsets={0,4}，true 时 out[0]=110.28（7 个全算），期望 62.11；false 正确。800 级矩阵 133 条 true 用例全 FAIL，每条恰差一整行。
- **改进措施**：检测 includeLastOffset=true/false 双跑对照（同权重/索引/偏移，差异即暴露）；与 CPU EmbeddingBag 参照对拍。；修复 待定（issue open：按资料语义最后一个 offset 应为结束位置，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7822；https://gitcode.com/cann/ops-nn/issues/12572
- **关联**：var:TRN-0279；cross:INF-2334

### TRN-0568 `ops_math_reduce_log_sum_empty_zero_not_neginf` aclnnReduceLogSum 空输入输出 0 而非 -inf

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / reduce_log_sum 空输入早退
- **原因行为**：空 tensor（numel=0）早退分支 FillScalar(reduce, 0.0f) 把 sum 的零元当最终结果写出、跳过 log；数学语义应为 log(0)=-inf，同仓 aclnnLogSumExp 填 -INFINITY。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B2 实测：data=fp32[0,3]、axes=[0] 期望 [-inf,-inf,-inf] 实得 [0,0,0]，两段均返回 0 无告警；非空输入逐位正确；master a6d37f00 复核仍在。
- **改进措施**：检测 空 batch/空归约轴场景与 torch.log(torch.zeros(n)) 参照对拍；同族 LogSumExp 对照。；修复 待定（issue open：期望空输入填 -inf 与 aclnnLogSumExp 统一，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/4366
- **关联**：var:TRN-0552；cross:INF-2332

### TRN-0569 `ops_nn_index_int_out_shape_unvalidated` aclnnIndex 整型索引不校验 out 形状

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / aclnnIndex out 形状校验缺失
- **原因行为**：整型 indices 下 CheckShape 只对输入做 OP_LOGW 日志级提示（void 返回值被丢弃），从头到尾不校验 out 形状；out 偏小写出后静默截断，偏大返回未初始化，全部返回 0。
- **影响对象**：数值结果；跨请求/跨样本数据（静默错误）
- **影响详情**：910B 实测：3 索引真实输出 (3,4)，out 给 (0,4)/(1,4)/(2,4)/(3,5) 两段均返回 0——偏小丢行、偏大尾部未初始化；对照同一 self 的 BOOL 索引（3 个 True）在 out 失配时同样返回 0，但流同步报 507018，整型通路无任何暴露。
- **改进措施**：检测 调用后断言 out.shape 与按 indices 推导的真实形状一致；与 BOOL 索引通路或 CPU 参照对拍。；修复 待定（issue open：期望第一段返回 161002；源码锚点 index/index/op_api/aclnn_index.cpp:164，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7853
- **关联**：var:TRN-0524；cross:INF-2330

### TRN-0570 `ops_nn_gatherv3_fp64_highrank_zero_output` aclnnGatherV3 fp64 高秩输出整块全 0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / GatherV2AiCPU fp64 高秩兜底
- **原因行为**：fp64 且 self 秩≥6 时走 AICPU 兜底路径，两段返回 0 但输出整块写 0（确定性计算错误）；fp32 全秩逐位正确，fp64 秩≤4 正确、秩≥6 全 0。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B 实测 rank 扫描：fp32 rank2-8 全部 neq=0；fp64 rank6/7/8 输出 2048/8192/32768 元素全 0.0，三次重复完全一致（确定性错误非竞争）；同 rank-10 out fp32 正常而 fp64 报 561000。
- **改进措施**：检测 fp64 gather 与 CPU 参照对拍（高秩小张量即可暴露全 0）；检查输出是否全零而输入非零。；修复 待定（issue open：AICPU 兜底有 rank/精度两处缺口，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7848
- **关联**：cross:INF-2321

### TRN-0572 `ops_nn_scatter_nd_update_shape_unvalidated` aclnnScatterNdUpdate 形状约束不校验越界读静默写入

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / scatter_nd_update 约束校验缺失
- **原因行为**：对资料明写的 updates 形状与索引深度 a≤rank 两条约束不做任何校验：updates 偏小时把越界读到的值写进 varRef（静默脏写），a 超限下沉为执行期 507057。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：910B3 实测：updates 合法时正确；[2]（偏小）时 varRef 被写入越界读到的值（静默脏写）；indices [3,2]（a=2>rank=1）两段返回 0 直到流同步才 507057。
- **改进措施**：检测 调用前手动断言 updates.shape 与 indices/varRef 推导一致；写后读回与 CPU scatter_nd 参照对拍。；修复 待定（issue open：期望第一段 161002 拒绝，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7858；https://gitcode.com/cann/ops-nn/issues/12868
- **关联**：var:TRN-0524；cross:INF-2331

### TRN-0573 `ops_nn_bn3d_training_reduce_fp16_fused_kahan_loss` BN3DTrainingReduce FP16 融合归约平方和精度超差

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / BN3DTrainingReduce 归约
- **原因行为**：FP16 单 tile 融合路径每 8 个向量块先做朴素累加，块内已舍弃的低位不能由后续 Kahan 恢复；平方和输出相对 FP64 正确舍入值在部分通道低 1 ULP。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR 实测：FP16 NDHWC [12,17,12,20,10]（[-1,1]）平方和 RMSE 比值 1.732>1.5 门槛，冻结输入三次稳定失败；块参数 8→2 后 3/3 PASS（比值 1.414）；全量复测 588 条正向精度失败 0。
- **改进措施**：检测 三方精度比对（cross_check L1 判据）+ FP64 参考正确舍入值；冻结输入回归。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13229 （merged 2026-11-02）：FP16 融合路径块参数 8→2，恢复 Kahan 补偿有效性；132 条回归全过。未核实发布。
- **来源**：https://gitcode.com/cann/ops-nn/issues/7831
- **关联**：var:TRN-0564

### TRN-0574 `ops_nn_normalize_bbox_fp16_large_divisor` NormalizeBBox FP16 大除数精度错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / NormalizeBBox FP16 转换溢出
- **原因行为**：FP16 坐标、高宽（合法 INT32）超 FP16 最大有限值（65536>65504）时，旧实现先把高宽转 FP16 溢出后再相除，输出全 0；仓内 GPU 测试参考重复同样转换，把错误结果判为 PASS。
- **影响对象**：数值结果；测试判定（静默错误）
- **影响详情**：950PR 实测：boxes=FP16[1,3,4] 全 1000、shape_hw=INT32 高宽 65536，12 输出应 0.01526 实得全 0（12/12 错）；FP32 对照通过；旧 GPU 参考也输出 0 致 cross_check 误判 PASS。修复参考后旧内核 FAIL。
- **改进措施**：检测 提升精度数学参考对照（勿复刻 kernel 的 dtype 转换路径）；FP32 对照组。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13275 （open）：修 FP16 大除数精度并补 Host 推导校验；26 条小用例三 Kernel 路径 + 26 条 GE 用例 PASS。未核实发布。
- **来源**：https://gitcode.com/cann/ops-nn/issues/7869
- **关联**：cross:INF-2335

### TRN-0575 `ops_nn_unique_valueout_dtype_unvalidated` aclnnUnique/Unique2 不校验 valueOut dtype

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-01

- **原因对象**：算子/内核 / cann / unique valueOut 校验缺失
- **原因行为**：CheckDtypeValid 不校验 valueOut：dtype 与 self 不一致时两段式接口返回 0，输出为位模式错读的脏数据；同族 aclnnUniqueConsecutive 同输入正确返回 161002，行为不一致。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B2 实测：self=FP32[8]、valueOut=FP16 两段均返回 0，拿到脏数据无错误码；资料错误码表明写 self 或 valueOut dtype 非法应 161002；四接口行为不一致。
- **改进措施**：检测 调用前断言 valueOut.dtype==self.dtype；与同族 UniqueConsecutive（会正确拒绝）或 CPU 参照对拍。；修复 待定（issue open：期望补齐 valueOut dtype 校验，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7867
- **关联**：var:TRN-0524；cross:INF-2339

### TRN-0579 `opsnn_mhc_pre_sinkhorn_premix_grad_dropped` MhcPreSinkhorn 无 premix 时 h_pre 梯度被丢弃

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / cann / MhcPreSinkhornPremix
- **原因行为**：backward 在保存的 premix 为 None 时把 grad_pre 置 None，外部经 h_pre 回传的下游梯度被静默丢弃；no-premix 路径只归约内部 dPre，无法合并下游贡献
- **影响对象**：梯度（静默错误）
- **影响详情**：两次调用链（首次 premix=None、下次消费其 h_pre）中 x/phi/alpha/bias 梯度不完整，训练静默错梯度
- **改进措施**：检测 构造两次调用链仅从第二次的 h_in 反传，与纯 PyTorch 参考实现比对首次调用的梯度；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/15097（open，未合入）：premix 缺省且有 grad_h_pre 时反向改用保存的 h_pre 作为 preMix 并把内部 dPre 以 float32 加回 gradPre，附回归用例与 PyTorch 参考比对（未核实合入）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7006；https://gitcode.com/cann/ops-transformer/merge_requests/15097

### TRN-0582 `torchnpu_310p_kthvalue_fp16_quantized` 310P kthvalue 值路径走 fp16 内部表示

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / torch_npu / kthvalue
- **原因行为**：fp32 输入的 kthvalue 返回值不是输入中的元素，恰为真值的 fp16 舍入值（k=1/5/32 全命中）；索引路径 int64 正确；同族 sort/topk/median/min 同输入逐位干净
- **影响对象**：数值结果（静默错误）
- **影响详情**：选择类算子返回不存在于输入中的数，310P3 独有（A3/910B3/950PR 三芯对照全干净）；量化面不限于 Cube/GEMM 路径
- **改进措施**：检测 kthvalue 返回值与『输入在该索引处的真值』比对（索引正确可直接定位）；或与 fp16 舍入参照对拍；修复 待定（issue open，未见修复）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5787
- **关联**：cross:INF-2350；cross:INF-2323

### TRN-0583 `opsnn_adaptive_avg_pool2d_h0_success_unwritten` AdaptiveAvgPool2d 空 H 维成功返回但输出未写

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / cann / aclnnAdaptiveAvgPool2d
- **原因行为**：self 的 H=0（如 [1,2,0,8]）时两段均返回 0，输出缓冲完全未写入（0x5A 哨兵保持原样）；资料错误码表要求非第一维≤0 返回 161002，同族 AvgPool2d/MaxPool 均正确拒绝
- **影响对象**：数值结果（静默错误）
- **影响详情**：给 aclnnAdaptiveAvgPool2d 传 H 维为 0 的输入（如 self=[1,2,0,8]、outputSize=[4,4]）时接口返回成功，但输出张量一个字节都未写，预填的 0x5A 哨兵原样保留；H=8 的对照组同代码路径写入正常。
- **改进措施**：检测 输出预填哨兵检测是否写入；调用前显式校验非第一维>0；修复 待定（issue open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7892

### TRN-0584 `ops_transformer_lightning_indexer_mte3_mte2_race` lightning_indexer top-k 回读缺 MTE3→MTE2 依赖

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / cann / lightning_indexer arch22
- **原因行为**：ProcessVec 经 MTE3 写 vec1ResGm 后只排序 MTE3_V，ProcessLD 经 MTE2 读同一 GM 却只等 V_MTE2/S_MTE2，缺 MTE3→MTE2 依赖，可读到未完成写入的陈旧 workspace
- **影响对象**：数值结果（不可复现）
- **影响详情**：归约后的 top-k indices/values 被陈旧数据污染；LightningIndexer 已有 NaN 案（TRN-0400），本竞态是另一独立缺陷面
- **改进措施**：检测 同输入多次运行比对 top-k 输出一致性；压力场景下与 CPU 参考对拍；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/15092（open，未合入）：arch22 top-k 回读前补 MTE3→MTE2 依赖（未核实合入）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7004；https://gitcode.com/cann/ops-transformer/merge_requests/15092
- **关联**：cross:INF-2362

### TRN-0585 `opsnn_repeat_interleave_repeats0_no_write` RepeatInterleave repeats=0 返回成功但 out 不写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / cann / aclnnRepeatInterleave
- **原因行为**：CheckIntRepeatsRange 只拒绝负数，repeats=0 两段接口均返回成功但 out 一个字节都不写，调用方拿到缓冲区原有内容；资料三处自相矛盾
- **影响对象**：数值结果（静默错误）
- **影响详情**：repeats=0 时输出为未初始化/上次残留脏数据且无任何信号；正负对照（repeats=1/-1）均行为正确，唯独 0 落入『成功但不写』空档
- **改进措施**：检测 out 预填哨兵后统计未被覆盖元素数；调用前显式拒绝 repeats=0；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13287（WIP open）：scalar-repeat 快路径前校验输出 metadata；未见针对 repeats=0 的显式处理（未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7875

### TRN-0586 `torchnpu_maxpool2d_indices_contract_split` max_pool2d indices 契约四芯四态分裂

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：算子/内核 / torch_npu / max_pool2d indices
- **原因行为**：indices 四芯四态：310P3 float32、形状错、池化值与 CPU 不一致；A3/910B3 int8、形状错（A3 2048 元素 vs 期望 1024）；950PR int32、形状值面正确但 dtype 仍非 int64。
- **影响对象**：数值结果（静默错误）
- **影响详情**：indices 无法用于 gather/scatter（直接报错或错位），跨芯代码无统一行为可依赖；310P3 上纯选择算子的池化值也与 CPU 不一致
- **改进措施**：检测 对 indices 断言 dtype==int64 且 shape==输出空间形状；池化值与 CPU 同码对照（310P3）；修复 待定（issue open，未见修复）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5791
- **关联**：cross:INF-2357

### TRN-0594 `opsnn_max_pool2d_with_mask_310p_tail_dirty` MaxPool2dWithMask 310P 索引尾部非对齐清零残留脏数据

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：算子/内核 / cann / MaxPool2dWithMask M200 实现
- **原因行为**：310P(M200) 5 个实现文件用 3 参 DataCopy 按元素计数清零 indices 尾部，NPU 模式 32B 块对齐向下取整，尾块非 32B 整数倍时最后最多 7 个 int32 不被清零，保留未初始化/脏数据
- **影响对象**：数值结果（静默错误）
- **影响详情**：正常业务 shape 即触发：样例 input[1,1,7,7] fp32 kernel 3x3 → output 25 元素、100%32=4 非对齐，indices 尾部最多 7 个 int32 脏数据；output 元素数 8 倍数时对齐不触发
- **改进措施**：检测 310P 上 output 元素数非 8 倍数的池化核对 indices 尾部与 CPU 参照；8 倍数对照组；修复 待定（issue open；修复方向为尾块 DataCopyPad 或逐元素 SetValue 补齐，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7917
- **关联**：cross:INF-2370

### TRN-0596 `opsnn_foreach_div_scalar_double_demote_zero` ForeachDivScalarV2 fp16+DOUBLE 标量降精度全 0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：算子/内核 / cann / aclnnForeachDivScalarV2
- **原因行为**：x=FLOAT16 + scalar=DOUBLE 时标量被降成 fp16 下发，70000 超 fp16 上限变 inf，输出全 0；资料明确允许该组合，bf16 显式提升 FLOAT 正确、fp32 正确，唯 fp16 落入降精度空档
- **影响对象**：数值结果（静默错误）
- **影响详情**：foreach 除以大 DOUBLE 标量时 fp16 张量输出位模式全 0000（正确值 x/70000≈2.14e-5 为 fp16 可表示次正规值），无错误码无警告；torch._foreach_div 路径可直接触达
- **改进措施**：检测 x=fp16 + scalar=DOUBLE(70000) 组合探针；输出预填哨兵后检查全 0；修复 待定（issue open，无修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7954；https://gitcode.com/cann/ops-nn/issues/13450；https://gitcode.com/cann/ops-nn/issues/13453
- **关联**：cross:INF-2371

### TRN-0603 `opsnn_modulate_grad_formula_and_dtype` ModulateBackward 梯度公式缺 +1 项且半精度字节错乱

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：算子/内核 / cann / aclnnModulateBackward
- **原因行为**：kernel 实现 grad_input=grad_output*scale 遗漏链式法则 (1+scale) 的 +1 项，所有 dtype 所有 shape 均错；fp16/bf16 又被按 4 字节步长搬运输出错乱
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：modulate 层反向梯度全部错误：grad_input 差一个 +grad_output 项，半精度输入因 dtype 硬编码整体字节错乱，与 PyTorch modulate backward 不一致；含修复 PR 逐项对齐前后公式
- **改进措施**：检测 对 modulate 反向与 PyTorch 参考做逐元素梯度对拍（fp16/bf16/fp32、非零 bias、skip_bias_add on/off）；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/13360（open，2026-11-02）：修正梯度公式三式、按 DTYPE_GRAD_OUTPUT 编译期选型 + fp32 累加、tiling 按 dtype 推导、空张量写零、非 3 维输入 EZ1008 拒绝、补 fp16/空张量 UT
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/13360

### TRN-0604 `opsnn_foreach_log1p_small_x_zero` ForeachLog1p 极小 |x| 直接返回 0（相对误差 100%）

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：算子/内核 / cann / aclnnForeachLog1p
- **原因行为**：Log1pAdapter 先 Adds(dst,src,1) 再 Log(dst,src)（别名 buffer），实际算 log(fl(1+x))，|x|<ulp(1)/2 时 fl(1+x)==1 → 输出 0
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch._foreach_log1p 路径：fp32 |x|<6e-8、fp16 |x|<2.4e-4 的输入返回 0（正确值≈x，相对误差 100%），略大输入最高 33% 相对误差；同输入 torch.log1p 正确，两路径不一致；无报错，下游 log 域统计/损失静默偏差。
- **改进措施**：检测 极小 |x| 探针（fp32 1e-8 量级、fp16 1e-5 量级）对比 torch.log1p 单算子；相对误差判据（绝对误差被 x~1e-8 掩盖）；修复 待定（issue open 无独立修复 PR；正确路径应使用 log1pf 或非别名 buffer，同仓 arch35 SIMT 已用 log1pf）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7977

### TRN-0606 `opsnn_batch_matmul_b0_success_unwritten` BatchMatMul self batch=0 返回成功但输出不写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：算子/内核 / cann / aclnnBatchMatMul
- **原因行为**：CheckBmmResIsEmpty 漏查 mat2 batch 维；self batch=0+mat2 batch=1 时 out=[1,M,N] 非空却命中空 tensor 早退（SUCCESS+ws=0），不写 out
- **影响对象**：数值结果（静默错误）
- **影响详情**：out 全部元素保持调用前显存内容（复现：预填 NaN 哨兵全量残留），调用方从返回码无法发现问题、读到未初始化显存；反方向（self batch=1、mat2 batch=0）走正常路径写出全 0，两方向行为不一致
- **改进措施**：检测 bmm 空 batch 组合矩阵：out 预填哨兵、核对 batch=0×1 方向写入；与 A2 对照；修复 待定（issue open，无修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7976

### TRN-0607 `opsnn_foreach_unscale_noncontig_silent_noop` ForeachUnscale 非连续梯度静默不反缩放

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-04

- **原因对象**：算子/内核 / cann / foreach 非连续 in-place 回写
- **原因行为**：in-place 反缩放对非连续 scaledGrads view 的 MakeContiguous+ViewCopy 回写失效，反缩放静默不执行；tiling 按 storage shape 而非逻辑 view 取元素数
- **影响对象**：梯度（静默错误）
- **影响详情**：混合精度训练中非连续（sliced/strided）scaledGrads 输入反缩放后 storage 逐字节不变（实测 0/8 元素更新），foundInf 正常置位但乘法写回丢失，两段返回 0 无错误码，梯度保留 loss scale 倍放大
- **改进措施**：检测 对非连续梯度 view 在 unscale 前后 allclose 断言；连续对照用例交替执行；修复 待定（issue 2026-11-03 open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7999；https://gitcode.com/cann/ops-nn/issues/13683
- **关联**：var:TRN-0444

### TRN-0608 `opstransformer_fa_bwd_det_tnd_shape_wrong` FA 反向 deterministic+TND 特定 shape 梯度错

`故障` · `active` · `shared` · `speculative` · `var` · 发现 2026-11-04

- **原因对象**：算子/内核 / cann / FA 反向确定性 TND 路径
- **原因行为**：deterministic=True 且 Softmax Layout=TND 的 FlashAttention 反向算子在特定 shape 下计算结果错误，无法与 fp64/CPU 参考对齐；seq_len 超过 1024 后复现
- **影响对象**：梯度（静默错误）
- **影响详情**：varlen 序列（实测 [128,256]）反向 dq/dk/dv 与 CPU fp64 参考超出 1e-2 容差，deterministic=True + softmax_layout=TND 触发；同输入 deterministic=False 通过，但确定性与非确定性输出互相一致校验也失败
- **改进措施**：检测 deterministic+TND 组合下用 CPU fp64 eager 参考 dq/dk/dv 对拍；修复 待定（issue 2026-11-03 open，未见修复）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7070
- **关联**：var:TRN-0402

### TRN-0611 `opsnn_bn_reduce_grad_catastrophic_cancel` BNTrainingReduceGrad 大 diff_scale 抵消成噪声

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-04

- **原因对象**：算子/内核 / cann / bn_training_reduce_grad a
- **原因行为**：主循环按『先乘后加』计算 multiplier*x 与 addend 首项两个 ~1e37 量级项再相加，fp32 无法保真表示该量级中间值，本应精确相消的两项相减成灾难性抵消，输出退化为噪声
- **影响对象**：梯度（静默错误）
- **影响详情**：|diff_scale| 接近 FLT_MAX 且 x==batch_mean 时输出退化为舍入噪声（fp64 参考严重不符）；x!=batch_mean 常规用例正常，Ascend 950 arch35 逐 plane 与 R==1/R==2 合并路径同受影响
- **改进措施**：检测 构造 x==batch_mean 且大 diff_scale 用例与 fp64 参考对拍（Sterbenz 论证相近数相减精确）；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13555 （open）：主循环改『先差后乘』等价式 y=((grads+multiplier*(x-batch_mean))+addend)*mulScale，代数恒等重排不改语义；未核实合入
- **来源**：https://gitcode.com/cann/ops-nn/issues/8050；https://gitcode.com/cann/ops-nn/merge_requests/13555
- **关联**：var:TRN-0536

### TRN-0612 `opsnn_foreach_norm_pow_cross` foreach Norm 非 1/2 阶静默错 + NaN 幂返 1

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-04

- **原因对象**：算子/内核 / cann / foreach norm/幂族适配
- **原因行为**：ForeachNorm 只实现 p=1/2 两分支，其余 p 静默落相邻分支返回 L1/L2；foreach 幂族把 NaN 指数当 0 次幂处理，非负底数 x^nan 返 1.0；同机单算子 pow/norm 均正确
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：p=3/2.5/0.5/±inf/nan 全部静默返回 L1 或 L2 结果（p=0.5 差 1 万倍，nan 返有限值）；x^nan 非负底数返 1.0（IEEE/torch 应返 nan），torch._foreach_norm/_foreach_pow 直接可达，两段返回 0
- **改进措施**：检测 foreach 路径与单算子路径结果对照（同机 torch.linalg.vector_norm(x,1.5) 正确）；NaN 指数哨兵用例；修复 待定（两 issue 2026-11-03 open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8012；https://gitcode.com/cann/ops-nn/issues/8013
- **关联**：cross:INF-2377；cross:INF-2379

### TRN-0618 `opstransformer_flashattn_masked_sink_lse` FlashAttn 全 masked 块跳过致 sink 行 LSE 错

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：算子/内核 / cann / flash_attn sink 初始化
- **原因行为**：ClearOutput 把 LSE 全部初始化为 +inf，GetTaskDealMode 整块跳过无可见 KV 的 query 块，跳过块不经过 sink 初始化与 LSE 写回，保留 +inf 而非 sink[head]。
- **影响对象**：数值结果（数值异常）
- **影响详情**：滑动窗口+因果 mask 下全 masked 有效 query 行 LSE 返回 +inf（应 sink[head]），同类行结果依赖分块边界；原始 case LSE 匹配率 73.66%，错 24576/93312 元素，attention 匹配率 99.9988%。
- **改进措施**：检测 构造 win_left/win_right 使部分 query 全 masked 的 LSE 用例（原始 case Prefill_FP16_..._Mask_200029：seqused_kv=[5184,67,67]、win 2166/2996）；新增回归 test_masked_sink_lse.py 48 例。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15277（open）：有 sink 时初始 LSE 为 head 的 sink、被跳过块自然保留正确值；arch35 已实测恢复 100%，arch92 待真机；附 100-case 性能回归存在可复现劣化。未发布。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7101；https://gitcode.com/cann/ops-transformer/merge_requests/15277
- **关联**：var:TRN-0608

### TRN-0620 `opsnn_conv2d_v2_pad_eq_kernel_all_wrong` conv2d_v2 pad=kernel 场景精度全错

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-05

- **原因对象**：算子/内核 / cann / conv2d_v2 tiling 校验
- **原因行为**：small kernel 路径不校验 pad 与 kernel 尺寸关系，pad 等于 kernel（如 1x1 核 pad 5）时输出与参考完全不符。
- **影响对象**：数值结果（静默错误）
- **影响详情**：fmap 19x21x1x8、weight 21x8x1x8、pad 1 1 5 5、stride 3 3、dilation 5 1 的 fp16 conv2d 输出精度完全错误（截图实测），无报错。
- **改进措施**：检测 pad>=kernel 边界构造 fp16 conv2d 对照 CPU 参考。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13572（merged）：small kernel 拒绝 pad >= kernel 场景修复精度全错；issue #8068 已 closed。合入未核实发布版本。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8068；https://gitcode.com/cann/ops-nn/merge_requests/13572

### TRN-0621 `opsnn_geglu_grad_v2_fp16_intermediate_overflow` GeGluGradV2 FP16 中间乘积溢出致梯度失真

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：算子/内核 / cann / GeGluGradV2 FP16 路径
- **原因行为**：FP16 路径先用 half 计算 linear*dy 再转 float，中间乘积超 FP16 最大值 65504 即溢出为 ±inf，后续升精度无法恢复；而激活导数小于 1 时最终梯度本可能仍在 FP16 范围内。
- **影响对象**：梯度（数值异常）
- **影响详情**：linear=300、dy=300、gate=-1、approximate=1 时中间乘积 90000 超 65504，golden 返 -inf（正确约 -7468 有限）；注册 144 项中 32 项 FP16 溢出用例失败，修复后全过。
- **改进措施**：检测 FP16 大激活（linear、dy 数百量级）+ gelu 导数 <1 的边界用例对拍 float64 autograd；kernel UT 检查非有限 FP16 输出。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/18659 （merged 2026-12-04）：四处 FP16 实现在乘法前把两个操作数转 FP32；golden 同步升精度。验证 112/144→144/144，BF16/FP32 96 项逐位不变；设备侧 UT 未本地执行。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8078；https://gitcode.com/cann/ops-nn/merge_requests/13576；https://gitcode.com/cann/ops-nn/issues/9042；https://gitcode.com/cann/ops-nn/merge_requests/18659
- **关联**：var:TRN-0392

### TRN-0622 `opsnn_indexadd_v2_empty_index_unwritten` IndexAddV2 空 index 返回成功但输出未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-05

- **原因对象**：算子/内核 / cann / aclnnIndexAddV2 空输入路径
- **原因行为**：两条实现（mode==0 AiCore/mode!=0 AiCpu）均无空 index 早退写输出处理：合法退化输入两段 rc=0 但 out 一个字节未写。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：index 长度 0（source 对应 dim 维同为 0，合法）时接口返回 0，但 out 一个字节未写，保持预填哨兵 0xA5/未初始化内存（实测 48/48 字节未变）；数学上应等于 self，V1 同输入正确。dim=0/-1、fp32/fp16、mode=0/1 四组合均可复现。
- **改进措施**：检测 空 index 用例预填 device 哨兵字节后调 V2 检查 out 是否等于 self；对比 V1 行为。；修复 待定（issue 建议 P0：空 index 早退写 out=self 或第一段显式报 ACLNN_ERR_PARAM_INVALID；修复载体未见）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8102；https://gitcode.com/cann/ops-nn/issues/8069
- **关联**：cross:INF-2389

### TRN-0625 `opsnn_bn3d_training_reduce_fullr_slot_merge` BN3DTrainingReduce FP16 full-R 两槽合并丢舍入低位

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：算子/内核 / cann / BN3DTrainingReduce 槽合并
- **原因行为**：FP16 full-R 两槽合并不保留新产生的舍入低位，合并后通道 sum 与正确 FP32 舍入结果出现低位偏差。
- **影响对象**：数值结果（静默错误）
- **影响详情**：NCDHW [83,6,46,34] 通道 0 sum 正确 65699.1796875、旧输出 65699.171875，三方 RMSE 比值 2.0>1.5；修复后 562 条两方/三方全过、精度失败 0。
- **改进措施**：检测 冻结输入 TTK --pc=1 cross_check L1（原测例 BN3DTrainingReduce_L1_149，FP16 NCDHW [83,6,46,34] 区间 [0.01,1]）。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13622（merged）：普通 full-R 改用已有 TwoSum 保留新舍入误差；本地 CI 定向构建/回归通过。issue #8106 closed。发布版本未核实。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8106；https://gitcode.com/cann/ops-nn/merge_requests/13622
- **关联**：var:TRN-0564

### TRN-0629 `opsmath_cumsum_gt2p30_silent_identity` aclnnCumsum 元素数超 2^30 静默返回恒等

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / aclnnCumsum 块间 carry
- **原因行为**：aclnnCumsum（fp32、1 维、dim=0）S>2^30 时静默退化为恒等（out==x），接口返回 0/0；报告者疑因 arch35 两遍式实现 blockCount/blockFactor 为 32 位宽度，但未定位到具体行。
- **影响对象**：数值结果（静默错误）
- **影响详情**：fp32 1 维 dim=0、S≥2^30+1 起输出==输入（x[0]=1 构造应全 1.0，实测 out[1:]=0.0；交叉构造应 1024,1026,1030 实测 1024,2,4），A3 910_9362/CANN 9.3.0 实测，9.2.0 逐值一致
- **改进措施**：检测 对 S>2^30 的 cumsum 结果做首尾元素断言（前缀和末元素应≈总和）；阈值仅由 host 侧 shape 决定，可静态排查；修复 待定（issue open，未见修复 MR；报告者提示 cumsum_twoway_ss.h 的 blockCount/blockFactor 32 位宽度疑点，未坐实）
- **来源**：https://gitcode.com/cann/ops-math/issues/4574
- **关联**：var:TRN-0271；cross:INF-2403

### TRN-0630 `opsmath_isinf_gt2p31_int32_offset_oob` aclnnIsInf 元素数超 2^31 偏移溢出写坏输入

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / aclnnIsInf GM 偏移位宽
- **原因行为**：kernel GM 偏移用 int32_t/uint32_t 计算，元素数超 2^31 后偏移回绕变负：out 尾部不写（保持预填 0 即全非 inf 错值），且越界写把正确结果写进只读输入 x 区。
- **影响对象**：数值结果（静默错误）
- **影响详情**：fp16 全 +inf 输入、n=2^31+8192：out 错值 7296 个（首个 @2147484544）、x 被污染 3648 个（首个 @1073750464≈2^31/2，符合 int32 负偏移落点）；两段 rc=0
- **改进措施**：检测 超大张量 isinf/isfinite 结果抽查；同族 is_finite.h 已是 uint64 位宽，可对照两算子输出差异定位；修复 待定（issue open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/4530
- **关联**：var:TRN-0271；cross:INF-2540

### TRN-0631 `opsnn_foreach_expm1_tensornum_gt256_oob_silent_skip` ForeachExpm1 tensorNum>256 越界写且尾部静默跳过

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / ForeachExpm1 tensorNum 校验
- **原因行为**：对 tensorNum>256 无校验：tiling 对定长 256 数组按 i<tensorNum 逐项写入发生 host 侧越界写；kernel 以 tensorCount 索引同一数组，index≥256 的张量不参与计算。
- **影响对象**：数值结果；优化器状态（静默错误）
- **影响详情**：两段 rc 始终 0：A5 上 n≥257 kernel fault+部分张量静默错值（n=512 时 510 处）；910C 上 n=257/300 时 index≥256 的张量完全未写、sync=0 无报错——foreach 优化器长参数列表尾部更新静默丢失
- **改进措施**：检测 调用前断言 tensorNum≤256；对 foreach 输出列表尾部张量做哨兵 round-trip 校验；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-nn/pull/14059（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8254；https://gitcode.com/cann/ops-nn/pull/14059
- **关联**：var:TRN-0444；cross:INF-2422

### TRN-0632 `opsnn_mse_loss_backward_u32_truncation_unwritten` MseLossBackward 元素数超 2^32 梯度部分未写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / MseLossGrad tiling 位宽
- **原因行为**：arch22 tiling 把元素总数存入 uint32_t，超 2^32 静默截断：截为 K 时只算前 K 个、其余梯度从未写入但返回 SUCCESS；恰为 2^32 整数倍时 usedCoreNum=0 整除零返回内部码 361001。
- **影响对象**：梯度（静默错误）
- **影响详情**：fp16 reduction=none、self=1/target=0/gradOutput=1（应恒 2.0）：n=2^32 返 361001；n=2^32+K 返回 SUCCESS 但 out[n-1] 恒 0.0——2^32 后元素从未被任何核写过；A2 910B3/CANN 9.2.0 实测
- **改进措施**：检测 超大 batch 维度 mse_loss 反向后检查输出末元素是否仍为预填值；tiling.h 的 totalLength 本就是 uint64，契约无 2^32 上限声明；修复 待定（issue open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8187
- **关联**：var:TRN-0271

### TRN-0633 `opstransformer_smla_causal_topk_metadata_mismatch_nan` SMLA 族 causal topk 规划与主内核不一致出 NaN

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / SMLA 族 metadata
- **原因行为**：cmp_mask_mode=3 且给 cmp_topk_length 时，metadata 忽略逐行实际长度按 indices 宽度规划，主内核按实际长度执行——FA/FD 分块规划与执行不一致，产出 NaN 与 Inf LSE。
- **影响对象**：数值结果（数值异常）
- **影响详情**：ragged batch B=16/S1=14/S2=4196、ORI band mask + CMP causal mask、cmp_topk_length 覆盖零长度/17/缺省：未修复包三算子复现失败（NaN/Inf），修复后 9/9 paramset 通过；Ascend950 实测
- **改进措施**：检测 causal mask + cmp_topk_length 组合的 batch consistency 回归（修复新增 bc_causal_cmp_topk_length paramset 即此判据）；输出 NaN/LSE Inf 直接可见但定位难；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/15351 （open 2026-11-05）：三个 metadata 移除仅 No Mask 下读实际长度的限制、保留按索引宽度截断与缺省行为；9/9 paramset 通过，未发布
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/15351
- **关联**：var:TRN-0608

### TRN-0636 `opstransformer_flash_attn_score_a6_dn_tail_stride_mismatch` FlashAttentionScore A6 DN 尾块行距不一致精度错误

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / FA DN fixpipe dstStride
- **原因行为**：A6 DN 路径 fixpipe dstStride 写死 s1BaseSize，vec 侧按 Align32(s1RealSize)/CV_RATIO 行距读——尾块 s1RealSize≤32 时行距不一致，softmax 数据错位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：TND varlen B=2、seq_q=[250,1]、seq_kv=[41,40]、d=192/dv=128、bf16 无 mask：输出从第 250 行（batch1 唯一输出行）起错误、batch0 前 250 行正确；A5（CV_RATIO=2）无此问题
- **改进措施**：检测 TND varlen 且存在 s1 尾块（Align32(s1RealSize)<s1BaseSize）的用例对拍 CPU 参考；batch1 短序列行先错是判别特征；修复 修复方案在 issue 内给出（CV_RATIO==1 分支 dstStride 改为跟随 nSize，classic DN=Align32(s1RealSize)），批次内未见关联 MR，状态未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7138
- **关联**：cross:INF-2412；var:TRN-0608

### TRN-0637 `opsnn_in_training_update_v2_rounding_residual_loss` INTrainingUpdateV2 方差/仿射舍入残差丢失三方超差

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-06

- **原因对象**：算子/内核 / cann / INTrainingUpdateV2 数值链
- **原因行为**：arch35 in_training_update_v2_common.h 逐步丢舍入残差：高位相减丢减法舍入误差、invR/(1-invR) 叠加倒数舍入误差、仿射高位在低位合并前恢复指数提前溢出。
- **影响对象**：数值结果（静默错误）
- **影响详情**：483：有限 gamma=-FLT_MAX 输出真值有限项 NPU -Inf；147：方差 1 ULP、RMSE 比值 1.571>1.5；470：batch_variance 三方比值 1.607>1.5；修复后与 GPU 逐位一致
- **改进措施**：检测 FP32 NCHW 大 R（如 R=209055）+ 极端 sum/square_sum/gamma 组合的三方（NPU/FP64 golden/真实 GPU）cross_check 回归；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13699 （merged，#8173 三轮两项：仿射两次融合乘加恢复第三段残差+方差残差补偿）、https://gitcode.com/cann/ops-nn/merge_requests/13756 （open，#8236 四轮：减法残差补入）；三轮修复后 8 小型三方+2 原始用例全过，四轮 11 条定向三方 PASS；完整 707 条回归未完
- **来源**：https://gitcode.com/cann/ops-nn/issues/8173；https://gitcode.com/cann/ops-nn/issues/8236；https://gitcode.com/cann/ops-nn/merge_requests/13699；https://gitcode.com/cann/ops-nn/merge_requests/13756
- **关联**：var:TRN-0564

### TRN-0640 `aclnn_norm_eps_negative_nan_family` norm 族 eps<0 放行静默输出全 NaN（三算子同型）

`故障` · `retired` · `pretrain；sft` · `verified` · `NEW` · 发现 2026-11-07

- **原因对象**：算子/内核 / cann / norm 族 eps 值域校验缺失
- **原因行为**：aclnnLayerNorm/FastLayerNorm/BatchNorm 的 host 侧校验不含 eps 值域，eps<0 放行执行；Var+eps<0 时 rstd=1/sqrt(负数) 产出整块 NaN。
- **影响对象**：数值结果（数值异常）
- **影响详情**：eps=-1 且输入方差<1 时 out/rstdOut/saveInvstd 整块 NaN（512/512、256/256 元素实测），mean/saveMean 正常；同输入幅度大方差（Var>1）不触发——数据相关静默失败，两段 rc=0/0。
- **改进措施**：检测 eps>0 前置断言；小方差输入 + 负 eps 冒烟用例对拍（mean 正常而 out 全 NaN 是该机理签名）。；修复 待定：三单均 open（2026-11-06），同族 aclnnAddRmsNorm 已有 CheckAttr epsilon>=0 拒绝先例（161002），未见对齐 MR。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8304；https://gitcode.com/cann/ops-nn/issues/8309；https://gitcode.com/cann/ops-nn/issues/8310
- **关联**：cross:INF-2434

### TRN-0641 `aclnn_empty_input_early_return_unwritten_batch_1106` aclnn 空输入早退不写输出/跳校验又五例

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：算子/内核 / cann / aclnn 空输入早退分支
- **原因行为**：空输入快路径先于校验与写回执行：跳过出参校验或不写非空输出即返回 SUCCESS（五接口各带真机实测）。
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：空 self/gradOut/全空输入/空 batch 下均返回成功、无报错，非法 out 形状放行（rc=0）；应写入的 out/mOut/gradPhi/gradAlpha/gradBias 保持缓冲区残留值（预填 0xCD/7/qNaN 实测原样）；空 batch 步反向梯度读到未初始化显存。
- **改进措施**：检测 出参预填哨兵做 round-trip；空 batch 用例下与 CPU 语义对账（PyTorch 参考多为全 0 或按文档拷贝）。；修复 待定：五单均 open（2026-11-06），未见修复 MR；同族先例 #7133（BCEWithLogitsBackward）已修（closed）证明修复模式存在。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8326；https://gitcode.com/cann/ops-nn/issues/8327；https://gitcode.com/cann/ops-math/issues/4601；https://gitcode.com/cann/ops-math/issues/4597；https://gitcode.com/cann/ops-transformer/issues/7216；https://gitcode.com/cann/ops-math/issues/4617；https://gitcode.com/cann/ops-nn/issues/8374；https://gitcode.com/cann/ops-nn/issues/8385；https://gitcode.com/cann/ops-math/merge_requests/7205
- **关联**：var:TRN-0275

### TRN-0642 `cann_apply_came_part1_arch35_reduction_compensation` ApplyCamePart1 arch35 归约丢补偿项，CAME 矩静默失精度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：算子/内核 / cann / ApplyCamePart1 归约/tiling
- **原因行为**：直接归约路径结果写回前未合并归约补偿项（丢低位）；长归约/窄列多次 FP32 累加无分块补偿，舍入误差累积；tile 与后处理缓冲区规划未按 UB 容量统一计算。
- **影响对象**：数值结果；优化器状态；训练轨迹（静默错误）
- **影响详情**：Ascend950（arch35）用 CAME 训练时，ApplyCamePart1 的 grad²+eps 三路归约输出精度超验，矩估计带偏差；无报错、loss 曲线难察觉，长期训练质量受累积影响。触发：直接归约/长归约/窄列；issue 未附失败 shape/seed，独立复现具体失败不可行。
- **改进措施**：检测 修复前后 FP64 golden 对照（PR 已把 golden 全流程提升 FP64）；长归约窄列 shape 的三输出误差比值检查。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/13736（issue 标注 dd21244 修复提交、950 上 GEIR 三方精度 PASS；issue closed 2026-11-06 快照，未附完整失败数值/seed，发布未核实）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8291；https://gitcode.com/cann/ops-nn/pull/13736；https://gitcode.com/cann/ops-nn/issues/8545

### TRN-0644 `cann_blocksparse_attention_allzero_mask_unwritten` BlockSparseAttention V1 全 0 掩码输出未写返回成功

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：算子/内核 / cann / 有效块早退不写输出
- **原因行为**：blockSparseMask 全 0（无任何可参与 KV 块）时 kernel 直接跳过该行/块计算，未调用等价空行写出逻辑，attentionOut 未被写即返回 0/0。
- **影响对象**：数值结果（静默错误）
- **影响详情**：全 0 mask 用例两段 rc=0/0 但 attentionOut 16384/16384 元素保持哨兵 7.0；全 1 对照组正常写入——输出值依赖调用方缓冲区残留。
- **改进措施**：检测 输出预填哨兵做 round-trip；全 0 mask 冒烟用例（应写 0/中性值）。；修复 待定：issue open（2026-11-06）；同根因先例 #6751（GenericBlockSparseAttention 因果过滤后有效块为零提前 continue）已 closed。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7218；https://gitcode.com/cann/ops-transformer/issues/6751
- **关联**：var:TRN-0275

### TRN-0648 `opsnn_batch_norm_grad_v3_arch35_dgamma_rounding` batch_norm_grad_v3 arch35 dgamma 多次舍入超阈

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：算子/内核 / cann / dgamma/dx 归约舍入
- **原因行为**：dgamma 归约被加项三次分立舍入（(x−mean)→×dy→×rstd，rstd 混在段内逐项相乘）舍入源偏多；dx 强抵消元素误差由 dgamma 误差主导。
- **影响对象**：梯度（静默错误）
- **影响详情**：arch35 fp32 训练反向部分用例误差比值超阈（dx 12.28>10、dgamma 2.32>2.0）；绝对精度正常（~1e-7）。修复后 90/90 PASS，小 C 长 R 形状仍有约 1/5 超阈残留。
- **改进措施**：检测 fp64 真值对照的三方精度 benchmark（cv_fused_double_benchmark）；dgamma 误差比值按形状分布监控。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/10979（merged，2026-11-06 快照）：dgamma 先归约后乘 rstd（全 6 条 kernel 路径）、FullLoad 对折乘加改 MulAddDst 单次舍入、dx 标量结构预合并 grad_scale、SplitR1 FoldVF tail 修复；残留小 C 长 R 约 1/5 超阈待后续（融合乘加覆盖 LessThanVL 或长归约升级累加精度）。发布未核实。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8290；https://gitcode.com/cann/ops-nn/pull/10979
- **关联**：var:TRN-0564

### TRN-0657 `abs_complex64_exponent_normalization` abs complex64 指数因子归一化仅 A∈[1,2) 正确

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / abs complex64 kernel
- **原因行为**：abs complex_dag 路径 vB1=(B−2^k)+1 仅 A∈[1,2) 时等于 B/2^k；两分量跨 binade 或量级差大时算 2^k·sqrt((A/2^k)²+(B−2^k+1)²)，偏离 sqrt(A²+B²)。
- **影响对象**：数值结果（静默错误）
- **影响详情**：A=3.0,B=1.0 得 4.0（真值 √10≈3.162，相对误差 26.5%）；A=4.0,B=2.0 得 5.657（真值 √20≈4.472，同样 26.5%）；同量级输入正常，无报错。
- **改进措施**：检测 跨 binade/量级差大的 complex64 abs 与 CPU sqrt(A²+B²) 对账；构造 A∈[2,4) 系列用例。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/7201（open 2026-11-07）：改标准数值稳定公式 |z|=A·sqrt(1+(B/A)²)；arch35 验收标准含 subnormal/B=0 边界。未发布。
- **来源**：https://gitcode.com/cann/ops-math/issues/4607；https://gitcode.com/cann/ops-math/merge_requests/7201
- **关联**：cross:INF-2449

### TRN-0658 `maxpool_grad_argmax_nhwc_small_c_decode` MaxPoolGradWithArgmax NHWC 小 C 切分解码错梯度散

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / MaxPoolGrad NHWC tiling
- **原因行为**：Argmax 用全局 (h·W+w)·C+c 编码，DoMulCNhwc 还原 h/w 却用块内 C 做除数；tiling 无条件收缩 cOutputInner，块内 C<完整 C 时解码错误，梯度散错位置或被丢弃。
- **影响对象**：梯度（静默错误）
- **影响详情**：梯度被散射到错误位置或被 Range Check 丢弃；fp32/bf16 NHWC 小 C 用例（完整 C=2/3/15，块内 1~2）精度 FAIL，C≥阈值及 NCHW 路径正常。
- **改进措施**：检测 NHWC 小 C 的 maxpool 反向与 CPU 对账；构造完整 C 小于 vRegSize/(2·indexBytes) 阈值的用例。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/13770 本批次快照 2026-11-09T03:46Z 已 merged（发布版本未核实）；仅完整 C 超过 BigC 阈值才继续切 C。黄区回归与蓝区上板状态未随快照更新。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8366；https://gitcode.com/cann/ops-nn/pull/13770
- **关联**：var:TRN-0648；cross:INF-2451

### TRN-0659 `aclnn_empty_input_early_return_unwritten_batch_1107` aclnn 空输入早退不写非空出参又三例

`故障` · `merged` · `shared` · `verified` · `var` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / aclnn 空输入早退分支
- **原因行为**：空输入快路径只置 workspaceSize=0 即返回 SUCCESS，不写与空输入无关的非空输出（三接口各带 A2 真机实测与源码行定位）。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：N=0/BT=0/空 self 时两段返回 0 但 gradGamma/gradBeta（预填 123456 原样）、weightGradOut（0/2048 字节改写）、mOut（0/9 元素改写）保持缓冲残留；空 batch 步梯度读到未初始化显存。
- **改进措施**：检测 出参预填哨兵 round-trip；空 batch 用例与 CPU 语义对账（应写 0 或 A 拷贝）。；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-math/merge_requests/7205（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8374；https://gitcode.com/cann/ops-nn/issues/8385；https://gitcode.com/cann/ops-math/issues/4617；https://gitcode.com/cann/ops-math/merge_requests/7205
- **关联**：var:TRN-0275

### TRN-0660 `op_plugin_bool_add_arithmetic_sum` op-plugin bool add 算术和写入 bool 字节

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：算子/内核 / torch_npu / bool add 路由
- **原因行为**：NPU bool 张量 add 被路由到算术 aclnn add 内核，整数和直接写入 bool 字节（True+True 字节=2），未按 CPU 语义（bool 加法=逻辑或）路由到逻辑内核。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.add(bool,bool).to(int64) NPU 得 2、CPU 得 1；广播 (5,1)+(5,) 25 元素 12 个失配（最大差 1）；eager 全形态（广播/标量/add_/alpha）受影响；OpInfo 测试中编译输出正确、eager 参考侧错误。
- **改进措施**：检测 bool 张量 add 后转 int 对账 CPU；OpInfo test_comprehensive___radd___npu_bool 样本 2 可复现。；修复 修复 PR https://gitcode.com/Ascend/op-plugin/merge_requests/6187（open 2026-11-07）：bool add 路由 aclnnLogicalOr/aclnnInplaceLogicalOr 对齐 CPU 语义。未发布。
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/691；https://gitcode.com/Ascend/op-plugin/merge_requests/6187
- **关联**：cross:INF-2448

### TRN-0661 `fag_dropout_seed_offset_int64_truncation` FAG dropout seed/offset 超 2^31 精度错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / FAG dropout seed/offset
- **原因行为**：A5 FAG（FlashAttentionGrad）dropout 场景 seed 或 offset 大于 2^31 时精度异常；int64 截断疑点由修复 PR 标题「preserve int64」指向，issue 未展开根因。
- **影响对象**：梯度（静默错误）
- **影响详情**：seed/offset>2^31 的 dropout 反向精度异常（950DT 实测，现象截图）；随机性掩码与 forward 不一致时梯度偏离，无报错。
- **改进措施**：检测 dropout 反向与固定 seed CPU 对账；seed/offset>2^31 边界用例。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15486 已 merged（2026-11-10）：preserve int64 dropout seed and offset on Ascend950；随 ops-transformer 后续发布，版本未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7226；https://gitcode.com/cann/ops-transformer/merge_requests/15486

### TRN-0663 `celu_subnormal_ftz_expm1_rounding` Celu 次正规 FTZ 与近零 expm1 双舍入错值

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / Celu kernel 负数域
- **原因行为**：kernel 负数域 Divs(x,alpha2) 对 fp32 次正规操作数 FTZ：次正规被除数输出错零、正规被除数遇次正规除数过饱和、双次正规 0/0=NaN；exp(z)-1 近零区两次舍入相对误差随 z→0 发散。
- **影响对象**：数值结果（静默错误）
- **影响详情**：75 条 fp32 近零区精度比对失败、8 例真机次正规失败族（错零/过饱和/NaN）；修复后 1071 例回归全绿、次正规组合 18/18 过。
- **改进措施**：检测 次正规输入（错零/过饱和/NaN/atol 掩蔽四形态）与近零 z 区域的 ulp 对账；golden 与 torch 交叉比对。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/13890（open 2026-11-07，Closes #8375）：Kahan expm1 补偿+z∈[-87,87] 对称夹取、alpha2 量级三分支（次正规双边 ×2^23 归一）；修复后 75 条转绿、8/8 复绿、1071 例回归 1068 过+3 预期拒绝。未发布。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8375；https://gitcode.com/cann/ops-nn/merge_requests/13890

### TRN-0666 `search_sorted_dtype_mismatch_oob_read` SearchSorted dtype 不匹配越界读错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：算子/内核 / cann / SearchSorted dtype 校验
- **原因行为**：记录 values_dtype_ 但从不与 sequence_dtype_ 比较；Compute 只按 sequence_dtype_ 选实现并 cast values——INT64 配 INT32 时每值按 8 字节读越出缓冲。
- **影响对象**：数值结果（静默错误）
- **影响详情**：values 元素被按 8 字节解释（含越界读到相邻内存），输出索引静默错；无错误码。
- **改进措施**：检测 values 与 sequence dtype 不一致的组合与 CPU 对账；越界读可用 guard region 探测。；修复 修复 PR https://gitcode.com/cann/ops-math/issues/4616（标题为修复方向：reject mismatched input dtypes before reading values，open 2026-11-07，未见代码落地）。未发布。
- **来源**：https://gitcode.com/cann/ops-math/issues/4616

### TRN-0670 `aclnn_empty_input_early_return_unwritten_batch_1108` aclnn 空输入早退不写非空出参又五例

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / aclnn 空张量早退分支
- **原因行为**：空输入早退返回 ACLNN_SUCCESS，不生成写非空输出的算子；判空针对特定张量（#7236 只判grad出参、#8389 indices 空且 offsets=[0]/[0,0]）；#7237 CheckShape 首行短路全部约束
- **影响对象**：数值结果（静默错误）
- **影响详情**：空输入时非空输出（y/indices、probsGradOut、标量 loss、output）保持调用方预填 canary 未写，两段 API 均返回 0
- **改进措施**：检测 空输入用例下对非空输出预填 canary 并在调用后读回校验；修复 待定（未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7237；https://gitcode.com/cann/ops-transformer/issues/7236；https://gitcode.com/cann/ops-transformer/issues/7238；https://gitcode.com/cann/ops-nn/issues/8387；https://gitcode.com/cann/ops-nn/issues/8389；https://gitcode.com/cann/ops-nn/issues/8729；https://gitcode.com/cann/ops-nn/issues/8743
- **关联**：var:TRN-0275；cross:INF-2522

### TRN-0671 `aclnn_out_shape_inferred_overwrite_oob` aclnn 出参 shape 未校验按推导 shape 越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / aclnn InferShape 输出覆写
- **原因行为**：InferShape 无条件用推导 shape 覆写调用方传入的 out，不读取也不比对；A2 !IsRegbase 分支不做 shape 校验即委托，NormRopeConcat 第一段纯透传
- **影响对象**：数值结果（静默错误）
- **影响详情**：out 声明维偏小时算子按推导维写到声明缓冲区之外 8~16 字节，尾部 canary 被覆盖，两段均返回 0
- **改进措施**：检测 输出缓冲后追加 canary 区，调用后校验区外字节不变；对账输出 shape 与声明 shape；修复 待定（未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7239；https://gitcode.com/cann/ops-transformer/issues/7240；https://gitcode.com/cann/ops-transformer/issues/7241；https://gitcode.com/cann/ops-transformer/issues/7242；https://gitcode.com/cann/ops-transformer/issues/7244；https://gitcode.com/cann/ops-transformer/issues/7250

### TRN-0672 `fa_v4_softmaxoutlayout_silent_default` FA V4 softmaxOutLayout 非法值静默按 BNS8

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / FA V4 softmaxOutLayout 校验
- **原因行为**：该参数在 op_api 全文件仅形参与透传，无白名单/strcmp/161002 分支；tiling 层只 strcmp(same_as_input)，其它值一律按空串 BNS8 处理
- **影响对象**：数值结果（静默错误）
- **影响详情**：非法枚举静默接受，softmaxMax/softmaxSum 的排布（shape 由该参数决定）被静默改为 BNS8，两段均返回 0
- **改进措施**：检测 对 softmaxOutLayout 传非空串非 same_as_input 值断言首段返回 161002；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15498（open，未发布）：校验仅接受空串或 same_as_input
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7245；https://gitcode.com/cann/ops-transformer/merge_requests/15498

### TRN-0673 `ops_math_floor_near_int_quotient_branch` FloorDivide/Remainder 真商近整 floor 分支错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / floor 取整分支
- **原因行为**：把真商按 fp32 舍入成整数后再取 floor，无余数校正；真商贴近整数（相对差约 1e-7）时 floor 取错一档
- **影响对象**：数值结果（静默错误）
- **影响详情**：FloorDivide 结果比数学值大 1（负商小 1）；Remainder 输出≈0、绝对误差≈|other|（100%）；误差超 fp32 口径上限
- **改进措施**：检测 用除数为 fp32 精度的 0.1f/0.7f/三分之一构造贴近整除用例与双精度对账；修复 待定（未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/4620；https://gitcode.com/cann/ops-math/issues/4619
- **关联**：cross:INF-2459；cross:INF-2462

### TRN-0675 `nonzero_negative_zero_bitpattern_misjudge` NonZero 按位模式判 -0.0 为非零坐标错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / NonZero IsNonZero 判零
- **原因行为**：IsNonZero 按原始位模式判零（uint16/uint32 != 0），-0.0 位模式（0x8000/0x80000000）非零被误判为非零
- **影响对象**：数值结果（静默错误）
- **影响详情**：含 -0.0 的输入输出坐标错位：-0.0 被当作非零元素计入 non_zero_coordinates；修复后符号位屏蔽 21/21、全量 433/433 通过
- **改进措施**：检测 构造含 -0.0 的张量做 non_zero 对拍（fp16/bf16/fp32×多形状）；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/13909（open，未发布）：浮点判零前屏蔽符号位（2B 0x7FFF、4B 0x7FFFFFFF）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8393；https://gitcode.com/cann/ops-nn/merge_requests/13909

### TRN-0676 `aclnn_out_dtype_gate_miss_cross_type_write` aclnn 出参 dtype 未校验按 self 类型写回

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / aclnn 出参 dtype 校验
- **原因行为**：CheckDtypeValid(self,…) 参数列表不含出参，出参 dtype 可任意传；执行按 self 的 dtype 连续写入被声明为其它类型的输出
- **影响对象**：数值结果（静默错误）
- **影响详情**：Unique valueOut=COMPLEX64 按 INT32 4 字节写回，调用方按 8 字节元素解释时元素边界与语义整体错位；MaxDim indices=FLOAT 把索引写成浮点值；两段均 0
- **改进措施**：检测 出参传白名单外 dtype（含 STRING 做负向对照）断言首段 161002；修复 已有修复 PR/MR：https://gitcode.com/cann/ops-nn/merge_requests/13900（发布状态待核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8386；https://gitcode.com/cann/ops-math/issues/4618；https://gitcode.com/cann/ops-nn/merge_requests/13900
- **关联**：var:TRN-0669

### TRN-0677 `aclnn_indexadd_out_variant_inplace_self` aclnnIndexAdd 出参版原地改写输入 self

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / cann / aclnnIndexAdd 连续分支
- **原因行为**：self 连续时把结果原地写回输入张量再拷到 out；非连续时先 Contiguous 拷副本、改写落在副本上（连续改、非连续不改，证明是实现分支而非接口设计）
- **影响对象**：数值结果（静默错误）
- **影响详情**：调用后 self 的 device 缓冲区字节被改写（资料声明 self 为输入）；out 数值正确，输入侧污染对重复使用 self 的程序静默传播
- **改进措施**：检测 同一块 device 缓冲区调用前后做原始字节比较（与 stride 布局无关）；修复 待定（未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8390；https://gitcode.com/cann/ops-nn/issues/13682
- **关联**：cross:INF-2461

### TRN-0681 `mindspore_addcdiv_mixed_dtype_grad` mindspore addcdiv 混合类型输出与梯度 dtype 错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / mindspore / AddcdivExt 类型推导
- **原因行为**：InferType 固定返回第一个输入的类型而非 PTA result_type 提升；Bprop 广播归约后缺少把梯度 cast 回对应输入 dtype 的处理
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：fp16/fp32/fp16 输入 PTA 应返回 fp32，MS 返回 fp16；混合类型下 float32 梯度返回给 float16 输入、零维 float32 输入收到 float16 梯度
- **改进措施**：检测 混合 dtype 输入 (fp16,fp32,fp16) 的前向 dtype 与各输入梯度 dtype 对拍 PTA；修复 修复 PR https://atomgit.com/mindspore/mindspore/merge_requests/93380（open，未发布）：新增公共 ResultType 推导 + Bprop 归约后 Cast 回输入 dtype
- **来源**：https://atomgit.com/mindspore/mindspore/merge_requests/93380

### TRN-0685 `fla_recurrent_gate_unmasked_oob_nan` FLA recurrent KDA/GDN2 gate 无掩码越界 NaN

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：算子/内核 / triton / fused_recurrent gate load
- **原因行为**：kernel 把 head dim 铺到 BK=next_power_of_2(K)，gate g 每行以 stride K 无掩码读（q/k/dt_bias 有掩码）；K 非二次幂时每行越读 BK-K 条 lane
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：越界垃圾进入 padded state 行，0*exp(NaN) 模式把整个 head 输出变 NaN
- **改进措施**：检测 head_dim 非二次幂（96/160/192）的 recurrent 前向与 eager 对账 NaN 检查；修复 修复：flash-linear-attention/fla-core 0.6.0 mask=mask_k,other=0（0.5.2 不含）；Megatron 侧 pin https://github.com/NVIDIA/Megatron-LM/pull/8861（open，未发布）
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8861

### TRN-0692 `ascend950_sdpa_dropout_bwd_rng_meta_zero` 950 SDPA dropout 编译反向 RNG 状态丢失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / torch_npu / SDPA v1 反向 RNG 元信息
- **原因行为**：950 回落 v1 npu_fusion_attention，其 schema 返回 int seed/offset/numels 而 meta 实现写死 0，AOT 反向图取默认 0 重新生成 dropout 掩码
- **影响对象**：梯度（静默错误）
- **影响详情**：前向逐位一致、反向约 310k/311k 元素超差（max_abs 0.68~4.75）；dropout_p=0 或 910B3 恢复一致
- **改进措施**：检测 保存/恢复 npu RNG 状态后编译与 eager 梯度对拍（aot_eager/inductor × dynamic）；950 上 SDPA+dropout 训练加梯度抽检；修复 修复 MR https://gitcode.com/Ascend/op-plugin/merge_requests/6179 （open 2026-11-09）：新增 npu_fusion_attention_tensor_rng/_grad_tensor_rng 把 int RNG 状态以 int64 Tensor 暴露；Python 同语义原型验证 4 组合 max_abs=0，未合入
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/694；https://gitcode.com/Ascend/pytorch/merge_requests/49537；https://gitcode.com/Ascend/pytorch/issues/6435

### TRN-0693 `msda_grad_bilinear_neighbor_oob_write` MultiScaleDeformableAttentionGrad 越界邻点写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / 双线性邻点梯度写入
- **原因行为**：kernel .h:386-391 四处双线性邻居 DataCopyPad 写入无条件执行，无越界判断（文档要求越界邻点不累加）
- **影响对象**：数值结果（静默错误）
- **影响详情**：gradValue 尾部固定 160 字节越界写（1024/4096/16384 三档 guard 恒定），相邻 device 内存被静默破坏
- **改进措施**：检测 输出缓冲后设哨兵区（预填 0xA5）round-trip 校验；memcheck 定位 illegal write of size 160；修复 待定（issue open 2026-11-09，P1，memcheck 实测，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8429

### TRN-0694 `transdata_rt2_infershape_overwrite` TransData RT2 推导覆写异格式输出 shape

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / TransData RT2 infershape
- **原因行为**：RT2 infershape 用逐元素 shape 传播函数无条件把输入 shape 写入输出；RT1 仅在输入输出 origin format 相同时传播
- **影响对象**：数值结果（静默错误）
- **影响详情**：origin format 不同的 TransData 输出 shape 被错误覆盖为输入 shape，后续格式转换失败或按错 shape 生成布局
- **改进措施**：检测 origin format 不同的 TransData 前后对账输出 shape；对照 RT1 行为；修复 待定（issue open 2026-11-09，910B3/CANN 9.2.0 端到端复现；对照 canndev transformation_ops.cc TransDataInferShape，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/4650

### TRN-0695 `grouped_matmul_splitk_early_success_skip_check` GroupedMatmul split-K 早退成功跳过校验

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / CheckCaseSplitK 平台分支
- **原因行为**：x 单 tensor 时 Ascend950/960DT 分支提前 return success，跳过 transpose_x 检查与其后 rank/shape 检查；group_type=2 单 x 需转置输入被放行
- **影响对象**：数值结果（静默错误）
- **影响详情**：非法输入进入通用 tiler 按转置解释 x 静默错算；基线期望 GRAPH_FAILED 实得 GRAPH_SUCCESS（confirmed_bug，host UT 回归）
- **改进措施**：检测 group_type=2+单x+transpose_x=false 的负向回归（ut nonquant_splitk_transposex_required_invalid_950）；下发前对账转置契约；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15577 （open 2026-11-09）：删除早退成功返回，CSV 回归通过
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7296

### TRN-0697 `opp_plugin_lazy_fusion_bn_gelu_backward` 无图融合 BN 反向误读保存统计量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / torch_npu / lazy fusion BN/GELU 反向
- **原因行为**：无图融合 BN 反向无条件把前向保存量当方差再算 1/sqrt(saved+eps)，950 保存的是标准差倒数；GELU backward 缺 approximate 检查
- **影响对象**：梯度（静默错误）
- **影响详情**：950 上训练 BN 反向结果错（保存量被二次转换）；approximate=none 的 GELU 反向用 tanh 近似公式与原生不一致
- **改进措施**：检测 消费真实前向保存统计量与 CPU 正反向对照（2~4 维输入、不同 eps、梯度输出掩码）；GELU 非 tanh 与同配置原生对拍；修复 待定（issue open 2026-11-09：期望训练 BN 反向整体回退原生实现、GELU 非 tanh 走原生回退；回归场景与 A2/950+CANN 9.2.0+PyTorch 2.13 验证环境已列，未见修复 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/692

### TRN-0698 `concat_pure_copy_blockcount_truncation` Concat pure_copy blockCount 截断静默丢行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / Concat pure_copy 行批次
- **原因行为**：rowFactor=bufferSize/colFactor 可超 65535，DataCopyPad 的 blockCount 为 uint16，超限 copyRows 被截断（65536→0）实际拷贝行数不足
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：dim1 极小、行数极大的一维拼接输出静默丢行、结果不完整，无报错
- **改进措施**：检测 拼接前后元素总数对账；构造 totalCols 极小且总行数>65535 的用例；修复 已修（issue closed 2026-11-09：minDim1==0 提前禁用 SIMT、rowFactor>UINT16_MAX 钳制；合入版本未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/4630

### TRN-0699 `conv3dv2_output_channel_mismatch_oob` Conv3DV2 出参通道数不符被接受越界写

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / Conv3DV2 CheckOutputShape
- **原因行为**：CheckOutputShape 只校验输出 D/H/W 限值，不比 y.C 与 filter.N；tiling 按 oriWeightN 推 co 而输出描述符保留调用方通道维
- **影响对象**：数值结果（静默错误）
- **影响详情**：y.C<filter.N 时输出缓冲不足被 kernel 按 filter.N 通道写出界；偏大时 shape/语义错配；均无报错
- **改进措施**：检测 下发前对账 y.C==filter.N；host UT 回归 check_output_shape_channel_mismatch_fail；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/14004 （open 2026-11-09）：CheckOutputShape 拒绝 oriOutputC != oriWeightN，回归 37/37 通过（confirmed_bug）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8440
- **关联**：var:TRN-0671

### TRN-0700 `softsign_grad_validation_chain_missing` softsign_grad 校验链缺失越域静默错果

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：算子/内核 / cann / softsign_grad 校验门
- **原因行为**：InferShape 不读第二输入 shape、无 rank/dtype 域校验；InferDataType 双注册顺序不定；tiling 无输出 dtype 域与 format ND 校验
- **影响对象**：数值结果（静默错误）
- **影响详情**：complex128 输出上板实测错误结果、FRACTAL_NZ 全链静默接受计算；合法空 tensor 反被拒
- **改进措施**：检测 越域 dtype/format/rank 负例扫描（rank9、shape 冲突、complex、NZ format）；空 tensor 早退对账 celu/relu6 惯例；修复 关联 PR https://gitcode.com/cann/ops-nn/merge_requests/13530 （issue closed 2026-11-09，三轮全量回归 V-2/V-3/V-4 零精度失败；合入状态未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8415

### TRN-0711 `opsnn_gather_v3_oob_index_assert_not_blocking` aclnnGather 越界索引 assert 只记日志不拦截静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / gather_v3
- **原因行为**：gather_v3 host 侧 op_api 只校验 dtype/shape 不校验 index 取值范围；kernel assert 触发并写入 plog 后未拦截，越界索引仍继续执行返回错误值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B3/CANN 9.2.0 上 C++ repro 直调 gather 接口，index 含越界值时不报 161002：接口返回 0，实测输出 [100, 0.0]，即相邻内存值或 0.0 等看似合理的数；仅翻 plog 才见 kernel assert 记录，训练/推理静默继续用错值。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://gitcode.com/cann/ops-nn/issues/8561
- **关联**：cross:INF-2490

### TRN-0714 `opsxfrm_lightning_indexer_v2_metadata_nhq_nhkv_silent_zero_load` LI V2Metadata 头数配比整除为 0 静默全零负载

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / indexer metadata kernel
- **原因行为**：AICPU 源码 L246 groupSize_=nhq/nhk 整除向零截断，nhq<nhk 时得 0，L248-250（ASCEND910B 分支）mBaseSize_ 随之为 0，后续调度计算全零；文档参数表均无配比约束
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：numHeadsQ<numHeadsK（GQA 配比写反）时两段接口与同步全部返回 0、无任何报错，metadata 输出与「所有序列长度为 0」的参照逐字节一致；真实非零长度输入被静默映射成空负载，下游稀疏注意力按空调度退化，训练曲线无崩溃但质量受损
- **改进措施**：检测 待定；修复 待定（无修复 PR；文档亦未写配比约束）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7319
- **关联**：cross:INF-2494

### TRN-0715 `opsxfrm_lightning_indexer_topk_tie_order_cross_block` LightningIndexer 跨基块归并丢等分序致 top-K 选错

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / lightning_indexer 归并
- **原因行为**：actS2>512 时 top-K 跨 S2 基块归并，等分（tie）候选间的次序在基块边界处丢失：非等分候选排序正确，等分候选不按索引升序优先取前块，后块 0 分候选顶掉前块等分 golden 索引
- **影响对象**：数值结果（静默错误）
- **影响详情**：actS2>512、K∈{16,32,64}、非 decode 时输出索引与 golden 不一致：无报错、loss 可继续算；23 失败用例 NPU 多出索引共 530,843 个，低于 512 的为 0（均在基块边界之后），非等分行 0 失配；等分候选集中时索引集合正确率可低至 64%。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15685 （open，WIP，未发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7324
- **关联**：cross:INF-2493

### TRN-0716 `opsxfrm_lightning_indexer_grad_deadrow_dweights_uninit` LI Grad 滑窗死行 dweights 残留未初始化脏值

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / lightning_indexer_grad
- **原因行为**：sparseMode=3 且 S1>S2 时存在 realTopk==0 死行，奇偶分裂后每核零化元素数不满足 16 元素倍数时死行 dweights 未被零化，输出缓冲残留全局内存脏值；dq/dk 不受影响
- **影响对象**：梯度（不可复现）
- **影响详情**：sparseMode=3 滑窗裁剪、S1>S2 产生死行且头分组数使零化粒度不齐时，接口成功返回但 dweights 含未初始化内存值（case 913 128626/131072 超阈、case 884 最大 1.18e+37）；同输入三次运行脏值元素数不同；不单独对拍则脏梯度用于更新索引器权重
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/15684 （open，WIP，未发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7325
- **关联**：var:TRN-0442

### TRN-0717 `opsnn_threshold_backward_eps_zero_check_routeflip` ThresholdBackward 容差判零吞微小阈值静默走 ReluGrad

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / threshold_backward 路由
- **原因行为**：以 |threshold-0|<=FLT_EPSILON 容差判零：微小非零 threshold 被静默路由到不带 threshold 的 ReluGrad 分支；全局 thresholdVal_ 被并发调用覆盖，非零值可被改写为 0
- **影响对象**：梯度（静默错误）
- **影响详情**：threshold 取 1e-9~1.19e-7 非零值时反向输出与公式不符（实测与 thr=0 逐位相同的错值）；多线程并发时任意非零 threshold 都可能按 0 计算，静默错梯度无报错
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/14144 （open，未发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8230；https://gitcode.com/cann/ops-nn/pull/14144

### TRN-0718 `opsnn_softmax_focal_loss_pad_nan_gamma_overflow` SoftmaxFocalLoss pad 大负 gamma NaN 污染整行

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / softmax_focal_loss
- **原因行为**：尾段 pad 列未显式写 0（求和单位元）而是照公式计算，exp 上溢 INF*0=NaN，再经行内求和扩散污染整行输出
- **影响对象**：数值结果；训练信号（数值异常）
- **影响详情**：focal loss 训练中，行尾带 pad 且 gamma 取大负值（<-127.96，如 -840）时，NPU 上 SoftmaxFocalLoss 前向整行输出 NaN、训练 loss 变 NaN；同配置无 pad 或 gamma=0 时完全正常，易在调 gamma 时被误判为超参问题
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/14093 （open，未发布；CANN 内置预编译 .o 仍为旧版）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8547；https://gitcode.com/cann/ops-nn/pull/14093

### TRN-0721 `opsxfrm_gmm_alltoallv_epworldsize_mismatch_silent` GMMAlltoAllvV2 显式 epWorldSize 不核对静默错算

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / GMMAlltoAllvV2 tiling
- **原因行为**：GroupedMatMulAlltoAllvV2 非 AIV 路径不校验显式传入的 epWorldSize，tiling 照常成功，结果按错误的世界规模计算
- **影响对象**：数值结果（静默错误）
- **影响详情**：MoE 训练经该算子做 EP 分发+分组矩阵乘时，若显式传入的 epWorldSize 与实际通信域 rank 数不一致（配置漂移、通信域改组后沿用旧值），A2 非 AIV 路径不报错：11 个定向场景中 8 个静默算出错误结果，无越界崩溃提示，只能靠数值对拍发现
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/15620 （open，未发布）
- **来源**：https://gitcode.com/cann/ops-transformer/pull/15620
- **关联**：var:TRN-0696

### TRN-0722 `opsnn_batch_norm_elemt_invstd_semantics` BatchNormElemt invstd 反解方差灾难性抵消与 fp16 下溢

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / batch_norm_elemt 适配层
- **原因行为**：op_api 适配层由 invstd 反解方差时存在四类缺陷：eps 参与抵消；负 invstd 丢失符号；eps 取值异常时结果全错；fp16 统计量下方差下溢为 NaN。
- **影响对象**：数值结果（静默错误）
- **影响详情**：invstd 与 eps 量级接近时输出相对误差实测可达 2.2%；invstd 为负时符号被吞；eps 异常时输出全错；方差极小的窄通道（fp16 下 std<2.4e-4 真实存在）invstd 很大时输出全 NaN。均静默发生，fp32 常规输入看似正常。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/14099 （open，未发布；含 release note 行为变化声明）
- **来源**：https://gitcode.com/cann/ops-nn/pull/14099

### TRN-0725 `opsnn_group_norm_grad_mix_dtype_half_write` GroupNormGrad mix dtype 写半 dgamma 缓冲

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：算子/内核 / cann / group_norm_grad empty 模板
- **原因行为**：EmptyDgamma 按输入 dy 的 dtype 定宽：mix 组合（dy/x=fp16/bf16、mean 等=fp32）下 dgamma/dbeta 按 fp16 宽度只写 32B fp32 buffer 的前 16B，后半未定义
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：A5/950PR 实测：GroupNorm 反向空输入非空输出（N=0 或 HW=0）且 dy/x=fp16/bf16、mean/rstd/gamma=fp32 的 mix 组合下，dgamma/dbeta 每元素只写一半字节，后 16B 为未定义内存，对拍精度 50%；同 dtype 组合正常。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/14117 （open，未发布）
- **来源**：https://gitcode.com/cann/ops-nn/pull/14117

### TRN-0728 `lstm_backward_recompute_rounding_divergence` SingleLayerLstmGrad 反向重算前向门值舍入分叉

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：算子/内核 / cann / SingleLayerLstmGrad 反向重算
- **原因行为**：950 系列 regbase 小形状与大形状 wide 路径下，FP16/BF16 反向此前在 kernel 内用 x/w/init_h/init_c/b 重算 FP32 门值与状态再递推，与调用方保存的前向状态存在舍入差异。
- **影响对象**：梯度（静默错误）
- **影响详情**：FP16/BF16 反向 dw/db 参数梯度超精度限值：仓内注释实测 T=64 B=2 I=128 H=128 bfloat16 下 dw mare=11.4、db=14.9（限值 2.0，FP32 通过），无报错，带偏梯度进优化器。
- **改进措施**：检测 bf16 LSTM 反向 dw/db 与「消费保存前向状态」的参考实现对账；固定形状 bf16 用例做 mare 看护；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/14259（open）：移除 kernel 内前向重算、改为消费调用方保存状态并在公共 dtype 边界显式舍入，FP32 加跨块舍入残差补偿；未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/8641；https://gitcode.com/cann/ops-nn/merge_requests/14259

### TRN-0729 `gntraining_reduce_tiling_wrap_mask_fail` GNTrainingReduce tiling 回绕与补偿归约掩码失效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：算子/内核 / cann / GNTrainingReduce
- **原因行为**：tiling 预算判定写成乘法式比较且无元素总数门限，超大 shape 乘积在 int64 回绕后静默放过；Σx 补偿归约尾块掩码在 shape 特化编译产物中整块失效；group 分支直绑原始 workspace 踩系统 mailbox。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：GroupNorm 训练统计量（补偿 two-sum 归约）在尾块路径（rProd%8==0 且 <64）数值算错、超大 shape 产出回绕 tiling 的错误执行计划，均无报错；机制由随 PR 新增 UT 覆盖。
- **改进措施**：检测 对尾块形状（rProd 非整向量宽）与超长归约轴用例做与 fp64 参考的对账；tiling 输入做元素总数上限断言；修复 加固 PR https://gitcode.com/cann/ops-nn/pull/14145（open）：tiling 溢出校验、尾项标量 two-sum 续算+编译期常量掩码、group 分支绑定用户 workspace 起始地址；未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/8599；https://gitcode.com/cann/ops-nn/pull/14145

### TRN-0731 `soft_margin_loss_log1p_small_e_zero` SoftMarginLoss log(1+e) 小值退化为 0

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-12

- **原因对象**：算子/内核 / cann / soft_margin_loss Adds+Log
- **原因行为**：kernel 以 Adds(1)+Log 组合实现 log(1+e)，e 极小时 fl(1+e) 舍入为 1、log 结果退化为精确 0，未用 log1p 语义。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：实测 x=1e-8、y=-1 时 ascend 输出 0.000000，numpy log1p 参考为 1e-08；e=inf 时行为亦不正确——小值段 loss 贡献被静默清零。
- **改进措施**：检测 小值段（-x*y 极小）与 e=inf 用例和 numpy log1p 参考对账；reduction=none 逐元素比较；修复 待定（issue open，未见修复 PR；期望 kernel 侧改 log1p 语义：e 极小返回精确 log1p(e)、e=inf 返回 inf）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8580
- **关联**：var:TRN-0604

### TRN-0733 `addsign_mout_beta_cancellation_nan` InplaceApplyAddSign 结合序消光与 Inf 抵消 NaN

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-12

- **原因对象**：算子/内核 / cann / InplaceApplyAddSign 求值序
- **原因行为**：m_out 未按 beta 域自适应选择结合序，大幅值合法输入下出现灾难性消光点与 Inf+(-Inf)=NaN 精度失真；同批加固含非连续存储静默错映射等 P1。
- **影响对象**：优化器状态（数值异常）
- **影响详情**：大动态范围合法输入的 AddSign 更新中动量 m_out 精度失真或产出 NaN，无报错写入优化器状态并传到后续步；TF golden 三方对账 272 例覆盖。
- **改进措施**：检测 大幅值合法输入（含 +Inf/-Inf 混合）与 TensorFlow 参考逐元素对账 m_out/update；beta 域边界用例；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/14267（open，Closes #8648）：m_out 按 beta 域自适应选择结合序消除消光点；另 https://gitcode.com/cann/ops-nn/merge_requests/20668（open，2026-12-17，Fixes #13073）：融合最终乘减并传播 Sign NaN、修 fp32 相消；均未发布
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/14267；https://gitcode.com/cann/ops-nn/issues/8648；https://gitcode.com/cann/ops-nn/issues/13073；https://gitcode.com/cann/ops-nn/merge_requests/20668
- **关联**：var:TRN-0519

### TRN-0735 `concatv2_infershape_pointer_base_misjudge` ConcatV2 InferShape 指针比较误判基底漏加轴维

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：算子/内核 / cann / concat_v2 infershape 基底
- **原因行为**：推导 concat 维大小时以实例指针相等（shapeI==baseShape）识别并跳过基底，运行时同形多输入 desc 同源共享同一 ge::Shape 对象时后续输入被误判为基底跳过求和。
- **影响对象**：数值结果（静默错误）
- **影响详情**：输出 concat（axis）维尺寸漏加：两输入 {16,4,8} 沿 axis=2 拼接，正确输出 16、实际推导 8——图编译按偏小 shape 推导/分配，无报错。
- **改进措施**：检测 同形多输入 ConcatV2 图构图后断言输出 axis 维=各输入之和；对比 eager 路径输出 shape；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/7301（open WIP）：基底识别改按索引 baseIdx，求和循环按 i==baseIdx 跳过
- **来源**：https://gitcode.com/cann/ops-math/issues/4685；https://gitcode.com/cann/ops-math/merge_requests/7301

### TRN-0746 `opsnn_foreach_div_list_inplace_ftz_subnormal_inf` arch35 ForeachDiv 非规格数除数被冲零算成 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：算子/内核 / cann / ForeachDiv 除法档
- **原因行为**：arch35 regbase kernel 把除法档固定为 PRECISION_0ULP_FTZ_TRUE，fp32 非规格数除数被 FTZ 冲零，x/0 输出 ±Inf，真商本为有限值
- **影响对象**：数值结果（数值异常）
- **影响详情**：1e-4/1e-40 真商约 1e36，实测输出 ±Inf，TTK cross_check 报 NaN/Inf mismatch；仅 ascend950/ascend350 的 fp32/fp16/bf16 路径
- **改进措施**：检测 对含非规格数元素的除数做 foreach 除法后核对 isfinite；或直接与 torch._foreach_div 的 CPU/FP64 结果对拍；修复 inplace 路径已由 PR https://gitcode.com/cann/ops-nn/merge_requests/14143 修复（merged 2026-11-12，发布版本未核实）；非 inplace aclnnForeachDivList RegBase 仍同机制 FTZ（#13018 open，2026-12-16，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8650；https://gitcode.com/cann/ops-nn/merge_requests/14143；https://gitcode.com/cann/ops-nn/issues/13018
- **关联**：cross:INF-2876

### TRN-0747 `opsnn_add_rms_norm_eps_attr_float_truncation` AddRmsNorm epsilon attr 按 float 截断致 NaN

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：算子/内核 / cann / add_rms_norm epsilon attr
- **原因行为**：proto 以 Float(1e-6) 承载 epsilon，API 的 double 在执行前被截断；tiling 按 GetFloat 读出，|eps|<7e-46 下溢为 ±0.0f，-0.0f 令 epsilon<0 判假
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：eps=1e-50 与 0 位级一致：全零行 yOut 全 NaN（4096/4096）、rstdOut=inf；eps=-1e-50 两段 rc=0 放行；910B3/CANN 9.2.0
- **改进措施**：检测 配置里把 epsilon 设到 1e-30 以下或负值后做全零行前向；输出出现 NaN/inf 或 rc=0 但语义错误即为命中；修复 待定（issue #8745 open，未见关联修复 MR；同族 #8694/#8731 在 AddRmsNormDynamicQuant（V2）上被执行段 561103 拒绝）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8745；https://gitcode.com/cann/ops-nn/issues/8694；https://gitcode.com/cann/ops-nn/issues/8731

### TRN-0751 `megatron_batch_invariant_gemm_strided_bias_int32_offsets` batch-invariant GEMM 非连续 bias 读错与偏移回绕

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：算子/内核 / megatron-lm / persistent GEMM 替换
- **原因行为**：替换 aten::addmm 的 persistent GEMM 按连续布局取 bias 并忽略其 stride，64 位偏移标志按 numel>2^31 选，且不接受 alpha/beta 与多维 bias
- **影响对象**：数值结果（静默错误）
- **影响详情**：bf16 addmm(storage[::2],...) 1486/1650 元素错、部分 NaN（H100/GB200 实测），fp32 deepgemm 1518/1650；strided view 元素数不足但偏移过 2^31 时 int32 行偏移回绕读越界
- **改进措施**：检测 在 batch-invariant 进程里对 addmm 用 fp64 参考对拍（含 strided/多维 bias 与 alpha/beta）；用 launch spy 检查 A_LARGE/B_LARGE/C_LARGE 是否按最大元素偏移置位；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9305 （open，堆叠在 #8957/#8867 之上）：按 stride 取 bias、支持任意可广播 bias 与 alpha/beta、按最大元素偏移选 64 位
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9305

### TRN-0752 `torch_npu_put_negative_index_zero_grad` torch_npu put_ 负索引静默不写致 take 梯度全零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：算子/内核 / torch_npu / aclnnInplacePut 负索引回绕
- **原因行为**：aclnnInplacePut 不回绕负索引：遇到负索引既不写也不报错返回成功；torch.take 的导数正是 zeros_like(self).put_(index, grad, accumulate=True)
- **影响对象**：梯度（静默错误）
- **影响详情**：put_ 负索引后 NPU 存储全 0（CPU 为 [1,0,0,0,1,0,0,0,1]），take 负索引反向梯度恒 0、无告警；同一 issue 的编译路径则报 507035
- **改进措施**：检测 对负索引张量做 put_/take 后与 CPU 或 eager 结果比对梯度；检查是否有非零梯度落在预期位置；修复 已有修复 PR/MR：https://gitcode.com/Ascend/pytorch/merge_requests/49519（发布状态待核实）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6059；https://gitcode.com/Ascend/pytorch/merge_requests/49519

### TRN-0755 `aclnn_autogen_opapi_output_stride_ignored` aclnn 自动生成接口忽略出参 stride 静默错写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-13

- **原因对象**：算子/内核 / cann / 自动生成 aclnn 出参回写
- **原因行为**：无 op_host/op_api 的接口由 op def 自动生成，回写时按连续布局写 storage 前 numel 个元素，出参 stride 不参与寻址，也不在 GetWorkspaceSize 拒绝
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：出参为非连续 view 时：RmsNormGrad dxOut 16/32 为 0，GemmaRmsNorm yOut 30/32 超差，CrossEntropyLoss logProbOut 按 stride{10,2} 读回 20/40 未写、38/40 超差；两段接口均返回成功
- **改进措施**：检测 把出参构造成 stride 带空洞的合法 view（max_offset < storage numel），与连续基线逐元素比对并按 stride 读回；修复 待定（issue #8663/#8702 等均 open；RmsNorm/RmsNormGrad 文档已把出参非连续列由 √ 改为 ×，但实现仍不拒绝）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8663；https://gitcode.com/cann/ops-nn/issues/8702；https://gitcode.com/cann/ops-nn/issues/8684；https://gitcode.com/cann/ops-nn/issues/8685；https://gitcode.com/cann/ops-nn/issues/8746；https://gitcode.com/cann/ops-transformer/issues/9774
- **关联**：var:TRN-0524；cross:INF-2521

### TRN-0756 `opstransformer_sparse_flash_mla_grad_out_stride_ignored` SparseFlashMlaGrad 四出参非连续静默错值

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-13

- **原因对象**：算子/内核 / cann / SparseFlashMlaGrad 出参回写
- **原因行为**：接口由 op def 自动生成，出参按连续布局写 storage 前缀，dQuery/dOriKv/dCmpKv/dSinks 的 stride 全部未参与寻址，两段返回 0
- **影响对象**：梯度（静默错误）
- **影响详情**：非零哨兵下 dOriKv 524288/1048576 未写、dSinks 8/16；未写数命中 N-ceil(N/K) 解析预测；910B3/CANN 9.3.0 实测，物理 dump 前 numel 与连续基线一致
- **改进措施**：检测 用非连续 view 作出参、非零哨兵预填，按 stride 读回与连续基线逐元素比对；同时枚举 offset 确认 view 合法（aliases=0、max_offset<storage numel）；修复 待定（issue #7472 open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7472
- **关联**：var:TRN-0524

### TRN-0758 `ops_nn_geglu_noncontiguous_layout_silent_wrong` GeGlu 伪转置入参静默错值且出参部分写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-16

- **原因对象**：算子/内核 / cann / aclnnGeGlu 布局校验
- **原因行为**：ge_glu_v2 手写 Contiguous+ViewCopy 只按连续布局物化，合法伪转置入参静默算错；出参描述符不一致时部分写入并越过声明 numel，输入侧与出参侧校验不对称。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：FP32 self=[2,4,8] strides=[1,32,8] 时 rel=5.8e+02；出参 strides=[1,16,4]/storage numel=32 仅写 9/32 且触达 addr=32；同型描述符输入侧拒 561103、出参侧放行。
- **改进措施**：检测 出参预填哨兵，非连续 stride 组合与连续布局对拍；校验出参描述符跨度与 numel 一致。；修复 待定（issue open 2026-11-14，无修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8846
- **关联**：var:TRN-0524

### TRN-0759 `cann_ops_math_acosh_grad_wrong_formula` AcoshGrad 用错前向输入反向公式致梯度错

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：算子/内核 / cann / AcoshGrad 反向公式
- **原因行为**：AcoshGrad 把前向输出 y 当成前向输入，反向实现为 dy/sqrt(y*y-1) 而非 dy/sinh(y)，正常输入也会得到错误梯度。
- **影响对象**：梯度（静默错误）
- **影响详情**：acosh 反向在正常有限输入上梯度与真值不符；修复 MR 改为 dy/sinh(y) 并补 dtype/shape 校验，FP16/BF16 舍入对齐 TensorFlow，原精度用例 025/026 修复后 TTK PASS。
- **改进措施**：检测 与 autograd/TensorFlow acosh 反向逐元素对拍；覆盖 y 接近 1 与大 y 两段。；修复 修复 MR https://gitcode.com/cann/ops-math/merge_requests/7412（open 2026-11-13，未合入）
- **来源**：https://gitcode.com/cann/ops-math/merge_requests/7412

### TRN-0760 `opstransformer_grouped_matmul_add_grouplist_unchecked` GroupedMatmulAdd 非法 groupList 静默产 NaN

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-11-16

- **原因对象**：算子/内核 / cann / GroupedMatmulAdd 校验
- **原因行为**：op_api 7 个 check 函数无一处校验 groupList 值域：首组为负、全负、递减、末值>K 四类输入全部 0/0 进入 kernel。
- **影响对象**：数值结果（静默错误）
- **影响详情**：[-64,128] 输出含 256 个 NaN；[-64,-32] max=8.02（合法 10.54）；[128,64] max=12.49；[200,300] max=272.0 越界值；两段均返回成功。
- **改进措施**：检测 groupList 四类变异（负/全负/递减/末值>K）负向回归，断言 161002；输出哨兵与合法基线对拍。；修复 待定（issue open 2026-11-15，标 P0，无修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7614
- **关联**：var:TRN-0439

### TRN-0761 `opstransformer_moe_token_permute_grad_default_range_zero` MoeTokenPermuteWithEpGrad 缺省 range 全零梯度

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：算子/内核 / cann / MoeTokenPermute 梯度 tiling
- **原因行为**：rangeOptional 为空时 tiling 把 start/end 都置 0（应 end=R），kernel needCopyIn 恒 false，任何 token 梯度都不搬运。
- **影响对象**：梯度（静默错误）
- **影响详情**：rangeOptional=nullptr 时 tokenGradOut 全 0（两段/sync 均 0）；同输入传 [0,6] 输出正确 [4.5,6.5,12.375,15.125,20.75,23.25]，5 次重复逐位一致。
- **改进措施**：检测 rangeOptional 缺省与显式 [0,R] 两路对拍；输出预填哨兵检查是否整块未写。；修复 待定（issue open 2026-11-15，无修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7602

### TRN-0763 `msswift_packed_gdn_qk_l2norm_missing` ms-swift packed GDN 回退漏 Q/K L2 归一化

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：算子/内核 / ms-swift / MegatronAdaptor GDN 回退
- **原因行为**：MegatronAdaptor 原生 GDN 回退在 packed 路径未执行 use_qk_l2norm_in_kernel 请求的 Q/K L2 归一化，递推输入被改变。
- **影响对象**：数值结果；隐状态；梯度（静默错误）
- **影响详情**：cu_seqlens + use_qk_l2norm=True 时输出与梯度错误；修复后在 FP32 以 eps=1e-6 归一化，四卡 Qwen3.5-35B-A3B LoRA 三步 smoke 与真 FLA 路径 loss MAE 0.00993、最大差 0.01179。
- **改进措施**：检测 真 FLA 与 no-FLA 回退两条路径同输入对拍 loss/梯度；检查 packed 路径是否应用 Q/K L2 norm。；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10567（open 2026-11-13，未合入）
- **来源**：https://github.com/modelscope/ms-swift/pull/10567

### TRN-0770 `verl_fused_linear_ppo_bf16_temperature_divide` verl FusedLinearForPPO 先 bf16 除温度再升 fp32

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-17

- **原因对象**：算子/内核 / verl / FusedLinearForPPO torch
- **原因行为**：torch 后端把 bf16 logits 先除以 temperature 再升到 fp32 算 logprob 与 entropy，除法舍入停在 bf16 精度上
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：T=0.7 时 logprob 与 rollout 采样器公式最大差 0.054（修复后 3.8e-6），entropy 仍以 bf16 返回；旧策略 logprob 偏差直接进入 importance ratio
- **改进措施**：检测 同 batch 用 fused 与未融合路径（fp32 logits/T）对拍 logprob 与 entropy；temperature≠1 时差异随 bf16 量化步长放大；修复 修复 PR https://github.com/verl-project/verl/pull/8684（open，未合入）：先升 fp32 再除温度；H100 T=0.7 实测 logprob 与采样器公式差 3.8e-6（原 0.054）
- **来源**：https://github.com/verl-project/verl/pull/8684；https://github.com/verl-project/verl/issues/9086

### TRN-0772 `lightning_indexer_grad_empty_query_leaves_dkout_unwritten` LightningIndexerGrad 空 query 早退不写 dkOut

`故障` · `active` · `pretrain；rl` · `documented` · `var` · 发现 2026-11-17

- **原因对象**：算子/内核 / cann / aclnnLightningIndexerGrad
- **原因行为**：query 为空（S1=0）时两段接口直接返回 0、workspaceSize=0，不构建任何写 dkOut 的节点；而 dkOut 形状只由 key 决定，本身非空
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：dkOut [1,2048,1,128] 共 262144 个元素保持调用方预填的未初始化显存（双金丝雀 100% 残留），随后作为 key 梯度送进优化器
- **改进措施**：检测 对非空输出缓冲预填两种互斥金丝雀位型，用 S1=0 的空 query 调一次并回读；同探针在 S1=2 时应整块写出；修复 待定（issue open 2026-11-17；建议首段对 S1=0 返回 161002，或在早退前把 dkOut 零化）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7743
- **关联**：var:TRN-0275

### TRN-0773 `foreach_addcdiv_list_noncontiguous_out_partial_write` ForeachAddcdivList 非连续 out 只写一半

`故障` · `active` · `pretrain；sft；rl` · `documented` · `var` · 发现 2026-11-17

- **原因对象**：算子/内核 / cann / aclnnForeachAddcdivList
- **原因行为**：List 版既不校验 out 各 tensor 连续性，也不按 stride/storageDims 回写，直接按连续布局写 storage 前缀；同族 Scalar 版已有 stride 回写路径
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：4 槽中 2 槽非连续时 48/80 元素未写、仅 2 个正确（连续槽 80/80 正确），两段仍返回 0/0，非连续槽保持调用方旧值
- **改进措施**：检测 out 列表混入非连续 view（每槽独立 stride）并预填互斥金丝雀；读回统计未写元素数，同时保留连续槽作同调用对照；修复 待定（issue open 2026-11-17；建议首段校验 out 连续性返回 161002，或按 strides 回写；同族 Scalar 版可作参照）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8936
- **关联**：var:TRN-0524

### TRN-0774 `sparse_segment_mean_fp16_accumulation` SparseSegmentMean FP16 累加致长段均值错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-17

- **原因对象**：算子/内核 / cann / sparse_segment_mean
- **原因行为**：AICPU kernel 用 FP16 累加分段和再除以段长，长段的部分和在 2048 处停止增长，65536 的除数还会溢出为 inf
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：4096 个 1、单段输入返回 0.5；[65536,256] 分列路径返回 0；FP32/DOUBLE 路径正常，合法输入无报错
- **改进措施**：检测 用全常量 1 的长分段输入（4096/65536 行、单段）检查输出是否恒为 1；或与 FP64 独立累加参考对拍；修复 修复提交 781f656aadc9（issue 给出）：为每个活跃列区间增加 FLOAT 暂存行，累加与除法都用 FLOAT，最后转回 FP16；是否已合入发布未核实
- **来源**：https://gitcode.com/cann/ops-nn/issues/8954

### TRN-0775 `recurrent_kda_seq_len_over_limit_silent_zero` RecurrentKda 序列长度超 8 静默输出全 0

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-17

- **原因对象**：算子/内核 / cann / aclnnRecurrentKda
- **原因行为**：host 侧 CheckShape 不校验文档规定的单序列长度上限 8，kernel 在 T>8 时把 attnOut 写成全 0 仍返回成功
- **影响对象**：隐状态；数值结果（静默错误）
- **影响详情**：TND T=12/18 与 BSND T=16 时 attnOut 非零元素 0/6144、0/9216、0/8192，两段 rc=0/0；T≤8 与 fp64 标杆 matched_ratio=1.0
- **改进措施**：检测 扫单序列长度 T=1..24，统计 attnOut 非零元素数并与 fp64 标杆比对；输出缓冲预填非零 canary 以区分「写成 0」与「未写」；修复 待定（issue open 2026-11-17；建议 CheckShape 增加 denseSeqLen 与 cuSeqlens 段长 ≤8 校验并返回 161002）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7749

### TRN-0776 `npu_fusion_attention_dropout_seed_offset_ignored` FA dropout seed 恒为 1、offset 进程级累加

`故障` · `active` · `pretrain；sft；rl` · `documented` · `var` · 发现 2026-11-17

- **原因对象**：算子/内核 / torch_npu / npu_fusion_attention_v2
- **原因行为**：keep_prob<1 时传入 seed 恒被改写为 1，offset 被进程级全局计数器按 +12 递增且 base/v2 共享，调用方传入值被忽略
- **影响对象**：输出分布；梯度（不可复现）
- **影响详情**：同 seed/offset 连调输出 hash 全不同；返回的 (1,0) 无法复现该次前向，反向据此重建 dropout mask 与前向不一致
- **改进措施**：检测 固定 seed/offset 连续调用两次比较输出 hash；用官方 gen_dropmask(seed,offset) 生成 mask 显式传入对拍；修复 待定（issue open 2026-11-17；建议 seed 直接作 Philox key、offset 按算子参数而非进程级全局累加，并补确定性 UT）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7733
- **关联**：var:TRN-0661

### TRN-0777 `megatron_gdn_fused_pre_kernels_int32_overflow` GDN 融合 pre 核 32 位偏移溢出污染激活与梯度

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-17

- **原因对象**：算子/内核 / megatron-lm / fused_pre_gated_delta
- **原因行为**：Triton kernel 用 32 位整数计算 row*row_stride 与 batch*batch_stride，张量元素数超过 2^31 后行偏移回绕，前向读错行、反向写到缓冲区外
- **影响对象**：隐状态；梯度（数值异常）
- **影响详情**：qkvzba 宽度 16480（TP2 后 8240）时单 rank 序列超过 130308（260617）token 即触发；新进程首步 loss 仍有限，随后梯度错误、末尾 GDN 行先出现 NaN
- **改进措施**：检测 对超 2^31 元素的输入比较最后若干行与单独小输入重算的结果；监控 GDN 输出尾部行的非有限值；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9470（open，未合入）：在 fused_pre_gated_delta_rule.py 与 fused_pre_kda.py 的 kernel 内把 row/batch 偏移乘积累加为 int64；新增两个 261376 行大输入测试
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9470

### TRN-0779 `ops_math_cdist_grad_exp_log_pow_precision` cdist_grad 以 exp(log) 近似 pow 致梯度精度劣化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / 通用 / cdist_grad 反向 DAG
- **原因行为**：GENERAL(0<p<2) 与 LARGEP(p>2) 反向用 Exp(Muls(Log(ratio), p-1)) 近似 pow，误差约 2-4 ULP；torch 的 _cdist_backward 用表驱动 std::pow
- **影响对象**：梯度（静默错误）
- **影响详情**：p=2.6133、float32 走 NORM_MODE_LARGE_P 分支时 NPU 均方根误差 3.91e-4，GPU A100 为 8.40e-5，劣化约 4.65 倍，ATK 双标杆精度（比例阈值 2.0）不达标
- **改进措施**：检测 对 p 落在 (0,2) 与 (>2) 两段的 fp32 反向用例（如 p=2.6133）与 aten._cdist_backward 比均方根误差比值（阈值 2.0），golden 用 CPU fp64；修复 issue 给方案（closed）：改用 Vec::Power（DOUBLE_FLOAT_TECH，约 1 ULP）替代 exp/log，保留 ratio+mask 结构以保证 cdist==0 时不产生 0/0=NaN（合入状态未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/2110

### TRN-0780 `ms_masked_fill_backward_nan_mask_leak` MaskedFill 反向乘法掩码在 NaN/Inf 下漏梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspore / MaskedFillGrad 反向
- **原因行为**：反向用 dout*mask 与 dout*(1-mask) 做乘法掩码，0*NaN、0*Inf 仍是 NaN/Inf，被掩码位置的异常值经广播规约进入最终梯度。
- **影响对象**：梯度（数值异常）
- **影响详情**：dout 含 NaN/Inf 时 mask 为 False 的位置梯度不为 0，dinput/dvalue 与 PyTorch 的 masked_select+sum、where+sum 结果不一致；issue 称所有后端都存在。
- **改进措施**：检测 构造 dout 含 NaN/Inf、mask 一半为 False 的反向用例，检查被掩码位置梯度是否严格为 0，并与 PyTorch 同算子对比；修复 issue 给出修复方案（dinput 用 MaskedFill/Select 先清零再广播规约，dvalue 用 Select(mask,dout,0)+SumExt 避开 MaskedSelect 动态 shape），master 与 2.8.0 复现，无合并 PR 编号
- **来源**：https://gitcode.com/mindspore/mindspore/issues/28905

### TRN-0781 `ms_msa_pta_systematic_loss_offset` MSA 与 PTA 同配置训练 loss 稳定偏低数个百分点

`故障` · `active` · `shared` · `speculative` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspore / MSA 与 PTA 算子数值路径
- **原因行为**：配置、权重、种子、BF16 与 softmax FP32 全部对齐后，MSA 的 loss 仍稳定单向偏低；候选来源是 BF16 累加顺序、FlashAttention、分布式优化器聚合与图执行差异，未定位到单一算子。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：CogVideoX-5B TP4：MSA loss 比 PTA 低 1.72%–1.79%（10 轮）与 4.58%（2 轮）；InternVL3 低 1.62%–1.94%（5 轮），方向从不翻转。
- **改进措施**：检测 同权重同种子双框架跑同一步数比较 loss 相对差；差异稳定、单向、随变异配置不变时可判为框架级偏移而非配置错误；修复 待定（issue open）；已排除种子/Dropout/loss scale/权重/配置，FlashAttention 无法禁用（PTA 侧禁用即崩溃），未给出修复
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29332

### TRN-0784 `ms_pynative_lora_zero_b_grad_wrong` PyNative 链式 matmul 在 B=0 时算错 LoRA 梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspore / PyNative 自动微分 VJP
- **原因行为**：PyNative+Ascend 910B2、bf16、基座+adapter 残差与延迟初始化的完整模型中，B 全零的 x@A^T@B^T 链式 matmul 反向算错 adapter 梯度：grad_A 非零、grad_B 为 0。
- **影响对象**：梯度（静默错误）
- **影响详情**：B=0 初始化下 grad_A≈1.0（数学上必为 0）、grad_B=0（应非零），adapter 完全不更新，grad_norm=0，lr=1e-5 与 lr=1.0 的 loss 逐位相同。
- **改进措施**：检测 B 置零后跑一步 backward，打印 sum(|lora_a.grad|) 与 sum(|lora_b.grad|)；前者非零或后者为 0 即命中，再把 B 换极小非零值看是否恢复；修复 待定（issue closed，未给修复 PR）；规避：把 B 初始化为极小非零（如 normal_(0,1e-4)），issue 报告者以此绕过
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29469

### TRN-0785 `slikg_bf16_dq_unaligned_clear_skip` SLIKG BF16 dQ 未对齐清零分支漏写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / pytorch / ClearInvalidS1Output
- **原因行为**：ClearInvalidS1Output 改为按 32B 对齐判断后，未对齐分支只剩 FP32 的清零路径；BF16 的 dQ 既不满足对齐也不满足类型分支，整段漏写，无可见压缩 KV 的 query 行保留显存旧值。
- **影响对象**：梯度（数值异常）
- **影响详情**：A3、TND、BF16 dQ、topk=512、mask_mode=3、cmp_ratio=4 且 clear 分段不满足 32B 对齐时，无可见压缩 KV 的 query 行 dQ 保留显存旧值，训练首步 grad_norm 变 NaN；无报错无栈，重复结果一致，换 topk/mask 后消失。
- **改进措施**：检测 对无有效压缩 KV 的 query 行单独检查 dQ 是否清零；观察首步 grad_norm 是否 NaN；修复 待定（issue 只定位到引入该判断的 PR #11435 / commit d77a4ca，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/5420

### TRN-0786 `flexattention_uneven_causal_kv_tail_grad_uninit` FlexAttention 不等长 causal 反向 KV 尾部梯度未初始化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / pytorch / FlexAttention 反向模板
- **原因行为**：triton_experimental FlexAttention causal 反向且 Q_LEN<KV_LEN 时，反向模板直接写入 empty_strided 分配的 dK/dV，无 query 覆盖的 KV 尾部未被可靠写入。
- **影响对象**：梯度（不可复现）
- **影响详情**：Q_LEN=384、KV_LEN=512 时 KV[384:512] 的 dK/dV 数值不确定；修复（预清零 dV、按 block 有无 query 决定是否置零 dK 并跳过 dV 写回）后 FlexAttention 专项测试 11 passed。
- **改进措施**：检测 不等长 causal（Q_LEN<KV_LEN）反向，检查 KV 尾部未被 query 覆盖区间（如 [384:512]）的 dK/dV 是否随分配历史变化；重复跑同一输入比梯度是否一致；修复 MR https://gitcode.com/Ascend/pytorch/merge_requests/46746 （未核实是否合入）：lowering 阶段预清零 dV，模板跟踪 KV block 是否存在 query block，无则 dK 置零并跳过 dV 写回，并补不等长 causal 反向回归测试
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5236

### TRN-0787 `ms_addmm_input_grad_shape_broadcast` addmm 在 mat1 为 (1,x) 时 bias 梯度多出一维

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspore / mint.addmm 反向广播归约
- **原因行为**：addmm 反向对 input 的梯度没有按前向广播语义归约：mat1 为 (1,x) 时把 (1,N) 的行向量直接当 bias 梯度返回，没有沿第 0 维求和。
- **影响对象**：梯度（静默错误）
- **影响详情**：bias 形状 (256,) 时 grad_b 返回 (1,256)，与参数形状不一致；x、w 的梯度形状和 loss 都正常，只有 bias 梯度错，无报错。
- **改进措施**：检测 对 mint.addmm(b, x, w) 用 value_and_grad 取三个位置的梯度，检查 grad_b.shape 是否等于 b.shape；mat1 取 (1,N) 时即可命中；修复 待定（issue open，无修复 PR）；方向：input 梯度先按 mat1 的 shape 沿广播维求和再返回
- **来源**：https://gitcode.com/mindspore/mindspore/issues/21071

### TRN-0788 `ms_batchnormgradext_dtype_forced_f32` BatchNormGradExt 把权重梯度类型写死 float32

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / mindspore / BatchNormGradExt 类型推导
- **原因行为**：InferType 把 dweight/dbias 的输出类型写死为 float32，既不跟随 weight 也不跟随 input；float64 输入的反向梯度被静默降精度。
- **影响对象**：梯度（静默错误）
- **影响详情**：input 为 float64 时 CPU 反向的 dweight/dbias 变成 float32，与期望的 float64 不符，数值上表现为细微误差；dx 仍正确，日志里只看到 dtype 变化。
- **改进措施**：检测 float64 输入跑 batch_norm 反向，打印 dweight/dbias 的 dtype；不是 float64（weight 为 float32 时应跟 weight）即命中；修复 issue 给出修复：dx 跟随 input；weight 非 None 时 dweight/dbias 跟随 weight，weight 为 None 时跟随 input；新增 C++ UT tests/ut/cpp/ops/test_ops_batch_norm_grad_ext.cc（状态 closed）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/28897

### TRN-0793 `ops_nn_modulate_grad_missing_one_plus_scale` modulate_grad 反向漏乘 (1+scale) 致梯度偏小

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / modulate_grad 反向梯度
- **原因行为**：ComputeGradients 里 grad_input 直接 Mul(grad_output, scale)，漏掉正向 y=x*(1+scale)+shift 的常数项，每个元素梯度恒缺 grad_output×1。
- **影响对象**：梯度（静默错误）
- **影响详情**：x=3、scale=0.5、shift=2、grad_out=1 时真 grad_x=1.5 而 kernel 输出 0.5，恰差 grad_output×1；grad_scale/grad_shift 路径正确。
- **改进措施**：检测 取 x=3/scale=0.5/shift=2 的最小算例与 torch autograd 比对 input 梯度；现有 kernel UT 输入全零且零断言，恒真通过。；修复 待定（issue closed，未给修复 PR）：建议 grad_input 改为 grad_output×(1+scale) 并修正 aclnnModulateBackward.md 公式，补数值断言锚定。
- **来源**：https://gitcode.com/cann/ops-nn/issues/5601

### TRN-0794 `ops_nn_ctc_loss_v2_grad_missing_beta_term` CTCLossV2Grad 边界类别首步漏 beta 贡献项

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：算子/内核 / cann / CTCLossV2Grad arch35
- **原因行为**：t=0 且 targets 首个 label 落在边界类别时，kernel 对该位置只写 exp(log_probs)*grad_out 的前向项，漏掉 -exp(res+nll-log_probs)*grad_out 的后向项。
- **影响对象**：梯度（静默错误）
- **影响详情**：950PR + CANN 9.2.0-beta.1、C=8、batch2 的 t=0/c=7（=C-1）：kernel -0.1708、golden 0.4359，用例 mare 1.39（容差 1.2e-4），差异只集中在该元素。
- **改进措施**：检测 用 targets 首个 label 等于边界类别（C-1）且 t=0 的用例上板比对 torch 的 _ctc_loss_backward；常规 CTC 用例通过。；修复 待定（issue closed，未给 MR）：grad 应为 (exp(log_probs)-exp(res+nll-log_probs))*grad_out，并补该边界用例。
- **来源**：https://gitcode.com/cann/ops-nn/issues/6245

### TRN-0795 `reciprocal_backward_inf_huge_error_cann900` CANN 9.0.0 上 Reciprocal 反向出现 inf 与极大误差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / cann / Reciprocal 反向算子
- **原因行为**：CANN 9.0.0 210 版本上 Reciprocal 算子的反向梯度计算异常，float64 随机输入下与 torch 比对出现 inf 与极大误差。
- **影响对象**：梯度（数值异常）
- **影响详情**：动态 shape 单算子用例在 grad_dynamic_shape_cmp 断言失败：期望值 -3.58e-01 对应误差 8.26e14，另有 inf，远超 1e-05 容差；同一用例前向比对步骤未报错。
- **改进措施**：检测 float64 动态 shape 下跑 Reciprocal 单算子反向，与 torch 对拍并单独筛 inf/超大误差项；修复 待定（issue closed，正文未给根因、修复 PR 或规避方式）
- **来源**：https://gitcode.com/cann/ge/issues/237

### TRN-0796 `npu_sparse_mask_drops_explicit_zero_rows` NPU sparse_mask 丢显式全零行致 SparseAdam 首步失败

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / torch_npu / sparse_mask 稠密转稀疏路径
- **原因行为**：稠密输入走 mul_out_sparse：先按稠密相乘再把结果 to_sparse(sparse_dim)，mask 指到的全零行在转换时被删，输出的 indices/values 不再对应 mask 结构。
- **影响对象**：数值结果（静默错误）
- **影响详情**：二维稠密表 + 一维行 COO mask：全零行被删除（全表全零时 indices 变 [[]]，仅第 1 行全零时变 [[3]]，CPU 均为 [[1,3]]）；原生 SparseAdam 首步即 size mismatch 报错。
- **改进措施**：检测 同输入在 CPU/NPU 各做一次 sparse_mask，比 _indices()/_values()；分别取全表全零、单行全零、行内部分零三例；修复 修复 PR https://gitcode.com/Ascend/op-plugin/merge_requests/6658（open，2026-12-22：mul_out_sparse 按 COO 坐标从稠密取值并保留显式零坐标；未合入/未发布）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/4669；https://gitcode.com/Ascend/op-plugin/issues/928；https://gitcode.com/Ascend/op-plugin/merge_requests/6658

### TRN-0797 `npu_pack_padded_sequence_layout_mismatch_backward` NPU pack_padded_sequence 改布局未配反向致梯度错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / torch_npu / pack_padded_sequence 布局
- **原因行为**：NPU kernel 有意把 packed data 从 [sum(lengths),*] 改成保留 padding 的 [T0*B,*]，反向仍是 PyTorch 按原布局生成的那份，前反向两套布局约定不对齐。
- **影响对象**：梯度（静默错误）
- **影响详情**：纯 pack→pad 往返（中间无 RNN）前向恒等、CPU/NPU 前向都正确，但 NPU 的 x.grad 最大偏差 4.58，CPU 为 0；packed data shape NPU (96,3) 对 CPU (54,3)（lens=[12,12,9,7,7,4,2,1]）。
- **改进措施**：检测 pack→pad 往返后 backward，与 CPU 的 x.grad 比 max|diff|；同时打印 p.data.shape（NPU 是 T*B 而非 sum(lengths)）；修复 待定（issue open）；master 与 v2.12.0 代码逐字相同，仍受影响
- **来源**：https://gitcode.com/Ascend/pytorch/issues/4087

### TRN-0798 `npu_grad_and_value_logsumexp_kl_div_mismatch` JSD loss 上 torch.func 梯度与 autograd 不一致

`故障` · `active` · `shared` · `speculative` · `NEW` · 发现 2026-10-21

- **原因对象**：算子/内核 / torch_npu / logsumexp+kl_div 反向
- **原因行为**：logsumexp 与 kl_div 组合成 JSD loss 时，torch.func.grad_and_value 的反向与 torch.autograd.grad 不一致；两者单独使用都正常，根因未定位。
- **影响对象**：梯度（静默错误）
- **影响详情**：B,T,H,V=8,128,1024,4096 fp32 下前向 loss 两种方法完全相同，反向约 0.5% 梯度元素超出 atol=1e-5/rtol=5e-4；仅 NPU 出现，CPU/GPU 无此问题。
- **改进措施**：检测 同一 loss 分别用 torch.func.grad_and_value 与 torch.autograd.grad 求梯度比 max|diff|；对 logsumexp、kl_div 单独做隔离对照；修复 待定（issue closed，未定位根因、未见修复 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/1532

### TRN-0803 `batchnorm_backward_noncontig_gradinput_halfwrite` BatchNorm 反向非连续 gradInput 只写首块

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-26

- **原因对象**：算子/内核 / cann / BatchNorm 反向 Post 散写
- **原因行为**：BatchNormPost/FastBatchNormPost 用 l0op::ViewCopy 散写用户 gradInput 视图，行 stride 非紧凑时只拷首块即返回成功，不校验也不拒绝非连续出参。
- **影响对象**：梯度（静默错误）
- **影响详情**：gradInput 为 strides=[32,16,2] 的合法视图时两段 rc=0/0，8 个视图位只写对 4 个（fast 版通道 1 亦然），其余保留调用方旧值 -55；同调用 gradWeight 1D 非连续却写对，两次执行位级一致。
- **改进措施**：检测 用双色金丝雀预填非连续 gradInput 视图，调用后统计未写视图位；对照连续出参与 1D gradWeight；修复 待定（#8814/#8819 open，2026-11-24；未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8814；https://gitcode.com/cann/ops-nn/issues/8819；https://gitcode.com/cann/ops-math/issues/5310
- **关联**：var:TRN-0755

### TRN-0804 `blocksparse_attention_v3_mask_oob_columns` BlockSparseAttentionV3 越界 mask 列算出错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：算子/内核 / cann / BlockSparseAttentionV3
- **原因行为**：blockSparseMask 宽度按 max(actualSeqLengthsKv) 的块数定义，短 batch 的越界列被置 1 时 kernel 未按该 batch 自身块数截断，仍把对应块当有效块 gather。
- **影响对象**：数值结果（数值异常）
- **影响详情**：A3 910_93/CANN 9.3.0 上 mask 4 列中越界 2 列置 1，两段 rc=0/0，max|out-CPU| 0.0622（容差 1e-3 的 62 倍），另一 shape 出现 1920 个 NaN；同数据越界列清零后 7e-5。
- **改进措施**：检测 按 max(actualSeqLengthsKv) 构造 mask 宽度、给短 batch 的越界列置 1，与按该 batch 自身块数截断的 CPU 参考对比；修复 待定（issue #8693 open，2026-11-25）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8693

### TRN-0811 `recurrent_gated_delta_rule_ub_tail_stale` RecurrentGatedDeltaRule 长序列尾部读陈旧值

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-26

- **原因对象**：算子/内核 / cann / RecurrentGatedDeltaRule
- **原因行为**：q/k 的 4K UB 缓冲区放不下整条序列时 kernel 未分段，尾部 token 读到上一段残留数据；host 侧不校验 T×Dk 上限。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：合法 shape（Dk≤512、T>0）下 T×Dk=4097 起尾部错值：T=12/Dk=512 时 441/1536 元素超容差、max|out| 达 1e21（fp64 参考 0.0476）；4096 边界内 0/1024 超差，两段均 rc=0/0。
- **改进措施**：检测 按 T×Dk 在 4096 边界两侧做 fp64 对照扫描；检查 aclnn 返回码与尾部 token 的误差分布；修复 待定（issue #8502 open，2026-11-24；未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8502
- **关联**：var:TRN-0775

### TRN-0817 `rms_norm_grad_quant_tail_column_large_index_grad_wrong` RmsNormGradQuant 尾列与大索引梯度错算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：算子/内核 / cann / RmsNormGradQuant regbase
- **原因行为**：regbase 实现分段尾列的 Cast/Muls 未覆盖末列，FP32 中间乘加把交替大梯度压成饱和值，大张量 GM 元素地址按 uint32 截断（2^32 变 0）。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：(1,8193) 末列 dy=4×8193 时前 8192 个 int8 dx 全 0（应 -4）；大值除法场景输出全 -128 或全 0（应交替 ±4/±64）；65537×65536 尾行地址 4294967296 被截为 0。无报错。
- **改进措施**：检测 构造 RmsNormGradQuant 尾列非零 dy 与元素数 >2^32 的大张量，对 dx/dgamma 与 64 位独立参考逐元素比对；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/16346（open，2026-11-26）与拆分 PR https://gitcode.com/cann/ops-nn/pull/21352（open，2026-12-22，SplitD 奇数列漏末列）、https://gitcode.com/cann/ops-nn/pull/21354（open，2026-12-22，dgamma 64 位偏移/空 gamma）；均未合入、未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/10341；https://gitcode.com/cann/ops-nn/pull/16346；https://gitcode.com/cann/ops-nn/merge_requests/21352；https://gitcode.com/cann/ops-nn/merge_requests/21354

### TRN-0818 `col2_im_910b2_partial_output_unwritten` col2_im 910B2 部分输出未写含 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：算子/内核 / cann / col2_im tiling/kernel
- **原因行为**：col2_im tiling 的 SetBlockDim(coreNum) 与每核像素范围同 kernel 实际写入范围可能不一致，部分输出像素未被任何核心写过。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：910B2/CANN 9.2.1，输入 [1,12,9] 全有限、输出预清零、两段均返回成功：48 个输出仅 10 个与 F.fold 一致，32 个错值、6 个 NaN、16 个应为非零却为 0。
- **改进措施**：检测 对 col2_im 与 torch.nn.functional.fold 同形状逐元素对拍，检查 NaN/0/未初始化哨兵；先核对 CalculateIntraCoreTileSize 的 basePixelsPerCore/bigCoreNum 与 kernel block/core 索引；修复 待定（issue open 2026-11-26，报告附完整期望值与最小 C++ 复现，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/5305

### TRN-0822 `npu_combine_bn_params_nc1hwc0_zeroes_bias` BN 参数合并存储后 NC1HWC0 清零 bias

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：算子/内核 / torch_npu / BatchNorm2d NC1HWC0 前向
- **原因行为**：npu_combine_tensors 合并 BatchNorm weight/bias 存储后，FP16 NC1HWC0 训练态前向把 8 个 bias 元素写成 0；格式 2 或未合并存储不触发。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：910B2 + CANN 9.2.0：bias 最大改变 0.25、8 个元素全清零；Conv2d+BN + FP16 AMP 训练中 NpuFusedAdamW 16 步参数最大差 0.3811，仅把 BN 参数转格式 3 后降到 3e-8。
- **改进措施**：检测 对比合并/不合并参数存储、格式 2/3 输入四种组合下前向前后 BN bias 是否改变；训练侧对照标准 AdamW 的参数轨迹；修复 待定（issue #6494 open，2026-11-26；#5501 的首次 unscale 越界已由 !48953 修复，本条前向写 bias 尚未修）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6494

### TRN-0823 `batch_norm_grad_arch35_gm_offset_uint32_wrap` batch_norm_grad arch35 GM 偏移回绕

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-27

- **原因对象**：算子/内核 / cann / batch_norm_grad arch35
- **原因行为**：gmOffset_ 成员为 uint32，SetGlobalBuffer 与块间步距用 uint32×uint32 中间乘法，元素总数超 2^32 即回绕；tiling 只校验各维为正、不限元素总量。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：归一化反向元素太多（NCHW (1,2097152,64,64)≈8.6e9 元素）时，dx 梯度静默错或越界访存：RAR 全载（0x10000000）与切 R1（0x31000000）路径分核读错地址/越界；同族 batch_norm_grad_v3 已修复未同步。
- **改进措施**：检测 构造元素总数 >2^32 的 NCHW BN 反向，与 64 位参考逐元素对拍 dx；静态检查 kernel 中 uint32 gmOffset_ 与 uint32×uint32 乘法；修复 待定（issue #10316 open，2026-11-26；仅给根因与期望，未见修复 MR；同族 batch_norm_grad_v3 已由 c81cd93a02 修复）
- **来源**：https://gitcode.com/cann/ops-nn/issues/10316
- **关联**：var:TRN-0271

### TRN-0824 `regbase_rmsnorm_quant_family_large_finite_zero` RegBase RMSNorm 量化族大值输出归零

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-27

- **原因对象**：算子/内核 / cann / RMSNorm 量化族 RegBase
- **原因行为**：RegBase 归约在 FP32 中做平方/累加，有限大数使中间溢出、倒数下溢为 0，量化输出退化为 0 或零点；部分模板每核 9 行只申请 8 个 FP32 RMS 倒数槽。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：RMSNormQuant 950 合法二维视图失败、大有限值量化错算；RmsNormDynamicMxQuant 两个 1e20 bf16 归一化为 0；AddRmsNormDynamicQuant 空输入/NZ/BF16 边界输出异常；均无报错。
- **改进措施**：检测 用 1e19~1e20 量级有限 bf16/fp16 输入、交替符号、空 batch、NZ 布局跑 RMSNorm 量化族，与 FP64 参考比对 y/rstd/scale；核对每核 9 行模板的倒数缓冲申请量；修复 待定（#10332/#10334/#10335 open；AddRmsNormQuant 侧修复 PR https://gitcode.com/cann/ops-nn/pull/16338 open）
- **来源**：https://gitcode.com/cann/ops-nn/issues/10332；https://gitcode.com/cann/ops-nn/issues/10334；https://gitcode.com/cann/ops-nn/issues/10335；https://gitcode.com/cann/ops-nn/pull/16338；https://gitcode.com/cann/ops-nn/issues/11793
- **关联**：var:TRN-0397；cross:INF-2608；cross:INF-2680

### TRN-0827 `torch_npu_fill_diagonal_autograd_grad_not_masked` torch_npu fill_diagonal_ 反向对角线梯度未清零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-28

- **原因对象**：算子/内核 / torch_npu / fill_diagonal_ 注册
- **原因行为**：op_plugin 把 fill_diagonal_ 注册到 AutogradPrivateUse1，绕过 CompositeImplicitAutograd 分解，未挂 CopySlices 反向节点，对角线梯度未被屏蔽。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：对 requires_grad=True 的非叶张量执行 fill_diagonal_(0) 后反向，对角线位置梯度未置 0，与数学导数及 CPU 不一致；同一注册使 FakeTensor 入图报 ERR01003（fail-fast）。
- **改进措施**：检测 对 requires_grad 的非叶方阵 fill_diagonal_(c) 后 sum().backward()，检查对角线梯度应恰为 0，并与 CPU eager 对拍；再用 aot_eager/fullgraph 捕获 FakeTensor 路径；修复 待定（issue #760 open，2026-11-27；正文给出修复方案：FakeTensor/Meta/Functionalize 与 GradMode+requires_grad 场景委托 at::native::fill_diagonal_，普通 eager 保留 aclnn 加速；未见关联 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/760

### TRN-0828 `cann_tiling_u32_length_overflow_empty_tensor_branch` tiling 32 位长度溢出把大张量当空张量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-28

- **原因对象**：算子/内核 / cann / host tiling 长度计算
- **原因行为**：HuberLossGrad 的 uint32 元素数乘 typeLength、EluGradV2 的 uint32 元素数在跨 2^32 时回绕为 0，tiling 走空张量分支、零工作量并返回成功。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：十亿级元素 HuberLoss 反向、2^32 元素 ELU 反向：接口返回成功、loss 仍有限，但梯度整块未写入、保留旧值或未初始化，参数不更新；grad norm/梯度直方图异常，只有与小规模 CPU 对拍才暴露。
- **改进措施**：检测 构造元素数 ≥2^32 或 FP32 总字节数 ≥2^32 的合法输入，预填金丝雀并检查 host tiling 的 totalLength/inputLength 是否为 0，再与 64 位参考逐元素对拍；修复 待定（#10454/#10455 open，2026-11-27；报告建议用 uint64_t 计算总元素/字节数，下发 32 位 tiling 字段前检查并分块，或显式拒绝；未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/10454；https://gitcode.com/cann/ops-nn/issues/10455

### TRN-0829 `opstransformer_matmul_all_reduce_v3_output_stride_ignored` MatmulAllReduceV3 出参非连续视图静默错值

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / MatmulAllReduceV3 出参回写
- **原因行为**：出参为末维带空洞的 strided view 时，结果未按视图 stride 写入，被按连续布局写入，导致按视图回读错位。
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：950PR 两卡两 rank，全 1 输入；output 改为 strides[62,1] 视图后两段接口 rc=0，按视图回读 33×31 仅首行 31/1023 正确，其余按连续布局错位；连续出参 1023/1023 正确。
- **改进措施**：检测 MC2 接口用非连续出参与连续出参成对对拍，按视图 stride 回读全部元素，不能只比首行或可写区。；修复 待定（issue 建议按 output 的 stride/offset 回写，或第一段对非连续出参返回 161002；截至 2026-11-29 未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8957；https://gitcode.com/cann/ops-transformer/issues/9294；https://gitcode.com/cann/ops-transformer/issues/10127
- **关联**：var:TRN-0755；cross:INF-3024

### TRN-0830 `opsnn_addbmm_beta_self_accumulated_per_batch` Addbmm beta·self 按 batch 重复累加

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / aclnnAddbmm bias 融合分支
- **原因行为**：batch1 batch=1、batch2 batch=B>1、self为1维或2维且首维为1、β=α=1时，bias融合分支把β·self按batch维复制B份。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：A2 910B2/CANN 9.2.0：self[1,2]、batch1[1,2,2]、batch2[4,2,2]、β=α=1，实测[140,192,268,336]，按公式应为[110,132,238,276]；形状、dtype、返回码正常，self[2,2]、β=1.0001对照均正确。
- **改进措施**：检测 addbmm/baddbmm 的 batch1 batch=1 广播用例与 CPU 逐元素对拍，覆盖 β=α=1 且 self 首维为 1 的 bias 融合分支。；修复 待定（截至 2026-11-29 未见修复 PR；规避：β 设为非 1 值或 self 首维不满足广播条件可绕开融合分支）
- **来源**：https://gitcode.com/cann/ops-nn/issues/10552；https://gitcode.com/cann/ops-nn/issues/10770
- **关联**：cross:INF-2653

### TRN-0831 `opsnn_kl_div_target_loss_grad_zero_grad_nan` KL 目标损失反向 gradOutput=0 时输出 NaN 梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / kl_div_target_loss_grad
- **原因行为**：grad_output 为 -0.0（fp16）时，kl_div_target_loss_grad 未在 gradOutput==0 时将梯度置 0。
- **影响对象**：梯度；模型权重（数值异常）
- **影响详情**：Ascend950/CANN 9.3.0.B030：F.kl_div(self,target,reduction='none').backward(-0.0) 后 target.grad 为 NaN，CPU 为 0；mask 后零梯度 token 的梯度被污染。
- **改进措施**：检测 对 kl_div(reduction='none') 构造 grad_output=0 的 token 子集，比对 target.grad 与 CPU 是否为 0；训练中监控 grad_norm 首次出现 NaN 的 step。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/16702 已 merged（gradOutput==0 时梯度置 0，对齐 PyTorch 零梯度短路语义）；发布版本未核实。
- **来源**：https://gitcode.com/cann/ops-nn/issues/10490；https://gitcode.com/cann/ops-nn/merge_requests/16702

### TRN-0832 `opsnn_group_norm_grad_stage2mode2_buffer_overrun` GroupNormGrad Stage2Mode2 缓冲区少一行致越界写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / group_norm_grad arch35 内核
- **原因行为**：sumDgammaAllCacheBuffer 只申请 cacheBufferCount 行，ProcessStage2Mode2Once 却把部分和写到其后第一行并回读，UB 越界写。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：arch35上group_norm_grad Stage2Mode2路径，输入float且stage2Mode=2时，dgamma/dbeta某些通道可能偏大/偏小或随相邻数据变化；前向loss正常、无越界报错，只有与CPU对拍或多次重跑比较才能发现；源码审计未给实机误差数字。
- **改进措施**：检测 GroupNorm 反向用 float 输入、stage2Mode=2 时与 CPU 对拍 dgamma/dbeta，并覆盖多组相邻数据/多次重跑比较是否随 UB 残留变化。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/16724（open，未发布）：kernel 多申请 REDUCE_SUM_TMP_ROW_NUM 一行，host tiling 预算同步 +1。
- **来源**：https://gitcode.com/cann/ops-nn/issues/10516；https://gitcode.com/cann/ops-nn/merge_requests/16724
- **关联**：var:TRN-0725

### TRN-0833 `opbase_reduce_setbufferlen_power_scratch_overrun` opbase Reduce 模板 scratch 越界踩坏 UB

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / opbase atvoss Reduce 模板
- **原因行为**：调度器把 UB 字节容量折算值当张量长度传给 AscendC::Power，GetSize() 过报 2 倍，Power 写穿 scratch 并踩坏相邻 UB。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：CANN 9.3.0/950DT：cdist_grad fp16/bf16 3331 例中 1542 例失败（46.3%），fp32 1670 例中 829 例；A tile 边界后整行偏差，R 大时 ±inf/NaN，同输入 5 次逐位相同。
- **改进措施**：检测 CANN 9.3.0 升级后用 cdist 反向与 CPU fp64 双标杆对拍，覆盖 0<p<2、p>2 的通用幂分支及 A≥6、R 变化的形状窗口。；修复 修复在 https://atomgit.com/cann/opbase/issues/700：ConvertArgs 多引用分支传真实 tile 长度并 clamp 到缓冲容量；验证 9.3.0 全量 3331/3331 通过。临时规避：用 9.2.0 工具链、给 opbase 打 #700 补丁，或让 tiling 避开 R 轴全载路径。
- **来源**：https://gitcode.com/cann/ops-math/issues/5358；https://atomgit.com/cann/opbase/issues/700

### TRN-0835 `opsnn_softmax_tail_reduce_unwritten_columns` softmax 尾块归约读未写入列致列和污染

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / softmax ar_small_r 模板
- **原因行为**：写入侧按 curTileA0Len 掩码只写有效列，ReduceSum 源形状却按整块 tileA0Len 连续寻址，尾块把未初始化/上轮残留列计入列和。
- **影响对象**：数值结果；训练信号（不可复现）
- **影响详情**：A 不整除 tile 的尾块上 softmax/log_softmax 及其反向的归一化分母被污染，输出/梯度偏差随残留内容波动；ar_full_load 短行另有最多约 224B 越界读。
- **改进措施**：检测 对变长序列/非对齐 A 轴构造尾块用例，在相同输入前填不同残留数据（0x00/0xFF/上轮值）后比较 softmax 输出与反向，和 CPU 逐元素对拍。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/16765（open，未发布）：尾块写入前先把规约源整块清零，并让 tiling 的 binaryTmp 覆盖一个寄存器宽度。
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/16765

### TRN-0836 `opstransformer_moe_combine_add_rmsnorm_globalbs_zero` MoE CombineAddRmsNorm globalBs=0 静默错值/挂死

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：算子/内核 / cann / MoE combine tiling
- **原因行为**：arch35 tiling 把 globalBs=0 直接参与 globalBs/epWorldSize 计算，0 被当作本卡 Bs 透传到窗口槽位，发送计数与接收 flag 数量失配。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：950PR 双卡 ep=2：globalBs=0 无 mask 时 yOut matched_ratio 0.8978（5860/8192 超差），加 xActiveMask 时 kernel 150s 挂死；同输入只把 globalBs 改成 16 即 PASS（1.0）。
- **改进措施**：检测 combine 类 MC2 接口按资料合法值 globalBs=0 与 globalBs=Bs*epWorldSize 成对对拍，覆盖带/不带 xActiveMask，并设执行超时捕捉挂死。；修复 待定（issue 建议 globalBs=0 统一回落 globalBs=Bs*epWorldSize，并核验 selfSendCnt 与 flag 数量；同参数面 #8683 dispatch teardown 一并修复）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8993

### TRN-0842 `opsnn_swiglu_group_autograd_grad_weight_double_weight` SwigluGroup 自动反向 grad_weight 多乘 weight

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：算子/内核 / cann / swiglu_group 自动反向
- **原因行为**：前向 y=p·w，旧反向契约把 y_origin 当作已乘 weight 的 y；grad_weight=Σ(grad_output·y_origin) 再含一次 w，weight 需梯度时未用未加权激活重算。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：带 weight 的自动反向 grad_weight 是正确值的 w 倍；weight=0 的行直接得 0 而非 Σ(grad_output·p)，grad_x 正常，训练不报错。
- **改进措施**：检测 带 weight 的自动反向用小张量对拍 grad_weight=Σ(grad_output·SiLU(g)·u)，覆盖 weight!=0 与 weight==0；确认 grad_x 不受影响。；修复 PR !17052（open，2026-11-30）：weight 需梯度时用 weight=None 重算未加权 y_origin；未合入、未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/10877；https://gitcode.com/cann/ops-nn/merge_requests/17052

### TRN-0843 `megamoe_a3_multicore_publish_race_quant_tail` MegaMoE A3 多核发布竞争与 UB 复用

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：算子/内核 / cann / MegaMoE A3 融合核
- **原因行为**：专家计数与跨rank同步计数多AIV写同一地址；等待通信标志未直接读GM；Mask路由索引与Dedup元数据在最后一次标量读取完成前复用UB；量化路由未按每行已写入数据和scale块搬运，SwiGLU未按尾批实际长度读scale。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：A3 混跑 W4A8/W8A8 时专家计数与路由索引可被并发改写、尾块量化 scale 错位；修复后 EP4/H8192/每 rank BS768 四 rank 输出与逐行基线逐位一致。
- **改进措施**：检测 A3 EP4 同一输入分别跑融合 MegaMoE 与逐行基线，比较完整 BF16 输出、专家计数与按路由索引统计的期望值；检查异常 dump 的 UB 容量是否按 32B 块对齐。；修复 PR !17909（open，2026-11-30）：专家/同步计数改为单 AIV 发布、等待 flag 直读 GM、Mask/Dedup 元数据在最后一次标量读后再复用、量化只搬已写行与 scale 尾块、异常 dump UB 对齐；未合入、未发布
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/17909；https://gitcode.com/cann/ops-transformer/merge_requests/20359；https://gitcode.com/cann/ops-transformer/merge_requests/20375

### TRN-0844 `opsnn_batchmatmulweightnz_n_ge_65536_unwritten` BatchMatMulWeightNz n≥65536 返回成功但输出未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：算子/内核 / cann / aclnnBatchMatMulWeightNz
- **原因行为**：tiling 的 ND2NZ 上限 65535 命中后走 DoUnAlignCommonTiling，n≥65536 时 kernel 不写 out；AI Core 异常 507015 未冒泡，两段仍返回 0。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：A3/A2 上 mat2 n=65536 时两段 rc=0/0，out 整块保持调用前金丝雀（0xADAD 等 4 种图案全保留）；n=65535 与同 shape 的 ND 入口结果正确。
- **改进措施**：检测 对 NZ 权重矩阵乘在 n=65535/65536 边界预填金丝雀，执行后检查 out 是否被写；同时查 plog 是否出现 AI Core exception 507015 而未返回错误码。；修复 待定（issue open，2026-11-30，无修复 PR；根因锚 batch_mat_mul_v3_base_tiling.cpp:50 的 65535 上限与 :419 的 DoUnAlignCommonTiling）
- **来源**：https://gitcode.com/cann/ops-nn/issues/10784
- **关联**：cross:INF-2778

### TRN-0845 `opsnn_rmsnormgrad_dgamma_u32_u31_narrowing` RmsNormGrad dgamma 大行数 32 位字段收窄

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-01

- **原因对象**：算子/内核 / cann / RmsNormGrad dgamma
- **原因行为**：dgamma 链路块偏移/loopOffset/tail 偏移用 uint32 求值，核间列偏移 uint32×uint32 先回绕；regbase tiling 分块计数为 int32，rows≥2^31 收窄；均无上界检查。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：rows=2^21、cols=2304（4.83e9 元素）时 dgamma 精度仅 0.4%~0.9%，修复后 100%，无报错；rows≥2^31 时 dgamma 全量静默错误。
- **改进措施**：检测 用 rows=2^21、cols=2304 等元素总数 ≥2^32 的输入，以 float64 分块流式累加做 golden 比对 dgamma；覆盖对齐与非对齐尾块，并测 rows=INT32_MAX 边界。；修复 PR !16822（GM 偏移统一 int64）与 !16426（regbase tiling 补 rows_>INT32_MAX 上界）均 open，未合入、未发布；2^32 以内行为不变
- **来源**：https://gitcode.com/cann/ops-nn/issues/10909；https://gitcode.com/cann/ops-nn/issues/10921
- **关联**：var:TRN-0823

### TRN-0849 `fa_pse_backward_gradient_wrong` npu_fusion_attention 的 pse 反向梯度置零/错值

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-02

- **原因对象**：算子/内核 / cann / FA 反向 pse 梯度
- **原因行为**：FlashAttentionScore 反向只算对 q/k/v 梯度，pse 加性偏置的梯度未正确回传：fp32 恒 0，fp16/bf16 数值与符号错误
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：有限差分对照：fp32 pse 梯度 num +0.1325 vs npu 0；fp16 +0.1328 vs +1.6240；bf16 +0.1350 vs +0.2490；q/k/v 梯度正确且无报错
- **改进措施**：检测 待定；修复 待定（issue 建议修复 pse 反向，或在文档声明 pse 不支持梯度回传；截至 2026-12-02 无修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9147；https://gitcode.com/Ascend/op-plugin/issues/917

### TRN-0850 `dropout_domask_prob1_copyout_misaligned` DropOutDoMask keep_prob=1 大张量输出错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-02

- **原因对象**：算子/内核 / cann / DropOutDoMask CopyOut
- **原因行为**：keep_prob==1.0 直拷分支的 CopyOutProb1 在 MTE3 写与下一轮 MTE2 读之间缺同步，双缓冲复用使第 k 轮输出写进第 k+2 轮数据
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：fp32 4937 万元素 53.28% 与输入不一致，错位精确满足 y[i]=x[i+30208]（30208=2×ubFactor）；L1 500 例 24/23 失败，无报错
- **改进措施**：检测 待定；修复 MR !8385 在直拷分支补 MTE3_MTE2 同步并合入 9.3.0（merged）https://gitcode.com/cann/ops-math/merge_requests/8385
- **来源**：https://gitcode.com/cann/ops-math/issues/5532

### TRN-0851 `coalesce_sparse_valuesize_offset` coalesce_sparse 大 valueSize 后段 tile 读错行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-02

- **原因对象**：算子/内核 / cann / coalesce_sparse 偏移
- **原因行为**：ubValueOffset 漏乘首项 valueSize（应为 (repeatTime*moveOneSize+i)*valueSize），repeatTime≥1 且 valueSize>1 时后段 tile 读错行
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：repeatTime≥1且valueSize>1时，靠后行读到别的索引数值、输出行错位；N=250000、valueSize=4实测60352/250000行错，首错行4064得[1016..1019]而期望[4064..4067]；返回码仍是成功、无日志，只有和稠密参考或梯度检查对拍时才会发现。
- **改进措施**：检测 待定；修复 待定（issue 给出根因与修复方向，截至 2026-12-02 未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/5594

### TRN-0852 `opsnn_rmsnormgrad_arch35_small_rows_dgamma_oob` RmsNormGrad arch35 小行数 dgamma 折叠窗口越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-03

- **原因对象**：算子/内核 / cann / RmsNormGrad dgamma 队列
- **原因行为**：arch35 全量加载路径用固定 8 行折叠窗口，dgamma 队列却只按 rowsPerUB+1 行分配；rows=3/5/6 时窗口越界读写同一 TQue 另一 slot 的未分配 UB
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：rows=3/5/6 时 dgamma 折叠窗口分别越界 256/128/64 个 float（最高 1KB），写入落到另一 slot 的未分配 UB；属静默越界读写，dgamma 与参考不符，只有逐元素对拍梯度或训练收敛异常时才暴露。
- **改进措施**：检测 用 rows=3/5/6 等非 2 的幂小行数跑 RmsNormGrad arch35，dump dgamma 与 FP64/CPU 参考逐元素比对，并用 mssanitizer memcheck 查 UB 越界读写。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/18344 （open，2026-12-02）把 dgamma 队列缓冲补齐到 max(rowsPerUB+1, 8) 行；修复后上板 kernel ST 48/48 PASS，未合入、未发布。
- **来源**：https://gitcode.com/cann/ops-nn/issues/11795；https://gitcode.com/cann/ops-nn/pull/18344

### TRN-0853 `opsnn_embeddingdensegrad_pad255_max_index_grad_loss` EmbeddingDenseGradV2 最大索引 255 梯度丢失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-03

- **原因对象**：算子/内核 / cann / EmbeddingDenseGradV2
- **原因行为**：仅ACLNN通路多核split且归一化后max(indices)恰为255时，padding值写成static_cast<uint8_t>(-1)得255，尾索引与padding误判同组致计数/偏移错位。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：仅ACLNN通路多核split且归一化后max(indices)恰为255时，索引255对应行出现m次丢min(m,9)个梯度贡献，m≤8整行全丢；接口返回成功、无日志，需与golden逐行对拍梯度或发现该行长期不更新才可见。
- **改进措施**：检测 对 max(indices)=255 与 254/300/511 的对照输入跑 aclnnEmbeddingDenseBackward，逐行比对输出与 golden；覆盖 uint8/int32 indices、大 numWeights/小 dim 的多核 split 配置。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/18227 （open，2026-12-02）把 3 处 DataCopyPad padding 改回 (IDX_T)-1 / (int32_t)-1；打补丁后 M255 与原始 L1_081/L1_160/L1_254/L1_256 全部 PASS，未合入、未发布。
- **来源**：https://gitcode.com/cann/ops-nn/issues/11687；https://gitcode.com/cann/ops-nn/pull/18227

### TRN-0854 `opsmath_sortv2_nonsquare_slice_count_oob` SortV2 非方阵分核把切片长度当切片总数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-03

- **原因对象**：算子/内核 / cann / SortV2 tiling 分核
- **原因行为**：CalculateCoreNum 计算 smallCoreNum、bigCoreNum、smallCoreDataNum、bigCoreDataNum 时，把除数/被除数写成单条切片长度 sliceLen 而非切片总数。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：对非方阵二维张量执行 SortV2 且 axis=1 时：shape=[100,16] 所有核合计只排前 16 行，其余 84 行未排序；shape=[16,100] kernel 尝试排 100 行，输出 GM 越界写约 6 倍。
- **改进措施**：检测 用 [100,16] 与 [16,100] 非方阵、axis=1 的 SortV2 输入，与 numpy/torch sort 逐行比对，并用 mssanitizer memcheck 查输出越界写。；修复 待定（issue 给出 sliceCount=max(1,(axis==0)?dimW:dimH) 替换分核公式的修复方向，截至 2026-12-03 未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/5634

### TRN-0855 `opsnn_embeddingdensegrad_scalefreq_sum_then_scale_inf` EmbeddingDenseGradV2 频率缩放先求和致梯度 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-03

- **原因对象**：算子/内核 / cann / EmbeddingDenseGradV2
- **原因行为**：scale_grad_by_freq=True 时先在 fp32 累加 count 个 grad 再乘 1/count；grad 接近 dtype 上限且 count>1 时求和先溢出为 Inf，真值本可表示
- **影响对象**：梯度；模型权重（数值异常）
- **影响详情**：scale_grad_by_freq=True，fp32/bf16 梯度接近上限且同一行累积多次时，反向输出该行 ±Inf；CPU/PyTorch 为有限值。接口不报错，Inf 进入优化器和权重，仅极值输入或逐元素对拍发现。
- **改进措施**：检测 用 fp32/bf16 dtype 上限的 grad、count>1、scale_grad_by_freq=True 跑 aclnnEmbeddingDenseBackward，逐行对照 CPU aten；检查 kernel 是否先乘 1/count 再累加。；修复 待定（issue 给出把 1/count 并入每次 Add 的修复方向，截至 2026-12-03 未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/11755

### TRN-0864 `ops_transformer_moonep_combine_bwd_premultiply_grad` MoonEP 反向 combine 预乘致 grad×grad

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：算子/内核 / cann / MoonEP combine buffer
- **原因行为**：EP≥16 的 combine 预乘分支把 hidden_nvsh 与 route_weights_nvs 相乘后再求和；反向传入的 route_weights_nvs 是梯度 gather 副车，kernel 契约应为纯 K-sum。
- **影响对象**：梯度；模型权重；训练轨迹（静默错误）
- **影响详情**：EP≥16（16P/32P）反向 combine 时 g_x 被写成 Σ g_h·g_w 而非 Σ g_h；g≡1 时输出从 K 变成权重行和，量级级错值，污染该 MoE 层以下所有权重梯度。
- **改进措施**：检测 反向输入 g≡1 时检查 combine 输出是否等于 K（纯 K-sum）；跨 R=15/16 边界对拍同一调用；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/18272 （merged 2026-12-04）：删除 rank_size>=16 的预乘分支，combine 与 _combine_cached 改为纯 K-sum + 路由权重 gather 副车；16P 前向旧约定由调用方自乘。已验证 16P RDV 与 8P 路径。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9290；https://gitcode.com/cann/ops-transformer/merge_requests/18272

### TRN-0872 `ops_transformer_mhc_post_backward_uint32_gm_wrap` mhc_post_backward uint32 基址回绕错梯度

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-05

- **原因对象**：算子/内核 / cann / mhc_post_backward arch35
- **原因行为**：三处 globalItemIdx*n_*D_ 的操作数均为 uint32，乘法先在 32 位内回绕再赋给 uint64；元素总数≥2^32 时后半 item 读写错位。
- **影响对象**：梯度；模型权重；训练轨迹（静默错误）
- **影响详情**：Ascend950 large 用例 7 例 5 例 FAIL：输入元素总数≥2^32 时，gradX 约 27.3% 错，gradHRes/gradHOut/gradHPost 各约 50% 错；后半 item 读到下半区数据，无报错。
- **改进措施**：检测 构造 numel≥2^32 的 mhc_post_backward large 用例，与 64 位参考逐元素对拍 gradX/gradHRes；静态检查 uint32 操作数相乘后再赋 uint64 的代码。；修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/18537 （merged 2026-12-04）：通用模板 tiling 数据 15 个字段与 kernel 索引统一 int64；此前 !17629 已修 9 处 cast。9.3.0 分支同步未核实。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9326；https://gitcode.com/cann/ops-transformer/merge_requests/18537
- **关联**：var:TRN-0271

### TRN-0874 `gbsa_union_tnd_epilogue_srcstride_units` BSA UNION TND epilogue 源步长单位错致 O 错位

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-06

- **原因对象**：算子/内核 / cann / BSA CopyOToGm
- **原因行为**：epilogue CopyOToGm 多行批量搬运把 srcGap 按字节计算，而 DataCopyPad 的 srcStride 以 32 字节数据块为单位；headDim 非 16 对齐时 DMA 跨行寻址错位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：UNION 模式、blockShapeX=8、Q 布局 TND、KV head=1 且 headDim 为 80/96/112 等非 16 倍数时，除每块首行外 attention 输出整行错位；其他布局或非 UNION 路径不触发，无报错。
- **改进措施**：检测 固定 commit 对比 aclnnGenericBlockSparseAttention 与参考实现的 attentionOut，覆盖 headDim 非 16 对齐的 UNION TND 形状。；修复 issue 正文给出修复：srcGap 改为 (embedRound - embed)/(32U/sizeof(ElementOutput))；同目录低精度特化存在同型旧公式（当前 REDtype 恒为 float，暂不可达）。issue 于 2026-12-05 closed，合入版本与 PR 号未核实。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9399
- **关联**：cross:INF-2720

### TRN-0875 `cann_moe_distribute_wild_oob_write` MoeDistribute Dispatch/Combine 野指针写越界

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-06

- **原因对象**：算子/内核 / cann / MoeDistribute kernel
- **原因行为**：aclnnMoeDistributeDispatch与CombineV2/V3在2 rank、EP=1的合法参数下，kernel每次调用都向所有具名入参缓冲区之外的GM地址批量越界写。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：MoE EP dispatch/combine 每次调用越界写 14336B×18（dispatch）与 15360B×6（combine），落点在入参末端之外 362~626KB；无 sanitizer 时静默破坏相邻分配，可表现为无关算子结果漂移或后续崩溃。
- **改进措施**：检测 用 mssanitizer memcheck 跑 2 rank 的 dispatch/combine 两段式调用；或在所有入参后加 guard 区并检查被改写。；修复 待定（#9409、#9410 均 open，2026-12-05；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9409；https://gitcode.com/cann/ops-transformer/issues/9410

### TRN-0886 `matmul_fma_bias_next_tile_race` mat_mul_v3 FMA 模板 bias 被下一 tile 覆盖

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：算子/内核 / cann / block_mmad_fma_mul bias
- **原因行为**：bias 行只有一份 UB 缓冲且缺少 V→MTE2 反依赖，同核下一 tile 的 CopyInBias 会覆盖当前 tile 尚未被 BiasFillVfT 读完的 bias 行
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：Ascend950 fp32 高精度模式（opImplMode=0x20）带 bias 时，同核首 tile 正确、后续 tile 使用下一 tile 的 bias，实测误差约 25.5%；rc=0、无 NaN，训练前反向数值静默偏离。
- **改进措施**：检测 待定；修复 待定（issue 仅给出修复方向：为 bias 行补 V→MTE2 反依赖，使用独立事件 V_MTE2(0x3)，仅 hasBias 路径生效；未核实对应修复 PR 已合入）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12097
- **关联**：cross:INF-2740

### TRN-0895 `cann_embedding_dense_grad_v2_cross_core_merge_tail_columns` EmbeddingDenseGradV2 核间合并漏尾部列

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：算子/内核 / cann / EmbeddingDenseGradV2 核间合并
- **原因行为**：列不分块路径 ProcessNotSplitEltwiseAxis 只让 blockIdx_==0 执行核间合并；一行分成多个列块时，0 号核只合并第一块，后续列块保留单核部分和。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：Ascend950PR/CANN 9.3.0，列不分块且同一索引跨多核、656 列超过 UB 单次搬运量时，尾部列梯度偏小；9918×656、indices 全 1074 应为 -99.18，第 296–655 列仅 -1.92；1024/256 列对照正常，无报错。
- **改进措施**：检测 同一索引重复多次、列数跨过 elewiseDimLastPerUbProcessNum（如 656 列）时，逐列比较 aclnnEmbeddingDenseBackward 输出与 float64 golden；与 1024/256 列对照。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20165（open，9.3.0 回合；master !19660 已合入，未发布）：合并条件改为 blockIdx_ < blockNumForLastProcess
- **来源**：https://gitcode.com/cann/ops-nn/issues/12366；https://gitcode.com/cann/ops-nn/merge_requests/20165

### TRN-0896 `cann_fused_gdn_gating_arch22_naive_softplus_zero_gate` FusedGdnGating 负 softplus 丢值致门控为零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：算子/内核 / cann / FusedGdnGating softplus
- **原因行为**：arch22 kernel 直接算 ln(1+exp(x))/beta；x 为大负数时 exp(x) 被 1 吸收，Ln 得 0，再乘 exp(aLog) 也恢复不了非零门控。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：A2/910B3/CANN 9.3.0：a=-20,aLog=20,beta=1,threshold=20 时 g 应 -0.999999999、实测 -0；a=-15,aLog=15 应 -0.999999847、实测 -1.169；24/24 超差，sigmoid 60/60 正确，无报错。
- **改进措施**：检测 对 FusedGdnGating 构造 a 跨 -20/-15 与较大 aLog 的有限输入，用 FP64 log1p(exp(x)) 参考检查 g；覆盖单行/多行 batch 与 fp16/bf16 输入。；修复 issue 建议 kernel 改用稳定 softplus（log1p 形式），仓内 pytest golden 已用 torch.log1p；未见修复 PR。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9648
- **关联**：cross:INF-2757

### TRN-0897 `npu_flexattention_backward_missing_score_mod_marker` FlexAttention 非 identity score_mod 反向错梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：算子/内核 / torch_npu / FlexAttention 反向 lowering
- **原因行为**：flex_attention 早于 torch_npu wrapper import，反向丢 _NPU_EXPLICIT_SCORE_MOD；非 identity score_mod+BlockMask 误走 mask-out。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：950PR/torch_npu2.17，flex_attention早于wrapper导入；注意力自定义评分+BlockMask+torch.compile 后梯度不对，dQ/dK/dV与eager差0.4~0.8，无报错；改eager或wrapper后误差1e-7。
- **改进措施**：检测 torch.compile(flex_attention) 与 eager 在非 identity score_mod + BlockMask 下对拍 dQ/dK/dV；确认 flex_attention 的 import 早于 torch_npu wrapper 时仍保留 score_mod 标记。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/52220（open，2026-12-22：按 FX 子图是否 identity 判断 score_mod，移除 _NPU_EXPLICIT_SCORE_MOD 标记；未合入/未发布）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6741；https://gitcode.com/Ascend/pytorch/merge_requests/52220

### TRN-0898 `cann_inplace_index_add_simt_sort_loses_updates` inplace_index_add 排序模板丢失几乎全部更新

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：算子/内核 / cann / IndexAdd SimtSort 模板
- **原因行为**：useSort=updatesInAxis/varInAxis≥5切SimtSort（tiling key 500000）；排序与NoSort分支原子加更新丢失约99.9%，执行无报错、perf正常，输出几乎等于var初值。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：Ascend950PR/CANN9.3.0，varInAxis=20000、afterAxis=63、fp16、均匀随机indices：99999非排序100%通过；100000排序匹配0.685%，134500为0.105%，670000/2000000约0%；无报错，输出几乎等于var初值。
- **改进措施**：检测 在 useSort 阈值两侧（99999/100000 updates，var=20000）用 var=0、updates 常量 2^-7、固定种子均匀 indices 做 A/B，逐元素比较输出与 golden；L0 用例都在 useSort<5，必须专门覆盖跨阈值配置。；修复 issue 给出阈值扫描与 ttk 回归用例；未见修复 PR，未核实发布版本。
- **来源**：https://gitcode.com/cann/ops-nn/issues/12320
- **关联**：cross:INF-2744

### TRN-0918 `moe_combine_rstd_noncontig_silent_write` MoE CombineAddRmsNorm 非连续 rstdOut 静默错写

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-12-12

- **原因对象**：算子/内核 / cann / MoE combine rstdOut 写入
- **原因行为**：aclnn 层不校验 rstdOut 连续性、不转连续；各 arch kernel 只按 tokenIndex 线性写，忽略 view strides，也不给 gap 兜底。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：A3 双卡 EP=2、CANN 9.2.1：rstdOut view {8,1,1}/strides {2,1,1} 时两段 rc=0，view 后 4 个元素仍是哨兵、gap 4 处被覆盖；连续对照全对。
- **改进措施**：检测 以非连续 rstdOut 视图调用并回读 view 与 backing gap；检查 aclnn 首段是否拒绝非连续。；修复 issue 建议首段对非连续 rstdOut 返回 161002，或分配连续临时区后 ViewCopy；未核实修复 PR（issue open）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9738
- **关联**：var:TRN-0524；cross:INF-2779

### TRN-0920 `npu_combine_tensors_partial_slice_zeroes_storage` npu_combine_tensors 合并切片清零存储其余元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：算子/内核 / torch_npu / npu_combine_tensors 存储重定向
- **原因行为**：接受连续切片后重定向整个底层存储，只拷回切片可见元素；未传入元素保持新存储的零初值，npu_change_data_ptr 也未按元素/字节校验偏移与容量。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：x=arange(4) 上 npu_combine_tensors([x[:2]]) 后 x 变 [0,1,0,0]（应 [0,1,2,3]），切片外两元素被清零且无报错；训练侧合并 BN 参数/优化器状态时，未传入分片会被静默改写。
- **改进措施**：检测 对部分切片调用 npu_combine_tensors 前后打印原张量全部元素与 data_ptr/storage；检查未传入元素的哨兵值是否被清零；合并前拒绝不完整覆盖的输入。；修复 待定（issue open，2026-12-12；建议合并前校验每个输入完整覆盖存储、同存储重复输入在改地址前报错，并让 npu_change_data_ptr 按元素校验偏移、按字节校验容量）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6826
- **关联**：cross:INF-2788

### TRN-0921 `op_plugin_foreach_inplace_missing_version_bump` foreach 原位快路径漏增版本致错梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：算子/内核 / torch_npu / _foreach_* 原位快路径
- **原因行为**：ACLNN foreach 原位快路径直接向输入写结果，绕过逐张量原位操作的版本递增；视图共享版本计数时也未按写入项累计。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：_foreach_mul_([x],3) 后 x 数据 2→6 但 _version 增量可为 0，backward 读被覆盖的值给出错误梯度且不报错；标量乘列表长度 1/48/49/97 均未通过版本检查。
- **改进措施**：检测 对 foreach 原位操作前后断言 x._version 增量等于写入次数；构造 square().sum() 后 foreach 修改再 backward，与逐张量 mul_ 的报错行为对照。；修复 待定（issue open，2026-12-12；修复方向：快路径补版本递增、共享视图按写入项累计、回退逐项路径避免重复递增；未见 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/880

### TRN-0922 `op_plugin_foreach_copy_host_queue_wrong_value` _foreach_copy_ 主机队列未同步偶发错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：算子/内核 / torch_npu / ForeachCopy 拷贝队列
- **原因行为**：阻塞拷贝直接取设备流而未等待主机队列前序写下发；异步队列只持地址不跟踪主机缓冲生命周期；按源 dtype 分组还会改变跨组读写顺序。
- **影响对象**：数值结果；优化器状态（静默错误）
- **影响详情**：默认队列 200 次阻塞 D2H 有 1 次读回错值；上一项目标作为下一项来源时，混合精度列表按组重排可让后续项读到旧值；异步主机视图复用也可损坏数据。
- **改进措施**：检测 固定时序重复跑阻塞 D2H 拷贝并断言目标全 1；用前一项输出作下一项来源的列表检测跨组重排；异步路径持主机视图反复复用后同步校验 NPU 内容。；修复 待定（issue open，2026-12-12；期望阻塞路径同步传输设备流、异步队列跟踪主机缓冲、分组保持逐项语义；未见 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/879

### TRN-0926 `triton_ascend_libdevice_large_input_reduction` triton-ascend libdevice 大输入归约与 erfc 抵消

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：算子/内核 / triton-ascend / libdevice __hmf_*_fp32 内建
- **原因行为**：A5 上 libdevice 的 sin/cos/tan 与 fmod 走 __hmf_*_fp32 内建，FP32 大参数归约失效；erfc 用 1-erf(x) 相减，x≥3.95 抵消为 0，均未报错。
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：sin(1e10)=-1.015e24（应-0.4875）、cos(1e10)=5.707e25（应0.8731）、fmod(1e9,3)=-26（应1）、erfc(4.0)=0（应1.54e-8）；3.2.0计算sin(1e10)/cos(1e10)正确，3.6.0切换内建引入回归。
- **改进措施**：检测 用 |x|=1e8~1e12 的 sin/cos/tan、1e9~1e38 的 fmod、3.9~5 的 erfc 与 torch CPU 对拍；同时对照 tl.sin/tl.cos 以区分 libdevice 内建路径。；修复 待定（#3848/#3850/#3852 均 open，2026-12-12；#3848 指出 3.6.0 切换 __hmf_*_fp32 引入，可用 3.2.0 对照；未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3848；https://github.com/triton-lang/triton-ascend/issues/3850；https://github.com/triton-lang/triton-ascend/issues/3852
- **关联**：cross:INF-2848

### TRN-0927 `msadapter_chunk_ce_inplace_div_not_written` MSAdapter 分块 CE 原地除法未写回梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：算子/内核 / mindspore / MSAdapter 分块交叉熵
- **原因行为**：MSAdapter 中 CPU 上 add_、div_ 和分块视图的 copy_ 不更新原缓冲区；分块交叉熵以 grad.div_(有效 token 数) 原地归一化时，参数梯度保留未除累计值。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：3 个有效 token、p=2、单 token 损失 2p+0.1p：平均 loss 显示 4.2，参数梯度 6.3（应 2.1），loss 正确而梯度 3 倍偏大且无报错；no_grad 下 grad_and_value 还直接报错。
- **改进措施**：检测 对分块 CE 的平均 loss 与参数梯度分别和单块参考对拍；单独测试 grad.div_(n)、slice 视图 copy_ 是否写回原缓冲；覆盖全忽略标签时分母下限。；修复 待定（issue open，2026-12-12，MindSpore next_gen 3e14fef；期望 add_/div_/copy_ 更新原缓冲区并恢复外层梯度模式；未见 PR）
- **来源**：https://atomgit.com/mindspore/mindspore/issues/29890；https://atomgit.com/mindspore/mindspore/issues/29895

### TRN-0929 `ascend950_activation_grad_extreme_overflow_family` Ascend 950 激活与梯度极值中间溢出族

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-13

- **原因对象**：算子/内核 / cann / arch35 激活/梯度实现
- **原因行为**：arch35 多个激活与反向实现对有限输入先乘、先平方或先取指数，计算易溢出中间量，未改用代数等价、中间量有界形式。
- **影响对象**：梯度；数值结果；隐状态（数值异常）
- **影响详情**：MishGrad/SoftsignGrad/SoftplusGrad/LogSigmoidGrad 对有限大输入返回 0；SwishGrad 返回 NaN；Softplus beta=±2^-128、Elu alpha*scale=1 时前向变 Inf；AtanGrad 有限大输入梯度为 0。
- **改进措施**：检测 对 950 arch35 的 Mish/Softsign/Softplus/Swish/LogSigmoid/Atan/Elu 用大幅值有限输入与上游梯度扫描，与 CPU fp64 参考对拍梯度，特别检查返回 0 或 NaN 的样本。；修复 待定（#12613/#12615/#12622/#12623/#12624/#12625/#12646 与 ops-math #6114 均 open，2026-12-12；多数给出有界重排方向，未见合并 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12613；https://gitcode.com/cann/ops-nn/issues/12615；https://gitcode.com/cann/ops-nn/issues/12622；https://gitcode.com/cann/ops-nn/issues/12623；https://gitcode.com/cann/ops-nn/issues/12624；https://gitcode.com/cann/ops-nn/issues/12625；https://gitcode.com/cann/ops-nn/issues/12646；https://gitcode.com/cann/ops-math/issues/6114
- **关联**：var:TRN-0519

### TRN-0935 `aclnn_randperm_seed_offset_ignored` aclnnRandperm offset>0 忽略 seed 致排列相同

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：算子/内核 / cann / aclnnRandperm AICPU 路径
- **原因行为**：A2/A3 AICPU 路径在 offset!=0 时把流起点取为 offset、未把 seed 并入 Philox key，改 seed 输出逐元素不变；seed=-1 且 offset=0 时同参多次调用不确定。
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：分布式训练用 seed=base+rank、offset=step 时，offset>0 后所有 rank 得到同一排列，采样/打乱被对冲；seed=-1 结果不可复现、训练无法回放。两段返回均为 0。
- **改进措施**：检测 同一 offset 换两个 seed 比较排列是否相同；同参重复调用比较逐位一致性，覆盖 n=8/32/1000/100000 与 seed=-1、offset>0。；修复 待定（issue open，2026-12-13；未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-math/issues/6125

### TRN-0943 `aclnn_normal_broadcast_random_reuse` aclnnNormal 广播时复用同一随机样本

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：算子/内核 / cann / aclnnNormalTensorTensor
- **原因行为**：A2/A3 V2 分支用 mean 副本作形状模板生成一份随机数 z，元素数等于 mean；mean 小于 out 时同一 z 被 broadcast 复制到所有输出位置，缺少 950 V3 的 self 预广播。
- **影响对象**：数值结果（静默错误）
- **影响详情**：mean=[1]×std=[4] 时 out 的 4 个元素逐位相同（distinct=1/4），同形对照 4/4 不同；作为 dropout 噪声或批量采样时同 batch 元素完全相关，分布方差不变、无报错。
- **改进措施**：检测 同 seed 跑 mean 广播形状与同形对照，统计 out 的不同比特数；mean 元素数小于 out 时 distinct < numel 即命中。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9352（closed，未合入，未发布）；#6120 于 2026-12-25 closed，修复状态未核实
- **来源**：https://gitcode.com/cann/ops-math/issues/6120；https://gitcode.com/cann/ops-math/merge_requests/9352；https://gitcode.com/cann/ops-math/issues/6516
- **关联**：cross:INF-3166

### TRN-0944 `thnn_fused_lstm_cell_grad_one_minus_g2` LSTM cell 反向 1-g² 相消放大梯度误差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：算子/内核 / cann / thnn_fused_lstm_cell_grad
- **原因行为**：dg 用 1-g² 计算 tanh 导数，g 接近 ±1 时两个接近 1 的数相减在 fp32 下发生灾难性相消，相对误差随 1/|1-|g|| 放大。
- **影响对象**：梯度（静默错误）
- **影响详情**：Ascend950PR aclnn 三方 cross_check：storage∈(0.9,1) 用例由 FAIL 转 PASS，修复后 L0-013/L0-030 连跑 10/20 次 MD5 一致；误差在 loss 曲线与日志上不可见。
- **改进措施**：检测 对 g∈(0.9,1) 与负侧 -1 附近构造 thnn_fused_lstm_cell_grad 用例，与 fp64 参考比 dg；检查 g≈±1 时相对误差是否突增。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20063 （merged）与 !20064：dg 改为 (1-g)(1+g)，1-g 在 g∈[0.5,2] 按 Sterbenz 精确、1+g 良态，乘积全域无相消。
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/20063；https://gitcode.com/cann/ops-nn/issues/12131

### TRN-0945 `bmm_expand_broadcast_collapse_stride` bmm expand 广播折叠破坏转置/slice stride

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：算子/内核 / cann / BMM expand batch 折叠
- **原因行为**：9.3.0 的 CollapseExpandBroadcastBatch 对 batch stride=0 的 expand 输入折叠 batch 维；输入叠加内 2 轴转置或 slice 视图时折叠破坏 stride 语义，读写错位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：转置/slice 视图 + expand batch 的 bmm 输出与参考不一致（精度错误）；普通 ND expand 正常。修复在折叠前校验内 2 轴连续，不连续即不折叠。
- **改进措施**：检测 用内 2 轴转置或 slice 视图构造 bmm 的 expand batch 输入，与连续布局参考对拍；覆盖矩阵维 k/n=1 的边界（IsContiguous 会跳过 shape==1 维）。；修复 回退 PR https://gitcode.com/cann/ops-nn/merge_requests/20054（状态本批次未更新，未核实）；修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20059（merged，2026-12-18，折叠前显式校验矩阵维 ND 连续）；发布版本未核实
- **来源**：https://gitcode.com/cann/ops-nn/pull/20059；https://gitcode.com/cann/ops-nn/pull/20054
- **关联**：cross:INF-2808

### TRN-0947 `megatron_triton_fusion_int32_offset_overflow` Megatron Triton 融合核 int32 偏移溢出

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-12-15

- **原因对象**：算子/内核 / megatron-lm / MLA/GDN Triton 融合核
- **原因行为**：fused_mla_yarn_rope_apply 4 核与 fused_pre_gated_delta_rule 7 核用 int32 乘 stride 算行偏移，总元素偏移达 2^31 时回绕为负并符号扩展，读写越界或静默错值。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：长上下文/大 batch 下 (tokens-1)*stride≥2^31 触发：AbsorbedMLA 29,129 local tokens 起可溢出，前向读错或反向 d_qkvzba 写错，可能 CUDA illegal memory access 或静默错读/错写。
- **改进措施**：检测 用长序列 MLA/GDN 配置与 fp64/torch 参考逐位比对；检查 kernel 中 pid/偏移乘法是否提升为 int64；issue 的 RTX PRO 6000 最小复现可直接跑。；修复 待定（issue open，2026-12-14；未见 PR；同类修复为 program_id 与偏移乘法转 int64）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10578；https://github.com/NVIDIA/Megatron-LM/issues/10596；https://github.com/NVIDIA/Megatron-LM/issues/10861
- **关联**：var:TRN-0147

### TRN-0955 `torch_npu_cached_dropout_eval_uses_training_mask` 缓存 Dropout 评估模式仍用训练掩码

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / NpuCachedDropout
- **原因行为**：启用dropout ensemble时，NpuCachedDropout前向只判断丢弃概率和队列状态，读取缓存训练掩码前未检查self.training，train()最后一次前向预生成的掩码会在eval()前向被取出并应用。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：128 个 1、p=0.5，train() 预热后切 eval()，128/128 元素全部变为 0 或 2（应原样返回 1）；评估/前向推理被训练 dropout 掩码污染，无报错。
- **改进措施**：检测 按 issue 脚本启用 enable_dropout_ensemble，train() 预热后切 eval() 检查输出是否恒等输入。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6872

### TRN-0957 `torch_npu_fusion_attention_dropout_seed_offset_ignored` FA dropout 显式 seed/offset 被忽略

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / FA dropout RNG
- **原因行为**：融合注意力掩码生成无条件从默认生成器获取随机状态，覆盖调用方显式传入的 seed/offset；只有未给定非零 seed 时才应申请默认生成器状态。
- **影响对象**：数值结果；输出分布；梯度（不可复现）
- **影响详情**：manual_seed(24681) 后以 keep_prob=0.75、seed=123、offset=12 调 npu_fusion_attention，前向返回 (24681,0) 而非 (123,12)；同一显式 seed 无法复现掩码，反向重建 mask 也错。
- **改进措施**：检测 传显式非零 seed/offset 调用 npu_fusion_attention，检查返回随机状态是否为入参；对比两次同参调用输出。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6876
- **关联**：var:TRN-0776

### TRN-0958 `torch_npu_scatter_nd_update_missing_version_bump` scatter_nd_update_ 漏增版本致错梯度

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / npu_scatter_nd_update_
- **原因行为**：自定义原位算子 npu_scatter_nd_update_ 缺少 ADInplaceOrView 注册，写入后不递增保存张量版本号，autograd 无法发现前向保存的输入已变。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：w*values 前向后在 no_grad 中 npu_scatter_nd_update_ 原位改写 values，旧 loss 反传未报版本冲突，返回 grad.sum()=3（使用修改后的 1/2 值，应 0 或报错），依赖该张量的参数/权重梯度被悄悄算错。
- **改进措施**：检测 前向保存输入后 no_grad 调 npu_scatter_nd_update_ 再 autograd.grad 旧 loss，检查是否抛 modified by inplace 或返回修改后的梯度。；修复 待定（issue open，2026-12-14；缺少 ADInplaceOrView 注册，未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6878
- **关联**：var:TRN-0921

### TRN-0959 `torch_npu_get_part_combined_tensor_storage_offset` get_part_combined_tensor 忽略视图偏移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / get_part_combined_tensor
- **原因行为**：get_part_combined_tensor 按底层 storage 起点计算分段位置，遗漏传入视图自身的 storage_offset，分段结果整体向前错位 offset 个元素。
- **影响对象**：数值结果；优化器状态（静默错误）
- **影响详情**：source arange(12)[3:8] 上取 index 1 长度 4，应 [4,5,6,7]，实测 [1,2,3,4]（提前 3 个元素）；优化器拿到大张量的一段时会把错位数据当参数/状态段，无报错。
- **改进措施**：检测 在带非零 storage_offset 的连续视图上调用 get_part_combined_tensor，与 view[idx:idx+len] 对比。；修复 待定（issue open，2026-12-14；需把视图 storage_offset 计入分段起点，未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6869

### TRN-0961 `op_plugin_expm1_near_zero_cancellation` expm1 近零返回 0 丢失非零值

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / expm1
- **原因行为**：torch.expm1 在 NPU 上先舍入 exp(x) 再减 1，|x|≈2^-26 时 x 小于 1 附近舍入间隔，结果精确消去为 0；CPU 可表示非零值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：x=[2^-26, -2^-26] FP32：参考 ±1.490116e-8，NPU 均返回 0.0；小值 expm1 下游 log/除法立刻变 -inf/inf，910B2/CANN 9.2.0 实测。
- **改进措施**：检测 对 2^-26、-2^-26 等近零 FP32 输入对比 torch.expm1 与 FP64 参考。；修复 待定（issue open，2026-12-14；修复需近零稳定计算，避免 exp(x)-1 相消）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/891
- **关联**：var:TRN-0888；cross:INF-2586

### TRN-0962 `op_plugin_fp16_normalization_denominator_overflow_zero_grad` op-plugin FP16 大分母溢出清零梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / 加权 CE / pooling 反向归一化
- **原因行为**：反向归一化把总权重或窗口元素数（65536）按输入类型转成 FP16 时溢出为 inf，除法后梯度全部变为 0 或反向路径丢失；前向 loss 仍正确。
- **影响对象**：梯度（静默错误）
- **影响详情**：FP16 加权 CE：权重和 65536、loss=1.3867 但首样本梯度全 0（应 [-0.375,0.125,0.125,0.125]）；FP16 256×256 自适应平均池化反向 grad 总和 0（应 1）。loss 正常、无报错。
- **改进措施**：检测 用 FP16 大权重和/大窗口做加权 CE 与 adaptive_avg_pool2d，检查 loss 是否有限、input grad 是否被清零并与 FP32 参考对比。；修复 待定（issue open，2026-12-14；归一化改 FP32 可保留梯度，未见 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/894；https://gitcode.com/Ascend/op-plugin/issues/888

### TRN-0963 `op_plugin_fp16_cumsum_accumulation_loss` cumsum FP16 累加丢小增量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / torch_npu / cumsum FP16
- **原因行为**：torch.cumsum 对 FP16 输入直接用 FP16 累加，4096 附近无法保留 0.125 增量，大数抵消后低位无法恢复。
- **影响对象**：数值结果（静默错误）
- **影响详情**：[4096,0.125,-4096,0.125]×512 沿唯一维 cumsum，末项 NPU 0、参考 128，2048 个前缀 2031 个与 FP64 舍入到 FP16 参考不同；需 FP32 累加仅在写回转 FP16。
- **改进措施**：检测 构造大数相消后带小增量的 FP16 序列，比较 NPU cumsum 与 FP64 cumsum 转 FP16 的逐项输出。；修复 待定（issue open，2026-12-14；修复方向 FP32 累加，未见 PR）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/892
- **关联**：cross:INF-1473

### TRN-0968 `cann_scatter_nd_arch35_indices_ub_overflow` scatter_nd arch35 UB 队列越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / scatter_nd arch35 UB 队列
- **原因行为**：arch35 scatter_nd InitBuffer 给 indices UB 队列只多预留 +=2 个索引，tile 错位时单次需多一整行 rankSize 个索引；溢出写到相邻 inQueX 污染 x 数据。
- **影响对象**：数值结果（静默错误）
- **影响详情**：常规 shape（输出 2^6×3×25000 fp16、indices (192,7) int32、x (192,25000)）随机合法索引即精度 FAIL，输出出现 1112.0（x∈[1,192]），多次运行失败率 94.18–99.62%，无报错。
- **改进措施**：检测 用 issue 的 repro 脚本在 950PR 复现随机合法索引 scatter_nd，与 numpy golden 对比；或检查 InitBuffer 预留是否为一整行 rankSize。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20320（open，未合入）：改为 += (rankSize>2?rankSize:2)
- **来源**：https://gitcode.com/cann/ops-nn/issues/12771；https://gitcode.com/cann/ops-nn/merge_requests/20320
- **关联**：cross:INF-2815

### TRN-0969 `cann_gru_backward_arch35_two_precision_defects` aclnnGRUBackward arch35 两处精度缺陷

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / aclnnGRUBackward arch35
- **原因行为**：arch35 GRU 反向：ReduceS1 在 MTE3 读 ubTmp 后缺 MTE2 写等待形成 WAR 竞争；dgate 驻留路径 L0A chunk 偏移与 mStep 无关，mStep>16 时 chunk≥1 读未写区域。
- **影响对象**：梯度（不可复现）
- **影响详情**：S1 路径 H∈(2048,4096]、奇数 B≥57 时某些行梯度随时间步被随机污染，同输入重复调用结果不同（30%–75%）；mStep>16（实测 B=49/63/64/113/127、H=128）时 dgate 路径确定性算错某些 chunk 梯度。前向/loss 正常、无报错。
- **改进措施**：检测 同一输入 T128/B65/I512/H4096 连跑≥20次比较各行 dx 是否稳定；按接口门控做 fp32 精确反向递推逐行对拍 dgate。；修复 待定（issue open，2026-12-14；需补 MTE3→MTE2 同步与修正 L0A chunk 偏移，未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12784

### TRN-0970 `cann_fused_matmul_relu_950pr_partial_blocks` FusedMatmul 950PR relu 仅 1/64 区块

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / FusedMatmul relu 950PR
- **原因行为**：950PR fp16 relu 融合路径只对 1/64 的输出区块执行 relu，其余区块直接写出未融合的矩阵乘负值；两段接口均返回 0。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：4096×4096×4096 x1 全 1、x2 偶数列 -1 奇数列 +1：8,388,608 个偶数列元素中 8,257,536 个仍为 -4096，仅 y[3072:4096)x[0:256) 被 relu 为 0；期望偶数列全 0。
- **改进措施**：检测 950PR 上跑 fp16 4096^3 FusedMatmul relu 与 y=relu(x1@x2) 参考比对，或计数负值输出区块。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12796
- **关联**：cross:INF-2813

### TRN-0971 `cann_layernorm_stats_early_rounding_constant_rows` LayerNorm统计量可能提前舍入且某些行宽常量行非零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / LayerNormV4/AddLayerNorm
- **原因行为**：高精度 LayerNorm 请求保存 FP32 mean/rstd 时，仍可能按低精度仿射参数（gamma/beta）的类型提前保存/舍入；某些行宽下 LayerNormV4/AddLayerNorm 均值规约不准。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：BF16/FP16 x=ones(7,64)+ε 样例：160 组高精度统计量 96 组与修正参考不同；BF16 常量行融合输出 max abs diff 0.0048；174 组常量样例 90 组均值不准，输出/输入梯度最大差 0.9981/120.1992。无报错。
- **改进措施**：检测 对比 aclnnLayerNormWithImplMode/AddLayerNorm 的 FP32 mean/rstd 与 FP64 参考，并检查常量行（x≡c）输出/input grad 是否为 0。；修复 待定（issue open，2026-12-14；需统计量按请求 FP32 保存、常量行均值准确，未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12809

### TRN-0972 `cann_scaled_masked_softmax_fp16_scale_overflow` ScaledMaskedSoftmax FP16 缩放溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / aclnnScaledMaskedSoftmax
- **原因行为**：低精度输入乘 scale 在进入 softmax 前仍以 FP16 计算，有限输入乘 scale 可溢出为 inf，即使乘积有限也会先舍入改变相邻元素差值使概率偏离参考。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：shape (2,4,128,128) FP16 x≈32768、scale=2：240 组中 16 组有限性与参考不同，FP16 有限结果最大绝对误差 0.00537；偏移 1024/scale=1/√128 也有有限值误差。无报错，masked 位置输入梯度应 0。
- **改进措施**：检测 构造 x≈32768 FP16 与 scale=2，比对 aclnnScaledMaskedSoftmax 与 FP32 参考的有限性与概率误差；检查中间量是否 FP32。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12813
- **关联**：cross:INF-2106

### TRN-0973 `cann_gbsag_grad_dq_l1_buffer_race` GBSAG 反向 dQ 缺同步非确定

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：算子/内核 / cann / GBSAG arch22 反向
- **原因行为**：arch22 GBSAG 反向对含因果尾键的行额外发尾块任务，与前任务复用同一 K L1 双缓冲槽前未等待 MTE1 读完 dQ，MTE2 新 K 覆盖旧 K 造成读后写竞态。
- **影响对象**：梯度（不可复现）
- **影响详情**：同一输入同卡连跑 dQ 逐位不同；910B3 12 条长序列用例 dQ 违例 767–20,584、每次污染位置不同；O-C-O 加同步后 20,637→0→18,958 证因；dV 违例固定为独立精度问题。
- **改进措施**：检测 同一输入连续多次运行 GBSAG 反向逐点比较 dQ；检查 L1 双缓冲槽复用前是否有 MTE1→MTE2 同步/事件。；修复 issue #9886 已 closed；修复 PR/合入版本未核实（正文未列 PR 链接）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9886

### TRN-0980 `opsmath_dropout_keep_prob_narrowing` Dropout keep_prob 窄化致掩码/缩放错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / aclnnDropout keep_prob
- **原因行为**：keep_prob 提前窄化到输入 dtype 致 BF16/FP16 Dropout 缩放偏移；arch35 IsProbEqual 捷径使小 p 跳过 mask、FP16 近 p=1 清零。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4 BF16 p=3/1024 输出 1.0078125（应 1.0）；950 arch35 仿真 p=1e-8 不读 mask 原样拷贝 x、FP16 近 p=1 清零；9999 点 BF16 24.99% 缩放偏移，FP16 backward scale=65504 溢出 +Inf。
- **改进措施**：检测 在 910B/950 上用 BF16/FP16 x=1,mask=1 扫 p（含 1e-8、3/1024、1-2^-25）走 aclnnDropout/DoMask/Backward，对比精确缩放与 mask 语义。；修复 待定（#6206 open，2026-12-15，CANN 9.3.0；源码定位 dropout_common.h 与 drop_out_do_mask）
- **来源**：https://gitcode.com/cann/ops-math/issues/6206

### TRN-0981 `opsmath_reduce_batch_invariant_align` reduce batch 一致性对齐越界致结果错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / reduce batchInvariant 模板
- **原因行为**：batchInvariant用升精度dtype对齐ubFactorA，stage2 copy-in按UB_BLOCK/MIN_DTYPE_BYTES对齐；fp16输入、p=3、groupR>1归约时88→96超basicBlock越界
- **影响对象**：数值结果（不可复现）
- **影响详情**：涉及 reduce_sch.h，影响 LpNormV2、ReduceMean/Std/Var 等 reduce 算子；opbase master !1427 / 9.3.0 !1428 修复 ALIGN_ELEMS 按 MinDtypeBytes 计算。
- **改进措施**：检测 在 batch invariant 模板用 fp16 p=3、groupR>1 跑 LpNormV2/ReduceMean，对比 CPU 参考并重复运行检查 UB 越界与不可复现；核对 ubFactorA 对齐单位。；修复 修复 PR https://gitcode.com/cann/opbase/merge_requests/1427 （master）与 https://gitcode.com/cann/opbase/merge_requests/1428 （9.3.0），合入/发布未核实
- **来源**：https://gitcode.com/cann/ops-math/issues/6243

### TRN-0982 `opsmath_topkv2_sorted_false` TopKV2 sorted=False 特定 N 输出全错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / TopKV2 sorted=False
- **原因行为**：Ascend 950/CANN 9.2 上 TopKV2(sorted=False) 在 N=6,502,500、K=100,000 时显示特定 N 区间分支错误；sorted=True 或 N=5.9M/7.0M 不触发。
- **影响对象**：数值结果（静默错误）
- **影响详情**：100000/100000 gather_mismatch，无越界索引、无哨兵破坏；固定 seed 100% 复现，同 shape sorted=True 全部正确；N=7,000,000 sorted=False 也正确，说明特定 N 区间分支问题。
- **改进措施**：检测 Ascend 950 CANN 9.2 上扫 N/K 边界调用 TopKV2 sorted=False，检查 vals==x.gather(idx)、OOB 与哨兵破坏；对照 sorted=True。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9924（merged，2026-12-24，修 TopKV2 sorted=false 精度；发布未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/6229；https://gitcode.com/cann/ops-math/merge_requests/9924

### TRN-0984 `opsnn_clipped_swiglu_910b_trunc_sync` ClippedSwiglu 910B group_index 截断

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / ClippedSwiglu 910B/910_93
- **原因行为**：group_index 搬运把 groupNum*8 字节强转 uint16，groupNum>=8192 截断；Cast→ReduceSum 缺 PIPE_V barrier，V→S 缺 HardEvent，groupSum 可读旧值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：192KB UB 下 CountMaxPair 合法允许 groupNum 最高 12159；910B/910_93 上 ClippedSwiglu 遇 groupNum>=8192、BF16 小 UB 或空张量边界时，可能静默算错输出和梯度，接口不报错。
- **改进措施**：检测 在 910B/910_93 上用大 groupNum（>=8192）、BF16 小 UB、空张量调用 ClippedSwiglu，对拍输出与梯度；核对 group_index DataCopyParams 与 V→S 同步。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/19468 （open，按 issue 关联）；发布未核实
- **来源**：https://gitcode.com/cann/ops-nn/issues/12895

### TRN-0985 `opsnn_gather_elements_v3_offset` GatherElementsV3 非 gather 维偏移错读

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / GatherElementsV3
- **原因行为**：kernel 用 index 的 pre/post 展平坐标直接乘 x 步长；index 非 gather 维小于 x 时读错元素或越界。
- **影响对象**：数值结果（静默错误）
- **影响详情**：index 非 gather 维小于 x 对应维的合法形状下，GatherElementsV3 读取错误元素或越界；接口不报错。Host/Kernel 静态模型复现，未在 NPU 执行；文档约束为空，示例为 x 3x3、index 2x2。
- **改进措施**：检测 构造 x[2,3,4]、index[2,1,2]、dim=2 的合法 GatherElements，对比输出 [0,1,12,13]；检查非 gather 维 index<x 时偏移与校验。；修复 待定（#12888 open，2026-12-15，master 5371098c；未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12888

### TRN-0986 `opsnn_rmsnorm_grad_arch35_precision` RmsNormGrad arch35 反向精度超差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / RmsNormGrad arch35
- **原因行为**：arch35 RmsNormGrad 的 dx/dgamma 计算顺序与 GPU 不同，新精度标准 2.1 下批量超差；PR !20447 对齐顺序修反向。
- **影响对象**：梯度（静默错误）
- **影响详情**：CANN 9.2.0 DT_L2 414 条失败用例复现集；RmsNormGrad 反向对齐后消除超差；RmsNorm 前向同源修复已由推理库 INF-2844 收录。
- **改进措施**：检测 在 Ascend 950DT/PR arch35 上用 RmsNormGrad 对 414 条精度失败集做三方 cross_check，跟踪 dx/dgamma 与 A100 参考的 ULP/误差；验证 PR !20447 对齐后通过。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/20447 （open）与 https://gitcode.com/cann/ops-nn/pull/20477 （open 合并 !20447+!20448）；未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/12894；https://gitcode.com/cann/ops-nn/pull/20447；https://gitcode.com/cann/ops-nn/pull/20477
- **关联**：cross:INF-2844

### TRN-0987 `opsnn_segment_sum_deterministic_slots` SegmentSum 确定性固定 128 槽核数错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / SegmentSum SIMT 确定性
- **原因行为**：确定性路径每核 2 槽却固定按 128 槽（64 核）分配和归并；核数非 64 时漏初始化槽、ID 与部分和区重叠或越界。
- **影响对象**：数值结果（静默错误）
- **影响详情**：56 核只初始化 112 槽，归并读 16 个未初始化值（950 真机 6/6 通过修复）；72 核需 144 槽，64-71 核 ID 与部分和区重叠并越界；host UT/CPU 模拟 72 核。
- **改进措施**：检测 在 SegmentSum arch35 SIMT 确定性模式分别模拟/实跑 56/64/72 核，检查 workspace 容量、槽初始化范围与归并结果。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/20459 （open，WIP；按实际启动核数分配），issue #12890 open
- **来源**：https://gitcode.com/cann/ops-nn/issues/12890

### TRN-0988 `opstransform_ffn_worker_batching_ready` FfnWorkerBatching 部分就绪误判空快照

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / ffn_worker_batching
- **原因行为**：Ascend 950 异步 RECV 按全部 session ready flag 全局累加和判就绪；多个部分就绪 session 凑满阈值即发空快照、消费 0 个并推进游标。
- **影响对象**：训练样本流；可用性/进度（静默错误）
- **影响详情**：代码走查（未上板）：两 session 各 4 flag、总阈值 8 即误判；预期至少一个 session 自身满值才消费。修复 PR !17451 同时改 flags[8] 描述符，与 !16550 配套。
- **改进措施**：检测 在 Ascend 950 syncFlag=True 异步 RECV 构造多个各只有部分 ready flag 的 session（如两个各 4），检查等待判定、快照行与游标推进。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/17451 （open，与 !16550 配套）；未发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9941
- **关联**：var:TRN-0424

### TRN-0989 `opstransform_indexer_kl_loss_trunc` Indexer KL loss 概率截断致负 KL

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / SparseIndexerGradKLLoss
- **原因行为**：VectorLoss 硬编码 1e-8 概率截断，尖锐分布下 FP32 loss 系统性低估（最高 -97.69%），并可输出严格负 KL。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：910B4 CANN9.3.0 FP32权重，尖锐index logits尾部概率<1e-8触发；调用rc=(0,0,0)；精确KL57.006028实测11.471220，另例负KL；1000例609 PASS/391 FAIL，263例FP32 loss失败最高-97.69%。
- **改进措施**：检测 在 910B4 CANN9.3 上用 aclnnSparseLightningIndexerGradKLLoss 跑尖锐 index logits 解析算例与 ATK 批量，对比 fp64 KL、检查 loss 是否非负及梯度。；修复 待定（#9945 open，2026-12-15）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9945

### TRN-0990 `opstransform_masked_causal_conv1d_uint32` MaskedCausalConv1d uint32 地址截断算错

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / MaskedCausalConv1d arch35
- **原因行为**：ParseTilingData 将 int64 tiling 参数存入 uint32，xSStride_ 在 B×H≥2^32、SkipBytes 在 B×H>2^31 时回绕，存在 DMA 越界风险。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend950PR CANN9.3.0 恒等卷积 w=[0,0,1]：shape {2,131073,16384} fp16 修复前 2^31 个元素不一致、修复后通过；{2,131072,16384} 与 {262144,2,8256} 正常；仅类型提升，无逻辑改动。
- **改进措施**：检测 在 Ascend950PR 用 B*H>=2^31 的大 shape（如 {2,131073,16384}）跑 MaskedCausalConv1d 恒等卷积，逐位对比输出与输入；检查 tiling 字段 uint32/uint64。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/19151 （master，已合入）与 https://gitcode.com/cann/ops-transformer/merge_requests/19702 （9.3.0，merged）；发布未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9703；https://gitcode.com/cann/ops-transformer/merge_requests/19151；https://gitcode.com/cann/ops-transformer/merge_requests/19702

### TRN-0991 `opstransform_norm_rope_concat_ub` NormRopeConcat 无 Norm 大 head UB 越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / NormRopeConcat 910B
- **原因行为**：无 Norm 时 normCoeff=0 使 UB 预算漏计实际缓冲，大 head 核内分配超出 192KB 上限 66-78KB；另小 UB 减法下溢、PreProcess Cast 读未初始化 UB。
- **影响对象**：数值结果（数值异常）
- **影响详情**：Ascend 910B/910_93上NormRopeConcat在normType=NONE且normAddedType=NONE大head，或小UB/RoPE PreProcess边界下，接口可能不报错输出NaN或错值，需mssanitizer/对拍才能抓到；CANN版本未知。
- **改进措施**：检测 在 910B/910_93 上用 normType=NONE && normAddedType=NONE 的大 head 输入跑 NormRopeConcat，mssanitizer/UB 审计分配是否超 192KB；对小 UB 与 RoPE PreProcess 检查 Cast 长度与下溢。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/19259 （open）；未发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9953

### TRN-0992 `opstransform_sparse_flash_attn_grad_indices` SparseFlashAttentionGrad 非升序索引越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：算子/内核 / cann / SparseFlashAttnGrad
- **原因行为**：910B4/arch22、CANN 9.3.0-20261202、FP16/BF16 下，K=1024、S2>8192、无-1填充且 sparseIndices 非升序未正确处理；FP16 CalSoftmaxGrad 未缩放 dS。
- **影响对象**：梯度（静默错误）
- **影响详情**：非升序 sparseIndices 下 rc=(0,0,0)；S2=8195 残块触发 mssanitizer 报 GM 5088B 非法读，FP16 dQ 1.74e-2、dK 4.18e-2、dV 3.27e-1，BF16 类似；S2=8200 对齐仅交换首对 [2,1] 也产生同等大偏差。
- **改进措施**：检测 在 910B4 CANN9.3 上构造文档合规 K=1024、无 -1 填充的 sparseIndices，对比升序 vs 非升序（尾块首槽/交换首对）并用 mssanitizer memcheck 检查 GM 越界；对拍 dQ/dK/dV 与 fp32 参考。；修复 待定（#9926 open，2026-12-15）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9926

### TRN-1004 `cann_addlora_empty_adapter_offset_wrap` AddLora 空适配器漏算与权重偏移回绕

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / aclnnAddLora 批处理与权重偏移
- **原因行为**：ComputeBatchIndice 跳过连续空适配器请求不累加；weightA/weightB 偏移按 uint32 乘加，大权重下偏移回绕到 Adapter 0。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：910B4/CANN 9.3.0 FP16：24 条只选适配器 3 时前 2 行保持初值 10（应 14）；weightB/weightA 用例选适配器 16 输出等同适配器 0，最大绝对误差 16/256；两段返回 0。
- **改进措施**：检测 在 910B 上做两向对拍：连续空适配器小张量（W=4,L=1,H2=16,B=24）逐行查 y 是否累加；大权重适配器 16 与适配器 0 的输出对照，确认偏移无回绕。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9514（open，2026-12-16；跳过空适配器并将权重偏移扩 64 位，待 CI/910B 硬件验证，未发布）
- **来源**：https://gitcode.com/cann/ops-math/issues/6262；https://gitcode.com/cann/ops-math/merge_requests/9514
- **关联**：cross:INF-2870

### TRN-1005 `cann_matmul_slice_stride_int32_truncation` Matmul slice 视图 stride 超 INT32 截断

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / aclnnMatmul 3510 slice 通路
- **原因行为**：非连续slice通路中，左矩阵视图viewStrides(0)超过INT32_MAX时，tiling侧srcNdStride/rowStride按32位存取被截断，kernel用截断stride计算偏移，极端场景存在越界风险。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend 3510系列DAV_3510/9201/9202、CANN master：3D左矩阵非连续slice视图viewStride(0)<0或>INT32_MAX时，aclnnMatmul返回成功但输出与参考不一致。
- **改进措施**：检测 在 3510 上构造左矩阵视图 viewStride(0)>INT32_MAX 走 IsSliceNonContiguous，与 contiguous/NumPy 参考逐元素对比；检查 tiling srcNdStride/rowStride 是否截断。；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/20331（merged，2026-12-14；IsSliceNonContiguous 对 stride(0)<0 或 >INT32_MAX 返回 false 回退 Contiguous，IsSelfNonContiguous/GetSliceInfo 同步拦截；发布版本未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12922；https://gitcode.com/cann/ops-nn/merge_requests/20331

### TRN-1006 `cann_sparse_segment_mean_idx_u32_wrap` sparse_segment_mean 大索引乘法 uint32 回绕

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / sparse_segment_mean 索引偏移
- **原因行为**：arch35 SIMT/full_load 路径把 idx（int32/uint32）与 uint32 innerSize 相乘后才赋给 int64，idx*innerSize≥2^32 时按 uint32 回绕，读到错误行。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950DT/arch35/CANN 9.3.0：x=(2097153,2048) fp16、idx=2097152 合法，idx×innerSize 回绕为 0 读 x[0]，输出均值错成另一行（expected≈1.2、actual≈9.99）；无越界无崩溃，>2^32 元素触发。
- **改进措施**：检测 在 950DT 上构造 x=(2097153,2048) fp16、indices 全指 2097152、segment_ids=0，比较 sparse_segment_mean 与 CPU 参考；同时用 2^31 元素对照确认阈值在 2^32。；修复 待定（#12928 open，2026-12-16；建议索引乘法提升 int64 或 gatherSize*innerSize>2^32 时拒绝/切分）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12928
- **关联**：cross:INF-2875

### TRN-1007 `cann_maxpool3dgrad_ndhwc_stride_truncation` MaxPool3DGrad NDHWC stride 与输出维截断

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / MaxPool3DGrad NDHWC
- **原因行为**：NDHWC big kernel 把 LoopMode Src/DstStride 强转 uint32 写入 uint64 字段；SIMT 输出 Di/H/W 为 int32；pad 起始坐标按无符号回绕，超大 shape 下偏移截断。
- **影响对象**：梯度（静默错误）
- **影响详情**：C=H=W=1024 fp32 时 loop2SrcStride=1024^3*4=2^32 截为 0，GM 平面偏移错并 MTE2 搬运越界；输出单维≥2^31 时 int64 索引被 int32 截断；pad 起点依赖无符号回绕。issue 为源码检视推导，未附实机错值。
- **改进措施**：检测 在 arch35 上构造超大 NDHWC shape（C=H=W=1024 fp32 使 loop2SrcStride=2^32）和输出单维≥2^31 用例，比较 MaxPool3DGrad 与 CPU 参考并检查 stride 是否截断；覆盖非零 pad。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20521（merged，2026-12-18；LoopMode stride 保持 64 位、SIMT 输出维 int64、起始坐标改为有符号安全计算）；发布版本未核实
- **来源**：https://gitcode.com/cann/ops-nn/issues/12943；https://gitcode.com/cann/ops-nn/merge_requests/20521

### TRN-1008 `cann_multilabel_margin_loss_is_target_count` MultilabelMarginLoss 重复标签掩码写成计数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / MultilabelMarginLoss
- **原因行为**：A2 legacy TBE 路径写出的 isTarget 是标签出现次数而非 0/1 掩码；非 regbase 包装未做归一化，master 未修。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：910B2/CANN 9.2.0/9.3.0.P253：target={0,0,-1} 时 out=3.0 正确但 isTarget=[2,0,0]，{0,0,0} 为 [3,0,0]（应 [1,0,0]）；按 0/1 掩码消费会得 2/3 倍权重，torch 反向拒收 >1 值。
- **改进措施**：检测 在 910B2 上跑 aclnnMultilabelMarginLoss target={0,0,-1} 与 {0,0,0}，检查 isTarget 是否为 0/1 掩码；对照 torch.ops.aten.multilabel_margin_loss_forward 的 is_target 与 backward 取值 [0,1] 契约。；修复 待定（#12988 open，2026-12-16；A2 legacy TBE 需把 isTarget 归一化为 0/1 或包装层归一化，未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12988

### TRN-1009 `cann_ring_attention_update_softmax_sum_overflow` RingAttentionUpdate softmaxSum 溢出输出归零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / RingAttentionUpdate 归一化
- **原因行为**：两侧 softmaxSum 直接相加，同为 3e38 时和溢成 +Inf、权重变 0，out_attn 归零；零和/全掩码未处理成 NaN，Host CheckDtypeValid 逻辑或绕过混合 dtype。
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：910B4/CANN 9.3.0：两侧 sum=2 时输出 3；改 sum=3.0e38 后 SBH/TND 的 out_sum=Inf、out_attn=0（应 3，100% 偏差）；两侧 sum=0/全掩码输出 4096/4096 NaN；仅 curSum FP16 时二段才报 561000。
- **改进措施**：检测 在 910B4 上跑 aclnnRingAttentionUpdate 对照：两侧 sum=2 与 3e38+3e38（SBH/TND）、sum=0/负 inf max、混合 curSum FP16，检查 out_sum/out_attn/NaN 数与两段返回码。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20784（open，master，#10444 跟踪 #9965；归一化前按 1/8 等比例缩放权重、双侧零和/全掩码权重置 0）；9.3.0 回移 !20785 open；未见合入/发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9965；https://gitcode.com/cann/ops-transformer/issues/10444；https://gitcode.com/cann/ops-transformer/merge_requests/20784；https://gitcode.com/cann/ops-transformer/merge_requests/20785
- **关联**：cross:INF-2902

### TRN-1010 `cann_alltoallv_gmm_33_experts_missing_tail` AlltoAllvGroupedMatMul 33 专家漏写尾行

`故障` · `active` · `pretrain；rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / AlltoAllvGroupedMatMul
- **原因行为**：A5 非量化前向通用计算路径临时数组按常量 32 分配，却按实际专家数访问；每卡 33 个专家时访问下标 32 越界。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950DT/CANN 9.3.0.P257、2/4 卡、e=33、permuteOutFlag=true：返回码全 0，gmmY 每卡最后 4 行未写入共 1024 元素，permuteOut 正确；关 permuteOutFlag 正确；312 条重排专项两个 master 各 68 条精度错。
- **改进措施**：检测 在 950DT 上两卡设 epWorldSize=2、每卡 33 专家、permuteOutFlag=true 调 V2/V1，gmmY 预填 0x7fc0 后查末 4 行是否写入；同一输入关 permuteOutFlag 作对照。；修复 待定（#9969 open，2026-12-16；建议 A5 非量化前向通用计算路径临时数组容量与 host 允许专家上限一致，保留其他/量化路径约束，未见 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9969
- **关联**：cross:INF-2903

### TRN-1011 `cann_gmm_noncontig_view_padding_affects_result` GMM 非连续视图填充值影响输出结果

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：算子/内核 / cann / GroupedMatmul 视图重建
- **原因行为**：Ascend 950 上，GMM 系列 ACLNN 接口重建转置视图或解包 INT32 权重时可能丢失原始 stride/offset；Host groupList 读值、转置一致性与存储范围校验存在缺陷。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/CANN 9.3.0：仅改视图外填充，GroupedMatmulV5 第二专家应 4 实测 0.5/1；FinalizeRoutingV3 应 128 得 96/192；Split-K 应 32 有 1024/2048 元素变 64/128；S8S4 应 4 得 6/8；两段返回 0。
- **改进措施**：检测 用 aclCreateTensor 构造相同逻辑值、不同 stride/offset/storage 及外围填充字节（E8M0 127/126/128、INT32 0x2222/0x3333）的 GroupedMatmul V4/V5、FinalizeRoutingV3、SwiGLU Quant 视图，与紧密对照逐元素比对；另测 groupList 合法/非法视图返回码。；修复 待定（#9983 open，2026-12-16；建议统一视图步长/偏移校验并拒绝不支持的布局，未见 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9983；https://gitcode.com/cann/ops-transformer/issues/10182
- **关联**：cross:INF-2901

### TRN-1019 `opsnn_arch35_foreachlog_subnormal_inf` ForeachLog arch35 正次正规数输出 -inf

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / arch35 ForeachLog Reg::Ln
- **原因行为**：arch35 foreach_log_regbase 的 LogOperation::Apply 直接调用 Reg::Ln，全链路未对 0<x<2^-126 的正次正规数做位级预归一化。
- **影响对象**：数值结果（数值异常）
- **影响详情**：950PR_957b/CANN9.3：FP32/BF16 正次正规 12,557/12,557 元素全部 -inf（数学值 -103.28~-87.34）；正规正数 98,293/98,293 正常 0-1ULP；单核/多核、inplace 同。
- **改进措施**：检测 对 aclnnForeachLog/Inplace 输入 nextafter(0,1)、0x007fffff、0x00000001 等正次正规位型，断言输出为有限 ln(x) 而非 -inf；正规数 control 必须同时通过。；修复 待定（#13045/#13046 open，2026-12-17；报告建议在 arch35 Ln 前做整数位级重整归一化；未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13045；https://gitcode.com/cann/ops-nn/issues/13046
- **关联**：var:TRN-0746；cross:INF-2921

### TRN-1020 `opsnn_aclnn_indexfill_multidim_index_dropped` aclnnIndexFill 多维 index 只处理首维长度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / aclnnIndexFill 多维索引
- **原因行为**：aclnnIndexFill 只按 index.shape[0] 个元素遍历/填充多维 index，其余维度展开的下标被静默丢弃，输出只有部分位置/行被写。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B2/CANN9.3.0.P253：self fp32[4,8]、dim=0、index int64[2,3]{0,1,2,3,0,1}、value=9，期望 4/4 行填 9，实际只填 2/4 行（16/32 元素错）；两段 rc=0、sync=0。
- **改进措施**：检测 给 aclnnIndexFill 传多维 index（如 [2,3]）与同样下标展平的一维 index 对拍，检查填充位置数；断言 index.numel() 个下标全生效。；修复 待定（#13099 open，2026-12-17，单接口自动化 P1 发现；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13099；https://gitcode.com/cann/ops-nn/issues/13222
- **关联**：cross:INF-2935

### TRN-1027 `opsnn_arch35_welford_tail_overcount` Ascend 950 Welford 尾块多计 32 元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / Welford 尾块归约
- **原因行为**：Welford 归约尾块边界处理错误：折叠右侧有效长度向上对齐恰好等于尾块长度时，原分支把额外 32 个元素计入归约。
- **影响对象**：数值结果（静默错误）
- **影响详情**：NPU Ascend950 特定维度归一化输出大面积错：BatchNorm/V3 [1,64,1,38592] fp16 该维 y 相对 RMS 0.887、rstd 0.916（邻近 38591 仅 2e-4）；排查查尾块边界形状；GroupNormV2/AddLayerNorm 共 11 触发点
- **改进措施**：检测 在 950PR 上对 BatchNorm/V3、GroupNormV2、AddLayerNorm/InplaceAddLayerNorm 扫描尾块边界形状（如 W=38592±1、[8,17728] fp32），与 golden 对拍 mean/rstd/y。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20738（merged，2026-12-17；发布版本未核实），新增 33 条 ST 用例；#13065 跟踪 GroupNorm/GroupNormSilu 同族
- **来源**：https://gitcode.com/cann/ops-nn/issues/13141；https://gitcode.com/cann/ops-nn/merge_requests/20738
- **关联**：cross:INF-2927

### TRN-1028 `opsnn_threshold_int32_fp32_compare_2_24` aclnnThreshold INT32 超 2^24 经 fp32 比较错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / Threshold INT32 比较
- **原因行为**：Threshold 前向 A2 legacy threshold_v2.py 与 ThresholdBackward op_api 都把 int32 输入/阈值转 float32 比较；|x|>2^24 时低位舍入使比较错并改写透传值。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：910B3/CANN9.3.0：Threshold x=16777217,th=16777216,v=-3 输出 -3（应 16777217）；ThresholdBackward self=16777217,th=16777216 输出 0（应 grad=3）；两段均返回 0、无告警。
- **改进措施**：检测 对 int32 Threshold/ThresholdBackward 取 |x|≥2^24 的相邻整数（16777216/16777217、33554431/33554432）与精确整数 golden 对拍；检查是否按整数比较。；修复 待定（#13035/#13059 open，2026-12-17；#13059 指出 A2 legacy threshold_v2.py 与 950 arch35 原生 int32 行为不一致；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13035；https://gitcode.com/cann/ops-nn/issues/13059；https://gitcode.com/cann/ops-nn/issues/13253
- **关联**：cross:INF-2923

### TRN-1029 `opstransformer_moe_finalize_routing_v2_cuth_k4` MoeFinalizeRoutingV2 CutH 漏算/清零专家 k=1

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / MoeFinalizeRoutingV2
- **原因行为**：CutH K=4：BF16 dropPadMode=2省略x1漏算k=1；FP32/FP16 dropPadMode=1/3且expandedRowIdx含-1时，x1/x2均空清零合法k=1，x1非空跳过scales仍累加原始k=1。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4/CANN9.3：K=4 dropPadMode=2 省略 x1 时 10240/10240 元素输出 8.0（应 10.0，漏 k=1）；dropPadMode=3 row_idx 含 -1 时输出 2.0/6.0（应 3.0，k=1 被清零或漏乘 scales）。
- **改进措施**：检测 对 MoeFinalizeRoutingV2 CutH（H=10240）、K=4、dropPadMode=0/2/3 分别传 x1Optional=nullptr/全零与非空，row_idx 含 -1，与用 expandedX/scales 手算的 k 求和参考对拍；检查省略可选输入与显式零是否一致。；修复 待定（#10007/#10013 open，2026-12-17；源码定位到 fp_cuth_k4.h L450-472，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10007；https://gitcode.com/cann/ops-transformer/issues/10013
- **关联**：cross:INF-2928

### TRN-1033 `opstransformer_sparse_flash_attention_unsorted_forward` SparseFlashAttention 非升序索引丢 KV 块

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / SparseFlashAttn MergeKv
- **原因行为**：MergeKv 按逻辑步长 s2GmOffsetArray+=2*sbs 与上限 s2GmLimit 遍历 sparseIndices；尾块排前造成空洞或 sparseMode=3 未来块在前时，后置有效块被直接丢弃。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4/CANN9.3：sbs=2 S2=5 非升序[0,2,1]输出2.75（升序22.2031，-87.6%）；sbs=4 S2=9 [0,2,1]输出17.5（升序45.0，-61.1%）；sparseMode=3因果逆序[3,2,1,0]得0（-100%）；接口返回0无告警。
- **改进措施**：检测 910B4/CANN9.3 上对文档合规 K=1024 场景构造相同有效块集合的升序与非升序 sparseIndices（尾块放前、逆序），断言 attention 输出置换不变；对拍稀疏块覆盖率。；修复 待定（#10008 open，2026-12-17；源码定位 kernel_mla.h GetSparseActualSeqLen 与 service_vector_mla.h MergeKv，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10008
- **关联**：var:TRN-0992；cross:INF-2929

### TRN-1039 `opstransformer_moe_token_permute_routing_map_strided_out` MoeTokenPermuteWithRoutingMap 非连续出参错位

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / MoeTokenPermute Routing
- **原因行为**：dropAndPad=true 且 sortedIndicesOut 为非连续视图时，L2 把未连续出参直接传给 GatherV2，按物理前 N 项而非逻辑视图索引取行。
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：910B4/CANN9.3：sortedIndicesOut strides=[2] 时逻辑视图 [1,3,0,2] 正确，但 permuteTokensOut 行首 [2,1,4,1]（应 [2,4,1,3]），3/4 行错、max_abs_err 3.0；rc=0。
- **改进措施**：检测 对 aclnnMoeTokenPermuteWithRoutingMap 传非连续 sortedIndicesOut 视图（viewShape=[4], strides=[2]），比对 permuteTokensOut 与按逻辑 sortedIndices 的行置换参考；连续出参对照应正确。；修复 待定（#10075 open，2026-12-17；源码定位 L2 GatherV2 直传未连续出参，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10075
- **关联**：cross:INF-2934

### TRN-1040 `opplugin_log_sigmoid_forward_empty_buffer_backward_diff` log_sigmoid_forward buffer为[0]且反向差0.18

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / torch_npu / op-plugin log_sigmoid
- **原因行为**：aten::log_sigmoid_forward 第二输出 buffer 形状为 [0]（应同形 exp(-|x|)）；log_sigmoid_backward 走 aclnn 忽略 buffer，按错误公式算梯度。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：Ascend950/CANN9.2.0，shape(2,3) fp32：forward 主输出与 CPU 差 6e-8 但 buffer=[0]；backward/.grad_input 与 CPU 最大绝对差 0.18，CPU 按 buffer 公式逐元素差 0。
- **改进措施**：检测 调用 torch.ops.aten.log_sigmoid_forward 检查第二输出 shape 与 exp(-|x|)；对 log_sigmoid_backward 与 CPU 对拍，特别取 x<0 与 x>0 混合输入。；修复 修复 PR https://gitcode.com/Ascend/op-plugin/pull/6630（open，2026-12-17）：匹配 log_sigmoid buffer 与 backward 到 CPU 契约；未合入/未发布
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/912；https://gitcode.com/Ascend/op-plugin/pull/6630

### TRN-1041 `opplugin_scatter_replace_keeps_first_duplicate` NPU scatter replace 重复下标保留首次写入

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / torch_npu / op-plugin scatter replace
- **原因行为**：Ascend950 的 aten::scatter replace 在多个下标落到同一位置时保留第一次写入，PyTorch 契约保留最后一次；value_selecting_reduction_backward 走此路径。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：grad(2,3)、dim=0、indices 全 0、keepdim=True：CPU 首行取最后行 [0.42,0.46,0.50]，NPU 取首行 [0.30,0.34,0.38]；沿 scatter 维 flip index/src 后 dim0/1/2 及无重复下标均与 CPU 一致。
- **改进措施**：检测 对 torch.scatter replace 模式构造重复 indices（如 indices 全 0、dim=0）并比较 NPU 与 CPU 输出；同步检查 value_selecting_reduction_backward 的梯度。；修复 修复 PR https://gitcode.com/Ascend/op-plugin/pull/6631（open，2026-12-17）：replace 模式与 PyTorch 一样保留最后一次重复写；未合入/未发布
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/913；https://gitcode.com/Ascend/op-plugin/pull/6631

### TRN-1042 `opplugin_embedding_renorm_rescales_below_max_norm` NPU embedding_renorm_ 未超限也改写行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / torch_npu / op-plugin EmbeddingRenorm
- **原因行为**：aclnnEmbeddingRenorm 对每个被选中的行无条件乘 max_norm/norm，未判断 norm>max_norm；本应保持原值的行被缩放。
- **影响对象**：模型权重（静默错误）
- **影响详情**：Ascend950/CANN9.2：两行范数<1、max_norm=1 时 CPU 保持原值，NPU 把权重改写成 [.09,.102,.114]/[.1428,.1564,.170]；仅 norm>max_norm 缩放时与 CPU 差 0。
- **改进措施**：检测 构造行 L2 范数小于 max_norm 的 embedding 权重，调用 embedding_renorm_ 后断言权重逐位不变；再测 >max_norm 行应缩放到 max_norm。；修复 修复 PR https://gitcode.com/Ascend/op-plugin/pull/6632（open，2026-12-17）：只在 norm>max_norm 时缩放；未合入/未发布
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/914；https://gitcode.com/Ascend/op-plugin/pull/6632

### TRN-1043 `opsmath_var_correction_var_mean_zero_var_inf` aclnnVarCorrection/VarMean 全等输入返 +Inf

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / reduce_var 除零分支
- **原因行为**：correction>1 且 shapeProd<=correction 时走提前填充分支填 +Inf，不读输入，无法区分常值零方差；N=1 且 correction>=1 早退返回 NaN。
- **影响对象**：数值结果（数值异常）
- **影响详情**：910B3/CANN9.3.0.P253：fp32[4] 全 1、correction=4 → varOut +Inf（torch.var/资料公式 NaN）；非等值 [1,2,3,4] correction=4 的 +Inf 合法；两段 rc=0，VarMean 同。
- **改进措施**：检测 对 aclnnVarCorrection 与 aclnnVarMean 构造全等输入且 correction>=N，断言输出为 NaN 而非 +Inf；同时测非等值输入保持 +Inf。；修复 待定（#6275/#6281 open，2026-12-17；#6275 追溯 #4179 遗留零平方差子场景，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/6275；https://gitcode.com/cann/ops-math/issues/6281
- **关联**：var:TRN-0533

### TRN-1044 `opstransformer_alltoallmatmul_noncontig_x2` AlltoAllMatmul 非连续 x2 按连续内存读错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / MC2 AlltoAllMatmul x2
- **原因行为**：AlltoAllMatmul/MatmulAlltoAll 非转置情况下接受非连续 x2 视图但不做 stride 换算，直接按连续行主序读 storage；x2 的转置/隔列视图与逻辑值不符。
- **影响对象**：数值结果（静默错误）
- **影响详情**：修复 PR !20060 确认 AlltoAllMatmul/MatmulAlltoAll 非转置路径对非连续 x2 静默按连续内存计算，输出与逻辑矩阵乘参考显著偏离，两段接口仍返回 0、无校验错误；同族 MC2 算子已有 4 条来源（#8841/#8737/#8857/#8896）。
- **改进措施**：检测 给 AlltoAllMatmul/MatmulAlltoAll 传入转置或隔列切片的非连续 x2 视图，与按逻辑值计算（或先 .contiguous()）的参考对拍；不支持的输入期望首段返回 161002。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20060（merged，2026-12-18）：修复非转置情况下非连续 x2 的静默错值，关联 issue #8841；发布版本未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8841；https://gitcode.com/cann/ops-transformer/merge_requests/20060
- **关联**：cross:INF-2603

### TRN-1045 `opsnn_rmsnormgrad_arch35_full_load_tail_ub_nan` RmsNormGrad arch35 FullLoad 尾块残 NaN 污染整行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：算子/内核 / cann / RmsNormGrad FullLoad
- **原因行为**：CopyInGamma 补到 AlignUp(D,8)，Pass1 读到 AlignUp(D,64)，MultiReduceSum 自 AlignUp(D,16) 清零；D%16∈1..8 漏 8 float，NaN 经 0*NaN 入和。
- **影响对象**：梯度（数值异常）
- **影响详情**：950 arch35 混精（dy/x fp16/bf16、gamma fp32，cols<=6144）且 D%16∈[1..8]、UB 尾部残留 NaN/Inf 时，该 AI Core 负责的所有行 dx 偶发整行变 NaN；无报错，loss 随后变 NaN。
- **改进措施**：检测 在 950 arch35 上先跑会往 UB 留 NaN 的算子，再对混精 RmsNormGrad（fp16/bf16 dy/x + fp32 gamma，D%16∈1..8，cols<=6144）检查 dx 是否整行 NaN；或直接审 MultiReduceSum 清零范围是否覆盖 AlignUp(D,8)。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20623（merged，2026-12-18）与 9.3.0 回移 https://gitcode.com/cann/ops-nn/merge_requests/21209（merged，2026-12-21）：IsSameType<T_GAMMA,float> 时把清零起点改为 AlignUp(cols_,FLOAT_NUM_BLOCK)；发布版本未核实
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/20623；https://gitcode.com/cann/ops-nn/issues/13792

### TRN-1053 `ops_transformer_fusion_attention_sink_ignored` npu_fusion_attention 训练接口静默忽略 sink

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / cann / npu_fusion_attention sink
- **原因行为**：CANN 9.3.0-beta.2/950PR 训练接口接收合法 sink 却不参与 softmax 分母；sink=None/zeros/ones/arange 输出逐元素相同，bf16/fp16 sink 也不校验
- **影响对象**：数值结果（静默错误）
- **影响详情**：注意力训练附加可学习 sink 参数不生效、结果不变：BNSD/BSND/TND 三布局 max_abs_out_diff=0；sink=ones 与 FP32 参考 cosine 0.999987，[1,2,3,4] 降至 0.989489
- **改进措施**：检测 对比 sink=None/zeros/ones/arange 四种输入的 npu_fusion_attention 输出是否逐元素相同；按 softmax(concat([scores,sink],-1))[..., :-1]@V 参考对账；修复 待定（#10093 open，2026-12-18；训练接口未接入 sink 且缺 dtype 校验，报告者建议支持 sink 并拒绝非 float32；未见 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10093
- **关联**：cross:INF-2961

### TRN-1055 `opsnn_chunkloss_large_h_silent_wrong` aclnnChunkLoss H>65535 静默错 loss 与 dH

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / cann / ChunkLoss arch22 LoadL1AB
- **原因行为**：arch22 Host Tiling 接受 H>65535；候选根因：LoadL1AB 的 32 位行步长可能直接赋给 16 位 Nd2NzParams::srcDValue，致 65792/65800 回绕，需确认。
- **影响对象**：数值结果；训练信号；梯度（静默错误）
- **影响详情**：910B4 FP16 H=65792/65800：rc=0 但 maxOut[1]=0（应 12.796875）、loss 1.38629436（约 2 倍）、dH[1,:256] -0.0249939（应 -1.19e-7）；BF16/M=4 同现
- **改进措施**：检测 用 H∈{65280,65288,65792,65800} 同余配对直调 aclnnChunkLoss，比对 loss/maxOut/sumOut/dH 与 FP64 参考；覆盖 FP16/BF16、H mod 256=0/8；修复 待定（#13248 open，2026-12-18；候选根因 uint16 srcDValue 需维护方确认，建议若不支持 H>65535 就在第一段拒绝并补文档；PR !20969 为同算子 Arch22/35 正向精度优化（关联 #12510/#12511），未核实是否覆盖本问题）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13248

### TRN-1056 `opsnn_bmmv3_fp32_batchbias_no_splitk` BatchMatMulV3 fp32 batch bias 不切 K 误差放大

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / cann / BatchMatMulV3 asw_basic
- **原因行为**：asw_basic 的 isSplitK 判断排除 isBroadcast_/isBatchBias_，fp32 逐 batch bias 走单链累加，朝零截断偏差随 K 放大为 K²
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend950PR fp32 (25,2,8205)×(25,8205,10)+bias(25,1,10)：meanSigned 随 K=512→8205 由 -4.2e-5 增至 -1.04e-2（无 bias 基线 -1.3e-3 的 8 倍），TTK 0.001 容差 FAIL
- **改进措施**：检测 fp32 + 逐 batch bias 的 BatchMatMulV3/Baddbmm 在 K=512/1024/2048/8205 与 fp64 参考比 meanSigned；检查 asw_basic isSplitK 是否排除 isBatchBias_；修复 规避：PR #15162 commit ba439624 已让 aclnnBaddbmm 对 fp32+逐 batch bias 门控回退（未核实发布）；kernel 侧修复待定（#13241 open，2026-12-18，建议广播/逐 batch bias fp32 保留切 K 或更高精度累加）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13241

### TRN-1057 `opsnn_conv2d_bbmode_innerbatch_m_split` conv2d BB 模式 M 跨核切分时 innerBatch 错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / cann / Conv2d Arch35 BBmode
- **原因行为**：EnableInnerBatch 在选 mDim 前执行；mDim=2 跨核 M 切分与 innerBatch 同时生效，A1 交错进 M 未映射每 batch 的 M 块
- **影响对象**：数值结果（静默错误）
- **影响详情**：大模型卷积特定形状精度失败但不报错：Ascend960DT/CANN 9.3.0 InceptionV1 fp16 80,480,14,14 走 BB 模式 mDim=2/innerBatch=1，TTK 精度 FAIL 0.587%；需按 mDim>1+innerBatch 组合排查
- **改进措施**：检测 覆盖 mDim>1 与 EnableInnerBatch 同时成立的 conv2d shape 跑 TTK 精度对照；打印 mDim/mCut/innerBatch 并断言跨核 M 切分时 innerBatch 关闭；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/20795（open，2026-12-18）：fix(conv) BB 模式下 M 跨核切分时关闭 innerBatch（未合入/未发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13260

### TRN-1058 `opsnn_inplace_indexcopy_offset_write_garbage` InplaceIndexCopy 非零 offset 写坏未覆盖元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / cann / aclnnInplaceIndexCopy
- **原因行为**：aclnnInplaceIndexCopy 对 uint8 非零 storage_offset 视图执行 dim=0 原地拷贝时，接口与流同步返回 0，但未覆盖位置被写成不稳定垃圾。
- **影响对象**：数值结果（静默错误）
- **影响详情**：A2 910B2 uint8[8] storage_offset=4、dim=0、index{0,3,6}：5/8 个未覆盖位置为垃圾值；仅 offset 改 0 的对照 0 mismatch；CANN 9.3.0.P253 稳定复现
- **改进措施**：检测 对非零 storage_offset 的 uint8 一维视图做 dim=0 index_copy_，逐字节比对未覆盖位置与哨兵并检查 storage 尾部；同时跑 offset=0 对照；修复 待定（#13217 open，2026-12-18，单接口自动化 P1；未见 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13217
- **关联**：cross:INF-2948

### TRN-1059 `op_plugin_mul_scalar_internal_overlap` mul_.Scalar 内部重叠未校验静默写两次

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：算子/内核 / torch_npu / op_api mul_.Scalar 重叠检查
- **原因行为**：op_api::mul_(Tensor,Scalar) 直接调 aclnnInplaceMuls，未走 assert_no_internal_overlap；stride-0 expand 写目标被接受并按共享地址重复相乘
- **影响对象**：数值结果（静默错误）
- **影响详情**：A2/torch_npu 2.14/CANN 9.2.1：_foreach_mul_.Scalar([base, base.expand(2,7,19)],2.0) 不报错，base[0,0] 变 4.0（CPU/CUDA 抛内部重叠错误）；ScalarList 与直接 expand.mul_ 同现
- **改进措施**：检测 对 stride-0 expanded 视图做 mul_(2.0) 或 _foreach_mul_.ScalarList，断言抛 RuntimeError 且不写入；与 CPU 行为逐项对照；修复 修复 PR https://gitcode.com/Ascend/op-plugin/merge_requests/6636（merged，2026-12-18，关联 #920）：opapi 增加 at::assert_no_internal_overlap(self)，foreach 保留逐项执行与报错时机；同族 addcmul/addcdiv/lerp 重叠校验见 PR !6644（open）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/920；https://gitcode.com/Ascend/op-plugin/merge_requests/6636
- **关联**：cross:INF-2942

### TRN-1062 `megatron_dsa_online_softmax_masked_tile_nan` Megatron DSA 在线 softmax 全掩码首块 NaN

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：算子/内核 / megatron-lm / DSA 在线 softmax kernel
- **原因行为**：在线 softmax 以 running_max=-inf 起步且不守卫全掩码块：首块 topk_indices 全为未来 token 时 exp(-inf-(-inf)) 变 NaN 并永久污染 running_sum。
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：当 topk_indices 的前 BLOCK_K 块全被因果掩码（选中 token 全在未来）而后续块有有效键时，该 query 的 attention 输出整行为 NaN 且不抛异常；后续块再有效也无法恢复。
- **改进措施**：检测 待定；修复 待定（issue open，2026-12-19；建议 running_max==-inf 时 old_scale=0 并对 block_probs 按 valid 置零；未见修复 PR）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10880

### TRN-1063 `megatron_batch_invariant_triton_matmul_tf32` Megatron batch-invariant FP32 走 TF32

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：算子/内核 / megatron-lm / matmul_persistent kernel
- **原因行为**：Triton matmul_persistent 调 tl.dot 未传 input_precision；Ampere+ 的 FP32 输入默认按 TF32 计算，不读 allow_tf32=False。
- **影响对象**：数值结果（静默错误）
- **影响详情**：可复现模式 triton 后端，关闭低精度矩阵乘 allow_tf32=False 仍静默按 TF32 降精度：与 FP64 最大误差 torch.mm 1.144409e-05、triton 4.056549e-02；te_native 正常
- **改进措施**：检测 待定；修复 待定（issue open，2026-12-19；建议 FP32 输入显式指定 input_precision 或遵循 allow_tf32；未见修复 PR）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10887

### TRN-1067 `opsnn_threshold_backward_fp16_threshold_narrow` aclnnThresholdBackward FP16 阈值窄化丢梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：算子/内核 / cann / ThresholdGradV2D arch22
- **原因行为**：arch22 ThresholdGradV2D 的 FP16 分支把 float threshold 直接窄化为 half 比较；向上舍入时 half(threshold)>threshold，self 等于半精阈值的梯度被判 0。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：910B4 FP16 且 threshold 向上舍入到 half 时，self==half(threshold) 且 gradOutput!=0 的元素梯度整值丢零（max_rel=1.0）；1000 例 78 FAIL（34 例窄化必现+4 例近零耦合），bf16 正常。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21042（open，2026-12-19，改为在 float 中比较 FP16 threshold；未合入/未发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13288；https://gitcode.com/cann/ops-nn/merge_requests/21042

### TRN-1068 `opsmath_cdist_backward_subnormal_nan_grad_decay` aclnnCdistBackward 次正规 NaN 与梯度衰减

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：算子/内核 / cann / CdistGrad arch22 次正规路径
- **原因行为**：arch22 CdistGrad 的 DivHighPrec 对次正规 |diff|/cdist 无预缩放，商溢出为 NaN；p=2 路径无条件在 cdist 加 1e-38，次正规距离下梯度被放大分母衰减 87%–99.99%。
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：910B4 FP32：p∈{0.5,1.5} 且 cdist 在 2^-130 等次正规区时梯度变 NaN（CPU 有限）；p=2.0、cdist 2^-129~2^-140 时梯度衰减 87.19%–99.99%；1000 例 55 FAIL（15 例内核独有）。
- **改进措施**：检测 待定；修复 待定（issue open，2026-12-19；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/6363

### TRN-1069 `opstransform_recurrent_kda_arch22_pipe_barrier` RecurrentKda arch22 缺屏障读陈旧尾元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：算子/内核 / cann / RecurrentKda arch22
- **原因行为**：arch22 RecurrentKda 在 auto-sync=off 下 ReduceSumDispatch 后漏 PipeBarrier<PIPE_V>；flags=00 跳过状态写回后 Cast 紧跟归约，读陈旧值且非确定。
- **影响对象**：数值结果；隐状态（不可复现）
- **影响详情**：910B4 仅 outputFinalState/inplaceFinalState 均关时，attnOut 每个 V 分块最后 2 个元素读到上一步/上一段陈旧值并非确定；flags=00 12/12 FAIL，max_abs 最大约0.19，其余 PASS，同输入 100 次 5 个哈希。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20194（open，2026-12-19，补 PipeBarrier<PIPE_V>()；未合入/未发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10114；https://gitcode.com/cann/ops-transformer/merge_requests/20194
- **关联**：cross:INF-2987

### TRN-1074 `opsnn_foreach_nonfinite_unscale_autosync_off_hazards` ForeachNonFiniteCheckAndUnscale 漏同步

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / NonFiniteCheck foreach 核
- **原因行为**：CMake 显式 AUTO_SYNC false：FP32/FP16/BF16 缺 S→V 同步，FP16/BF16 缺 PIPE_V 屏障，foundInfGM 标量写后缺 DataCacheCleanAndInvalid。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：Ascend 910B3 / CANN 9.1.0，racecheck 在 FP16 复现 S→V WAR 与 V→V RAW；foundInfGM 标量写未刷回时 host 可能读不到 Inf 标志；运行不报错，issue 未给端到端错值实测。
- **改进措施**：检测 按 issue 构造 2 核、每核 4 tile 的最小驱动，用 --cce-auto-sync=off --cce-enable-sanitizer 编译并跑 mssanitizer racecheck；三处补齐后 racecheck No error detected 且 synccheck 无新增告警。；修复 待定（issue 给出三处修复建议：两处 HardEvent::S_V、ORIG_DTYPE_SCALED_GRADS!=DT_FLOAT 路径补 PIPE_V 屏障、两处 foundInfGM 写后 DataCacheCleanAndInvalid；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13338

### TRN-1075 `opsnn_deep_norm_grad_autosync_off_missing_barriers` DeepNormGrad 手动同步缺 6 类屏障

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / DeepNormGrad kernel
- **原因行为**：CMake 显式 AUTO_SYNC false；CutD/MergeN/InitGmData 缺 PIPE_V 及 V→S、S→V、S→MTE2、MTE3→V 同步，CANN 9.3.0 预编译核同样缺。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：910B 实机按 CutD/MergeN/LargeNSmallD×FP16/BF16/FP32 共 9 组跑 racecheck，未修改基线 81 条 ERROR，单点消融归因到 6 类缺失同步；issue 未给端到端错值数值。
- **改进措施**：检测 按 issue 的切分参数（FP16/BF16 cutDPerTime=4432/cutDLastTime=3760，FP32 6104/2088）用 --cce-auto-sync=off --cce-enable-sanitizer 编译，跑 mssanitizer racecheck 并用 llvm-symbolizer 归因 PC。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21414（merged，2026-12-25，补 DeepNormGrad 缺的 UB 同步）；同批 DeepNorm forward 修复 !21413 merged；#13336 closed 2026-12-25；发布未核实
- **来源**：https://gitcode.com/cann/ops-nn/issues/13336；https://gitcode.com/cann/ops-nn/merge_requests/21414

### TRN-1076 `opsnn_l2_loss_workspace_clobbers_syncall` l2_loss 原始 workspace 覆盖 SyncAll 系统区

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / l2_loss kernel
- **原因行为**：把原始 workspace 而非 GetUserWorkspace 传入核，多核归约写 offset 0 覆盖 SyncAll 的 16MiB 系统区；FP32 reduceWork 仅 64B 且缺多类屏障。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：FP32 下 reduceWork 仅 64 字节而 ReduceSum 最多写 1536 字节，越界 UB；多核归约的 Core 0 还在 DataCacheCleanAndInvalid 早于 SyncAll 时用标量读 workGm 可能拿到陈旧值；issue 为源码审计，无上板实测。
- **改进措施**：检测 多核主管道检查 workspace 传入是否经 GetUserWorkspace，并对 16MiB 系统区 offset 0 设哨兵确认未被写入；racecheck/memcheck 覆盖 reduceWork 越界与 SyncAll 前后同步。；修复 待定（issue 给出 GetUserWorkspace、独立 reduceWorkBuf、补齐 PIPE_V/V_S/S_V/V_MTE3/PIPE_ALL 屏障、Core 0 改 MTE2 读 workGm 及 tiling 校验；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13357

### TRN-1077 `opsnn_mse_loss_grad_copyout_32x_gm_oob` mse_loss_grad CopyOut 按字节当块数越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / mse_loss_grad CopyOut
- **原因行为**：CopyOut 的 DataCopyParams.blockLen 填字节数却按 32B 块计数，放大 32 倍越界写 GM；CopyIn 同被 uint16 截断，TQue 深度 1 与 InitBuffer 2 不匹配。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：源码级：NPU 训练反向梯度 CopyOut 越界写可悄悄写坏相邻参数/相邻张量，或被 uint16 截断只写回部分梯度；排查看 GM 越界与 tileNum==0 CopyIn(-1) 下溢；typeLength==0 tiling 静默成功、负 shape 强转 UINT64_MAX
- **改进措施**：检测 用 memcheck 跑正常 tile 与多 tile 用例观察越界写；校验 CopyOut 使用 DataCopyPad+DataCopyExtParams，并覆盖 tileNum==0、空/负 shape、FP16/BF16 大规模输入。；修复 待定（issue 给出 DataCopyPad/DataCopyExtParams、TQue 深度改 2、补 PIPE_V 屏障、修 OOB UB slice、tile 校验与 64 位偏移、host tiling 返回 graphStatus；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13355

### TRN-1078 `opsnn_kl_div_loss_grad_tque_depth_barriers` kl_div_loss_grad 队列深度错配与缺屏障

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / kl_div_loss_grad kernel
- **原因行为**：inQueGrad/inQueTarget/outQueY 模板深度 1 而 InitBuffer 按 2 初始化；Compute 与四类策略缺 PIPE_V 屏障，偏移用 uint32 截断。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：NPU 大张量低精度（FP16/BF16）反向梯度静默错：多 tile/双缓冲或元素数超 UINT32_MAX 时调用正常返回不报错，反向梯度可能因 RAW 竞争/偏移截断静默出错；排查查 TQue 深度与 PIPE_V 屏障；无上板实测
- **改进措施**：检测 将 TQue 深度与 InitBuffer 对齐后跑 4 个 reduction 策略的多 tile golden 对照，并覆盖大元素数 >UINT32_MAX 的偏移；mssanitizer racecheck 检查 PIPE_V 冒险。；修复 待定（issue 给出队列深度改 2、补 PipeBarrier<PIPE_V>()、globalBufferIndex 与 offset 改 uint64_t 并加 multi-tile golden UT；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13345

### TRN-1079 `opsnn_l2_loss_workspace_clobbers_syncall_kl_div_v2` kl_div_v2 原始 workspace 覆盖 SyncAll 系统区

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / kl_div_v2 kernel
- **原因行为**：传原始 workspace 而非 GetUserWorkspace，多核写 workGM 覆盖 SyncAll 系统区 offset 0；DataCopyParams 长度按 uint16 截断，8 步向量链缺 PIPE_V 屏障。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：源码指出多核归约 workGM 覆盖 16MiB 系统区、CopyIn/CopyOut 长度大于 65535 字节被截断、SyncAll 后 Core 0 用标量 D-cache 读 workGM 可能陈旧；issue 为源码审计，无上板实测。
- **改进措施**：检测 检查 kl_div_v2 是否经 GetUserWorkspace；用哨兵覆盖系统 workspace offset 0、构造 >65536 字节 CopyIn/CopyOut 与 ≥65536 元素输入跑对拍，并跑 racecheck。；修复 待定（issue 给出 GetUserWorkspace、DataCopyExtParams/DataCopyPadExtParams、64 位偏移、补齐 PipeBarrier 与 Fetch/ReleaseEventID、空张量/负 shape 校验；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/6389
- **关联**：var:TRN-1076

### TRN-1080 `opsmath_non_finite_check_autosync_off_hazards` NonFiniteCheck 手动同步缺屏障

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-21

- **原因对象**：算子/内核 / cann / NonFiniteCheck kernel
- **原因行为**：CMake 对 dav_3510/9201/9202 关 AUTO_SYNC：FP32/FP16/BF16 缺 S→V 同步，BF16 缺 PIPE_V 屏障；block0 初始化 foundFlagGM 后缺 MTE3 同步。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：910B3 上以 --cce-auto-sync=off 编译跑 racecheck，FP32/FP16/BF16 均复现 S→V WAR、BF16 V→V RAW 及 block0 初始化同步缺陷；无端到端错值实测。
- **改进措施**：检测 用同一最小驱动在 Ascend 910B3 跑 racecheck 复现三类告警；补齐 HardEvent::S_V、PipeBarrier<PIPE_V> 与 MTE3 等待后再跑并做 synccheck。；修复 待定（issue 给出 L211/L222 补 S_V、BF16 Cast→ReduceMax 补 PIPE_V、block0 Init 补 MTE3_V/MTE3_S 的修复方向；未见修复 PR/MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/6382
- **关联**：var:TRN-1074

### TRN-1087 `opsnn_ctclossbackward_missing_posterior_term` CtcLossBackward fp32 单元素梯度丢后验项

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：算子/内核 / cann / aclnnCtcLossBackward
- **原因行为**：aclnnCtcLossBackward(fp32, blank=0 正常目标) 在 t=0 可达 target 状态 (b=0,c=1) 丢失 posterior 修正项，输出退化为 exp(lp)*gradOut
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：Ascend 950PR/CANN 9.3.0.P253：fp32 T=2,N=2,C=6,blank=0,targetLengths=[1,2]；out[0,0,1]=0.246477708 vs fp64 -0.389587804，差 0.636（超容差 5000 倍）；其余 23 元素一致
- **改进措施**：检测 对 aclnnCtcLossBackward fp32 构造 blank=0 正常目标序列（T=2,N=2,C=6,targetLengths=[1,2]），与 torch.ops.aten._ctc_loss_backward fp64 参考逐元素比对，重点看 t=0 可达 target 状态。；修复 待定（#13458 open，2026-12-21；未给修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13458

### TRN-1089 `torch_npu_convtbc_backward_degenerate_grad` aclnnConvTbcBackward 退化形状梯度错/161002

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：算子/内核 / cann / aclnnConvTbcBackward
- **原因行为**：aclnnConvTbcBackward 在多组合法退化形状（w=0、ic=0、oc=0、t=0、k=0）下 grad_bias 错值或返回 161002；!6332 委托 ATen 路径正确但底层未修
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：Ascend950DT/CANN 9.2.0/torch_npu 2.15.0：k=0 形状 grad_bias 最大差 14.62；k=5 报 161002；ic=0 差 12.09；oc=0 报 161002；t=0 差 4.01
- **改进措施**：检测 对 aten.conv_tbc_backward 的退化形状（k=0、oc=0、ic=0、t=0、pad 变化）在 NPU 与 CPU 逐输出比对 grad_bias，或确认是否走 !6332 委托路径。；修复 规避：op-plugin !6332（https://gitcode.com/Ascend/op-plugin/pull/6332）委托上游 ATen 组合使接口正确（open，未说明合入）；aclnnConvTbcBackward 底层未修（#7073 open，2026-12-21）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/7073；https://gitcode.com/Ascend/op-plugin/pull/6332

### TRN-1094 `opsnn_group_norm_experimental_xfloatbuf_stomp` experimental group_norm 覆写 xFloatBuf 首元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：算子/内核 / cann / experimental group_norm
- **原因行为**：LoadScalarAsFloat 对 xFloatBuf.Get<float>() 再 Cast 标量到 xFloatBuf[0]，每个 FP16/BF16 tile 首元素被 gamma/beta 覆写；另有 hxw%8 非对齐与缺同步
- **影响对象**：数值结果；隐状态；训练轨迹（静默错误）
- **影响详情**：Ascend 910B3/B4/CANN 9.1.0：FP16/BF16 下首元素 y[0]=-0.551758 vs 正确 -1.52694；hxw%8!=0 非 32B 对齐切片、缺 V_MTE3 等同步；tiling 负 shape uint32 溢出
- **改进措施**：检测 在 910B3/B4 上用 FP16/BF16 输入跑 experimental/norm/group_norm，检查每个 tile 首元素是否被 gamma/beta 覆写（y[0] 对拍），并覆盖 hxw%8!=0 与缺同步路径。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/21307（merged，2026-12-22；发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13505

### TRN-1096 `opstransformer_engram_fused_weight_u16_loop_wrap` engram_fused_weight uint16 截断致 loop=0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：算子/内核 / cann / engram_fused_weight
- **原因行为**：kernel L124 先把 numLen+VL-1 强转 uint16 再除 VL；1MiB UB 下 blockSize=65520、VL=64，65583 回绕成 47，loop=0 静默跳过全部计算并写出未算 UB
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：Ascend 950/960DT 1MiB UB：tiling blockSize=(1048576-256)/16=65520，VL=64 时 65520+63 截断 47→loop=0，100% 跳过计算；空张量 InitBuffer(0) 崩溃
- **改进措施**：检测 在 950/960DT 1MiB UB 上跑 engram_fused_weight 大 block 用例，检查 uint16 截断后 loop 是否为 0、输出是否等于未计算 UB；同时覆盖空张量与负 shape。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/20320 （open，2026-12-21）：修 uint16 loop wrap、空 InitBuffer、tiling bounds/alignment；未合入/未发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10176

### TRN-1097 `opstransformer_arch22_autosync_off_missing_pipe_v` ops-transformer arch22 缺 PIPE_V 屏障

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：算子/内核 / cann / MhcPost/KvCompressEpilog
- **原因行为**：arch22 --cce-auto-sync=off：MhcPost Packed 输出、KvCompressEpilog Maxs/Mins 间、MhcPostBackward VMLA 循环缺 PipeBarrier<PIPE_V>
- **影响对象**：数值结果；梯度；训练轨迹（静默错误）
- **影响详情**：910B4/A2 量化训练模型不报错但前向输出/INT8 结果/梯度可能静默错值；racecheck：MhcPost RAW、KvCompressEpilog RAW/WAW/WAR、MhcPostBackward 每轮 28 条；补屏障归零
- **改进措施**：检测 用 --cce-auto-sync=off --cce-enable-sanitizer 编译三算子并跑 mssanitizer racecheck，覆盖 MhcPost usePermanentX_=1+N=4+D<2048、KvCompressEpilog quantMode=1+headDim>=608、MhcPostBackward FP16/BF16 [80,4,256/1024]。；修复 待定（三 issue #10157/#10158/#10159 open，2026-12-21；均给出补 PipeBarrier<PIPE_V>() 位置；未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10157；https://gitcode.com/cann/ops-transformer/issues/10158；https://gitcode.com/cann/ops-transformer/issues/10159；https://gitcode.com/cann/ops-transformer/issues/10214；https://gitcode.com/cann/ops-transformer/issues/10287；https://gitcode.com/cann/ops-transformer/issues/10288；https://gitcode.com/cann/ops-transformer/merge_requests/20455；https://gitcode.com/cann/ops-transformer/issues/10375；https://gitcode.com/cann/ops-transformer/issues/10376

### TRN-1102 `deepspeed_layernorm_backward2_fp16_intermediate` DeepSpeed LayerNorm 反向 FP16 中间溢出

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：算子/内核 / deepspeed / normalize_kernels FP16 反向
- **原因行为**：__half2 算 vals_hat*vals*h2sqrt(var_reg)，|vals_hat*vals|>65504 溢出 +inf；xu_grad 使 FP32 sum 降为 half，小 xu/大方差时下溢 0。
- **影响对象**：梯度；训练轨迹（数值异常）
- **影响详情**：FP16 反向：vals_hat=vals=300、var=0.01（精确乘积 9000）在 half 内溢出，sum 被污染为 +inf、整行 inp_grad 变 -inf/NaN；var=1e-4、xu=±0.01 时方差梯度项 -0.020007 被算成 0。
- **改进措施**：检测 用 FP16 跑 LayerNorm backward 对照 FP32 参考，覆盖大激活乘小方差与大方差小梯度两组：检查是否出现 inf/NaN 与方差梯度项被清零。；修复 待定（#9377 open，2026-12-22；建议中间乘除先升 float 再 cast；未见修复 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9377
- **关联**：var:TRN-0621

### TRN-1105 `ops_transformer_ring_attention_update_exp_underflow` RingAttentionUpdate 指数下溢丢历史权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / RingAttentionUpdate
- **原因行为**：两侧 softmaxSum 均为正 FP32 正规数、softmaxMax 差从 80 调到 90 时，指数项提前下溢为 0，历史分支权重从非零变 0，合并 softmaxSum 退化为 1。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950PR/CANN9.3.0 SBH S=16/B=N=1/D=64：历史out=1、当前0，两侧softmaxSum均为严格正FP32正规数（如2^126与1）；gap=80与参考一致，gap=90历史权重归零且合并softmaxSum退化为1；910B正常，接口返回成功、无报错。
- **改进措施**：检测 构造两侧 softmaxSum 为正正规数、softmaxMax 差 80/90 的 SBH 输入，在 950 与 910B 上分别跑 RingAttentionUpdate 并与 CPU 参考比合并输出/softmaxSum。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20783（open，master，#10443 跟踪 #10188；拆四段 exp2 防提前下溢）；9.3.0 回移 !20785 open；未见合入/发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10188；https://gitcode.com/cann/ops-transformer/issues/10443；https://gitcode.com/cann/ops-transformer/merge_requests/20783；https://gitcode.com/cann/ops-transformer/merge_requests/20785
- **关联**：cross:INF-3099

### TRN-1106 `ops_transformer_block_attn_res_square_overflow_zero` BlockAttnRes 平方溢出致 logitMax 归零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / BlockAttnRes arch35
- **原因行为**：Prepare 对 FP32 输入直接平方/点积，2^60 升 2^61 时平方和溢出，单块 logitMax 从 1 变 0；UpdateV2 开启输出 RMSNorm 时把有限常量行（2^61）归一化成 0。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/851fbac9：T=N=S=1,D=128，blockRes 全 2^60 得 logitMax=1，2^61 得 0；UpdateV2 关输出 RMSNorm 返回 2^61，开启后 128 通道全 0（2^60 对照得 1）；两段接口返回 0。
- **改进措施**：检测 用 FP32 常量 blockRes 2^60/2^61 分别测 BlockAttnResPrepare 的 logitMax 与 UpdateV2 开/关输出 RMSNorm 的输出，检查是否从 2^61 突然归 0。；修复 待定（#10189/#10190 open，2026-12-22；两 issue 均给出 probe 与源码位置，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10189；https://gitcode.com/cann/ops-transformer/issues/10190
- **关联**：cross:INF-3100

### TRN-1107 `ops_transformer_recurrent_gated_delta_overflow_order` RecurrentGatedDeltaRule 累加顺序致状态溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / RecurrentGatedDeltaRule
- **原因行为**：kernel 先算 S·k 整体归约再乘 β，或先算异号大数之差再乘 β：有限输入的中间量越过 FP32 上界变 ±Inf，状态更新与输出变 NaN/非有限。
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：910B/CANN 9.3.0：单token单头无门控、Dk=64/Dv=32；β=1/64、key全1：e=122时状态全-Inf、输出全NaN，e=121通过；β=0.5、value=-2^e、S=2^e：e=127时状态第0列-Inf、输出NaN，e=126通过。
- **改进措施**：检测 在 910B 上用 FP32 状态 2^121/2^126 与全 1 key 或异号 value 构造单 token 更新，对照 FP64 参考检查状态/输出是否出现 -Inf/NaN，并与先乘 β 的等价写法比对。；修复 待定（#10191/#10192 open，2026-12-22；两 issue 给出 probe 与 arch22 源码行号，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10191；https://gitcode.com/cann/ops-transformer/issues/10192
- **关联**：cross:INF-3097

### TRN-1109 `ops_transformer_fag_arch22_atomicmax_inherit` FAG arch22 BasicDet 继承 AtomicMax 清负 dQ

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / FlashAttentionScoreGrad
- **原因行为**：arch22 BasicDet 分支继承前序 AtomicMax 状态未清理，NSA 反向确定性场景下部分负 dQ 被置零，前向正常、反向梯度错。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：910B4/CANN 9.3.0.P252/P250、MindSpore nsa_compress_attention：前向通过，反向 dQ 与双标杆比较失败，受同一物理设备前序操作影响且可跨进程复现；tiling key 4398046537318。
- **改进措施**：检测 同卡跑前序算子后执行 TND FP16 NSA 反向（tiling key 4398046537318），检查 dQ 中负值是否被清零；对比清空上下文的独占进程结果。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/20427 （open，2026-12-22，9.3.0；未合入/未发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10230；https://gitcode.com/cann/ops-transformer/pull/20427

### TRN-1111 `opsnn_fused_cross_entropy_maxsum_subnormal_smallv` FusedCEWithMaxSum 小 V 次正规输出全 Inf/0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / FusedCEWithMaxSum arch35
- **原因行为**：小V快路（1≤V≤8，fp32/fp16/bf16）在次正规边界下输出槽1 softMaxOutOptional全量+Inf、全量0或全量NaN；另有机制M2涉及V=3/7/16/65。
- **影响对象**：数值结果；训练信号（数值异常）
- **影响详情**：950PR/CANN 9.3.0：fp32 BT=32,V=8，logitsMax=86、sumExp=5.75e-39 应 2.86186 得全 +Inf；sumExp=1e38 应 1.486 得全 0；V=9 对照 PASS；lossOut 233/233 PASS 仅槽1异常。
- **改进措施**：检测 对 FusedCrossEntropyLossWithMaxSum 构造 V=8 与 V=9 的次正规 sumExp 输入（logitsMax=±86 附近），比较 softMaxOutOptional 与 golden；覆盖 fp32/fp16/bf16 及小 V 1..8。；修复 待定（#13538 open，2026-12-22；已定位 M1 小 V 快路与 M2 两机制，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13538

### TRN-1112 `opsnn_fused_linear_online_maxsum_k0_v7168` FusedLinearOnlineMaxSum K=0/V>7168 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / FusedLinearOnlineMaxSum
- **原因行为**：K==0且batch行数使内部循环走mLoop0>=1时，MatmulInputEmptyProcess主循环误把mLoopNum当清零行数传给MatmulInputEmptyMmOut，每轮只清首行。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：950PR/CANN 9.3.0：K=0,B=15,V=16 fp16/int32 时 output[5] rows1..7 共112元素未写、残留 1.0（应清零）；非连续输出 213 有限超差+9 NaN；V>7168 槽1 异常；两段接口返回成功。
- **改进措施**：检测 对 aclnnFusedLinearOnlineMaxSum 跑 K=0 且 B 使 mLoop0>=1（B=15/17）的用例，检查 output[5] 是否全清零；另测 V>7168 的槽1输出与参考对比。；修复 待定（#13576 open，2026-12-22；根因 L395 误传 mLoopNum，issue 给出逐行 dump 对齐与机制2候选；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13576；https://gitcode.com/cann/ops-nn/merge_requests/21438
- **关联**：cross:INF-3106

### TRN-1113 `opsnn_hardshrink_backward_fp16_lambd_overflow` HardshrinkBackward FP16 阈值溢出丢梯度

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / HardShrinkGrad arch35
- **原因行为**：FP16 路径把 float 阈值 lambd 窄化为 half，lambd=70000 超出 65504 变为 +inf；self=±inf 被判定在阈值外，本应保留的梯度被清零。
- **影响对象**：梯度（静默错误）
- **影响详情**：950PR/CANN 9.3.0：FP16 输入、lambd=70000 时 8/64 个 self=±inf 位置的 gradInput 被清零（max_abs=5.0）；65504 及以下正常；两段接口返回 ACLNN_SUCCESS。
- **改进措施**：检测 对 aclnnHardshrinkBackward 用 FP16 输入含 ±inf、FLOAT lambd 取 65504/65519/65520/70000/1e5 扫频，对照文档真值检查 ±inf 位置梯度是否被误清零。；修复 待定（#13572 open，2026-12-22；定位 hard_shrink_grad.h 阈值窄化，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13572
- **关联**：var:TRN-1067

### TRN-1115 `opsnn_arch22_manual_sync_missing_barriers` ops-nn arch22 三算子手动同步缺屏障

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / DeepNorm/FlatQuant/ARNDQ
- **原因行为**：AUTO_SYNC=false：DeepNorm Adds→Mul 缺 PIPE_V、FlatQuant 缺 S_MTE3/S_V、AddRMSNormDQ cut_d 缺 S_V/S_MTE3，racecheck 2/5/33 条竞争。
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：NPU 手动同步编译（AUTO_SYNC=false）训练不报错但数值漂移：910B/CANN 9.2.1-9.3.0 DeepNorm racecheck[2,2,2]、FlatQuant 5条、AddRmsNormDQ 33 ERROR；补后归零，命中时前向激活/量化尺度/梯度静默错值。
- **改进措施**：检测 用 --soc=ascend910b --mssanitizer（AUTO_SYNC=false）编译三算子并跑 mssanitizer racecheck，覆盖 DeepNorm FP16/BF16/FP32、FlatQuant 向量核、AddRmsNormDynamicQuant cut_d；单点补屏障确认归零。；修复 DeepNorm 修复 !21413 merged；FlatQuant 修复 !21412 open；AddRmsNormDynamicQuant 修复 !21415 open（均未核实发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13589；https://gitcode.com/cann/ops-nn/issues/13590；https://gitcode.com/cann/ops-nn/issues/13606；https://gitcode.com/cann/ops-nn/issues/13607；https://gitcode.com/cann/ops-nn/issues/13608；https://gitcode.com/cann/ops-nn/issues/13609；https://gitcode.com/cann/ops-nn/issues/13610；https://gitcode.com/cann/ops-nn/issues/13611；https://gitcode.com/cann/ops-nn/issues/13681；https://gitcode.com/cann/ops-nn/merge_requests/21416；https://gitcode.com/cann/ops-nn/merge_requests/21417；https://gitcode.com/cann/ops-nn/merge_requests/21418；https://gitcode.com/cann/ops-nn/merge_requests/21419；https://gitcode.com/cann/ops-nn/merge_requests/21420
- **关联**：var:TRN-1075

### TRN-1116 `opsnn_rmsnorm_merge_n_broadcast_overlap` RmsNorm merge_n 广播重叠与缺屏障致错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / RmsNorm merge_n 910B
- **原因行为**：merge_n 模板 BroadcastGamma 以 src==dst 重叠广播，平台按同址拷贝产生系统性错值；倍增 Muls 链缺 PipeBarrier；perf 路径 src2RepStride=0 多 repeat 退化单标量。
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：NPU 归一化（RmsNorm）部分形状结果偏大甚至 NaN、无报错：910B merge_n tiling 2/4、numColAlign≤2000，fp16(512,256) sum 偏差 -19.8%、(4096,128) 非确定错含 NaN；PR !21326 merged。
- **改进措施**：检测 对 RmsNorm 910B merge_n（tiling key 2/4）用 fp16/bf16 (512,256)、(100,2000)、(4096,128) 与参考对比；覆盖 isPerformance=1 路径，检查行级偏差与重复运行非确定性。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/21326 （merged，2026-12-22；发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/pull/21326

### TRN-1117 `opsmath_exp_segsum_backward_missing_barrier` ExpSegsumBackward arch22 缺 PIPE_V 屏障

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / ExpSegsumBackward arch22
- **原因行为**：arch22 (--cce-auto-sync=off)：ComputeBatches FP16/BF16 Cast 后缺 PipeBarrier<PIPE_V>，下轮 Duplicate 覆写 currentRow 致 UB WAR。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：Atlas A2 Ascend 910B/arch22、CANN 9.3.0、auto_sync=false编译FP16：racecheck 3轮[1,1,1]跨迭代UB WAR；补PipeBarrier<PIPE_V>()归零；BF16同代码未上板；训练进程无报错，时序命中梯度可能静默错值。
- **改进措施**：检测 用 910B4 + CANN 9.3.0 以 auto_sync=false 编译 aclnnExpSegsumBackward，对 FP16 输入跑 mssanitizer racecheck，检查 L335 Cast 后的跨迭代 WAR；补屏障验证归零。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9862（merged，2026-12-23，修 #6503 Cast 后屏障及 #6523 arch22 MODE0；发布未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/6503
- **关联**：var:TRN-1097

### TRN-1123 `fla_causal_conv1d_bwd_silu_extreme_negative_nan` A5 因果卷积反向在极负输入下产生 NaN 梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / CausalConv1dBwd
- **原因行为**：arch35 的 SiLU/Swish 反向令 e=exp(-y)、d=1+e，再算 (d+y·e)/d²。极负有限 y 使中间量溢出，产生无效浮点运算。
- **影响对象**：梯度（数值异常）
- **影响详情**：arch35，activation=1 或 2，卷积预激活为极负有限值时，A5 单算子反向输入有限但 dx、dw、db 出现 NaN；正式轮 1000 例中 30 例失败。维护者分别用 FP16、BF16、FP32 复现并核对高精度 CPU 参考；A2 同组用例正常。未对完整训练作业作推断。
- **改进措施**：检测 构造极负有限预激活与有限上游梯度，逐槽检查 dx、dw、db 的有限性，并与 FP64 稳定导数对比。分别覆盖三种输入精度和常规值对照。；修复 待定。维护者已确认 A5 复现并跟进稳定性。报告提出用 exp(-abs(y)) 改写导数，尚无该改法的实机回归或发布证据。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1550；https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/gdn/gdn_preprocess/causal_conv1d_bwd/op_kernel/arch35/causal_conv1d_bwd_regbase.h#L80-L101

### TRN-1124 `fla_preprocess_bwd_merged_stale_scale` 反向预处理连续切换 scale 后沿用前次缩放

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / PreProcessBwdKernelMerged
- **原因行为**：同进程连续调用时缩放值未随参数切换。GetWorkspaceSize 接收 scale 和 chunkSize，但 DFX_IN 未列出两者，疑似复用旧执行参数。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：同进程同线程连续调用，形状、类型、门控模式及序列配置相同但 scale 不同，调用均成功，dhm 的 E_r 偏离当前参数对应结果；23 个失败用例全部集中在 60 个同键异 scale 样本，交换调用顺序仍复现。
- **改进措施**：检测 固定 BF16 和 chunk_size=64，以 1.0 和 128^(-0.5) 为两种 scale。正序、倒序各启动新进程，组内同线程连续调用。逐次将 dhm 与 CPU 参考分区对照。；修复 待定。维护者已在 A2 和 A5 复现，拟排查 ExecutorCache 的缓存键与参数传递。未核实修复提交。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1552；https://github.com/flashserve/flash-linear-attention-npu/blob/f589e5b4f8bbd2c5f2cc51d8b33128eceb22e4bf/fla/ops/ascendc/cp/pre_process_bwd_kernel_merged/op_host/op_api/aclnn_pre_process_bwd_kernel_merged.cpp#L153-L193

### TRN-1125 `fla_triton_causal_conv1d_dense_dy_batch_stride` Triton 因果卷积反向按单头宽度跨批读取梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / triton-ascend / causal_conv1d_bwd_kernel
- **原因行为**：定长分支把批次起点乘以单头宽度 K 寻址 dy，实际每步跨 H 个头、宽度为 D。第二个批次起会读到别的头或批次的上游梯度。
- **影响对象**：梯度（静默错误）
- **影响详情**：定长多批多头反向中，即使每个样本的输入彼此独立，后续样本也可能得到错误的输入梯度，梯度形状仍然正常。
- **改进措施**：检测 令 B=2、H=2，给四个批头组合赋不同的常量 dy。比较整批反向和逐样本反向的 dx，再测单头、变长对照。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/31 已合入 main，按完整通道宽度计算定长批偏移。先前 https://github.com/flashserve/flash-linear-attention-npu/pull/30 被其取代，正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/31；https://github.com/flashserve/flash-linear-attention-npu/pull/30；https://github.com/flashserve/flash-linear-attention-npu/blob/041a793970c30406a8a8f2aba63820f1f39c04f2/fla/ops/triton/triton_core/causal_conv1d.py#L480-L524

### TRN-1126 `fla_kda_bwd_shared_anchor_zero_times_inf` A5 KDA 强门控拆分指数使反向梯度变成 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / chunk_kda_bwd
- **原因行为**：融合反向用共享锚点拆分门控指数。强衰减下一个因子溢出为无穷，另一个下溢为零，两者相乘得到 NaN。
- **影响对象**：梯度（数值异常）
- **影响详情**：A5 上所有输入有限，算子正常返回，但 lower_bound=-5 时两组形状的 dq 都出现 NaN。弱门控对照的输出为有限的零。
- **改进措施**：检测 固定同源前向保存值和输入，分别以 -1、-5 为门控下界，比较每路梯度的有限性和解析零值，覆盖短序列和长序列。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/449 已合入 main，为强门控采用局部锚点并约束共享分支的指数范围。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/448；https://github.com/flashserve/flash-linear-attention-npu/pull/449

### TRN-1127 `fla_kda_bwd_upper_gemm_tail_rows` KDA 反向尾块矩阵乘读到未清零的对齐行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA C-Intra Upper GEMM
- **原因行为**：A2 反向把 Upper GEMM 的归约长度 2×future 向上对齐到 16，却只写有效行。对齐区残留数据会进入矩阵乘。
- **影响对象**：梯度（静默错误）
- **影响详情**：两段变长序列长度为 640 与 783 时，第二段 dk、dg 与逐段参考明显不符，dq、dv、dbeta 仍一致。第二段改为 768 时全部一致。
- **改进措施**：检测 保持前向保存量相同，对照整包与分段的五路梯度。分别测 T=640+768 和 640+783，再改变尾块对齐余数。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/553 已合入 main，补齐 Upper GEMM 物理归约范围内未写出的尾行。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/544；https://github.com/flashserve/flash-linear-attention-npu/pull/553；https://github.com/flashserve/flash-linear-attention-npu/issues/544#issuecomment-5645102091

### TRN-1128 `fla_kda_bwd_recompute_short_gate_reload` A5 KDA 反向重算短尾时误用累加前的门控值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdRecompute
- **原因行为**：短块向量计算在累加门控 gk 写回完成前重新加载数据，exp2 可能使用原始 g，随后才写出的 gk 本身仍正确。
- **影响对象**：数值结果（静默错误）
- **影响详情**：变长序列末尾只剩一个 token 时，该位置的 w、qg、kg 同时偏离 CPU 参考，而 gk 和 u 通过。总长度相同的整块对照全部通过。
- **改进措施**：检测 用 512+1536、513+1535、65+63 三组长度，按段比较最后一个有效 token 的 w、qg、kg，保留 gk 与 u 作对照。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/879 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/895 已合入 v26.9.1 分支。短块改用已保存的 gk 计算指数。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/873；https://github.com/flashserve/flash-linear-attention-npu/pull/879；https://github.com/flashserve/flash-linear-attention-npu/pull/895；https://github.com/flashserve/flash-linear-attention-npu/issues/873#issuecomment-7665427681

### TRN-1129 `fla_kda_bwd_wy_lone_head_stale_scratch` KDA 单头反向窗口把工作区残留带进梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA WY S6/S7
- **原因行为**：通用架构的 WY 方阵乘在末尾单头窗口只运行一次，临时区没有被完整覆盖。旧值传入 dAkk，再污染后续梯度。
- **影响对象**：梯度（不可复现）
- **影响详情**：关闭奇数头补齐后，固定输入仅改变工作区预填值便可改变输出。预填 NaN 时 dk 和 dg 各出现 8192 个非有限值，dq 与 dv 正常。
- **改进措施**：检测 用 H=1 与 H=2、T=64 的相同输入，分别预填不同字节值，比较每路梯度，再以单独的数值参考检查精度。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/916 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/918 已合入 v26.9.1 分支。针对末尾单头窗口执行两遍覆盖。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/874；https://github.com/flashserve/flash-linear-attention-npu/pull/916；https://github.com/flashserve/flash-linear-attention-npu/pull/918

### TRN-1130 `fla_solve_tri_dense_varlen_layout_mismatch` SolveTri 接受定长布局和变长边界后跨样本求解

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / aclnnSolveTri
- **原因行为**：主机端允许定长布局和变长元数据同时传入。内核沿拼接后的总序列等距切块，忽略各段起点，未对齐的块会跨越样本边界。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：Qwen3.5-2B 强化学习训练中，BSND 路径无报错也无 NaN，但输出与参考的余弦相似度只有 0.0281，五路梯度在 0.027 至 0.055 之间。
- **改进措施**：检测 用段长 [37,64,100,120,80,512,90,200]、chunk_size=64 验证定长布局附带变长元数据会明确报错，再比较 TND 和逐段参考的输出与梯度。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1532 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/1533 已合入 v26.11.0 分支，拒绝冲突布局。https://github.com/flashserve/flash-linear-attention-npu/pull/919 仍为提案。按文档改用 TND，正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/819；https://github.com/flashserve/flash-linear-attention-npu/pull/919；https://github.com/flashserve/flash-linear-attention-npu/pull/1532；https://github.com/flashserve/flash-linear-attention-npu/pull/1533；https://github.com/flashserve/flash-linear-attention-npu/issues/819#issuecomment-7509540467

### TRN-1131 `fla_dhu_dht_ignored_initialization` GDN 与 KDA 共用 DHU 反向扫描忽略非零末态梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / ChunkGatedDeltaRuleBwdDhu
- **原因行为**：接口接收 dht，但设备端总从零开始反向扫描。每条序列和每个 value head 的非零末态梯度都没有用作初值。
- **影响对象**：梯度（静默错误）
- **影响详情**：后续序列段传回的梯度可能丢失，本段 dh、dv2 或 dh0 不再体现该贡献。输入 dht 为空或全零时不易观察到差异。
- **改进措施**：检测 固定其他输入，依次传空、全零和非零 dht。令局部贡献为零、衰减为 1 时应有 dh0=dht，再用 one-hot k 检验 dv2。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/933 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/934 已合入 v26.10.0 分支。非空 dht 用作反向初值。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/924；https://github.com/flashserve/flash-linear-attention-npu/pull/933；https://github.com/flashserve/flash-linear-attention-npu/pull/934；https://github.com/flashserve/flash-linear-attention-npu/issues/924#issuecomment-7665428938；https://github.com/flashserve/flash-linear-attention-npu/pull/393

### TRN-1132 `fla_l2norm_bwd_tail_rows_floor_grid` Triton L2Norm 反向向下取整漏写尾行梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / triton-ascend / l2norm_bwd_kernel
- **原因行为**：D≤512 融合路径以 T//16 计算工作量，末尾不足 16 行的块没有分配给任何程序，dx 保留了分配时的内容。
- **影响对象**：梯度（静默错误）
- **影响详情**：T=70 时前 64 行梯度与参考的误差约 2.98e-8，尾部 6 行误差达 0.438 且出现全零行。T=64 的整块输入正常。
- **改进措施**：检测 对照 T=64、70、137，按完整块与尾行分别比对 dx。用已知哨兵预填输出核查写入覆盖，保持输入与上游梯度有限。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1294 提议改为 triton.cdiv，已关闭未合并。维护者建议迁移至 AscendC 对应实现，原路径未核实有发布修复。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/958；https://github.com/flashserve/flash-linear-attention-npu/issues/1293；https://github.com/flashserve/flash-linear-attention-npu/pull/1294；https://github.com/flashserve/flash-linear-attention-npu/issues/1293#issuecomment-6997027212；https://github.com/flashserve/flash-linear-attention-npu/pull/53

### TRN-1133 `fla_kda_recompute_a2_beta_tail_w_nondeterminism` A2 KDA 反向重算的 w 在相同输入下重复执行不一致

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdRecompute
- **原因行为**：A2 重算内核的 beta 乘法后缺少显式向量流水依赖。补丁同时改了 FP32 beta 的尾块复制对齐，原 BF16 用例的单一根因待消融确认。
- **影响对象**：数值结果（不可复现）
- **影响详情**：在同一 Stable 入口重复使用相同张量，只有 w 随执行发生变化，gk、u、qg、kg 保持一致。三个种子都出现这种现象。
- **改进措施**：检测 固定原 Stable 后端、Hv=4、T=129，分槽重复比较。分别应用向量屏障和复制长度修改，并区分 BF16 与 FP32 beta。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/971 已合入 main，增加 beta 乘法后的向量屏障并对齐 FP32 beta 尾块搬运。https://github.com/flashserve/flash-linear-attention-npu/pull/970 已关未合。完整回归和正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/964；https://github.com/flashserve/flash-linear-attention-npu/pull/970；https://github.com/flashserve/flash-linear-attention-npu/pull/971；https://github.com/flashserve/flash-linear-attention-npu/issues/964#issuecomment-7665431396

### TRN-1134 `fla_arch22_legacy_wy_fix_mte2_raw` 旧版 KDA 反向 WY 未等写回完成便读取中间量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA Finalize WY
- **原因行为**：旧 WY 内核中 S3a 写 dW 后 S3b 立即读，S6 写 Tza 后 S7 立即读。两处都缺少 FIX 写回到 MTE2 读取之间的完成依赖。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：在 8 层、16K 上下文的小模型续训中，原版第 202 步出现 NaN 并跳过优化器更新。补齐两处等待后续训到第 500 步，四个 rank 的损失和梯度范数均有限。
- **改进措施**：检测 先核实实际入口是否选择旧 key 101，再逐项对照 dW、Tza 的完成顺序和中间量。用同一检查点分别长跑并记录首次非有限梯度。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/962 已合入 main，A2/A3 改用新版 Finalize。https://github.com/flashserve/flash-linear-attention-npu/pull/1178 是 v26.9.1 旧 WY 的补同步提案，仍未合入。正式发布范围待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1027；https://github.com/flashserve/flash-linear-attention-npu/pull/1178；https://github.com/flashserve/flash-linear-attention-npu/pull/962；https://github.com/flashserve/flash-linear-attention-npu/issues/1027#issuecomment-6661179241

### TRN-1135 `fla_arch22_wy_bf16_partial_dalog_cancellation` KDA 反向 WY 多次降为 BF16 放大归约相消误差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdFinalize WY
- **原因行为**：arch22 的 WY 路径将 dW、kE、Zb、Tza 依次舍入到 BF16，中间量偏差在有抵消的 dA_log 归约中被放大。
- **影响对象**：梯度（静默错误）
- **影响详情**：大批量泛化回归 10000 条中偶发 3 条未过复检、复测又通过：dA_log 相消放大误差（6404 号 5.96e-5 降至 2.83e-7），A2 原三条各 100 次通过 CT 统计。
- **改进措施**：检测 沿用原始 4547、6404、9110 的输入与阈值，逐项比较 dA_log 的绝对误差和 100 次 CT 统计，保留两档参考和中间量。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1190 已合入 main，四个 WY 中间量保留 FP32。早期 https://github.com/flashserve/flash-linear-attention-npu/pull/1188 已关闭未合并。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1156；https://github.com/flashserve/flash-linear-attention-npu/pull/1188；https://github.com/flashserve/flash-linear-attention-npu/pull/1190

### TRN-1136 `fla_kda_prepare_bf16_power_chain_sft_nan` KDA 前向低精度幂链求逆使视觉语言模型首步损失为 NaN

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / chunk_kda_fwd_prepare
- **原因行为**：arch22 在 16 阶块内通过低精度幂链求逆。键向量方向高度一致时，较大中间量反复舍入再相消，误差经状态递推放大。
- **影响对象**：数值结果；训练信号（数值异常）
- **影响详情**：真实视觉语言模型 SFT 首步 loss 变成 NaN。出错层输入有限，前向输出却有 352919 个 NaN。拿同一输入在训练集群外的单卡重放也复现。
- **改进措施**：检测 回放首个非有限输出所在层的有限输入，对照 FP64 三角求逆、FP32 前代与设备 akk，跟踪各块状态并在原训练路径核验首步 loss。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1212 已合入 main，风险块改用 FP32 前代求逆。完整 A3 SFT 回归及正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1192；https://github.com/flashserve/flash-linear-attention-npu/issues/1225；https://github.com/flashserve/flash-linear-attention-npu/pull/1212；https://github.com/flashserve/flash-linear-attention-npu/issues/1225#issuecomment-6873608199
- **关联**：cross:INF-3145

### TRN-1137 `fla_cp_merge_a5_cubfree_early_signal` A5 上下文并行合并过早释放多头共用的 UB

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / merge_fwd_bwd_kernel
- **原因行为**：A5 上同一向量核的多个头复用 fp32Buf。原序言在装完所有头前就通知 Cube 可以写入，上一头的矩阵乘结果可能覆盖下一头仍要用的数据。
- **影响对象**：数值结果（不可复现）
- **影响详情**：相同输入重复运行时，出错的头和误差大小发生变化。报告在 Hv=256、N=3 的反向转置路径中观察到与 CPU 对照的误差约 0.056。
- **改进措施**：检测 比较 Hv=64、128、256 的整条合并路径，分别取 N=1、2、3，固定输入重复运行并按头对照 CPU 正向和反向转置结果。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/901 已合入 main，延后 CUbFree 并改在搬出流水线发出。https://github.com/flashserve/flash-linear-attention-npu/pull/939 已合入 v26.10.0 分支。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/900；https://github.com/flashserve/flash-linear-attention-npu/pull/901；https://github.com/flashserve/flash-linear-attention-npu/pull/939

### TRN-1138 `fla_kda_bwd_finalize_saturated_band_gemm_overflow` 饱和门控下 KDA 反向分带矩阵乘中间积溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdFinalize
- **原因行为**：分带矩阵乘在恢复缩放前先把梯度与放大的门控因子相乘。强衰减和较大上游梯度叠加时，有限输入的中间乘积可超出 FP32 范围。
- **影响对象**：梯度（数值异常）
- **影响详情**：报告中反向输入全部有限，拆分回放定位到 Finalize 才有 Inf 或 NaN。训练出现梯度范数为 NaN、优化器跳步、损失停在平台的现象。
- **改进措施**：检测 逐段回放 Prepare、DHU、Finalize，记录第一次出现非有限值的带和通道，与 FP64 比较。对不同门控深度及上游梯度量级分别回归。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1621 是尚未合入的草案，调整分带指数分配。报告者本地修改与该草案应分开核验，正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1312；https://github.com/flashserve/flash-linear-attention-npu/pull/1621

### TRN-1139 `fla_kda_finalize_saturated_raw_gate_derivative` A5 KDA 反向以饱和 sigmoid 值求导过早归零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdFinalize
- **原因行为**：正饱和区 sigmoid(x) 在有限精度下先舍入为 1，再用 sigmoid(x) 乘以 1−sigmoid(x) 求导时，原本非零的小梯度会过早变成零。
- **影响对象**：梯度（静默错误）
- **影响详情**：训练反向梯度与 CPU 参考偏差过大：A5 反向调用成功但门控梯度（ddt_bias/dg）超原阈值，Finalize 7 条失败用例涉及 ddt_bias；主线 6600e10c 后 13+7+30 例通过。
- **改进措施**：检测 扫描 raw_g 的正饱和区，对照稳定的 FP64 导数及逐项 dg、ddt_bias。保持矩阵乘与重算缓存不变，单独替换导数公式复测。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1390 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/1400 已回移 v26.11.0 分支。门控导数采用 exp(-abs(x)) 的稳定表达。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1402；https://github.com/flashserve/flash-linear-attention-npu/pull/1390；https://github.com/flashserve/flash-linear-attention-npu/pull/1400；https://github.com/flashserve/flash-linear-attention-npu/issues/1402#issuecomment-7665433851

### TRN-1141 `fla_gdn_c64_saved_qhat_export_race` A5 GDN 前向过早导出供反向使用的归一化 Q

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / GDN chunk64 q_hat
- **原因行为**：融合前向在向量核完成 q_hat 的布局转换前就允许 MTE3 搬出，导出的保存值可能不完整，反向会读取该值。
- **影响对象**：数值结果（不可复现）
- **影响详情**：相同输入下前向主输出 o 可保持一致，但供反向使用的 q_hat 偶发偏离独立 Prepare。报告中的差异计数只针对保存值。
- **改进措施**：检测 固定变长输入逐次对齐布局，比较第七项 q_hat 和独立 Prepare 的 Q，同时回放反向并记录各路梯度。短轮次可能漏检。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1706 提议补 V_MTE3 依赖，仍待合入。https://github.com/flashserve/flash-linear-attention-npu/pull/1723 和 https://github.com/flashserve/flash-linear-attention-npu/pull/1724 均关闭未合入，未核实正式发布。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1705；https://github.com/flashserve/flash-linear-attention-npu/pull/1706；https://github.com/flashserve/flash-linear-attention-npu/pull/1723；https://github.com/flashserve/flash-linear-attention-npu/pull/1724

### TRN-1142 `fla_solve_tri_tnd_partial_diagonal_nan` SolveTri 的非对齐尾块污染 GDN 前向和反向梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / SolveTri LoadInputTile
- **原因行为**：最后一个对角块不足 16 行时，原实现仍按整块搬运。无效填充区中的非有限数据可能参与三角求逆，污染有效结果。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：A2 在 TND 变长输入下重复运行 GDN，前向输出和对应梯度偶发 NaN。末块有效长度为 39 的用例中，整个 39×39 有效区域都可能出现非有限值。
- **改进措施**：检测 保留相同输入，比较最后一段尾长为 32、39、48 的逐段参考和整包结果。重复运行并同时检查前向及五路梯度是否有限。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/284 已合入 v26.6.0 分支，https://github.com/flashserve/flash-linear-attention-npu/pull/286 已合入 main，限制尾部处理范围。原验证提案 https://github.com/flashserve/flash-linear-attention-npu/pull/243 仍开放。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/242；https://github.com/flashserve/flash-linear-attention-npu/pull/243；https://github.com/flashserve/flash-linear-attention-npu/pull/284；https://github.com/flashserve/flash-linear-attention-npu/pull/286
- **关联**：cross:INF-3134

### TRN-1143 `ops_cv_grid_sampler2d_backward_empty_grid_stale_grad` GridSampler2D 反向在空采样网格下返回残留梯度

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / GridSampler2DBackward
- **原因行为**：空 grid 使 Host 直接置 workspaceSize=0 并返回成功，未给仍非空的 inputGrad 安排清零。调用方预分配的梯度缓冲保留旧值。
- **影响对象**：梯度（静默错误）
- **影响详情**：SAM3 LoRA 微调中，仅使用文本提示时几何采样网格为空。作者报告本应为零的输入梯度随内存复用变为非零，出现梯度爆炸。
- **改进措施**：检测 按 MR 的合法形状取 FP32 input/dx=[1,1,5,8]、grid=[1,0,3,2]、gradOutput=[1,1,0,3]，预填非零哨兵后运行完整反向，逐元素断言 dx 为零。分别覆盖仅请求 dx、同时请求两个梯度、C=0 且 gridGrad 非空。另用非空网格对照。；修复 https://gitcode.com/cann/ops-cv/merge_requests/1913 于 2026-10-12 合入。按 outputMask 对非空 inputGrad 和 gridGrad 分别执行 Fill(0) 与 ViewCopy，返回实际工作区大小。发布版本未核实。
- **来源**：https://gitcode.com/cann/ops-cv/issues/1156；https://gitcode.com/cann/ops-cv/merge_requests/1913；https://gitcode.com/cann/ops-cv/blob/76bda72ab083a01190c008e2206e61d63a98f371/image/grid_sampler2_d_grad/op_host/op_api/aclnn_grid_sampler2d_backward.cpp；https://gitcode.com/cann/ops-cv/blob/76bda72ab083a01190c008e2206e61d63a98f371/image/grid_sampler2_d_grad/tests/ut/op_host/op_api/test_aclnn_grid_sampler2d_backward.cpp；https://gitcode.com/cann/ops-cv/issues/1408
- **关联**：var:TRN-0275

### TRN-1144 `fla_kda_bwd_state_scan_round_before_subtract_dg` KDA 反向状态更新先降精度再相减，放大块尾门控梯度误差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / ChunkKdaBwd state scan
- **原因行为**：反向状态扫描先把 QGᵀ·dO 和 Wᵀ·dVscan 的矩阵乘结果各自舍入到 BF16 或 FP16，再相减并更新状态。两项接近时丢失的低位会放大差值误差，传至块尾的门控梯度 dg。
- **影响对象**：梯度（静默错误）
- **影响详情**：训练反向梯度分量误差超阈值/精度不通过：A2 dg[0,0,63,46] 误差比 1.79458→0.95273、A5 1.79599→0.95433（阈值 1.5），两平台各 12 例修复后通过；未证明 A3/完整训练。
- **改进措施**：检测 固定输入、双标杆及阈值，对照旧版和 FP32 更新版的 dg。检查第 63 个零基下标及前后位置，分别记录两路矩阵积在相减前后的数值。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/699 已合入 main，https://github.com/flashserve/flash-linear-attention-npu/pull/843 已合入 v26.9.1，将两项矩阵积保留为 FP32 到状态更新结束。https://github.com/flashserve/flash-linear-attention-npu/pull/569 提供 A2 和 A5 对照，原 PR 仍开放。正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/569；https://github.com/flashserve/flash-linear-attention-npu/pull/699；https://github.com/flashserve/flash-linear-attention-npu/pull/843；https://github.com/flashserve/flash-linear-attention-npu/blob/4f6a1b215d6ffcfdc14ec81ea003b875a1929254/fla/ops/ascendc/kda/chunk_kda_bwd/op_kernel/chunk_kda_bwd_state_scan.h#L1314-L1328；https://github.com/flashserve/flash-linear-attention-npu/blob/4f6a1b215d6ffcfdc14ec81ea003b875a1929254/fla/ops/ascendc/kda/chunk_kda_bwd/op_kernel/arch35/chunk_kda_bwd_state_scan.h#L1765-L1803

### TRN-1145 `fla_kda_recompute_rhs_corrupts_moe_routing` KDA 重算漂移改变专家路由并触发检查点形状错误

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA V2 重算
- **原因行为**：KDA 前向准备阶段的乘数缓存与下一任务共享地址，归还时读取仍可能在途。重算得到的激活偏离原前向结果，改变后续专家分派。
- **影响对象**：隐状态；数值结果（不可复现）
- **影响详情**：Ling3.0 tiny 微调 SFT 第 4~8 步反复报 CheckpointError：重算与首次前向输入维度/首维不一致，MoE 分发输入与中间层首维不相等，需对拍重算前后激活定位。
- **改进措施**：检测 在检查点前后保存 KDA 输出、路由选择和各专家接收数量。多流回放同一变长输入，找出最早出现分歧的张量。；修复 为 C7 操作数独立分配工作区和每头 L1 区域，补齐 MTE1→MTE2 交接。#869 已合入 main，#871 回移到 v26.9.1。#860 和 #865 是未合入的试验方案，实际安装包仍需核实。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/859；https://github.com/flashserve/flash-linear-attention-npu/issues/870；https://github.com/flashserve/flash-linear-attention-npu/pull/869；https://github.com/flashserve/flash-linear-attention-npu/pull/871；https://github.com/flashserve/flash-linear-attention-npu/pull/865；https://github.com/flashserve/flash-linear-attention-npu/pull/860；https://github.com/flashserve/flash-linear-attention-npu/blob/684bd31884b751b22f0f21fee9ca49983dbf9f8d/fla/ops/ascendc/kda/chunk_kda_fwd_prepare/op_kernel/arch22/chunk_kda_fwd_prepare_cube.h；https://github.com/flashserve/flash-linear-attention-npu/issues/859#issuecomment-6124515195
- **关联**：cross:INF-3160

### TRN-1146 `fla_kda_a5_recompute_exp2_missing_ln2_conversion` KDA 反向重算漏做指数底数转换

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA BwdRecompute
- **原因行为**：关闭内部门控且启用 exp2 时，A5 标量路径直接累加自然对数域的输入，后续按以 2 为底的对数解释，漏乘 1/ln(2)。
- **影响对象**：数值结果（静默错误）
- **影响详情**：重算得到的 exp2(gk) 与 CPU 参考不一致。以一个自然对数增量 −ln(2) 为例，期望衰减为 0.5，旧公式约为 0.6185。
- **改进措施**：检测 用单步 −ln(2) 和重复两步分别检查衰减 0.5 和 0.25。比较 exp 与 exp2 在相同自然对数输入上的重算结果。；修复 在前缀和之前乘 1/ln(2)。#1424 合入 main，#1652 与 #1653 分别回移到 v26.11.0、v26.12.0，正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/1424；https://github.com/flashserve/flash-linear-attention-npu/pull/1652；https://github.com/flashserve/flash-linear-attention-npu/pull/1653；https://github.com/flashserve/flash-linear-attention-npu/blob/1c81d6fdaaf122eed861d6dca714966570d721e3/fla/ops/ascendc/kda/chunk_kda_bwd_recompute/op_kernel/arch35/chunk_kda_bwd_recompute_vector.h

### TRN-1147 `ops_cv_grid_sampler_grad_stale_gather` GridSampler 确定性反向将工作区残留值累加到输入梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / GridSampler2D/3DGrad
- **原因行为**：确定性内核的发射线程清零 tmpOut，但 VF 线程可能未读到新值。2D 小网格只写少量槽，汇总时扫描全部 256 个槽，索引为零的旧值会累加到 dx[0]。
- **影响对象**：梯度（不可复现）
- **影响详情**：Muse / NaViT 类场景中，作者报告输入梯度仅首元素出现约 512 或更大的偏差，同输入单独回放常恢复正常。3D 反向的独立报告中，BF16 在 6 次独立进程试验中均出现首次与后续 inputGrad 逐位不一致，gridGrad 不变。
- **改进措施**：检测 固定输入，在干净和预填已知非零值的工作区下分别跑小网格反向，另测大网格后复用工作区。逐元素对照独立参考，单独检查 dx[0]，比较同一进程首次与后续执行及多进程首轮结果。3D 另测 BF16 反射填充与 FP32 对照。；修复 !2426 修复 #1543 的 3D 路径。!3085 与 !3106 于 2026-11-28 合入 2D 修复，将清槽移入 ZeroTmpOutVf，经 SyncAll 后再计算。!3085 同时移除 3D 重复的 dx 清零，输出仍由框架按 InitValue(0) 初始化。 https://gitcode.com/cann/ops-cv/merge_requests/3085 发布版本未核实。
- **来源**：https://gitcode.com/cann/ops-cv/issues/2176；https://gitcode.com/cann/ops-cv/merge_requests/3085；https://gitcode.com/cann/ops-cv/merge_requests/3106；https://gitcode.com/cann/ops-cv/issues/1543；https://gitcode.com/cann/ops-cv/merge_requests/2426；https://gitcode.com/cann/ops-cv/blob/c332b0ef71f82e4de950634b64ec3e1c5b1ec59d/image/grid_sampler2_d_grad/op_kernel/arch35/grid_sampler2_d_grad_simt_det.h

### TRN-1148 `ops_cv_upsample_bilinear2d_aa_tail_nan` 抗锯齿双线性插值将有限输入转换为局部 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / aclnnUpsampleBilinear2dAA
- **原因行为**：抗锯齿双线性插值尾块计算引入NaN
- **影响对象**：数值结果（数值异常）
- **影响详情**：910B2C、CANN 9.0.0 单卡，FP32有限输入[1,3,1503,704]→[1504,704]，bilinear、align_corners=False、antialias=True，三次独立运行均出现2048个NaN；CPU与关闭抗锯齿的NPU对照无NaN。
- **改进措施**：检测 按相同形状对比 CPU 与 NPU 的双线性插值，分别统计输入、输出及各通道的非有限值数量。保留关闭抗锯齿的对照，并单独核对末 32 行。；修复 https://gitcode.com/cann/ops-cv/merge_requests/3505 和 https://gitcode.com/cann/ops-cv/merge_requests/3511 于 2026-12-03 合入。两份说明均报告原形状和 2100 个泛化用例验证通过，未核实正式发布版本或集群回归。
- **来源**：https://gitcode.com/cann/ops-cv/issues/2612；https://gitcode.com/cann/ops-cv/merge_requests/3505；https://gitcode.com/cann/ops-cv/merge_requests/3511

### TRN-1149 `gdn_a5_intra_nd_nz_halfrow_stride` A5 GDN 反向按半行偏移搬运整行使查询梯度不稳定

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / GDN Bwd Intra PackMatrix
- **原因行为**：Intra 将 128 个 16 位元素的一行分两次按 64 元素偏移重排。A5 的 256 字节寄存器配合全量掩码每次都搬一整行，第二次越过行界。
- **影响对象**：梯度（不可复现）
- **影响详情**：同一变长输入重复 100 轮，父链 GVA 5 用例 32 的 dq 有 7 轮发生差异。修改后为 0 轮，误差比从 7.259 降至 1.000。
- **改进措施**：检测 在 A5 保留同一输入并重复比较 ND 转 NZ 前后的每个块与父链 dq，先复测变长 GVA 5、用例 32，再对照旧版支持的 GVA 1 至 4。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1142 将每行改为一次完整装载和写回，并静态断言行宽为 256 字节。2026-11-21 合入 main，发布版本未核实。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/1142；https://github.com/flashserve/flash-linear-attention-npu/blob/d6280f6f1df538bccccba8900f34f47c072430b2/fla/ops/ascendc/gdn/chunk_gdn_bwd/chunk_gdn_bwd_intra/op_kernel/chunk_gdn_bwd_intra_vector.h

### TRN-1150 `kda_a5_prepare_dq_raw_dot_precision` A5 KDA 反向准备阶段的长点积使小值梯度超差

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / cann / KDA Bwd Prepare
- **原因行为**：KDA 反向 Prepare 一次归约 K=128 的点积，FP32 累加误差使 dq_raw 的小值误差计数超过双标杆门限。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：dq_raw 小值误差计数为 3，标杆为 1，允许上限为 2。四段补偿合并后计数降为 0，均方根误差从 1.608026e−9 降至 1.241193e−9。
- **改进措施**：检测 复用旧例 193，按固定输入对照一次归约和四段补偿合并的 dq_raw，分别记录小值计数、标杆计数及均方根误差。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1619 提议按 K32 分段再用 FP32 补偿求和。#1399 与 #1592 提供同类方案的回归数据，三份提案在快照时均未合入。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/1399；https://github.com/flashserve/flash-linear-attention-npu/pull/1592；https://github.com/flashserve/flash-linear-attention-npu/pull/1619；https://github.com/flashserve/flash-linear-attention-npu/blob/5c847eb9c1eca28360f668408690b4efc125ebce/tests/atk/chunk_kda_bwd_prepare_a5_supported/known_case193_spec.json；https://github.com/flashserve/flash-linear-attention-npu/blob/5c847eb9c1eca28360f668408690b4efc125ebce/tests/atk/chunk_kda_bwd_prepare_a5_supported/README.md；https://github.com/flashserve/flash-linear-attention-npu/blob/c97be660a2826e72c9ad0d4bad67cee6c6a9bfef/fla/ops/ascendc/kda/chunk_kda_bwd_prepare/op_kernel/arch35/chunk_kda_bwd_prepare_cube.h；https://github.com/flashserve/flash-linear-attention-npu/blob/c97be660a2826e72c9ad0d4bad67cee6c6a9bfef/fla/ops/ascendc/kda/chunk_kda_bwd_prepare/op_kernel/arch35/chunk_kda_bwd_prepare_vector.h

### TRN-1151 `fla_ascend_wy_dg_repeated_inplace_add` Triton Ascend 的 GDN 反向原位写回使门控梯度重复累加

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：算子/内核 / triton-ascend / GDN WY finalize A2 dg
- **原因行为**：上游 Triton Ascend 的 WY 反向把当前块的 dg 增量加回 KV 阶段的原缓冲区。同一块重复写回时，后一次读到已累加的值。
- **影响对象**：梯度（静默错误）
- **影响详情**：上游公开接口的门控梯度 dg 在 12 轮中均超出 2% 容差，最大相对误差 10.80%。仅回移分离写回的修改，同一输入 12 轮全部通过。
- **改进措施**：检测 固定输入、初态及上游梯度，保留 KV 基值，逐块比较一次和重复写回的增量。以 CPU FP64 递推独立核验 dg。；修复 https://github.com/fla-org/flash-linear-attention/pull/2008 将 KV 阶段的 dg 作为只读输入，把结果写入独立的 dg_out。2026-12-12 合入上游 main，正式发布版本未核实。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/pull/1577；https://github.com/flashserve/flash-linear-attention-npu/pull/1578；https://github.com/flashserve/flash-linear-attention-npu/pull/1598；https://github.com/flashserve/flash-linear-attention-npu/pull/1544；https://github.com/fla-org/flash-linear-attention/pull/2008；https://github.com/fla-org/flash-linear-attention/blob/5e78ad9fbe4b56a70966815cfee554b5c20d452e/fla/ops/gated_delta_rule/backends/triton_ascend/chunk_bwd_wy.py#L491-L587；https://github.com/fla-org/flash-linear-attention/blob/5e78ad9fbe4b56a70966815cfee554b5c20d452e/fla/ops/gated_delta_rule/backends/triton_ascend/chunk_bwd_wy.py#L781-L807

### TRN-1153 `opplugin_310p_rmsnorm_small_lastdim_wrong` 310P3 npu_rms_norm 小末维静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / torch_npu / npu_rms_norm 小末维
- **原因行为**：310P3 关闭 JIT 时末维不足 32 字节（FP16 h<16、FP32 h<8）的 rms_norm/add_rms_norm 不报错，输出全为有限值却严重偏差；op_plugin 直派 aclnn 未校验宽度
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：全 1 输入 FP16 h=8 时 max_abs 2.56~3.58；随机输入最大误差达 65409.21；h>=16/8 正常；开 JIT 后 add_rms_norm FP16 在所有测宽仍超差
- **改进措施**：检测 310P3 上 FP16 h∈{1,2,4,8,12,15} 与 FP32 h∈{1,2,4,7} 对比 FP32 公式；仅做有限性检查会漏检；修复 待定（#937 open；建议 op-plugin 派发前校验最小宽度或回退安全路径，底层 CANN 缺陷待定位）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/937
- **关联**：cross:INF-3164

### TRN-1154 `opplugin_310p_cumsum_inplace_jit_zero` 310P3 JIT 下 cumsum_ 原地静默清零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / torch_npu / aclops CumsumKernelNpu
- **原因行为**：Ascend 310P3、jit_compile=True、连续 FP32 张量沿最后一维原地 cumsum_ 时，aclops cumsum_out 缺 self.is_same(result) 别名保护，输入输出同张量。
- **影响对象**：数值结果（静默错误）
- **影响详情**：x=1..16 形状 2x8 时原地输出首行全 0、max_abs=100；CPU 与非原地均正确；torch_npu 2.7.1.post4/2.14.0、CANN 9.0.0 可复现
- **改进措施**：检测 开 jit_compile=True 跑 cumsum_ 与非原地 cumsum 对比；检查输出是否全零；修复 待定（#938 open；用户可改非原地 torch.cumsum 绕过；建议 aclops cumsum_out 补别名保护）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/938
- **关联**：cross:INF-3165

### TRN-1155 `opsmath_950_random_ops_precision_family` 950 随机算子分布精度族缺陷

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / cann / 950 随机算子
- **原因行为**：950随机算子FP64均匀源仅23位；FP16/BF16 Uniform禁用上端点回绕；replacement=True Multinomial低精度cumsum/CDF归一化；int64大区间取模未拒绝采样
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：BF16/FP16 uniform_[0,1)端点及非零区间概率搬移33%~100%；BF16/FP16 replacement=True multinomial小权重命中恒0；FP64 p<2^-23恒0；FP64 exp右尾卡23ln2；int64 randint大区间模偏差6%~25%
- **改进措施**：检测 在 Ascend 950 上对 uniform_/multinomial/bernoulli/exponential_/randint 做分布检验（分位点、稀有事件、尾部最大值、模偏差）并与 CPU/理论值对比；仅看执行成功会漏检；修复 待定（#6517-#6521 open；issue 要求随机数源、端点映射与整数取模统一整改，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-math/issues/6517；https://gitcode.com/cann/ops-math/issues/6518；https://gitcode.com/cann/ops-math/issues/6519；https://gitcode.com/cann/ops-math/issues/6520；https://gitcode.com/cann/ops-math/issues/6521
- **关联**：cross:INF-3167；cross:INF-3168；cross:INF-3169；cross:INF-3191；cross:INF-3199

### TRN-1156 `opsmath_expsegsum_bwd_mode0_tail_wrong` ExpSegsumBackward MODE0 大 tailDim 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / cann / ExpSegsumBackward MODE0
- **原因行为**：arch22/arch35 MODE0 大 tailDim：arch22 castRow 覆写部分和、ClearGM 缺 V_MTE3、workspace 未偏移；arch35 多 batch 共享核未逐 batch 清零
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：910B3 MODE0 FP16 N=16384 57.6%输出错、max_rel 972x；950PR MODE0 tailDim>fullLoadSize且batches>56核、单核处理第2个及之后batch时输出被上一batch残留放大+150%~+200%；两段接口返回0无报错。
- **改进措施**：检测 910B3 用 MODE0 大 tailDim（FP16 >14.7k）比对 CPU/st；950PR 用 B>56 且 tailDim>fullLoadSize 复现多 batch；检查返回码与输出误差；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9862（merged，2026-12-23，修 #6503/#6523 arch22 MODE0 castRow/ClearGM/workspace/Cast 屏障；#6548 逐 batch ClearGM 仍 open；发布未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/6523；https://gitcode.com/cann/ops-math/issues/6548；https://gitcode.com/cann/ops-math/merge_requests/9862

### TRN-1157 `opsnn_scaled_masked_softmax_bwd_s2_reduce` ScaledMaskedSoftmaxBackward S2>4096 漏算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / cann / ScaledMaskedSoftmaxBwd
- **原因行为**：Regbase(950) 上 S2=4097~8192 时整行归约第二次 WholeReduceSum 的 mask repeatTimes=paddedHeadDim/64 超过 64，只累加前 4096 个元素
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：注意力反向长序列（S2=4097~8192）静默梯度错：S2=4096 输出 -1023.5 正确；S2=4097 仍 -1023.5（应 -1023.75）；S2=8192 仍 -1023.5（应 -2047.5）；合法输入无报错。
- **改进措施**：检测 950/CANN 9.3.0-beta.2 直调 aclnnScaledMaskedSoftmaxBackward 复现 S2=4096/4097/8192，逐元素比对 fp64 参考；修复 待定（#13628 open；建议按 repeatTimes 分批或使用覆盖 paddedHeadDim/64 个部分和的 mask）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13628

### TRN-1158 `opsnn_matmulv3_noncontig_slice_precision` MatMulV3 非连续 slice 选错模板精度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / cann / MatMulV3 tiling
- **原因行为**：非连续 slice 下 tiling 只识别 3D M 轴 slice，未识别 2D/3D K 轴 slice，可能选中 SK/BASIC_SPLIT_K/SK_SPLIT_K 模板，A 矩阵 rowStride 未被正确处理
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：Ascend 950/960、CANN 9.3.0，MatMulV3 2D/3D 非连续 sliceM/sliceK 视图（尤其 K 轴切片）时，输出可能与本应走的 basic 路径或高精参考不一致，属于合法输入下的静默精度错误；训练线性层的非连续视图也可能出现。
- **改进措施**：检测 构造 2D/3D K 轴非连续 sliceM/sliceK 的 MatMulV3 输入，比对 basic 路径与参考；检查 tiling 是否落入 SK/BASIC_SPLIT_K/SK_SPLIT_K 模板；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21454（merged，2026-12-23；统一识别 sliceM/sliceK 并拦截 SK/切K 模板；发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13637；https://gitcode.com/cann/ops-nn/merge_requests/21454
- **关联**：cross:INF-2814

### TRN-1162 `fla_gdn_fwd_h_v256_tail_barrier` A5 GDN FwdH V=256 尾块状态异常及非确定性

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / torch_npu / ChunkGatedDeltaRuleFwdH
- **原因行为**：arch35 的 ChunkGatedDeltaRuleFwdH 在 V=256 尾块路径产生异常高列状态增量；L1 清零与搬运间缺少同步屏障是候选解释，根因待验证。
- **影响对象**：KV状态；数值结果；隐状态（不可复现）
- **影响详情**：950PR 上相同输入重跑可在通过、失败间翻转，影响 final_state 和部分 v_new。输出最终状态的 V=256 尾块组失败 76/125，非尾块组 0/59。
- **改进措施**：检测 950PR arch35 V=256 尾块/变长用例跑 npu_chunk_gated_delta_rule_fwd_h，查 final_state/v_new 并同种子重放；V=128 对照；修复 尚未确认。建议分别对 L1 清零与搬运顺序、PIPE_MTE2 屏障和输出同步做板端单变量验证。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1555

### TRN-1163 `fla_recurrent_gdn_raw_gate_softplus` A5 RecurrentGDN RAW_GATE 状态清零/漂移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：算子/内核 / torch_npu / RecurrentGatedDeltaRule
- **原因行为**：arch35 RAW_GATE 以 Exp→加 1→Ln 计算 softplus；按报告者分析，正尾溢出或负尾精度丢失可使状态衰减系数失真。
- **影响对象**：KV状态；隐状态；数值结果（静默错误）
- **影响详情**：950PR RAW_GATE 正式轮共 1000 例，12 个失败均为 FP32 state（正负尾各 6），out 全通过。实机 max_abs 峰值为 FP32 用例 684 的 1.667e-2；BF16 用例 679 实测 8.392e-3，宽阈下通过。
- **改进措施**：检测 950PR RAW_GATE 分别测试正尾 g∈[88,94]、A_log∈[-4.5,-4] 和负尾 g∈[-19,-15]、A_log∈[13,14]；固定种子，分 dtype 对比高精度参考的 state 与 out。；修复 待定（#1553 open；建议复用 arch22 数值稳定 softplus）
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1553
- **关联**：cross:INF-3131

### TRN-1168 `trl_tree_gdn_fp16_reduce_overflow` TRL tree GDN 反向 FP16 归约溢出/漂移

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-24

- **原因对象**：算子/内核 / trl / chunk_bwd_dqkwg
- **原因行为**：tree_gated_delta_rule 与 tree_mamba2 的门控梯度把 b_h*b_dh 的乘法与 tl.sum 归约放在 FP16/BF16 域，之后才累加到 FP32 b_dg_last
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：FP16 h=dh=4.0 时 64x64 tile 和 65536>65504 溢出为 +inf，dg 变 inf；BF16 1.015625 每 tile 丢 32；相同输入升 FP32 参考有限
- **改进措施**：检测 在 GPU 上调 chunk_bwd_dqkwg/grouped_bwd_dqkg 用 FP16 h=dh=4 与 BF16 1.015625 对比 FP32 h/dh 参考的 dg；修复 待定（#9193 open，2026-12-23；建议先转 FP32 再乘与归约）
- **来源**：https://github.com/huggingface/trl/issues/9193
- **关联**：var:TRN-0621

### TRN-1171 `opsnn_masked_softmax_relpos_bias_small_s2` 950 MaskedSoftmaxWithRelPosBias 小末维NaN

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / MaskedSoftmax RelPosBias
- **原因行为**：分派到 S1Bias/BWNS1/BWN 且末维 S2<=16、单核多轮迭代时输出严重失真、有限输入出 NaN、跨轮非确定。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：950PR arch35 CANN9.3.0：21/300 FAIL、聚焦6/22；S2=16 有限输入出864 fp16 NaN/224 bf16 NaN，S2=12/16 40/96行失真 max_abs 0.389；S2=17/24/32全PASS；跨轮18/18跳变0.086~0.9998。
- **改进措施**：检测 950PR 上对 MaskedSoftmaxWithRelPosBias 构造末维 S2<=16 多轮/多迭代与 S2=17 对照（fp32/fp16/bf16、有/无 attenMask、S1Bias/BWN/BWNS1），检查 NaN/golden 偏差并重复同输入验证跨轮一致性。；修复 待定（#13712 open，2026-12-24；建议统一 Host/Kernel isReuseSource 并修 S1Bias/BWNS1/BWN 尾块；未见修复 PR/发布；推理库已收 INF-3170）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13712
- **关联**：cross:INF-3170

### TRN-1172 `triton_ascend_stale_fp32_atomic_add_store_accumulates` triton-ascend 残留原子加状态致普通写变累加

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / triton-ascend / Cube 原子模式状态
- **原因行为**：A3 上前序 ATB pp_matmul_accum_atomic 退出后未关闭原子加，Cube 核残留 FP32 原子加模式，后续独立 Triton kernel 普通 tl.store 结果静默累加到输出缓冲旧值上。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：A3 4卡各100轮：ATB 预热后 400/400 有核残留原子加，后续全1矩阵 tl.dot(K=16) 普通 tl.store 输出随初值变 6/17/33/57 而非16；加 SetAtomicNone 对照组 0/400 错；预填0掩盖。
- **改进措施**：检测 A3 上先跑 ATB pp_matmul_accum_atomic（如 vLLM-Ascend 预热/LoRA BGMV），再用只读探针读24核 CTRL[8:6]，或对非零初值做全1矩阵 tl.dot+普通 tl.store，检查输出是否=旧值+16；预填0会掩盖。；修复 待定（triton-ascend #4052 open，2026-12-24；关联 ATB #746 退出未 SetAtomicNone；同工具链重编加 SetAtomicNone 后 0/400 错，归属 ATB/编译器/运行时未定，未见发布修复）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/4052

### TRN-1173 `opstransformer_moe_token_permute_ep_ub_gap_unwritten` MoeTokenPermuteWithEp topK>=255 UB缝隙漏写

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / MoeTokenPermuteWithEp
- **原因行为**：topK>=255且单token对齐字节落UB缝隙窗内，tiling守卫预留与扣减不一致致onceUbTokenNums/frontCoreLoop=0但尾token数>=1；零容量UB仍非零尾搬运并同址覆盖indicesLocal。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950PR/CANN 9.3.0，topK>=255 且对齐字节落 UB 缝隙窗：s2 fp32 c31000/fp16 c62000 k512 主轮2例静默失败，permuteTokensOut/ProbsOut 留1.0，indices 对；±1边界5/5窗内FAIL；tk=1触发507035。
- **改进措施**：检测 覆盖 topK=254/255/512 与 cols 边界（fp32 30704/30705、31224/31225；fp16/bf16 61408/61409、62448/62449），检查 permuteTokensOut 是否留哨兵及 tk=1 是否 507035；同时核对 onceUbTokenNums/tokenUB 为 0 的 tiling。；修复 待定（#10307 open，2026-12-24；推理库已收 INF-3173；源码定位 tiling.cpp:874-929 与 moe_index_copy_with_ep.h:148-205/283-344，未见修复 PR/发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10307
- **关联**：cross:INF-3173

### TRN-1174 `mindspore_sparse_softmax_missing_max_shift` MindSpore SparseSoftmax 缺max-shift产生NaN

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / mindspore / SparseSoftmax CUDA/CPU
- **原因行为**：CUDA 与 CPU kernel 直接 exp(values) 未先减每行最大值：FP32 logits>88.72 时 exp 溢 +inf 得 inf/inf=NaN；全<-103.3 时下溢 0 得 0/0=NaN。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：CUDA/CPU 源码闭合（master dde43509 L26-66/L225-234）：有限 FP32 logits=[100,100] 应 [0.5,0.5] 实得 NaN；[-110,-110] 同样 NaN；对照 cross_entropy 已减 max；未给实机日志。
- **改进措施**：检测 对 MindSpore SparseSoftmax 输入有限 FP32 logits [100,100] 与 [-110,-110]，断言输出近似 [0.5,0.5]；或静态检查 CUDA CalSparseSoftmaxKernel/CPU kernel 是否缺 max-shift。；修复 待定（#30019 open，2026-12-24；源码定位 L26-66/L225-234；未见修复 PR/发布）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/30019

### TRN-1175 `mindspore_cumulativelogsumexp_neginf_nan_race` MindSpore CumulativeLogsumexp -inf污染NaN

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / mindspore / CumulativeLogsumexp AICPU
- **原因行为**：AICPU 用 log(1+exp(min-max))+max：两 -inf 相减得 NaN 并洗错后续有限值；exclusive 首元素写死 -FLT_MAX/-65504；ParallelFor 忽略 start/end 并发写。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：Ascend AICPU（master dde43509）：带掩码 [-inf,-inf,1,2] 期望 [-inf,-inf,1,2.3133]，实测第3项1.6931、第4项2.5514；exclusive=true 首元素非-inf；ParallelFor 多线程数据竞争；接口无报错。
- **改进措施**：检测 在 Ascend AICPU 上对含前导 -inf 的向量跑 CumulativeLogsumexp（reverse/exclusive 各组合），对比 PyTorch/TF 期望 [-inf,-inf,1.0,2.3133]，并测多行以暴露 ParallelFor 并发写。；修复 待定（#30021 open，2026-12-24；源码定位 L31-40/L125-155/L210-218；未见修复 PR/发布）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/30021
- **关联**：cross:INF-3208

### TRN-1176 `opsmath_dropout_domask_fp16_mixed_out_overflow` DropoutDoMask FP16转高精输出中间溢出

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / aclnnDropoutDoMask
- **原因行为**：FP16 输入、BF16/FP32 输出且 0<prob<1：先按 FP16 计算 1/(1-prob) 缩放并保持 FP16 中间结果，超出 FP16 上界溢出后再 Cast 到目标输出类型，无法恢复。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：arch35 CANN：FP16 self=±65504、mask=1、shape[129]、prob=0.0784/0.5，输出 BF16/FP32 时中间 65504/(1-prob) 超 FP16 上界（理论-131008，FP32 可表示），Cast 后错；同类型与 prob=0/1 正常。
- **改进措施**：检测 覆盖 FP16 输入、BF16/FP32 输出（混合输出 dtype）且 0<prob<1 的 DropoutDoMask，用 FP32 高精度缩放标杆对比 ±65504 等近 FP16 上界输入，检查中间 1/(1-prob) 溢出与额外舍入。；修复 修复 PR https://gitcode.com/cann/ops-math/merge_requests/9933（merged，2026-12-24，修复 FP16 输入转 BF16/FP32 输出溢出及精度问题）；#6581 已 closed，发布版本未核实
- **来源**：https://gitcode.com/cann/ops-math/issues/6581

### TRN-1177 `opstransformer_moe_unpermute_with_ep_no_probs_unwritten_nan` MoeTokenUnpermuteWithEp 无probs漏写与NaN丢失

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / MoeTokenUnpermuteWithEp
- **原因行为**：无probs且numTopk*4>remainMemorySpace时Host零分块；probs非空、有效EP区间内probs==0且permutedTokens含±Inf/NaN时输出0，丢失0*Inf/NaN的IEEE NaN传播。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950PR/CANN 9.3.0 双标杆：无 probs 大 numTopk 正式2/300+聚焦8/16 返0但 out 全为初值1.0（171552元素，mare 2.16e4~3.93e6）；probs==0 遇 ±Inf/NaN 输出0丢150处NaN（10例608元素）。
- **改进措施**：检测 950PR 上覆盖 probs=None 且 topK 跨 remainMemorySpace 阈值（h=16/17920/20992/36864，topK=2048/2752/3072/62912）检查 out 是否保持哨兵；以及 probs=0 搭配 Inf/NaN 检查 IEEE NaN 传播。；修复 待定（#10315 open，2026-12-24；推理库已收 INF-3200，训练侧条目；未见修复 PR/发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10315
- **关联**：cross:INF-3200

### TRN-1180 `opstransformer_prompt_fa_310p_flag_direction_reversed` PromptFlashAttention 310P 同步写反致mask竞争

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / PromptFlashAttention 310P
- **原因行为**：x310.h L166-167 保护 attenMaskUb_ 覆写（V->MTE2 WAR）却写 MTE2_V；PIPE_MTE2 抢先覆写下一轮 mask，PIPE_V 提前读到 -10000 掩码。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：310P3 8.3.RC1/910A 9.1.0（auto-sync on/off）100次：tile0 100/100 静默错算（-9999.94 vs 0.0625），310P3 tile1 99/100 Inf/NaN；改 L166-167 为 V_MTE2 后 0/100 错。
- **改进措施**：检测 在 310P3/910A 上以 needCalMask_ 多轮 KV 块跑 PromptFlashAttention 最小 kernel，检查 tile0 是否混入下一 tile 的 -10000 mask 或 tile1 Inf/NaN；把 MTE2_V 改 V_MTE2 做 A/B。；修复 待定（#10402 open，2026-12-25；建议将 L166-167 HardEvent::MTE2_V 改 V_MTE2；未见修复 PR/发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10402

### TRN-1183 `opstransformer_flash_attention_grad_alloc_eventid_wrap` FlashAttentionGrad 循环申请事件ID耗尽回绕

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：算子/内核 / cann / FlashAttentionGrad
- **原因行为**：4个 flash_attention_grad 头文件在 s1VecLoop 内每轮 AllocEventID 且无 ReleaseEventID；8 槽位耗尽后发布构建越界返回，硬件 3-bit 截断回绕可碰撞 EVENT_ID0/7。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：310P3/910A/910B4、CANN8.3~9.2.5，s1VecLoop>8、sinkRequiresGrad或重复申请无释放：无释放100/100返越界，配对释放0/100；eid=8碰EVENT_ID0致310P3 66~72/100、910A100/100错算，910B4探针0/100
- **改进措施**：检测 检查 s1VecLoop 内 AllocEventID 是否配对 ReleaseEventID；在 310P3/910A/910B4 跑 LOOP_N=16 事件 ID 回读与外层 EVENT_ID0 碰撞探针（脏 UB -999 vs 123），覆盖 auto-sync on/off。；修复 待定（#10401 open，2026-12-25；建议 WaitFlag 后 ReleaseEventID 或循环外一次性申请；未见修复 PR/发布）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10401

### TRN-1184 `opsnn_indexcopy_scatter_mask_ub_race` IndexCopy MaskSIMD UB竞争越界静默错值

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：算子/内核 / cann / IndexCopy MaskSIMD
- **原因行为**：arch35 ScatterUpdateMaskSIMDImpl 进入 isMask_=1 后缺 MTE2→S 与 V→S 同步；多批 GetValue 漏减 start；尾批 CeilAlign 整除截断致 4KiB UB 溢出。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/CANN9.2.0-beta.2 原生全速 9/32 目标行静默错写；ProcessSplitCol 多批 0/32、尾批 rowLoop=1025 丢 1/32；返回均 0。
- **改进措施**：检测 在 950PR 上用 aclnnInplaceIndexCopy/aclnnIndexCopy 构造满足 CalcMask 准入的大 indicesSize 场景（4K–22K 行表、INT64/INT32、colBytes 跨 2048B、rowLoop=1025），逐行核对唯一目标行与基线，并用 racecheck 交叉验证 UB 同步。；修复 待定（#13879 open，2026-12-26，已分派；建议补 MTE2→S/V→S 同步、GetValue(i-start) 并修正尾批整除；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13879

### TRN-1185 `opsnn_scewithlogits_4d_reduce_axis_broadcast` SCEWithLogits 4D归约轴错与N=1广播拒绝

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：算子/内核 / cann / SCEWithLogits Tiling
- **原因行为**：InferShape按dim=1输出，arch35 Tiling/Kernel曾按末轴规约；广播经DimensionCollapse可能破坏类别轴；N=1广播可能被合并并拒绝；Empty/FullLoad/SplitR边界缺陷。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：950PR/CANN9.3.0：4D[N,C,H,W]Case B结果错、Case D OPTILING_FAILURE；[1,7]+[7]、[7]+[1,7]等N=1反例修复前失败；SplitR int32偏移溢出-1478967296（应2816000000）。
- **改进措施**：检测 在 950PR 上用 aclnnSoftmaxCrossEntropyWithLogits 跑 4D [2,3,4,5] 同形及 N/C/H/W 广播 labels、[1,7]+[7] 等 N=1 广播、C=63/64/65 与 127/128/129 FullLoad、C=4097 SplitR 和空 Tensor，核对 loss/backprop 形状、归约轴、CPU 参考与返回码。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21716（open，2026-12-26；4D 固定沿 dim=1 并记录物理 stride、N=1 直接 A=1/R=C、Empty/FullLoad/SplitR 修正；Host UT 57/57、GEIR 10/10、ST 7/7 与 950PR 真机验证通过；未合入/发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13889；https://gitcode.com/cann/ops-nn/merge_requests/21716

### TRN-1187 `fla_kda_prepare_reduce_sync_nondeterministic` KDA Prepare 缺同步致块逆矩阵非确定

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：算子/内核 / cann / ChunkKdaFwdPrepare
- **原因行为**：arch22 两级 WholeReduceMax 间缺少 V→V 屏障，第二轮可能读到旧分组最大值，令求逆分支判定不稳定；同输入同流重复调用 Akk 尾行变化。
- **影响对象**：数值结果；训练信号（不可复现）
- **影响详情**：910_9382/CANN9.2.1/26.10.0+feature：同流固定输入 6 次调用得 6 种 Akk 尾行字节摘要；首轮 WholeReduceMax 后加 VBarrier 后 600 次调用仅 1 种摘要，接口无报错。
- **改进措施**：检测 在 A3 上用 fla_npu ascendc.npu_chunk_kda_fwd_prepare 固定输入（NTD、T=8192、H=2、D=128、C=64、重复尾 key、高 beta）同流连续提交 6 次并同步，比较各次 Akk 尾行原始字节哈希；再对照 CPU/高精参考确认所选求逆路径。；修复 在首轮 WholeReduceMax 后插入 PipeBarrier<PIPE_V>()；PR #1415 已合入 main，#1416 与 #1627 分别回移至 v26.10.0、v26.11.0（发布版本未核实；#1567 所用 26.10.0+feature wheel 未注明源提交，无法确认包含修复）
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1567；https://github.com/flashserve/flash-linear-attention-npu/pull/1415；https://github.com/flashserve/flash-linear-attention-npu/pull/1416；https://github.com/flashserve/flash-linear-attention-npu/pull/1627
- **关联**：cross:INF-3147

### TRN-1188 `fla_chunkkda_fwd_bf16_stage_final_state_drift` ChunkKdaFwd 低精截断致FP32终态超差

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：算子/内核 / cann / ChunkKdaFwd 终态
- **原因行为**：A5 C64 V2 将 9 处阶段缓冲/接口张量强制截断为 BF16；V1 FP16 将 SCORE_T 强降 BF16 且多阶段低精写回 GM，均给 FP32 final_state 注入舍入误差。
- **影响对象**：KV状态；数值结果（静默错误）
- **影响详情**：C64 V2：509/1000 例 final_state 超差，MR 0.32964~0.97094、rel_L2 0.17%~0.44%；V1：94/1000 例超差，BF16 ofs=True 94/108 败，FP16 ID1007 MR 0.988334。
- **改进措施**：检测 在 Ascend 950PR 上用 fla_npu.ops.ascendc.chunk_kda_fwd 开启 output_final_state=True、非零载荷，分别跑 C64 V2（BF16/FP16）与 V1 arch35（BF16/FP16）多组 T/H/K=V=128 输入，逐槽与 CPU FP64 参考比对 final_state 的 matched_ratio/rel_L2，其余输出槽作对照。；修复 修复 PR https://github.com/flashserve/flash-linear-attention-npu/pull/1777（open，2026-12-26；A5 V1/C64 V2 终态改为按原始 K、V、beta 与 FP32 门控累加值单独递推，保留 FP32 final_state 精度；未合入/发布未核实）
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1570；https://github.com/flashserve/flash-linear-attention-npu/issues/1571；https://github.com/flashserve/flash-linear-attention-npu/pull/1777

### TRN-1191 `ops_transformer_ffnv2_msd_weight_offset_wrap` FFNV2 W8A16 MoE 专家权重偏移回绕

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / FFNV2 MSD 权重偏移
- **原因行为**：W8A16 MoE MSD 路径的 w1CoreOffset/w2CoreOffset 与相关 GM 偏移用 uint32，专家数大时 32 位回绕，专家 128 读到专家 0 的权重。
- **影响对象**：数值结果；隐状态；训练信号（静默错误）
- **影响详情**：Ascend 910B3、E=130、W8A16 MoE：修复前专家 128 输出与专家 0 相同（均 2.00），仅改第一/二层权重后分别得 6.00/10.00；E=4 对照正常；无报错。
- **改进措施**：检测 在 Ascend 910B3 上构造 E>128 的 FFNV2 W8A16 MoE，固定其余专家只修改专家 128 的 w1/w2，逐专家对比输出是否退化为专家 0，并检查 GM 偏移是否 64 位。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20817 （open，2026-12-27；权重偏移与 MSD 相关 GM 偏移改 uint64，910B3 E=130 验证；未合入/发布未核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9967；https://gitcode.com/cann/ops-transformer/merge_requests/20817
- **关联**：cross:INF-2899

### TRN-1192 `ops_transformer_chunk_kda_bf16_band_clamp` ChunkKdaFwd BF16 分带门控截断对角缩 1/64

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / chunk_kda_fwd prepare
- **原因行为**：Arch22 BF16 prepare 把 band 两侧因子各自 clamp 到 [-126,120] 再相乘；|g|>10.92 时上界截为 2^120、下界截为 2^-126，乘积固定 2^-6，真实值应为 1。
- **影响对象**：数值结果；隐状态；训练信号（静默错误）
- **影响详情**：910_93/A3 Arch22 BF16 C64/C128，use_gate_in_kernel=false 或 safe_gate=false、|g|>10.92 时 Aqk[0,0] 4.0→0.0625、行1/15→1.7578，Akk/attn_out/状态偏离且无报错。
- **改进措施**：检测 在 Ascend 910_93（A3）上用 Arch22 BF16 chunk_kda_fwd、K=V=128、C=64/128，设 use_gate_in_kernel=false 并令单 token gate 幅值超过 10.92，检查 Aqk 对角线是否从 4.0 缩到 0.0625，并与 FP32 参考及 FP16 分支对照。；修复 待定（#10468 open，2026-12-27；未见修复 PR；FP16 分支已改为在 FP32 中先算指数差，BF16 分支与 Arch35 同模式未改）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10468
- **关联**：cross:INF-3205

### TRN-1193 `mindspore_layernormgradgrad_fp16_half_accum_zero` MindSpore LayerNormGradGrad FP16 梯度归零停滞

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：算子/内核 / mindspore / AICPU LayerNormGradGrad
- **原因行为**：DT_FLOAT16 分支直接以 Eigen::half 做除法和累加：g_num>65504 时 static_cast<half>(g_num) 变 +inf，sum2~sum7 全 0；常规维度累加停滞。
- **影响对象**：梯度；模型权重；训练信号（静默错误）
- **影响详情**：Ascend 910B3、CANN 8.5.0.alpha002、g_num=65536 时 sum 全 0（应1.5）；g_num=4096 停在1.0（应1.5，误差>33%）；原生 __fp16 复现，算子无报错。
- **改进措施**：检测 在 Ascend 910B3 的 MindSpore AICPU 路径用 DT_FLOAT16 输入调用 LayerNormGradGrad，覆盖 g_num=256*256=65536 与 4096，逐元素对比 sum2~sum7 与 FP32 累加参考；检查是否有全 0 或停在 fp16 可表示步长。；修复 待定（#30024 open，2026-12-27；正文建议 DT_FLOAT16 内部用 float 累加 sum2~sum7，最后统一除以 float(g_num) 再写回 half；未见修复 PR）
- **来源**：https://atomgit.com/mindspore/mindspore/issues/30024

### TRN-1194 `ops_transformer_megamoe_eventid7_autosync_collision` MegaMoE 手动 EVENT_ID7 撞编译器保留槽

`故障` · `pending_audit` · `pretrain` · `documented` · `var` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / MegaMoE A3 dedup kernel
- **原因行为**：ccec 在 --cce-auto-sync=on 下保留 EVENT_ID7；核内又手发同号 SetFlag<MTE2_S>(EVENT_ID7)，令牌提前消费致 PIPE_S 读脏 UB。
- **影响对象**：数值结果；隐状态；训练信号（静默错误）
- **影响详情**：Ascend 910B4、CANN 9.2.1、--cce-auto-sync=on，N=100 最小核 100/100 读脏 UB（-999 vs 期望123）；仅将手动 EVENT_ID7 改 EVENT_ID5，318-word 二进制仅 1 字变化，0/100 读脏。
- **改进措施**：检测 在 Ascend 910B4/CANN 9.2.1 上用 --cce-auto-sync=on -mllvm -api-deps-filter 编译含手动 SetFlag<MTE2_S>(EVENT_ID7) 与后续大块 DataCopy/GetValue 的最小核，重复 N=100 检查 GetValue 是否读到 -999；对照改 EVENT_ID5 与 TPipe::AllocEventID。；修复 待定（#10471 open，2026-12-27；建议避开编译器保留的 EVENT_ID7 或改用 AllocEventID 分配；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10471
- **关联**：var:TRN-1183

### TRN-1195 `opsnn_fetch_eventid_alias_event0` AscendC FetchEventID 不占位致事件ID别名

`故障` · `pending_audit` · `shared` · `documented` · `var` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / TPipe FetchEventID 与7核函数
- **原因行为**：TPipe::FetchEventID 只读 sff0 首空闲位而不置 eventOccupy，同一流水线连续调用恒返回 EVENT_ID0；7 个核函数 17 组本应独立的 ping/pong 句柄静默别名，另有跨事件池错配。
- **影响对象**：数值结果；隐状态；训练信号（静默错误）
- **影响详情**：310P3/910A/910B4 连续两次 FetchEventID(MTE2_V) 均返回 [0,0]（AllocEventID 为 [0,1]）；涉及 add_rms_norm Fp32、renorm、inplace_apply_ada_max 等 7 核，多缓冲同步失效可错值，无报错。
- **改进措施**：检测 在 Ascend 310P3/910A/910B4 上编译最小 AscendC 核，连续两次 GetTPipePtr()->FetchEventID(HardEvent::MTE2_V) 回读返回值是否为 [0,0]，并对照 AllocEventID 的 [0,1]；再对列出 7 个核函数跑 racecheck 或双缓冲对比。；修复 待定（#13917 open，2026-12-27；建议改用 AllocEventID 并配套 ReleaseEventID，同时修正 ms_deform_attn_310p 的事件池；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13917
- **关联**：var:TRN-1183

### TRN-1198 `opsnn_embeddingbag_tail_v_mte3_sync_oob` EmbeddingBag 非对齐尾块缺同步越界污染

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / EmbeddingBag UBToGM 尾块
- **原因行为**：310P/910A 的 UBToGM 非 32B 对齐尾块先 Duplicate 清零，随后 SetAtomicAdd+DataCopy 缺 V_MTE3 同步；MTE3 读到未清零 UB 脏值并累加到相邻 GM 元素。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：310P3 CANN 8.3.RC1/9.2.5 92/100 越界污染相邻区间（368 元素 787 vs 10，max_oob_err=777）；910A/CANN 9.1.0 99/100；补 V_MTE3 后 0/100，有效区间 0 错。
- **改进措施**：检测 在 Ascend 310P3（CANN 8.3.RC1/9.2.5）与 910A（CANN 9.1.0）上编译最小 AscendC 核，保留 Duplicate(0,mask) 与 SetAtomicAdd+DataCopy 顺序，UB 尾通道预填 777.0、相邻 GM 置 10.0，N=100 检查相邻 GM 是否被污染；补 V_MTE3 对拍。；修复 待定（#13918 open，2026-12-27；建议在 Duplicate 后补 SetFlag/WaitFlag<HardEvent::V_MTE3>；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13918

### TRN-1199 `opsnn_lpnormv2_near_integer_p_template_offset` LpNormV2 近整数 p 错派整数模板致范数偏移

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：算子/内核 / cann / lp_norm_v2 arch35 tiling
- **原因行为**：arch35 Host 用 Isclose(p,1/2/3,1e-6) 把邻近整数的合法非整数 p 派到整数模板；p≈1/2 丢指数偏置改算 L1/L2，p≈3 混用 recp=1/p 与硬编码 |x|^3，破坏正齐次性。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：950PR、fp32 [16,256]、p=1.0000009：12915.5420 vs 参考 12915.4760（+70.83 ULP，rmseR=134.615）；[1,65536] 达 +108.89 ULP；p≈3 反向偏移；72 个合法 FP32 p 受影响，接口正常返回。
- **改进措施**：检测 在 Ascend 950PR/arch35 上用 fp32 输入（如 [16,256]、[8,4096]、[1,65536]）调用 aclnnNorm/aclnnLinalgVectorNorm，取 p 在 1/2/3 附近 1e-6 内的合法非整数值（如 1.0000009、2.0000018、3.0000027），与 FP64 CPU/GPU 参考比对 ULP 与 rmseR，并检查 p≈3 的正齐次性。；修复 待定（#13895 open，2026-12-27；建议仅精确 p==1/2/3 走整数特化，并修正 HandleP3 的 recp 与硬编码 |x|^3；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13895

## 编译器

### TRN-0016 `triton_autotune_rank_divergent_tiling` Triton autotune 使各 rank 归约 tiling 分叉

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-04 · 旧号 NUM.07

- **原因对象**：编译器 / megatron-lm / Triton autotune 配置与缓存
- **原因行为**：Triton autotune 按现场计时选 kernel config，计时噪声使各 rank 对同一 kernel 选出不同归约 tiling；deterministic-mode 下 autotune 缓存目录未共享，各节点各自调优。
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：无 NaN、无 crash、loss 正常；DP allreduce 平均的是不同累加序的结果，run 间与 rank 间 bit 级不复现，A/B 对照、bitwise resume、RL π_old 重算失效；实测 8-rank 中 22 个条目 13 个 winner 不一致。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6966
- **关联**：var:TRN-0012

### TRN-0036 `autotp_compile_drops_tp_collectives` AutoTP 编译 pass 不进检查点子图，漏插 TP collective

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-31 · 旧号 PAR.08

- **原因对象**：编译器 / deepspeed / AutoTP 图 pass 子图遍历
- **原因行为**：AutoTP 关掉 TP 层的模块级 collective 交由图 pass 补插，但该 pass 只遍历顶层图，不进入 activation checkpointing 提升出的子图，row-parallel 输出保持部分和。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：开梯度检查点 + autotp pass 时前向与梯度静默错误、exit 0，fullgraph=True 也无 graph break 或警告，插入可能只是部分的；2×H200 实测 HF Llama 0/14 collective 插入。禁用 dynamo 时同样无 collective。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8357

### TRN-0134 `training_kernel_sync_semantic_wrong_value` Triton 同步语义错误使训练 GEMM/attention 吃到有界错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 KER.03

- **原因对象**：编译器 / triton / MMA 同步范围与 inline_asm 副作用
- **原因行为**：Triton 合法 API 下同步范围错：MMA 未完成就读，或 inline_asm_elementwise 对复制元素多次执行副作用；Megatron 同型实例中 normalization 先于 FC1 参数同步 hook 读旧存储。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：训练 GEMM/attention 得到有界错值，无 crash、数字合理但错，像轻度 SDC；Megatron TP=1 开 distributed-optimizer 参数 gather 时，validation loss 有限、无 NaN、无 assert，只有确定性事件序回归测试抓得住。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6654

### TRN-0137 `torch_compile_float_kwarg_stale_constant` torch.compile 固化 float 标量致 SwiGLU 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-28 · 旧号 KER.06

- **原因对象**：编译器 / pytorch / torch.compile float 标量捕获
- **原因行为**：clamped_swiglu 经 torch.compile 后，float kwarg clamp_value 在 specialize_float=False 下被当作编译期常量，首个值固化进生成代码，传入新值仍执行旧 kernel。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：无 crash、无 NaN、无警告，SwiGLU 前向、反向输出系统性偏移、训练曲线照常；按层或按专家类型使用不同 clamp 值（如 Step-3.5-Flash、K-EXAONE-2.0）时，第二组层起全部用旧 clamp 值训练。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/6918；https://github.com/pytorch/pytorch/issues/194976；https://arxiv.org/abs/2606.19348

### TRN-0280 `triton_ascend_static_rnumel_miscompile` triton-ascend 常量特化 r-numel 致行 max 归约误编译

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：编译器 / triton / 归约轴长度编译期常量特化
- **原因行为**：归约轴长度 r0_numel 被作为 ASTSource 级编译期常量烧入，导致 fused softmax（行 max+exp+sum 归约）内核误编译。
- **影响对象**：数值结果（静默错误）
- **影响详情**：triton_experimental 后端 torch.compile 下 SDPA+attn_mask（fp16）约 97% 元素与 eager 不符，5/5 确定性复现；同内核同配置下，r0_numel 常量 96 烧入约 97% 错，运行时 i32 传参 mismatch=0/36864。
- **改进措施**：检测 编译前后数值对账（eager vs compiled）；ASTSource constants 是否含 r0_numel 可静态检查。；修复 本源未修（triton-ascend 内部出错 pass 未定位）。临时规避：torch_npu 侧去掉静态 r-tree numel 的常量注入（codeg/triton.py），令 r0_numel 回到运行时 i32 传参，放弃 R0_BLOCK==rnumel 时消 r0_mask 边界检查的编译期收益，本源修复后应撤除。同文件 rsplit 组合核 constants:{r0_numel: total_cores} 疑似同型风险。
- **来源**：https://github.com/triton-lang/triton-ascend/issues/2531；https://gitcode.com/Ascend/pytorch/issues/5366
- **关联**：cross:INF-1375

### TRN-0281 `inductor_mod_eliminate_noncontig_reduction` torch_npu Inductor 取模消除错致非连续归约错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：编译器 / torch_npu / eliminate_modular 取模消除
- **原因行为**：eliminate_modular 处理乘积时只用其中一个变量的长度判断取模是否多余：对 (7*r)%7 按 5%7==5 误判可消除，化简为 7*r（实际恒为 0），小归约展开后第一列 load 地址错误。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Inductor default 后端、shape[5,7]/stride[14,1] 非连续输入小归约（unroll_reductions_threshold=8）：amax 期望 62 实得 84、amin 同错；地址错非浮点误差，Triton 源码中地址已错。
- **改进措施**：检测 非连续输入下编译前后 amax/amin 对账；生成 Triton 源码检查首列地址表达式。；修复 待定（issue open，2026-10-08；修复方向：coeff*(numel-1)<divisor*modulus 才消除并返回 FloorDiv，多变量/负系数/未知范围保留原式）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5295

### TRN-0287 `trl_torch_compile_chunked_loss_zero` trl torch<2.11 编译 chunked loss 全程 0

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：编译器 / trl / Inductor 变异张量分析失败
- **原因行为**：#7600 把 kernel 标量参数 cast 成 fp32；torch<2.11 的 Inductor 以 constexpr/float 追踪无 .to() 可调→分析抛异常→按全变异假设生成错误图。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：SFT/蒸馏等用 chunked logprob/divergence kernel 的训练在 torch<2.11 + torch_compile=True 下：无报错、loss 恒 0.0、grad_norm 恒 nan；不编译时 loss 约 10.7。CI 因用新 torch 不覆盖。
- **改进措施**：检测 torch<2.11 + torch_compile=True 且用 chunked loss kernel 时，第 1 步即查 loss 是否 0.0、grad_norm 是否 nan；kernel 测试 TestChunkedLogProbFunction::test_torch_compile 在 2.6–2.10 均失败可作回归探针。；修复 kernel 侧 #7600 的 fp32 cast 引入此不兼容；torch 2.11 起分析器支持 scalar .to() 后测试通过（issue 已 closed；修复落地状态未逐 commit 核实，未确认是否单独 backport）
- **来源**：https://github.com/huggingface/trl/issues/7687；https://github.com/huggingface/trl/pull/7600

### TRN-0288 `torchair_autotune_dlclose_icache_stale` torchair autotune dlclose 致 icache 不一致

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：编译器 / cann / release 即时 dlclose
- **原因行为**：autotune 选优后对落选 kernel .so 立即 dlclose 释放 HBM 代码段；落选 kernel 已执行、device 代码在 icache，芯片无一致性校验，地址被复用后 HBM 与 icache 代码不一致。
- **影响对象**：数值结果；可用性/进度（不可复现）
- **影响详情**：偶发精度异常或 aic error：同一输入同一 kernel 时对时错，或直接 aic error 退出；取决于 dlclose 后该地址是否被复用。
- **改进措施**：检测 autotune 后偶发精度异常/aic error 且关 autotune 即消失时怀疑此机制；对比固定 kernel（关 autotune）输出。；修复 修复已合入：MR !3844（master）与 !3845（26.2.0 分支）均 merged——release() 将落选句柄登记进 retired_kernel_handles 延迟到进程退出统一 dlclose，选优语义不变。issue #868 已 closed。https://gitcode.com/Ascend/torchair/merge_requests/3844
- **来源**：https://gitcode.com/Ascend/torchair/issues/868；https://gitcode.com/Ascend/torchair/merge_requests/3844；https://gitcode.com/Ascend/torchair/merge_requests/3845
- **关联**：cross:INF-1399

### TRN-0385 `torchair_cache_compile_pass_state_digest_collision` torchair cache_compile 忽略自定义 pass 状态复用旧图

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：编译器 / torch_npu / cache_compile code digest
- **原因行为**：_get_code_digest 只哈希反汇编指令：捕获值/默认参/partial 绑定不同的 pass 产生相同 digest（partial 可 dis 为空、全部变体折叠成空文本 MD5），改 pass 行为后命中旧缓存图
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：NPU 上用 torch.compile + cache_compile 缓存编译自定义 post-grad pass 时，改 pass 行为（如调整捕获的偏移量）后重新编译不报错，实际复用先前编译的图而非应用新 pass，训练图静默用旧逻辑；只有清缓存或改函数体指令才恢复，改绑定状态无效。
- **改进措施**：检测 改 pass 绑定状态后断言 cache miss；对关键 pass 输出做图 hash 抽查；修复 修复 MR https://gitcode.com/Ascend/torchair/merge_requests/3886（open，2026-10-22）：digest 纳入闭包 cells、defaults、partial 绑定、实例状态；探针红转绿，回归覆盖 closure/default/partial/callable；NPU 端到端编译未跑
- **来源**：https://gitcode.com/Ascend/torchair/issues/890；https://gitcode.com/Ascend/torchair/merge_requests/3886

### TRN-0396 `triton_ascend_num_stages_loop_carried_store_misched_training` triton-ascend num_stages>1 携带态存储错调度（训练侧）

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：编译器 / triton / 软件流水携带态存储调度
- **原因行为**：带 loop-carried 值且循环体内 store 的 kernel 在 num_stages>1 软件流水下被错调度：in-loop store 读到陈旧流水级，kernel 跑完并返回看似合理的错数——非崩溃非编译错误。
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：Mamba-2 SSD 状态传递 kernel（fwd/bwd 同模式）约 25%~46% 新起进程输出 bit 级一致错值；固定 num_stages=1 全部消失（16/16 PASS，梯度 bit 一致）；进程内稳定、跨进程翻转。
- **改进措施**：检测 多进程重跑对比输出 bit 一致性；对携带态 kernel 固定 num_stages=1 做 A/B。；修复 待定（issue open，3.6.0+dev20260921 与 3.2.2 均复现；规避：相关 config 固定 num_stages=1）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/2662
- **关联**：cross:INF-1769

### TRN-0398 `pytorch_npu_inductor_reduction_mask_bias_grad_axis_flatten` NPU Inductor 归约 mask 缺失污染 bias 梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：编译器 / torch_npu / Inductor 归约 mask/layout
- **原因行为**：GPT2/BERT 派生归约实际长度 768、tile 扩展到 1024，越界值置零后减均值、平方仍使无效 lane 非零污染归约；BERT 反向 bias 梯度的轴压平把应保留的输出轴一并归约。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：NPU 上用 torch.compile(backend=inductor) 训练 GPT2/BERT 时，均值、方差、bias 梯度等归约被 padding lane 非零中间值污染，或 bias 梯度按错误轴归约致维度语义丢失；训练不报错、loss 可能只轻微偏离，需 eager 对照才见差异。
- **改进措施**：检测 编译前后 amax/amin/bias-grad 与 eager 对账；dump Triton 源码检查归约 mask 处理。；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/48448（merged 2026-10-23）：保留不能证明恒真的轴 mask 并在融合表达式计算后选择归约单位元；多轴 reduction 只压平 reduction axes；负索引/Load 生存期/tiling 搜索/符号 group 匹配/stride 证明/range 拆分拒绝协议共八类修复（issue !48387 关联）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5625；https://gitcode.com/Ascend/pytorch/pull/48448；https://gitcode.com/Ascend/pytorch/issues/6509
- **关联**：cross:INF-2198

### TRN-0401 `triton_ascend_onehot_gather_fold_masked_max_wrong_value` triton-ascend one-hot gather 折叠错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：编译器 / triton / FoldOneHotGather pass
- **原因行为**：masked max-with-index 归约后的 one-hot gather 被折叠为被 mask 的最大值本身，尽管 gather 求和的是原始未 mask logits：pass 匹配接受了含 logits 的分支。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：最小复现（单 NPU）：每行 logits 为 -(arange(32)+3)、列 1 被 mask，argmax 选列 1，one-hot 回取原始 logits 应得 -4，实际输出 0.0（被 mask 的最大值）；错值静默进前向与梯度。
- **改进措施**：检测 该模式（masked argmax + one-hot gather 回原始 logits）编译前后对拍；检查生成 TTGIR 中 FoldOneHotGather 变换。；修复 待定（issue open 2026-10-15，源码定位至 third_party/ascend/lib/TritonToLinalg/ArgMinMaxConverter.cpp）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/2585

### TRN-0413 `ascend_npu_inductor_pixel_shuffle_dynamic_reduction` Ascend Inductor pixel_shuffle 索引与动态归约漏算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：编译器 / torch_npu / torch_npu Inductor 索引拆轴与
- **原因行为**：channels-last pixel_shuffle 拆轴用相对 divisor 做根坐标查找并错误复用旧坐标，宽度索引取模被消去；动态 persistent 归约用首次输入尺寸 hint 选块，归约长 31→33 后仍用 32 块漏算有
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：torch.compile 下 channels-last pixel_shuffle 输出与参考不一致（原用例 54758/73728 超差，最大绝对差约 3.9）；dynamic=True 归约输入尺寸跨 32 边界时漏算元素。训练前后向经该图时数值静默错误。
- **改进措施**：检测 test_pixel_shuffle_channels_last_npu 与 test_dynamic_persistent_reductions 回归（31×127/32×128/33×129 与 CPU 对比）。；修复 修复 MR https://gitcode.com/Ascend/pytorch/pull/48472 （open，未合入；拆轴改用根坐标 divisor、复用上游 _get_persistent_RBLOCK 按上界选块，未核实发布版本）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5632；https://gitcode.com/Ascend/pytorch/pull/48472
- **关联**：cross:INF-2159

### TRN-0452 `concat_to_concatd_tree_default_desc` ConcatToConcatD 拆树中间节点默认 desc 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：编译器 / cann / ConcatToConcatD 融合 pass
- **原因行为**：输入数超 kMaxConcatDInputs(512) 时拆成多级 ConcatD 树，除顶层外中间层节点没有任何手动 desc 处理，保留 ES 默认 desc（dtype FLOAT、空 shape）下发真机，静默计算错误。
- **影响对象**：数值结果（静默错误）
- **影响详情**：输入数 >512 的 Concat/ConcatV2 图经自动融合后真机输出错误且无报错；训练图模式与推理图模式同路径，影响超宽拼接图（如超长专家列表拼接）。
- **改进措施**：检测 对 >512 输入 Concat 图做端到端 golden 对拍；检查融合后中间节点 desc；修复 待定（issue closed，未见关联修复 MR，落地版本未核实）
- **来源**：https://gitcode.com/cann/ops-math/issues/3974
- **关联**：cross:INF-2206

### TRN-0478 `torchair_cat_fusion_axis_size_mismatch` torchair Cat 融合跳过逐维 size 检查致错误融合

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：编译器 / torch_npu / torchair concat 融合 pass
- **原因行为**：concat 融合组跳过同秩节点与公共轴的逐维 size 检查，公共轴相同但其他轴 size 不一致的同秩节点仍可能按位置绑定轴被融合。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torchair 图模式下含 Cat 的模型，当同秩节点公共轴相同但其他轴 size 不一致时被错误融合，输出数值与 eager 不一致且无报错；等尺寸节点不受影响。issue 截图显示不同轴被融到一起。
- **改进措施**：检测 图模式 vs eager 输出对照；融合组节点逐维 size 审计；修复 修复 PR https://gitcode.com/Ascend/torchair/merge_requests/3906（open，2026-10-27）——补齐已有校验：同秩节点逐维 size 不一致时拒绝融合；补静态/动态轴不匹配回归用例
- **来源**：https://gitcode.com/Ascend/torchair/issues/902；https://gitcode.com/Ascend/torchair/merge_requests/3906

### TRN-0484 `torchair_atan2_swapped_args` torchair atan2 lowering x/y 入参顺序互换

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：编译器 / torch_npu / torchair ASCIR atan2 lo。
- **原因行为**：torchair 图模式下 atan2 的 x 与 y 入参顺序不正确：AF.atan2(x,y) 结果等于 EAGER.atan2(y,x)；512 点对照匹配 atan2(x,y) 512/512（即互换）
- **影响对象**：数值结果（静默错误）
- **影响详情**：图模式 atan2 输出系统性等于交换参数的真值：除 y==x 对角线（64/512）外全错，无报错；eager 正常。
- **改进措施**：检测 图模式 vs eager 的 atan2 输出对照（非对角线输入）；修复 已修复：https://gitcode.com/Ascend/torchair/merge_requests/3905（merged，fix atan2 input order for ASCIR）；issue #901 closed
- **来源**：https://gitcode.com/Ascend/torchair/issues/901；https://gitcode.com/Ascend/torchair/merge_requests/3905

### TRN-0485 `ge_hostcpu_const_fold_desc_attr_loss` GE HostCPU 常量折叠丢失输出描述符属性

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：编译器 / cann / GE HostCPU 常量折叠
- **原因行为**：HostCPU 自定义算子常量折叠的输出从 gert::Tensor 转回 GeTensor 时重建描述符，丢失 shape_range、origin_shape_range 等 GE 属性
- **影响对象**：数值结果（静默错误）
- **影响详情**：GE 图模式训练中，HostCPU 自定义算子常量折叠后，下游 MirrorPad 等算子的动态 shape 范围可能在重推导时退化；无显式报错，表现为特定输入形状下结果错或后续 shape 校验异常。
- **改进措施**：检测 含 HostCPU 常量折叠 + 动态 shape 算子的图与关闭常量折叠对照；修复 已修复：https://gitcode.com/cann/ge/merge_requests/5608（merged，2026-10-27）——以节点原 output desc 为基础仅覆盖 gert 返回的 shape/origin_shape/dtype/format/placement，保留范围与扩展属性；补 bottom 多输出 UT
- **来源**：https://gitcode.com/cann/ge/merge_requests/5608

### TRN-0530 `triton_ascend_noop_permute_ub_overflow` triton-ascend 空 permute UB 溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：编译器 / triton / getTransposedValue 降级
- **原因行为**：tl.permute 无条件降为 linalg.transpose，只移动 size-1 维的空排列被当真转置 bufferize，NZ 分形布局放大 UB 8 倍触发编译期 ub overflow
- **影响对象**：可用性/进度（报错）
- **影响详情**：特定 reshape/permute 组合（size-1 维移动）在 Ascend 上编译期报 ub overflow 而无法运行（上游 #1640 载体）；GPU 语义等价路径无此问题
- **改进措施**：检测 编译期 ub overflow 报错自带定位；修复 修复 PR https://github.com/triton-lang/triton-ascend/pull/2848（open）：getTransposedValue 检测空排列降为 tensor.collapse_shape+expand_shape 纯 reshape
- **来源**：https://github.com/triton-lang/triton-ascend/pull/2848；https://github.com/triton-lang/triton-ascend/issues/1640

### TRN-0601 `torchnpu_inductor_static_full_reduction_grid_split` NPU Inductor 静态完整归约误选 grid split 重复归约

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：编译器 / cann / SplitTiling 轴选择
- **原因行为**：静态完整归约在 fallback 中仍把归约轴选为 grid split；生成内核无 program_id 分区、无跨 program 合并，多 program 重复处理同一数据；归一化 epilogue 复用输入缓冲产生竞争
- **影响对象**：数值结果（静默错误）
- **影响详情**：NPU 上 torch.compile(inductor, dynamic=False) 编译归一化模式时，4 个静态形状 (1,)/(1536,)/(32768,)/(7,1024) 的 split_axis==[] 断言在静态路径失败，数值对照失败；修复后多长度×多种子 9/9 对照通过。
- **改进措施**：检测 静态完整归约的 compiled vs eager 数值对照（多长度多种子）；调度层断言 split_axis==[]；修复 修复 MR https://gitcode.com/Ascend/pytorch/pull/48919（open）：完整归约保护从动态尺寸扩展到所有完整归约 + test/_inductor/test_full_reduction_split.py 回归
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5816；https://gitcode.com/Ascend/pytorch/pull/48919

### TRN-0616 `pytorch_npu_collective_fallback_buffer_reuse` NPU Inductor 通信 fallback 注册覆盖致复用改写在途数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-05

- **原因对象**：编译器 / torch_npu / 通信 fallback 注册覆盖
- **原因行为**：后端激活时批量注册的通用 fallback 覆盖 _c10d_functional 通信/等待 lowering，IR 丢失通信依赖与缓冲区生命周期，内存复用让第二次通信覆写在途的第一次通信结果。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：TP 分布式 cross-entropy 等 8 类 functional collective 编译图下数值静默错：双卡 zero-logits CE 均值 2055.6 正确约 7.62；关闭 buffer_reuse 掩盖问题。
- **改进措施**：检测 编译前后对拍分布式 log-prob 期望值（-log(local_vocab×world_size)）；8 类 functional collective 生命周期回归（torch_npu test_collective_wait_lifetime.py）。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/48875（open，未发布）；产品侧跟踪 torchtitan-ascend #19、适配 !85。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5859；https://gitcode.com/Ascend/pytorch/merge_requests/48875；https://gitcode.com/Ascend/torchtitan-ascend/issues/19；https://gitcode.com/Ascend/pytorch/issues/6308

### TRN-0617 `torchair_addmm_split_bias_rounding_loss` TorchAir AddMM 拆分丢 bias 低精度舍入边界

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：编译器 / torchair / AddMM lowering 拆分
- **原因行为**：二维逐元素 bias 的 aten.addmm 被 lowering 拆成 MatMul+Add，bias 生产者 Mul 内联进 FP32 Add epilogue 丢失原 BF16/FP16 输出的舍入边界，融合后逐元素偏离融合前。
- **影响对象**：数值结果（静默错误）
- **影响详情**：BF16 五轮矩阵多项式图首轮 200252/1048576 元素不同、最大绝对差 3.05e-5，五轮更新放大，完整输出 83 判据回归失败；恢复 10 处 bias 舍入即逐位一致。
- **改进措施**：检测 MM 融合开关 A/B 对拍完整网络输出（uint8 逐字节）；保留片段级真实中间输入回放。；修复 修复载体：master https://gitcode.com/Ascend/torchair/merge_requests/3969 与 26.2.0 https://gitcode.com/Ascend/torchair/merge_requests/3950 均已 merged（2026-12-18），#939 closed；发布版本与端到端验证未核实
- **来源**：https://gitcode.com/Ascend/torchair/issues/939；https://gitcode.com/Ascend/torchair/merge_requests/3950
- **关联**：var:TRN-0280；cross:INF-2396

### TRN-0623 `pytorch_npu_rsplit_outer_double_count` NPU Inductor rsplit 重写越界重复计数静默错值

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：编译器 / torch_npu / rsplit_outer 文本重写
- **原因行为**：自研 rsplit 对已生成 partial body 文本改写重绕 ragged-tail mask；extent 与 tile 对齐时 mask 已折叠为常量，重绕循环边界使每 core 最后 tile 越入下一 core 切片。
- **影响对象**：数值结果（静默错误）
- **影响详情**：ragged 归约重复计数+越过张量末尾读：定算例结果 1.03125=33/32（正确 1.0），编译期运行期均无报错；默认 rsplit_outer=True 时开启。
- **改进措施**：检测 ragged 归约（如 14866848 元素、split 182 非整除）compile vs eager 对拍 sum/mean；holey 行归约对照。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49015（open）：rsplit_outer 默认 True→False，删除强制 split_reductions=False 恢复上游默认；开关保留可回切。未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/merge_requests/49015；https://gitcode.com/Ascend/pytorch/issues/5520
- **关联**：var:TRN-0280

### TRN-0624 `triton_ascend_i64_i32_floor_divide_zero` triton-ascend 混合整数除法正数静默返 0

`故障` · `active` · `shared` · `speculative` · `var` · 发现 2026-11-05

- **原因对象**：编译器 / triton-ascend / i64//i32 整数除法编译
- **原因行为**：triton-ascend 对 i64//i32 混合整数除法误编译：正数操作数静默返回 0（7//3→0），编译期不报错、运行期才暴露数值错误。
- **影响对象**：数值结果（静默错误）
- **影响详情**：正数整除结果全为 0，索引/掩码/分桶等整数逻辑静默错；AOTI/cpp_wrapper 的 triton_experimental 后端场景被 torch_npu 路由规避。
- **改进措施**：检测 整数 floor_divide 边界单测（7//3、SymInt/sympy 整型除数）；host 契约 UT 验证整数路径走 ATen 回退。；修复 规避 PR https://gitcode.com/Ascend/pytorch/merge_requests/49022（open）：triton_experimental lowering.py 整数 floor_divide 与 div(floor) 整体回退 ATen/aclnn，浮点保持 triton 融合；牺牲整数除法融合机会换正确性。triton-ascend 侧根因未定位。未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/merge_requests/49022；https://gitcode.com/Ascend/pytorch/issues/5467
- **关联**：var:TRN-0280

### TRN-0626 `pytorch_npu_inductor_softmax_nan_argmax_mismatch` NPU Inductor max/argmax NaN 语义与 eager 不符

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：编译器 / torch_npu / triton_helpers _extremum
- **原因行为**：_extremum 用 tl.min 实现且 vendor 绑定缺 propagate_nan，NaN 不传播；max/min_with_index 掩码缺 value!=value，NaN 行索引与 eager 错位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：含 NaN 输入的编译图 max/min/argmax/argmin 与 eager 结果不一致（NaN 丢失/索引错行）；online softmax 循环形态另静默回落两遍形式（数值近似对、机制失效）。
- **改进措施**：检测 NaN/±inf 传播用例对拍 eager（75 项 test_online_softmax_npu.py 套件）。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49041（open）：_extremum 改 -tl.max(-value) 等价传播 NaN、掩码补 value!=value、补 online_softmax_reduce 循环携带分支（default 后端 73 PASS/0 FAIL/2 已知 ERROR）。未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/merge_requests/49041；https://gitcode.com/Ascend/pytorch/issues/5755
- **关联**：var:TRN-0280

### TRN-0627 `pytorch_npu_index_kernel_seed_offset_constexpr_missing` Index 路径静态 1 参数缺常量绑定回退慢核

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-05

- **原因对象**：编译器 / torch_npu / NPUIndexTritonKernel 签名
- **原因行为**：codegen_kernel 生成 signature 后未为静态等于 1 的 SizeArg 补常量值：参数标记 constexpr 但 constants 无对应值，Index checker TTIR 生成失败。
- **影响对象**：性能/资源（性能退化）
- **影响详情**：异常被吞后静默回落 no-linear 备用 kernel：Electra 首层 attention 16.79ms→0.97ms 差 17 倍，整步 kernel 时长多 15ms；无报错。
- **改进措施**：检测 检查生成 kernel 名（no-linear fallback 形态）与 kernel duration；回归 test_index_triton_constants.py（seed offset=0/1/2）。；修复 修复 commit 20c8be63（issue 记录，修复分支）：equal_1_arg_indices(signature) 找静态 1 SizeArg 并设 constants=1；方法级回放 3 项失败→修复后 3 项通过。合入状态未核实。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5855

### TRN-0638 `pytorch_npu_inductor_dynamic_sum_first_numel` NPU Inductor dynamic 归约长度固化首次值，变长输入静默算错

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：编译器 / torch_npu / NPUIndexTritonKernel 范围树
- **原因行为**：initialize_range_tree 把首次编译时归约轴具体长度写回 numels 并作为 kernel 调用参数，后续变长输入仍传首次长度。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.compile(dynamic=True) 下同一编译函数首次输入 4096、后续 2048 时 sum 结果为 8386560（应为 2096128），n=512 时得 4208640，全程无异常；现场全局关闭 torch.compile 规避。
- **改进措施**：检测 同一编译函数多长度输入与 eager 对拍（4096/1024/2048/4096/512 序列即可 3/5 错）。；修复 待定：issue open（2026-11-06），未见修复 MR。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5930
- **关联**：var:TRN-0280；cross:INF-2426

### TRN-0639 `pytorch_npu_inductor_argmax_nan_index` NPU Inductor argmax/argmin 全 NaN 归约索引错误

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：编译器 / torch_npu / triton_helpers 极值/索引归约
- **原因行为**：浮点极值归约未传播 NaN（tl.max/min 无 propagate_nan），索引阶段只按 value==extremum 匹配而 NaN!=NaN 恒假，索引匹配全败后返回填充用最大索引。
- **影响对象**：数值结果（静默错误）
- **影响详情**：32×32 输入含全 NaN 列时 argmax/argmin 编译结果返回索引 31（eager 为 0），2/32 索引不一致；无报错。训练图出现 NaN 后依赖 argmax/argmin 的路径（异常检测、指标、采样）与 eager 分叉。
- **改进措施**：检测 含 NaN 输入的 argmax/argmin 编译 vs eager 对拍（test_argmax_argmin_with_nan_npu 原节点）。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49185（open，未合入）：极值阶段改 arith.maximumf/minimumf 原生 NaN 传播，索引阶段补「输入与极值均为 NaN」匹配并选最低索引；初版上游比较器在 910B 编译路径报 LLVM ERROR 已修订。发布未核实。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5924；https://gitcode.com/Ascend/pytorch/merge_requests/49185
- **关联**：var:TRN-0626；cross:INF-2427

### TRN-0647 `opsnn_matmul_fusion_pass_arch_type_gate` matmul 融合 pass 真机 950 平台判断失效

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：编译器 / cann / 融合 pass 平台判断 arch_type
- **原因行为**：平台门控读 soc_info.arch_type，真机 950 ini 无该字段，比较恒 false，3510 系列被误判不支持。
- **影响对象**：性能/资源（性能退化）
- **影响详情**：真机 950 上 FusedMatMul 融合/PostCube 派发不走、量化类 infershape 判断与 anti_quant/transpose 融合门控失效——优化静默不生效，数值不受损。
- **改进措施**：检测 融合日志（FusedMatMul 命中计数）与预期平台对照；直接断点 IsNpuArch3510Series 返回值。；修复 修复方案（issue 正文）：平台判断改用运行时 API aclplatformGetDeviceInfo(ACL_PLATFORM_NPU_ARCH) 取 arch 字符串 atoi 比较，配 UT stub；关联修复 MR 见 issue（状态未在批次快照核实）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8308

### TRN-0652 `pytorch_npu_static_launcher_a5_repeat_inplace` static launcher A5 重复执行 in-place kernel

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：编译器 / torch_npu / static launcher 派发
- **原因行为**：static Triton launcher（!45989）在 A5 one-program-per-tile 形态下 grid/参数处理不正确，in-place pointwise kernel 被重复执行。
- **影响对象**：数值结果（静默错误）
- **影响详情**：triton_experimental 后端 mm_div 被多次缩放：max_abs 5.7~6.0（应 ~1e-6），128 起错 55%、512 时 91.6%；AlbertForMaskedLM(train) logits 偏 1.56；关 launcher 立即正确。
- **改进措施**：检测 ic.use_static_triton_launcher=False 的 A/B 对拍；in-place kernel 输出按 0.125 幂次缩放是该缺陷签名（compiled/raw≈0.125^n）。；修复 规避已验证：torch._inductor.config.use_static_triton_launcher=False（最小复现与真实模型均恢复 1e-6 量级）；上游修复未见（issue open 2026-11-06）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5920
- **关联**：var:TRN-0280；cross:INF-2430

### TRN-0653 `triton_experimental_rsplit_tail_mask_lost` triton_experimental 分核归约尾块 mask 丢失求和错

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-08

- **原因对象**：编译器 / torch_npu / 分核归约代码生成
- **原因行为**：全局 numel 整除 block 但 ceil(numel/核数) 不整除时，load 阶段尾块 mask 已被删；分核改写只换循环边界无法恢复，跨分片重复读+末片越界；多轴改写不匹配仍生成 workspace combine 输出错。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.compile 下普通大尺寸 sum 实测 1048576.0 得 3625399.0（偏差 3.5 倍）、外轴 sum 4/4 元素错；无报错，仅数值对账可见。
- **改进措施**：检测 编译结果与 eager 对账（sum/softmax 后求和定点检查）；watch 分核 rsplit 候选的尾块 mask 保留。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49242（open 2026-11-07）：load 生成前识别分核候选保留 reduction mask、partial-body 改写限定单未映射归约轴；修复后 G02 20 方法/24 参数化实例 + 28 项专项回归全 PASS（910B3 实测）。未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5938；https://gitcode.com/Ascend/pytorch/merge_requests/49242；https://gitcode.com/Ascend/pytorch/issues/6570；https://gitcode.com/Ascend/pytorch/issues/6337
- **关联**：var:TRN-0280；cross:INF-2450

### TRN-0654 `pad_lane_divf_nan_grad` pad-lane 格缺除法族传播反向梯度 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：编译器 / torch_npu / pad-lane 抽象格
- **原因行为**：_pad_transform 未覆盖除法族：truediv 落默认规则「全操作数 finite→结果 finite」，掩码外 lane 以 0.0 填充、1/0=inf 被误判 finite，累加器守卫被错删，0*inf=NaN 入累加器。
- **影响对象**：梯度；数值结果（数值异常）
- **影响详情**：同进程序列下 (5,)÷rank-0 样本反向对 rank-0 除子的标量梯度为 NaN；单样本单独运行通过、跨进程复现率约 50%（autotune 决定），状态依赖不稳定失败。
- **改进措施**：检测 同批样本逐样本重放 + 对除子梯度 NaN 断言；R0_BLOCK 候选固定复现（R0_BLOCK=1 正确、2/4/8/16/32 全 NaN 可实证）。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49252 本批次快照 2026-11-09T13:44Z 已 merged（发布版本未核实）；修复内容：lattice 补除法族一律 _PAD_TOP，fill 求解器可为除子选 other=-inf，冷/热混合多轮全过（910B3/CANN 9.1.0 实测）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5943；https://gitcode.com/Ascend/pytorch/merge_requests/49252
- **关联**：cross:INF-2454

### TRN-0655 `triton_experimental_slice_scatter_out_of_slice_write` triton_experimental slice_scatter 误写片外数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：编译器 / torch_npu / slice_scatter 融合改写
- **原因行为**：slice_scatter 融合的 masked load/select 形式在负偏移钳制后丢失未选中前缀，切片外元素被静默写成 0（0.5 变 0，而非源值 -3）；嵌套区域运行时输入写回重复修改 x[1:5] 时误改切片外 x[0]。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.slice_scatter(x, src, 0, 1, 5) 编译执行把 x[0] 的 0.5 写成 0（eager 保留）；无报错，输入侧数据被静默改坏。
- **改进措施**：检测 slice_scatter 结果与 eager 对账；嵌套区域用例对输入写回前后快照比对。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49255（open 2026-11-07）：先物化输入副本再向视图写入 src，保留切片外数据与原输入；正/负边界、步长、空切片、非连续输入、来源别名 2 项 NPU 测试通过。未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5946；https://gitcode.com/Ascend/pytorch/merge_requests/49255
- **关联**：cross:INF-2453

### TRN-0662 `triton_ascend_precise_divf_downgrade_vdiv` triton-ascend precise_divf 降级 vdiv 边界整值错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：编译器 / triton / PreciseDivConverter
- **原因行为**：PreciseDivConverter 把 tt.precise_divf（IEEE RN 除法）改写为普通 arith.divf，A5 后端只能发射 vdiv（至多 1 ulp），整数边界处误差经 trunc/floor 改变结果。
- **影响对象**：数值结果（静默错误）
- **影响详情**：0x3ff2b021/0.001 精确值 1895.9998779296875，vdiv 得 1896.0 → trunc 1896（参考 1895）；flag_gems test_div.py -k trunc 6 failed；边界样本+1Mi 随机 21818 个商中 14 个错。
- **改进措施**：检测 div_rn 结果与 CPU 对账（整数边界样本）；flag_gems test_div trunc 子集可复现。；修复 修复 PR https://github.com/triton-lang/triton-ascend/pull/3033（open 2026-11-07）：TritonToHFusion 把 precise divide 转到 hivm VDivOp isHP（divfhp）高精度路径，f32 张量+寄存器目标生效；修复后 6 failed→132 passed、14/21818→0。未合。
- **来源**：https://github.com/triton-lang/triton-ascend/pull/3033
- **关联**：cross:INF-2847

### TRN-0674 `te_welford_epilogue_unmasked_mean_var` TE 后端 Welford epilogue 无掩码 mean/var 损坏

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：编译器 / torch_npu / Welford epilogue 代码生成
- **原因行为**：归约循环内 load 带掩码（正确），epilogue 读 weight/bias 与 store 均无掩码；wrapper 的 R0_BLOCK_HINT 被当候选补充而非硬约束
- **影响对象**：数值结果（静默错误）
- **影响详情**：layer_norm mean/var 86.5% 元素失配、最大绝对差 23074，lane 8..63 散写破坏相邻行；R0_BLOCK=8 时 0 失配
- **改进措施**：检测 TE 后端 layer_norm/归约 epilogue 与 eager 对账；watch autotuner 选大 R0_BLOCK 的用例；修复 待定（issue 给出修复方向未实施：epilogue 补掩码或将 R0_BLOCK_HINT 作硬约束；TE codegen 为物理隔离 fork）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5954
- **关联**：var:TRN-0653；cross:INF-2460

### TRN-0679 `torchair_fa_pse_silently_dropped` torchair FA converter 静默丢弃 pse 偏移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：编译器 / torchair / FA converter pse 转发
- **原因行为**：前向与反向接口均接收 pse，但 GE 调用分别无条件使用 real_shift=None 与 pse_shift=None，构图成功而偏移被静默丢弃
- **影响对象**：数值结果（静默错误）
- **影响详情**：带 ALiBi 等位置偏移的请求被转换为无偏移的图，attention 结果系统性错位；无报错
- **改进措施**：检测 mock ge.FlashAttentionScore 断言 pse 关键字非 None；对带 pse 用例与 eager 对账；修复 修复 PR https://gitcode.com/Ascend/torchair/merge_requests/3972（open，未发布）：把原 pse 直接传到两个 GE 输入
- **来源**：https://gitcode.com/Ascend/torchair/issues/951；https://gitcode.com/Ascend/torchair/merge_requests/3972

### TRN-0689 `npu_inductor_flatten_unknown_axis_candidate` inductor 未知符号轴进 flatten 候选表

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：编译器 / torch_npu / flatten 候选轴注册
- **原因行为**：FloorDiv 分支在查询轴注册表前调 init_new_vars，未知符号虽被跳过但返回值遗留 {size_only:{4:[None,None]}}；ModularIndexing 纯符号分支直接插入未知轴
- **影响对象**：数值结果（静默错误）
- **影响详情**：后续 flatten/rebuild 处理没有 range-tree node 的符号，索引分析状态被污染（本层复现为注册表残留；端到端数值影响未验证）
- **改进措施**：检测 对 detect_flattened_dims 输入含未注册符号的 FloorDiv/ModularIndexing 断言返回空；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49261（open，未发布）：确认轴存在后才添加 flatten 候选
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5950；https://gitcode.com/Ascend/pytorch/merge_requests/49261

### TRN-0690 `torch_npu_rsplit_multiaxis_reduction_48x` torch_npu 编译含 dim0 多轴归约输出为正确值 48 倍

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：编译器 / torch_npu / inductor rsplit 部分和改写
- **原因行为**：rsplit partial 循环改写只匹配扁平单层 r 循环，遇 promoted r-tree 嵌套双层循环零匹配静默跳过，lo/hi 切片悬空，每核各算全量部分和再被 combine 加总
- **影响对象**：数值结果（静默错误）
- **影响详情**：归约轴含 dim 0 且 ≥2 轴的 torch.compile 归约输出恰为正确值×48（910B4 向量核数），无异常无告警；不含 dim 0 正确
- **改进措施**：检测 编译归约与 eager 对拍并检验整数倍关系（allclose(out, eager*N)）；多形状×归约轴矩阵回归；修复 待定（issue open 2026-11-09，给出两条修改方向，未见修复 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5972
- **关联**：cross:INF-2475

### TRN-0691 `torch_npu_inductor_index_symbolic_unsound` inductor 索引符号化简不可证等价仍改写

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：编译器 / torch_npu / inductor 索引符号分析
- **原因行为**：eliminate_modular 用单轴代入结果判定完整乘法表达式，(6*i)%3 被错化简为 6*i；父子轴替换按结构比较漏判复合符号等价，repeat 场景 load 换子轴 store 留父轴
- **影响对象**：数值结果（静默错误）
- **影响详情**：编译后 load 地址/行映射错：buffer 用例 eager 24 编译得 22；repeat 两用例行映射 FAIL，均无报错
- **改进措施**：检测 编译图与 eager 全图对拍；取模索引/repeat 符号轴专项用例（社区用例 test_buffer_use_after_remove_npu 等）；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49132 、https://gitcode.com/Ascend/pytorch/merge_requests/49133 （open 2026-11-09，dev 仓 qindong0/PTA !90/!91 已合入）；主仓 CI 待完成、未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5961；https://gitcode.com/Ascend/pytorch/issues/5962
- **关联**：var:TRN-0689；cross:INF-2474；cross:INF-2468

### TRN-0696 `torch_npu_template_gemm_epilogue_cast_miss` 模板 GEMM 融合 epilogue 缺 fp32 截断 cast

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：编译器 / torch_npu / NPU 模板 GEMM codegen
- **原因行为**：codegen_template 复刻上游但漏调 _compute_fusion_metadata，has_epilogue_fusion 恒 False，跳过 fp32→fp16/bf16→fp32 两次截断 cast
- **影响对象**：数值结果（静默错误）
- **影响详情**：max_autotune Triton 模板 GEMM（mm/addmm+relu/sub）epilogue 融合路径与 eager/unfused 数值不一致，fp16/bf16 输出下 epilogue 全程 fp32 精度写回
- **改进措施**：检测 同一输入分别以 epilogue_fusion True/False 编译并互相对拍；检查生成 kernel 是否含 acc.to(fp16).to(fp32) 模式；修复 修复 MR https://gitcode.com/Ascend/pytorch/pull/49099 （本批次快照 2026-11-09T09:54Z merged；发布版本未核实）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5960
- **关联**：cross:INF-2488

### TRN-0719 `torch_npu_rsplit_no_combine_uninit_output` torch_npu 双归约不同轴长第二个归约输出未初始化

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-11

- **原因对象**：编译器 / torch_npu / inductor rsplit 配对
- **原因行为**：同一图两个归约轴长不同时第二个归约走 rsplit 只写 workspace，但 npu_rsplit_partial 的 4 处赋值只有 1 处设置 rsplit_kernel，其余路径不生成 combine kernel
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.compile 编译的函数中同一张图有两个归约且归约轴长度不同（如 sum 两次、维度不同）时，第二个归约输出为未初始化显存，值像随机垃圾（实测 maxdiff 178.66），不报错；只算单个归约或两个归约轴长相同则完全正常，复现稳定；修复 !49440
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/49440 （open，WIP，未发布）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5990；https://gitcode.com/Ascend/pytorch/pull/49440
- **关联**：var:TRN-0690；cross:INF-2495

### TRN-0720 `triton_ascend_te_pointwise_4dtype_silent_wrong` triton-ascend 编译路径 4 dtype 组合静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：编译器 / triton / triton_experimental 数值通道
- **原因行为**：triton_experimental 编译后端下 4 类算子/dtype 静默算错：abs/int64 大值被截小、add/bool 部分元素翻转、hypot/f32 大输入出 inf/NaN、pow/f64 底数精度掉到 f32
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4/CANN 9.2.0/torch_npu 2.16.0/triton-ascend 3.6.0 上用 torch.compile 跑训练代码触发：abs 输入 8589934599 编译输出 7；eager 模式全部正确，仅编译后错且不报错，需逐样本对拍才能发现。
- **改进措施**：检测 待定；修复 待定（合并单跟踪 4 机制，未见独立修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3076；https://gitcode.com/Ascend/pytorch/issues/6367；https://gitcode.com/Ascend/pytorch/merge_requests/50182
- **关联**：cross:INF-2489

### TRN-0753 `ascend_pytorch_dvm_batchnorm_backward_mismatch` DVM 编译 BatchNorm 训练反向梯度与 eager 不一致

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：编译器 / torch_npu / DVM 后端 batch_norm 反向分解
- **原因行为**：TORCHINDUCTOR_NPU_BACKEND=dvm 编译训练态 F.batch_norm 时，反向图分解与 eager 实现不同，前向逐位一致但输入与权重梯度偏离
- **影响对象**：梯度（静默错误）
- **影响详情**：fp32 4x3x8x8、无 running stats：前向 max diff 0，x grad 3.886、weight grad 37.97、bias grad 0；509/768 元素超差（66.3%），910B4/CANN 9.2.1
- **改进措施**：检测 同一模型分别用 eager 与 torch.compile(DVM) 跑一步，对拍 x/weight/bias 梯度；前向一致而梯度不一致即命中；修复 待定（issue #6073 open；同期 !49574 只涉及保留 BN 前向原生算子，未见针对本反向的修复）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6073

### TRN-0769 `torchtitan_flexattention_compile_history_resume_nondeterminism` FlexAttention 编译历史使 resume 与非中断训练不逐位一致

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：编译器 / torchtitan / FlexAttention 编译
- **原因行为**：torch.compile 未固定 dynamic，首个 shape 决定静态 kernel、变 shape 再重编译；resume 进程无编译历史，同一步可能用不同 kernel。
- **影响对象**：训练轨迹（不可复现）
- **影响详情**：Qwen3.8-Flash-Next、GB300×2、FSDP2/EP2、seed 42：不中断 10 步逐位一致；step5 resume 后 step9 起 loss 差至 9.9e-4、grad_norm 差 6.3e-3；两次 resume 彼此一致。
- **改进措施**：检测 resume run 与不中断 run 逐步对比 loss/grad_norm；固定 torch._dynamo.config.automatic_dynamic_shapes=False 复测。；修复 待定（issue open 2026-11-13；建议 dynamic=True/False 或显式标记动态维，未实现）
- **来源**：https://github.com/pytorch/torchtitan/issues/6093

### TRN-0791 `ms_dvm_fusion_pp_mtp_step2_divergence` DVM 融合在 PP+MTP 第 2 步起确定性数值突变

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：编译器 / mindspore / PyNative DVM 延迟融合边界
- **原因行为**：PyNative DVM 延迟融合在流水阶段与 MTP 分支的边界上没有维护好输出地址生命周期与依赖同步，第 2 个优化器步骤起计算结果突变。
- **影响对象**：训练信号；梯度（数值异常）
- **影响详情**：8×910B3、PP2+MTP、开 MS_DEV_PYNATIVE_FUSION_FLAGS=--opt_level=1 时第 2 步 loss 10.45→17.21、grad_norm 3.34→81.96，另一 EOD 用例第 1 步全 NaN；关融合 100 步正常。
- **改进措施**：检测 PP>1 + num_nextn_predict_layers>0 + PyNative DVM 融合时同时检查第 1、2 步的 loss 与 grad_norm；只跑前向/反向不比对第 2 步会漏；修复 待定（issue open，无修复 PR）；已验证规避是 PP+MTP 工作负载取消 MS_DEV_PYNATIVE_FUSION_FLAGS；issue 建议核查 lazy_fusion 在流水/MTP/优化器步骤边界的地址生命周期与刷新时机
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29534

### TRN-0801 `mindspore_grad_in_jit_returns_empty_tuple` jit 内调用 ms.grad 静默返回空 tuple

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：编译器 / mindspore / jit 内嵌套 grad 的反向图
- **原因行为**：GRAPH 模式下把 ms.grad 嵌套进 @ms.jit 时返回空 tuple 而非梯度张量；同一嵌套求导在 PyNative 下正常。
- **影响对象**：梯度（静默错误）
- **影响详情**：MindSpore 2.8.0 CPU，scalar_fn=reduce_sum(t*t)、输入 [1,2,3]：PyNative 得 [2. 4. 6]，@ms.jit 得 ()（tuple）；要到 asnumpy/取值处才暴露，无 Python 层报错
- **改进措施**：检测 对 jit 返回的梯度做 isinstance(Tensor) 与 shape 断言，而不是只比对数值；对比 PyNative/GRAPH 两条路径的返回类型；修复 待定（issue open；报告者要求 GRAPH 与 PyNative 一致，或在不支持时抛明确的 Python 层错误）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29440

### TRN-0812 `torch_npu_triton_experimental_drops_user_kernel` triton_experimental 静默丢弃用户 triton kernel

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：编译器 / torch_npu / triton_experimental 后端
- **原因行为**：后端未捕获 triton_kernel_wrapper_mutation，也不 graph break：生成的 wrapper 只 empty_strided 分配输出，用户 @triton.jit 启动既不在图里也不在生成代码里。
- **影响对象**：数值结果；训练轨迹（不可复现）
- **影响详情**：torch.compile 后返回未初始化张量：8192 元素两次编译分别 8192/8192、13/8192 错，两次结果 torch.equal=False；eager 正确，训练 loss 可有限但梯度已失真。
- **改进措施**：检测 用 run_and_get_code 检查生成 wrapper 是否包含 triton_kernel_wrapper_mutation；对比 eager 与编译输出的逐元素结果与重复运行一致性；修复 待定（issue #6413 open，2026-11-24；期望支持捕获、graph break 或显式报错）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6413

### TRN-0821 `triton_ascend_math_subnormal_flush_zero` triton-ascend 数学函数次正规归零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：编译器 / triton / triton-ascend 数学函数
- **原因行为**：libdevice/tl 的 exp/exp2/div/sin/sqrt/atan/sinh/tanh/erf 在 lowering 时做 flush-to-zero：结果落次正规区间返回 0，部分先把次正规输入冲成 0 再计算。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：exp(-88)=0（应 6.05e-39）、exp2(-126)=0（应 1.175e-38 最小正规数）、1e-30/1e10=0（应 1e-40）、sqrt(±最小次正规)=[0,nan]；正常范围输入正确。
- **改进措施**：检测 对 tl.div/exp/exp2/libdevice 数学函数用小值（次正规与最小正规边界）做逐函数对拍；检查结果是否为 0 或 NaN；修复 部分修复 PR https://github.com/triton-lang/triton-ascend/pull/3538 （merged 2026-11-30，更新 libdevice bitcode，修复 libdevice.exp/fast_expf；评论确认 tl.exp 部分仍可复现）；#3322/#3323 整体未关闭
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3322；https://github.com/triton-lang/triton-ascend/issues/3323；https://github.com/triton-lang/triton-ascend/issues/3349；https://github.com/triton-lang/triton-ascend/issues/3356；https://github.com/triton-lang/triton-ascend/issues/3598；https://github.com/triton-lang/triton-ascend/issues/3844
- **关联**：cross:INF-2611

### TRN-0863 `npu_inductor_welford_raw_moment_cancellation` NPU Inductor Welford 原始矩相消致方差/NaN 错

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-04

- **原因对象**：编译器 / torch_npu / NPU Inductor Welford
- **原因行为**：NPU Inductor 的 Welford 归约两条路径都用原始二阶矩 M2=Σx²-(Σx)²/N；mean²>>var 时大数相减灾难性抵消，掩码顺序还会放大 padding 污染。
- **影响对象**：数值结果；隐状态；训练信号（数值异常）
- **影响详情**：x≈1e4、var≈2、N=4095 时 fp32 方差误差与真值同量级；常量输入做 LayerNorm 可能把方差算成负值，rsqrt(var+eps) 得 NaN、输出越界；尾块非 2 的幂进一步放大。
- **改进措施**：检测 大均值小方差（如 1e4±2）输入下 var/var_mean/layer_norm 与 fp64 对拍；检查生成码是否走 _acc_sum_sq 而非 _acc_m2；修复 issue 内给出两遍算法补丁并默认 TORCHINDUCTOR_WELFORD_TWO_PASS=1（未见独立 MR，未核实）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6627
- **关联**：var:TRN-0454

### TRN-0870 `triton_ascend_950pr_scalar_gate_auto_subblock` triton-ascend 950PR 标量门控 dv 误编译

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-05

- **原因对象**：编译器 / triton-ascend / 自动子块绑定 codegen
- **原因行为**：Ascend950PR 上 Triton-Ascend 3.2.2 默认自动子块绑定下，scalar-gated common-dv kernel 输出错误值或 NaN；关闭绑定即通过。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：950PR/3.2.2 默认绑定下输出非有限（NaN），K=32/48/96 相对 RMS 0.223/0.133/0.089；同 kernel 关绑定 3.76e-6，time-gate 与无门控正常；3.2.2.post2 全部通过。
- **改进措施**：检测 同一 scalar-gated kernel 在默认 binding 与 enable_auto_bind_sub_block=False 下对拍 CPU 参考；输出以 NaN 初始化后检查是否仍非有限。；修复 升级到 Triton-Ascend 3.2.2.post2（已验证通过，非首个修复版本的结论）；规避：enable_auto_bind_sub_block=False（限 950PR + scalar gate）。
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3692
- **关联**：cross:INF-2712

### TRN-0871 `a5_dvm_gelu_sum_decomposition_loss_divergence` A5 DVM GELU/归约分解致多步 loss 偏离

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-05

- **原因对象**：编译器 / torch_npu / A5 DVM GELU 与 sum 分解
- **原因行为**：A5 FP32 下 DVM 的 GELU erf 近似与归约顺序和 eager 不同，且把含 sum 的融合组交给 DVM emitter，误差在多步 SGD 中放大。
- **影响对象**：训练信号；梯度；训练轨迹（静默错误）
- **影响详情**：M2M100 第 50 步 loss 绝对偏差 0.550（14.87%）；ViT DINOv2 第 24 步偏差 0.495（63.94%）、第 50 步 0.0041（0.41%）；修复后 50 步输出/loss/梯度/参数与 eager 差异 0。
- **改进措施**：检测 同一 A5 FP32 模型 eager 与 torch.compile(DVM) 跑 50 步，逐步对拍 loss、梯度与更新后参数；对含 sum 的融合组做 DVM/ATen fallback A/B。；修复 MR https://gitcode.com/Ascend/pytorch/merge_requests/50922 （open，2026-12-03）：GELU 正反向对齐 A5 ACLNN 分段多项式与计算顺序，M2M100/DINOv2 的 sum decomposition 排除并复用 FX fallback；未合入未发布。
- **来源**：https://gitcode.com/Ascend/pytorch/merge_requests/50922；https://gitcode.com/Ascend/pytorch/issues/6351

### TRN-0876 `te_select_lane_extract_slice_stride_gt2` TE select-lane 切片 stride>2 静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-06

- **原因对象**：编译器 / triton-ascend / TE extract_slice lowering
- **原因行为**：triton-ascend 3.2.x 把 extract_slice 的 strides>2 当成 1，返回连续 lane；torch_npu 将 x[:, ::k] 改写后 k=4/8 取错元素。
- **影响对象**：数值结果（静默错误）
- **影响详情**：torch.compile(npu_backend=triton_experimental) 下 x[:, ::4]/x[:, ::8] 的切片结果静默错误（k=2 正确）：27 个用例中 18 个 BAD、diff 21~441，同一源码不同编译结果还可不一致。
- **改进措施**：检测 对含跨步切片（x[:, ::k]，k=4/8）的 torch.compile 图与 eager 逐元素对拍，并固定 TORCHINDUCTOR_CACHE_DIR 复跑检查编译结果一致性。；修复 torch_npu 侧按后端能力门控：triton-ascend 3.2.x 只放行 k=2，k=4/8 退回普通 stride-k gather（正确但慢）；3.6.0 上同一份生成源码已正确。issue open，未核实修复补丁号。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6659
- **关联**：cross:INF-2724

### TRN-0880 `dvm_spec_reduce_overwrites_aliased_accumulator` DVM spec 归约覆盖别名累加器输入

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：编译器 / pytorch / DVM spec 归约融合
- **原因行为**：spec 两阶段归约把第一阶段中间值写进输出 buffer，而输出与第二阶段仍需读旧值的 accumulator 是同一 primals_6，旧值被覆盖后重复累加
- **影响对象**：数值结果；指标/日志（静默错误）
- **影响详情**：辅助损失累加器 eager 2.2566e-4→DVM 0.6538；单独损失仍为 2.2566e-4；同 buffer 对照 0.54419416→128.04419；无报错
- **改进措施**：检测 对 out 与旧 accumulator 同 buffer 的归约图做 A/B；禁止 reduction 与 mutation 垂直融合后对比数值；修复 报告者本地在 NpuDvmScheduling.can_fuse_vertical 拦截「mutation 目标是仍需读旧值的实际输入」的 reduction+mutation 融合；issue open，master 5148ffb 未见同样保护
- **来源**：https://gitcode.com/Ascend/pytorch/issues/4958
- **关联**：cross:INF-1522

### TRN-0884 `triton_experimental_randn_wrong_std_1m` triton_experimental 1M 元素 rand/randn 分布错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：编译器 / pytorch / triton_experimental RNG
- **原因行为**：triton_experimental 后端默认保留三条 RNG prim 于 fallback 名单时，1M 元素 rand/randn 产出的随机数本身错值、分布偏离。
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：1M 元素 rand std 1.3482（应 1.0408）、randn std 1.6513（应 1.4145），rand.exp max 595；16K/262K 正常，randint/dropout 不受影响，无报错
- **改进措施**：检测 对 2^20 元素 rand/randn 统计 std/mean 并与理论值比对；A/B 摘除三条 RNG fallback 条目；修复 短期从 fallback 名单摘除 prims.inductor_random/inductor_seeds/inductor_lookup_seed（实测修复 4 用例）；根因待查，issue open
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6333

### TRN-0888 `expm1_decomp_exp_minus_one_cancellation` expm1 分解为 exp(x)-1 使小值恒为 0

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：编译器 / torch_npu / inductor expm1 分解
- **原因行为**：为 aten.expm1 注册 exp(x)-1 分解；fp32 下 |x|<=1e-8 时 exp(x) 舍入为 1，相减精确得 0，与仓库自身「不要分解 expm1」的排除清单直接矛盾
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：A5 三 backend 实测 x=1e-8 时 compiled=0、eager=1e-8（相对误差 100%）；log(expm1(x)) 变 -inf、1/expm1(x) 变 inf、x/expm1(x) 变 NaN，反传梯度同步错。
- **改进措施**：检测 待定；修复 issue 附带 patch（新增 _expm1_stable helper，3 文件 36 插入；A5 三 backend allclose，max_rel 9.2e-8），未核实合入状态
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6675

### TRN-0890 `safe_softmax_all_masked_rows_nan` triton_experimental 全掩码行 softmax 变 NaN

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：编译器 / torch_npu / inductor safe_softmax 分解
- **原因行为**：_override_safe_softmax_decomp 把 aten._safe_softmax 注册为 aten._softmax，删除整行全 -inf 返回 0 的守卫，使全掩码行得到 NaN。
- **影响对象**：数值结果；隐状态；训练轨迹（数值异常）
- **影响详情**：A5/Ascend950DT、torch_npu 2.15.0、triton_experimental 默认开：x=[[-inf,-inf,-inf],[1,2,3]] 时 eager 首行全 0、compiled 全 NaN；NaN 沿 attention 污染后续 LayerNorm/残差。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/52146（open，2026-12-21）：恢复 NPU 注意力训练融合并保留全掩码行语义；未核实合入/发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6681；https://gitcode.com/Ascend/pytorch/issues/7052
- **关联**：cross:INF-2739

### TRN-0893 `triton_ascend_950_fp16_load_to_dot_operand_corrupt` triton-ascend 950 fp16 load 入 dot 操作数损坏

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：编译器 / triton-ascend / 950 tl.dot 操作数 staging
- **原因行为**：fp16/bf16 tl.load 后 .to(tl.float32) 的 tile 直接作为 tl.dot 操作数时，融合的 16→32 位转换与 UB→cube staging 破坏操作数；先 host 升 fp32 则位精确。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：950PR + triton-ascend 3.6.0.post2：FLA GKA 反向 fp32 输入 reldiff=0，fp16 输入 0.904475（逐位稳定），bf16 同样触发；A3/910 与 GPU 不复现，无报错/NaN。
- **改进措施**：检测 在 950 上对同一 kernel 分别喂 fp16/bf16 输入与 host 侧升 fp32 的输入，比较反向输出与 FP64 参考的相对误差；重点覆盖 tl.load(...).to(tl.float32) 直接进 tl.dot 的 shape。；修复 规避：host 侧先把输入升 fp32 再传入；#3805 全掩码 other 未送达与 #3806 16 位转换损坏均 open，未见源码级修复/发布；推理库 INF-2767 已合并登记两触发
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3806；https://github.com/triton-lang/triton-ascend/issues/3805
- **关联**：cross:INF-2767

### TRN-0905 `triton_ascend_950_loop_carried_state_tile_nan` 950 循环携带状态 tile 被编译器破坏

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：编译器 / triton-ascend / 950 动态循环状态 tile
- **原因行为**：16-bit 输入 + gate decay + 动态循环跨≥2 chunk 且 T 非 chunk 整数倍、≥2 program 时，循环内正确的 fp32 状态 tile 在循环后读出 NaN。
- **影响对象**：KV状态；数值结果；隐状态（数值异常）
- **影响详情**：950PR + triton-ascend 3.6.0.post2：最小复现 H=2、K=64、BT=64、T=65，ht 中 NaN 数 4975~6120/8192；循环内快照干净，循环后读同一 b_h 为 NaN；fp32 输入、无 gate、T 整除、单 program 不触发，无报错。
- **改进措施**：检测 在 950 上构造 16-bit 输入 + gate + 动态循环 + partial tail chunk（如 T=65/BT=64）+ ≥2 programs 的 state-recurrence kernel，检查循环前/中/后 b_h 与最终 ht 的 NaN 数；与 fp32 / T 整除对照。；修复 规避：b_h+0.0、tl.debug_barrier、把 store 移入循环、num_stages=1、workspace_multibuffer 均无效；issue open，无修复。
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3807
- **关联**：cross:INF-2768

### TRN-0914 `npu_patch_fixed_indexer_te_suffix_oob` import 顺序触发 TE 后缀参数越界读，fp8 GEMM 静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：编译器 / torch_npu / patch_fixed_indexer
- **原因行为**：import torch_npu._inductor 会激活 default 后端并 patch 掉 _fixed_indexer 的 sz!=1 优化；TE 把 1 元素 scale 当 2D 后缀参数越界读。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：950DT/torch 2.15/torch_npu git1634501：先 import torch_npu._inductor.config 后，_scaled_mm tensorwise scale maxdiff 5.9~7.2；不 import 则 0.0。
- **改进措施**：检测 对 fp8 _scaled_mm 的 tensorwise scale 路径与 eager/AclNN 对拍；分别在 import 与不 import torch_npu._inductor 两种顺序下编译。；修复 issue 给出 !51367 缓解：adjust_kernel_inputs 把 tensorwise scale expand 成 [m,n] stride-0 视图，两种 import 顺序 maxdiff 0.0；另建议恢复上游 _fixed_indexer 或收窄 patch 到 store 路径。未核实合入状态。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6788

### TRN-0915 `torchair_lazy_ascendc_hf32_cache_not_isolated` torchair 延迟加载 AscendC 时 HF32 配置未进缓存

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：编译器 / torchair / AscendC 延迟初始化缓存
- **原因行为**：首次 compile wrapper 先创建、AscendC 初始化补丁后安装；首次旧 __call__ 绕过新 compile_model，HF32/math type 未写入缓存配置，也没有精度快照 Guard。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：FP32 abs(matmul(a,b))+d，256×4096 等：先开 HF32 跑一次并保留缓存目录，新进程关 HF32 仍返回开启时结果；max|diff| 0.10478，49,849/65,536 元素超 1e-4。
- **改进措施**：检测 同一 TORCHINDUCTOR_CACHE_DIR 下切换 torch.npu.matmul.allow_hf32 重跑并对比输出；检查首次延迟 import AscendC 时是否安装精度快照/Guard。；修复 issue 报告本地修复后 xfusion 四轮 on/off_cached/off_fresh/off_repeat 均通过（off 三结果逐 bit 相同）；未核实上游 PR/合入。
- **来源**：https://gitcode.com/Ascend/torchair/issues/1124
- **关联**：cross:INF-2765；cross:INF-2775

### TRN-0916 `npu_default_autotune_sub1_wrong_value` NPU default 后端 autotune 选中错值 config 间歇出错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：编译器 / torch_npu / default 后端 autotune
- **原因行为**：autotune 候选池含 simd_simt_template + X0BLOCK_SUB=1 的错误 config；该 config 计时更快，按 min 选型被选中即静默错值，未选中即正确。
- **影响对象**：数值结果；梯度（不可复现）
- **影响详情**：default 后端编译 fused amax/exp/sum/gather（log-softmax 损失）时，30 次重编译 8 次选中 SUB=1，126/128 行错、max_abs 7.28845；SUB=2 或 simt_only 全对，无报错。
- **改进措施**：检测 固定输入对拍 torch.compile 输出与 eager；打印 autotune winner，过滤/断言 simd_simt_template 下 X0BLOCK_SUB=1；清缓存多次重编译复现。；修复 issue 给出两方案：候选生成器过滤 SUB=1 的 simd_simt_template（2-5 行止血），或修模板的 SUB=1 行 mask/累加路径；issue open，未核实修复 PR。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6812

### TRN-0917 `npu_te_scalar_accum_non2d_row_wrong_softmax` TE 标量累加器非 2D-row 形态静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：编译器 / torch_npu / TE 标量累加器布局态槽位迁移
- **原因行为**：!49178 布局态机制只建模 2D-row 槽位迁移；3D strided 输入 finalize 槽位不完整导致 sum 重绑定错误，1-row unmasked/宽 tie 形态形状不一致或全部 tiling 不可编译。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950DT/TE：3D strided (32,8,8193) softmax 输出 max 8.79（上限 1.0）、0.2% 元素越值域；1-row (1,65536) amax 类型错，宽 tie (2,8193) 全部 tiling 编译失败。
- **改进措施**：检测 对 TE 后端含 3D strided/1-row/宽 tie 的 softmax、amax 图与 eager 对拍；检查 scalar_accumulators 开关下的输出值域与编译结果。；修复 issue 建议修布局态槽位推导并覆盖非 2D-row 形态；缺陷二在 split_reductions=True 时触发调度断言；未核实修复 PR（issue open）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6811
- **关联**：cross:INF-2428；cross:INF-2822

### TRN-0925 `torchair_bmm_reshape_transpose_stride_loss` TorchAir 高维 BMM 恢复丢转置 stride 算错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：编译器 / torchair / AscendC MM lowering BMM
- **原因行为**：高维 BMM 从三维 reshape 恢复 batch 轴时仅按 shape 判断等价，方阵转置前后 shape 相同被放行，unwrap_view 丢失 transpose stride，fallback 实际算 QK 而非 QKᵀ。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：2×3×8×8 BF16 最小结构逐 bit 不一致；原始 attention 网络正确 RHS stride [65536,1,256] 被恢复成 [65536,256,1]，MM 开/关最大绝对误差 1.4297，修复后逐 bit 一致。
- **改进措施**：检测 对 reshape+transpose 的高维 BMM 在 MM lowering 开/关下逐 bit 对拍，覆盖左/右/双转置、切片与 offset；检查恢复后的 stride 是否保持 [batch,1,K]。；修复 修复已提交（issue 描述由 !3498 commit 4797708 引入，修复方向为在 _unwrap_view_size 复用符号比较 helper 验证矩阵 stride、展平 batch stride 与 offset；issue closed，发布版本未核实）
- **来源**：https://gitcode.com/Ascend/torchair/issues/1125

### TRN-0928 `npu_inductor_triton_experimental_width2_where_miscompile` NPU Inductor width-2 内轴 tl.where 错编译

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：编译器 / torch_npu / triton_experimental 2D 内核
- **原因行为**：最内层静态 length=2 且 kernel 含 tl.where 时未对齐填充（real_block=2，8B<32B UB block），多 block 下编译期压缩把 lane-0 元素连续压紧到 block 前半部。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：GoogleFnet 反向 select_backward+view_as_complex 梯度完全错乱：logits 误差 4.71、loss 误差 0.924，103/110 参数更新失败；无编译/运行报错，不含 tl.where 的 length=2 RoPE 正常。
- **改进措施**：检测 对 2D (N,2) 且含 tl.where 的 kernel 在 triton_experimental 下与 eager/其他后端逐 bit 对拍；检查生成代码 real_block_x0 是否为 2 且未填充到 4。；修复 待定（issue 建议对多轴、最内层 length=2 且含 tl.where 的 kernel 将 real_block 填充到 4，不含 tl.where 的保持原样；未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6836

### TRN-0942 `inductor_npu_exp2_fp32_ulp_fp8_quant` Inductor exp2 偏差 4 ULP 改变 FP8 梯度量化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：编译器 / pytorch / triton_experimental exp2
- **原因行为**：triton_experimental 把整数 FP32 输入的 exp2 编译成近似实现，exp2(13) 输出 8192.00390625（比可精确表示的 8192 偏 4 ULP）；eager 路径输出 8192。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：双卡 FP8 行并行训练中，反向输入量化前梯度一致，但两 rank 各有 6/11 个 scale 由 8192 变 8192.00390625，改变 32/53 个 E4M3 量化码值；换回 eager 左操作数后权重梯度逐位一致。
- **改进措施**：检测 用整数输入 -126..127 跑 exp2，TorchInductor triton_experimental 与 eager 逐位对拍；再检查下游 FP8 per-row/per-token 量化码是否变化。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/51614 （open，未发布；让整数 FP32 exp2 返回精确的正规二次幂）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6838；https://gitcode.com/Ascend/pytorch/merge_requests/51614

### TRN-0946 `triton_ascend_simd_mixed_cv_select_load` triton-ascend 混合 CV 路径错编译 select 与 load

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：编译器 / triton-ascend / simd+mixed_cv 代码生成
- **原因行为**：simd+enable_mixed_cv 混合 CV 向量化下，谓词依赖 libdevice 结果的第二个 tl.where 对部分元素返回≈0；同内核正/负 stride load 并存时负 stride 载入除首行外全错。
- **影响对象**：数值结果（静默错误）
- **影响详情**：tl.where 链 110/4096 元素超 0.01、最大误差 0.34；负 stride load 992/1024 错，深图中经 sum/cumsum 放大到约 6.4e6。默认编译选项与单独算子均正确。
- **改进措施**：检测 同一 kernel 用默认选项与 compile_mode="simd"+enable_mixed_cv 各跑一次逐位对拍；构造 libdevice 结果作谓词的两级 where，以及正/负 stride 混合 load。；修复 待定（#3859/#3860 open，2026-12-13；未见修复 PR）。
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3859；https://github.com/triton-lang/triton-ascend/issues/3860
- **关联**：cross:INF-3184

### TRN-0960 `torch_npu_triton_experimental_reduction_dim_fixup` triton_experimental 归约改写误伤 pointwise

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：编译器 / torch_npu / TE reduction-dim 改写
- **原因行为**：Pass 2 的 reduction-dim 改写未检查 inside_reduction，且子串匹配 triton_helpers. 误改 lt(tmp0,0) 与 max/min 的 , 0) 为 , 1)。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：索引 0 被当负索引并加 size 越界，basic_gnn_*、maml_omniglot、functorch_maml_omniglot 等模型在 triton_experimental 下 fail_accuracy；无编译报错，纯 pointwise kernel 也被改写。
- **改进措施**：检测 用 basic_gnn/maml 等触发模型在 triton_experimental 下跑精度，或检查生成代码中 npu_triton_helpers.lt(tmp0,0) 是否被改成 ,1)。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/51840（open，2026-12-16，针对 #6900 的 index_select/aten.index 全行变 0）与 https://gitcode.com/Ascend/pytorch/merge_requests/51887（closed 2026-12-17，针对 #6928；未合入/发布未核实）；新增 https://gitcode.com/Ascend/pytorch/merge_requests/51917（open，2026-12-17，针对 #6944：仅改写归约实际生成的行、正则排除 npu_triton_helpers）；均未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6843；https://gitcode.com/Ascend/pytorch/issues/6900；https://gitcode.com/Ascend/pytorch/issues/6928；https://gitcode.com/Ascend/pytorch/merge_requests/51840；https://gitcode.com/Ascend/pytorch/merge_requests/51887；https://gitcode.com/Ascend/pytorch/issues/6944；https://gitcode.com/Ascend/pytorch/merge_requests/51917
- **关联**：cross:INF-2553

### TRN-0964 `triton_ascend_fp16_vexpdif_sub_exp_garbage` triton-ascend fp16 exp(x-y) 错编

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：编译器 / triton-ascend / fp16 sub+exp 融合 vexpdif
- **原因行为**：Ascend 950PR fp16 内联差 (x-m) 的 exp/sinh/cosh/expm1 被融合为同类型 vexpdif，其混合精度行为与期望不符，四个函数整数组输出垃圾值。
- **影响对象**：数值结果；梯度（数值异常）
- **影响详情**：x/m 为 fp16 时 126–128/128 元素错：exp(-2.1) 输出 15056/-111，sinh 真值 -4.6 输出 14000，cosh 出现负值；fp32 路径和 tanh/asinh/log1p 正常。无编译报错。
- **改进措施**：检测 在 950PR fp16 上对 exp/sinh/cosh/expm1(x-m) 与 fp32/CPU 参考逐元素比较；检查生成 IR 是否出现 vexpdif。；修复 待定（issue open，2026-12-14；上游 AscendNPU-IR #882，未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3864
- **关联**：cross:INF-2818

### TRN-0965 `triton_ascend_libdevice_ll2float_lanes_corrupted` triton-ascend ll2float 后半车道损坏

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：编译器 / triton-ascend / libdevice.ll2float_*
- **原因行为**：libdevice.ll2float_rn/_rz/_rd/_ru 向量化 int64→fp32 把 64 位元素当两个 32 位车道处理，N≥2 时后半车道输出 int64 高低 32 位重解释的垃圾值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：N=2 [123456789]×2 得第二车道 nan/1.0；N=8 后四车道为 1.65e-34、0.0 等位模式垃圾；标量 N=1、x.to(tl.float32) 和 int32 int2float 正常。simd/default 模式均受影响。
- **改进措施**：检测 对 N=2/3/5/8/16 的 int64 向量调用 libdevice.ll2float_rn 与 tl.cast 参考逐 lane 比较。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3881
- **关联**：cross:INF-2825

### TRN-0966 `triton_ascend_simt_only_batched_dot_wrong` triton-ascend simt_only 批量 dot 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：编译器 / triton-ascend / simt_only rank≥3 tl.dot
- **原因行为**：compile_mode=simt_only 下 rank≥3 的批量 tl.dot 结果是错值/全零：B=4 全 0，带累加器时输出等于累加器（dot 贡献 0），4D dot 也全零；2D dot 正常。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：B=1 16×16×16 absmax ~110 vs 参考 ~14；B=4 全 0；fp32 rank-3 absmax ~101 vs 12.7；同一 kernel 的 tl.dot+1 和常量 store 正常，错误仅源自 dot。
- **改进措施**：检测 在 simt_only 下对 B=1/2/4、rank3/4 与 2D 对照跑 tl.dot 与 torch.bmm 参考逐元素比较。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3873
- **关联**：cross:INF-2823

### TRN-0967 `torchair_graph_fp32_norm_dtype_ignored` TorchAir 图模式忽略 FP32 范数类型

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：编译器 / torchair / GE 图转换 dtype/规约
- **原因行为**：图模式下 vector_norm 显式传 dtype=float32 时输出类型正确但中间仍按 FP16，1/2-范数溢出为 inf；FP16 cumsum 前缀和也在大数相消后丢增量并报缺 cumprod ge_converter。
- **影响对象**：数值结果；隐状态（数值异常）
- **影响详情**：FP16 输入全 4096 长度 256：1-范数 inf（应 1048576）、2-范数 inf（应 65536）；[16384,0.125,-16384,0.125]×4096 前缀和末项 0（应 1024），16319/16384 项与 CPU 不同；显式 FP32 应参与计算。
- **改进措施**：检测 torch.compile(backend='npu', fullgraph=True) 下对比 vector_norm(dtype=float32) 与 CPU FP32、FP16 cumsum 参考；检查是否先降 FP16 再算。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/Ascend/torchair/issues/1132

### TRN-0993 `tritonascend_dynamic_cv_sync_sink` DynamicCVPipeline 下沉 sync 致 RAW 竞态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：编译器 / triton-ascend / ProcessLoopInvariantRead
- **原因行为**：ProcessLoopInvariantReadPass处理循环前VECTOR->CUBE的sync_block_wait时，将其沉入嵌套scf.if(s>0)，守卫变为(s>0)&&(s==0)恒假。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend950/Ascend910_9599开启enable_dynamic_cv_pipeline，循环不变量在嵌套scf.if/scf.for中消费；wait不执行，token泄漏，CUBE可能未等VECTOR写完读L1/TCB而静默算错；scf.for重复wait死锁。离线IR可复现。
- **改进措施**：检测 用 enable_dynamic_cv_pipeline=True 编译含循环不变量 tensor 在嵌套 scf.if 消费的 kernel，检查 IR 中 sync_block_wait 位置与 sets/waits 计数；离线 ttir_to_linalg 复现。；修复 待定（#3916 open，2026-12-15；同 #3914/#3917 同 pass）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3916

### TRN-0994 `tritonascend_interleaved_store_drop` triton-ascend 交错 stride-2 store 丢偶半

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：编译器 / triton-ascend / ttadapter interleave
- **原因行为**：两条 stride-2 masked tl.store 被合并为 insert_slice [BLOCK][2]，materialize 宽度 2*BLOCK 而非 2*(cols/2)；BLOCK>cols/2 时偶半边间歇不写。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4+CANN9.1.0+triton-ascend3.6.0，stride-2 masked tl.store写偶/奇下标且BLOCK>cols/2（如cols=16、BLOCK=32）时，某些行偶下标仍留预填1e30哨兵、奇下标正确，CPU解释器正确；未在最新main/CANN验证。
- **改进措施**：检测 用 cols=16、BLOCK=32 的两条 stride-2 masked tl.store kernel 写偶/奇下标，预填哨兵检查偶半边是否被写；对比 CPU 解释器。；修复 待定（#3870 open，2026-12-14；镜像 AtomGit Ascend/AscendNPU-IR#1307）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3870
- **关联**：cross:INF-2824

### TRN-1013 `npu_dvm_column_assign_dropped` DVM 选列赋值丢失且归约读旧值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：编译器 / torch_npu / DVM Inductor 选列写与别名
- **原因行为**：对临时张量 result[:,2]=-1、result[:,0]=x[:,1] 选列赋值后，DVM 编译结果保留初始值；即使保留列写入，如果只记录视图的修改，后续归约仍可能被提前到写入之前。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend950DT/CANN 9.2.0/PyTorch 2.13（ff6db446）：torch.compile(backend=inductor,dynamic=False) 返回全零张量，96 元素中 64 错；eager 列 0 来自 x[:,1]、列 2 为 -1、行和反映更新值。
- **改进措施**：检测 在 Ascend950DT 上设 TORCHINDUCTOR_NPU_BACKEND=dvm，编译含 result[:,2]=-1、result[:,0]=x[:,1] 后立即 result.sum(dim=1) 的模型，与 eager 逐元素及行和对比；同时检查单独列写结果。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/51870（open，2026-12-16；修复 DVM 选列赋值丢失及后续归约读取旧值，未核实是否合入，未发布）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6912；https://gitcode.com/Ascend/pytorch/merge_requests/51870
- **关联**：cross:INF-2874

### TRN-1015 `triton_ascend_gather_rank3_axis2_simd` triton-ascend tl.gather 高秩轴 SIMD 错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：编译器 / triton-ascend / tl.gather lowering
- **原因行为**：rank≥3 块沿 axis≥2 的 tl.gather 在显式 SIMD 选项（compile_mode=simd 等）下把首行广播到所有行；默认选项与 simt_only 正常，根因未定位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/3.6.0+dev：(2,2,8) FP32 块 axis=2 identity gather 在显式 SIMD 选项下 4 行重复首行，24/32 错；rank3 轴2/3、rank4 轴2-4、rank5 轴3 也失败；simt_only 或 2D axis1 gather 正常。
- **改进措施**：检测 在 Ascend950PR 上用 identity 索引对 rank2-5 块各轴做 tl.gather，与 torch.gather 对照；分别用默认选项与 compile_mode=simd + 显式 tile 参数及 simt_only 运行，检查错值行是否重复首行。；修复 待定（#3931 open，2026-12-16；根因未定位；规避为 compile_mode=simt_only 或降 2D gather，未见 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3931
- **关联**：cross:INF-2879

### TRN-1016 `triton_ascend_transpose_index_permutation_dropped` triton-ascend load/store 转置置换丢失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：编译器 / triton-ascend / triton-to-linalg 转置换
- **原因行为**：tt.load/tt.store 的偏移张量是 tile 布局的置换时，TTIR→linalg 转换把置换当恒等，转置 store 变连续写，无诊断；转置 load、3D 置换与多 program 同样。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/CANN9.1/triton-ascend3.6.0.post3：4×4 kernel tl.store(o+j[:,None]*B+i[None,:], v) 输出等于原 x 而非 x.T；TTIR 偏移正确，triton-to-linalg 后置换消失；默认/各编译模式均复现。
- **改进措施**：检测 写 B=4 的转置 store kernel（o[j,i]=v[i,j]）与 transposed load，对比输出与 x.T；分别检查 TTIR 与 triton-to-linalg 后 IR 的偏移张量是否仍含置换。；修复 待定（#3951 closed，2026-12-16；状态 closed 但修复 PR/发布未核实；应在 lowering 保留置换或拒绝该访问而非按恒等处理）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3951
- **关联**：cross:INF-2881

### TRN-1023 `torch_npu_triton_experimental_scatter_drops_write` triton_experimental scatter 漏写第二个元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：编译器 / torch_npu / TE scatter lowering
- **原因行为**：Ascend950 A5 triton_experimental 编译 aten.scatter.src 时，小张量两元素间接写回只保留第一次写入，第二个目标保持原值 0；修复前 lowering 未避开该路径。
- **影响对象**：数值结果（静默错误）
- **影响详情**：x=zeros(2,3) fp32，scatter(dim=1, index=[[0],[2]], src=ones(2,1))：CPU/NPU eager 第二行 [0,0,1]，编译输出 [0,0,0]；不接 ReLU 也复现，无编译/运行报错。
- **改进措施**：检测 在 950DT 上用 triton_experimental 编译小张量两元素 scatter（index 指向不同行），与 eager 输出对拍；检查第二个目标是否被写。；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/51919（open，2026-12-17）：索引元素数无法静态证明 >2 时先复制目标张量再调用原生 aten.scatter_.src 规避；性能影响未测，未合入/未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6946；https://gitcode.com/Ascend/pytorch/pull/51919

### TRN-1024 `torch_npu_triton_experimental_int32_max_dim_indices_wrong` triton_experimental int32 max 索引全错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：编译器 / torch_npu / TE int32 归约索引
- **原因行为**：triton_experimental 在 XBLOCK=16/R0_BLOCK=256 等分块下编译 int32 max/min.dim 归约，values 正确但索引计算错误（递增行返回 255 而非 4095）。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950DT_9582/CANN9.2.1/torch2.15：2048×4096 int32 递增输入 max(dim=1) 的 2048 个索引全部与 CPU eager 不一致，amax/amin/max.values 正常；无异常，下游用索引 gather 会读错元素。
- **改进措施**：检测 在 950DT 上用 triton_experimental 编译 int32 x.max(dim=1)，对递增矩阵断言索引==4095；同时保留 amax/amin/min(dim=0) 以维持编译形态。；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/51972（open，2026-12-17）：int32 输入无损升 int64 后走原生 max/min.dim fallback，仅当图消费索引输出时触发；未合入/未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6955；https://gitcode.com/Ascend/pytorch/pull/51972
- **关联**：cross:INF-2919

### TRN-1060 `triton_ascend_masked_gather_negated_mask_wrong_page` triton-ascend 取反掩码 masked gather 错选页

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：编译器 / triton-ascend / SIMD masked gather 代码生成
- **原因行为**：A3 上 valid & ~current 与 valid & (pos < start) 等价条件生成不同代码；取反版本把部分有效位置页号从 1 选成 0，编译运行无报错
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend910_9362 SIMD 模式 512 元素中 32 个错误（out[1,2,:] 由 +1.0 变 -1.0）；A5 950PR 同用例 0/512；显式 pos<start 版本全对
- **改进措施**：检测 用取反布尔掩码与显式等价比较写两个 Triton kernel，在 SIMD 模式下对两页表做 masked gather 并与参考逐元素比对；检查生成 adapterir；修复 待定（#3963 open，2026-12-18；issue 附 wrong adapterir；未见 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3963
- **关联**：cross:INF-2955

### TRN-1090 `torch_npu_inductor_cpp_wrapper_foreach_grid` triton_experimental foreach_add_ 漏更新尾张量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：编译器 / torch_npu / TE C++ wrapper
- **原因行为**：生成的C++ wrapper把顺序组合核逻辑网格大小设为向量核数64；torch._foreach_add_两输入共需65个逻辑块（首占0..63，尾需64）时，编号64分支没有执行。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：950DT/torch_npu 2.14.0+triton-ascend 3.6.0.post3：torch._foreach_add_(xs,1.0) sizes (65536,1) 编译后第二张量仍 0.0（应1.0），无异常；列表总逻辑块数>64。
- **改进措施**：检测 在 950DT 用 triton_experimental+cpp_wrapper 编译 torch._foreach_add_，张量列表尺寸使总逻辑块数刚超过向量核数，检查列表尾部张量是否被更新。；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/52144 （open，2026-12-21）：preserve the logical grid for sequential foreach kernels；未合入/未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/7053；https://gitcode.com/Ascend/pytorch/pull/52144

### TRN-1092 `opsnn_aabiasaddconvfusion_nchw_broadcast_misfuse` AABiasaddConvFusion NCHW 误融合 Add 广播轴

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：编译器 / cann / AABiasaddConvFusion
- **原因行为**：Pass 融合 Conv2D+Add 只比较 bias 长度与输出通道 C，未校验 Add 右对齐广播轴；NCHW 下 [8] bias 语义是加 W 轴却被融合为 channel bias
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：Ascend 950DT/CANN 9.3.0（weekly 20261216）ONNX X(1,3,8,8)+W(8,3,3,3)+B(8,) NCHW：输出与 conv+B[w] max_abs_diff=1.62（448/512>0.1）；关融合后 7.15e-7
- **改进措施**：检测 NCHW Conv2D+1D Add（B 长度为输出通道数但按 ONNX 语义沿 W 广播）开/关 AABiasaddConvFusion 对比输出；检查 fusion_result.json 是否把 Add 融成 Conv2DV2 第 3 输入。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/21204 （open，2026-12-21）：修复 AABiasaddConvFusion 在 NCHW 下 Add 广播轴误融合；临时规避 --optimization_switch="AABiasaddConvFusion:off"；未发布
- **来源**：https://gitcode.com/cann/ops-nn/issues/13406

### TRN-1098 `triton_ascend_al_parallel_single_stage_repeat` al.parallel 单 stage/禁多缓冲重复第二切片

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：编译器 / triton-ascend / al.parallel 流水调度
- **原因行为**：al.parallel 并行循环在 num_stages=1 或 multibuffer=False 单选项下，编译器把第二段迭代写入重复到输出上半区，上下两半均为第二切片数据
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend 950PR FP32 64×64：num_stages=1 或 multibuffer=False 时 2048/4096 元素错、128×128 为 8192/16384；上半区等于第二切片；默认与 num_stages=2 正常
- **改进措施**：检测 用 al.parallel 写读写不相交行的循环 kernel，分别以 num_stages=1、multibuffer=False 和默认选项编译，在 950PR 上逐元素对比输出上半区是否等于第二切片。；修复 待定（#3983 open，2026-12-21；推理库同机制条目 INF-3064；未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3983
- **关联**：cross:INF-3064

### TRN-1099 `triton_ascend_consume_token_offset_dropped` TritonToLinalg 丢弃 consume_token 非零偏移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：编译器 / triton-ascend / consume_token lowering
- **原因行为**：dl.consume_token(receive + slot, token) 返回的指针经 TritonToLinalg 降级后丢失非零 slot 偏移，后续 tl.load 从 receive 起始地址读取
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend950PR BF16：slot=2,097,152 时预期读取元素 2,097,152/2,097,408，实际读取 0/256（另一 peer 数据）；TritonToLinalg 最小 MLIR 复现
- **改进措施**：检测 对含 dl.consume_token(receive + slot, token) 后 tl.load(src+offsets) 的 kernel 运行 TritonToLinalg，检查 lowering IR 是否保留 slot 偏移，或用非零 slot 对比加载地址/内容。；修复 待定（#3991 open，2026-12-21；推理库同机制条目 INF-3065；未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/3991
- **关联**：cross:INF-3065

### TRN-1100 `ge_autofuse_multirelu_fixpipe_wrong_output` AutoFuse 共享 ReLU 多输出子图第二路错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：编译器 / cann / AutoFuse CubeFixpipPass
- **原因行为**：AutoFuse 先 CSE 再判 ReLU Fixpipe：两个等价 ReLU 合并后 MatMul 只有一个直接消费者但子图仍两路写回；CubeFixpipPass 只查直接消费者便设 has_relu
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：Ascend A5 TF 静态图 FP16 [193,127]×[127,149]：两路 ReLU 共享 MatMul 融合后第一路一致、第二路 14349 元素不一致；关 MatMul 融合正常
- **改进措施**：检测 在 A5 TF 静态图对同一 MatMul 建两个等价 ReLU、同一次 Session.run 取两路输出，开启/关闭 AutoFuse MatMul 融合对比第二路是否错值。；修复 修复 PR https://gitcode.com/cann/ge/pull/7064 （merged，2026-12-21）：AutoFuse 多输出子图跳过 ReLU Fixpipe 标记（#1150）；发布版本未核实
- **来源**：https://gitcode.com/cann/ge/issues/1150；https://gitcode.com/cann/ge/pull/7064

### TRN-1118 `triton_ascend_fuse_transpose_subview_len` triton-ascend 转置融合扩 subview 有效长

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：编译器 / triton-ascend / hivm transpose fuse pass
- **原因行为**：hivm-fuse-transpose-into-load 在融合转置时把目标 subview 的有效长度从 10 扩大到 64，tl.load 掩码本应屏蔽的 54 行数据被算进 dot 输出。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950DT/CANN 9.1.0/triton-ascend 3.6.0：64×16 输入 T=10、掩码填 0 时输出应全 64.0；把掩码外 x[10:] 从 0 改成 1，输出全变 156.8125（=10+54*exp(1)）；不报错。
- **改进措施**：检测 用 tl.dot 前接带 T 掩码的 tl.load 的最小 Triton kernel（num_stages=1），在 950 上分别把掩码外数据填 0 和 1，比较输出是否随被屏蔽数据变化。；修复 待定（#4000 open，2026-12-22；定位 hivm-fuse-transpose-into-load 融合后 subview 有效范围扩大，未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/4000
- **关联**：cross:INF-3108

### TRN-1119 `triton_ascend_multidot_dynamiccv_wrong` triton-ascend 多 dot 开 DynamicCV 算错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：编译器 / triton-ascend / DynamicCV pipeline
- **原因行为**：含多个 tl.dot 的 kernel 在 Ascend 950DT 开启 DynamicCV 管道时数值算错；首个 dot 前加数学恒等算子或关闭 enable_dynamic_cv_pipeline 即恢复正确。
- **影响对象**：数值结果（静默错误）
- **影响详情**：NPU 多矩阵乘（5 个 tl.dot）默认优化 DynamicCV 时数值偏离 CPU 参考：950DT 固定 seed 可复现，禁用 DynamicCV 或首个 dot 前 b_q=b_q+0.0 即恢复；编译不报错。
- **改进措施**：检测 在 950 上编译多 dot kernel，对比 DynamicCV 开/关和首 dot 前加 +0.0 的输出与 CPU 参考；检查数值偏差而不只看是否编译成功。；修复 待定（#4004 open，2026-12-22；定位 DynamicCV 管道与首 dot 依赖，未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/4004
- **关联**：cross:INF-3109

### TRN-1120 `triton_ascend_index_select_simd_no_clamp` index_select_simd 越界读不截断到 src_shape

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：编译器 / triton-ascend / IndexSelectSimdConverter
- **原因行为**：offset+read_shape 超 src_shape 应截断，但 IndexSelectSimdConverter 按 readShape 建 subview，未按 srcShape-offset clamp，越界读下一行/守卫区。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/triton-ascend 3.6.0+dev：src [8,16] FP32、offset [-1,8]、read_shape [-1,16] 时每行多读 8 元素：非末行读下一行、末行读守卫区 129..136；放置 16 个守卫元素才不物理越界；静态/动态均复现。
- **改进措施**：检测 对 al.index_select_simd 用 read_shape 故意超出 src_shape 的静态与动态用例，在源张量后放守卫区并检查是否被读取/是否越界；对照文档的自动截断承诺。；修复 待定（#4005 open，2026-12-22；定位 IndexSelectSimdConverter 未按 srcShape 截断，未见修复 PR）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/4005
- **关联**：cross:INF-3110

### TRN-1122 `npu_inductor_fold_sink_view_drops_kwargs` fold_sink_view 重建节点丢 kwargs 精度漂移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：编译器 / pytorch / fold_sink_view pass
- **原因行为**：fold_sink_view 重建节点与 fake 回调未保留并透传 kwargs，使带 alpha、negative_slope 等关键字参数的 aten.add/sub 与激活算子经 view 下沉重写后退化为默认参数执行。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：带 alpha 的 aten.add/sub、非默认 negative_slope 的激活在 view 下沉重写后退化为默认参数执行，前向数值与梯度静默漂移；PR !52236/!52237/!52239 在四类新节点与 fake 传播中补 kwargs。
- **改进措施**：检测 构造 alpha≠1 的 aten.add、negative_slope≠0 的激活并套 view/reshape 触发 fold_sink_view，对比 Inductor 编译前后输出与梯度；检查 graph pass 重建节点是否保留 kwargs。；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/52236 （open，2026-12-22；同修 !52237/!52239 分支；未合入/未发布）
- **来源**：https://gitcode.com/Ascend/pytorch/merge_requests/52236；https://gitcode.com/Ascend/pytorch/merge_requests/52237；https://gitcode.com/Ascend/pytorch/merge_requests/52239
- **关联**：cross:INF-2960

### TRN-1164 `torchair_gelu_ge_converter_approximate` torchair 图模式 gelu 忽略 approximate

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-24

- **原因对象**：编译器 / torchair / ge_converter aten/gelu.py
- **原因行为**：aten.gelu.default 的 ge_converter 忽略 approximate 属性，总下发无该属性的 GE Gelu（精确 erf）；approximate='tanh' 的模型在图模式下被静默编译为精确 GELU
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：Ascend torchair 图模式下，approximate='tanh' 的 gelu 无告警按精确 erf 计算，与 eager 不一致；x=1.0 差 1.53e-4，x=3.0 差 4.12e-4，远超 fp16/bf16/fp32 严格阈值，GPT-2/Gemma 等受影响。
- **改进措施**：检测 torchair 图模式与 eager 对同一 gelu(approximate='tanh') 输入比对输出；或检查 GE 图是否为 Gelu 而非 GeluV2；修复 修复 PR https://gitcode.com/Ascend/torchair/merge_requests/4365（open，2026-12-23：tanh 下发 GeluV2、非法值抛 ValueError；未发布）
- **来源**：https://gitcode.com/Ascend/torchair/merge_requests/4365
- **关联**：var:TRN-0313；cross:INF-3183

### TRN-1178 `triton_ascend_libdevice_strided_rw_corruption` triton-ascend libdevice 非单位步长读写错位

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：编译器 / triton-ascend / libdevice 向量化降级
- **原因行为**：libdevice 单目运算与非单位步长 1D tl.load/tl.store 组合时静默错算；作者判断为按 8 元素/32B 数据块步进而非 1 元素的错配。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：910B4：libdevice 取整配 stride=2/3 读写，fp32/int32/int16/int8（含 masked）写 [0,8,16,...] 非 [0,1,...]；BLOCK≤64 UB 越界出垃圾；stride=1 或 tl.floor 正常。
- **改进措施**：检测 在 910B4 上对比 libdevice.floor 与 tl.floor 的 stride=2/3 输出，检查 dst[0::stride] 是否为连续序列及 BLOCK≤64 的 UB 越界；覆盖 4 dtype、masked/unmasked。；修复 待定（#4038 open，2026-12-24；根因候选为 libdevice 与 strided 访存的 8 元素步进错配，未见修复 PR/发布）
- **来源**：https://github.com/triton-lang/triton-ascend/issues/4038
- **关联**：cross:INF-3206

### TRN-1186 `ascendpytorch_tritonexp_gather_index_select_wrong` torch_npu 大张量 gather 编译图算错

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：编译器 / torch_npu / TE gather lowering
- **原因行为**：npu_index 走上游 index_impl 的间接 load，未用 ops.indirect_indexing；triton_experimental 生成点核算错大张量 gather，index_select 经分解同样中招。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：950DT/bf16 [256,3072]、idx[2048]：x[idx] 与 index_select 均 20/20 错，max_abs≈4.86、num_mismatch≈46050/6291456；单卡复现，跨 seed 状态累积，首个 seed 偶尔正确。
- **改进措施**：检测 在 Ascend 950DT 上以 TORCHINDUCTOR_NPU_BACKEND=triton_experimental 编译 x[idx] 与 torch.index_select(x,0,idx)，bf16 x[256,3072]、int64 idx[2048]，重复多 seed 与同输入多轮执行，逐元素对比 eager；观察是否状态累积且首轮偶发通过。；修复 待定（#6382 closed，2026-12-26；正文给出修复方向：为 aten.index_select 注册 npu_index_select 复用 npu_lowering_index_select，并将 x[idx] 简单前导维 gather 路由到该 indirect_indexing lowering；未见关联 PR/合入，发布未核实）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6382

### TRN-1196 `torchair_shared_weight_broadcast_backward_rounding` TorchAir 共享权重广播反向与舍入梯度错

`故障` · `pending_audit` · `shared` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：编译器 / torchair / matmul_backward/Pow/Cast
- **原因行为**：matmul_backward共享二维右矩阵时输入/上游梯度批次、序列合并不完整，广播反向缺少对缺失批次维与显式单例维求和；低精度输入经前一个Cast、下一个Cast回FP32省略中间舍入；AOT平方反向pow(x,1.0)改写FP32原值
- **影响对象**：梯度；模型权重；训练信号（静默错误）
- **影响详情**：910B2、TorchAir e1cf55b6、CANN 9.2：原版 4 个共享权重用例 3 失败、连续 Cast 2 用例均败；改后 6/6 通过。共享投影 216 行/134632 结果与 CPU 一致；去掉一次幂处理后 48 个梯度 26 个不同（max_abs≈5.96e-8）。
- **改进措施**：检测 在 Ascend 910B2 + TorchAir 上跑 tests/st/torchair_gradient_and_rounding_st.py -k 'shared_weight or roundtrip or float_power or boolean_mask_and_index'，覆盖共享权重广播反向、连续 Cast 往返、平方反向及单侧求导，逐结果与 CPU 参考比对。；修复 修复 PR https://gitcode.com/Ascend/torchair/merge_requests/4328 （open，2026-12-27；需配套 torch_npu/op-plugin 路由分解改动，仅本 PR 不补全跨仓实现；未合入/发布未核实）
- **来源**：https://gitcode.com/Ascend/torchair/issues/1133；https://gitcode.com/Ascend/torchair/merge_requests/4328

## 运行时/执行

### TRN-0020 `fsdp_cpu_offload_rng_tracker_device_mismatch` CPU offload 下 RNG tracker 设备错配致随机值重复

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-09 · 旧号 NUM.11

- **原因对象**：运行时/执行 / pytorch / DTensor RNG tracker 设备谓词
- **原因行为**：DTensor RNG tracker 以 CUDA 设备 fork_rng 包裹随机操作；CPU offload 下 mesh 仍为 CUDA 而存储在 CPU，CPU 随机操作被错路由，退出时无条件恢复 CPU 生成器状态。
- **影响对象**：数值结果；模型权重；可用性/进度（静默错误）
- **影响详情**：FSDP2 开 CPU offload 时触发：offload 后的 CPU 随机操作产生完全相同的值，初始化/dropout 等去相关失效，训练期无 crash、无 NaN；torchtitan 中 lm_head 的 trunc_normal_ 反复得到相同越界值，初始化挂死。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/pytorch/pull/196072；https://github.com/pytorch/torchtitan/issues/4511

### TRN-0048 `lazy_clone_materialization_unordered_on_stream` PyTorch _lazy_clone 物化拷贝不按 stream 排序

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-09 · 旧号 PAR.20

- **原因对象**：运行时/执行 / pytorch / Tensor._lazy_clone 物化拷贝
- **原因行为**：copy-on-write 张量在首次请求可变指针（如 data_ptr()）时才物化拷贝，该拷贝不在当前 CUDA stream 上排序，CUDA graph capture 时也不被录进图。
- **影响对象**：数值结果；输出内容（数值异常）
- **影响详情**：非默认 stream 上物化先于生产 kernel、读到陈旧内存：eager 下随机 CUDA error 与错文本，full CUDA graphs 下确定性 NaN 与错文本；命中链路为 torchtitan vLLM generator + Dist-MoE。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/5125

### TRN-0095 `wrapper_signature_probe_drops_packed_boundaries` verl 能力探测误判 wrapper，critic 丢 packed 边界

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-20 · 旧号 DATA.13

- **原因对象**：运行时/执行 / verl / value 引擎 cu_seqlens 能力探测
- **原因行为**：引擎按外层模块 forward 显式签名探测 cu_seqlens 支持；TRL value-head wrapper 只有 **kwargs，探测为 False，critic 输入被静默省略 cu_seqlens。
- **影响对象**：跨请求/跨样本数据；隐状态（静默错误）
- **影响详情**：Qwen3.5 线性注意力 critic + TRL value-head + FSDP 引擎，SP=1 即触发：同一 microbatch 内独立打包的样本在 critic 线性注意力状态上互相可见；无 crash，数值影响未测量。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7931

### TRN-0124 `replay_graph_diverges_from_train_graph` Megatron CUDA graph 默认捕获范围被静默收窄

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-21 · 旧号 ACT.03

- **原因对象**：运行时/执行 / megatron-lm / CUDA graph attn 捕获范围；重计算/卸载 / megatron-lm / mHC 重算管理器与 MLP tail 检查点
- **原因行为**：#5841 把 ['attn'] 默认 capture range 从整个 _forward_attention 静默收窄为 layernorm+attention，新 gate 误拒旧配置；旧 replay 路径另有三处重算缺陷。
- **影响对象**：隐状态（静默错误）
- **影响详情**：CUDA graph replay 的是另一段子计算，replay 图与训练图结构性分叉，无 NaN、无 crash，只有 golden values 对照才暴露；cuda_graph_modules=['attn'] 的默认配置即受影响，以前合法的配置被新 gate 误拒。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6661

### TRN-0256 `eval_replays_training_captured_graph` Megatron 验证在 eval 下重放训练态 CUDA graph

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-04 · 旧号 OBS.07

- **原因对象**：运行时/执行 / megatron-lm / CUDA graph 在 eval 下的重放判定
- **原因行为**：训练态捕获的 CUDA graph 冻结了分支走向与 buffer 写；eval+no_grad 的普通验证仍重放该 graph 而未回退 eager，MoE router token-count 累积等 buffer 写被带入验证前向。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：无 crash、无 NaN；val loss/metrics 混入训练态副作用，据此做早停、lr 决策或回滚判断时信号源本身是错的。显式推理捕获与 ckpt-forward replay 不在此列。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6992

### TRN-0272 `d2h_dma_madvfree_page_reclaim` NPU D2H 拷贝不清 MADV_FREE 脏标记页被回收清零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：运行时/执行 / torch_npu / aclrtMemcpy D2H 与分配器交互
- **原因行为**：aclrtMemcpy DMA 写 CPU 内存不经 CPU MMU：不设 PTE_DIRTY、不清 MADV_FREE 标签；kswapd 视这些页为干净直接回收，数据清零。
- **影响对象**：数值结果（静默错误）
- **影响详情**：aarch64+NPU+mimalloc2.x下npu_tensor.cpu()间歇性得0；内存压力回收MADV_FREE且DMA写过页；MIMALLOC_PURGE_DECOMMITS=0+madvise(MADV_PAGEOUT)秒级87.6%清零；真实kswapd需root；C直调100%复现
- **改进措施**：检测 D2H 后校验和/CRC；复现脚本监测 LazyFree 页变化。；修复 上游未修。临时规避：用 torch.zeros+copy_ 替代 .cpu()（CPU memset 写入会清 MADV_FREE 标签）；修复建议为 DMA 后对目标页标脏。关联 PyTorch 上游同机制 issue：https://github.com/pytorch/pytorch/issues/200756
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5396；https://github.com/pytorch/pytorch/issues/200756

### TRN-0292 `megatron_gdn_graph_fla_tensor_cache_uaf` Megatron GDN 图回放读已释放 chunk 元数据致错值/越界

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：运行时/执行 / megatron-lm / FLA tensor_cache 元数据生命周期
- **原因行为**：FLA 经 tensor_cache 构建 chunk 元数据：warmup 在捕获外算好，捕获命中缓存录下地址；后续图捕获逐出缓存项且无引用，存储归还池（106 个捕获元数据 98 个已释放），回放时把复用后的字节当索引用。
- **影响对象**：KV状态；数值结果；可用性/进度（静默错误）
- **影响详情**：prefill/mixed 图回放非法内存访问崩溃（确定性，cu_seqlens[10 亿级]）；保活元数据后仍有静默面：h 状态缓冲按 dummy 布局分配，kernel 按活 cu_seqlens 循环越界写 h，512 次回放 52-61 次越界写进图池，无报错。
- **改进措施**：检测 graph 回放后对 h 状态/输出做有限性与已知容量校验；compare-address 审计捕获张量是否已被池回收。；修复 待定（issue open 无评论；方向=捕获期间持有元数据引用（如 pool-external 持久分配）并按活 cu_seqlens 分配 h，未核实上游进展）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8151

### TRN-0295 `ge_big_hbm_logic_addr_overlap_silent_corruption` GE 大 HBM 机型逻辑地址区间重叠致变量区被误判静默损坏

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：运行时/执行 / cann / GE 逻辑地址基址按 32GB 时代比例硬编码
- **原因行为**：逻辑地址基址按 32GB 时代硬编码（FM 64GB/SVM 128GB/Var 128GB），HBM fm 区间按 26/32 比例增长（192GB 卡上限 156GB），GetRtAddress 反查内存类型时误判重叠。
- **影响对象**：数值结果（静默错误）
- **影响详情**：大HBM单卡192/256GB训练/推理，feature map用量越过旧边界>62GB或>126GB，或同图用Host SVM与变量时，变量地址被误判为fm地址，输出错值无报错；特定内存水位以上出现，小规模复现不出，非确定性。
- **改进措施**：检测 大 HBM 卡上出现无法解释的内存类型相关错值时，检查各内存类型用量是否越过 62/126GB 旧区间边界。；修复 修复 MR !5414（open 未合入）：按 256GB 步长重划逻辑基址（Host FM 256GB、Host SVM 512GB、var 768GB），var 判定宽度优先用 OM 记录值，新增 HBM 区间上界断言；UT 39/39 等通过、需真机 CI 验证。https://gitcode.com/cann/ge/merge_requests/5414
- **来源**：https://gitcode.com/cann/ge/merge_requests/5414

### TRN-0403 `msswift_grpo_liger_mm_double_vision_encoder_hang` ms-swift GRPO+Liger 多模态双跑挂起

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：运行时/执行 / ms-swift / GRPO Liger 前向重定向
- **原因行为**：Liger 前向重定向：hook 先在所有 rank 转好 inputs_embeds，lambda 又用原始 pixel_values 再跑一次，vision encoder 被 rank 间不一致地执行两遍。
- **影响对象**：可用性/进度（挂起）
- **影响详情**：混合 text/image batch 下 image rank 两次进 vision encoder、text rank 已前进，默认超时下静默挂起；短超时后 watchdog 显示 4 rank 卡同一 allgather 序号但张量大小两两分组（1769472 vs 24）。
- **改进措施**：检测 首 step 后 rank 间 vision encoder 调用计数对账；watchdog NumelIn 差异模式识别；小 ddp_timeout 冒烟。；修复 待定（issue open 2026-10-22，根因链定位至 _forward_redirection 双跑；规避：--use_liger_kernel false）
- **来源**：https://github.com/modelscope/ms-swift/issues/10410

### TRN-0418 `ascend_pytorch_task_queue_fatal_error_downgrade` torch_npu 任务队列致命错误被降级后续计算假成功

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：运行时/执行 / torch_npu / Repository 异步任务队列错误状态机
- **原因行为**：异步算子失败后原实现首次抛异常时把 ERROR_EXIT 转 CAN_EXIT；消费者退出后后续任务可能被丢弃，但提交与同步不再报告原始错误，上层误用未经计算的输出；重试也假成功。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：任一异步算子设备侧失败后，队列进入半死状态：后续提交/同步不报错，训练继续跑但输出是未计算显存残留；重试同样假成功。实机复现（#4738）以提交不存在的算子触发真实异步错误验证。
- **改进措施**：检测 故障注入（提交不存在算子）后检查后续提交/同步是否持续报错；输出 canary 校验。；修复 修复 MR https://gitcode.com/Ascend/pytorch/pull/48474 （open 未合入：Repository 增加持久故障标志，故障后提交/同步持续抛异常；6 组配置实机验证通过；未核实发布版本）。
- **来源**：https://gitcode.com/Ascend/pytorch/issues/4738；https://gitcode.com/Ascend/pytorch/pull/48474
- **关联**：cross:INF-1681

### TRN-0467 `torchnpu_910_pageable_d2h_sync_contract_break` 经典 910 pageable D2H 同步契约失效读垃圾值

`故障` · `active` · `shared` · `speculative` · `NEW` · 发现 2026-10-27

- **原因对象**：运行时/执行 / torch_npu / pageable D2H copy_ 同步
- **原因行为**：copy_(npu, non_blocking=False) 的同步契约（返回即数据完整）在进程此前执行过 pinned 分配与 Event/Stream 序列后失效：返回即读 pageable 目标拿到未就绪垃圾值；上下文依赖。
- **影响对象**：数值结果（静默错误）
- **影响详情**：经典 910（CANN 9.1.0/torch_npu 2.7.1）上嵌入 pin/event 序列后的 D2H copy_ 即读得 -1.05e-21 级垃圾值；950PR（torch_npu 2.9.1）同探针 0 发现。训练 host 读 loss/指标/权重快照可能拿到部分传输值。
- **改进措施**：检测 关键 D2H 读数前显式 torch.npu.synchronize() 对比；pageable 读回值做 sanity 校验；修复 待定（issue 期望契约不因进程历史失效或文档明示需显式 synchronize；源码定位未给出，open）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/644

### TRN-0538 `ge_half_precision_numpy_view_shape_lost` GE 半精度 numpy 视图 shape 丢失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：运行时/执行 / cann / GE llm 数据半精度 numpy 视图处理
- **原因行为**：GE llm 路径对半精度 numpy 视图的 shape 恢复缺失（PR !5680 标题级：恢复半精度 numpy 视图的 shape 并支持 Unicode 字符串编码，关联 #631/#632）
- **影响对象**：训练样本流（静默错误）
- **影响详情**：半精度数据经 numpy 视图进 GE llm 管线时 shape 信息丢失，样本被错误重塑（标题级信息，具体形态见关联 issue #631/#632）
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ge/merge_requests/5680（open，关联 issue #631/#632）
- **来源**：https://gitcode.com/cann/ge/merge_requests/5680

### TRN-0546 `torch_npu_lazy_call_race_drops_callbacks` torch_npu _lazy_call 竞态静默丢回调

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：运行时/执行 / torch_npu / npu._lazy_call 初始化队列
- **原因行为**：_lazy_call 先查 _initialized 再入队，与 _lazy_init 不共用 _initialization_lock：初始化线程遍历完队列后、置位前，另一线程回调被追加进已消费队列，此后无人消费
- **影响对象**：训练样本流（不可复现）
- **影响详情**：manual_seed/set_rng_state 等经 _lazy_call 延迟执行：多线程首次初始化并发时随机种子或 RNG 状态设置被静默丢失，数据顺序/初始化偏离预期且不可复现；持有初始化锁的模拟复现可稳定构造
- **改进措施**：检测 初始化后断言 _queued_calls 为空；对 seed 生效性做两次采样一致性检查；修复 待定（issue open：建议 _lazy_call 与 _lazy_init 共用 _initialization_lock，重入不死锁）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5744

### TRN-0581 `torchnpu_310p_inner_abort_poisons_process` 310P INNER-ABORT 后同进程 NPU 算子静默返回垃圾值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：运行时/执行 / torch_npu / CANN error-manager 内错中止
- **原因行为**：INNER-ABORT 抛异常后进程继续运行，同进程后续 NPU 算子静默返回未初始化垃圾，属进程态毒化；触发面 7 格：fp64 matmul/addmm/bmm/conv/LayerNorm、bf16 conv/LayerNorm
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：abort 后同进程所有 NPU 计算静默不可信：fp32 matmul 相对误差 8.06e+17、17 案例族全部垃圾；一个 batch 混入一条触发语句则此后 loss/精度全线静默失真
- **改进措施**：检测 abort 后同进程跑已知值探针（如 tanh/matmul vs CPU）即可暴露；运行期在每条 INNER-ABORT 异常后强制进程退出或重建上下文；修复 待定（issue open；对照 A3 同版本 fp64 走干净 op-plugin RuntimeError 且不毒化）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5789；https://gitcode.com/Ascend/pytorch/issues/5788
- **关联**：cross:INF-2352

### TRN-0656 `aclgraph_wait_event_current_stream_guard` aclgraph 跨流 wait_event 守卫按当前流误判

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：运行时/执行 / torch_npu / NPUEvent::block 排空守卫
- **原因行为**：hasCapturesUnderway 由设备级非空收窄为按当前流判捕获：wait_event 在 with stream 内调用时守卫 false、不排空队列，WAIT_EVENT 滞留，侧流未 join 捕获。
- **影响对象**：可用性/进度；数值结果（挂起）
- **影响详情**：侧流后续分配的图私有池过滤条件不命中、回落默认池 (0,0)，replay 出现地址异常服务挂死；同一语义两种写法（wait_event 在 with 内/外）结果不同。
- **改进措施**：检测 多流捕获用例断言分配落在私有池（GRAPH-POOL 打印 match=1）；wait_event 写在 with 块外做对照。；修复 已有修复 PR/MR：https://gitcode.com/Ascend/pytorch/pull/49378（发布状态待核实）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5948；https://gitcode.com/Ascend/pytorch/issues/5933；https://gitcode.com/Ascend/pytorch/pull/49378；https://gitcode.com/Ascend/pytorch/pull/49380

### TRN-0678 `npu_graph_nondifferentiable_output_metadata` graph bridge 常量浮点输出被标记可微

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：运行时/执行 / torch_npu / graph bridge 常量输出标志
- **原因行为**：自定义 Autograd Function 的 forward 未调用 mark_non_differentiable，原本不需要梯度的浮点常量输出被赋予 requires_grad=True 和 grad_fn
- **影响对象**：梯度（静默错误）
- **影响详情**：常量 loss 的 backward 在 eager 应拒绝而 bridge 会执行无数据贡献的反向，甚至创建零参数梯度；与 weight decay 交互引入多余更新
- **改进措施**：检测 检查 (x*w, ones_like(x)) 型混合输出在 bridge 下第二输出的 requires_grad 标志；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49263（open，未发布）：capture 时保留 requires_grad 标志并对分离输出 mark_non_differentiable
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5952；https://gitcode.com/Ascend/pytorch/merge_requests/49263

### TRN-0680 `npu_graph_backward_shared_grad_storage` graphed callable backward 返回共享静态梯度缓冲

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：运行时/执行 / torch_npu / graphed callables bridge
- **原因行为**：backward 返回 b.detach()，与 capture 的静态梯度缓冲共享存储；外部 Autograd 可能直接保留这块存储作为叶子的 .grad，下次 replay 覆盖静态缓冲时前一微批累计梯度或调用者保存的输入梯度也被覆盖
- **影响对象**：梯度（静默错误）
- **影响详情**：多微批梯度累积 w.grad 10 实得 8；调用者保存的输入梯度在第二次 replay 后被改值；连续两次 AdamW 与 eager 不同
- **改进措施**：检测 四微批 x=1,2,3,4 的 w.grad 对账（应 10）；replay 后复读保存的旧梯度张量；修复 修复 PR https://gitcode.com/Ascend/pytorch/merge_requests/49262（open，未发布）：非 None 梯度 b.detach().clone() 到独立存储
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5951；https://gitcode.com/Ascend/pytorch/merge_requests/49262

### TRN-0704 `msrun_signal_exit_success_deception` msrun 中断信号退出码 0 假成功

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：运行时/执行 / mindspore / msrun 进程管理信号处理
- **原因行为**：SIGINT 处理函数 sys.exit(0) 且 SIGTERM 未注册不进清理路径；worker-only 节点 msn_process 为 None 时 kill_all_processes 直接 poll() 抛错
- **影响对象**：可用性/进度；指标/日志（静默错误）
- **影响详情**：被中断的分布式任务以退出码 0 结束、调用方误判成功；worker 节点 SIGTERM 后本地进程不清理（残留占卡）
- **改进措施**：检测 编排层不信任 msrun 退出码，另查 checkpoint 步数/日志尾；CI 用 130/143 期望退出码回归；修复 修复 PR https://gitcode.com/mindspore/mindspore/merge_requests/93390 （open 2026-11-09，master 基线 27ea853f523，修复提交 b924fddb507 未合入）：注册 SIGINT/SIGTERM、退出码 130/143、scheduler 判空；7 参数化回归用例，Linux 多机实测待验证
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29730

### TRN-0713 `cann_aicpu_sched_dead_worker_fake_success` aicpu_sched 已死 worker 假成功任务静默卡死

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：运行时/执行 / cann / aicpu_sched CreateWorker
- **原因行为**：worker 初始化失败路径未把线程状态置 THREAD_EXIT，CreateWorker 的 THREAD_RUNNING 校验识别不了已退出 worker，对其返回成功
- **影响对象**：可用性/进度（挂起）
- **影响详情**：守护进程启动期若某 AICPU 核的 worker 初始化失败（事件订阅或消息队列失败）：仍报启动成功、日志无错误，之后排到该核的任务永远不执行，host 侧同步等待超时，业务无报错卡死，健康检查全绿、定位困难
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/runtime/merge_requests/6157 （open，未发布）
- **来源**：https://gitcode.com/cann/runtime/issues/1357

### TRN-0783 `mindformers_old_gate_aclnn_cache_queue_indexer_drift` ACLNN cache queue 致 DSA1 indexer loss 漂移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：运行时/执行 / mindspore / ACLNN cache queue 配置
- **原因行为**：旧 gate 62791fd0 在默认 aclnn_cache_queue_length 下 DSA1 的 indexer_loss/grad_norm 快速放大，置 queue length 0 后消失
- **影响对象**：训练信号（静默错误）
- **影响详情**：固定 step21 checkpoint 续训到 step70，indexer_loss 与 grad_norm 快速放大，主语言模型 loss 不受影响；换新 gate 9c330863 后默认配置即与关队列逐 step 一致
- **改进措施**：检测 固定 checkpoint 跑 DSA1 长轨迹，比对 indexer_loss/grad_norm 轨迹；切换 ACLNN cache queue 长度做 A/B；修复 升级到修复该 runtime cache 问题的 MindSpore gate 版本（正文 9c330863），或 export MS_DEV_RUNTIME_CONF=aclnn_cache_queue_length:0 规避
- **来源**：https://gitcode.com/mindspore/mindformers/issues/2527

### TRN-0789 `ms_pynative_int_output_grad_metadata` PyNative 未区分 dtype，int32 索引输出也挂反向节点

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：运行时/执行 / mindspore / SetTensorGradMetaData 元数据
- **原因行为**：SetTensorGradMetaData 不检查输出 Tensor 的 dtype，把 int32 索引输出与浮点输出一起挂到同一个 BackwardNode 上。
- **影响对象**：梯度（静默错误）
- **影响详情**：ops.sort 的 indices 显示 requires_grad=True 且 _output_index=1，整数输出被当成可求导；不可求导输出补位不当还会让多输出元数据索引错位。
- **改进措施**：检测 PyNative 下对 ops.sort 等混合 dtype 多输出算子取 grad，打印 indices.requires_grad/_output_index；为 True 即命中；修复 issue 给出修复：SetTensorGradMetaData 只给 float/complex 输出挂反向节点，int/bool 输出保留默认 TensorMeta 占位以免索引错位（状态 open）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29597

### TRN-0978 `mindspore_msadapter_tensor_device` MSAdapter torch.tensor 指定 NPU 仍回 CPU

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：运行时/执行 / mindspore / MSAdapter torch.tensor
- **原因行为**：torch.tensor(data, device='npu:0') 忽略显式设备参数返回 CPU 张量；列表、NumPy 数组与标量均复现。
- **影响对象**：性能/资源；可用性/进度（静默错误）
- **影响详情**：next_gen a0ca6a6234 独立加载验证；设备表与 token ID 索引分处 Ascend/CPU 时（Xing4 Device Engram）后续索引/计算可能报错或悄悄落 CPU；期望显式设备在目标 NPU 构造并保留梯度。
- **改进措施**：检测 在 MindSpore 3.0 Ascend PyNative + MSAdapter 下调用 torch.tensor([1,1,2], device='npu:0') 检查 .device；覆盖列表/NumPy/标量及后续索引/梯度。；修复 待定（#29900 open，2026-12-15；未见 PR）
- **来源**：https://gitcode.com/mindspore/mindspore/issues/29900

### TRN-1061 `msadapter_subclass_requires_grad_override` MSAdapter 外层 requires_grad 覆盖子类梯度标志

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：运行时/执行 / mindspore / MSAdapter Tensor 子类初始化
- **原因行为**：Tensor 子类 __new__ 调 _make_subclass(...,True)，tensor_init_wrapper 对显式 requires_grad=False 又调 _init_subclass_grad 覆盖子类梯度标志
- **影响对象**：梯度（静默错误）
- **影响详情**：next_gen MSAdapter CPU 复现：子类固定传 True 时省略参数得 requires_grad=True，显式 requires_grad=False 得 False（PyTorch 应 True），无异常栈
- **改进措施**：检测 定义 __new__ 固定调用 Tensor._make_subclass(cls,data,True) 的 Tensor 子类，分别省略与显式传入 requires_grad=False，断言两者 requires_grad 均为 True 且源 Tensor 不变；CPU 即可；修复 修复 PR #844（mirror https://atomgit.com/mindspore/mindspore/merge_requests/93730，open，2026-12-18）：移除通用初始化包装，由子类明确转交或自行选择第三参；未核实合入/发布
- **来源**：https://atomgit.com/mindspore/mindspore/issues/29938；https://atomgit.com/mindspore/mindspore/merge_requests/93730

## 集合通信

### TRN-0030 `allreduce_silent_wrong_value` all-reduce 完成但 payload 已错的静默集合通信错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 PAR.02

- **原因对象**：集合通信 / 通用 / 集合通信 payload 数值完整性
- **原因行为**：集合通信正常完成、无 timeout，但 payload 已错（坏 NIC、静默传输损坏、错误的 process group）；NCCL watchdog 只检查活性，不校验数值。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：所有 rank 同步拿到同一份错误梯度，loss 仍平滑，无 timeout 报警；比单个坏 GPU 更难排查。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2407.21783

### TRN-0270 `ccu_allreduce_rank_slot_nondeterminism` CCU AllReduce 槽位随 rank 落位致跨卡归约不一致

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-15

- **原因对象**：集合通信 / cann / CCU GroupReduce 归约槽位落位
- **原因行为**：CCU 引擎 GroupReduce 将本卡输入固定垫底于 GO 内存末槽、远端按 rank 升序占槽 0..N-2，硬件按槽序归约：各卡浮点加法操作数序列随本卡 rank 漂移，同输入不同卡输出 bitwise 不一致。
- **影响对象**：数值结果（不可复现）
- **影响详情**：CCU AllReduce one_shot/2die 浮点 SUM 下同输入各卡输出 bitwise 不相等（2die 两分支计算序列也不同）；整型与 MIN/MAX 不受影响。训练侧表现为跨卡归约结果分叉、不可复现。
- **改进措施**：检测 同输入跨卡 AllReduce 输出 bitwise 对账；确定性模式训练对比。；修复 修复 MR !3607（open）：归约槽位按 rank 落位，各卡操作数序列恒为 (s_0..s_{N-1}) 与 rank 无关；合入后 CCU allreduce one_shot/2die 浮点 SUM 输出将发生预期 bitwise 变化（对齐全卡一致）。https://gitcode.com/cann/hccl/merge_requests/3607
- **来源**：https://gitcode.com/cann/hccl/issues/825；https://gitcode.com/cann/hccl/merge_requests/3607
- **关联**：var:TRN-0012

### TRN-0277 `allgather_recursive_hd_peer_offset` AllGather Recursive HD 非 2 次幂接收偏移读错 peer

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：集合通信 / cann / AllGather Recursive HD 偶数
- **原因行为**：GatherInPartOneToEven 偶数接收分支用本端 rank 而非 peerRank 计算接收切片与远端读取偏移；TransportP2p 接收端发起读时读错 peer 的输出切片并覆盖本端自己的切片。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Recursive HD、非 2 次幂 rank 数（3/5/6/7）、接收端发起读的 P2P/HCCS 链路时 AllGather 输出数据缺失或来源错误；RoCE 路径因发送端写正确切片而掩盖。修复前 HCCS 8 个组合全报内存语义错误。
- **改进措施**：检测 仓库 ST 算法检查器（Checker::Check 内存/数据来源语义校验，DEV_TYPE_910B）；AllGather 结果与参考布局对账。；修复 修复 MR !6017/!6018（open）：偶数接收分支三处 rank→peerRank（本端接收切片、日志偏移、ExecuteRxSync 远端源偏移），并补 HCCS/RoCE ST 回归。https://gitcode.com/cann/hcomm/merge_requests/6017
- **来源**：https://gitcode.com/cann/hcomm/issues/1046；https://gitcode.com/cann/hcomm/merge_requests/6017；https://gitcode.com/cann/hcomm/merge_requests/6018

### TRN-0299 `hccl_single_rank_v_op_displacement_ignored` HCCL 单 rank 路径 V 算子忽略位移错位读写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：集合通信 / cann / SingleRankProc 单 rank 拷贝
- **原因行为**：单 rank 分支对 AllGatherV/ReduceScatterV/AlltoAllV 只按 count 拷贝、直接用原始地址，未应用 displacement，拷贝成功不报错但结果不符算子语义
- **影响对象**：数值结果（静默错误）
- **影响详情**：单 rank 调带非零位移的 V 算子时数据写到错误下标（如 recvDispls={3} 实写到 0、1）或读错片段；缓冲区足够、拷贝成功、无报错，仅数值与语义不符
- **改进措施**：检测 单 rank 单测覆盖三个 V 算子的非零位移用例并检查未涉及区域不变；现有测试未覆盖该组合；修复 待定（issue open，建议按算子类型计算有效源/目的地址后再同址判断与本地拷贝，并补三个 V 算子单 rank 非零位移回归；源码逻辑分析定位，无修复 MR）
- **来源**：https://gitcode.com/cann/hccl/issues/827
- **关联**：cross:INF-1425

### TRN-0351 `msllm_mc2_allgather_base_mm_nan` MC2 融合 all-gather 输出 NaN 污染 loss

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：集合通信 / mindspeed / npu_all_gather_base_mm
- **原因行为**：开 --use-ascend-mc2 后，MC2 列并行线性层里 npu_all_gather_base_mm 的输出整体为 NaN，通信与矩阵乘融合这条路径把中间结果污染成 NaN。
- **影响对象**：数值结果；训练信号（数值异常）
- **影响详情**：qwen3-32b 32k LoRA 训练 loss 变 NaN，改并行度与超参均复现；msprobe 溢出检测首个 NaN 为该算子输出（4096×75968 bf16）；关闭 use-ascend-mc2 后精度正常。
- **改进措施**：检测 msprobe 溢出检测看 npu_all_gather_base_mm 输出；或 A/B 开关 use-ascend-mc2；修复 issue #1393（closed）只给规避：关闭 use-ascend-mc2；未给修复 PR
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1393

### TRN-0361 `msllm_batch_p2o_comm_hccl_group_unbalanced` 开 batch_p2o_comm 后 HcclGroupEnd 未配对

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：集合通信 / mindspeed-llm / optimize_p2p_comm 批量下发
- **原因行为**：推断批量下发路径与 PP 调度实际收发次数/分支不一致，导致 HCCL group 调用不成对，HcclGroupEnd 缺少 HcclGroupStart。
- **影响对象**：可用性/进度（报错）
- **影响详情**：DSv4 整网训练在 recv_forward 的同步点抛 Inner error，PLOG 记 HcclGroupEnd: not in a group call，进程直接退出；关掉该开关即恢复。
- **改进措施**：检测 打开前后对比各 rank 的 HcclGroupStart/End 计数与 P2P 收发次数；PLOG 里筛 hccl_group.cc 的 group 配对告警；修复 issue 只提交复现与 PLOG 定位（closed，未附修复 PR，未核实）；规避是不开 config.batch_p2o_comm
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1525

### TRN-0384 `hccl_nhr_broadcast_uint32_slice_index_underflow` HCCL NHR Broadcast 切片索引 uint32 下溢收发错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：集合通信 / cann / NHR Broadcast 切片索引
- **原因行为**：接收切片索引 (rankIdx - deltaRank + N) % N 在 rankIdx < deltaRank 时 uint32 减法先下溢再提升，非 2 次幂 NHR 组接收切片编号算错，Tx 与 Rx slice 不一致
- **影响对象**：可用性/进度；数值结果（挂起）
- **影响详情**：一端跳过发送、另一端持续等待造成 Notify/CQ 超时；提交者已全量核对该模板内同型下溢风险（未给实机数值对照，无关联 issue）
- **改进措施**：检测 非 2 次幂 rank 数的 broadcast allgather 回归测试（hccl_test rdv）；修复 修复 MR https://gitcode.com/cann/hccl/merge_requests/3724 已 merged（批次状态 merged，2026-10-22；发布版本未核）
- **来源**：https://gitcode.com/cann/hccl/merge_requests/3724

### TRN-0404 `hcomm_allreduce_deterministic_pipeline_misaligned_split` HCCL allreduce 确定性 pipeline 数据切分阈值用错设备数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：集合通信 / cann / AllReduceOperator::Determ
- **原因行为**：确定性 allreduce 判断数据切分是否对齐的阈值使用每聚合域设备数 deviceNumPerAggregation_，而切分应按参与通信的总 rank 数 userRankSize_ 对齐，特定规模下切分对齐判断错误。修复将阈值判断改
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：使用确定性 allreduce 的分布式训练作业，在聚合域设备数与参与通信总 rank 数不同的部署（如多 die/多聚合域组网）下，特定机器/rank 规模时运行正常无报错，但梯度归约结果与正确值有偏差，loss 曲线可能无突变而模型更新方向偏离。
- **改进措施**：检测 同规模确定性 allreduce 与 CPU/单机参考对拍归约结果；跨 rank 一致性校验。；修复 修复 MR https://gitcode.com/cann/hcomm/pull/6258 与 https://gitcode.com/cann/hcomm/pull/6259（均 open，未合入未发布，未核实发布版本）。
- **来源**：https://gitcode.com/cann/hcomm/issues/1122；https://gitcode.com/cann/hcomm/pull/6258；https://gitcode.com/cann/hcomm/pull/6259

### TRN-0520 `hccl_reduce_scatter_v_prod_missing_barrier` HCCL ReduceScatterV 缺 barrier 静默错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：集合通信 / cann / ReduceScatterV AICPU 模板
- **原因行为**：ReduceScatterV 的 RDMA 写后仅 host 线程同步无 device DMA barrier，LocalReduce 可能读到未落盘 slot；非 V 版已修 V 版漏同步
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：多卡训练 ReduceScatterV 做 PROD 或 INT64/UINT64/FP64 归约时结果静默错误，梯度被污染致数值漂移，无报错无超时、随时序偶发；16 卡 INT32 PROD countSize=2097152 实测 exp:2147483647、act:-501334399
- **改进措施**：检测 规约结果与单卡参考对比；对 64 位/PROD 场景跑一致性自检；修复 修复 PR https://gitcode.com/cann/hccl/merge_requests/3805（open，未合入）：与非 V 版 !154 对齐补 HcommBatchModeEnd+Start+HcommThreadJoin barrier 并补 UINT64/FP64 判断
- **来源**：https://gitcode.com/cann/hccl/merge_requests/3805
- **关联**：cross:INF-2263

### TRN-0577 `hcomm_comminitrootinfo_groupmap_unlocked_race` hcomm CommInitRootInfo 竞态访问 hcclGroupMap

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：集合通信 / cann / CommInitRootInfo 线程安全缺失
- **原因行为**：CommInitRootInfo 直接 find/read opbasedCommInfoV2.hcclGroupMap 未按数据结构定义加 groupParamsLock；分级建链多 root 并发调用时 map 访问竞争。
- **影响对象**：可用性/进度（不可复现）
- **影响详情**：Ascend 950/960 分级建链场景（多 root 并发初始化通信域，如多机多卡启动的通信域建立阶段）可能出现通信域初始化异常、建链失败或偶发 hang/崩溃等不确定行为；复现取决于线程时序，相同配置重跑结果可能不同；未见静默错值实测报告，主要风险在建链阶段稳定性。
- **改进措施**：检测 多线程/多 root 并发建链压测（TSAN）；审查通信域初始化调用方的并发拓扑。；修复 修复 MR https://gitcode.com/cann/hcomm/merge_requests/6394 （open，2026-10-31）：补齐线程安全访问封装。未核实发布。
- **来源**：https://gitcode.com/cann/hcomm/issues/1182；https://gitcode.com/cann/hcomm/merge_requests/6394

### TRN-0587 `hcomm_rtsqa5_stale_sqtail_cross_engine_regression` RtsqA5 陈旧 sqTail_ 镜像回退硬件 SQ tail

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：集合通信 / cann / RtsqA5 SQ 提交
- **原因行为**：共享线程有第二提交者时，RtsqA5 用未同步 sqTail_ 镜像写 SQE 并把硬件 tail 从 9 回退到 7，形成 head>tail 非法环形队列态，硬件取未写 slot 报 errorType:9
- **影响对象**：可用性/进度（报错）
- **影响详情**：950/960 平台上 POD 引擎与 RtsqA5 共用通信域线程时，第一次 collective 提交即报 errorType:9 失败；日志可见 ConfigSqTail 把硬件 tail 从 9 拉回 7 的回退动作；禁用第二提交者后一切正常，二分可稳定定位。
- **改进措施**：检测 二分法禁用第二提交者对照；hcomm 侧日志出现 CopySqeBufToSq 后硬件快照 sqHead>sqTail 即命中；修复 修复 MR https://gitcode.com/cann/hcomm/merge_requests/6402（open，未合入）：LaunchTask/TryLaunchTask 前用 QuerySqTail() 读回硬件 tail，镜像不一致时采纳硬件值（未核实合入）
- **来源**：https://gitcode.com/cann/hcomm/issues/1188；https://gitcode.com/cann/hcomm/merge_requests/6402

### TRN-0635 `mindspeed_pp_shape_batch_isend_irecv_race` MindSpeed+Megatron0.18 PP shape 交换读未写入内存

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-06

- **原因对象**：集合通信 / mindspeed / P2PCommunicator shape 交换
- **原因行为**：Megatron 0.18 非 ring 分支 batch_isend_irecv 交换 shape，HCCL batch 内部流竞态使 wait() 返回时 buffer 未写入；MindSpeed 兜底补丁挂旧函数名静默失效。
- **影响对象**：可用性/进度（报错）
- **影响详情**：4 机 TP=2/PP=2/EP=16 + variable_seq_lengths：recv_prev_shape 读到垃圾整数（实测 -4.58e17），torch.empty 抛 SymInt 错误训练中断；EP=16 必现、EP=8 正常；synchronize 兜不住内部通信流
- **改进措施**：检测 variable_seq_lengths/mtp_standalone + EP≥16 多机配置下监控 shape 交换后的张量合法性；开 use_ring 或 batch_comm=False；修复 修复 MR https://gitcode.com/Ascend/MindSpeed/merge_requests/4132 （批次快照 closed，2026-11-05）：P2PCommunicator 类方法补丁改用 _p2p_ops 逐条 send/recv 绕开 batch 通信竞态；合入与否未核实
- **来源**：https://gitcode.com/Ascend/MindSpeed/merge_requests/4132

### TRN-0665 `hcomm_rtsq_baseSqHead_cross_thread_race` hcomm RTSQ baseSqHead 跨线程无同步提前完成上报

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：集合通信 / cann / rtsq_a5 轮询锚点
- **原因行为**：baseSqHead_ 由数据面线程写、后台轮询线程读（约 10ms），非 atomic 无屏障；ARMv8 弱序允许读序重排，先读锚点再读硬件头的顺序无保证；环满等待锚点无刷新者、守卫无自愈。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：step 误判接近一圈前进、newHead 超前 sqDepth-1，PollCompletion 把在途 DbSend 记录判为完成出队、向 CiTracker 上报未完成 CI（提前完成/错序）；环满叠加时空转到 sqFullTimeout 抛 InternalException。
- **改进措施**：检测 弱内存序设备上长时间压测校验 CI 完成顺序；TSAN/竞态检测覆盖轮询路径。；修复 issue 给出修复建议（atomic<u32> release/acquire 或读间 acquire fence；环满等待循环内周期性 RefreshSqHead；PollCompletion 守卫自愈），作者暂不处理（2026-11-06 回复），未见修复 PR（2026-11-07 复核 head de99de1a 未修改）。
- **来源**：https://gitcode.com/cann/hcomm/issues/1243

### TRN-0712 `hccl_ordered_allreduce_tail_rs_temp_overflow` 保序 AllReduce 非整除尾块 ReduceScatter 临时空间越界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：集合通信 / cann / hccl 保序 AllReduce 分块
- **原因行为**：保序 AllReduce 传大数据时，消息不能整除分块且尾块大小逼近 CCL buffer 容量上限，ReduceScatter 阶段临时空间越界，相邻内存被写坏
- **影响对象**：数值结果（静默错误）
- **影响详情**：使用保序 AllReduce（确定性/顺序敏感训练路径）传大数据，消息不能整除分块且尾块大小逼近 CCL buffer 容量上限时触发：通信不报错地完成，相邻内存被写坏，训练随后出现来源不明的数据损坏或随机崩溃
- **改进措施**：检测 待定；修复 master 修复 https://gitcode.com/cann/hccl/pull/3914 已 merged（2026-11-06）；9.2.0 同步 https://gitcode.com/cann/hccl/pull/3968 open 未发布
- **来源**：https://gitcode.com/cann/hccl/issues/923；https://gitcode.com/cann/hccl/pull/3914；https://gitcode.com/cann/hccl/pull/3968

### TRN-0837 `torch_npu_allreduce_avg_fp16_sum_overflow` FP16 AllReduce AVG 求和中间溢出返回 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：集合通信 / torch_npu / HCCL AllReduce AVG
- **原因行为**：AVG 先按 HCCL_REDUCE_SUM 在 FP16 累加、再在接收张量除 rank 数；任一路径和超过 65504 即溢出为 inf，平均值本可表示也返回 inf。
- **影响对象**：数值结果；梯度；模型权重（数值异常）
- **影响详情**：950DT双卡HCCL9.1.0/torch_npu2.10：两rank FP16值48128/60160（和超65504，均值54144可表示），standard/functional/inplace AVG与SUM均返回+inf；FP32 SUM后除2或输入先乘0.5再SUM均得54144。
- **改进措施**：检测 FP16 AVG 梯度同步后检查 inf；用两 rank 输入和 >65504、平均值可表示的夹具与 FP32 对照。；修复 待定（issue open；规避：先乘 1/world_size 再 SUM，或梯度同步改用 FP32/bf16）
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/726

### TRN-0923 `moe_distribute_combine_v2_end_flag_oob_training` MoeDistribute CombineV2 结束标志覆写漏归约

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：集合通信 / cann / CombineV2 结束标志
- **原因行为**：A3 hierarchy 模板写 RDMA_TOKEN_END_FLAG 时未校验写入位置，特定 AIV 核数与 BS 下覆盖相邻 Server 的数据到达标志，通信核提前结束发送。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：A3 双机 RoCE、BS=256/HS=7168/topK=8 BF16：正常 diff≈2.5e-6，异常 0.230352（阈值 1e-5），算子返回成功；50 次循环概率性出现，跨机归约缺 token 数据。
- **改进措施**：检测 A3 双机跑 DeepEP low-latency DispatchV2+CombineV2 50 次，固定每 token 选两 Server 各 4 专家使有效 token 均 256，Combine 输出与 token×TopK 权重和对拍；延迟标志读取可提高复现率。；修复 待定（issue open，2026-12-12，仅源码定位与复现步骤；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9822
- **关联**：cross:INF-2789

### TRN-1012 `npu_batch_isend_irecv_zero_stale_data` batch_isend_irecv 接收全零或旧数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：集合通信 / torch_npu / batch_isend_irecv HCCL
- **原因行为**：910B3 双卡 HCCL 下默认 batch_isend_irecv 在 Work.wait 与 synchronize 返回后仍偶发读到全零或同组上一轮数据；直接调 HCCL 批量接口或独立 isend/irecv 正常。
- **影响对象**：隐状态；数值结果（静默错误）
- **影响详情**：910B3/CANN 9.1.0/torch_npu 2.10.0.post4：1MiB BF16 传输，默认批量发送 11 收到 0、15/16/18 收到上一轮 14，524288/524288 元素错；直接 HCCL 批量 14 正确、独立 isend/irecv 17 正确；无异常。
- **改进措施**：检测 双卡跑 W/A/B 子组循环：每轮发送不同值、接收缓冲预填负数、Work.wait+torch.npu.synchronize 后逐元素对比；并用 backend.batch_isend_irecv 与独立 isend/irecv 对照确认是否默认封装问题。；修复 待定（#6911 open，2026-12-16；默认批量与直接 HCCL 批量行为不同，根因未定位，未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6911
- **关联**：cross:INF-2873

### TRN-1018 `hcomm_hccl_group_multistream_p2p_stale` HcclGroup 多流 P2P 只同步首流读旧值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：集合通信 / cann / hcomm group P2P 流同步
- **原因行为**：HcclGroup 内多 stream 的 HcclSend/Recv 只把首条流记入 sendRecvMainStream，后续流被丢弃且 groupLaunch/HcclGroupEnd 缺流间同步，跨流读写读旧值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B 双进程 s1/s2 各提交一对 Send/Recv：全链路返回 0；s2 接收 buffer 读旧哨兵 -777.0（16/16）或同步后快照仍 -888.0，直到显式同步 s1 后真实 55.0/56.0 才延迟落盘。
- **改进措施**：检测 双进程 HCCL group 内分别在 s1/s2 提交 HcclSend/HcclRecv，消费前不显式同步 s1，检查 s2 接收端是否读到写前旧值；再用 aclrtSynchronizeStream(s1) 验证延迟落盘。；修复 修复 PR https://gitcode.com/cann/hcomm/merge_requests/7903（open，2026-12-17）：sendRecvStreams 记录全部 P2P 流，groupLaunch 前后逐流同步并检查返回码；未合入/未发布
- **来源**：https://gitcode.com/cann/hcomm/issues/1734；https://gitcode.com/cann/hcomm/merge_requests/7903
- **关联**：cross:INF-2937

### TRN-1022 `torch_npu_hccl_premul_sum_tensor_factor_zero` HCCL PREMUL_SUM Tensor 系数归约全零

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：集合通信 / torch_npu / ProcessGroupHCCL 预乘系数
- **原因行为**：allreduce 与 _reduce_scatter_base 预乘只读 double_factor；单元素 Tensor 系数在 tensor_factor，double_factor 默认 0，输入进 HCCL SUM 前已被乘 0。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：950DT 双卡 CANN9.2/torch_npu2.10：all_reduce/reduce_scatter_tensor 用单元素 Tensor 系数返回全零，Python 0.5 正常；288 条 Tensor 记录全错、48 条浮点对照正常，无异常。
- **改进措施**：检测 双卡 HCCL 上分别用 Python float 和单元素 Tensor 创建 _make_hccl_premul_sum 系数做 all_reduce/reduce_scatter_tensor，比较输出；两者不一致即可复现。；修复 修复 PR https://gitcode.com/Ascend/pytorch/pull/51920（open，2026-12-17，已按 #6949 验证 288+48 用例）；另有 https://gitcode.com/Ascend/pytorch/merge_requests/51911（open，跳过 PREMUL_SUM(1.0) 冗余乘法）；均未合入/未发布
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6949；https://gitcode.com/Ascend/pytorch/pull/51920
- **关联**：cross:INF-2918

### TRN-1025 `hcomm_hccl_reduce_group_uninit_root_not_updated` HcclReduce 组调用未初始化字段根未更新

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：集合通信 / cann / hcomm HcclReduce 组路径
- **原因行为**：HcclReduceInner 组入队分支未给 hcclOpInfo.recvCount/op/root 赋值，且 hcclOpInfo 无默认初始化器，字段取栈上残值。
- **影响对象**：数值结果（静默错误）
- **影响详情**：NPU 910B 打包归约（group 内 HcclReduce(root=0)）返回 0 但根节点数据仍是旧值：root 16/16 保持哨兵 -999.0；排查时预填哨兵看是否被写成 30.0。非组调用与组内 AllReduce 正常
- **改进措施**：检测 双进程 HCCL 在 group 区间内调用 HcclReduce(root=0)，root 输出预填哨兵值，检查是否被写成两 rank 之和；同步检查返回码。；修复 待定（#1729 open，2026-12-17，已定位 hcomm 9.3.0/master 的 op_base.cc/op_base_host.cc 与 hccl_group_utils.h；未见修复 PR）
- **来源**：https://gitcode.com/cann/hcomm/issues/1729
- **关联**：cross:INF-2936

### TRN-1026 `hcomm_hccl_group_end_swallow_error_skip_ops` HcclGroupEnd 吞错且后续算子未执行

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：集合通信 / cann / hcomm HcclGroupEnd
- **原因行为**：groupLaunch 忽略 asyncJobLaunch 与 doLaunches 返回值且硬编码返回；HcclLegacyGroupEnd 等多处丢弃错误码返回 HCCL_SUCCESS。
- **影响对象**：数值结果；指标/日志（静默错误）
- **影响详情**：NPU 通信打包提交（HcclGroupStart/End）出错不报且后续结果没更新：组内 BFP16+PROD 返回 start/enq/end=0、asyncErr=0；首算子失败后合法 AllReduce 16/16 保持 -777.0 旧值（对照 10.0）
- **改进措施**：检测 在 group 内提交一个非法算子（如 BFP16+PROD 的 AllReduce）后再提交合法 AllReduce，检查返回码、asyncErr 与输出是否更新；对比非组独立调用应报 HCCL_E_NOT_SUPPORT。；修复 待定（#1730 open，2026-12-17，已定位 hccl_group.cc groupLaunch/HcclLegacyGroupEnd 多处丢弃 CHK_RET；未见修复 PR）
- **来源**：https://gitcode.com/cann/hcomm/issues/1730

### TRN-1051 `hccl_omnipipe_allreduce_tail_shard_offset` HCCL OmniPipe AllReduce 尾分片耗尽后偏移提前

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：集合通信 / cann / OmniPipe AllReduce 切片
- **原因行为**：非对称内存路径上，OrchestrateLoop按本rank负责分片的已处理元素数推进用户缓冲偏移；各rank尾分片长度不等且最后一轮前耗尽时，尾rank下一轮仍为其他有效分片提供输入并接收结果，拷入回写使用提前偏移。
- **影响对象**：数值结果（静默错误）
- **影响详情**：1536 rank、39,566,716 FP32、CCL 200MiB 仿真：尾 rank 第二轮首片访问 [25116,25404) 而非 [25472,25760)，原地 SUM 复读上轮结果并漏写，首异常值 3071（应 1536）
- **改进措施**：检测 对 OmniPipe 三级 AllReduce 构造各 rank 分片长度不等（尾片在末轮前耗尽）的用例，比对每轮读写区间与原地 SUM 输出；检查 count 是否使尾片提前耗尽；修复 修复 PR https://gitcode.com/cann/hccl/merge_requests/5014（open，2026-12-19，Fixes #1205）：OrchestrateLoop 两次本地拷贝统一用 loopOffsetCount×dataTypeSize_；本地 8 rank、每 rank 78,966,785 FP32、200MiB CCL 仿真通过，未做 96 机真机验证、未发布
- **来源**：https://gitcode.com/cann/hccl/issues/1205；https://gitcode.com/cann/hccl/merge_requests/5014
- **关联**：cross:INF-2982

### TRN-1052 `hccl_broadcast_omnipipe_tail_slice_forward` HCCL OmniPipe Broadcast 非等长尾片漏转超发

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：集合通信 / cann / OmniPipe Scatter 切片转发
- **原因行为**：三级 OmniPipe Broadcast 的 Scatter 阶段用 X 轴首步偏移生成收发地址却按 Y 轴偏移裁剪长度；X 轴尾片转发上界只按 root XY 段末尾限幅，未取实际片长
- **影响对象**：数值结果（静默错误）
- **影响详情**：4×4×256（4096 rank）非等长尾片：Y 轴少转 768 B、X 轴多规划 4096 B 超片尾，后续 AllGather 可扩散错数据；等长片正常，离线切片断言复现
- **改进措施**：检测 离线生成非等长尾片 OmniPipe Broadcast 切片计划，断言 X/Y 转发区间首尾相接、不超片尾且覆盖 Z 轴读取范围；ST 新增 BroadcastOmniPipe.ScatterForwardsExactlyTheLastPieceBeforeZ；修复 修复 PR https://gitcode.com/cann/hccl/merge_requests/4994（open，2026-12-18）：按 X 轴实际起点统一计算长度与地址，X 轴转发取 XY 段末尾与本轮实际片长的较小值；本地切片断言通过，未跑完整 CANN 构建/仓内 ST/设备精度测试
- **来源**：https://gitcode.com/cann/hccl/merge_requests/4994

### TRN-1152 `ascend_310p_hccl_broadcast_scatter_silent_noop` 310P3 HCCL broadcast/scatter 静默不生效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：集合通信 / cann / 310P3 HCCL 有根集合通信
- **原因行为**：310P3 HCCL broadcast 正常返回但接收端保持调用前原值；dist.scatter 非源进程部分路径正常返回但接收缓冲全零，另一些隔离路径 HcclScatter 直接报错。
- **影响对象**：模型权重；数值结果；训练轨迹（静默错误）
- **影响详情**：DDP 构造后 rank1 首层权重不变（与 rank0 max_abs≈0.0717）；DTensor distribute_tensor Shard(0) 的 rank1 分片全零；无异常日志
- **改进措施**：检测 310P3 双卡分别跑 dist.broadcast 对照 src 数据、DDP 初始化后比较各 rank 权重、dist.scatter/DTensor Shard(0) 回读分片；检查接收端是否保持原值或全零；修复 待定（#7112/#7113 open，未指向修复 PR；期望不支持时显式报错而非静默成功）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/7112；https://gitcode.com/Ascend/pytorch/issues/7113

### TRN-1160 `hccl_950_aiv_alltoall_allgather_sync_missing` 950 AIV AllToAll/AllGather 缺同步致覆写

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：集合通信 / cann / AIV Mesh 集合通信核
- **原因行为**：950 AIV 对称内存路径：AlltoAll 小档 tag>=2 跳过入口同步即远端写 recvBuf；AllGatherV2 512KB 边界因 >=/<= 重叠关闭消费握手与 BarrierAll
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：较快的 rank 可在对端读取 recvBuf 时写入下一轮数据，或 3 次以上异步 AllGather 复用 ping/pong 槽覆写；#1229 双卡 plog 已实证命中路径，#1228 为静态审计+形式化
- **改进措施**：检测 950PR AIV 模式启用对称内存，按 issue 尺寸（AlltoAll rank2 dataSize 512KB；AllGather len*4=524288B、同流连续异步 3 次）跑 racecheck/plog 并核对 recvBuf 内容；修复 待定（#1228/#1229 open；#1229 建议 L143 改 > 或 L373 改 <；未见修复 MR）
- **来源**：https://gitcode.com/cann/hccl/issues/1228；https://gitcode.com/cann/hccl/issues/1229

### TRN-1161 `hcomm_950_ubmem_subrange_ipc_offset` 950 UB_MEM 子区间别名 IPC 偏移错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：集合通信 / cann / UbMemRegedMemMgr 别名
- **原因行为**：UB_MEM 子区间注册复用父注册 IPC 映射时直接复制父 ipcOffset，未加子区间相对位移；跨进程接收端按新基址+旧偏移访问，落点比目标低 0x7600
- **影响对象**：数值结果（静默错误）
- **影响详情**：父缓冲区 31968B、子区间起点 P+0x7600 时远端访问落到 M+(P-B)，比目标低 30208B；写操作可能改父缓冲区起点、目标信号未更新；仅源码与主机侧地址计算
- **改进措施**：检测 父缓冲区与内部子区间分别注册后检查 GetExchangeDto 的 addr/offset，模拟远端映射后计算访问地址；四卡原子加验证父区未被改；修复 待定（#1790 open，给出 2 处 diff 建议；尚未上板四卡回归）
- **来源**：https://gitcode.com/cann/hcomm/issues/1790

## 并行切分

### TRN-0014 `gtp_wgrad_dtype_breaks_fp32_reduce_contract` GTP 回退 wgrad 以 BF16 归约，破坏 FP32 梯度契约

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 NUM.05

- **原因对象**：并行切分 / megatron-lm / GTP 回退路径的 wgrad dtype
- **原因行为**：GTP 关闭梯度累积融合后 wgrad 走朴素 matmul 回退，dtype 跟随计算精度而非 main_grad，reduce-scatter 在 BF16 中跨 rank 求和后才进 FP32 累加器。
- **影响对象**：梯度（静默错误）
- **影响详情**：开启 --accumulate-allreduce-grads-in-fp32 时无 crash、无 NaN，梯度精度静默劣化，多卡与单卡结果系统性偏差。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6624

### TRN-0027 `simplefsdp_grad_reduce_rounds_fp32_sum_to_bf16` SimpleFSDP 把复制参数梯度的 fp32 和截回 bf16

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-10-10 · 旧号 NUM.18

- **原因对象**：并行切分 / torchtitan / SimpleFSDP 非分片参数梯度归约
- **原因行为**：pytorch#194434 令 FSDP2 非分片参数梯度默认取 reduce_dtype（torchtitan 下即 fp32），SimpleFSDP 以 fp32 求和却把和 round 回 bf16，router gate 梯度同。
- **影响对象**：梯度（静默错误）
- **影响详情**：无 crash；GraphTrainer 与 eager FSDP2 的 TP-replicated 参数（SP norm 权重、router gate）梯度系统性精度分叉，同 ckpt/seed 下 dense 与 MoE 模型从 step 2 起静默不同，A/B 对照结论被污染。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/5171

### TRN-0029 `zero2_bf16_multi_subgraph_incomplete_reduce` ZeRO-2 子模块复用时按计数提前触发归约，多卡静默丢梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 PAR.01

- **原因对象**：并行切分 / deepspeed / ZeRO-2 backward 参数计数触发归约
- **原因行为**：0.18.3 起用参与参数计数推断 backward 结束并触发 ZeRO-2 跨 rank 归约；同一 backward() 中子模块被主损失与辅助损失复用两次时，hook 触发次数与预测计数不符，归约在该参数梯度攒完前开火。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 warning；单卡 bitwise 正确，多卡静默丢一半子图梯度。LR=0 时 loss 与好版本一致，LR 一起主损失约翻倍、辅助项塌向退化解，需单卡对照才能发现。0.18.3–0.19.3 仍受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8224

### TRN-0031 `dp_consensus_washes_out_bad_rank` DP AllReduce 共识把单个坏 rank 的梯度洗进全局更新

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-08-17 · 旧号 PAR.03

- **原因对象**：并行切分 / 硬件 / DP 中单个坏 rank 的梯度
- **原因行为**：单个坏 rank 产出错误梯度，DP AllReduce 将其平均进全局更新；没有副本对照时，错误被「共识」合法化。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：预训练 DP 场景下，全局 grad norm 仅略有偏移，没有任何 rank-local 报警。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2608.11034
- **关联**：var:TRN-0007

### TRN-0032 `stale_placeholder_wgrad_poisons_main_grad` GTP placeholder wgrad 未清零，陈旧值进 main_grad

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 PAR.04

- **原因对象**：并行切分 / megatron-lm / GTP placeholder wgrad
- **原因行为**：GTP 给无梯度参数返回共享 dummy buffer 视图作 wgrad 且不清零；zero_out_wgrad 置位时 DDP post-hook 把它加进 main_grad，上次 backward 的陈旧值混入本 step。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：MTP 共享 embedding 场景下先静默产生错误梯度，dummy buffer 脏到一定程度才出现 NaN；Nemotron-next mxfp8 收敛 A/B 已见差异。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6565

### TRN-0033 `fsdp_degenerate_dp_group_grad_doubling` Megatron-FSDP 退化 DP 组归约使梯度按 2^N 放大

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-20 · 旧号 PAR.05

- **原因对象**：并行切分 / megatron-lm / 退化 DP 组的每 microbatch 归约
- **原因行为**：optim_grads_params 下每 microbatch reduce 对退化为单 rank 的 DP 组（EP=DP 时的 expert-DP 组或 DP=1）也归约，累加 g_k 变成乘 2 再累加，buf_N≈2^N·g。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：N≤约64 时方向正确但巨幅的梯度被 clip 归一，训练看似正常而 expert 更新已错；N=128 时 grad norm=inf，clip 把所有梯度乘约 0，run 以零梯度训练且 skipped iterations=0。关 clip 甚至表面收敛。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/6660

### TRN-0034 `fsdp_size1_mesh_shape_rank_confound` verl fsdp_size=1 致 FSDP1 不同步梯度

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-21 · 旧号 PAR.06

- **原因对象**：并行切分 / verl / device mesh 分片策略推导
- **原因行为**：fsdp_size=1 被表达为 2-D mesh，sharding 策略按 mesh 的 rank 数而非形状推导：FSDP 组 size=1 被判为无需分片，而 FSDP1 的梯度同步寄生在分片 allreduce 中，于是从不同步。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：多 GPU trainer 上 run 正常跑完，loss 下降，grad_norm/entropy/KL 全正常；ckpt 的 rank-0 副本只见过 1/world_size 的数据。生产中 2 个月未察觉：3 个 trainer rank 每次更新只用 48 条采样序列中的 16 条。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7493

### TRN-0035 `sp_kv_head_global_locks_first_model` Ulysses SP 进程级 kv 头数全局锁定为首个模型的值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-23 · 旧号 PAR.07

- **原因对象**：并行切分 / deepspeed / Ulysses SP 进程级 kv 头数全局
- **原因行为**：Ulysses SP 维护进程级全局 _ulysses_num_kv_heads，首次走 uneven-head all-to-all 时按第一个模型的头数 memoize，此后同进程头数不同的模型都按该值切分 all-to-all 布局。
- **影响对象**：隐状态；梯度（静默错误）
- **影响详情**：合法配置、无报错；同进程第二个模型（RL 参照策略或蒸馏 teacher）开 SP 时，其激活/梯度在 SP 边界被错误布局的 all-to-all 静默污染，参照 logprob 已坏，KL 探针与 TIM 校正失真。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8291

### TRN-0037 `cpu_typestring_bucket_skips_allreduce` ZeRO CPU 张量类型串不匹配，梯度 allreduce 被静默跳过

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-04 · 旧号 PAR.09

- **原因对象**：并行切分 / deepspeed / ZeRO 梯度类型串分桶
- **原因行为**：ZeRO-1/2 非连续梯度归约按 torch.{device}.FloatTensor 类型串分桶，CPU 张量类型串 torch.FloatTensor 无设备前缀，永不匹配，bucket 恒空，梯度 allreduce 整体被跳过。
- **影响对象**：梯度（静默错误）
- **影响详情**：CPU 多进程（gloo）路径触发，GPU 不受影响；无 crash、无警告，各 rank 用本地梯度更新。gradient_allreduce_op=mean 时完全不可见，sum 时结果错 world_size 倍，CPU 参考实现/测试会把错值当基线。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8382

### TRN-0038 `traced_all_to_all_zero_backward` compile 下 Ulysses all-to-all 断依赖致零梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-12 · 旧号 PAR.10

- **原因对象**：并行切分 / deepspeed / Ulysses SP all-to-all 交换
- **原因行为**：Ulysses SP 交换以写出参、不返回值的 all_to_all_single 填充 empty_like 输出；torch.compile inline 后无法建模该依赖，导数为零，手写 backward 不运行。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：仅在开 torch.compile 时触发：forward 数值完全正确，无 crash、loss 有限、无警告；q/k/v 投影零梯度，一步更新后参数逐位不变、optimizer moments 为 0，attention 静默停止学习，输出投影/MLP/残差流照常更新。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8491

### TRN-0039 `gtp_expert_grad_overscaled_by_gtp_egtp` Megatron GTP 下 expert 梯度被放大 GTP/EGTP 倍

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-12 · 旧号 PAR.11

- **原因对象**：并行切分 / megatron-lm / GTP 下 expert 梯度缩放因子
- **原因行为**：GTP 下 dense 参数经 gtp_remat 组 AVG 补回 DDP 的 1/DP 缩水，expert 参数只得到 EGTP 轴补偿，残留 GTP/EGTP 伪因子；expert 梯度 prescale 也用了缩小的 DP 组大小。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 NaN、无 crash；默认 EGTP=1 时每个 expert 更新放大 GTP 倍、方向不变，开全局 clip 时被归一掩盖，MoE 与 dense 学习率平衡被打破，只表现为收敛差距；A3B_30B GTP64 实测 grad-norm 偏 8.4×、params-norm 偏 8.7×。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7160；https://github.com/NVIDIA/Megatron-LM/pull/7165
- **关联**：var:TRN-0033

### TRN-0041 `liger_gate_skips_ddp_reducer_hooks` trl DPO/KTO 开 liger 时 DDP 梯度从不同步

`故障` · `active` · `sft` · `verified` · `NEW` · 发现 2026-09-17 · 旧号 PAR.13

- **原因对象**：并行切分 / trl / compute_loss liger 分支
- **原因行为**：开 liger 时 compute_loss 在未包装模型上前向，仅 ZeRO-3/FSDP 走 redirect；plain DDP 下 DDP.forward 不执行，reducer hooks 早退、从不 all-reduce。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：无 error/warning；2×H100 下 liger 开时 25/25 参数跨 rank 梯度不同，N 卡 DDP 退化为 N 个独立单卡跑，保存的 ckpt 只是 rank 0 的，收敛表象正常；分布式测试只断言 exit 0 而漏检。v1.10.0–v1.12.0 受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7245

### TRN-0042 `explicit_pg_collection_group_fallback` Megatron 显式进程组多路径静默回落全局 MPU 组

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 PAR.14

- **原因对象**：并行切分 / megatron-lm / MTP 重算/MoE/LLaVA/CP 进程组选择
- **原因行为**：传入非全局的显式进程组集合时，MTP 重算、MoE padding_mask scatter、CrossAttention、LLaVA embedding 仍用全局组；attention 还把 cp 组覆写回 build-time 组。
- **影响对象**：跨请求/跨样本数据；隐状态（静默错误）
- **影响详情**：无 crash/NaN：重算激活、SP all-gather、eval 分片拿到别的 replica 数据（4-rank 下 MTP 重算得 [0,1,12,13] 而非 [0,1,2,3]）；eval 首 batch 吻合、batch 2/3 误差 0.51/0.29，首 batch 掩盖问题。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452

### TRN-0043 `bridge_wan_gather_default_grad_sums_tp_copies` Bridge Wan SP gather 默认 grad 模式致梯度 ×TP

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 PAR.15

- **原因对象**：并行切分 / megatron-bridge / Wan decoder SP gather
- **原因行为**：Wan decoder 的 SP gather 用默认 tensor_parallel_output_grad=True，backward 做 reduce-scatter，但各 TP rank 算同一完整 loss，相同梯度被求和。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash、无 NaN，forward 输出与 loss 下降正常；decoder 权重梯度恰为 TP 倍（TP=2 时范数 7.89 vs 3.94），有效学习率 ×TP，收敛动态随 TP 度不可比；H100 Wan recipe（TP=2、CP=4、SP）默认中招。
- **改进措施**：检测 待定；修复 修复 PR NVIDIA-NeMo/Megatron-Bridge#7385（draft，2026-12-20 仍待合入/例外标签；若未经 Bridge 合入将随 Wan 迁移移植到 Megatron-LM，跟踪 issue https://github.com/NVIDIA/Megatron-LM/issues/10898）；未发布
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/issues/10898

### TRN-0045 `gradient_reduce_preprocessing_ignores_scaling_factor` MFSDP v1 忽略 scaling_factor 致梯度恒 ×DP

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-19 · 旧号 PAR.17

- **原因对象**：并行切分 / megatron-lm / MFSDP v1 梯度归约预处理
- **原因行为**：MFSDP v1 gradient_reduce_preprocessing 在 average_in_collective=True 时忽略 scaling_factor：梯度平均折进集合通信后，预处理阶段应配平的缩放不再施加。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash；DP=2 repro 中 expert 梯度为 [6,10] 而非 [3,5]（恒 ×2），有效学习率恒 ×DP，loss 照常下降但收敛动态随 DP 度不可比；经 Qwen3.5-35B-A3B MFSDP recipe（EP=2）真实可达。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452

### TRN-0047 `sp_gradient_avg_divisor_splits_across_zero_paths` DeepSpeed SP>1 时 ZeRO 梯度平均除数随归约路径分叉

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-29 · 旧号 PAR.19

- **原因对象**：并行切分 / deepspeed / ZeRO-3 非连续路径梯度除数
- **原因行为**：SP>1 时 ZeRO-1/2 与 ZeRO-3 连续桶路径除以 world_size/sp，ZeRO-3 非连续路径 __avg_scatter_grads 却除以整个 SP-DP 组；#4530 补 SP 因子时漏了后者。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无crash；sp=2时reduce_scatter路径梯度为其余0.5×，ZeRO-3默认走此；contiguous_gradients:true+reduce_scatter:false下超reduce_bucket_size单参数与其余参数除数不同；ALST时ZeRO-1/2步长sp×过量。
- **改进措施**：检测 待定；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8854 （2026-10-18 open 未合入）：__avg_scatter_grads 的 averaging_world_size 除以 sequence_parallel_size，与连续桶路径及 ZeRO-1/2 对齐；修复内含非重复查重说明
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8692；https://github.com/deepspeedai/DeepSpeed/pull/8854

### TRN-0049 `qgz_two_stage_weight_grad_scaled_by_local_ranks` DeepSpeed ZeRO++ qgZ 跨节点权重梯度被放大 L 倍

`故障` · `active` · `shared` · `verified` · `var` · 发现 2026-10-10 · 旧号 PAR.21

- **原因对象**：并行切分 / deepspeed / all_to_all_quant_reduce
- **原因行为**：ZeRO++ qgZ 跨节点 quantized_reduction 对 L 个本地 rank 与 N 个节点两级求和后只除以 N，2-D 权重梯度放大 L 倍；1-D 梯度走 fallback 返回真平均。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash；多节点 qgZ 下权重参数有效学习率放大 L 倍而 bias/norm 不放大，同一 step 内参数间更新尺度分裂、权重量级随节点数漂移，训练曲线无专属信号。4-rank repro：权重返回 −5.0、bias −2.5。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8729
- **关联**：var:TRN-0047

### TRN-0094 `sp_shard_cuts_causal_lm_labels` AutoSP 切 labels 丢边界监督，分片 loss 等权平均

`故障` · `active` · `pretrain；sft` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 DATA.12

- **原因对象**：并行切分 / deepspeed / AutoSP labels 序列分片；损失计算 / deepspeed / AutoSP 分片 loss 聚合
- **原因行为**：AutoSP 按序列维切 input_ids 时对 shift-by-one 的 labels 朴素同维切分，每片丢最后一个 token 的监督并在边界错位；各分片独立 mean 后等权平均，忽略各片有效 token 数。
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：SP>1 时无 crash：每个分片边界丢监督、边界 token 监督错位、分片 loss 加权错值，预训练 loss 带结构性 bias，与 SP=1 基线不可比。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8457；https://github.com/deepspeedai/DeepSpeed/pull/8811

### TRN-0117 `tp_sharded_param_unmarked_skipped_by_grad_norm_filter` softmax_offset 未标 TP 分片致 grad norm 少算

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 OPT.17

- **原因对象**：并行切分 / megatron-lm / softmax_offset 的 TP 分片标记
- **原因行为**：softmax_offset 逐本地 head 创建、实为 TP 分片参数，却未标 tensor_model_parallel；_filter_grads_for_norm 只在 TP rank 0 保留它，其余 rank 梯度被漏计。
- **影响对象**：梯度；指标/日志（静默错误）
- **影响详情**：GPT-OSS learnable attention sink + TP>1 时 grad norm 偏小（2-rank repro 得 3 而非 5），该触发的 clip 被跳过，全部参数裁剪强度漂移；相对误差约 1e-3、随 head 分布变化，无 crash、无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/pull/7530

### TRN-0118 `gdn_shared_out_norm_missing_tp_grad_sum` Megatron GDN out_norm 在 SP 关闭时漏做 TP 梯度求和

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 OPT.18

- **原因对象**：并行切分 / megatron-lm / GDN out_norm TP 梯度求和
- **原因行为**：GDN 的 out_norm 是作用于所有 TP 切分 head 的共享向量；finalize_model_grads 只在 SP 开启或名含 q/k_layernorm 时做 TP 梯度求和，SP 关时它从不 all-reduce。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：GDN + TP>1 + SP 关时各 TP 副本只持部分和，out_norm 权重自第一步起确定性分叉并偏小（20 步 Adam 后两副本差 0.0039）；无 crash、无 NaN，下游 loss 无即时信号。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/pull/7613

### TRN-0286 `zero2_overlap_comm_stream_race_nan_weights` DeepSpeed 0.18.5-9 ZeRO-2 overlap 竞态 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：并行切分 / deepspeed / IPG bucket swap 前的双向流同步被删
- **原因行为**：v0.18.5 起 PR #7805 删掉 IPG bucket swap 前的双向流同步，异步 reduce-scatter 在飞时 buffer 被回收复用；正解 record_stream v0.19.0 才合入。
- **影响对象**：梯度；模型权重；训练信号（数值异常）
- **影响详情**：第 1 步 backward 梯度即 NaN；第 1 个 optimizer step 把 NaN 写进权重，第 2 步起 loss=0。grad_norm 恒 √2（NaN 范数被掩成 -1 后合并），伪值掩盖真实 NaN。
- **改进措施**：检测 grad_norm 恒等于 √(param_group 数)（2 组即 √2）即可判定底层梯度 NaN；或第 2 步起 loss 塌 0。；修复 上游修复 PR #7965 已随 v0.19.0 发布（#8061/#8080 于 v0.19.3 补 torch.compile 多流 producer 场景）；规避：overlap_comm=false 或升级 deepspeed >= 0.19.3。ms-swift install_all.sh 的 "deepspeed<0.19" 约束会精确装进受影响窗口，issue 建议提升约束（open 未合）。https://github.com/deepspeedai/DeepSpeed/pull/7965
- **来源**：https://github.com/modelscope/ms-swift/issues/10372；https://github.com/deepspeedai/DeepSpeed/pull/7965；https://github.com/deepspeedai/DeepSpeed/pull/7805

### TRN-0324 `megatron_fsdp_v1_grad_acc_fusion_wgrad_overwrite` Megatron-FSDP v1 梯度累积融合覆写未分片 wgrad

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：并行切分 / megatron-lm / FSDP v1 local Linear 反向
- **原因行为**：ColumnParallelLinear 在 gradient_accumulation_fusion=True 且 FSDP v1 下，FSDP 反向把 wgrad 写入持久未分片缓冲，覆盖此前 microbatch 已累积值。
- **影响对象**：梯度（静默错误）
- **影响详情**：多 microbatch 梯度累积下权重梯度只保留最后一个 microbatch 的贡献，前一 microbatch 分量被静默覆盖；无报错、无 NaN，梯度数值看似合理但错。单卡 16x16 Linear 双 microbatch（各贡献 8/96）实测应为 104 实得 96。
- **改进措施**：检测 对照关闭 gradient_accumulation_fusion 或启用真实分片的运行，比对逐步 wgrad（issue 提供 16x16 单卡确定性 repro，control 全部通过）。；修复 待定（issue 2026-10-19 open，@mcore-oncall，无修复 PR；repro 脚本带 --fix 对照）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8332

### TRN-0328 `mindspeed_llm_sp_grad_reduce_scatter_residual_chunk_bf16` SP 梯度 reduce-scatter 残块 bf16 归约精度发散

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-10-20

- **原因对象**：并行切分 / mindspeed-llm / SP 梯度 reduce-scatter 残块归约
- **原因行为**：grad reduce-scatter 沿序列维切分；seq_len 不整除 SP world_size 时尾部 residual chunk 单独 allreduce，bf16 多一次 cast 损失，边界 grad 跨 rank 不齐。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：训练 seq_len 从 4096 扩到 4608、开 SP、bf16 时，序号 4096~4608 的 grad 在各 SP rank 间出现量级差异，update 后参数沿 SP 维不统一，loss 逐步发散；日志无异常，需逐 chunk allclose 才看得到。
- **改进措施**：检测 对 _reduce_scatter_along_first_dim 的输出按 chunk 做跨 rank allclose 比较；或临时改 fp32 归约复跑同一 step 对比 loss。；修复 issue 建议把 residual chunk padding 到 align_size 再 allreduce、之后 strip，或 SP 归约改用 fp32；issue 已 closed，未在正文给出对应 PR 与合入版本（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1598
- **关联**：var:TRN-0014

### TRN-0329 `mindspeed_llm_cp_rope_position_offset_tp1_zero` CP+TP=1 时 RoPE position offset 恒为 0

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：并行切分 / mindspeed-llm / CP 下 RoPE position id 初始化
- **原因行为**：cp_rank 的序列偏移依赖 tp_size 分支：TP>1 才按 cp_rank*(seq_len//cp_size) 算，TP=1 时置 0，两个 CP rank 的 rope cos/sin 都从 position 0 起。
- **影响对象**：数值结果；隐状态；训练轨迹（静默错误）
- **影响详情**：CP=2、TP=1 且启用带 RoPE 的 sequence parallel attention 时，两个 rank 的 attention 输出在 CP 切分边界附近对不上；训练不报错、不出 NaN，精度与单卡/CP=1 对齐不上，长序列位置语义整体错位。
- **改进措施**：检测 打印各 CP rank 首个 token 的 position id 与 rope cos/sin 头部值，按 cp_rank*(seq_len//cp_size) 对账；或对比 CP=2 与 CP=1 的 token 级 hidden state。；修复 issue 建议把 cp_offset 的计算与 tp_size 解耦，只由 cp_rank 与 cp_size 决定；issue 已 closed，正文未给出对应 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1599

### TRN-0336 `mindspeed_te_rowparallel_parallel_mode_none_still_comm` parallel_mode 置空后仍做 TP 通信

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：并行切分 / mindspeed / TE RowParallel 通信判定
- **原因行为**：TERowParallelLinear 未处理 parallel_mode=None：非序列并行仍调 matmul_all_reduce、序列并行仍调 matmul_reduce_scatter，而置 None 的语义是不做 TP 通信。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：开 moe_shared_expert_overlap 时 mcore 把共享专家的 linear.parallel_mode 置 None 期望跳过 TP 通信，实际仍重复 all-reduce/reduce-scatter，共享专家输出被多归约一次导致结果错，无报错。
- **改进措施**：检测 开 moe_shared_expert_overlap 后比对该层的通信次数与关闭 overlap 的等价配置；对比 TP=1 与 TP>1 的共享专家输出。；修复 issue 建议在 TERowParallelLinear.forward() 中检测 self.parallel_mode is None，切到无 TP 通信的 matmul 路径；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/209
- **关联**：cross:INF-0373

### TRN-0347 `mindspeed_cp_pad_data_negative_seq_len` CP 长序列 pad_data 把 -1 填充算进序列长度

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：并行切分 / mindspeed / context_parallel pad_data
- **原因行为**：pad_data 对含 -1 占位的 actual_seq_len 直接 torch.diff，算出 -166 这类负段长，再用它构造 arange(start,end) 时上下界与 step 符号矛盾。
- **影响对象**：可用性/进度；训练样本流（报错）
- **影响详情**：长序列 + CP=4 的 SFT 取 batch 时崩：actual_seq_len=[19,165,-1,...] 使 per_seq_lens 出现 -166，start=192/end=26，抛 upper bound 与 step 符号矛盾。
- **改进措施**：检测 在 pad_data 打印 per_seq_lens，检查是否出现负段长（actual_seq_len 尾部 -1 占位）；修复 issue #165（open）未给修复；须在 torch.diff 前剔除 -1 padding 项
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/165

### TRN-0355 `msllm_tnd_cp_empty_rank_collective_desync` TND+CP 空 rank 跳过 indexer 反传致挂起

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：并行切分 / mindspeed-llm / DSv4 CSA indexer CP 分支
- **原因行为**：CP 下某 rank 的 KV 段全短于 compress_ratio 就跳过 indexer/compressor 与索引 loss 反传，非空 rank 仍发 CP all_gather，两边梯度 bucket 不一致。
- **影响对象**：可用性/进度；梯度（挂起）
- **影响详情**：空 rank 场景下 backward collective 顺序不一致直接 hang；空 rank 还缺 indexer/compressor 的 grad hook 与 bucket，用 dummy KV 硬闯会 shape 校验失败或非法索引。
- **改进措施**：检测 统计各 rank 的 compressed KV 段数，空 rank 与非空 rank 的 loss tracker key、grad bucket 顺序比对；修复 issue #1895（closed）给出方案：_ZeroGradientAnchor 造显式零梯度、_EmptyIndexerLossCommunicationAnchor 让空 rank 参与 CP collective、gather_tnd_local_num() 统一 dtype/shape/process group
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1895

### TRN-0468 `mindspeed_cp_eod_zigzag_layout_mismatch` MindSpeed CP EOD zigzag 切分布局不一致致 loss/

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：并行切分 / mindspeed / CP KV all-gather 切分
- **原因行为**：reset-attention-mask+causal+all_gather+CP>1 组合下 batch 路径用 zigzag 切分，而 TENPU THD all-gather 要求各 rank 持连续分片。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：loss 与梯度偏差，部分数据下 grad_norm 接近 CP=1 基线的一半；无报错，训练持续运行。
- **改进措施**：检测 CP>1 与 CP=1 基线对比 loss/grad_norm；EOD 多文档数据下 grad_norm 偏差可观察；修复 已修复：https://gitcode.com/Ascend/MindSpeed/merge_requests/4109（merged，2026-10-27）+ !4110（26.2.0 分支）——该组合回退顺序切分，同步处理 tokens/labels/loss_mask/position_ids；修复后 CP=4 vs CP=1 连续 50 步 loss 最大绝对差 6.8e-4、grad_norm 最大相对差 0.169%
- **来源**：https://gitcode.com/Ascend/MindSpeed/merge_requests/4109

### TRN-0472 `deepspeed_autotp_mq_kv_replica_drift` DeepSpeed AutoTP 多查询 K/V 副本梯度不归约致漂移

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：并行切分 / deepspeed / AutoTP fused QKV 切分
- **原因行为**：_bigcode_type_transpose 给每 rank 返回其 query 切片拼接整块共享 K/V 行；各 rank 对复制 K/V 行算出部分梯度，column-parallel 的权重梯度留本地
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：TP>1 下 c_attn.weight/bias 的 K/V 行在各 rank 间漂移：实测 TP2 一步后 rank0/rank1 的 K/V 行梯度与单卡相对误差 0.81/0.61（rank 求和后 2.7e-7 证明梯度本可对齐）；训练静默发散于单卡结果。
- **改进措施**：检测 对比 TP>1 与单卡的 c_attn K/V 行梯度；各 rank K/V 行参数逐 step all-gather 对比；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8928（merged 2026-10-30T01:04:53Z，issue 同刻 closed）；发布版本未核实
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8927；https://github.com/deepspeedai/DeepSpeed/issues/9156

### TRN-0504 `megatron_expert_wgrad_overlap_ddp_stale_grad` Megatron 专家 wgrad overlap 下 DDP 旧梯度重复累加

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：并行切分 / megatron-lm / get_megatron_ddp_config
- **原因行为**：专家 wgrad overlap 使 DDP 挂 autograd 钩子而非 backward_dw 钩子：专家 param.grad 永不清零，旧梯度下次迭代再累加进 main_grad。
- **影响对象**：梯度（不可复现）
- **影响详情**：Nemotron 3 Nano 2×GB200 EP8 HybridEP：开该选项后每次运行自第 2 迭代起 grad norm 都不同（该选项时才现）；旧梯度重复进 main_grad，专家权重梯度错。
- **改进措施**：检测 对比开/关该选项的逐步 grad_norm（第 1 迭代一致、第 2 迭代起分歧为指纹）；检查专家参数 param.grad 是否跨迭代残留；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8613（open，2026-10-28）——DDP 在 backward_dw 处注册专家梯度钩子（对齐 --delay-wgrad-compute 既有机制）
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8613

### TRN-0513 `mfsdp_v2_backward_prefetch_stale_weights` Megatron MFSDP v2 预取错序静默用旧权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：并行切分 / megatron-lm / MFSDP v2 prefetch
- **原因行为**：MFSDP v2 按静态注册序预取，模块执行序与注册序不同时反向序预测错误，对已完成 post_backward 的模块重复预取且不释放 gather，step 后该模块权重不换新也不报错
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：从第二步起部分模块用 step 前的旧全量权重做前向/反向，loss 逐步漂移（2 GPU fp32 SGD 实测 5 步 max|Δloss| 2.27e-3），无任何报错或警告
- **改进措施**：检测 对比 prefetch 关闭前后的 loss/梯度；检查 step 后 Parameter 是否仍为 unsharded 状态；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8687（open，未合入）：FsdpContext 用 weak set 记录本趟已完成 post_backward 的模块并跳过对其预取
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8687

### TRN-0550 `deepspeed_sequence_tiled_compute_inplace_grad_division` SequenceTiledCompute 原地除共享入梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：并行切分 / deepspeed / TiledCompute backward
- **原因行为**：SequenceTiledCompute.backward 对传入梯度原地 /= shards：tiled+other 复合 loss 下 autograd 把同一张量发给两分支，另一项梯度也被除 shards 倍
- **影响对象**：梯度（静默错误）
- **影响详情**：把 sequence_tiled_compute 输出与任何其他项相加且 output_reduction=mean 时，另一项梯度被静默除以 shards；TiledMLP 不改写入梯度、TiledFusedLogitsLoss 只除自己的张量，无此缺陷；CPU 测试修前失败、修后 26 通过
- **改进措施**：检测 对 tiled+other 复合 loss 与单卡参考对拍梯度；检查 autograd 传入梯度是否被原地修改；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8960（open，改为 out-of-place 除法，未合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8960

### TRN-0588 `mindspeed_ms_all_to_all_forward_splits` MindSpeed 适配层 all_to_all split_sizes 缺陷

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：并行切分 / mindspeed / all_to_all_forward 适配层
- **原因行为**：split_sizes 已是 Python list 时仍调 .tolist()（AttributeError）；且 input 一行错误判断 output 是否为 None，input=None 时可触发 None.tolist()
- **影响对象**：可用性/进度（报错）
- **影响详情**：传 list 形式 split_sizes 调 all_to_all_forward 抛 AttributeError；input_split_sizes=None 时可能调 None.tolist()。240 次对照中 60 次触发。2.3.0/26.1.0 存在，26.2.0 已移除适配文件。
- **改进措施**：检测 传入合法 list 的 split_sizes 调用 all_to_all_forward 直接暴露 AttributeError；修复 issue 建议 int(x) 列表推导分别判 None（社区修复脚本在案）；26.2.0_core 分支起该适配文件已移除（版本核查在 issue 内）
- **来源**：https://atomgit.com/mindspore/mindspore/issues/29708

### TRN-0597 `mindspeed_sp_column_linear_bias_lost` MindSpeed SP 列并行 forward 丢失 bias 项

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：并行切分 / cann / ColumnParallelSeq.forward
- **原因行为**：ColumnParallelSeq.forward 把 None 作 bias 传给 allgather_matmul 且此前省略独立 bias 加法——传入 bias 整个丢弃；影响 FP8 开与关，非 FP8 GEMM 缺陷
- **影响对象**：数值结果（静默错误）
- **影响详情**：SP+TP 列并行线性层带 bias 的 forward 输出缺 bias 项；历史 12 个零权重前向用例 2 failed/10 passed，修复后（补一次显式 bias 加法）24/24 通过，非零权重 forward/backward 的 dX/dW/dbias 零容差通过
- **改进措施**：检测 SP+TP 列并行层非零 bias 的 forward 对照单卡（fix 后 A/B 每 rank 24 PASS）；检查输出对 bias 的偏导 dbias；修复 修复 PR https://gitcode.com/Ascend/MindSpeed/merge_requests/4128（open）：两行源码修复，传入 bias 显式加一次，对齐非 SP 路径；skip_bias_add 语义不变。测试为真实 NPU 双 worker 直调（Ascend950DT/CANN9.1.0/torch2.7.1），官方 CI 与 maintainer review pending
- **来源**：https://gitcode.com/Ascend/MindSpeed/merge_requests/4128

### TRN-0682 `megatron_mfsdpv1_bucket_free_before_reduce` MFSDPv1 梯度桶在归约完成前被释放复用

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：并行切分 / megatron-lm / GradReducePipeline 桶生命周期
- **原因行为**：1F1B overlap 下部分梯度 hook 跑在通信流上释放了默认流分配的桶；caching allocator 立即向分配流归还内存，默认流可在归约仍在读时复用
- **影响对象**：梯度；训练轨迹（数值异常）
- **影响详情**：临时桶内存被提前复用导致梯度损坏——wrong losses 或 NaN
- **改进措施**：检测 overlap_moe_expert_parallel_comm + MFSDPv1 下 watch 无故 loss 错/NaN；asan/流依赖检查；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9114（open，未发布）：DataParallelBuffer 记录分配流，释放前使该流等待归约事件
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9114
- **关联**：var:TRN-0286

### TRN-0686 `ds_oversized_grad_stream_lifetime` ZeRO-1/2 超大梯度内存提前归还流复用坏梯度

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：并行切分 / deepspeed / 超大梯度流生命周期
- **原因行为**：超大梯度保留自身存储且从不重绑到 IPG bucket；归约入队后非 owner rank 立即清引用，allocator 归还存储被计算流复用而归约流仍在读
- **影响对象**：梯度（数值异常）
- **影响详情**：归约流读到被复用内存（如重计算的激活）corrupt 梯度；8 卡 0.19.1 step3 权重 NaN，master 上归约梯度出现 3.4e38（bf16 max）致更新被跳过
- **改进措施**：检测 overlap_comm=true + 参数大于 reduce_bucket_size 的配置 watch 早期 NaN/跳步；对超大参数梯度做归约前后 checksum；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/9031（open，未发布）：超大梯度的归约记录 reduction stream
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/9031
- **关联**：var:TRN-0286

### TRN-0702 `megatron_lite_overlap_param_gather_stale` Lite overlap_param_gather 读上一步参数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：并行切分 / megatron-lm / DDP 参数预取 hook 覆盖
- **原因行为**：分布式优化器分片下 forward pre-hook 只覆盖被调用模块的参数；router gate 权重与 embedding 以 functional 方式使用绕过 hook；ckpt 保存/导出在 forward 外读参数
- **影响对象**：模型权重；隐状态（静默错误）
- **影响详情**：非持有 rank 的 router gate 与 embedding 用上一步参数计算，前向静默偏差；保存/导出可能写入未完成 all-gather 的分片值
- **改进措施**：检测 optimizer step 后强制 sync 再前向对拍；保存的 ckpt 与训练态参数 checksum 对账；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9056 （[dev] open，2026-11-06）：gate/embedding 移入 _RouterGate/_LookupEmbedding 模块 forward；保存前 sync_overlapped_params；774/771 单测通过
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9056

### TRN-0705 `megatron_gtp_eager_rs_ticket_buffer_share` GTP eager 归约票据共享输出缓冲错梯度

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：并行切分 / megatron-lm / GTP wgrad RS 票据缓冲
- **原因行为**：GTPWeightCache.release() 归还缓冲但保留 slot.buf，同 RS cache key 的两个 eager wgrad reduce-scatter 票据共用一个 pending 输出缓冲，后发 RS 覆写前者结果
- **影响对象**：梯度（静默错误）
- **影响详情**：eh_proj 的 depth-2 梯度被 linear_proj 的 depth-1 梯度替换，deterministic-mode 与同步 RS 参考平方范数差至 49%，loss 有限无报错
- **改进措施**：检测 --deterministic-mode 下与同步 RS 参考逐参数对拍 main_grad；审计同 RS cache key 且无 _buf_parity 隔离的权重对；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9124 （open，2026-11-09）：含复现条件与机制分析；合入未核实
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9124
- **关联**：var:TRN-0286

### TRN-0738 `ds_zero1_window_sum_comm_dtype_rounding` DeepSpeed ZeRO-1 窗口和在归约前舍入到通信 dtype

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：并行切分 / deepspeed / ZeRO-1 allreduce_bucket
- **原因行为**：ZeRO-1+16bit 模型+fp32 梯度累积时，fp32 窗口和在 all-reduce 边界被一次性舍入到 communication_data_type（默认随模型 bf16），累积精度丢弃。
- **影响对象**：梯度（静默错误）
- **影响详情**：16 个微步、梯度本身在 bf16 精确的构造下，step() 前窗口和相对最大误差 2.4e-3（ZeRO-2 同配置为 0；a4c989b7 起既有，非 #9044 回归）。
- **改进措施**：检测 对 ZeRO-1 fp32 累积配置在 step() 前读取窗口和与 fp64 参考对账（tests/unit/v1/zero/test_zero_offload_accum_precision.py 已有该测试形态）；修复 待定（issue open；提案：communication_data_type 未显式设置时 ZeRO-1 按 gradient_accumulation_dtype 归约，显式设置保留现义——代价是这些配置 all-reduce 字节翻倍）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9047

### TRN-0744 `meg_gtp_external_ga_incomplete_gradient` Megatron GTP 外部改 GA 提前发布不完整梯度

`故障` · `active` · `rl` · `speculative` · `NEW` · 发现 2026-11-12

- **原因对象**：并行切分 / megatron-lm / GTP 输出头梯度累积优化
- **原因行为**：输出头梯度累积优化假设反向贡献数恒定，microbatch calculator 显示固定调度或未初始化时复用上一迭代计数触发提前归约；外部 RL 框架改 GA 不更新该 calculator，假设被打破。
- **影响对象**：梯度（静默错误）
- **影响详情**：GA 增大时在重叠 DDP 同步下发布不完整梯度（可多次 RS、DDP 梯度错），GA 减小时归约延迟到 finalization——RL+GTP 训练梯度静默错或同步退化。
- **改进措施**：检测 外部改 GA 的回归（2→4 带重叠 DDP）比对梯度与逐份累积参考；GTP+RL 下监控每步 RS 次数；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9349（open）：改为在当前累积窗口内正向计数，非流水 schedule 自动在最后一次 backward 前调 finish_gtp_wgrad_forward() 保早归约与重叠；含外部改 GA（2→4）回归测试
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9349

### TRN-0771 `torchtitan_parallelize_unties_tied_embeddings` torchtitan 并行化拆开 tied 权重致 embedding 不更新

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-17

- **原因对象**：并行切分 / torchtitan / _spmd_distribute_state
- **原因行为**：_spmd_distribute_state 注册 nn.Parameter，断开 tok_embeddings 与 lm_head 的别名；init_states 在 to_empty() 后才重新 tie，FSDP2 已按两份参数切分
- **影响对象**：模型权重；梯度（静默错误）
- **影响详情**：vocab/tp 不能被 dp_shard*cp 整除时两份 tied 权重各打 padding，优化器只更新 lm_head 副本，padded shard 上的 embedding 行永不更新；无 padding 时 tied 权重被 all-gather/reduce-scatter 两次
- **改进措施**：检测 对比 embedding 与 lm_head 权重在若干 step 后是否仍逐位相同；检查 FSDPParam 数量（tied 组应为 2 而非 3）与 padded shard 行的更新情况；修复 修复 PR https://github.com/pytorch/torchtitan/pull/6144 于 2026-11-18 closed 未合入（merged_at=None），修复未落地
- **来源**：https://github.com/pytorch/torchtitan/pull/6144
- **关联**：var:TRN-0237

### TRN-0858 `megatron_ddp_double_reduce_multi_optimizer_instances` Megatron 多优化器实例下梯度桶每步归约两次

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：并行切分 / megatron-lm / param_and_grad_buffer
- **原因行为**：多优化器实例（I≥2）、overlap_grad_reduce 与 PP 的 align_grad_reduce 同开时，同一 bucket 的 reduce-scatter 与实例间 all-reduce 每步各发两次。
- **影响对象**：梯度；模型权重；训练轨迹（静默错误）
- **影响详情**：多优化器实例I≥2、overlap_grad_reduce、PP/VPP+align_grad_reduce时，非交错调度除首stage外、VPP全stage梯度尺度错误；默认约(I+1)/N，calculate_per_token_loss约I+1倍，grad norm/clip混用不同尺度。
- **改进措施**：检测 对比多优化器实例开关前后的 grad norm；统计每步 bucket 的 reduce-scatter/all-reduce 次数；修复 Draft PR #10059（open，未合入）加 dispatch flag 并补 2-instance 回归；#10032 在同文件加 grad_reduce_started，两者需共享同一 flag（未核实）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10041；https://github.com/NVIDIA/Megatron-LM/pull/10059；https://github.com/NVIDIA/Megatron-LM/pull/10032

### TRN-0860 `msswift_contiguous_cp_sequence_logp_boundary` ms-swift 连续 CP 下序列 logp 汇总串样本

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：并行切分 / ms-swift / rlhf_mixin.get_logps
- **原因行为**：get_logps 与 DPO 的 RPO 边界用 cu_seqlens//cp_size 映射 packed 序列；该式只对 zigzag CP 成立，contiguous CP 下相邻样本 logp 互相混入。
- **影响对象**：训练信号；梯度；模型权重（静默错误）
- **影响详情**：padding_free + cp_partition_mode='contiguous' + CP>1 时，chosen/rejected 的序列 logp 相互混入，DPO loss 静默错误；首步 loss≈ln2 的 sanity check 因 policy/ref 同错而照样通过。
- **改进措施**：检测 CP>1 与 CP=1（或 zigzag）的序列级 logp 对拍；检查 contiguous 模式的 cu_seqlens 映射是否用 cp_rank*local_len 偏移；修复 作者称将提 PR 增加 get_local_cu_seqlens_cp（contiguous 用 (cu_seqlens-cp_rank*local_len).clamp；未见 PR，未核实）
- **来源**：https://github.com/modelscope/ms-swift/issues/10678

### TRN-0974 `deepspeed_zero1_moe_expert_grad_allreduce` ZeRO-1 MoE 专家梯度跨全 DP 归约

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：并行切分 / deepspeed / ZeRO-1 MoE grad reduce
- **原因行为**：ZeRO-1 在 contiguous_gradients=false 时 allreduce_no_retain 未传 process_group，MoE 专家梯度改用整个 DP group 归约。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：fp32、2 rank、ep_size=2 且 contiguous_gradients=false 时，两个专家参数更新均匹配 G0+G1（两个 rank 参考梯度之和）到六位小数；contiguous_gradients=true 时两者与各自参考差 <=2.7e-8。
- **改进措施**：检测 ZeRO-1 + MoE ep_size>1 时对比 contiguous_gradients=true/false 下各专家梯度与单专家参考；检查 reduce 用的 process_group。；修复 待定（#9314 open，2026-12-15；报告者定位 reduce_ipg_grads -> buffered_reduce_fallback -> allreduce_no_retain）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9314

### TRN-0998 `deepspeed_tiledmlp_chunk_shards_zero_no_reduce` TiledMLP 分片不足致 ZeRO 漏归约梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：并行切分 / deepspeed / TiledMLP 梯度就绪标记
- **原因行为**：TiledMLP.backward 只在 i+1==请求的 shards 时置 ds_grad_is_ready；torch.chunk 返回片数少于 shards 时标记永不置位，ZeRO 不把该梯度放进归约桶。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：2 rank、每 rank 5 token、shards=4：ZeRO-1/2 两步 SGD 后 TiledMLP 权重偏离普通 DP 4.0e-2（普通路径 0）；单步 ZeRO-2 gate_proj/down_proj 仅与本 rank 局部梯度一致，ZeRO-3 三投影权重不动；无报错。
- **改进措施**：检测 对比 TiledMLP 与普通 MLP 在 ZeRO-1/2/3 下的跨 rank 梯度：用 token 数不能整除 shards（5 token、shards=4）并检查 ds_grad_is_ready 是否在最后一片置位。；修复 待定（#9321 open，2026-12-16；修复方向为 shards=len(x_shards) 按实际分片数判末片，未见 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9321

### TRN-1003 `torchtitan_tp2_nosp_norm_grad_double` torchtitan TP2 无 SP 时 norm 梯度翻倍

`故障` · `active` · `pretrain；rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：并行切分 / torchtitan / norm/MTP 投影 sharding 声明
- **原因行为**：TP=2 且 enable_sequence_parallel=False 时，Qwen3.5 attention_norm 和 DeepSeek V3 MTP 投影将 weight 标为 tp=R、input 标为 tp=I。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：CPU 复现：Qwen3.5 attention_norm.weight 与 DeepSeek V3 MTP eh_proj.weight 梯度范数为单 rank 的 2.000×，其余 1.000；改 sharding 为 I 后 83/83、88/88 梯度恢复 1.000；0.4.0 亦复现。
- **改进措施**：检测 在 TP2/SP off 下对比单 rank 所有参数梯度范数；检查 Qwen3.5 attention_norm 与 DeepSeek V3 mtp_projection 的 sharding_config 中 weight tp 是否为 I；单测可用 CPU threaded 进程组复现。；修复 待定（#6843 open，2026-12-16；维护者 aditvenk 认为提议修复合理并邀请 PR；修复为 attention_norm 用共享 norm_sharding_config、mtp 投影 weight 在 enable_sp=False 时改 tp=I；未见 PR）
- **来源**：https://github.com/pytorch/torchtitan/issues/6843

### TRN-1034 `deepspeed_moe_ulysses_sp_token_mix_grad_div` DeepSpeed Ulysses SP MoE 混 token 梯度多除 SP

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：并行切分 / deepspeed / Ulysses SP MoE 分派/梯度
- **原因行为**：SP group 被旧 model-parallel accessor 当成 TP：MOELayer 跨 SP rank 交换 capacity slot；专家梯度 divisor 取 world 而非 world/SP。
- **影响对象**：隐状态；梯度（静默错误）
- **影响详情**：2rank(SP=2,DP=1)两专家默认路由：rank1token4/5/7得rank0token0/1/2专家输出，token3/6空槽，ZeRO-0/1/2均发生；fp32ZeRO-0下expert0梯度范数0.529184，ZeRO-1/2为1.058368，多除SP=2，gate不变。
- **改进措施**：检测 2 rank SP=2 DP=1 小 MoE：每 rank 填不同 token 输出与专家梯度范数，与单 rank/DP 跑法对拍；检查 parallel_state_sp 下 MOELayer 的 model-parallel group 与梯度 divisor。；修复 待定（#9324 open，2026-12-17；报告者给出修复思路，未开 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9324

## KV缓存

### TRN-0346 `msllm_kvcompress_fp32_compressor_recursed_cast` MindSpeed-LLM kv-compress 误压 fp32 权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：KV缓存 / mindspeed-llm / Float16Module 与 wkv/wgate
- **原因行为**：开 --kv-compress 时 Float16Module.__init__ 对整个模块递归 cast 到 bf16，把按 fp32 构造的 compressor wkv/wgate 一并降精（设计计算保持 fp32）。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：--kv-compress 训练 DeepSeek-V4 时 compressor 的 wkv/wgate 以 bf16 参与计算，与设计的 fp32 计算路径偏离，精度静默损失；无报错。
- **改进措施**：检测 训练初始化后打印 compressor wkv/wgate dtype（应为 fp32）。；修复 修复 MR https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5176（open）：新增 compressor2fp32_fp16module_init_wrapper，在 Float16Module.__init__ 后把 compressor wkv/wgate 重新 cast 回 fp32，经 CSAFeature.register_patches 按 --kv-compress 门控注册（沿用 dsa_indexer/mhc fp32-init wrapper 同款机制）；验证 py_compile + patch 叠加，NPU 端到端未运行。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5176；https://gitcode.com/Ascend/MindSpeed-LLM/issues/1933

### TRN-0479 `opstransformer_indexer_quant_cache_neg_slot_stomp` IndexerQuantCache 负 slotMapping 静默踩写其它

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：KV缓存 / cann / aclnnIndexerQuantCache。
- **原因行为**：aclnnIndexerQuantCache 的 host/tiling 对 slotMapping 无值域校验（资料声明 [-1,num_slots-1]）：负值被 kernel 当合法 slot 参与地址计算
- **影响对象**：KV状态；数值结果（静默错误）
- **影响详情**：上层 padding/掩码算出 -2 类 slot 时静默写坏其它 token 的 KV Cache：两段返回 0、4 字节落点固定（首错下标 8184），模型输出漂移难定位；64/65 越界正 slot 则静默丢弃。
- **改进措施**：检测 slotMapping 直方图断言（全部 ∈ {-1} ∪ [0, num_slots)）；KV cache 写后读校验；修复 待定（issue open 2026-10-27；建议对齐 aclnnScatterPaKvCache 的 tiling 值域校验：x==-1 || 0<=x<blockNum*blockSize 否则 161002）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6812
- **关联**：cross:INF-2213

## 调度/服务

### TRN-0318 `trl_gemma3_server_mode_image_features_misplaced` trl vLLM server 模式 Gemma3 图像特征错位被静默忽略

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：调度/服务 / trl / VLLMGeneration 图像特征定位
- **原因行为**：_place_features 以 processor 的 image_token_id（Gemma3/5.x 为 255999）定位特征 run，实际替换的 placeholder 是 262144，特征放错位置与长度。
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：vLLM 生成完全忽略图像（纯红图+颜色提问→回答『无法判断颜色』而非『Red』）；GRPO/RLOO/Distillation/GOLD/SDFT/SDPO/IW-OPD 所有 server 模式 trainer 中招；无任何报错
- **改进措施**：检测 固定纯色图 +『What color』提示 + 贪心解码，检查 rollout completion 是否描述图像；对比 model.config.image_token_id（262144）与 processor.image_token_id（255999）的 run 长度；修复 修复 PR https://github.com/huggingface/trl/pull/7773 已于 2026-10-19 closed 且未合入（merged_at=None），缺陷仍在 main；无替代修复。
- **来源**：https://github.com/huggingface/trl/issues/7772；https://github.com/huggingface/trl/pull/7773

### TRN-0802 `mm_device_do_normalize_logprob_parity_break` 设备侧多模态预处理破坏 logprob 一致

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：调度/服务 / vllm / 设备侧多模态预处理
- **原因行为**：v0.30.0 默认把 Qwen3.5-VL 的 resize/patchify/rescale+normalize 下沉到 NPU worker，预处理边界输出 bf16，与训练侧 HF CPU fp32 预处理数值不同。
- **影响对象**：输入编码；输出分布；输出内容（质量退化）
- **影响详情**：rollout 与训练重算 logprob 的 MAE 0.0138→0.0479、prob diff 0.0055→0.0172、greedy 准确率 0.6005→0.5720；首步解码即分叉，关掉开关恢复。
- **改进措施**：检测 同一批图文 prompt 分别用设备侧与 CPU 预处理跑 rollout，与训练侧 HF 处理器重算的 chosen-token logprob 比对 MAE/pearson，并在视觉塔前 dump 预处理边界统计。；修复 修复 PR 未核实；规避为 --no-mm_device_do_normalize 回到 CPU 预处理（MAE 0.0143、准确率 0.6020）。
- **来源**：https://github.com/vllm-project/vllm-ascend/issues/21797

## 输出解析

### TRN-0549 `trl_parse_response_qwen35_unclosed_think_region` TRL parse_response 未闭合 think 吞工具调用

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：输出解析 / trl / parse_response 前缀区解析
- **原因行为**：Qwen3.5 模板预填 <think>\n；模型跳过思考直接输出正文+<tool_call> 且不闭合 </think> 时整段留在 reasoning_content：无 tool_calls、不抛异常
- **影响对象**：输出内容；训练信号（静默错误）
- **影响详情**：GRPO/agent RL 训练中，模型某轮跳过思考时 rollout 解析出的消息 tool_calls 为空，reward 按无工具调用给分，该批样本训练信号静默错误；解析不报错，需抽查解析结果才能发现；早期轮次无思考的对话常见（OpenAI 客户端回传历史时剥 reasoning）
- **改进措施**：检测 对含预填 <think> 前缀的样本断言解析结果 reasoning_content 为空或闭合；统计无 tool_calls 比例突变；修复 待定（issue open：需解析器在 completion 未闭合 region 时按正文处理或报错）
- **来源**：https://github.com/huggingface/trl/issues/8050

### TRN-0615 `msswift_tool_schema_json_loads_retype` swift agent 模板工具参数被 json.loads 改型

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-11-04

- **原因对象**：输出解析 / ms-swift / agent 模板 get_toolcall 解码
- **原因行为**：hy_v3/minimax_m2/m3 的 get_toolcall 对每个 XML 参数值做 json.loads(+ast.literal_eval)，不查工具 schema；字符串参数形似字面量时类型或值被改
- **影响对象**：输出内容；训练样本流；跨请求/跨样本数据（静默错误）
- **影响详情**：type:string 参数返回错误类型或改变值（12345 变 int）：swift infer/deploy 响应 arguments 错，GRPO 多轮 rollout 的环境反馈与奖励判定随之错；模板渲染-解析不往返
- **改进措施**：检测 _format_tool_calls 渲染后 get_toolcall 解析做往返对拍；字符串型参数用例；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10490 （open）：为 hy_v3/flint/ling3/spark2_5/seed_oss 等接 supports_tool_schema 并传 tools schema（对齐 #10281/#10300 已修路径）；未核实合入
- **来源**：https://github.com/modelscope/ms-swift/issues/10461；https://github.com/modelscope/ms-swift/pull/10490

## 解码/采样

### TRN-0379 `vllm_ascend_rl_sampler_q_premature_reuse` RL 采样 q 显存异步除完成前被复用训推不一致

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：解码/采样 / vllm / sampler probs.div_(q)
- **原因行为**：异步原地除 probs.div_(q) 完成前 q 的 NPU memory 被提前复用/再分配，采样分布与训练侧重算 logprob 的输入分叉
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：DeepSeek v4 Flash RL post-training（NPU、rollout 与训练同进程/同卡池）中，rollout 采样与训练侧重算的 logprob/分布不一致，重要性比值漂移、策略更新方向异常，reward 不涨或策略慢慢跑偏；无报错无 NaN、单测都绿，修复前难定位。
- **改进措施**：检测 RL 回路内对 rollout 采样 logprob 与训练侧重算做 KL/比例抽检；修复 修复 PR https://github.com/vllm-project/vllm-ascend/pull/19461（open，2026-10-22，release/v0.23.0 backport）：对 q 记录当前 stream 防止提前再分配；作者自述 DeepSeek v4 Flash RL 端到端验证修复、sampler UT 通过
- **来源**：https://github.com/vllm-project/vllm-ascend/pull/19461；https://github.com/vllm-project/vllm-ascend/pull/13394

### TRN-0505 `vllm_ascend_v1_sampler_logprobs_mode_rl` vllm-ascend V1 runner 不透传 logprobs 模式

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：解码/采样 / vllm / V1 runner 构造采样器
- **原因行为**：V1 runner 构造 AscendSampler 时不转发 logprobs_mode，配置 processed 等模式的引擎仍以默认 raw 模式初始化采样器。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：V1 runner 下配置 processed_logprobs 等非 raw_logprobs 模式时，Ascend 采样器静默以默认 raw 口径工作，rollout 侧报告的概率/logit 语义与配置不符，RL 训推一致性度量（MiniMax-M3.1-Flash）随之漂移；无报错。
- **改进措施**：检测 断言 AscendSampler 的模式字段与 model_config.logprobs_mode 一致；比对训练侧与 rollout 侧 logprob 口径；修复 修复 PR https://github.com/vllm-project/vllm-ascend/pull/20146（closed，2026-12-18，未合入，未发布）——runner→sampler 边缘转发模式；构造回归覆盖四模式+缺省回退
- **来源**：https://github.com/vllm-project/vllm-ascend/pull/20146
- **关联**：cross:INF-2250

### TRN-0727 `megatron_flashinfer_processed_logprobs_inf` FlashInfer processed logprobs 下溢报 -inf

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：解码/采样 / megatron-lm / FlashInfer sampler
- **原因行为**：processed_logprobs 模式对过滤后分布用「重归一化 fp32 概率再取 log」：kept token 概率低于 fp32 最小正规数时下溢为 0，log 得 -inf；torch sampler 无此问题
- **影响对象**：训练信号（数值异常）
- **影响详情**：低温+top-k/top-p 请求下 kept token 的 processed logprob 变 -inf，top-N 榜单被 -inf 的无关 token 占位；训练默认用 FlashInfer sampler，喂给 IS/KL 污染训练信号，无报错，torch sampler 数值正常
- **改进措施**：检测 待定；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9296 （open，未合入）
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9296

### TRN-1121 `mindspore_random_categorical_fp16_cdf` mindspore RandomCategorical FP16 CDF 截断

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：解码/采样 / mindspore / RandomCategorical
- **原因行为**：RandomCategorical 在 FP16 直接用 half 累加 CDF，running_total 在 2048 饱和停滞，所有 ≥2048 的类被丢弃，并可能采到越界类号 num_classes。
- **影响对象**：数值结果；输出分布（静默错误）
- **影响详情**：Ascend AICPU 与 CPU kernel 均复现：FP16 logits 类别数 >2048 时 CDF 在 2048 停滞，≥2048 类采样概率为 0，且可能返回越界索引 num_classes；接口不报错，分布严重偏斜。
- **改进措施**：检测 用 FP16 logits（num_classes>2048，如 4096）在 Ascend AICPU 与 CPU 上跑 RandomCategorical，统计 ≥2048 类的采样频率并检查是否出现 num_classes 越界索引。；修复 待定（#30006 open，2026-12-22；定位 random_categorical.cc 在 T=Eigen::half 中累加 CDF，未见修复 PR）
- **来源**：https://atomgit.com/mindspore/mindspore/issues/30006
- **关联**：cross:INF-3111

## 量化

### TRN-0010 `fp8_bias_invariant_martingale_divergence` FP8 训练乘法噪声打破全 1 方向抵消致鞅式发散

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 NUM.01

- **原因对象**：量化 / 通用 / FP8 低精度梯度下降算术
- **原因行为**：Softmax-CE/LayerNorm 输入沿全 1 向量的梯度在精确算术下抵消，低精度乘法噪声打破抵消，使行均值 mₜ 成为无漂移鞅，累积能量趋于无穷。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：loss 尚未分叉时 Ēₜ 已比 BF16 高一个数量级，有效秩向个位数塌缩，weight decay 挡不住，参数最终几乎必然发散；本实验室 gpt-size E4 上见 realized_var 提前抬升。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：Zheng, Huang, Liang, "Mean-Square Divergence of Low-Precision Gradient Descent"（华为）。

### TRN-0018 `mixed_precision_cast_sweeps_quantized_params` DeepSpeed 混精 cast 把冻结的 FP8/MX 权重转成 bf16

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 NUM.09

- **原因对象**：量化 / deepspeed / engine 混精 cast 的浮点判定
- **原因行为**：engine 混精转换按 is_floating_point() 一刀切，FP8/MX/NVFP4 均判为浮点，冻结的量化权重被整体 cast 成 bf16；MX 的 e8m0 scale 存的是指数，cast 后不能还原。
- **影响对象**：模型权重；数值结果（静默错误）
- **影响详情**：frozen 量化基座 + LoRA 场景在 initialize 即触发：FP8/MX 面完全静默，训练照常但量化表示与 scale 语义被毁、权重占用翻倍，LoRA 产物对量化部署不可用；NVFP4 面直接 NotImplementedError。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8414

### TRN-0023 `qdora_magnitude_vector_downcast_silent_noop` trl QLoRA 路径把 QDoRA magnitude 降为 BF16

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 NUM.14

- **原因对象**：量化 / trl / SFTTrainer QLoRA 参数下转型
- **原因行为**：SFTTrainer 的 QLoRA 路径在 setup 时统一下转型参数，把 DoRA/QDoRA 的 lora_magnitude_vector 从 FP32 降到 BF16，其每步更新量小于 BF16 精度，被舍入吞掉。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：无 crash、无 warning：参数保持 trainable、optimizer 正常 step，但 magnitude 全程逐位不变，只剩方向分量更新；loss 可能照常下降，质量偏差延迟可见，只能显式 diff 前后值发现。DoRA（FP32）对照正常更新。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7268

### TRN-0058 `mxfp8_roundtrip_requant_scale_drop` MXFP8 ckpt 往返重量化非幂等，block scale 掉指数

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-20 · 旧号 CKPT.09

- **原因对象**：量化 / megatron-lm / fp8-param-gather ckpt 存取
- **原因行为**：fp8-param-gather 的 ckpt 只存 BF16 反量化权重、不存 MXFP8 scale；load 重量化时 block max ≤ 224·s 则 scale 掉一个 E8M0 指数，该 block 全部 code 翻倍。
- **影响对象**：模型权重（静默错误）
- **影响详情**：加载成功、训练继续，GEMM forward/dgrad 0 差异；但量化编码逐元素差 −1 code（GB300 单 tensor 1664/32768），零容差 ckpt parity check 失败，resume 后量化编码与 fp32 master 的派生关系断裂。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6666

### TRN-0142 `precision_override_never_reaches_fused_grouped_mlp` per-layer 精度覆盖到不了 fused grouped MLP

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 KER.11

- **原因对象**：量化 / megatron-lm / op-fuser grouped-MLP 融合判定
- **原因行为**：grouped-MLP fused kernel 仅支持 FP8/NVFP4 且从全局 autocast 取 recipe，_with_fused_impl 不检查 fc1/fc2 是否 opt-out，per-layer 精度覆盖到不了。
- **影响对象**：数值结果（静默错误）
- **影响详情**：经 --te-precision-config-file 把 grouped expert 层设为 bf16 时，纯 TE 路径下该层仍按全局 autocast 跑 FP8/NVFP4，无日志无报错；GTP 路径下 backward 报 AttributeError。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7212

### TRN-0156 `quantized_expert_layout_republish_breaks_sync` verl DSv4 RL 量化专家布局被 SGLang 重发布，破坏同步

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-09-05 · 旧号 MOE.07

- **原因对象**：量化 / verl / 训练→rollout 量化专家权重同步
- **原因行为**：SGLang 加载后做 CUTLASS interleave，把专家参数重发布为新 Parameter，丢失 weight_loader 等属性；rollout 端为 interleave 后布局，与训练端 packed 布局不一致。
- **影响对象**：模型权重；输出分布（静默错误）
- **影响详情**：每次训练→rollout 权重同步在 deepseek_v4.py 抛 AttributeError；若布局差异被静默容忍（如 sentinel 协议回退），rollout 将采样自按错误 interleave 解释的专家权重。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7747
- **关联**：var:TRN-0050

### TRN-0244 `fp8_moe_repack_blind_to_same_shape_rewrite` verl FP8 refit 对同形状 MoE 重排失明，权重按错误布局写入

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-28 · 旧号 RL-RO.22

- **原因对象**：量化 / verl / FP8 refit MoE 重排检测
- **原因行为**：staging 检测用的 shape/dtype 与 is_shuffled 信号对同形同 dtype 的 MoE 重排（如 swap_w13_to_w31）失明，refit 把 canonical 布局权重写进重排后的 buffer。
- **影响对象**：模型权重；输出分布（静默错误）
- **影响详情**：修复前无 crash：每次 refit 后 rollout 侧 FP8 MoE 专家权重按错误布局解释，分布静默偏离训练侧；触发于 rollout.quantization=fp8 + Hopper + EP>1（自动选 FlashInfer CUTLASS MoE）。端到端影响未量化。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7986
- **关联**：var:TRN-0232

### TRN-0312 `opstransformer_swiglu_mx_scale_tail_pad_stale` CANN SwiGLU MX scale 行尾填充槽残留旧值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-18

- **原因对象**：量化 / cann / SwiGLU MX scale 写回
- **原因行为**：SwiGLU MX scale 每行按 64 输出元素存一对 K32 scale；有效 K32 分组数为奇数时，行尾完整填充槽未被覆盖，输出缓冲区旧值残留。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：无报错。下游按行读取 scale 时把残留旧字节当成合法 scale 编码消费，量化权重/激活 scale 在奇数 K32 分组的行上来自未定义的旧内存；主机级验证为 padding 槽保留非零哨兵，硬件端到端数值精度未验证。
- **改进措施**：检测 将 scale 输出缓冲区预填非零哨兵，跑奇数有效 K32 分组宽度（outputN=32/96）检查行尾 padding 槽是否为零。；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/14006（open）：HasSwigluMxScalePadding 判定尾块归属，尾 tile 清零 staging 并把写回长度加一字节；主机单测覆盖 outputN=1~1024×tileSize=32/64/128/256，未验证设备数值精度
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6247；https://gitcode.com/cann/ops-transformer/merge_requests/14006

### TRN-0350 `msllm_fsdp2_mxfp8_quantizeconfig_field_mismatch` FSDP2 mxfp8 配置字段名不匹配致量化静默跳过

`故障` · `retired` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：量化 / mindspeed-llm / QuantizeConfig 字段映射
- **原因行为**：本地 QuantizeConfig 传给 FSDPTurbo 的 build_model_converter，recipe_name 对不上 quant_recipe 使量化门控恒 None，converters 字段也不匹配。
- **影响对象**：性能/资源；模型权重（性能退化）
- **影响详情**：mxfp8 训练要么在 ModelConvertersContainer 初始化就崩，要么门控提前返回、整条 mxfp8 量化路径没生效而训练照常跑完；quant_format/block_size/fsdp_world_size 缺失时 get_mxfp8linear_config 报错。
- **改进措施**：检测 训练启动后确认 build_model_converter 真正产出了 mxfp8 converter，而不是门控返回 None；修复 MR !4962（open，未发布）：把 QuantizeConfig 字段名适配到 FSDPTurbo 的 mxfp8 定义
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1783；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/4962

### TRN-0364 `msllm_low_precision_opt_duplicate_router_bias_patch` 低精度优化器重复打 router bias 补丁致导入失败

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：量化 / mindspeed-llm / 低精度优化器 patch 注册
- **原因行为**：MoE 特性已给 _update_router_expert_bias 打过补丁，低精度优化器在 register_patches 里再打一次，MindSpeed 的 patch 校验发现重复就抛错。
- **影响对象**：可用性/进度；优化器状态（报错）
- **影响详情**：MoE（已打 router bias 补丁）模型下启用--quant-states/--quant-grads，import阶段即报RuntimeError: the patch of _update_router_expert_bias exist，低精度优化器与MoE组合完全不可用。
- **改进措施**：检测 apply_features_patches 前打印已注册 patch 列表；对同一 orig_func 的重复注册做去重与告警；修复 issue 已提修复 PR https://gitcode.com/Ascend/MindSpeed-LLM/pull/4473，做法是去掉重复注册的那次补丁（PR 状态未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1371

### TRN-0387 `opsnn_dequant_swiglu_quant_no_group_mode0_training` DequantSwigluQuant 无 group 变体模式静默按 mode0

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：量化 / cann / DequantSwigluQuant tiling
- **原因行为**：变体 SwiGLU 适配只覆盖 Dsk 路径（group 场景），无 group 时路由至通用 tiling 链路，该链路无 mode/clamp_limit/glu_alpha/glu_bias 参数管道、内核硬编码标准 SwiGLU
- **影响对象**：数值结果（静默错误）
- **影响详情**：A2(910B) 不传 group_index 时 swiglu_mode 1/2/3 静默按 mode0：clamp_limit/glu_alpha/glu_bias 全丢失，int8 与 golden 一致率 24%/44%/56%，mode2 输出与 mode0 100% 相同，无报错
- **改进措施**：检测 no-group 调用后对拍文档公式 golden（clamp 语义丢失误配立即显形）；或带 group_index=[T] 对照；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/12598（open，2026-10-22）：no-group+mode≠0+int32/bf16 路由至 Dsk Base kernel；连带修复 shape 未初始化（blockDim=0）、mode1 gather 偏移表未建 UB 越界、bf16 WITHOUT_GROUP 分支缺失；fp16 x + mode≠0 改显式拒绝（原静默错算）；33 用例 910B3 实测全过
- **来源**：https://gitcode.com/cann/ops-nn/issues/7225；https://gitcode.com/cann/ops-nn/merge_requests/12598
- **关联**：cross:INF-2138

### TRN-0397 `opsnn_add_rms_norm_quant_multi_defects_large_number_overflow` AddRmsNormQuant 大 epsilon 下溢与大数中间溢出错量化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：量化 / cann / AddRmsNormQuant V1/V2 数值
- **原因行为**：PERF 路径大 epsilon 下 Newton-Raphson 中间倒数下溢，应非零的归一化结果变 0；有限大数输入因加法/平方或 norm*gamma 中间溢出产出错误量化结果。
- **影响对象**：数值结果（静默错误）
- **影响详情**：大 epsilon（如 FLT_MAX）时 y1/resOut 为 0（参考 5/5.421）；x1=1e20 级输入量化输出 0 或错值；dst_type int64 属性按 int32 读取、rstd 32B 缓冲区按每核行号索引越界等多重缺陷并存。
- **改进措施**：检测 大 epsilon 与大数有限输入边界用例对拍 FP64 参考；dst_type 属性回读校验。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/16338 open（2026-11-26，修正 RegBase AddRmsNormQuant 归约缓冲与有限大方差路径；未发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7272；https://gitcode.com/cann/ops-nn/issues/10337
- **关联**：cross:INF-2608

### TRN-0420 `ops_transformer_gmsq_quant_param_validation` GMSQ 量化融合算子参数静默忽略与延迟异常

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：量化 / cann / aclnnGroupedMatmulSwigluQ
- **原因行为**：A8W8 场景传非空 bias 被完全忽略（输出与不传逐字节相同，资料要求报 161002）；groupList 只校验长度不校验取值，负值/非单调/末值越界/全零均两段返回 0，错误延迟到 sync 以 507015 暴露。
- **影响对象**：数值结果；可用性/进度（静默错误）
- **影响详情**：MoE 量化 FFN 融合算子在非法参数组合下：bias 被静默丢弃（输出错值无报错）或设备侧 AICore 异常延迟炸出；host 侧不拦截，作业中断点远离根因。
- **改进措施**：检测 bias 置大值（如 1e6）对比输出 hash 是否变化；groupList 单调性/末值断言。；修复 待定（两个 issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6695；https://gitcode.com/cann/ops-transformer/issues/6696

### TRN-0422 `ops_math_turboquant_centroids_unvalidated` TurboQuant 乱序/NaN centroids 静默输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：量化 / cann / aclnnTurboQuant centroids
- **原因行为**：CheckShape() 只校验 centroids 形状 [16]，未校验升序与有限性：首尾对调（非升序）或含 NAN 的 centroids 两段返回 0，kernel 照常写出 y/scale。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：centroids 非升序（首尾对调）或含 NaN 时（A2 910B2 / CANN 9.2.0 实测），两段接口均返回 0，kernel 照常写出 y 与 scale，量化编码静默错误；错误量化输出无告警流入下游权重/激活，量化训练或量化感知流程产物质量悄悄变差。
- **改进措施**：检测 centroids 单调性与 isfinite 断言；量化输出与参考对拍。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/7291

### TRN-0430 `opstransformer_moe_init_routing_v4_quant_round_boundary_1lsb` MoeInitRoutingV4 静态量化取整边界多进 1 LSB

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：量化 / cann / aclnnMoeInitRoutingV4
- **原因行为**：quantMode=0 静态量化对 |x-trunc(x)|∈[0.49,0.5) 的边界值多进 1 LSB：round(x*scale+offset) 的取整方向在该区间系统性偏移，与资料公式不一致。
- **影响对象**：数值结果（静默错误）
- **影响详情**：边界值如 9.49774 被量化为 10 而非 9（+1 LSB）；设计用例 125 条静态量化用例共 162 处偏差，单条最多 72/16384 元素（0.44%）。
- **改进措施**：检测 构造 |x-trunc(x)|∈[0.49,0.5) 边界值与 fp64 公式对拍。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6716
- **关联**：cross:INF-2172

### TRN-0453 `matmul_emu_split_weight_layout_mismatch` MatmulEmuSplitWeight 混合布局权重静默算错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：量化 / cann / aclnnMatmulEmuSplitWeight
- **原因行为**：转置标志只从 wHigh 推导却同时决定 wLow 的读取方式；两权重内存布局不一致时 kernel 按列主序读连续的 wLow。两层形状校验只比较 view 形状，混合布局下仍相等，校验全过。
- **影响对象**：数值结果（静默错误）
- **影响详情**：wHigh 转置而 wLow 连续的合法输入下，y 与 fp64 参考最大相对误差 4.26（对照组 4.5e-8），两段接口返回 0；资料未声明两权重必须同布局。
- **改进措施**：检测 wHigh/wLow 布局不一致负例对拍 fp64 参考；检查 strides 而非 view 形状；修复 PR https://gitcode.com/cann/ops-nn/pull/13498 （merged 2026-11-19）对 wHigh permute + wLow 连续组合无效；#11711 仍 open（2026-12-02），需新的修复
- **来源**：https://gitcode.com/cann/ops-nn/issues/7392；https://gitcode.com/cann/ops-nn/issues/11711
- **关联**：cross:INF-2194

### TRN-0457 `weightquant_bmm_v2_l1_budget_nondet` WeightQuantBatchMatmul tiling L1 缺陷非确定错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：量化 / cann / WeightQuantBMM tiling
- **原因行为**：tiling 三处 L1 预算校验缺陷：A 预载未扣 WeightL1/bias 占用（预载越界踩 WeightL1 与 AIV 反量化竞态）；baseN 扩展检查无符号下溢误放行；A 全载准入低估占用。
- **影响对象**：数值结果（不可复现）
- **影响详情**：Ascend950 perchannel int4 转置权重 + bf16 输入下多组形状输出非确定性错误：同输入多次执行 rel_l2 在 0.2~1.4 漂移（阈值 3.9e-3），图模式限核与 eager 均可触发。
- **改进措施**：检测 同输入多次执行比对（非确定性特征）；限核 16/22 配置跑 rel_l2 回归；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/12304 （issue 注明；状态未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7357；https://gitcode.com/cann/ops-nn/pull/12304
- **关联**：cross:INF-1476

### TRN-0506 `opsmath_fake_quant_cachemask_int32_wraparound` FakeQuant Cachemask 越界值 int32 回绕错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：量化 / cann / Cachemask int32 落地
- **原因行为**：资料声明 quantMin/quantMax 为 INT64，实现 kernel 侧 static_cast<int32_t>，越界合法取值静默回绕，夹取区间整体负移。
- **影响对象**：数值结果（静默错误）
- **影响详情**：quantMin=3000000000/quantMax=3000000100 时 out=(clamp(qval)-zp)*scale 输出 -1.29497e9 而非 +3.0e9（符号反、量级近似）；两段接口返回 0；#2988 同点曾登记 2026-06 关闭后 master 仍可复现。
- **改进措施**：检测 对大数值 quant 边界（>INT32）输入与 CPU 参考对照；静态审查 tiling→kernel 的 quantMin/quantMax 位宽；修复 待定（issue open 2026-10-28；910B2+CANN 9.2.0 实测，master a2b7042）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7550

### TRN-0507 `opsmath_fake_quant_cachemask_fp16_mask_compare` FakeQuant Cachemask fp16 掩码半精比较失真

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-29

- **原因对象**：量化 / cann / fp16 模板掩码比较
- **原因行为**：kernel fp16 模板把整数 qval 转 half 后再与 quantMin/quantMax 比较，half 只能精确表示 |x|<=2048 的整数，超出后越界元素 mask 判 True。
- **影响对象**：数值结果（静默错误）
- **影响详情**：quantMax=32767、qval=32770/32800 实测 mask=1（期望 0），期望 1 0 0 0 实测 1 1 1 0；quantMax=4096、qval=4097~4099 同样误判；同一组输入 out 钳位正确（32767），fp32 输入同参数 mask 正确。
- **改进措施**：检测 fp16 输入下用越界 qval 对照 mask=(qval>=min)&&(qval<=max) 公式；int16/uint12 大区间量化重点检查；修复 待定（issue open 2026-10-28，910B3+CANN 9.2.0，master a2b7042 实测）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7535
- **关联**：var:TRN-0506

### TRN-0523 `dynamic_quant_arch35_bf16_range_overflow` DynamicQuant arch35 bf16 极差溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / cann / dynamic_quant arch35 极差
- **原因行为**：arch35 向量寄存器路径上非对称量化行极差 (max-min) 在 fp32 中间量溢出为 inf，scaleOut=inf、yOut 全饱和；与 A2 标量路径 #7533 同根因，未随 !13078 修复
- **影响对象**：数值结果（数值异常）
- **影响详情**：950/A3 上 bf16 行内交替 ±极值（|x|>1.70e38）时 scale=inf、y 全饱和且两段返回 0；6-8 处 regbase 模板同病
- **改进措施**：检测 量化输出对拍 fp32 参考；检查 scaleOut 是否 inf；修复 A2 标量路径修复 https://gitcode.com/cann/ops-nn/pull/13078（closed，注明未覆盖 arch35）；arch35 向量级 guard（Select/Greater 组合改两端分别除）待单独立项，issue open 无修复 PR
- **来源**：https://gitcode.com/cann/ops-nn/issues/7721；https://gitcode.com/cann/ops-nn/issues/7533
- **关联**：cross:INF-2255；cross:INF-2242

### TRN-0539 `quant_grouped_matmul_32core_precision` QuantGMM 32 核精度问题

`故障` · `active` · `shared` · `speculative` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / cann / QuantGroupedMatMul 32核
- **原因行为**：QuantGroupedMatMulAlltoAllv 在 32 核配置下存在精度问题（PR !14895 为 temp/repro：支持环境变量强制 blockDim 复现 32 核精度问题，尚无根因修复）
- **影响对象**：数值结果（静默错误）
- **影响详情**：32 核下量化 grouped matmul 输出错值，专家结果静默偏离参考，loss 曲线无显式异常但模型质量受损；强制其他核数（如 16）输出正常，可用 PR !14895 环境变量定向复现，根因未公开。该算子是 NPU MoE 量化训练（量化感知/低精度 MoE）核心 GEMM。
- **改进措施**：检测 环境变量强制 32 核复现（PR !14895 提供复现开关）；与 16/8 核输出对拍；修复 待定（!14895 为 temp repro PR 非修复；另 !14822 同算子 apace 通路 AIC 核间同步改 CrossCore 屏障，open）
- **来源**：https://gitcode.com/cann/ops-transformer/pull/14895；https://gitcode.com/cann/ops-transformer/pull/14822

### TRN-0545 `verl_nvfp4_qat_scale_export_mismatch` verl NVFP4 QAT 量表导出错配

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / verl / NVFP4 QAT scale 导出
- **原因行为**：NVFP4 量表收集器用首个数字型模块路径段当 layer ID（PP 上局部层号重置）、SequentialMLP 专家坍缩一份、Bridge 广播而各 rank 只留本 stage 量表——可导出错专家量表或 1.0 fallback
- **影响对象**：模型权重（静默错误）
- **影响详情**：verl Megatron QAT+NVFP4（#8287 ModelOpt 导出路径）、PP 多 stage/SequentialMLP 专家时，导出文件里的激活 scale 可能来自错误的专家/层或仍是未观测的 1.0 初值；加载与推理正常，精度静默劣化无报错，需逐专家对拍 scale 才发现
- **改进措施**：检测 导出后逐专家核对 activation scale 与观测记录一致；断言非 fallback 值；修复 修复 PR https://github.com/verl-project/verl/pull/8467（open，用全局 layer_number、保留 SequentialMLP 全局专家 ID、PP 组 gather 观测元数据，未合入）
- **来源**：https://github.com/verl-project/verl/pull/8467

### TRN-0557 `opsnn_swigluquant_v2_rank1_dynamic_quant_wrong` SwiGluQuantV2 rank1 动态量化输出错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / cann / swi_glu_quant rank1 寻址
- **原因行为**：smoothScales传rank1 [G]（per-tensor）+dynamic时量化输出错误；疑似（issue自述未改码验证）：kernel按basicColLen做向量乘，smooth仅G个float，越界读后rowmax
- **影响对象**：数值结果（静默错误）
- **影响详情**：实测 y 仅 1 个元素非 0、scale=20.62（应 86.86，对应 amax 6.16 vs 1.46）；同 x 改 rank2 [1,32] 后 64/64 一致；与 V1 #7770 同机理（共用 op_kernel/swi_glu_quant.h），910B3/CANN 9.2.0
- **改进措施**：检测 rank1 smooth + dynamic 组合与 CPU 标杆全量对拍；或第一段直接拒绝该组合；修复 待定（issue open：若 rank1 只允许静态量化应在 GetWorkspaceSize 拒绝；动态需按标量乘）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7774；https://gitcode.com/cann/ops-nn/issues/7770
- **关联**：cross:INF-2311

### TRN-0560 `opsnn_apply_adam_w_quant_zero_block_nan` ApplyAdamWQuant 零块 0/0 出 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / cann / apply_adam_w_quant 归一化
- **原因行为**：量化归一化 Div(state, absmax) 在 block absmax=0 时 0/0=NaN（golden 有特判），NaN 进二分查找/CheckSign 后量化码值与 golden 分歧
- **影响对象**：优化器状态；训练轨迹（数值异常）
- **影响详情**：gnormScale=0（grad 全零）触发；TTK 169 用例修前 156 PASS、4 个 gnormScale=0 组 FAIL；mRef/vRef/absmax 输出错；arch35（950PR/DT）路径
- **改进措施**：检测 gnormScale=0 / 全零梯度步回归；输出 NaN 断言；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13012（merged：Div 前除数取 max(absmax, FLT_MIN)，169→全 PASS；issue #7736 closed）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7736；https://gitcode.com/cann/ops-nn/pull/13012

### TRN-0561 `opsnn_fakequant_perchannel_inverted_equal_channel_semantics` FakeQuantPerChannel 倒置/相等通道语义异于 TF

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：量化 / cann / FakeQuantPerChannel 通道语义
- **原因行为**：倒置通道（min>max）clamp 顺序与 TF 相反；相等通道（min==max≠0）kernel 输 0 而 TF 为 NaN（inv_scale=inf→0×inf）；round 0.5 边界 ±1 量化级失配
- **影响对象**：数值结果（静默错误）
- **影响详情**：TTK geir L0 精度比对 22 例 FAIL（matched_ratio≈0.48 起步，倒置域偏差达量程全跨度如 max_abs_error≈200）；Ascend950PR、cann/golden/ttk 20261013；训练 QAT 伪量化激活偏离 TF 参考实现
- **改进措施**：检测 含倒置/相等通道的 per-channel QAT 用例与 TF 参考对拍；min==max 通道输出 NaN 断言；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13097（open：精度/健壮性修复 + ascend350 适配）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7791；https://gitcode.com/cann/ops-nn/pull/13097
- **关联**：cross:INF-2309

### TRN-0580 `opsnn_apply_adam_w_quant_mref_always_zero` ApplyAdamWQuant mRef 索引计算缺陷致输出恒为 0

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：量化 / cann / aclnnApplyAdamWQuant
- **原因行为**：mRef 作为输入/输出张量调用后恒为全 0（预填 127 仍被写成 0，排除未写回），量化动量索引未按更新后的 m 写出；同调用 vRef/absmaxMRef 正确
- **影响对象**：优化器状态（静默错误）
- **影响详情**：下一步以 0 号索引反量化 m，absmaxMRef 系统性偏小（第 2 步实测 0.2013 vs 参考 0.5268），量化 AdamW 训练静默错值
- **改进措施**：检测 调用后读回 mRef 与参考量化索引对拍（absmaxMRef 与 vRef 可作对照，两者正确）；修复 待定（issue open，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7901
- **关联**：cross:INF-2355

### TRN-0609 `ds_zero3_nontrainable_int8_frozen_weight_zero` ZeRO-3 冻结权重 int8 量化存储静默全零

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-11-04

- **原因对象**：量化 / deepspeed / zero_quantized_nontrainab
- **原因行为**：初始化时对未初始化 buffer 量化取 scale，再用 dtype-cast 拷贝覆写，|w|<1 的 int8 存储被截断为 0；合并桶混 group 数按统一 group size 反量化算错 elems_per_group
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：LoRA+ZeRO-3 冻结基座权重变全零，前向输出 0、loss 停在 mean(label**2)、梯度为 0，全程无报错静默失效；合并桶路径 wrong elems_per_group 静默错值（NPU 上可触发整除断言）
- **改进措施**：检测 开该 flag 后检查冻结层权重直方图/前向输出是否全零；单 rank 拉取做 dequantize 对照；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8995 （open，未合入）：初始化拷贝后再量化、quantizer 挂到 Init 类、按 param 逐个 scale 反量化再统一重量化；未核实发布
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8990；https://github.com/deepspeedai/DeepSpeed/pull/8995

### TRN-0646 `cann_weight_quant_batchmatmul_a16w8_pergroup_nd` WeightQuantBatchMatmulV2 PerGroup ND 静默错

`故障` · `active` · `shared` · `speculative` · `NEW` · 发现 2026-11-07

- **原因对象**：量化 / cann / A16W8 G量化 ND 反量化
- **原因行为**：A16W8 PerGroup ND 路径接口返回成功但输出与全精度参考严重偏离（NRMS≈0.19），同权重切 PerChannel 即正常；报告者疑为反量化/数值实现缺陷或该场景未支持却未报错，根因待维护者定位。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B3/CANN 9.3.0/torch_npu 2.14.0，A16W8+PerGroup(128)+ND：vs FP64 参考 NRMS≈0.1935、allclose=False；M 19456→256（小 shape）仍≈0.1806；PerChannel allclose=True。
- **改进措施**：检测 PerGroup vs PerChannel 对照 + FP64 反量化参考对拍（NRMS 一眼可辨 0.19 vs 0.0017）。；修复 待定：issue open（2026-11-06），根因在反量化实现还是「实际未支持但未返回错误」待维护者定位，未见 MR。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8346
- **关联**：cross:INF-2432

### TRN-0650 `arxiv_time_bomb_spike_lm_head_quantization` LM head 量化误差累积引发延迟 loss spike

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：量化 / 通用 / LM head 量化误差累积
- **原因行为**：输出 logit 持续增长使 LM head 权重的量化误差快速累积（降精度加速、升精度减缓），误差累积到临界后触发延迟出现的终局发散。
- **影响对象**：训练轨迹（质量退化）
- **影响详情**：长时间看似健康训练后（延迟性）突现终局 loss spike（time-bomb spikes）；先兆是 LM head 量化误差快速增长；文献实测把 AdamW 换 SGD-momentum 抑制 logit 增长可提升长期稳定性，且既有 spike 缓解技术共同点都是降低量化误差。
- **改进措施**：检测 监控 LM head 权重相对量化误差与输出 logit 范数的联合增长轨迹（先兆信号在 spike 前出现）。；修复 论文缓解（非库修复）：LM head 用 SGD with momentum 替代 AdamW 抑制 logit 增长；提高精度/降低量化误差类手段同向有效。
- **来源**：https://arxiv.org/abs/2610.38277

### TRN-0669 `aclnn_dtype_gate_first_stage_miss` aclnn 首段 dtype 校验缺口放行到执行段报内部错

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：量化 / cann / aclnn 首段 dtype 校验
- **原因行为**：aclnnAddRmsNormQuant 在 A2 上对资料不支持的 FLOAT32 组合首段返回 0（应 161002），非法 dtype 带到执行段才报 561000 内部错。
- **影响对象**：可用性/进度（报错）
- **影响详情**：A2 上 x1/x2/gamma/xOut 全 FLOAT32：实测首段返回 0、第二段返回 561000（ACLNN_ERR_INNER）；不支持 dtype 应在第一段返回 161002。x2 与 x1 dtype 不一致时首段已能 161002，说明校验路径存在但未覆盖该组合。
- **改进措施**：检测 按资料 dtype 表构造全组合首段返回码扫描。；修复 待定：issue open（2026-11-07），复核基线 d1efef7c30 缺陷仍在（x/scales 支持列表含 DT_FLOAT），未见修复 PR。
- **来源**：https://gitcode.com/cann/ops-nn/issues/8379

### TRN-0734 `actulq_clampmin_grad_formula_error` ActULQClampMinGrad 公式实现错误输出 Inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：量化 / cann / ActULQClampMinGrad 公式
- **原因行为**：原 mask 计算公式实现有误（未统一为 sum(y_grad*(x_clamped_loss+abs(clamp_min_mask)))），FP32 严格三方比较有舍入误差，有限加数相加溢出直接输出 Inf。
- **影响对象**：梯度（静默错误）
- **影响详情**：QAT 低比特量化 clamp 的梯度按错误公式静默计算；旧算子包实测单元素 0.25*(2^127+2^127) 错误输出 Inf（应为有限 2^126），NaN/Inf 传播语义未定义。
- **改进措施**：检测 clamp 梯度与修正后动态公式的三方参考（torch/TF）对账；单元素大值哨兵用例（0.25*(2^127+2^127) 应有限）；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/14168（open，CANNBot）：统一动态公式、TwoSum/FMA 高低位补偿、加数减半梯度加倍二次幂缩放保有限结果、跨核归约部分和；GPU 三方 4/4、NPU 22 项定向回归通过；未发布
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/14168

### TRN-0757 `opstransformer_moe_init_routing_expert_scale_offset_missing` MoeInitRouting 大 H 分块漏专家偏移读错 scale

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：量化 / cann / MoeInitRouting scale 取址
- **原因行为**：INT8 动态量化按专家配置 smooth scale 时，H 维分块路径取 scale 漏掉 expertIdx*H 偏移，所有专家都读第 0 行 scale；两代共用该 kernel
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：BF16 x=(1,14788)、FP32 scale=(3775,14788)、expertNum=7758、quantMode=1 时 expandedX 精度失败且调用正常返回；修复后 199/199 用例通过
- **改进措施**：检测 每专家给不同的 smooth scale，跑 MoeInitRouting 后逐专家比对 expandedX 与参考实现；用 ACLNN 用例 aclnnMoeInitRoutingV3_L1_0844 形态；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/15813 （已合入，仓库回归 199/199 PASS；发布版本未核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7469；https://gitcode.com/cann/ops-transformer/pull/15813
- **关联**：cross:INF-2527

### TRN-0792 `ops_nn_swiglu_group_quant_grad_ub_war_missing_reverse_sync` SwigluGroupQuantGrad 输出读与次轮搬入复用 UB

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：量化 / cann / SwigluGroupQuantGrad 流水
- **原因行为**：CopyOutGradX 搬出后只有 V_MTE3 正向同步、无 MTE3→MTE2，MTE2 侧不等 MTE3 读完就覆盖；外层循环复用的 xQueue buffer 下一轮 CopyInX 又搬入新输入，同一 UB 地址写后读。
- **影响对象**：梯度（静默错误）
- **影响详情**：触发面：swiglu_group_quant_grad，外层循环复用同一 UB buffer。racecheck 在 float16 高性能模板报 2 条 Potential WAR（MTE3 读、MTE2 写同一 UB 地址 0x4000/0x6000）；运行不报错、不产生 NaN，补丁后无告警。
- **改进措施**：检测 对 gradX 输出路径开 mssanitizer racecheck 跑多轮；只比对一次输出数值发现不了，竞态窗口依赖流水排布。；修复 issue closed；修复补丁 patch_add_mte3_mte2_sync.diff 在 CopyOutGradX 的搬出后补 MTE3_MTE2 同步（未给 MR 号）。
- **来源**：https://gitcode.com/cann/ops-nn/issues/6112

### TRN-0813 `torchtitan_nvfp4_mxfp8_fsdp_stacked_weight_reorder` NVFP4/MXFP8+FSDP 堆叠权重被二次重排

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：量化 / torchtitan / _ShardedFSDPTensor hook
- **原因行为**：pre-hook 把非 0 shard 维移到最前，FSDP2 已按该维拼接；post-hook 又按 dim0 语义还原，[2,F,D] 的 w13 行被重排两次，shape 不变故不报错。
- **影响对象**：模型权重；数值结果；训练轨迹（质量退化）
- **影响详情**：Shard(1) 的堆叠 gate/up 权重在多分片 rank 下被打乱（[2,8,4] 例：列 0 变成 [0,10,40,50,20,30,60,70]），NVFP4/MXFP8 线性层静默算错，loss 异常停滞；Shard(0) 权重不受影响。
- **改进措施**：检测 对比 FSDP all-gather 后 w13 与未分片参考权重的逐元素顺序；对 Shard(1) 的量化 Linear 做单层数值对照；修复 issue #6258 closed 2026-11-19；PR #6259 已关闭未合入（merged_at=None），bot 复核指向 draft PR #5874（open，2026-11-06），修复未落地
- **来源**：https://github.com/pytorch/torchtitan/issues/6258；https://github.com/pytorch/torchtitan/pull/6259；https://github.com/pytorch/torchtitan/pull/5874

### TRN-0819 `gmsq_n_not_multiple_of_32_silent_wrong` GMSQ 非 32 对齐 N 输出静默错值

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：量化 / cann / GMSQ Cast/ReduceMax
- **原因行为**：CastFp32ToInt8Template%32/%16分支缺兜底，dstOffset非16对齐整段不写；ReduceMaxSmall尾块在tailNum非16倍数时让WholeReduceMax纳入界外未初始化数据；host只校验N偶数
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：A8W8+NZ、N=2064/2104/2128/1072 时 int8 输出 16/16 行全错、每行 553~658/1032 元素超差；out_scale 错值或 NaN，无报错，同输入两次结果一致。
- **改进措施**：检测 按 N%32!=0 构造 A8W8 grouped matmul，与 CPU 参考逐行比对 int8 输出与 out_scale，检查 out_scale 是否 NaN；修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/16506 merged（补 N%32 校验，改为拒绝）；PR 17330 open（升级为正确处理非对齐 N）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8077；https://gitcode.com/cann/ops-transformer/merge_requests/16506；https://gitcode.com/cann/ops-transformer/merge_requests/17330

### TRN-0820 `mc2_quant_bias_scaled_by_input_scales` MC2 pertensor 量化把 bias 乘输入 scale

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：量化 / cann / MatmulReduceScatterV2
- **原因行为**：arch35 量化 kernel 让 biasGM_ 直接进 mmv3.Init，bias 在反量化前被 x1Scale*x2Scale 缩放；资料公式 bias 在括号外。A2/A3 量化路径则把 bias 排除在 matmul 外。
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：Ascend950PR：x1 全 0、s1=s2=2^-4、bias=8 时资料 16.0、实测 0.0625（差 256 倍）；真实 scale≈1/448 时 bias 被压到 1e-6，等于静默丢弃 bias，带 bias 的量化 MC2 全部受影响。
- **改进措施**：检测 构造 x1 全 0、bias 非零的 pertensor 量化 MC2 用例，比对输出是否等于 bias；覆盖 950 与 A2/A3 两条量化路径；修复 待定（issue #8877 open，2026-11-26；三处 arch35 引用已按 master 48c47ea16 逐行核对，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/8877
- **关联**：cross:INF-2601

### TRN-0826 `megatron_fp8_param_gather_round_to_nearest_update_stall` FP8 blockwise 参数舍入吞掉小更新

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-28

- **原因对象**：量化 / megatron-lm / distributed optimizer
- **原因行为**：distributed optimizer 每步把 FP32 master shard 按 round-to-nearest 舍入到 E4M3；master 由反量化 FP8 参数构建时所有权重落在网格点，step 位移小于半格即被丢弃。
- **影响对象**：模型权重；训练轨迹（质量退化）
- **影响详情**：GRPO Qwen2.5-0.5B（MLP INT4）模拟：250 步 reward 0.194、bf16 0.342；master 由 bf16+2 幂 scale 构建时 1/16 权重在舍入平局，首步约 3% 权重整格跳变、KL 0.84–1.30 nats/token，3 次 1 次崩溃。
- **改进措施**：检测 对 FP8 master 连续两步 dump 权重，统计 FP8 值未变化的参数比例；对比 bf16 基线的 reward 曲线与首步 KL；修复 待定（issue #9844 open，2026-11-27；作者提出 opt-in `--fp8-param-rounding fixed_threshold` 并称 PR 已就绪，未见合并）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9844

### TRN-0865 `opsnn_apply_adam_w_quant_a2_dequant_tail_zero` ApplyAdamWQuant A2 尾块反量化先清零致更新错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：量化 / cann / apply_adam_w_quant
- **原因行为**：A2 的 DeQuant 在 Cast/Gather 读 uint8 索引前先把 state 按浮点清零；末维不能被 blockSize 整除时尾块索引被抹掉，反量化为 0。
- **影响对象**：数值结果；优化器状态；模型权重（静默错误）
- **影响详情**：Ascend 910B A2 上末维 % 256 != 0 的样例精度失败：2100 例约 804 例 False，失败全集落在 rem!=0；对齐块正常，日常 256 对齐冒烟不暴露。
- **改进措施**：检测 末维 % 256 != 0 的 ApplyAdamWQuant 精度用例与 CPU 标杆对拍；检查尾块 mRef/vRef 反量化值；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/18626 （merged 2026-12-04，9.3.0 回合）：A2 DeQuant 的 Duplicate 清零移到 Gather/Broadcast 之后、Mul 之前，与 arch35 对齐；修后 Accu 全量 2100 例 Pass。
- **来源**：https://gitcode.com/cann/ops-nn/issues/11905；https://gitcode.com/cann/ops-nn/merge_requests/18626

### TRN-0885 `opsnn_dynamic_quant_arch35_pos_neg_row_scale` DynamicQuant arch35 全正/全负行 scale 错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：量化 / cann / dynamic_quant pertoken
- **原因行为**：尾块 Max/Min 用默认 ZEROING 掩码把掩码外 lane 清零；随后全 lane Reduce 时 0 参与比较，全负行 max 被抬到 0、全正行 min 被压到 0
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：全正/全负行的 scale/offset 错，量化 y 整体偏移；950PR 定向验证 [2,100000] fp16 pertoken 修复后与参考一致，原实现无报错
- **改进措施**：检测 构造全正/全负行（如 [2,100000] fp16 pertoken）与参考 scale/offset 及反量化 y 对拍，覆盖尾块与多核；修复 修复 MR !18883（open，2026-12-05）：Max/Min 改 MaskMergeMode::MERGING 保住已累积值；host UT 118/118，NPU 定向验证通过，待全量泛化
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/18883

### TRN-0887 `gmm_a16w4_msd_skew_a2_offset` GMM A16W4 MSD 偏斜分组第二块 a2 读错行

`故障` · `active` · `pretrain；rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：量化 / cann / GMM A16W4 MSD
- **原因行为**：a2 第二块 DataCopy 的源偏移用 mL1Size 而不是该组实际 mSize；当组内 mSize>32 时 mL1Size 被钳到 32，读到的行与第一块不匹配，C1/C2 配对错乱
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：Atlas A3/CANN 9.2.1 A16W4 MSD，groupList 平均≤16 但某组 mSize>32 时，该组输出偏离参考、其余组正确；rc=0、无 ACL 错误、无 NaN，MoE 路由偏斜时静默错 logits。
- **改进措施**：检测 待定；修复 待定（issue 建议第二块 a2 偏移改用该组 mSize 或与写侧 UnfoldAMatrix 布局一致，并补 {64,8,...} 回归用例；未核实修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9447
- **关联**：cross:INF-2737

### TRN-0975 `deepspeed_zero3_quantized_ckpt_roundtrip` ZeRO-3 量化冻结权重 ckpt 往返漂移

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-16

- **原因对象**：量化 / deepspeed / ZeRO-3 quantized ckpt
- **原因行为**：开启 zero_quantized_nontrainable_weights 后，ZeRO-3 checkpoint 保存-重建-加载往返会改变量化冻结权重：5 次无训练步往返相对 L2 误差约 2.63%，加载后 shard 即漂移。
- **影响对象**：模型权重（静默错误）
- **影响详情**：CUDA 与 Ascend 均复现；重复 save/rebuild/load 五次无任何 optimizer step，量化冻结权重相对 L2 误差约 2.63%，在首次前向前已在各 rank 本地 shard 出现。
- **改进措施**：检测 ZeRO-3 冻结权重量化训练中，在 save_checkpoint 前后与 load_checkpoint 后对比各 rank ds_tensor 与 ds_quant_scale snapshot；多轮往返检查相对 L2 是否累积。；修复 待定（#9308 open；现有测试 3.05 quantization steps 容差过宽会掩盖；建议比较往返前后 shard 与 scale）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9308
- **关联**：var:TRN-0609

### TRN-1002 `verl_qat_startup_check_partial_quant_mismatch` verl QAT 启动检查漏判部分量化配置

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：量化 / verl / QAT/rollout 量化配置一致性检查
- **原因行为**：启动检查只比较 QAT 与 rollout 的 mode 集合，不看 linear/moe 各组覆盖；linear:null 或 moe:null 的部分配置被放行，QAT 却对全部可量化 linear 开伪量化。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：linear:null,moe:MXFP8 或 moe:null 时 exporter 只量部分模块，启动检查仍 PASSED；配置枚举显示 QAT 与 rollout 对 24 个 HF 权重不一致（全量 MXFP8 为 0），训练见到的模型与 rollout 分布静默偏离。
- **改进措施**：检测 枚举 rollout.quantization.linear/moe 为 null 的部分配置，比较启动检查结果与导出/QAT 实际量化模块集合；检查 group_linear/group_moe 覆盖与 ignore 列表是否一致。；修复 修复 PR https://github.com/verl-project/verl/pull/9579 （open，2026-12-27；拒绝 MoE-only MXFP8 配置或要求 ignore 列出 dense 模块；未合入/发布未核实）
- **来源**：https://github.com/verl-project/verl/issues/9312；https://github.com/verl-project/verl/issues/9578；https://github.com/verl-project/verl/pull/9579

### TRN-1032 `opsnn_swiglu_mx_quant_non_tail_axis_mode_fallback` swiglu_mx_quant 非尾轴 mode 2/3 回落 mode0

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-12-18

- **原因对象**：量化 / cann / swiglu_mx_quant 非尾轴分支
- **原因行为**：非尾轴时 host 放行 swiglu_mode 2/3 并写入 tiling，但 kernel AxisLast<false> 的 Init 跳过 mode/clamp/alpha/bias，Compute 固定调 SwigluV1。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/CANN9.3：FP16 x=(4,64)、activate_dim=-2、axis=-1、swiglu_mode=2/3、clamp_limit=1、glu_alpha=1.702、glu_bias=1、FP8 E4M3FN rint，输出与 mode0 相同且参数静默失效，无报错。
- **改进措施**：检测 对非尾轴激活（activate_dim=-2）固定同一输入分别跑 swiglu_mode=0/2/3，比较 y 与 mxscale；mode2/3 与 mode0 完全相同即命中。；修复 待定（#13043 closed，2026-12-17；修复/是否合入未核实，issue 同时列 4 项测试资产缺陷）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13043
- **关联**：var:TRN-0387

### TRN-1037 `opstransformer_grouped_matmul_swiglu_quant_v2_bigk_scale` GMSQ V2 大 K out_scale 偏低 54%

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：量化 / cann / GMSQ V2 A8W4-MSD
- **原因行为**：A8W4-MSD 通路高半字节中间点积用 half(fp16) 缓存，超过 65504 时静默钳位/溢出。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4/CANN9.3 A8W4-MSD M=8,N=256,E=2,K=2048,w=7：out_scale 106.456078 vs 233.031567（-54.32%），通道 0 重建 13519.92 vs 29595.01；K=1024（中间点积<65504）正常；两段 rc=0。
- **改进措施**：检测 对 GroupedMatmulSwigluQuantV2 A8W4-MSD 取 K=1024 vs 2048（w=7、x=120、scale=1、xScale=1e-4），比较 out_scale 与反量化重建值和 FP64 参考；检查 half 缓存上界 65504。；修复 待定（#10014 open，2026-12-17；源码定位 half 中间缓存钳位，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10014
- **关联**：cross:INF-2930

### TRN-1046 `megatron_fp8_scale_subnormal_zero_nan` Megatron FP8 量化次正规 amax 缩放为 0 致全 NaN

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：量化 / megatron-lm / scale_from_amax
- **原因行为**：amax>0 但 amax/max_quantized_value 在 amax.dtype 或窄 scale_dtype 下溢为 0 时仍取该 0 为 scale，下游量化除零产出 Inf/NaN
- **影响对象**：模型权重；数值结果（数值异常）
- **影响详情**：FP32 128×128 权重全为 1e-43 时 scale=0.0，量化输出 16384/16384 全 NaN；FP16 scale_dtype<2^-24 同类下溢，调用无报错
- **改进措施**：检测 对全正次正规权重块调 quantize_* 后断言 scale>0 且输出有限；覆盖 FP32 amax=1e-43 与 FP16 scale_dtype<2^-24；修复 issue 报告修复 PR #10851（未核实状态/发布）：按 amax.dtype 与 scale_dtype 的最小正规×eps 下限 clamp，零块仍取 1.0
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10850

### TRN-1070 `opsnn_fake_quant_affine_subnormal_ftz` FakeQuant arch35 次正规除法 FTZ 错掩码

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：量化 / cann / FakeQuant arch35 kernel
- **原因行为**：arch35 的 Reg::Div<float> 对次正规 scale/x 执行 FTZ，0<|scale|<2^-126 时商变 ±Inf/NaN，mask 大面积 False、out 被钳到边界。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：950PR FP32 scale=1e-40 时 mask 仅 10/128，118 个非零次正规全输出 -1.27999e-38、mask=False 且正输入符号翻转；scale 最大次正规时 127 倍饱和，大 1 ULP 正规数 100% PASS。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/21072（merged，2026-12-22；发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12830；https://gitcode.com/cann/ops-nn/merge_requests/21072
- **关联**：cross:INF-2985

### TRN-1071 `opsnn_add_rms_norm_dynamic_quant_overflow_mode` AddRmsNormDynamicQuant 溢出模式污染输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：量化 / cann / AddRmsNormDynamicQuant
- **原因行为**：arch35 SingleRow 外层 SetOverflowMode<T_Y>(0) 覆盖整行循环；当量化输出 T_Y 为 hifloat8/fp8_e4m3fn/fp8_e5m2 时 CTRL[60] 置为饱和模式 0。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：950PR V1/V2 SingleRow 且 dst_type 为 hifloat8/fp8_e4m3fn/fp8_e5m2 时，x1 全 NaN 致 y4/x_out 正确率 0%（PERF 100%）；float16 下 x1=x2=50000 的 x_out 应为 +inf 却写错。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21077（open，2026-12-19，收窄 SetOverflowMode 作用域；未合入/未发布）
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/21077
- **关联**：cross:INF-2986

### TRN-1083 `deepspeed_fp8_row_scaled_grouped_gemm_noncontiguous` DeepSpeed FP8 grouped GEMM 非连续输入错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：量化 / deepspeed / subchannel_quant
- **原因行为**：quantize_rows、row_scaled_grouped_mm、row_scaled_grouped_wgrad 未对 group_ends 或量化后的 operands/scales 调 .contiguous()
- **影响对象**：数值结果；梯度；训练轨迹（静默错误）
- **影响详情**：CUDA：quantize_rows(group_ends 非连续) amax_diff=4.125；row_scaled_grouped_mm a_diff=69.5/ends 93.0；row_scaled_grouped_wgrad a_diff=67.0/ends 47.0
- **改进措施**：检测 对 group_ends 与非连续/转置操作数分别调 quantize_rows/row_scaled_grouped_mm/row_scaled_grouped_wgrad，与 contiguous 参考比对；检查函数是否对 group_ends 与操作数做 contiguous。；修复 待定（issue #9355 open，2026-12-21，建议在三函数入口对 group_ends 与量化操作数/scale 调 .contiguous()；未见 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9355

### TRN-1085 `trl_fp8_moe_checkpoint_fused_scale_dropped` TRL FP8 MoE ckpt 反量化漏融合专家 scale

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：量化 / transformers / FineGrainedFP8 dequant
- **原因行为**：FineGrainedFP8Config(dequantize) 只反量化 weight+scale_inv，不处理 experts.gate_up_proj_scale_inv 等融合专家 scale；TRL 默认这样加载 FP8
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：加载 FineGrainedFP8 的 FP8 MoE ckpt（如 Qwen3-MoE）：per-expert 保存时专家仍 FP8，训练前向报 RuntimeError: got Float8_e4m3fn；融合专家保存时不报错但未应用 scale，FP8 直接转 bf16，从错误权重开始训练
- **改进措施**：检测 加载 FP8 MoE checkpoint 后检查 experts.gate_up_proj_scale_inv/down_proj_scale_inv 是否被应用；对比加载后专家权重与原始 FP8 反量化参考。；修复 待定（#9160 open，2026-12-21；根因在 transformers FineGrainedFP8Config，上游 https://github.com/huggingface/transformers/issues/52246；未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/9160；https://github.com/huggingface/transformers/issues/52246

### TRN-1088 `opstransformer_gmsq_v2_smoothscale_flatten` GMSQ V2 二维 smoothScale 被展平错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：量化 / cann / GMSQ V2 op_api/tiling
- **原因行为**：torch_npu 适配层把 (E,N/2) smoothScale 展平 rank1，host 按 storage rank 判 dim1；kernel 只取 buffer[groupIdx] 广播整行，op_api 不校验元素数
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：910B3/CANN 9.2.1：逐通道量化系数 smoothScale (4,128) 被当单值 dim1 后结果异常，E=4,K=256,N=256,M=128 时输出退化为 per-tensor 首值广播（应 27 个不同值 101~127）
- **改进措施**：检测 向 npu_grouped_matmul_swiglu_quant_v2 传二维 per-channel smoothScale 与 per-tensor rank1 首值对照，逐字节比对量化输出；检查 storage rank1 时是否校验元素数。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/20302 （open，2026-12-21）：修正 A4W4 smoothScale 维度判定；未合入/未发布
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10164

### TRN-1091 `opsnn_wqbmm_v2_splitk_bf16_offset_fp16_cast` WQBMM V2 SplitK BF16 offset 转 FP16 溢出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：量化 / cann / WQBMM V2 Custom SplitK
- **原因行为**：M=65 Custom SplitK 内核把 BF16 antiquantOffset 经 FP32 降转 FP16 后 Add；|offset|≥65536 上溢 ±inf，<2^-25 下溢 0，antiquantScale 未降转
- **影响对象**：数值结果；训练轨迹（数值异常）
- **影响详情**：910B 量化矩阵乘 offset 极端时输出全错无报错：CANN 9.3.0 BF16×INT8 NZ K=N=64，M=65 Custom SplitK，offset=99840 全 +inf、1e-10 全 0.0；M=64 正常
- **改进措施**：检测 对 BF16 激活 × INT8 NZ 权重 + BF16 PerChannel antiquantOffset 在 M=65（Custom SplitK）与 M=64 对照，检查极端 offset 的输出是否全 inf/全 0；或核对内核是否会先把 BF16 offset 降转 FP16。；修复 待定（#13366 open，2026-12-21；建议 BF16 分支保持 FP32 完成 antiquantOffset 广播与加法；未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13366

### TRN-1093 `opsnn_5162_group_int8_scale_group0` 5162 扩展 conv2d 后续 group 误用 group0 scale

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：量化 / cann / extend conv2d group int8
- **原因行为**：SoC 5162 fixpParamsFullLoadFlag 时 ConvPreProcess 仅 groupOptIter==0 装载 scale，后续 group 按偏移读 L1 在 5162 未生效，仍读 group0 scale
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：5162/CANN 9.3.0 daily：OPT_GROUP tiling、singleCoreGroupOpt>1、fixpParamsFullLoadFlag=1、quantMode0/1=VECTOR_QUANT 时，groupOptIter>0 输出通道段与 golden 不符。
- **改进措施**：检测 在 SoC 5162 上跑 group int8 量化 extend conv2d（单核多 group、fixpParamsFullLoadFlag=1、VECTOR_QUANT），逐 group 对拍输出通道段与 golden。；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/21177（merged，2026-12-22；发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13390

### TRN-1110 `ops_transformer_hif4_quant_flash_attn_softmax_scale_ignored` HiF4 QuantFlashAttn 忽略 softmax_scale

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：量化 / cann / QuantFlashAttn HiF4
- **原因行为**：HiF4 GQA 模式下 softmax_scale 配置不生效，被写死为固定值；传入不同 softmax_scale 算子输出不变，测试 golden 也未捕获该参数。
- **影响对象**：数值结果（静默错误）
- **影响详情**：Ascend960DT/CANN 9.2.0：quant_flash_attn HiF4 GQA 用例传不同 softmax_scale 均不生效，接口/用例仍判 PASS；期望算子与 golden 都读 softmax_scale；issue 2026-12-22 closed。
- **改进措施**：检测 同一 HiF4 GQA 输入分别传默认与放大/缩小的 softmax_scale，比较 attention 输出是否随 scale 变化，并核对 golden 是否消费该参数；或用 muP/非默认 scale 模型对拍。；修复 待定（#10193 closed，2026-12-22；正文要求算子代码与 TTK golden 捕获 softmax_scale，未给修复 PR，发布未核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10193
- **关联**：var:TRN-0508；cross:INF-3101

### TRN-1114 `opsnn_groupnorm_silu_quant_fold_unalign` GroupNormSiluQuant 折叠与 UnAlign 精度失效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：量化 / cann / GroupNormSiluQuant arch35
- **原因行为**：G=4160 tilingKey=1150 折叠路径 beta 吸收/常量 eps 处理错误；FP16 hw=40 UnAlign 亚正规 qs 时结果超差并饱和 -128；空输入非连续 meanOut 时 gws=0 报 507035。
- **影响对象**：数值结果（静默错误）
- **影响详情**：950PR/CANN 9.3.0：G=4160(1150) vs 2080(1130) 8/8 精度 FAIL（输出 0/88/14268 等，max_abs 35/27/4）；FP16 UnAlign 75/320 超差饱和 -128；空输入非连续输出执行报 507035。
- **改进措施**：检测 对 aclnnGroupNormSiluQuant 覆盖 G=4160/2080 对照、hw=40 UnAlign 与 hw=16 Fold 对照、空输入非连续 meanOut；与 golden 逐元素比对并检查崩溃。；修复 待定（#13563 open，2026-12-22；定位 op_host/op_api 与 arch35 kernel，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13563
- **关联**：cross:INF-3105

### TRN-1179 `opstransformer_gmsq_v2_a8w4_msd_k_tail_expert_base` GMSQ V2 A8W4 MSD K尾块与多专家基址错

`故障` · `pending_audit` · `pretrain` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：量化 / cann / GMSQ V2 A8W4 MSD
- **原因行为**：A8W4 MSD 路径：K 为 16 的倍数但未按 64 对齐时，激活预处理按错误块长搬运丢失 K 尾；多 tensor 输入下同一 Vector 核切换专家时沿用上一专家辅助矩阵基址再加偏移。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B3/CANN 9.2.1 A8W4 MSD NZ：公开 PR #19345 测试记录，M=1,K=16,N=64,E=1 旧版 32 个输出中 30 个与参考不同；M=191,K=2048,N=1472,E=5、K分4组多 tensor 旧版出现 6 个非有限 scale。
- **改进措施**：检测 在 910B3/CANN 9.2.1 A8W4 MSD NZ 上跑 M=1,K=16,N=64,E=1 与 M=191,K=2048,N=1472,E=5（K分4组）多 tensor 用例，对有效行 INT8 输出和 FP32 scale 与独立 CPU 参考比对并检查非有限 scale。；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/19345（open，2026-12-10，重写 A8W4 MSD 调度并修 K 尾与多 tensor 专家基址；发布未核实）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10385
- **关联**：cross:INF-2650

### TRN-1197 `opsnn_fakequant_cachemask_output_index_mismatch` FakeQuantAffineCachemask 输出索引配置错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：量化 / cann / FakeQuantAffineCachemask
- **原因行为**：ascend910b/910_93/kirin9030/kirinx90 的 binary.json 中 12 个 mask 输出 index 写成 0 应为 1，与 OpDef 及 350/950 配置不一致，mask/y 槽映射错误。
- **影响对象**：数值结果；训练信号（静默错误）
- **影响详情**：PR 逐条解析 6 平台 36 个 op_list 条目，修复前 12 条 mask index 与 OpDef 不匹配，修复后 36/36 匹配；仅静态配置核对，未跑 NPU，实际错值形态未实测。
- **改进措施**：检测 逐条解析各平台 binary.json 的 op_list，对照 FakeQuantAffineCachemask OpDef 检查 y/mask 输出名称与 index；在 910B/910_93 上跑 FakeQuantAffineCachemask 前反向并检查返回的 mask 是否为预期布尔掩码。；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/21846 （open，2026-12-27；改 4 份 binary.json 共 12 个 mask index 0→1；静态核对 36/36，未运行 NPU 测试；未合入/发布未核实）
- **来源**：https://gitcode.com/cann/ops-nn/issues/13869；https://gitcode.com/cann/ops-nn/merge_requests/21846

## 位置编码

### TRN-0055 `config_default_swallows_cli_override` Megatron VLM 入口漏传 --rotary-base

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-08-18 · 旧号 CKPT.06

- **原因对象**：位置编码 / megatron-lm / pretrain_vlm.py 参数转发
- **原因行为**：pretrain_vlm.py 构造 LLaVAModel 时转发了兄弟参数却漏传 --rotary-base，CLI 值被静默丢弃，语言模型恒用 dataclass 默认 10000。
- **影响对象**：隐状态；训练轨迹（质量退化）
- **影响详情**：无 crash、无日志；LM 的 RotaryEmbedding 以错误 base 训练（如 Llama 3.x 应为 500000），长上下文质量静默受损，视觉侧不受影响使归因更难；错在保存之前，加载侧检查救不回。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/6585

### TRN-0078 `hf_rotary_inv_freq_uninitialized_after_to_empty` torchtitan HF 后端 RoPE inv_freq 未初始化

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-09-16 · 旧号 CKPT.29

- **原因对象**：位置编码 / torchtitan / HF 后端 inv_freq 初始化
- **原因行为**：在 meta 设备建模后 to_empty()，缓冲区 inv_freq 未初始化；兼容补丁依赖 Transformers 5.x 已移除的 rope_init_fn 属性，覆写的 _init_weights 又漏掉 rotary 分支。
- **影响对象**：隐状态（静默错误）
- **影响详情**：模型初始化与 checkpoint load 都不恢复正确的 RoPE 频率且无异常；CPU 复现中 to_empty 后填为 NaN 的 inv_freq 初始化后仍为 NaN。错误频率污染位置编码与前向，当前版本的端到端训练影响未实测。
- **改进措施**：检测 待定；修复 修复 PR #5214 已 merge（2026-10-13）：RotaryEmbedding 分支委托 HF PreTrainedModel._init_weights（import 时捕获），删除依赖 rope_init_fn 的死循环；regression 测试 NaN 预填 4/4 red→green；bit-identical logits 对照正常构造模型 max diff 0（main 上 5.6e-4）。https://github.com/pytorch/torchtitan/pull/5214（尚未核实发版）
- **来源**：https://github.com/pytorch/torchtitan/issues/4783；https://github.com/pytorch/torchtitan/pull/5214

### TRN-0140 `triton_block_local_mask_oob_rope_write` MLA YaRN RoPE Triton kernel 掩码过宽致越界写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-08 · 旧号 KER.09

- **原因对象**：位置编码 / megatron-lm / MLA YaRN RoPE Triton 掩码
- **原因行为**：RoPE apply 的四个 Triton kernel 用块内 head 坐标比较全局 head 数作边界掩码，pid_head>0 的块掩码过宽，head_num 不整除 BLOCK_H 时幻影 lane 在 bwd 越界写。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：head_num 非 2 的幂即触发：有分配 slack 时进程存活、下一 token 的 rope 切片与分配外内存被静默写坏，数百 step 后才出现与根因解耦的 NaN 或 illegal access；autotune 首次调用即执行越界。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7103

### TRN-0148 `fused_rope_inplace_alias_breaks_autograd` Megatron 就地 fused RoPE 别名绕过 autograd 记账

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-28 · 旧号 KER.17

- **原因对象**：位置编码 / megatron-lm / DSv4 注意力的就地 fused RoPE
- **原因行为**：apply_rope_fusion=True 时 Q/KV 用就地 fused RoPE，KV 同时作 key 和 value（别名），kernel 直写内存绕过 autograd version 追踪，依赖记录与实际内存历史不一致。
- **影响对象**：梯度；模型权重（数值异常）
- **影响详情**：iter 1 无告警完成但梯度已错，坏权重使 iter 2 前向 NaN；关闭 apply_rope_fusion 可正常训练。单测 fused kernel 数值正确，仅完整 attention 图别名组合下显形；未过溢出阈时可能持续错梯度而不 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/5317；https://github.com/NVIDIA/Megatron-LM/pull/7643

### TRN-0264 `gpt_oss_builder_dual_channel_position_embedding` Megatron GPT-OSS 位置编码双通道分叉，叠加随机位置表

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-09 · 旧号 OBS.15

- **原因对象**：位置编码 / megatron-lm / gpt-oss builder 位置编码传参
- **原因行为**：--enable-gpt-oss 时 builder 把 config 位置编码类型设为 yarn，却把 CLI 默认 learned_absolute 传给构造器；embedding 层按实参建位置表并在 forward 相加。
- **影响对象**：隐状态；训练轨迹；性能/资源（静默错误）
- **影响详情**：官方 gpt-oss-20b recipe 默认即命中，无 crash 无 warning：ckpt 不含该表，随机初始化位置表叠加到每个 token 的 embedding，训练静默降质（幅度未量化）；多占约 236 MB，SP 的 reduce_scatter_embeddings 被静默禁用。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7900；https://github.com/NVIDIA/Megatron-LM/pull/7850

### TRN-0342 `mindspeed_mla_yarn_original_max_pos_misforwarded` MindSpeed MLA YaRN 原始长度参数传错致长序列退化

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：位置编码 / mindspeed / MLA YaRN 初始化
- **原因行为**：构造 YarnRotaryEmbedding 时把扩展后的 max_position_embeddings 当作 original_max_position_embeddings 传入，YaRN 缩放范围按错误的原始长度计算。
- **影响对象**：隐状态；训练轨迹（质量退化）
- **影响详情**：长上下文模型（如 Kimi-k2.5：original 4096 / 扩展 128000）启用 MLA+YaRN 时缩放区间错位，长序列前向精度静默退化；两值相等的模型不受影响。
- **改进措施**：检测 对 YarnRotaryEmbedding 收到的 original_max_position_embeddings 断言等于 config.original_max_position_embeddings（PR 已加该单测）。；修复 修复 MR https://gitcode.com/Ascend/MindSpeed/merge_requests/4103（open）：改传 config.original_max_position_embeddings，新增单测断言转发值（4096 vs 128000 用例）；端到端 Kimi-k2.5 长序列验证需 NPU 环境未本地运行。Fixes #185（issue 正文批次内无缓存，机制以 PR 为准）。
- **来源**：https://gitcode.com/Ascend/MindSpeed/merge_requests/4103

### TRN-0496 `msformers_pynative_scaling_factor_alias_dropped` MindFormers 配置转换静默丢弃 scaling_factor

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：位置编码 / mindformers / ConfigConverter 键映射
- **原因行为**：DeepseekV3Config 接收 scaling_factor，但 ConfigConverter 未映射到 rotary_scaling_factor；源键在未映射白名单不提示，静默回落默认值 40。
- **影响对象**：输入编码；训练轨迹（静默错误）
- **影响详情**：源 YAML 写 scaling_factor: 1.0 或 2.0 实际解析均为 40；单卡诊断中 MLA softmax scale 实际 0.13523（factor=40）而非期望 0.07217（factor=1），FP64 参考支持该差异改变输出。
- **改进措施**：检测 构造 config 后断言 convert_to_transformer_config().rotary_scaling_factor == 源值；打印 attention scale 与 mscale/factor；修复 修复 PR https://atomgit.com/mindspore/mindformers/merge_requests/8888（open 草稿，2026-10-28）——透传 scaling_factor 到目标字段
- **来源**：https://atomgit.com/mindspore/mindformers/issues/2619；https://atomgit.com/mindspore/mindformers/merge_requests/8888

### TRN-0645 `opstransformer_inplace_rotary_backward_alias_ownership` Rotary backward 空切片未克隆致上游梯度被改写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：位置编码 / cann / backward 空切片未克隆
- **原因行为**：非空切片分支 clone 后返回本层自有缓冲（!15409 修复），空切片分支（partial_slice[0]==[1]）仍直接 return grad_output 未克隆，两分支所有权约定不一致。
- **影响对象**：梯度（静默错误）
- **影响详情**：空切片时上游 grad_output 原样成为本层输入梯度；缓冲被多分支/多输出节点共享或 create_graph=True 时，autograd 后续梯度累加就地写入该缓冲，上游梯度被改写。常规用例数值断言不覆盖（修复前恒等直通仍通过），需 data_ptr 断言暴露。
- **改进措施**：检测 data_ptr 断言（返回梯度不得与 grad_output 共享存储）；多分支共享 grad 缓冲/create_graph=True 用例下检查上游梯度是否被改写。；修复 修复 MR https://gitcode.com/cann/ops-transformer/merge_requests/15424（merged，2026-11-06 快照）：空切片分支改 return grad_output.clone() 统一所有权约定；回归测试补 data_ptr 断言（修复前失败/修复后通过）。发布未核实。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7173；https://gitcode.com/cann/ops-transformer/merge_requests/15424

### TRN-0766 `opstransformer_normropeconcat_backward_half_permutation` NormRopeConcatGrad Half 置换与掩码错

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：位置编码 / cann / NormRopeConcat Half 分支
- **原因行为**：ropeType=2(Half) 分支的交替置换与 negMask 未按资料实现：对照 Interleave max|diff|=0，Half 组 max|diff|=11。
- **影响对象**：梯度（静默错误）
- **影响详情**：B=1,H=1,D=8,seqQ=2,seqK=2,normType=0,concatOrder=0,fp32、gradQueryOutput 全 1、sin=i+1、cos=0 时两段 rc=0，查询梯度与资料语义不符（max|diff|=11）；Interleave 对照为 0。
- **改进措施**：检测 对 ropeType=Half 与 Interleave 两路输出做逐元素对拍；用 sin=i+1、cos=0 的构造放大符号差异。；修复 待定（issue open 2026-11-15，无修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7592

### TRN-0790 `rope_grad_mode2_dcos_uses_rotated_x` ACLNN mode=2 常量输入+cos全广播下 dcos 归约用错 x

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：位置编码 / cann / RoPEGrad kernel/ACLNN
- **原因行为**：ACLNN mode=2(QUARTER)、常量输入且 cos 全广播时，运行时 dcos 归约实际用 rotate(x) 而非原始 x；kernel 源码正确，报告推测系 ACLNN 常量输入优化路径所致（未经源码确认）
- **影响对象**：梯度（静默错误）
- **影响详情**：ACLNN mode=2 100 条用例 97 PASS/3 FAIL；失败只在 dcos，dx/dsin 正常，MARE 恰为 2.0（符号相反）；仅常量输入 + cos=(1,1,1,D) 全广播触发，GEIR 与随机输入、cos=(1,1,N,D) 不触发；调用不报错。
- **改进措施**：检测 mode=2 + 常量输入 + cos shape=(1,1,1,D) 全 broadcast 的 dcos 专项用例；同一用例走 GEIR 与 ACLNN 对比；修复 待定（报告建议修 ACLNN 常量输入优化路径或在 tiling 中禁用该路径；未核实是否修复）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/4254

### TRN-0924 `rope_with_sin_cos_cache_arch22_mrope_oob_training` RopeWithSinCosCache 交错 MRoPE 越界与段长错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：位置编码 / cann / RopeSinCosCache arch22
- **原因行为**：Arch22 cacheMode=1交错MRoPE未校验i*3+1/2<halfDim越界读cache；Cast按rotary_dim读入只搬rotary_dim/2的UB后半段致未初始化读；4段分支误拷mrope_section1字节
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：官方白名单{16,24,24}越界读cosSinCache末尾6元素，FP32最远32B、FP16/BF16 16B；{8,12,12}越界3元素；非对称4段{8,16,24,16}第三段被静默覆盖，mssanitizer initcheck FP16报16条、BF16报10条
- **改进措施**：检测 按 mropeSupportList 组合跑 aclnnRopeWithSinCosCacheV2（cacheMode=1），mssanitizer initcheck 查 GM 尾部/UB 未初始化读，并与 torch RoPE 逐元素对拍；覆盖非对称 4 段配置。；修复 待定（issue 给出修复：循环边界改 (halfDim+1)/3、校验 pos2Index<halfDim、Cast 长度改 rotary_dim/2、修正段长笔误并补同步；未见 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/9823
- **关联**：cross:INF-2793

### TRN-0956 `torch_npu_rotary_mul_backward_shared_cos_sin_grad` RoPE 反向共享系数梯度错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：位置编码 / torch_npu / npu_rotary_mul_backward
- **原因行为**：直接调用npu_rotary_mul_backward时，旧实现按cos/sin的requires_grad标志决定是否把原始输入传给反向内核，并按x的FP16分配两路系数梯度，而非cos/sin的FP32。
- **影响对象**：梯度（静默错误）
- **影响详情**：x fp16 (2,5,3,128)、cos/sin fp32 (1,5,1,128) 共享，dx 正确但 dc/ds 为 fp16 且与解析值不符；自动求导只请求输入梯度时才可省略系数梯度，显式调用必须返回完整三路梯度。
- **改进措施**：检测 直接调用 npu_rotary_mul_backward 与解析参考比较 dx/dc/ds 的 dtype 与值（两批三头共享 cos/sin）。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6873

### TRN-1001 `verl_qwen25vl_video_mrope_drop_second_per_grid_ts` verl Qwen2.5-VL 视频 M-RoPE 漏传秒网格

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：位置编码 / verl / 视频 M-RoPE 位置编码传递
- **原因行为**：训练侧 agent loop 与 Megatron 只传 grid/type ids，丢掉 second_per_grid_ts，get_rope_index 回落默认 1；rollout 用真实值，视频时间位置错位。
- **影响对象**：输入编码；训练信号（静默错误）
- **影响详情**：Qwen2.5-VL视频RL走agent loop(vLLM/SGLang)或Megatron engine且有效fps≠2：fps=1时rollout每帧4t、trainer 2t；默认fps=2误差≤1位多尾部/为0，max_frames截断扩大；logprob静默偏差。
- **改进措施**：检测 对 Qwen2.5-VL 视频样本比较 agent loop/Megatron 训练侧 processor.get_rope_index 与 rollout 侧返回的位置 id（含 second_per_grid_ts），检查采样 fps≠2 时 temporal id 是否一致。；修复 待定（#9311 open，2026-12-16；建议 agent loop 与 Megatron model_forward/fused 把 second_per_grid_ts 透传给 get_rope_index，并对不接受该参数的 processor 做门控；未见 PR）
- **来源**：https://github.com/verl-project/verl/issues/9311

### TRN-1048 `openrlhf_vlm_dynamic_batch_packing_mrope_drop` OpenRLHF VLM 动态批打包绕检查丢 M-RoPE

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：位置编码 / openrlhf / VLM packed position_ids
- **原因行为**：检查只看 packing_samples 原值；dynamic_batch/ring_attn 后置开 packing，packed 分支传 1-D position_ids 且不建 mm_token_type_ids，跳过 M-RoPE
- **影响对象**：输入编码；输出分布；训练信号（静默错误）
- **影响详情**：Qwen3-VL+dynamic_batch：图像样本训练/vLLM logprob 均值差 0.063（基线 0.017）、最大 10.99，vllm_kl 升约 14 倍，0.8~1.0% token 被 IS 过滤；无报错
- **改进措施**：检测 VLM 开 dynamic_batch_enable/ring_attn_size 后检查 Actor.forward 是否走 packed 分支；对比 actor 与 vLLM 逐 token logprob 并检查 mm_token_type_ids/3D position_ids 是否传入；修复 待定（issue 未给 PR；建议在动态批/ring attn 改写 packing_samples 后重新执行 VLM 约束检查，或 packed 分支保留 M-RoPE 的 token_type_ids 与 3D position_ids）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1518

### TRN-1054 `ops_transformer_rope_5162a_tail_uninit` ApplyRotaryPosEmb 5162A interleave 尾块随机错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：位置编码 / cann / ApplyRotaryPosEmb 尾块
- **原因行为**：InterleaveModeVF 的 tailOneVL 分支只按 pregTail 加载 vregFormerIn，vregLatterIn 未加载；整寄存器交织不接 mask，未初始化 lane 混入有效位
- **影响对象**：数值结果（不可复现）
- **影响详情**：Ascend 5162A 上 interleave 模式尾块不足一个向量寄存器时输出随机错误，TTK 精度 Pass Ratio 84%；无报错，其他 arch 路径不变
- **改进措施**：检测 5162A 上覆盖 interleave 模式尾块长度小于 1 个向量寄存器的 shape 跑 TTK 并多次比对；检查 tailOneVL 分支 vregLatterIn 是否初始化；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/20147（merged，2026-12-18，关联 #10089）：__NPU_ARCH__==5162 时在 Reg::DeInterleave 前 Reg::Duplicate(vregLatterIn, 0.0f)，仅 +3 行；5162A 精度验证待补充，发布未核实
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10089；https://gitcode.com/cann/ops-transformer/merge_requests/20147
- **关联**：cross:INF-2954

### TRN-1095 `opstransformer_rope_interleaved_global_tiling_race` RoPE interleaved tiling 全局变量竞态/陈旧状态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：位置编码 / cann / RoPE interleaved tiling
- **原因行为**：RoPE interleaved host tiling 用文件级全局 tiling 不初始化：并发竞态、SplitB→SplitS 残留 ubCalcB 陈旧值；tail-core 误用 coreCalcNum，kernel 缺 S_V
- **影响对象**：数值结果；隐状态；训练轨迹（静默错误）
- **影响详情**：Ascend 910B3/B4、CANN 9.1.0、FP16/BF16，RoPE mode=1 且 SplitB→SplitS 或并发 tiling 时，进程不报错，RoPE 输出可能错位，位置编码偏差静默进入 attention 与训练。
- **改进措施**：检测 顺序对 SplitB 与 SplitS 形状调用 interleaved DoOpTiling 检查第二次 tiling 中 ubCalcB* 是否非零；并用 host verifier 检查 S_V/zero-repeat；补屏障后 racecheck 对比。；修复 修复 PR https://gitcode.com/cann/ops-transformer/pull/20310 （open，2026-12-21）：移除全局 interleaved tiling、修 tail-core UB 与 kernel S->V/zero-repeat hazards；未合入
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10171

## 分词/模板

### TRN-0086 `tokenizer_train_infer_id_mismatch` tokenizer 前后不一致或 vocab 填充错，embedding 行错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 DATA.04

- **原因对象**：分词/模板 / 通用 / tokenizer 与 vocab 填充配置
- **原因行为**：训练用 tokenizer A 且只保存权重，后续 SFT/RL/评测换成 tokenizer B；或 padded-vocab-size 与真实 vocab 不一致，导致 embedding 行错位。
- **影响对象**：输入编码；输出内容（静默错误）
- **影响详情**：一切都能正常运行、无报错，生成结果与 loss 表现得像近邻词被替换。例：本地 Qwen3 须设 --padded-vocab-size 151936，自然长度 151680 会对不齐。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：本实验室 Qwen3 必须 `--padded-vocab-size 151936`（自然长度 151680 会对不齐）。

### TRN-0098 `tiktoken_double_special_token_offset` Megatron TikToken id 查询重复加特殊 token 偏移

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-28 · 旧号 DATA.16

- **原因对象**：分词/模板 / megatron-lm / TikToken token_to_id 与逆词表
- **原因行为**：TikToken 实例初始化时已把 rank 偏移 num_special_tokens，token_to_id()/tokens_to_ids() 却再加一次，逆词表 inv_vocab 构键时同样多加一次。
- **影响对象**：输入编码（静默错误）
- **影响详情**：tokens_to_ids(text_to_tokens(t)) 与 text_to_ids(t) 分叉，默认配置下 id 整体 +1000、指向别的 token；特殊 token 查询、token 级掩码/过滤等消费路径静默拿到错 id，端到端症状未列明。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7543
- **关联**：var:TRN-0086

### TRN-0178 `chat_template_train_serve_mismatch` SFT 训练与上线使用不一致的 chat template

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 SFT.01

- **原因对象**：分词/模板 / ms-swift / 训练模板与工具参数 formatter
- **原因行为**：训练模板（generation prompt、系统角色、tool 头）与上线模板不同；ms-swift 实例中 formatter 只对 dict/list 做 JSON 序列化，bool/None 工具参数落回 Python repr。
- **影响对象**：输入编码；输出内容（质量退化）
- **影响详情**：SFT 验证 loss 正常，对话/工具调用一上线即退化；ms-swift 实例中训练语料的工具参数格式与 Qwen 原生模板静默分叉，部署侧解析不了模型生成的参数。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/9968

### TRN-0188 `auto_processor_ignores_model_revision` trl 自动创建 processor 时忽略模型 revision

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 SFT.11

- **原因对象**：分词/模板 / trl / 自动 processing_class 加载
- **原因行为**：按 revision 加载时权重取指定 revision，自动创建的 processing_class 却不带 revision 调 AutoProcessor，tokenizer/chat template 取自默认 revision。
- **影响对象**：输入编码；训练轨迹（静默错误）
- **影响详情**：checkpoint revision 与默认 revision 的 chat template 不同时，各 stable trainer 全程用错模板格式化对话，无任何警告；显式传 processing_class 可绕开。verl 未 pin revision 时有同类漂移。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6974；https://github.com/verl-project/verl/pull/7658

### TRN-0190 `per_message_tokenization_drops_think_block` verl 多轮 SFT 逐消息渲染模板丢失 think 块

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-09-10 · 旧号 SFT.13

- **原因对象**：分词/模板 / verl / 逐消息 apply_chat_template
- **原因行为**：MultiTurnSFTDataset 逐条消息 apply_chat_template 再拼接，而 Qwen3 模板渲染 reasoning_content 依赖完整前缀，含 tool_call 的轮次丢失 <think> 块。
- **影响对象**：输入编码；输出内容（静默错误）
- **影响详情**：Qwen3 多轮 SFT 在 ignore_input_ids_mismatch=True 压掉检查时照常训完，loss mask 按错位序列监督；训后模型把最终答案写进 reasoning 通道，vLLM 返回 content=None。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7807；https://github.com/verl-project/verl/pull/7844
- **关联**：var:TRN-0178

### TRN-0238 `response_prefix_role_flips_prompt_to_completion` ms-swift GRPO 的 response_prefix 被计入补全

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-12 · 旧号 RL-RO.16

- **原因对象**：分词/模板 / ms-swift / 模板层 response_prefix
- **原因行为**：生成侧把 prefix 拼进 prompt，vLLM 输出不含它；Template.decode() 又拼回 prefix 并整串编码为 response，prefix 的 labels 被置位、落入 completion_mask。
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：无报错；vLLM 对 N 个 token 算 log-prob，trainer 对 len(prefix)+N 个算，模型认为 prefix 不太可能时其主导序列 log-prob，本应≈1 的 ppl_ratio 爆炸，优势与 KL 均含非采样 token。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10106；https://github.com/modelscope/ms-swift/pull/10107

### TRN-0266 `tokenizer_rebuild_drops_pre_tokenizer_spaces` AutoTokenizer 重建忽略 pre-tokenizer 致空格丢失

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-10-13 · 旧号 SFT.17

- **原因对象**：分词/模板 / transformers / AutoTokenizer 构建
- **原因行为**：AutoTokenizer 对可由类配方重建的 tokenizer 类忽略 tokenizer.json 中存储的 pre-tokenizer，按类默认行为重建，空格/换行在 encode/decode 中被丢弃。
- **影响对象**：输入编码；训练轨迹（静默错误）
- **影响详情**：无 crash、无 NaN：prompt、验证文本与解码回复变为粘连文本；训练侧与 rollout 侧用同一套错误 token ids，一致性检查对两侧同错失明，训练在错误 token 序列上正常推进，训后模型静默劣化。transformers 5.5.3/5.12.0/5.17.0 复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/8193
- **关联**：var:TRN-0178

### TRN-0551 `verl_continuous_token_default_builder_no_check` verl Continuous Token 回退默认 builder 无校验

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：分词/模板 / verl / Token builder 回退
- **原因行为**：未注册 model_type 回退默认 builder（不处理边界 token），训练中无 comparator 校验合并流与模板渲染一致性；sanity check 自 #4422 起 no-op
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：GLM-4.7-Flash（glm4_moe_lite）、Qwen3-Next（qwen3_next）等 ChatML 型模型多轮 rollout 的合并 token 流与模板渲染不一致（边界 token 重复/丢失），rollout↔train 一致性成立但相对模板语义静默错位
- **改进措施**：检测 训练中运行 scripts/chat_template_checker.py 对比合并流与模板渲染；注册表外 model_type 显式告警；修复 待定（issue open：#6719 pitfall 4 的 comparator 以独立脚本落地未接入训练；未注册 model_type 仍静默回退）
- **来源**：https://github.com/verl-project/verl/issues/8462

### TRN-0614 `msswift_glm5_next_reasoning_effort_line_missing` ms-swift glm5_next 漏 Reasoning Effort 行

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-11-04

- **原因对象**：分词/模板 / ms-swift / GLM5NextTemplate 渲染开关
- **原因行为**：GLM5NextTemplate 继承 needs_thinking=True，仅开思考渲染 Reasoning Effort 行；该模板思考默认关，而 GLM-5.3-Flash 发布模板每轮渲染（默认 Max）
- **影响对象**：输入编码（静默错误）
- **影响详情**：默认参数下 384/384 条 GSM8K 训练样本编码缺该系统行（与发布模板不一致）；配对 28 步 SFT 前三步训练 loss 差约 20%，收敛后验证 loss 0.356 vs 0.357
- **改进措施**：检测 训练编码与发布 chat_template 渲染逐 token 对拍（修复 PR 以 384 行 GSM8K 对比验证）；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10507（closed 未合入）；第二载体 !10509（merged 2026-11-04）：set reasoning_effort_needs_thinking=False 对齐发布模板，已合入 master，发布版本未核实
- **来源**：https://github.com/modelscope/ms-swift/issues/10506；https://github.com/modelscope/ms-swift/pull/10507；https://github.com/modelscope/ms-swift/pull/10509
- **关联**：var:TRN-0178

### TRN-0879 `qwen3_base_im_end_untrained_tied_row_lora` Qwen3-Base 终止符与起始符共享未训练嵌入行

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：分词/模板 / transformers / Qwen3-Base 特殊 token 嵌入
- **原因行为**：<|im_end|> 与 <|im_start|> 共用同一条未训练的 tied embedding 行（norm 0.35），LoRA 冻结该行，两 logit 恒等，贪心解码总选低 id 的 <|im_start|>
- **影响对象**：输出内容；训练轨迹（质量退化）
- **影响详情**：LoRA SFT 后 1319 题仅 0.9% 回答能结束回合，strict 1.0%/lenient 39.7%；全参需足够步数才拆开 tie；将 im_end 行初始化为 endoftext 后 98% 正常结束
- **改进措施**：检测 训练前检查特殊 token 嵌入行范数与 tie；用 stop 条件统计结束率，不要只看 loss；修复 规避：训练前 weight[im_end]=weight[endoftext]（实测 LoRA 51.0% strict、98% 结束）；TRL/模型侧修复未见 PR
- **来源**：https://github.com/huggingface/trl/issues/8827

### TRN-0909 `trl_chat_template_shrink_embedding_lora_lmhead` chat_template 缩 embedding 误训整个 lm_head

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：分词/模板 / trl / chat_template 扩容判定
- **原因行为**：clone_chat_template 把 embedding resize 到 64 倍数，可缩小带 padding 的 embedding；filler 被当新 token，lm_head 进入 modules_to_save。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：Qwen2.5-0.5B+Instruct 模板：embedding 151936→151680 行、tokenizer 补 15 个 filler；LoRA 可训练参数 540,672→136,459,392（21.65%），adapter 带完整 lm_head，无报错。
- **改进措施**：检测 设置 chat_template_path 后比较 embedding 行数、tokenizer 长度与可训练参数清单；断言 resize 只增不减、且没有新增 filler token。；修复 待定（issue open，2026-12-11；期望仅在新 token 超出已有行时扩容，否则保持原模型与 tokenizer）
- **来源**：https://github.com/huggingface/trl/issues/8926；https://github.com/huggingface/trl/issues/9202

### TRN-1000 `msswift_qwen4_extra_eos_rollout_logps_missing` Qwen4 模板额外 EOS 致 rollout logprob 对不齐

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：分词/模板 / ms-swift / qwen4_moe 模板 EOS/label 掩码
- **原因行为**：qwen4_moe模板在rollout于长度上限截断时即使add_eos=False也追加一个被监督<|im_end|>；响应中采样到EOS且权重显式为0时该权重被改成正值。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：CPU 复现：截断响应 2 个 logprob 有 3 个活跃 label，EOS 权重 0 同；两者 rollout_per_token_logps 为 None，正常 EOS 权重 1 为 3/3；OPSD teacher 掩码也可能与 student 不一致。
- **改进措施**：检测 用 qwen4_moe 模板对截断响应与 EOS 权重 0 响应做 encode/collate，比较 completion_mask.sum 与 rollout_logprobs 长度并检查 rollout_per_token_logps 是否为 None。；修复 待定（#10822 open，2026-12-16；应为模板保留采样 token 及零权重、正常 EOS 仅监督一次，未见 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10822；https://github.com/modelscope/ms-swift/issues/10841

### TRN-1047 `msswift_qwen4moe_pt_template_wrapper` ms-swift Qwen4Moe 预训练注入 20 token 包装

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：分词/模板 / ms-swift / Qwen4MoeTemplate 预训练编码
- **原因行为**：Qwen4MoeTemplate 编码不检查 use_chat_template 与 add_non_thinking_prefix，megatron pt 也强制加 system/think/im_end 包装
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：megatron pt 每个 CPT 块 +20 token；离线 packed max_length=2048 且 truncation_strategy=delete 时 2029..2048 token 块静默溢出被丢弃（19.17%），连续 10 次取不到样本即 ValueError。
- **改进措施**：检测 use_chat_template=False 编码单 token 原文断言 delta=0；检查输出是否含 <|im_start|>system/<think>；统计 packing 溢出丢弃率；修复 待定（issue 建议 use_chat_template=False 时回退原始 token 编码或暴露 --add_eos；已验证规避 --template dummy（delta=1）或逐样本 add_eos:false（delta=0）；未见 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10847

### TRN-1049 `trl_gemma3_token_type_ids_bos_shift` TRL Gemma3 图片 prompt 的 token_type_ids 错位

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：分词/模板 / trl / Gemma3 processor 分词
- **原因行为**：图片 prompt 的 prompts_text 已含 <bos>，processor 再次分词未加 add_special_tokens=False，token_type_ids 比 input_ids 多一个 BOS 并整体后移一位
- **影响对象**：输入编码；训练信号（静默错误）
- **影响详情**：Gemma3 评分 pass：input_ids (2,287)、token_type_ids (2,288)；每行首图 token 被标文本、末图后 token 被标图，补全 logprob 平均偏 0.03 nats（最大 0.13），无异常
- **改进措施**：检测 用 forward_pre_hook 在 scoring pass 比对 token_type_ids[:, :len(input_ids)] 与 input_ids==image_token_id，断言形状一致且 mismatch=0；修复 issue 2026-12-20 closed completed（维护者指派报告者修复，未记录关联 PR/commit；发布状态未核实）；修复规则仍为 add_special_tokens 仅在渲染文本不以 BOS 开头时开启
- **来源**：https://github.com/huggingface/trl/issues/9113

### TRN-1072 `trl_vlm_collators_drop_bos` TRL SFT/DPO/KTO 视觉 collator 丢 BOS

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：分词/模板 / trl / SFT/DPO/KTO VLM collator
- **原因行为**：视觉 collator 对渲染文本一律 add_special_tokens=False；LLaVA/LLaVA-NeXT/Idefics2 模板不产出 BOS，训练序列缺起始 BOS。
- **影响对象**：输入编码；训练轨迹（静默错误）
- **影响详情**：tiny-Llava DPO 复现（SFT 与 KTO 同样复现）中，input_ids 有效段首 token=3148，bos_token_id=1，解码开头为 'USER: <image>' 而非 '<s>'；训练照常、无报错。
- **改进措施**：检测 在 collator 输出上解码首 token 并与 tokenizer.bos_token_id 比对；对自带 BOS 的模板（Gemma3/Idefics3）同时确认没有重复 BOS。；修复 待定（issue 作者称已有本地修复与回归测试，未给 PR 链接；建议只在渲染文本不以 BOS 开头时开 add_special_tokens）
- **来源**：https://github.com/huggingface/trl/issues/9149

### TRN-1166 `msswift_glm45_template_drops_end_turn_label` ms-swift glm4_5 模板漏训结束符

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：分词/模板 / ms-swift / glm4_5 template
- **原因行为**：4.6.2 起 glm4_5 模板 suffix=[]（#10660 对齐官方 jinja），训练 labels 不再包含 <|user|> 结束符；多轮每轮答案后均缺，loss 正常无告警
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：CPU tokenizer 复现：4.6.1 训练目标为 'It is Paris.<|user|>'，4.6.2/main 仅 'It is Paris.'；glm4_7 正常；GLM-4.5-Air/4.6 未受停止符监督
- **改进措施**：检测 用各版本 ms-swift tokenizer 编码带/不带 system 的对话，打印 labels!=-100 的 decode 片段，检查答案结尾是否含停止符；修复 待定（#10875 open，2026-12-23；建议训练时恢复 <|user|> 为 label，具体实现未验证）
- **来源**：https://github.com/modelscope/ms-swift/issues/10875

### TRN-1167 `msswift_mistral_nemo_system_placeholder` ms-swift mistral_nemo 残留 {{SYSTEM}}

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：分词/模板 / ms-swift / mistral_nemo template
- **原因行为**：无 system 消息时 _swift_encode 在 is_post_system 路径仍取 template_meta.system_prompt，后续替换跳过 None，prompt 保留字面量 {{SYSTEM}}
- **影响对象**：输入编码（静默错误）
- **影响详情**：无 system 单轮编码为 '<s>[INST] {{SYSTEM}}\n\nHi[/INST]Hello</s>'；有 system 对照正常；4.6.2 与 main 6f6a19e 一致；训练与 ms-swift 推理同文
- **改进措施**：检测 用 mistral_nemo 模板对无 system 消息 encode，search '{{SYSTEM}}'；覆盖 Mistral-Nemo/Small-2409/Large-2407/Ministral-8B；修复 待定（#10897 open，2026-12-23；建议仅在 system 非 None 时用 system_prompt）
- **来源**：https://github.com/modelscope/ms-swift/issues/10897

### TRN-1190 `msswift_muse_glimmer_15_wrong_10_template` Muse-Glimmer 1.5 错用1.0模板致目标偏移

`故障` · `pending_audit` · `sft` · `documented` · `NEW` · 发现 2026-12-27

- **原因对象**：分词/模板 / ms-swift / V5 muse_glimmer 模板
- **原因行为**：V5 将 Muse-Glimmer 1.0/1.5 同注册为 muse_glimmer 并按 1.0 系统块/recipient 渲染；1.5 的 chat_template 不同，同例 token IDs 与监督目标偏移。
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：bd4f3b6 CPU：inference Hello! 58 ids vs native 154；training+reasoning 72 vs 168，均不相等；提示/监督边界、token IDs 与 supervised targets 偏移；v4 旧栈同类。
- **改进措施**：检测 用 Muse-Glimmer-1.5-30B 的 processor 自带 apply_chat_template 与 ms-swift V5/V4 build_template 对同一 messages（INFER/TRAIN、带 reasoning_content、system、多轮、含转义 <|）分别编码，断言 template.encode 的 input_ids 与 native 逐 token 相等并核对 prompt mask 与监督区间。；修复 已修复：PR https://github.com/modelscope/ms-swift/pull/10929（v5）与 https://github.com/modelscope/ms-swift/pull/10930（v4 legacy）均于 2026-12-26 merged；V5 注册 muse_glimmer_1_5 并渲染 checkpoint 原生 Jinja，仅 Muse-Glimmer-1.5-30B 路由新模板，1.0 不变；CPU 回归 4/4 fail→4/4 pass，未跑 30B 权重/GPU，发布未核实
- **来源**：https://github.com/modelscope/ms-swift/issues/10928；https://github.com/modelscope/ms-swift/pull/10929；https://github.com/modelscope/ms-swift/pull/10930

### TRN-1201 `msswift_react_template_list_membership_bypass` ms-swift ReAct 模板列表误判跳过工具格式

`故障` · `pending_audit` · `sft` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：分词/模板 / ms-swift / agent 模板 ReAct 判断
- **原因行为**：18 个非 ReAct 模板与 _swift_prepare_inputs 用 keyword in content；合并 assistant 后 content 为 list，in 恒 False，静默绕过 ReAct 格式化。
- **影响对象**：输入编码；训练样本流；训练信号（静默错误）
- **影响详情**：v4 合并 assistant（narration+tool_call）分段后不识别 Action，改用原生 tool_response 标签并丢 followup；影响 hermes/deepseek/glm/llama 等 18 模板。
- **改进措施**：检测 在 v4 ms-swift 中用含 narration+tool_call 的连续 assistant 消息加后续 tool/user 轮构造样本，走 Template._swift_prepare_inputs 与 18 个非 ReAct agent 模板，检查渲染是否仍生成 ReAct Observation 格式及 _tool_user_followup 是否正确设置；对照非分段 content 的字符串路径。；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10938 （open，2026-12-27；跨 merged assistant 分段检查 ReAct action markers；未合入/发布未核实）
- **来源**：https://github.com/modelscope/ms-swift/issues/10937；https://github.com/modelscope/ms-swift/pull/10938

## 模型定义

### TRN-0097 `sparse_attn_window_crosses_packed_document_boundary` torchtitan DSV4 稀疏注意力窗口跨越 packed 文档边界

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-23 · 旧号 DATA.15

- **原因对象**：模型定义 / torchtitan / DSV4 get_attention_masks
- **原因行为**：DSV4 重写的 get_attention_masks() 丢弃 positions、padding 与文档边界元数据，按整条扁平 token 流的偏移构建 sparse attention 窗口，无视 position id 重置。
- **影响对象**：跨请求/跨样本数据；隐状态（静默错误）
- **影响详情**：无 crash，packed 训练中第二文档首 token（query 64）可 attend 第一文档末 token（key 63），文档隔离静默失效；CPU 复现中 DSV4 mask 为 True、共享 mask 为 False，对训练 loss 的影响未量化。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/4801

### TRN-0149 `module_cast_silently_converts_purpose_built_buffers` torchtitan module.to() 静默转型专用 buffer

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-10-10 · 旧号 KER.18

- **原因对象**：模型定义 / torchtitan / 模型自有浮点 buffer 的 dtype 保护
- **原因行为**：nn.Module.to(dtype) 等把浮点 buffer 连同参数一起转型，而 RoPE cache、inv_freq、MoE 专家计数/偏置等 buffer 是刻意按固定 dtype 构建的 cache/累加器，转型无保护。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：调用 .to(bf16) 等后触发：ComplexRoPE 只留实部（仅一条 UserWarning），CosSinRoPE/inv_freq 被 round 无警告，q·k spread 由 2.3e-3 升到 24.6；MoE 每专家计数超 256 后不再精确，负载均衡 bias 更新读错数据。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/5153
- **关联**：var:TRN-0017

### TRN-0165 `unscaled_embedding_grad_spike` 子层范数大、embedding 未缩放致梯度范数突跳与 loss 尖峰

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 LOSS.01

- **原因对象**：模型定义 / 通用 / 子层初始化与 embedding 缩放
- **原因行为**：子层谱范数上界大而残差捷径相对小时梯度范数会突然跳变；缺少用标准 LLM 初始化压低子层，或缺少 embedding scale/embed-LN 使 embedding 标准差接近 1。
- **影响对象**：训练轨迹；梯度（质量退化）
- **影响详情**：出现 loss 尖峰，严重时毁掉整段预训练；尖峰前常先出现 grad norm 跳变。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2312.16903

### TRN-0166 `attention_logit_growth_without_qk_norm` 缺 QK-norm 时注意力 logits 增长致 loss 尖峰

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 LOSS.02

- **原因对象**：模型定义 / 通用 / QK-norm/logit softcap 缺失
- **原因行为**：没有 QK-norm 或 logit softcap 时，attention logits 随深度和长度增长，softmax 趋于单峰，反传出现尖峰。
- **影响对象**：训练轨迹；隐状态（质量退化）
- **影响详情**：周期性 loss spike，有时能恢复，有时进入重复/乱码 attractor；在 NoPE 等消融配置上尤其明显。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：QK-Norm / PaLM-scale 训练稳定性实践；

### TRN-0167 `post_ln_vanishing_then_explode` Post-LN 深网梯度消失、加大 LR 即爆炸，LN 位置配错

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 LOSS.03

- **原因对象**：模型定义 / 通用 / 残差 LN 位置（Post-LN/Pre-LN）
- **原因行为**：Post-LN 残差结构在深网上梯度消失，加大学习率即爆炸；用 Post-LN 权重按 Pre-LN 计算图训练（或反之）属配置层错误。
- **影响对象**：训练轨迹；梯度（质量退化）
- **影响详情**：要么训不动，要么出现一次 spike 后不可恢复。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：Spike No More 附录对 Post-LN 的对照；

### TRN-0171 `zero_init_final_norm_blanks_first_backward` Muse Glimmer final norm 零初始化，首步梯度全零

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-06 · 旧号 LOSS.07

- **原因对象**：模型定义 / torchtitan / final norm 的 weight 初始化
- **原因行为**：final output norm 用 gain_center=0.0 并继承 _gain_norm 的零初始化 weight，有效 scale 为 0；内部 norm 零初始化是有意语义，final norm 复用同一初始化路径则是错的。
- **影响对象**：隐状态；梯度（静默错误）
- **影响详情**：无 crash、无 NaN：final hidden states 与 logits 全零，首个 backward 中 decoder/lm_head 梯度全零、首步更新为零；warmup 期 loss 曲线看似正常，起步期被浪费。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/4489

### TRN-0294 `mindspeed_llm_mtp_dsa_indexer_layer_mapping` MindSpeed-LLM MTP 层 DSA indexer 层号映射错且静默

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：模型定义 / mindspeed-llm / MTP 层号到全局层元数据的映射
- **原因行为**：MCore 对 MTP 层按预测深度从 1 编号而非接续 decoder 层号；MindSpeed-LLM 未传 is_mtp_layer，MTP 层映射到错误全局层元数据、错误参与 Compute/Share 分组。不抛异常。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：同时开 MLA+MTP+DSA indexer（DeepSeek-V3、GLM5/GLM5.2 同路径，glm5_744b 示例脚本默认开启）时：MTP 层 indexer 层号/共享关系错误、DSA indexer loss 按错误层号记录，无堆栈无报错，训练正常跑但结构语义已错。
- **改进措施**：检测 核对 MTP 层 indexer 的全局层号与 Compute/Share 分组；开 DSA indexer 训练后检查 indexer loss 按层分布是否与结构一致。；修复 修复 MR !5153（merged）：_with_mtp_self_attention_spec 克隆 spec 注入 is_mtp_layer=True、resolve_dsa_indexer_build_config 把 MTP 深度映射到 decoder 层之后、DualPipeV+MTP 场景改用 dualpipev_mtp_model_provider_wrapper。端到端 DeepSeek-V3 SFT（16×910）跑通验证问题二/三与 layer-spec 路径；问题一（DSA indexer 改动）未被该用例覆盖（用例中 indexer 关闭），仍需开 indexer 的 GLM5 验证。https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5153
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1925；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5153

### TRN-0319 `mimo_whisper_encoder_attends_padded_mel_tail` MiMo Whisper 冻结塔前向泄漏 padded mel 尾部特征

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：模型定义 / megatron-lm / hf_whisper_encoder 包装
- **原因行为**：Wrapper 跑完整 3000 帧 encoder 后才按 seq_lengths 掩码；WhisperEncoder 忽略 attention_mask，各 query 仍 attend 到 pad 尾（0.0 非静默值）。
- **影响对象**：隐状态；输入编码（静默错误）
- **影响详情**：掩码后完整前向与未 pad 主体输出不同（CPU tiny encoder 复现）；published AVLM recipe 默认冻结 Whisper 塔取第一 clip，pad 泄漏特征静默进入训练主干，无报错
- **改进措施**：检测 CPU tiny WhisperEncoder 注入对照：3000 帧（前 13 帧真实前缀+尾垃圾）wrapper 输出 vs 未 pad 主体 vs masked full forward；修复 issue 给出期望实现（未落地）：按行裁剪 input_features[i,:,:mel]（1<=mel<=time）只跑真实帧，S=(mel-1)//2+1 须等于 seq_lengths，不同长度分开 forward 后拼接；issue open（mcore-oncall 已呼叫，无维护者回应）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8324

### TRN-0357 `msllm_mamba3_scratch_loss_zero_init` Mamba3 从零训练 loss 与 grad norm 骤降为 0

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：模型定义 / mindspeed-llm / Mamba3 in/out_proj 初始化
- **原因行为**：Mamba3 FSDP2 Demo train_from_scratch 缺少 in_proj/out_proj Kaiming 初始化处理
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：Mamba3 FSDP2从零训练：initializer_range=0.1随机初始化开训即数值异常、loss为0；改0.02并去掉额外Kaiming初始化后前150step正常，约150step又loss突然归零，155起lm、mtp loss及grad norm为0，进程不报错不退出，显存不变
- **改进措施**：检测 监控 lm loss 与 grad norm 是否同时恒为 0；对 SSM 分支参数记录初始化 std 与是否全零；修复 issue 里 initializer_range 改 0.02 只恢复前 150 step；正文建议给 Mamba3 in_proj/out_proj 补 Kaiming 初始化并做长步数稳定性验证（closed，未附修复 PR，未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1836

### TRN-0508 `megatron_absorbed_mla_softmax_scale_override_ignored` AbsorbedMLA 忽略 softmax_scale 显式覆盖

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：模型定义 / megatron-lm / AbsorbedMLA softmax_scale
- **原因行为**：__init__ 无条件按 mscale*mscale*(1/sqrt(q_head_dim)) 计算，忽略显式 config.softmax_scale；MultiLatentAttention 自身会使用覆盖值。
- **影响对象**：隐状态（静默错误）
- **影响详情**：muP 开启时 AbsorbedMLA 的 softmax scale 与标准 MLA 静默不同（所查案例约 11 倍），而文档与 docstring 声明两者数学等价；无报错，注意力输出直接偏离。
- **改进措施**：检测 同 config 构造 AbsorbedMLASelfAttention 与 MLASelfAttention 断言 softmax_scale 相等（修复 PR 附该测试）；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8649（open，2026-10-28）——镜像 MultiLatentAttention 的表达式，override 存在时使用之；附单测 test_softmax_scale_respects_explicit_config_override
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8649

### TRN-0531 `torchtitan_dsv4_swiglu_limit_missing` torchtitan DSV4 缺 swiglu_limit 偏差

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：模型定义 / torchtitan / DSV4 flavor MoE 激活
- **原因行为**：deepseek_v4_flash/pro flavor 对两类专家用普通 SwiGLU，不带官方 config swiglu_limit=10.0 clamp，与参考推理代码及 HF transformers 行为不同
- **影响对象**：数值结果；训练轨迹（静默错误）
- **影响详情**：gate 或 up 激活超过 10 时 MoE 输出与参考实现不同；同一 checkpoint 在 torchtitan 训练路径与 transformers 参考路径算出不同结果，静默无报错
- **改进措施**：检测 同权重与 transformers DeepseekV4MLP 对拍（PR 自带 reproducer：同随机权重比 shared expert 输出）；修复 修复 PR https://github.com/pytorch/torchtitan/pull/5646（merged 2026-10-29）：新增 LimitedSwiGLU 用于两 flavor 的路由/共享专家，MTP 块深拷贝继承；dist_moe 对不支持的激活显式 TypeError
- **来源**：https://github.com/pytorch/torchtitan/pull/5646

### TRN-0589 `trl_sft_skips_modernbert_decoder_head` SFTTrainer 静默跳过 ModernBERT 解码头

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：模型定义 / trl / SFTTrainer 模型适配
- **原因行为**：默认设置下 SFTTrainer 跳过 ModernBertDecoder 的非线性 prediction head（含 Ettin），训练无报错继续，被跳过层无梯度；其余参数用与原生推理不同的 logits 更新
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：prediction head 得不到训练且其余参数基于错误 logits 更新；同权重同输入下 trainer 打分与模型原生打分不一致
- **改进措施**：检测 同权重同输入比对 trainer 默认打分与模型原生 forward；检查 head 参数梯度为 None；修复 待定（issue open，未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8052

### TRN-0619 `mindformers_mla_tnd_dsa_mask_loss` MindFormers DSA 标志误判致 MLA 丢因果掩码

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-05

- **原因对象**：模型定义 / mindformers / MLA 预处理掩码分支
- **原因行为**：预处理只查 DSA 稀疏标志不看实际 attention variant，普通 MLA+TND+EOD 压缩时提前返回空 attention mask，FA V4 读整段序列而非因果前缀。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：自回归位置应仅访问因果前缀却读到全序列：首 token 与因果前缀参考最大绝对差 0.90191650（与全序列参考仅 3.4e-5），输出与 Q/K/V 梯度均有差异；末 token 不受影响。
- **改进措施**：检测 同一随机种子分别传空 mask 与压缩因果 mask 调 local_v4_varlen_flash_attention 对拍因果前缀参考（Q/K [4096,32,192]、384 累积端点）。；修复 待定（修复 PR 载体未建；修复方向：把空 mask 分支限制到实际 DSA 稀疏路径，压缩因果 mask 按实际 variant 生成）。
- **来源**：https://atomgit.com/mindspore/mindformers/issues/2624；https://github.com/hf1s/hyper-parallel/issues/353
- **关联**：var:TRN-0143；cross:INF-2397

### TRN-0703 `torchtitan_hc_sinkhorn_eps_placement` HcSplitSinkhorn eps 位置偏离 DeepSeek 参考

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：模型定义 / torchtitan / dsv4 MHC Sinkhorn 归一化
- **原因行为**：首行归一化用 E/(E.sum(-1,keepdim)+eps)，DeepSeek 参考实现为 E/E.sum(-1,keepdim)+eps（E=exp(logits-row_max)），其余 19 对行/列归一化一致
- **影响对象**：数值结果；隐状态；训练轨迹（静默错误）
- **影响详情**：前向在 FP64 下也不同；ordinary 与合成下溢 stress 输入下 Sinkhorn 权重和梯度均与参考有差
- **改进措施**：检测 与 DeepSeek 参考 kernel（HF 固定 revision）FP64 对拍前向与梯度；下溢 stress 输入专项；修复 修复 PR https://github.com/pytorch/torchtitan/pull/5999 已 merged（2026-11-10T08:05Z，search 快照）；发布未核实
- **来源**：https://github.com/pytorch/torchtitan/issues/5975

### TRN-0724 `megatron_gdn_eager_gate_bf16_exp_rounding` GDN eager 门控 exp 先舍 BF16 再乘 FP32

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：模型定义 / megatron-lm / GatedDeltaNet 门控
- **原因行为**：eager 路径 A_log_local_cp.exp() 以 BF16 参数 dtype 直接计算，指数结果先舍入到 BF16 再与 FP32 softplus 结果相乘，中间量精度被截到 BF16；编译路径不受影响
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：触发条件为 BF16 参数、eager（未编译）路径：门控值带 ~2^-8 量级系统性偏差，与参考实现/编译路径数值不一致；训练不报错、loss 看不出异常，编译路径不受影响。维护者修复 PR 在 H20-3e 验证为真实精度缺陷而非预期舍入；无本地复现，置信度 documented。
- **改进措施**：检测 待定；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9257 （open，未合入）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9129；https://github.com/NVIDIA/Megatron-LM/pull/9257

### TRN-0736 `verl_linear_attn_packing_state_leak` verl 线性注意力 packing 无 FLA 时状态跨样本泄漏

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：模型定义 / verl / qwen3_5 packing 分发
- **原因行为**：_call_accepts_kwarg 见 transformers 纯 PyTorch 实现签名带 **kwargs 即判可传 cu_seqlens，传入后被静默吞掉，逐样本切分路径被跳过。
- **影响对象**：跨请求/跨样本数据；输出分布（静默错误）
- **影响详情**：packed 微批被当一个序列，门控 delta 网络循环状态从一样本带入下一样本：单层对照后续样本相对误差 20%~90%+，trainer/rollout logprob 不再一致，训练无告警继续。
- **改进措施**：检测 step 1（未更新策略）校验 trainer/rollout logprob 一致性；packed vs 逐样本调用对照；FLA 可用性启动期显式检查；修复 待定（issue open；规避=安装 FLA 或禁用 remove_padding；触发环境 Ascend NPU 无 FLA Triton 内核）
- **来源**：https://github.com/verl-project/verl/issues/8629；https://github.com/OpenRLHF/OpenRLHF/issues/1421

### TRN-0800 `mindformers_dsv4_hash_seqaux_natural_topk` hash 层 seq-aux 用自然 top-k 统计专家

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：模型定义 / mindformers / hash 层 seq-aux 的 f_i 统计
- **原因行为**：hash layer 的 seq-aux 用 router 自然 top-k 统计 f_i，而不是 checkpoint tid2eid 实际选中的 expert，aux loss 与 router 梯度随之算错
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：单卡 910B、FP32、关闭全部 fused 路径下，DeepSeek-V4 小算子训练的 LM/MTP/indexer/seq-aux loss 与 MindSpeed-LLM 不一致；另有 first_k_dense_replace=-1 未按全 MoE 处理、RMSNorm 等顺序不同
- **改进措施**：检测 同权重、同 token batch、non-fused AdamW，与参考实现对齐 2000 step，逐指标看 LM/MTP/indexer/seq-aux 绝对误差；hash 层单独 dump tid2eid 与 router top-k 的专家集合比对；修复 issue 自述已修复：2000 step 内 LM 2.5e-5、MTP 2.67e-5、indexer 6.66e-5、seq-aux 3.54e-6，并新增 transformer config、small-op expert、mHC、hash seq-aux 定向回归（本地 14 passed）；未附 PR 链接（closed，合并状态未核实）
- **来源**：https://gitcode.com/mindspore/mindformers/issues/2429

### TRN-0847 `packed_sft_ple_cross_sample_leak` packed SFT 下 PLE 层跨样本读取前序 token

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-12-02

- **原因对象**：模型定义 / transformers / Qwen3.8-Flash-Next PLE 层
- **原因行为**：Packing 后 PLE 的 n-gram 上下文只在 eos_token_id 重置（聊天样本以 im_end 结尾），短卷积不读 cu_seqlens，首 token 吃到上一样本
- **影响对象**：跨请求/跨样本数据；训练信号（静默错误）
- **影响详情**：padding_free/packing 的 SFT 训练 Qwen3.8-Flash-Next 时，除每行第一条外，每条样本开头几个 token 的隐状态与 logprob 掺入上一条样本末尾内容；同文档换前缀首位置 logprob 差0.0209，去 PLE 层为0，无报错
- **改进措施**：检测 待定；修复 待定（需 transformers 在 PLE n-gram/短卷积中按 packed 边界重置；截至 issue 提交未见修复）
- **来源**：https://github.com/huggingface/trl/issues/8712
- **关联**：var:TRN-0736

### TRN-0902 `trl_gemma_image_attention_mask_dropped_flash_attn` Gemma 图文训练静默丢图像注意力掩码

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：模型定义 / trl / Gemma FlashAttention 检查
- **原因行为**：TRL main 在 transformers≥5.24.0 或 TRL≤1.19 下未拦截 text_config/语言模型层设 Flash Attention，Gemma 视觉 token 双向掩码被丢，按 causal 训练。
- **影响对象**：隐状态；训练轨迹（静默错误）
- **影响详情**：H100/transformers 5.25.1：SFT 正常训练无报错，图像 batch logits 与 sdpa 最大差 0.397（Gemma 4）、0.372（Gemma 3），与强制 causal mask 的 sdpa 完全一致；TRL ≤1.19 全版本静默。
- **改进措施**：检测 图文 batch 分别用 sdpa 与 text_config=flash-attn 前向，比较 logits；检查 get_text_config()._attn_implementation 是否被 TRL 的 Flash Attention 门控读取。；修复 修复 PR https://github.com/huggingface/trl/pull/8865 （merged 2026-12-09）：按是否会丢图像 mask 决定拒绝 Flash Attention，text_config 路由也覆盖；issue #8862 closed completed。
- **来源**：https://github.com/huggingface/trl/issues/8862；https://github.com/huggingface/trl/pull/8865

### TRN-0931 `torchtitan_gptoss_routed_bias_grad_bf16_ep` torchtitan GPT-OSS 专家 bias 梯度 bf16 失真

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：模型定义 / torchtitan / GptOssGroupedLinear bias
- **原因行为**：_expand_grouped_bias 反向经 repeat_interleave 把每专家行累加进 bf16 bias；行数多后新行被舍入掉，EP 让每个专家拥有 EP 倍行数，误差随 EP 放大。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：多专家并行（EP）低精度 bf16 训练时，专家 bias（偏置）梯度被截断、结果不一致：8 专家×8192 行单卡 bias.grad 范数比 0.4169；8×H200 中 expert bias 的 Adam exp_avg 在 EP2 为无 EP 的 0.58×、EP4 为 0.33×
- **改进措施**：检测 用 bf16 行数较大的 grouped bias 反向，与 fp64 逐专家求和比较范数比；在 EP1/EP2/EP4 下检查 expert bias 的 grad 与 Adam exp_avg 是否随 EP 缩小。；修复 待定（issue open，2026-12-12；建议在 fp32 或分段 Kahan 中累加 bias 梯度，避免 repeat_interleave 的 bf16 树内求和；未见 PR）
- **来源**：https://github.com/pytorch/torchtitan/issues/6747

### TRN-1073 `mindformers_indexshare_key_dropped_layout_mismatch` mindformers IndexShare 旧键静默丢弃与布局错

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-21

- **原因对象**：模型定义 / mindformers / ConfigConverter
- **原因行为**：ConfigConverter 未映射键仅记 warning：旧键 dsa_index_share_size 被丢、freq=1，IndexShare 静默未开；offset 的 0/1-indexed 规则与 Megatron 不同。
- **影响对象**：隐状态；训练轨迹；性能/资源（静默错误）
- **影响详情**：12 层 freq4 offset1：本实现 FFSSSFSSSFSS、Megatron FSSSFSSSFSSS；层数 4~78 × freq 2~8 × offset 0~5 共 175 组中 135 组逐层不同；旧键配置照常启动、共享实际未开启且无报错。
- **改进措施**：检测 转换配置后打印实际 dsa_index_topk_freq 与每层 is_index_leader 布局，与 Megatron is_dsa_skip_topk_layer 逐层对比；对旧键名做显式报错或迁移校验。；修复 待定（issue 于 2026-12-20 closed，正文称修改见关联 PR，未给出 PR 编号；旧键映射、1-indexed offset、键名统一、num_layers 整除限制、pipeline chunk 校验、负 offset 校验需一并核对，发布状态未核实）
- **来源**：https://atomgit.com/mindspore/mindformers/issues/2594
- **关联**：cross:INF-1628

### TRN-1140 `fla_gdn_example_backward_drops_state_gradients` GDN 训练示例在反向调用时丢弃初态和末态梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：模型定义 / torch_npu / flash_gated_delta_rule.py
- **原因行为**：示例的自动求导反向固定调用阶段算子链，将 h0、dht 和 dh0 硬编码为 None，末态的上游梯度没有传入，也没有向初态返回梯度。
- **影响对象**：梯度（静默错误）
- **影响详情**：前向与反向都可运行，显式传入需要求导的初态后，initial_state.grad 却始终为 None。仅检查模型主输出会漏掉状态梯度缺失。
- **改进措施**：检测 比较只依赖末态的损失和只依赖主输出的损失，检查 initial_state.grad 与受 dht 影响的参数梯度，再以独立 DHU 及有限差分核对。；修复 https://github.com/flashserve/flash-linear-attention-npu/pull/1437 已合入 main，支持的默认路径改用融合反向并传递状态。--legacy-unfused-core 仍有旧限制，正式发布待核。
- **来源**：https://github.com/flashserve/flash-linear-attention-npu/issues/1447；https://github.com/flashserve/flash-linear-attention-npu/pull/1437

## 权重/检查点

### TRN-0046 `named_children_dedup_drops_shared_submodule_params` DeepSpeed ZeRO ckpt 重建缺别名子模块参数

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-28 · 旧号 PAR.18

- **原因对象**：权重/检查点 / deepspeed / _get_shared_params 子模块遍历
- **原因行为**：_get_shared_params() 用按对象身份去重的 named_children() 遍历，子模块被第二个属性名别名时其子树不被访问、参数不记为 shared，与 state_dict() 的遍历结果不一致。
- **影响对象**：模型权重（静默错误）
- **影响详情**：ckpt 无错写出；zero_to_fp32.py 等重建的 state_dict 缺别名子模块（如 self.layer2 = self.layer1）参数；之后 load_state_dict 报错，或容忍 missing keys 时静默加载成不完整模型。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8686

### TRN-0050 `expert_reshard_id_permutation` 专家重分片或排序约定不一致，router expert-id 指向错专家权重

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 CKPT.01

- **原因对象**：权重/检查点 / deepspeed / 专家权重重分片与排序映射
- **原因行为**：以不同于保存时的 EP degree 加载、num_experts % ep_size != 0，或 Megatron↔HF 专家排序约定不同时，router 的 expert-id 指向另一组专家权重。
- **影响对象**：模型权重；输出内容（质量退化）
- **影响详情**：加载成功无报错；MoE 模型输出流畅但能力像换了一批专家，router 熵可能仍看起来健康。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/5794
- **关联**：cross:INF-0352

### TRN-0051 `zero_optimizer_state_partition_mismatch` ZeRO 换并行布局后优化器矩分片错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 CKPT.02

- **原因对象**：权重/检查点 / deepspeed / ZeRO 优化器状态分片映射
- **原因行为**：ZeRO-1/2/3 按 rank 切分 Adam 矩；换 world size、ZeRO stage 或 TP 后恢复时权重对上但矩没对上，或 universal checkpoint 的几何分片图与当前并行布局不一致。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：resume 后 loss 先跳一下再继续下降，实为矩错位后的另一次优化；或静默以零矩作为新 Adam 状态继续训练。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8230

### TRN-0052 `from_pretrained_silent_random_init` from_pretrained 键名不匹配时静默随机初始化

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 CKPT.03

- **原因对象**：权重/检查点 / 待定 / from_pretrained 权重键名匹配
- **原因行为**：键名对不上时加载器不报 missing key，未命中的参数保持随机初始化。
- **影响对象**：模型权重；训练轨迹（质量退化）
- **影响详情**：加载无报错；SFT/RL 从错误起点微调，loss 曲线照常下降但拟合的是随机子模块，评测远低于同数据应有水平。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：交叉：`inference_error_review` **12.2** `from_pretrained_silent_random_init`。
- **关联**：cross:INF-1118

### TRN-0053 `te_grouped_empty_extra_state_misdecode` TE grouped-linear ckpt 误解码空 extra state

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 CKPT.04

- **原因对象**：权重/检查点 / megatron-lm / TE grouped-linear ckpt 适配
- **原因行为**：无状态 FP8 recipe 把「无 extra state」存成空 byte tensor，grouped-linear ckpt 适配器在 FP8 开启时仍当序列化元数据解码，得到空状态后索引失败或丢 per-expert 键布局。
- **影响对象**：模型权重；可用性/进度（静默错误）
- **影响详情**：保存/恢复 grouped TE 专家时 FP8 元数据错位，按路径不同表现为硬失败或静默丢 extra state；128 卡 DeepSeek V4 上必须修复后才能稳定 resume。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6509

### TRN-0054 `dist_ckpt_strictness_assume_ok` Megatron dist-ckpt 默认吞掉 unexpected key

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 CKPT.05

- **原因对象**：权重/检查点 / megatron-lm / dist-ckpt-strictness 默认值
- **原因行为**：Megatron 分布式 ckpt 的 dist-ckpt-strictness 默认可取 assume_ok_unexpected，多出的键被当作无事，并行布局演进后本应报错的 unexpected key 被吞掉。
- **影响对象**：模型权重（静默错误）
- **影响详情**：加载「成功」无报错，部分新模块或旧布局残留参数被忽略或错配。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://docs.nvidia.com/megatron-core/developer-guide/0.15.0/api-guide/moe.html

### TRN-0061 `fsdp_merger_concatenates_replicated_buffers` verl FSDP merger 把复制 buffer 拼成 N 倍大小

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-31 · 旧号 CKPT.12

- **原因对象**：权重/检查点 / verl / FSDPModelMerger 复制条目合并
- **原因行为**：FSDP ckpt 中复制条目（persistent buffer、未 wrap 参数）以普通 tensor 存储，merger 对无 placement 条目走 torch.cat(dim=0)，把 N 份相同拷贝拼接而非取其一。
- **影响对象**：模型权重（静默错误）
- **影响详情**：merged ckpt 形状错误（8-rank Gemma4 中 layer_scalar [1]→[8]、std_scale [1152]→[9216]），加载通常 shape mismatch 报错；形状碰巧兼容时静默改写 buffer 数值排布。多模态/复合模型重灾区。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7612

### TRN-0063 `quantized_extra_state_silently_dropped_on_load` Megatron GPT 加载丢弃 output_layer 量化 state

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 CKPT.14

- **原因对象**：权重/检查点 / megatron-lm / GPT sharded_state_dict
- **原因行为**：GPTModel.sharded_state_dict 无条件 pop output_layer._extra_state 并 assert 为空，而量化 state 正存于 _extra_state；该方法同时决定 load plan。
- **影响对象**：模型权重（静默错误）
- **影响详情**：save 侧对多元素 byte tensor 做 and 判断直接崩；load 侧 saved 量化 state 被忽略，量化 lm_head 静默恢复成未量化权重，训练/推理权重路径分叉。MambaModel 无此规则，故只有 GPT 系不能 ship 量化 lm_head。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7086

### TRN-0064 `parallel_ckpt_reader_swallows_shard_errors` ms-swift 并行 ckpt reader 吞掉 shard 读取异常

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-06 · 旧号 CKPT.15

- **原因对象**：权重/检查点 / ms-swift / 并行 ckpt reader patch
- **原因行为**：并行 ckpt reader patch 中 concurrent.futures.wait() 只等 worker 不取结果，读 shard 的异常被吞掉，reader 无条件返回成功的 torch.futures.Future。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：dcp.load() 报成功，未加载的 tensor 停在 sentinel 值；resume「成功」后训练从 sentinel/旧值出发静默跑偏，无 crash 无日志。缺数据文件或注入 corrupted shard 异常均被吞。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/10045
- **关联**：var:TRN-0054

### TRN-0066 `converter_stale_mapping_omits_experts` gpt_oss HF 适配器映射过期，导出 ckpt 静默缺专家权重

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-06 · 旧号 CKPT.17

- **原因对象**：权重/检查点 / torchtitan / gpt_oss HF 适配器专家参数映射
- **原因行为**：grouped expert 参数改名加 shape 后缀后，HF state-dict adapter 的四条映射仍指向旧名；导出侧对不存在的目标静默跳过，导入侧指向不存在的参数，转换器既不报错也不计数。
- **影响对象**：模型权重（静默错误）
- **影响详情**：导出的 HF 格式 ckpt 缺失全部 routed expert 权重；下游宽松加载会随机初始化整组专家，严格加载才报错。由上游参数改名触发，无版本对照的用户难以发现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/4475

### TRN-0068 `class_name_allowlist_leaves_weights_on_meta` DeepSpeed AutoTP 按类名白名单加载，norm 权重留在 meta

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-09-07 · 旧号 CKPT.19

- **原因对象**：权重/检查点 / deepspeed / is_load_module 类名白名单
- **原因行为**：AutoTP 用硬编码的 26 项类名白名单决定是否从 ckpt 加载模块权重；norm 类无子模块、递归探不到，不在名单上就永不加载，meta 设备路径上的参数留在 meta。名单只能随模型家族手工增补。
- **影响对象**：模型权重（静默错误）
- **影响详情**：模块替换完成后无报错、无缺失计数，名单外 norm 层（transformers 5.16.1 中 233 个 norm 类有 219 个不在名单，如 Gemma/GLM/Granite 系）参数仍在 meta；后续 ZeRO init 或首次前向决定是崩溃还是得到随机值。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8447
- **关联**：var:TRN-0052

### TRN-0069 `v1_trainer_esi_force_save_unwired` verl V1 trainer 丢失 ESI 强制保存，配置静默无效

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-09 · 旧号 CKPT.20

- **原因对象**：权重/检查点 / verl / V1 trainer 保存条件（ESI）
- **原因行为**：V1 trainer 的保存条件只有 last-step 与 save_freq 整数倍，从不调用 should_save_ckpt_esi；V0 等路径已实现的 ESI force-save 在 V1 迁移时丢失。
- **影响对象**：可用性/进度；性能/资源（静默错误）
- **影响详情**：trainer.esi_redundant_time 配置被接受、run 正常推进且无报错；容量块在两个 save_freq tick 之间到期被抢占后，才发现 ckpt 停在最近 tick，整个未落盘窗口内的 step 作废。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7757；https://github.com/verl-project/verl/issues/7820；https://github.com/verl-project/verl/issues/7815

### TRN-0070 `shard_filename_lexical_sort_loads_wrong_rank` DeepSpeed 流水线 ckpt 分片按字典序排序，加载错 rank

`故障` · `active` · `shared` · `verified` · `var` · 发现 2026-09-12 · 旧号 CKPT.21

- **原因对象**：权重/检查点 / deepspeed / pipeline ckpt 读侧分片文件名排序
- **原因行为**：分片文件名的 rank 字段只填充两位，并行度到 100 时溢出；两个读侧调用点把 glob 结果按字符串序排序后按 model-parallel rank 位置索引，model_100 落在 model_10 与 model_11 之间。
- **影响对象**：模型权重（静默错误）
- **影响详情**：并行度 ≥100 的 pipeline ckpt resume/load 时 rank 11 加载 rank 100 的分片，形状匹配、无异常、无日志，相当于一次未声明的 TP 重排；下游微调从错误权重出发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8452
- **关联**：var:TRN-0050

### TRN-0073 `zero3_tag_load_reads_latest_weights` DeepSpeed ZeRO-3 按 tag 加载实际读入 latest 权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-14 · 旧号 CKPT.24

- **原因对象**：权重/检查点 / deepspeed / FP32 重建分支 tag 透传
- **原因行为**：_load_checkpoint 的 FP32 权重重建分支调用 get_fp32_state_dict_from_zero_checkpoint 时不透传 tag，helper 内部重新解析 latest 指针。
- **影响对象**：模型权重（静默错误）
- **影响详情**：指定 tag 且 load_optimizer_states=False 加载、latest 指向其他版本时，返回路径与 client_state 指向请求版本，实际进模型的却是 latest 的权重，无报错无警告；目录无 latest 文件时反而 ValueError。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8499

### TRN-0074 `mfsdp_ckpt_stage_local_layer_keys_pp_resize` Megatron MFSDP ckpt 用局部层号，PP 变更后层错位

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 CKPT.25

- **原因对象**：权重/检查点 / megatron-lm / MFSDP state_dict 层键
- **原因行为**：TransformerBlock 按 stage 局部索引注册层，仅 sharded_state_dict 加全局偏移；MFSDP adapter 把保存用 state dict 别名到普通 state_dict，其元数据不含层位。
- **影响对象**：模型权重（静默错误）
- **影响详情**：fsdp_dtensor ckpt 以 PP=1 保存、PP=2 加载时 strict DCP load 成功，但后续 stage 都被第一阶段的层填充，训练照常进行，loss 不一定立刻异常；4-MLP 复现输出 max err 1.0328。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452

### TRN-0076 `async_save_skips_tracker_write_non_megatron_scratch_restart` verl async_save 漏写 tracker，重启后从头训练

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-21 · 旧号 CKPT.27

- **原因对象**：权重/检查点 / verl / trainer async_save 跳过分支
- **原因行为**：async_save=True 时 _save_checkpoint 无条件跳过写 tracker、不检查 actor.strategy；只有 Megatron manager 会补写 tracker，FSDP 系未实现。
- **影响对象**：可用性/进度；模型权重（静默错误）
- **影响详情**：非 Megatron 后端下 ckpt 完整落盘、只有一条 INFO 日志；重启时 find_latest_ckpt_path 返回 None，resume_mode=auto 判为无 ckpt，静默从 step 0 重训并覆写盘上完好的 ckpt。SFT 不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7952

### TRN-0077 `swiglu_interleave_layout_unconverted_on_load` Megatron-LM 加载不做 SwiGLU 交织转换，通道错配

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-09-23 · 旧号 CKPT.28

- **原因对象**：权重/检查点 / megatron-lm / 原生 ckpt 加载 SwiGLU 交织转换
- **原因行为**：--moe-mlp-glu-interleave-size 32 让激活侧按交织解释 FC1 的 gate/up，但原生加载 contiguous ckpt 时不做对应的权重重排。
- **影响对象**：模型权重；训练信号（质量退化）
- **影响详情**：无 crash、无 warning，SwiGLU 配对错误通道，训练照常推进；MXFP8+CuTeDSL 配置下 initial LM loss 约 2.2，正确路径约 0.2，报告者确认为布局错配而非 FP8 舍入。Megatron-Bridge 加载时显式转换，不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7576

### TRN-0081 `cli_resume_arg_never_reaches_train` trl CLI 不转发 resume_from_checkpoint，从头重训

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-09-28 · 旧号 CKPT.32

- **原因对象**：权重/检查点 / trl / CLI 入口 trainer.train 调用
- **原因行为**：七个训练 CLI 入口把 resume_from_checkpoint 解析进 training config，但调用 trainer.train() 时不转发该参数，而 Trainer.train() 不会自动从 config 读取。
- **影响对象**：可用性/进度（静默错误）
- **影响详情**：通过 CLI 传 --resume_from_checkpoint 的用户以为在续训，run 实际从 step 0 重新训练，无 crash 无警告，进度条从零起步是唯一可见信号；复现中 step 2 存 ckpt 后以 max_steps=3 resume 执行了三步。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7391
- **关联**：var:TRN-0056

### TRN-0082 `explicit_ckpt_step_overridden_by_release_or_newer_nonpersistent` Megatron 显式 --ckpt-step 被自动发现逻辑覆盖

`故障` · `active` · `shared` · `verified` · `var` · 发现 2026-10-12 · 旧号 CKPT.33

- **原因对象**：权重/检查点 / megatron-lm / checkpointing ckpt 选择逻辑
- **原因行为**：显式 ckpt 选择有三处被覆写：真值检查吞掉 ckpt_step=0；tracker 为 release 时只改 iteration 不重置 release；non-persistent iteration ≥ 请求值时优先加载它。
- **影响对象**：模型权重；指标/日志（静默错误）
- **影响详情**：rollback 与按步评估静默加载错误 ckpt，无 crash 无警告：tracker=100 时请求 0 实选 iter_0000100，tracker 为 release 时请求 100 实选 release；数据进度与模型状态错配，评估指标归因到错误步。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8110；https://github.com/NVIDIA/Megatron-LM/issues/9664
- **关联**：var:TRN-0056

### TRN-0101 `adam_moment_not_resumed` resume 未恢复 optimizer state，Adam 以零矩接续训练

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-08-17 · 旧号 OPT.01

- **原因对象**：权重/检查点 / 通用 / resume 的优化器状态加载
- **原因行为**：resume 只加载 model 权重而不加载 optimizer，或加载了但 key 对不上，Adam 矩为零却接在已训练很久的权重上，等效突然更换优化器状态。
- **影响对象**：优化器状态；训练轨迹（质量退化）
- **影响详情**：resume 后前几百 step 表现得像重新 warmup，随后可能出现 spike；权重本身正确。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：分布式 resume 常规事故；
- **关联**：var:TRN-0051

### TRN-0125 `async_ckpt_worker_failure_strands_peers` Megatron 持久化 ckpt worker 异常导致全 rank 挂死

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 ACT.04

- **原因对象**：权重/检查点 / megatron-lm / 持久化 ckpt worker 异常传播
- **原因行为**：persistent ckpt worker 子进程异常或硬退出时不发布 completion record，父进程只轮询 completion queue、不把 worker 错误转成分布式错误，失败状态也不清理。
- **影响对象**：可用性/进度；模型权重（挂起）
- **影响详情**：开启 --use-persistent-ckpt-worker 时单 rank worker 故障即把全部分布式 peer 挂死在 ckpt finalize，step 计数冻结；若 watchdog 重启 job 并 resume，可能静默接上写了一半的 ckpt。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/6970；https://github.com/NVIDIA/Megatron-LM/pull/6971

### TRN-0151 `expert_weight_id_misbind` EP 运行时布局与 ckpt/HF 转换专家序号不一致，专家错绑权重

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-08-17 · 旧号 MOE.02

- **原因对象**：权重/检查点 / 通用 / EP 布局与 ckpt 专家序号约定
- **原因行为**：运行时 EP 布局与 ckpt / HF 转换使用的专家序号约定不一致，router 选中 expert k 时实际计算的是另一套专家权重。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：无报错，训练在错绑的专家上自洽地继续，评测结果像换了一个模型。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：同 CKPT.01。
- **关联**：var:TRN-0050

### TRN-0184 `lora_target_modules_silent_partial_match` TRL 示例 LoRA target_modules 静默欠匹配

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-24 · 旧号 SFT.07

- **原因对象**：权重/检查点 / trl / LoRA target_modules 选择器
- **原因行为**：未匹配模块的 target_modules 条目被静默跳过且无告警；官方示例对 NemotronH 给出 Llama 式 MLP 名，Mamba-2 与 MoE 层名不同，adapter 只挂上 56 层中的 4 层 attention。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：DPO LoRA 25 步 loss 钉在 0.6931=ln(2)、模型行为不变；SFT 场景只训了约 7% 的层，loss 会降但远弱于预期，曲线上无法区分。全程无 crash、无 warning，复制官方示例即触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6773；https://github.com/huggingface/trl/issues/7765

### TRN-0193 `teacher_model_rebuilt_fp32_default_attn_mismatch` trl SDFT/SDPO teacher 回落 fp32 与默认 attn

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-10-10 · 旧号 SFT.16

- **原因对象**：权重/检查点 / trl / SDFT/SDPO teacher 构建参数
- **原因行为**：policy 以实例传入时 model_init_kwargs 为空，create_model_from_path 重建 teacher 时回落 float32 与默认 attention 实现，未继承 student 的设置。
- **影响对象**：训练信号；输出分布（静默错误）
- **影响详情**：teacher 与 student 从 step 0 起 dtype/attention 双重不一致（如 policy bf16+eager → teacher fp32+sdpa），KL/JSD 蒸馏信号系统性偏差、随 SDPA 后端漂移，fp32 teacher 多占显存；日志无提示。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7618；https://github.com/huggingface/trl/pull/7597
- **关联**：var:distillation_teacher_dtype_mismatch_jsd_sign_flip

### TRN-0235 `teacher_engine_never_receives_real_weights` verl 多教师蒸馏的教师引擎继承 dummy 加载，始终用随机权重

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-06 · 旧号 RL-RO.13

- **原因对象**：权重/检查点 / verl / 教师配置 load_format 缺省继承
- **原因行为**：多教师 OPD 经 sparse Hydra override 构造教师配置时，缺省 inference 字段从 RolloutConfig 继承 load_format=dummy，而教师引擎没有任何后续权重同步纠正。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：受影响教师整段训练都用随机初始化权重给出蒸馏信号；蒸馏 loss 正常计算、正常下降，学生被拉向随机教师的输出分布，无 crash、无警告，唯一线索是蒸馏收益远低于预期。单教师 YAML 路径缺省为 auto。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7742
- **关联**：var:TRN-0052

### TRN-0237 `fsdp2_to_empty_unties_tied_embeddings` verl FSDP2 加载 to_empty() 断开 tied 权重绑定

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 RL-RO.15

- **原因对象**：权重/检查点 / verl / FSDP2 全量 state dict 加载
- **原因行为**：fsdp2_load_full_state_dict 用 to_empty() 物化非零 rank 参数，为每个参数分配全新存储，tied lm_head 与 embedding 的别名就此断开，之后未重新 tie。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：无 crash、无指标异常，loss 照降；tied 模型走 FSDP2 meta init 加载后，非零 rank 静默按 untied 训练，embedding 只收 input 侧梯度（实测 grad norm 0.3548→0.2271）。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7835；https://github.com/verl-project/verl/issues/7834

### TRN-0278 `lora_ckpt_missing_moe_routing_rng` mindformers LoRA 续训 ckpt 漏存 MoE 路由态与 RNG

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：权重/检查点 / mindspore / LoRA ckpt 保存范围
- **原因行为**：save_trainable_only 只存 LoRA A/B，漏存每步更新且影响下一步专家路由的 MoE expert_bias/tokens_per_expert，也不存各 rank RNG 状态。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：8 卡 PyNative LoRA 微调第 40 步仅存 LoRA 参数与优化器后续训，第 41-50 步与连续训练不对齐：loss 最大绝对误差 3.89e-4，grad norm 最大绝对误差 0.0435、最大相对误差 27.4%；无报错。
- **改进措施**：检测 断点续训与连续训练在重叠步做 loss/grad norm 对账；隔离实验分别恢复 RNG 与 MoE 状态定位偏差来源。；修复 修复 MR !8868（open）：LoRA trainable-only ckpt 追加 MoE expert_bias/tokens_per_expert，ckpt I/O 前按 rank 原子保存 RNG sidecar（加载优化器续训时恢复，老断点缺 sidecar 兼容告警）；修复后第 41-50 步 loss/grad norm 误差 0.0/0.0%。https://atomgit.com/mindspore/mindformers/merge_requests/8868
- **来源**：https://atomgit.com/mindspore/mindformers/merge_requests/8868；https://gitcode.com/mindspore/org-issues/issues/43525

### TRN-0306 `mswift_last_ckpt_symlink_shared_tmp_race` ms-swift last-checkpoint 符号链接共享 tmp 路径竞态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：权重/检查点 / ms-swift / last-checkpoint 符号链接更新
- **原因行为**：update_last_checkpoint_symlink 用固定暂存路径 last-checkpoint.tmp：并发保存回调互删对方暂存链接，os.replace 后发布别人的目标且返回成功，另一方丢暂存链接
- **影响对象**：模型权重（静默错误）
- **影响详情**：并发 checkpoint 保存（如多进程训练各自更新 last-checkpoint，或保存与导出重叠）时，训练完成后 last-checkpoint 链接可能指向另一个（旧的或别人的）checkpoint 目录，且一个调用方收到成功返回；按该链接恢复训练会静默加载错检查点，无任何报错。
- **改进措施**：检测 发布后 readlink 校验目标等于自身 checkpoint 名；并发保存时对链接做轮询比对；修复 待定（issue open：给出确定性双线程 barrier 复现与修复方向——每次更新用唯一暂存名（如 mkstemp 风格/pid 后缀）；swift 侧修复 PR 未见）
- **来源**：https://github.com/modelscope/ms-swift/issues/10336

### TRN-0352 `msllm_mg2hf_grouped_qkv_plain_unpack` MCore→HF 拆 grouped QKV 错位致导出模型乱码

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：权重/检查点 / mindspeed-llm / convert_mg2hf QKV unpack
- **原因行为**：convert_mg2hf 的 unpack 分支按 [Q,K,V] 顺序切 fused linear_qkv，而 GQA 模型在 MCore 里存的是 [Q 组,K,V] 交错布局，切完 q/k/v_proj 全错位。
- **影响对象**：模型权重；输出内容（静默错误）
- **影响详情**：Qwen3-0.6B（TP=PP=EP=1）无训练 round-trip 后 311/311 键齐全，但仅 q_proj/k_proj/v_proj 有差（max_abs 0.42~0.67），其余为 0；生成 aseña/Glish/ature 类重复碎片，原 HF 权重同脚本正常。
- **改进措施**：检测 转换后逐 tensor 对比原始 HF ckpt，重点看 q/k/v_proj 的 mean_abs 是否非零；修复 issue #1532 建议新增 _split_grouped_qkv_weight，按 num_attention_heads/num_query_groups 分组拆分（issue closed，正文未附修复 PR，未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1532

### TRN-0356 `msllm_ms_ckpt_missing_qkv_bias_strict_false` MindSpore 加载 ckpt 缺键被 strict=False 吞掉

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：权重/检查点 / mindspore / MindSpore load_state_dict
- **原因行为**：MindSpore 路径转换出的 ckpt 缺 linear_qkv.bias 与 linear_fc1.layer_norm_weight，加载报 Missing key；改 strict=False 后缺键被跳过、参数保持随机初始化。
- **影响对象**：模型权重；训练轨迹（报错）
- **影响详情**：按 install_guide 与 quick_start 做完权重转换后训练起不来（load_state_dict 报 missing key）；改 strict=False 能跑，但缺失键对应参数保持初始化值、等于部分随机初始化继续训练，对结果影响未知
- **改进措施**：检测 加载后逐层比对 missing/unexpected 清单，必须为空才继续；对 qkv bias 与 fc1 layernorm 参数做加载前后指纹比对；修复 issue #1337 只给出把 strict 改 False 的规避（closed，无修复 PR，未核实）；正解是让权重转换补齐或映射这两个键，不要用 strict=False 掩盖
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1337

### TRN-0359 `msllm_hf2mg_convert_ckpt_path_mismatch` hf2mg 自动转换与切分策略不对齐致加载失败

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：权重/检查点 / mindspeed-llm / hf2mg convert + VPP 切分
- **原因行为**：示例脚本默认带 --enable-hf2mg-convert，会就地把 CKPT_LOAD_DIR 的 HF 权重转成 mg；README 却让人先转换再传转换后目录，且转换脚本未给 VPP 而预训练脚本给了。
- **影响对象**：可用性/进度；模型权重（报错）
- **影响详情**：按 README 填转换后路径启动，报 AssertionError: cannot find safetensor, please check load dir；对齐转换与 VPP 后仍可能以 KeyError: model0 退出，预训练拉不起来。
- **改进措施**：检测 启动前断言 CKPT_LOAD_DIR 内是否含 HF safetensors 与 --enable-hf2mg-convert 是否同时成立；核对转换脚本与训练脚本的 tp/pp/ep/vpp；修复 issue 建议文档提醒：带 --enable-hf2mg-convert 时不要先做转换；并在切分脚本补 VPP 参数或从预训练脚本移除 VPP（closed，未附修复 PR，未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1299

### TRN-0499 `trl_fsdp2_ref_model_zero_shards` TRL FSDP2 参考模型非 rank0 分片全零

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：权重/检查点 / trl / prepare_fsdp
- **原因行为**：cpu_ram_efficient_loading 下其余 rank 填零并期待 broadcast；TRL prepare_fsdp 只调 fully_shard（无 broadcast），非本地 rank0 分片保留零。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：FSDP2+cpu_ram_efficient_loading 时 DPO/KTO/RLOO/GRPO(beta>0) 参考模型与 SDFT/SDPO 教师在非 rank0 分片全零：ref logprob/KL 按错误参考计算，静默产出偏置 loss；无 crash。
- **改进措施**：检测 加载后比对 ref 模型 full_tensor() 与 checkpoint 权重（issue 附最小复现断言）；对比 FSDP1 同配置 ref logprob；修复 待定（issue open 2026-10-28；FSDP1 的 sync_module_states 不受影响；需 TRL 在 FSDP2 包装前 broadcast 或等 transformers#45649 meta 方案配套）
- **来源**：https://github.com/huggingface/trl/issues/7993

### TRN-0542 `deepspeed_zero_reexport_stale_index_loads_old_weights` DeepSpeed ZeRO 二次导出残留旧索引加载旧权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：权重/检查点 / deepspeed / zero_to_fp32 导出索引清理
- **原因行为**：向已有输出目录再次导出 ZeRO 检查点时不清理旧 index/shard：先分片 FP32 后单文件 BF16 导出返回成功，目录加载器仍按残留旧索引读旧分片
- **影响对象**：模型权重（静默错误）
- **影响详情**：第二次转换本身写对，但 stale index 让 loader 读到旧权重：后续训练或推理静默使用旧模型，无报错；DeepSpeed master 8d4f29c7、含无 mock 复现脚本
- **改进措施**：检测 导出后校验 index 文件时间戳与权重 dtype/数值指纹（如 tag 值断言）；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8954（open，Retire stale checkpoint artifacts after replacing a ZeRO export，未合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8952；https://github.com/deepspeedai/DeepSpeed/pull/8954

### TRN-0707 `torchtitan_async_pinned_staging_before_optim_step` 异步 ckpt 落盘先于优化器步存旧权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：权重/检查点 / torchtitan / async ckpt staging 流排序
- **原因行为**：DCP DefaultStager 在自有 stream 从后台线程拷贝、不等待当前流；不 log 的步上 train_step 在 optim.step() 后立即返回无 host 同步，save 开始时优化器步可能仍在执行
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：ckpt 存进 step 前的权重/优化器状态或新旧混合，保存成功无警告；resume 后 loss 与原轨迹不一致（2xH100 验证，修复后 bitwise 相等）
- **改进措施**：检测 ckpt 频率与 log 频率错开配置下做 resume 对拍（loss bitwise）；staging 前后对参数做 stream 同步 checksum；修复 修复 PR https://github.com/pytorch/torchtitan/pull/5989 已 merged（2026-11-10T07:14Z）；发布未核实
- **来源**：https://github.com/pytorch/torchtitan/pull/5989

### TRN-0708 `torchtitan_generator_lmhead_reshard_uninitialized` generator 权重加载 reshard 读未初始化分片

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-10

- **原因对象**：权重/检查点 / torchtitan / generator FSDP reshard
- **原因行为**：lm_head/norm 组步间停留 FORWARD 态（norm 进 CUDA graph 无 hook），load 时 unshard 的 all-gather 在 prefetch stream 不等当前流填充分片
- **影响对象**：模型权重；输出分布（质量退化）
- **影响详情**：流式 LoRA adapter-only load 从未初始化分片 gather lm_head/norm——之后每个 rollout 全垃圾（reward 0、logprob diff -0.96，816B FULL CUDA graphs）
- **改进措施**：检测 每次权重同步后对 generator/trainer logprob 差监控（阈值远小于 1）；load 后抽查 lm_head/norm 与 trainer 权重一致；修复 修复 PR https://github.com/pytorch/torchtitan/pull/5982 （open，2026-11-09）：_reshard 先 complete_fsdp_grouped_forward 再 reshard；Qwen3.5-35B LoRA 10 次 load 权重不变、logprob diff -0.001，816B 200 步保持 -0.004~-0.005
- **来源**：https://github.com/pytorch/torchtitan/pull/5982

### TRN-0723 `megatron_swiglu_gtp_ckpt_gate_up_region_misorder` SwiGLU GTP 分片 ckpt 转换 gate/up 区域错位

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-11

- **原因对象**：权重/检查点 / megatron-lm / SwiGLU ckpt 工厂
- **原因行为**：ckpt 工厂假设本地 FC1 是 gate 半段接 up 半段（普通 TP 布局）；GTP 对 TP 本地对连续再切，一个分片可只含 gate 或只含 up 行，复用普通 TP 映射把行写进错误 gate/up 区域
- **影响对象**：模型权重（静默错误）
- **影响详情**：GTP 权重重切训练 SwiGLU/MoE 并把 ckpt 转换到不同 TP/GTP 组合时，转换出的 ckpt 里 FC1 的 gate 行与 up 行部分放错位置（示例：四分之二的行互换区域）；转换不报错、大小正常，加载后模型看似能跑但权重已错位，loss 异常时难以怀疑到 ckpt 布局。
- **改进措施**：检测 待定；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9265 （open，未合入）
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9265
- **关联**：var:TRN-0244

### TRN-0737 `verl_model_only_resume_stale_main_params` verl 只载模型 resume 首步以初始权重覆盖 ckpt

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：权重/检查点 / verl / MegatronCheckpointManager
- **原因行为**：load_contents 不含 optimizer 时只加载模型分片，不调 optimizer.reload_model_params，混精下优化器 FP32 main params 仍是建优化器时的初始权重。
- **影响对象**：模型权重（静默错误）
- **影响详情**：resume 后首个 optimizer.step() 用陈旧 main params 把刚加载的 ckpt 权重覆盖为『初始权重+一步』；无报错，actor/lr、loss、grad norm 均显示正常。
- **改进措施**：检测 resume 后第一步前后各 dump 一步参数范数与 ckpt 对照；model-only resume 后首个 step 的权重与 ckpt 差应仅为一步更新量；修复 修复 PR https://github.com/verl-project/verl/pull/8605（open）：model-only resume 后 reload optimizer params；未合入
- **来源**：https://github.com/verl-project/verl/issues/8604

### TRN-0748 `deepspeed_checkpoint_tag_nonatomic_latest_mixed` DeepSpeed 检查点 tag 非原子提交致混合状态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：权重/检查点 / deepspeed / save_checkpoint latest 写入
- **原因行为**：rank0 在本 rank 文件落盘后、dist.barrier() 之前就写 <save_dir>/latest，且各 rank 用 torch.save 直接写最终文件名并原地截断 latest，中间无临时文件与 fsync
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：#9067：latest 指向缺 ZeRO 分片的 tag，每次重启抛 ZeRORuntimeException 直到人工改 latest；#9066：回滚后重存崩溃留两次 run 混合分片，load 成功且静默续训
- **改进措施**：检测 保存后校验 tag 目录内各 rank 分片齐全再读 latest；跨 run 复用 tag 时比对 client_state 与分片内的 run 标识；修复 已有修复 PR/MR：https://github.com/deepspeedai/DeepSpeed/pull/9071（发布状态待核实）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9067；https://github.com/deepspeedai/DeepSpeed/issues/9066；https://github.com/deepspeedai/DeepSpeed/pull/9071

### TRN-0764 `torchtitan_resume_step_rollback_torn_checkpoint` resume-step 回滚重存覆盖旧 step 目录致撕裂 ckpt

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：权重/检查点 / torchtitan / Checkpointer 保存路径
- **原因行为**：--resume-step K 只设 load_step，重训仍写回被放弃 run 的 step-N；DCP 默认 overwrite=True 原地截断分片，崩溃可留半新半旧 step，旧 .metadata 仍让它成为最新可恢复点。
- **影响对象**：模型权重；可用性/进度（静默错误）
- **影响详情**：重存崩溃后重启：或每次 CheckpointException EOFError（loud），或不报错加载 rank0 新 run、rank1 旧 run 的混合分片；不崩溃时无 flag 重启续旧 run 最新 ckpt，带 flag 回 K 丢进度。
- **改进措施**：检测 rollback 时检查目标 step 目录是否已存在；保存后校验各 rank 分片来源与 .metadata 一致。；修复 待定（issue open 2026-11-12；维护者建议配置期 ValueError，未实现）
- **来源**：https://github.com/pytorch/torchtitan/issues/6064

### TRN-0782 `mindformers_load_balanced_resume_drops_optim_state` load_balanced 续训整份优化器状态未加载，loss 发散

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：权重/检查点 / mindspore / load_balanced 分片加载映射
- **原因行为**：开启 checkpoint.load_balanced 时加载侧按均衡映射取分片，main_param/adam_m/adam_v 共 450 个参数未匹配装载，只在 load_param_into_net 的 WARNING 里被列出
- **影响对象**：优化器状态；训练信号（静默错误）
- **影响详情**：第5步存盘续训后，第6步loss与未中断相同（11.772970），第7步起较未中断偏高：11.786654、11.795470、11.748751、11.689173，差值从0.02涨到0.07；remove_redundancy取值不影响复现，load_balanced=False时差值全0。
- **改进措施**：检测 续训与连续训练逐步比对 loss；检查 not loaded 的参数是否全部是 main_param.*/adam_m.*/adam_v.*；修复 待定（issue open；已定位到 mindformers/checkpoint/checkpoint.py，分片文件与 metadata 条目完整，属加载侧丢失）
- **来源**：https://gitcode.com/mindspore/mindformers/issues/2522

### TRN-0806 `deepspeed_universal_ckpt_frozen_buffers_not_restored` universal ckpt 恢复漏冻结参数与 buffer

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：权重/检查点 / deepspeed / universal ckpt 加载分支
- **原因行为**：load_universal 分支跳过 load_module_state_dict，权重只从 zero/<param>/fp32.pt 恢复；ds_to_universal 只为优化器拥有的参数写该文件，冻结参数与 buffer 无来源。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：ZeRO-1/2/3 均复现：冻结 Linear 与 BatchNorm 的 weight/bias/running_mean/running_var/num_batches_tracked 加载后与保存值不同（max 差 0.17~2.0），训练从错误初值继续且无告警。
- **改进措施**：检测 加载 universal ckpt 后逐 tensor 对比保存/加载 state_dict；确认已复制进 universal 目录的 *_model_states.pt 是否被消费；修复 待定（issue #9134 open，2026-11-20；未见修复 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9134

### TRN-0807 `megatron_tracker_empty_file_restart_no_train` Megatron tracker 半写空文件致重启不训练

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-26

- **原因对象**：权重/检查点 / megatron-lm / checkpointing tracker
- **原因行为**：rank0 每次保存后非原子重写 tracker、覆盖 latest_train_state.pt；0.20.1 的 read_metadata 读到空 tracker 时打印 ERROR 并 sys.exit()。
- **影响对象**：可用性/进度；指标/日志（报错）
- **影响详情**：0.20.1 上 tracker 为空时每次重启直接退出、11/12 次退出码 0，调度器当成功；main 上空 latest_train_state.pt 每次重启失败，--save-retain-interval 下后续保存报 ValueError。
- **改进措施**：检测 保存后检查 tracker 与 latest_train_state.pt 的非空/可解析性；把作业退出码 0 但 step 未前进纳入健康检查；修复 draft PR #9717（open，2026-11-23）：temp+fsync+os.replace 原子写 tracker，read_metadata 不可读时 exit 1，--save-retain-interval 解析失败显式报错
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9713；https://github.com/NVIDIA/Megatron-LM/pull/9717；https://github.com/NVIDIA/Megatron-LM/issues/10127；https://github.com/NVIDIA/Megatron-LM/pull/10128
- **关联**：var:TRN-0748

### TRN-0841 `openrlhf_zero2_resume_ema_fp32_reset` OpenRLHF ZeRO-2 resume 重置 EMA 与 FP32 均值

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：权重/检查点 / openrlhf / actor save/load_ckpt
- **原因行为**：save_checkpoint 只存 actor.model；resume 用 pretrain 重建 EMA，未恢复 ema_model、ema_fp32 与 EMA 计数。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：从 step 500 的 actor ckpt 恢复后 212 个 bf16 EMA 元素与连续训练不一致（最大绝对差 0.208984），FP32 累积器为空、EMA 计数为 0；导出权重偏离。
- **改进措施**：检测 中断恢复演练：同一 seed 连续跑 1000 步 vs 500 步存盘重启，逐步比较 EMA 参数、ema_fp32 与 time_steps；导出 HF 权重与未中断基线比对。；修复 PR #1441（open，2026-11-30）：把 FP32 EMA 累积器存到 CPU 并在恢复时搬回 EMA 参数设备；未合入、未发布
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1440

### TRN-0856 `deepspeed_latest_universal_stale_pointer_resume_rollback` DeepSpeed universal 重启重载旧转换点跳过新 ckpt

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-03

- **原因对象**：权重/检查点 / deepspeed / universal ckpt 指针
- **原因行为**：ds_to_universal.py 另写 latest_universal 指针，save_checkpoint 只更新 latest；无 tag 重启且 load_universal 仍开启时读取旧指针，回到转换点
- **影响对象**：模型权重；优化器状态；训练轨迹（静默错误）
- **影响详情**：转换输出与 save 同目录、load_universal 保持开启、重启调用 load_checkpoint(root) 时，从 global_step2_universal 而非 step4 恢复；两 rank step=2、退出码 0、无警告，每次重启回到同一点。
- **改进措施**：检测 检查 save root 下 latest 与 latest_universal 的 mtime/tag 是否一致；在 load_universal 开启时连续 save→kill→restart，记录恢复 step 与 latest 指向。；修复 待定（2026-12-02 评论称已复现并准备好修复：写 latest 时删除 latest_universal，缺失时告警并回退加载 latest；截至 2026-12-03 尚未开 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9218

### TRN-0862 `openrlhf_lora_combiner_wrong_class_drops_adapter` OpenRLHF LoRA 合并按错误模型类导出丢适配器

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：权重/检查点 / openrlhf / lora_combiner
- **原因行为**：合并器硬编码 AutoModelForCausalLM/AutoTokenizer；SFT 策略是 Qwen3_5ForConditionalGeneration，adapter key 前缀不同，按 CausalLM 加载。
- **影响对象**：模型权重（静默错误）
- **影响详情**：Qwen3.5-0.8B 的 12 个 LoRA-B 均非零，合并后 12 个目标投影与基座逐位相同；架构变为 Qwen3_5ForCausalLM、153 个视觉张量清零，输出仍是“成功”。
- **改进措施**：检测 合并后逐张量与基座比对，检查 adapter key 前缀与模型类；核对输出 config 的 architectures 与视觉张量数量；修复 待定（issue 评论指出 apply_lora 应按 is_vlm_model 分支选择 AutoModelForConditionalGeneration/AutoProcessor；未见 PR）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1465

### TRN-0867 `megatron_dist_ckpt_int16_remainder_as_main_weight` 分布式优化器 ckpt 存 int16 余数冒充主权重

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-05

- **原因对象**：权重/检查点 / megatron-lm / DistributedOptimizer 参数保存
- **原因行为**：get_parameter_state_dp_zero 把 TE FusedAdam 的 int16 余数当 param 收进 fp32 缓冲；fully_reshardable 等 ckpt 因此不含 fp32 主权重。
- **影响对象**：模型权重；优化器状态；训练轨迹（静默错误）
- **影响详情**：无余数模式加载把 int16 整数当 fp32 主权重且无报错，下一步写进模型权重；带余数模式 assert dtype；dp_reshardable 跨设置加载时 DCP 按加载侧 dtype 静默截断。
- **改进措施**：检测 保存后检查 ckpt 中 param 状态是否为 fp32 主权重并与运行时 master weight 对拍；跨 store_param_remainders 设置加载后比对首步参数与 loss。；修复 PR https://github.com/NVIDIA/Megatron-LM/pull/10126 （open，2026-12-04，已 rebase；未合入未发布）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10125；https://github.com/NVIDIA/Megatron-LM/pull/10126

### TRN-0877 `msswift_ckpt_double_language_model_prefix` ms-swift 全参 ckpt 键名双重 language_model 前缀

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：权重/检查点 / ms-swift / checkpoint state_dict 键名
- **原因行为**：全参保存直接 state_dict() 运行时 patched 模块树，多模态模型键名多出 model.language_model. 一层；config 仍写标准架构
- **影响对象**：模型权重（静默错误）
- **影响详情**：safetensors 键与 config 架构不匹配；swift infer/deploy 可加载，原生 transformers/vLLM 报数百权重未初始化，外部评测与部署失败
- **改进措施**：检测 保存后按 config 架构用原生 transformers/vLLM 加载；比对 checkpoint 键名前缀与 expected_keys；修复 待定（issue open，main 4.7.0.dev0；维护者问 vLLM/transformers 版本，尚无修复 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10702

### TRN-0900 `trl_dpo_kto_glm53_linear_attn_conv_frozen_bf16` DPO/KTO 小学习率下 GLM conv 权重冻结

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：权重/检查点 / transformers / GLM conv1d 加载 dtype
- **原因行为**：FP8 checkpoint 加载后 q/k/v_conv1d 合并成的 conv1d 仍为 bf16；DPO/KTO 默认 lr=1e-6 的更新低于 bf16 间距。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：tiny-GLM5 DPO/KTO 实测 conv1d.weight 在 train() 后逐位未变，q_proj 正常更新；学习率 2e-5 的 SFT 才会更新。影响 transformers 5.18–5.27 的 GLM-5.3-Flash 偏好/RL 训练，无报错。
- **改进措施**：检测 训练前后逐位比较 conv1d.weight 与 q_proj.weight；打印参数 dtype，bf16 的 conv1d 在 lr≤1e-6 下应怀疑未更新。；修复 规避：加载后把 conv1d 权重转 fp32，或提高学习率到能跨过 bf16 间距；上游 transformers issue #51885 未修，未见 TRL PR。
- **来源**：https://github.com/huggingface/trl/issues/8873；https://github.com/huggingface/transformers/issues/51885

### TRN-0906 `mindspeed_llm_ha_recovery_missing_expert_bias` MindSpeed-LLM HA 恢复漏搬 expert_bias buffer

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-12-12

- **原因对象**：权重/检查点 / mindspeed-llm / TFT 内存恢复状态迁移
- **原因行为**：TFT 进程级恢复只迁参数和优化器矩，不包含注册 buffer；重启 rank 的六个路由 expert_bias 收完内存修复数据后仍为零，首个重放步按零偏置路由。
- **影响对象**：模型权重；隐状态；训练信号（静默错误）
- **影响详情**：DeepSeek-V4 16×950DT 确定性训练：隔离掩码后 forward/local loss 各 2/32 份差异，均来自重启 rank 8；恢复原始 FP32 bias 后 160/160 匹配，BF16 往返仍 159/160 差异。
- **改进措施**：检测 恢复后逐 rank 对比 expert_bias 与基线；对重放步做逐 microbatch forward/local loss 对拍，并检查注册 buffer 是否随参数/优化器状态一起迁移。；修复 待定（issue open，2026-12-11；期望恢复时带上回滚安全点的原始 FP32 偏置，不把 BF16 往返值当等价）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/2018
- **关联**：var:TRN-0749

### TRN-0907 `megatron_upcycling_nonsilu_glu_corrupt` MoE upcycling 非 SiLU GLU 权重错分且丢 bias

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：权重/检查点 / megatron-lm / upcycling_utils 状态字典转换
- **原因行为**：dense→MoE 上采样只按 SiLU 拆 [gate;up]：非 SiLU GLU 按 granularity 直切而非逐对分组；Squared-ReGLU 缩放用 1/3 而非 1/4；TE 分支漏转 bias。
- **影响对象**：模型权重；隐状态（静默错误）
- **影响详情**：upcycle 后 step 0 即偏离 dense 函数保持：GEGLU granularity=2 rel-L2 1.316、Squared-ReGLU 1.556、GELU g=1 0.252；TEGroupedMLP fc1/fc2 bias 全 0；无报错。
- **改进措施**：检测 upcycle 后对 step 0 的 MoE 与 dense MLP 输出做 rel-L2/逐元素对拍；检查 TEGroupedMLP 的 fc1/fc2 bias 是否全零、router.bias 是否按组复制。；修复 待定（issue open，2026-12-11，未给出修复 PR）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10486

### TRN-0910 `msswift_megatron_rng_shard_dp_cp_collapse` ms-swift Megatron ckpt 按 DP×CP 折叠 RNG 状态

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：权重/检查点 / ms-swift / _get_rng_state 分片
- **原因行为**：非 FSDP MCore ckpt 把 rng_state 包成 (PP,TP) ShardedObject，replica_id 含 CP；所有 DP×CP rank 被当副本，存档丢弃其余 RNG，恢复时全被 rank0 覆盖。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：32×B300 TP1/PP1/CP4/DP8 恢复首步 grad_norm +1.519、max|Δloss| 6.89e-4（8×H800）；dp_cp_rank>0 的 RNG 被 rank0 覆盖，无报错。
- **改进措施**：检测 恢复前后逐 rank 比较 CUDA RNG state；CP>1 或变长 packing、开 --save_rng/--load_rng 时对拍恢复步 loss/grad_norm。；修复 issue 作者给出向后兼容修复：rng_state 按 (PP,TP,DP×CP) 三维分片、replica_id=0，并在 common.pt 记录 swift_rng_sharding/dp_size/cp_size；未核实是否合入（issue open）。
- **来源**：https://github.com/modelscope/ms-swift/issues/10767

### TRN-0941 `megatron_dist_ckpt_process_group_integrity_bypass` dist_checkpointing 分组加载跳过完整性校验

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：权重/检查点 / megatron-lm / dist_checkpointing 校验路径
- **原因行为**：load 的 process_group 只传给 metadata 判定，未传给两个完整性校验；校验函数硬编码全局 rank0 与 WORLD 广播/早退。
- **影响对象**：模型权重；测试判定（静默错误）
- **影响详情**：4×H200：pg0=[0,1] 载入完好 ckpt，pg1=[2,3] 载入删掉 integrity.json 的坏 ckpt，verify_integrity=True 静默成功；validate_access_integrity 也跳过重叠/缺分片检查。
- **改进措施**：检测 用两个不含全局 rank0 的子组分别 load 不同 checkpoint（一份删 integrity.json、一份制造 overlapping/missing shard），断言应抛 CheckpointingException；检查子组调用是否挂在 broadcast_object_list。；修复 上游建议给 verify_integrity_manifest/validate_integrity_and_strict_load/validate_sharding_integrity/_validate_common_state_dict 增加 process_group 并转发，rank0 与广播按 get_global_rank(process_group,0) 限定；issue open，未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10537

### TRN-0977 `mindspeed_llm_noop_layers_convert` MindSpeed 权重转换 noop 层索引错乱

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：权重/检查点 / mindspeed-llm / BaseConverter noop-layers
- **原因行为**：BaseConverter 在 --num-layer-list 非均匀时按 layer_list 建本地索引，--noop-layers 归属却按 num_layers//pp_size 均匀划分；可删错层或 KeyError。
- **影响对象**：模型权重（静默错误）
- **影响详情**：2 PP、12 层、--num-layer-list 8,4、--noop-layers 9：均匀口径把 noop 定位到 stage1 本地 3，实际层 9 在 stage1 本地 1；移除错层后转换继续，权重与配置错位。
- **改进措施**：检测 用非均匀 --num-layer-list + --noop-layers 对比转换前后实际保留层号与层索引映射；检查是否落到错误 PP stage。；修复 修复 PRs https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5384 （open，2026-12-16）与 https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5411 （open，2026-12-27，按累计层偏移覆盖通用/DeepSeek4/Mg2Hf）；均未合入/发布未核实
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/2026；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5384；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5411

### TRN-0999 `trl_ref_adapter_copy_skips_default_weights` TRL 参考 adapter 复制跳过 .default 权重

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：权重/检查点 / trl / DPO/GRPO/KTO/RLOO 参考副本复制
- **原因行为**：DPO/GRPO/KTO/RLOO 用 '.default.' in name 过滤适配器权重；ParameterDict 参数名以 .default 结尾无尾点而被跳过，ref 保留零初值；空分片 abs().max() 抛错。
- **影响对象**：模型权重；输出分布；训练信号（静默错误）
- **影响详情**：实测 main fbd9638：Embedding LoRA ref/default logits 最大差 0.057617，IA3 差 0.009644；参考 KL/DPO 惩罚从第0步起算错且无警告；ZeRO-3 空分片触发 RuntimeError: max()。
- **改进措施**：检测 用 PEFT Embedding LoRA / IA3 构造 DPOTrainer，use_adapter(default/ref) 比较初始 logits 是否一致；断言 ref 权重已复制，并覆盖 .default 结尾参数与空分片。；修复 待定（#9072 open，2026-12-16；报告者已有本地修复 commit d9e2f28 与 23 项测试，未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9072

### TRN-1014 `msadapter_dtensor_clone_layout_lost_momentum_shard` MSAdapter DTensor clone 丢布局致存档丢片

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-17

- **原因对象**：权重/检查点 / mindspore / MSAdapter DTensor.clone
- **原因行为**：DTensor.clone() 未走 DTensor 分支，回落到 mint.clone/copy.deepcopy 返回普通 Tensor，丢失 mesh/placements/全局形状；to() 能保留布局，只有 clone 丢。
- **影响对象**：优化器状态（静默错误）
- **影响详情**：Ascend FSDP 训练 Device Engram：Sinkhorn.load_state_dict 对动量 to().clone()，to() 保留 Shard(0)、clone() 返回普通 Tensor 丢 mesh/placements/全局形状；续训数值可一致，但再次存档动量丢片。
- **改进措施**：检测 在 Ascend 上构造 DTensor（Shard(0)），调用 .clone() 后断言 isinstance(dt.clone(), DTensor) 且 mesh/placements/全局形状不变；在 Sinkhorn.load_state_dict 的动量路径复验存盘分片。；修复 修复 PR https://atomgit.com/mindspore/mindspore/merge_requests/93701（open，2026-12-18，mirror mindspore-ai/mindspore#815）：保留两个 clone 入口的 DTensor 布局；#29903 未见独立 PR，未核实合入/发布
- **来源**：https://atomgit.com/mindspore/mindspore/issues/29903；https://atomgit.com/mindspore/mindspore/issues/29931

### TRN-1021 `deepspeed_zero3_universal_ckpt_group_hparams_step_shared` ZeRO-3 universal ckpt 参数组超参串组

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：权重/检查点 / deepspeed / ZeRO-3 universal ckpt 加载
- **原因行为**：ZeRO-3 universal 加载把保存的 param_groups[0] 复制进所有组，并让各子组共用同一 state_step 张量；ZeRO-1/2 路径按 zip 配对组。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：CPU 复现：加载 universal ckpt 后 decay/no-decay 两组 (lr, wd) 全变成 group0 的值（bias/norm 吃到 wd 且 lr 翻倍）；AdamW 子组共享 step，resume 2 步 step 2→6 而非 4；无报错。
- **改进措施**：检测 ZeRO-3 universal ckpt 恢复后打印各 param group 的 lr/weight_decay 与各子组 step 张量 id，比较是否与保存时一致；跑 2 步核对 step 增量。；修复 报告者称 PR https://github.com/deepspeedai/DeepSpeed/pull/9080（open，2026-11-13 创建，2026-12-17 仍 open，未合入/未发布）的 commit 07c4ddd 已修复两症状；正式合入与发布未核实
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9327；https://github.com/deepspeedai/DeepSpeed/pull/9080

### TRN-1031 `trl_peft_all_linear_lora_skips_routed_experts` PEFT all-linear 漏挂 MoE 路由专家

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：权重/检查点 / peft / PEFT all-linear 专家映射
- **原因行为**：transformers v5 把 routed experts 融成 3D 参数，peft 仅对部分 model_type 提供 all-linear 专家映射；未覆盖的 all-linear 对路由专家零匹配且不告警。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：Qwen3.5-MoE/Qwen4-MoE 用 all-linear：路由专家 lora_ 参数 0 个、无告警继续（Qwen3-MoE 8 个）；PhiMoE 首步报 AttributeError，DeepSeek-V4 首步尺寸 16 vs 32 崩。
- **改进措施**：检测 构造 LoRA all-linear 训练后统计 named_parameters 中含 '.experts.' 且含 'lora_' 的参数个数，Qwen3.5-MoE/Qwen4-MoE 应为 0 即为漏挂；对 PhiMoE/DeepSeek-V4 跑首步看是否崩。；修复 待定（#9104 open，2026-12-17；报告者定位到 peft 的 all-linear 专家映射缺失，未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9104

### TRN-1050 `verl_vllm_sparse_nccl_cutedsl_w13_corrupt` verl sparse_nccl 遇 CuTe-DSL 写坏 w13

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-19

- **原因对象**：权重/检查点 / verl / vllm_sparse_nccl 权重同步
- **原因行为**：vLLM 0.35 在 SM90 默认选 FlashInfer CuTe-DSL MoE，加载后把 w13 改成 [up|gate] 交错布局；SparseNCCL 权重补丁按 checkpoint 行号直写，未重交错
- **影响对象**：模型权重；输出内容（静默错误）
- **影响详情**：vLLM 0.35 + verl main，Qwen3-30B-A3B bf16：首次全量 seed 后 w13 gate/up 行错位，无报错生成乱码；4 个 prompt 贪心 token 0/4 与 fresh load 一致，moe_backend=triton 对照 4/4
- **改进措施**：检测 SM90 + vLLM 0.35 下 sparse_nccl 首轮 seed 后比对引擎 w13 与 fresh load 张量并逐 token 比对贪婪输出；检查 moe_backend 实际选择与 w13 布局；修复 规避：vLLM sparse 示例固定 moe_backend="triton"（issue 实测 4/4 恢复）；vllm#73265 文档已声明 FlashInfer/AITER 不支持 sparse NCCL，vllm#66002 仅提议告警；未见 verl 侧修复 PR
- **来源**：https://github.com/verl-project/verl/issues/9357
- **关联**：cross:INF-3071

### TRN-1084 `megatron_gdn_rmsnorm_zero_centered_bf16_loss` Megatron GDN out_norm 转换 BF16 精度损失

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：权重/检查点 / megatron-lm / RMSNorm2ZC mapping
- **原因行为**：RMSNorm2ZeroCenteredRMSNormMapping 对 weight 做 -1/+1 变换后仍存 BF16，近 -1 处间距远粗于原小正值；先 FP32 减法再转回也丢精度
- **影响对象**：模型权重；训练轨迹（质量退化）
- **影响详情**：模型转格式（HF↔Megatron）后 out_norm 归一化精度变差：Qwen3.5 GDN 继承 zero_centered_gamma=True，BF16 转换不可逆丢精度，其他 norm 也依赖该设置
- **改进措施**：检测 转换 Qwen3.5 GDN out_norm 权重时比对转换前后数值得失；检查 out_norm 是否被强制走 zero-centered gamma mapping。；修复 待定（#10922 open，2026-12-21；提议 per-module zero_centered_gamma=False override 或保持 FP32；未见 PR）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10922；https://github.com/NVIDIA-NeMo/Megatron-Bridge/issues/7283

### TRN-1104 `trl_bema_callback_resume_state_lost` TRL BEMA 回调 resume 状态丢失

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-23

- **原因对象**：权重/检查点 / trl / BEMACallback
- **原因行为**：BEMACallback 未将 θ0、EMA、running_model 写入 checkpoint；resume 时 on_train_begin 用恢复权重重建这些状态，而非恢复原偏差修正状态。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：4 步训练 step2 存 ckpt 后 resume 跑 step3-4，BEMA running_model 与不中断 run 最大差 1.953e-3（期望 0）；无警告；干扰 resumed-vs-uninterrupted 对比与评测。
- **改进措施**：检测 用 BEMACallback 训 4 步在 step2 存 ckpt，对比不中断 run 与 resume run 的 BEMA/EMA 权重；检查 resume 时是否重建 θ0 与 running_model。；修复 待定（#9145 open，2026-12-22；评论者称将提交保存/恢复 θ0/EMA/running_model 的修复，截至抓取未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9145
- **关联**：var:TRN-1065

## 数据管线

### TRN-0057 `epoch_boundary_resume_silent_skip` verl SFT 在 epoch 边界 resume 静默跳过下一 epoch

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 CKPT.08

- **原因对象**：数据管线 / verl / dataloader epoch 迁移恢复
- **原因行为**：多 epoch SFT 在 epoch 边界存 ckpt 后 resume，dataloader/sampler 状态恢复路径错过「进入下一 epoch」的迁移，静默跳过整个下一 epoch。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：run 以 status 0 正常退出，所请求数量的更新从未发生，欠训模型被当作完成的 run，操作员/调度器看到的是绿色；生产 CheckpointHandler + StatefulDataLoader 可确定性复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7401

### TRN-0062 `wrong_rng_object_checkpointed` DeepSpeed curriculum sampler 存错 RNG，采样重放

`故障` · `active` · `pretrain；sft` · `verified` · `var` · 发现 2026-09-04 · 旧号 CKPT.13

- **原因对象**：数据管线 / deepspeed / DeepSpeedDataSampler RNG
- **原因行为**：DeepSpeedDataSampler 用自有 np_rng 采样，state_dict()/load_state_dict() 却存取全局 np.random 状态；resume 时自有 RNG 被重新播种且从不恢复。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：resume 后 curriculum 难度调度与 cluster shuffle 从头重放，后半程重复前半程样本序，训练看似正常推进；恢复全局 RNG 还会牵动进程内其他使用 np.random 的组件。修复 PR #8460 未合入，#8787 独立重报同一失效。
- **改进措施**：检测 待定；修复 修复 PR #8460 closed unmerged；新修复 PR #8788 open（2026-10-09 后无更新），主干缺陷仍在
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8405；https://github.com/deepspeedai/DeepSpeed/pull/8460；https://github.com/deepspeedai/DeepSpeed/issues/8787
- **关联**：var:TRN-0083

### TRN-0067 `resume_rebuilt_sampler_loses_epoch_seed` ms-swift resume 丢失 epoch 种子致样本重复与遗漏

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-09-07 · 旧号 CKPT.18

- **原因对象**：数据管线 / ms-swift / _patch_skip_first_batches
- **原因行为**：_patch_skip_first_batches 重建的 BatchSamplerShard 其 curr_seed 重置为 base_seed 且从未 set_epoch()，恢复后按 epoch-0 排列跳前 N 批。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：epoch≥1 内 resume 才暴露：resume“成功”、loss 正常甚至更低，已训样本重复计权、该 epoch 尾部样本从未见过；实测恢复后 86 步 per-step loss 与原 pass 的 Pearson 为 −0.23，模拟 81% 样本重复、15% 语料未训练。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10050
- **关联**：var:TRN-0062

### TRN-0072 `onpolicy_resume_offset_counted_in_rollout_rows` ms-swift on-policy 续训 offset 错算跳过数据

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-09-13 · 旧号 CKPT.23

- **原因对象**：数据管线 / ms-swift / on-policy 续训 offset 与种子
- **原因行为**：ckpt 的 consumed_train_samples 计的是 rollout 行数，dataloader 却按 query 行索引并原样使用该 offset；sampler 只用 epoch 作种子、忽略 data_seed。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：Megatron 后端 GRPO/GKD 在 n 路 generation 下 resume 无报错，但跳过 n 倍过远，从数据集错误位置继续：部分 query 从未训练、部分重复训练，梯度与 loss 曲线正常；配置的 data_seed 对 on-policy 数据序无效。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10099；https://github.com/modelscope/ms-swift/pull/10113
- **关联**：var:TRN-0067

### TRN-0075 `async_resume_cursor_pinned_by_stale_dropped_group` trl AsyncGRPO resume 游标被 stale 丢弃组钉死

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-19 · 旧号 CKPT.26

- **原因对象**：数据管线 / trl / 异步 GRPO/蒸馏 resume 游标
- **原因行为**：_save_checkpoint 取不在 _trained_groups 中的最小 group id 作 resume 位置，但被 staleness 检查丢弃的 group 永不进入该集合，游标被钉死；蒸馏 trainer 同病。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：有 group 因超过 max_staleness 被丢弃时，ckpt 正常写出、无报错、指标正常；resume 后从被钉住的位置重启，近全量数据被重复训练（复现中 150 行有 147 行训练两次）。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7274；https://github.com/huggingface/trl/pull/7294；https://github.com/huggingface/trl/pull/7786；https://github.com/huggingface/trl/issues/8879
- **关联**：var:TRN-0065

### TRN-0079 `cyclic_sharded_resume_dp_resize_reorder` Megatron cyclic 分片 sampler 换 DP 续训致样本错乱

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-25 · 旧号 CKPT.30

- **原因对象**：数据管线 / megatron-lm / cyclic 分片 sampler 重建
- **原因行为**：默认 data sharding 下 ckpt 只存标量 consumed_train_samples；resume 用新的 DP 尺寸重建 sampler，而各 rank 的 bucket 大小、偏移与起点都依赖 DP 尺寸。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：换 DP 尺寸 resume 后无 error 无 warning，已消费样本被重放、未消费样本被跳过，此后每个 epoch 都从错误 offset 开始（DP4→2 时 58 条重复、58 条未抽到）；single 类型不受影响，端到端影响未实测。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7645；https://github.com/NVIDIA/Megatron-LM/pull/7648

### TRN-0080 `cyclic_unsharded_resume_epoch_boundary_dp_remainder` Megatron 非分片 sampler 换 DP 续训 epoch 边界错位

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-25 · 旧号 CKPT.31

- **原因对象**：数据管线 / megatron-lm / RandomSampler epoch 边界推导
- **原因行为**：--no-data-sharding 下 sampler 以 total_samples 减 total%(mbs×dp) 推导 epoch 边界，epoch 长度含 DP 尾数，而 ckpt 只存消费样本数。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：数据集大小不能被 mbs×dp 整除时换 DP resume，当前 epoch 尾部被重放或跳过，此后每个 epoch 从错误 offset 开始（DP1→8 时 19 条重复、19 条丢失）；整除组合不受影响，无 crash 无 warning，端到端影响未实测。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7646；https://github.com/NVIDIA/Megatron-LM/pull/7649
- **关联**：var:TRN-0079

### TRN-0083 `rank_shuffle_seed_desync` DP rank 间 shuffle 种子不一致，batch 混入无关语料

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 DATA.01

- **原因对象**：数据管线 / 通用 / 各 DP rank 的 shuffle 种子
- **原因行为**：各 DP rank 使用了不同的 shuffle 种子，或部分 rank 忘了设种子，使同一 global batch 的切片不是同一文档的不同分片，而是不同语料。
- **影响对象**：训练样本流；梯度（质量退化）
- **影响详情**：无 crash，loss 仍下降、token/s 正常，但评测方差异常大。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：Megatron/DeepSpeed 数据加载常见事故（本实验室 `verify_dataset.py` / MMIDIDX 校验动机之一）。

### TRN-0084 `packing_cross_document_attention` packing 未按文档边界切断 attention，后一条样本可见前一条

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 DATA.02

- **原因对象**：数据管线 / 通用 / packing 文档边界 mask 与位置 id
- **原因行为**：把多条样本 pack 进同一序列以提高利用率时，attention mask 与 position id 没有按文档边界切断。
- **影响对象**：跨请求/跨样本数据；训练轨迹（质量退化）
- **影响详情**：后一条样本的 token 能看见前一条的内容，模型学会“抄下一条的答案”；验证集单条样本分数虚高，真实对话掉点。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：SFT packing 的标准正确性陷阱；

### TRN-0085 `loss_mask_includes_prompt` completion-only 训练 loss mask 误含 prompt

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 DATA.03

- **原因对象**：数据管线 / 通用 / SFT loss mask 构造
- **原因行为**：completion-only 训练把 prompt token 的 CE 也计入 loss，或没有 mask chat template 的 special token。
- **影响对象**：训练样本流；训练轨迹（质量退化）
- **影响详情**：SFT loss 看起来健康且更低（prompt 更好预测），但模型被训练成复述用户的话，指令遵循变差。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：TRL / ms-swift / llama-factory 反复出现的 mask 配置错误。

### TRN-0087 `mmididx_wrong_magic_silent_garbage` 非 MMIDIDX 数据被当作 MMIDIDX 读取，产出垃圾 token

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-08-17 · 旧号 DATA.05

- **原因对象**：数据管线 / megatron-lm / MMIDIDX 数据集读取与格式校验
- **原因行为**：把 nanoGPT 的 .bin/.idx 或未完成的分片当成 Megatron MMIDIDX 读取，阅读器不总是立即崩溃，可能吐出合理范围内的垃圾 token id。
- **影响对象**：输入编码；训练轨迹（静默错误）
- **影响详情**：无格式错误；训练起步 loss 就在随机基线附近打转，或能降但降不动。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：`opensource_training_megatron` CLAUDE.md / `verify_dataset.py`。

### TRN-0088 `padding_free_boundary_merges_sequences` ms-swift padding_free 漏判长度 1 序列，样本标签错位

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-18 · 旧号 DATA.06

- **原因对象**：数据管线 / ms-swift / revert_padding_free 边界推断
- **原因行为**：padding_free 还原侧靠 position_ids 的下降沿推断序列边界；前一序列长度为 1 时不存在下降沿（0 | 0 1 2 中 0<0 为假），两条独立序列被静默合并。
- **影响对象**：训练样本流；跨请求/跨样本数据（静默错误）
- **影响详情**：实测单 batch 的 sentence embedding 从 516 条错减为 260 条而 labels 数量不变，样本与标签错位；轻度时不报错但 InfoNCE 学错配对，重度时报 InfoNCE zero negative 崩溃。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/9903

### TRN-0089 `seqlen_packer_off_by_one_drops_last_sample` DeepSpeed batch_by_seqlens 差一错误，末样本永不入批

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 DATA.07

- **原因对象**：数据管线 / deepspeed / batch_by_seqlens 切片上界
- **原因行为**：batch_by_seqlens 贪心扩展切片时 range(batch_init + m, len(metrics), m) 的独占上界使 batch_end 取不到 len(metrics)，尾样本被当作“没数据了”而 break。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：无报错、训练曲线正常；sequence_picking_order 为 dataloader/seqlen 时同一尾样本每个 epoch 都被丢弃，为 random 时每个 epoch 丢不同样本。复现：seqlens=[1,2,3,4,5] 只产出样本 [0,1,2,3]。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8347

### TRN-0090 `loss_mask_cache_aliasing_leaks_first_sample` GPTDataset loss_mask 缓存别名致 pad 掩码污染

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-31 · 旧号 DATA.08

- **原因对象**：数据管线 / megatron-lm / GPTDataset loss_mask 缓存
- **原因行为**：FILL 路径把 loss_mask 的引用存入 cached_loss_mask，随后对 pad 位置就地置零写穿缓存；缓存单槽且每个数据集只 FILL 一次，第一个被服务的样本若含 pad 位，其零掩码永久进入之后每个样本的 mask。
- **影响对象**：训练样本流；跨请求/跨样本数据（静默错误）
- **影响详情**：静默，loss 按 mask sum 归一化仍看似合理；哪个样本执行 FILL 取决于进程，从头启动与 resume 的 run 对同一样本使用不同 mask，ckpt 与输入 bitwise 一致时梯度仍从 resume 后第一步分叉。pad id 出现在数据中即可触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6981

### TRN-0099 `preprocessed_map_cache_cross_version_reuse` ms-swift 预处理 cache 缺代码版本，升级后复用旧 schema

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-10-09 · 旧号 DATA.17

- **原因对象**：数据管线 / ms-swift / 预处理数据集 map cache 命名
- **原因行为**：预处理 map cache 只以输入指纹命名，预处理代码版本不在 cache 身份中；datasets 对显式 cache_file_name 只查文件存在，语义跨版本变化时同一输入命中旧 cache。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：升级 ms-swift（如 v4.0.0→v4.4.0）后静默加载旧版本 cache，以旧 schema 训练（loss 列为 float64、缺 loss_scale），新版预处理修复对已缓存数据集失效；日志仅显示 Loading cached processed dataset，无警告。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/10301
- **关联**：var:TRN-0056

### TRN-0100 `gkd_off_policy_eos_supervision_dropped` ms-swift GKD 离线蒸馏样本不加 EOS，终止监督缺失

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-10-10 · 旧号 DATA.18

- **原因对象**：数据管线 / ms-swift / GKDSample 的 add_eos 默认值
- **原因行为**：GKD 离线蒸馏（--lmbda 0）的数据集样本沿用 rollout 默认 add_eos=False，response 不带字面 EOS 时不追加 EOS，蒸馏 KL loss 与辅助 SFT loss 均缺终止监督。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：离线蒸馏训出的学生学不到何时停止：终止概率漂移、生成不停止或过早停止，蒸馏 loss 曲线完全正常、无 crash。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10282；https://github.com/modelscope/ms-swift/pull/10285
- **关联**：var:TRN-0092

### TRN-0179 `packed_next_sample_as_completion` packing 时 label 不在文档边界断开，模型学到下一条样本

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-08-17 · 旧号 SFT.02

- **原因对象**：数据管线 / 通用 / packing 文档边界 label 构造
- **原因行为**：packing 时 label 在文档边界不断开，下一条样本的 token 被当作本条 completion 参与监督。
- **影响对象**：训练样本流；跨请求/跨样本数据（质量退化）
- **影响详情**：训练 CE 异常偏低；上线后模型出现「回答下一题」的行为。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：与 DATA.02 成对。
- **关联**：var:TRN-0084

### TRN-0180 `assistant_mask_drops_last_turn` 多轮 SFT 的 assistant mask 漏掉末轮或误学 tool 结果

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-08-17 · 旧号 SFT.03

- **原因对象**：数据管线 / 通用 / 多轮 assistant loss mask
- **原因行为**：多轮 mask 逻辑漏掉最后一轮 assistant，或把 tool 结果当作 assistant 内容监督，有效监督信号被砍掉或角色标错。
- **影响对象**：训练样本流；训练轨迹（质量退化）
- **影响详情**：多轮对话能力明显弱于单轮，训练 loss 上看不出异常。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：chat template + 多轮 SFT 的边界 bug 族。
- **关联**：var:TRN-0085

### TRN-0181 `preference_pair_swapped_or_identical` 偏好对 chosen/rejected 对调或两条相同

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 SFT.04

- **原因对象**：数据管线 / 通用 / 偏好数据 chosen/rejected 列
- **原因行为**：DPO/ORPO 偏好数据的 chosen 与 rejected 列被对调，或两条内容完全相同。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：梯度符号反转或为零但训练仍照常进行；reward margin 变负或钉在 0，模型风格往差的一侧偏移。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：偏好数据管道的经典静默错误。

### TRN-0183 `truncation_forges_identical_preference_pair` OpenRLHF RewardDataset 独立截断造出相同偏好对

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-08-21 · 旧号 SFT.06

- **原因对象**：数据管线 / openrlhf / RewardDataset 截断与 EOS 覆写
- **原因行为**：RewardDataset 对 chosen/rejected 各自独立截断到 max_length 并把末位 token 覆写为 EOS；差异在截断边界后或末位时两条输入完全相同，变换后无校验，坏 pair 被保留训练。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：RM/DPO 的 pair loss 恒为 ln(2)、偏好梯度精确为 0，常数损失样本稀释 batch 梯度、扭曲 accuracy 口径；默认 max_len=512 下长答案数据集必然渗入。无 crash、无 NaN，loss 只是降得慢。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1311
- **关联**：var:TRN-0181

### TRN-0186 `nondiverging_pair_prompt_split_off_by_one` trl extract_prompt 对不分歧偏好对切分差一位

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-08-30 · 旧号 SFT.09

- **原因对象**：数据管线 / trl / extract_prompt 分歧点切分
- **原因行为**：extract_prompt 找 chosen/rejected 首个分歧点，两者从不分歧（前缀包含或相同）时循环无 break，idx 停在 min(len)-1 而非 min(len)，最后一条公共消息被挤出 prompt。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：被挤出的消息逐字复制进 chosen 与 rejected 两侧，prompt 边界错位，DPO/KTO 在错位的对比目标上训练；无 crash、无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/6960
- **关联**：var:TRN-0181

### TRN-0187 `zero_diff_probe_slice_drops_system_prompt` verl 前缀探针长度差为 0 时切片丢失 system prompt

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 SFT.10

- **原因对象**：数据管线 / verl / system prompt 前缀探针切片
- **原因行为**：initialize_system_prompt 用两次 probe 渲染的长度差切前缀 token1[:-diff]；模板渲染不增长时 diff 为 0，token1[:-0] 得到空表，system prompt 被丢成 []。
- **影响对象**：训练样本流；输入编码（静默错误）
- **影响详情**：在只渲染首条消息类的合法模板下，MultiTurnSFTDataset 对每个非首轮 turn 剥离 0 个 leading token，每轮都被塞进重复的 system+首轮前缀；训练无报错、loss 正常。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7592；https://github.com/verl-project/verl/pull/7756

### TRN-0189 `trajectory_split_default_scale_reweights_turns` ms-swift 多轮轨迹拆分时默认 loss_scale 重复计权前段轮次

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-09-03 · 旧号 SFT.12

- **原因对象**：数据管线 / ms-swift / 多轮调度器轨迹拆分 loss_scale
- **原因行为**：多轮调度器把同一轨迹按轮拆成多条训练样本时，默认 loss_scale 让每轮 assistant 内容都全权计入 loss，前几轮在多条样本中被重复训练；默认值不随拆分模式切到 last_round，也无警告。
- **影响对象**：训练样本流；梯度（静默错误）
- **影响详情**：不叠加序列并行时无报错：前段/中间轮次 token 的有效梯度权重按拆分轮数放大，训练静默偏向对话前段行为；叠加 SP 时非整除维度直接 AssertionError。需显式 loss_scale=last_round 规避。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/9996

### TRN-0254 `train_loader_geometry_reused_for_val` verl SFT 验证集沿用训练 batch，val/loss 为 NaN

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-22 · 旧号 OBS.05

- **原因对象**：数据管线 / verl / SFT trainer 验证 loader 构造
- **原因行为**：两个 SFT trainer 用训练全局 batch 构造验证 loader，sampler 与 dataloader 均 drop_last=True；注释所称的 val batch 字段在 val 路径从未被读。
- **影响对象**：指标/日志（数值异常）
- **影响详情**：val 集小于每 rank 训练 batch 时 loader 产出 0 个 batch，空张量取均值得 val/loss=NaN，无警告且 exit 0；val 集略大于 batch 时静默丢尾部样本（300 样本丢 5）。Ray 路径 200 样本×batch 256 即复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7464

### TRN-0267 `kto_unpaired_single_label_blocks` trl KTO 成对数据集拆成单标签整块 batch

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-14

- **原因对象**：数据管线 / trl / KTO 成对数据集 unpair 分组
- **原因行为**：成对 KTO 数据集按文档路径进入 trainer 时被 unpair 成 desirable/undesirable 各自连续的大块，数据加载层未打散标签块，绝大多数 micro-batch 内只有一种标签。
- **影响对象**：训练样本流；训练信号（质量退化）
- **影响详情**：配对数据集按文档用法训练时 300 batch 仅 2 个混合双标签；多数步无 rewards/margins，块内 KTO 对比统计退化；训练静默完成无报错；手工 unpair+shuffle 后 295/300 混合、指标恢复。
- **改进措施**：检测 在数据加载层检查每个 micro-batch 的标签构成（含两种标签的 batch 占比），0% 混合即报警。；修复 修复 PR #7684（2026-10-13 closed unmerged，未落地）：unpair 后按 args.seed shuffle 打散标签块（IterableDataset 无 shuffle 保持原样）。当前 workaround：构造 trainer 前自行 unpair_preference_dataset + shuffle。https://github.com/huggingface/trl/pull/7684
- **来源**：https://github.com/huggingface/trl/issues/7682

### TRN-0268 `loss_mask_probe_ignores_enable_thinking_default` verl loss mask 探针不感知 thinking 默认值

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-14

- **原因对象**：数据管线 / verl / MultiTurnSFTDataset 探针
- **原因行为**：loss mask 探针不接收 enable_thinking_default，按模板内置默认测 generation_prompt 长度，与逐消息渲染的 thinking 模式不一致。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：显式设 enable_thinking_default 且模板两种模式前缀长度不同时，assistant turn 的模板前缀 token 被误计入 loss（或反向误 mask 丢梯度）；训练无报错、loss 正常。
- **改进措施**：检测 对每条样本分别以两种 thinking 设置渲染探针并比对 loss mask 边界 token 是否均被 mask；或核对 loss_mask==1 段首是否含模板控制 token。；修复 PR #8086 描述的第二处修复（extract_system_prompt_and_generation 接收 enable_thinking_default）未进入 merge diff：该 PR 最终只合入 YAML 默认值 none→null 一行（https://github.com/verl-project/verl/pull/8086/files），截至 2026-10-14 main 代码 verl/utils/dataset/multiturn_sft_dataset.py:180-182 仍不传该参数，缺陷仍在 HEAD。
- **来源**：https://github.com/verl-project/verl/pull/8086

### TRN-0269 `streamed_shards_repeat_window_mismatch` trl 流式数据集分片下静默跳过/重复训练 prompt

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-10-14

- **原因对象**：数据管线 / trl / GRPO/RLOO 流式数据加载分组
- **原因行为**：repeat_iterable_dataset按全局prompt数构造窗口内同一batch重复，_prepare_inputs只对首个batch生成；独享shard时进程窗口含多个不同batch。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：流式数据集且dispatch_batches=False，Accelerate分配独享shard（1.14起n_shards≥进程数、此前>进程数）时，仅窗口首个batch生成并训练，其余batch的prompt静默跳过，其余步重复训练；2进程16prompt实训8，无报错警告且训练正常完成。
- **改进措施**：检测 训练步数×每步 prompt 数与数据集总 prompt 数对账；或按 uid 统计被生成 prompt 集合。；修复 修复 PR #7697（open 未 merge）：各进程只按自己份额（generation_batch_size // num_generations // num_processes）分组，份额切不开时 ValueError；修复后 16/16 prompt 全训。https://github.com/huggingface/trl/pull/7697
- **来源**：https://github.com/huggingface/trl/issues/7690；https://github.com/huggingface/trl/pull/7697

### TRN-0290 `mswift_lazy_dataset_resume_fallback_divergence` ms-swift LazyLLMDataset resume 后超长替换样本选错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：数据管线 / ms-swift / LazyLLMDataset 替换游标
- **原因行为**：LazyLLMDataset 用自建 _idx/_idx_list 游标选超长删除后的替换样本，_idx 为实例内部状态；resume 重建实例后 _idx 归零，跳过已消费行不复放此前的编码失败，后续替换选择与连续训练分叉。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：固定 seed、sampler 位置正确、编码确定的前提下，resume 后再次触发超长删除时替换样本不同：64 行实验 row20 连续选 58、重建后选 52；真实 ckpt 实验步 5-8 最大 loss 差 0.0025。
- **改进措施**：检测 对比 resume 与连续训练的 consumed batch 序列；对触发替换的样本记录替换来源做审计。；修复 issue 给出方向：为每个发生替换的样本现场生成只依赖全局 seed 与样本序号的候选列表，使数据集无状态（未核实修复 PR 状态；issue open）
- **来源**：https://github.com/modelscope/ms-swift/issues/10374

### TRN-0293 `trl_diffusion_gemma_sliding_prefix_eviction` trl DiffusionGemma SFT 滑窗逐出被 mask 的前缀

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：数据管线 / trl / 示例 decoder mask 与滑窗缓存交互
- **原因行为**：示例 compute_loss 先为 encoder AR co-loss 编码完整序列，再用 decoder mask 限制上下文到 prefix；native 滑窗缓存在 mask 生效前可能已把该 prefix 逐出。
- **影响对象**：梯度；隐状态（静默错误）
- **影响详情**：滑窗逐出 prefix 时 diffusion loss 偏移（4.3688 vs 4.3668）、decoder 可见 cached prefix 从 128 token 变 0，最大参数梯度差 0.146（相对 L2 77%）；384-token 不逐出对照差 2.38e-7。SFT 静默训错。
- **改进措施**：检测 对照独立编码 prefix 的 loss/梯度（issue 附 CPU 复现脚本）；检查滑窗保留位置与 mask 窗口的覆盖关系。；修复 待定（issue open 5 评论；参考修法=decoder 侧单独编码 sampled prefix、保留完整 encoder pass，示例代码修正未核实合入）
- **来源**：https://github.com/huggingface/trl/issues/7734

### TRN-0331 `mindspeed_llm_packing_mbs_gt1_precision_collapse` packing 下 MBS>1 首 loss 偏高并乱码

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：数据管线 / mindspeed-llm / packing 样本边界与 MBS>1
- **原因行为**：开启 --append-eod packing 且 MBS>1 时训练后模型精度异常，MBS=1 不复现；报告未确认代码级根因。
- **影响对象**：训练样本流；训练轨迹（质量退化）
- **影响详情**：qwen3-8b 预训练 MBS=4/GBS=128/seq 8196/tp8pp1 时首 loss 约 6（正常约 2），一个 epoch 后回答乱码；同数据 MBS=1 首 loss 约 2、回答正常。2.1.0 分支在 MBS>4 复现同类现象。
- **改进措施**：检测 开 packing 后用同一份数据跑 MBS=1 与 MBS>1 的短程对照，比首 step loss 与样本级 attention reset 结果。；修复 待定（issue 已 closed，正文未给出修复 PR；报告仅给出 MBS=1 规避）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/983

### TRN-0333 `mindspeed_llm_resume_not_restore_data_order` 断点续训不恢复数据顺序致精度偏移

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-10-20

- **原因对象**：数据管线 / mindspeed-llm / 断点续训的数据加载进度
- **原因行为**：断点续训只恢复模型参数与优化器状态，不恢复数据加载顺序与消费进度；恢复后从数据集头部重新加载，已训过的部分被跳过或重复。
- **影响对象**：训练样本流；训练轨迹（质量退化）
- **影响详情**：中断恢复后数据分布偏移，最终模型精度下降约 0.2%；长训练任务中断概率高，多次恢复偏差累积、损失逐步变大，日志无异常。
- **改进措施**：检测 恢复后核对 consumed samples 与 dataloader 实际起点，与未中断基线比同 step loss 和数据顺序。；修复 待定（issue 以 fix 形式提出需求，正文未给出落地 PR 与合入版本，未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1734
- **关联**：var:TRN-0067

### TRN-0335 `mindspeed_llm_alpaca_ranking_rejected_index_asymmetry` alpaca 偏好数据 rejected 取 [1] 致偏好对错位

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：数据管线 / mindspeed-llm / alpaca ranking 分支
- **原因行为**：ranking=True 且 chosen 列为 list 时，convert_alpaca_to_intermediate 构造 response 时 chosen 取第 0 个元素，rejected 却取第 1 个元素，候选索引不对称。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：rejected 为单元素 list（偏好数据最常见形态）时必现 IndexError 中断数据处理；多元素时 chosen[0] 与 rejected[1] 配对错位，DPO/SimPO 训练的是错误偏好对，无报错。
- **改进措施**：检测 处理 ranking 数据后抽查若干样本的 chosen/rejected 内容是否成对；对 rejected 单元素 list 做一次试处理。；修复 issue 给出改法：把 rejected 的 [1] 改为 [0]，并像 sharegpt 分支那样在取索引前对 list 类型做防御性检查；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1718

### TRN-0358 `msllm_tft_rollback_dataloader_worker_loss` TFT 回滚重建 DataLoader 时丢 worker

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：数据管线 / mindspeed-llm / TFT 回滚 DataLoader 重建
- **原因行为**：TFT 高可用回滚时无条件重建 DataLoader 与迭代器，num_workers>0 下新旧 worker 生命周期切换，worker 异常退出后父进程只在 gc.collect 处报错。
- **影响对象**：可用性/进度；训练样本流（报错）
- **影响详情**：num_workers=2 时约十余次回滚出现一次 DataLoader worker exited unexpectedly(exit code 1)，父进程在 gc.collect 里抛 RuntimeError 退出；num_workers=0 未复现，worker stderr 丢失。
- **改进措施**：检测 回滚前后记录 worker pid 与 consumed_train_samples，对 single/cyclic sampler 状态做一致性断言；修复 issue 给出方案：仅在开高可用时对标准 map-style DataLoader 启用 persistent_workers，回滚时重置 single/cyclic 采样器并复用现有 worker（closed，未核实是否已合入）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1911

### TRN-0363 `msllm_packed_prefix_double_suffix_glob` DATA_PATH 带 _packed 后 glob 双后缀取空数据集

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：数据管线 / mindspeed-llm / packed 数据集 glob 拼接
- **原因行为**：预处理固定输出 {prefix}_packed_*_document*，训练侧又给 data_prefix 追加 _packed 再 glob，用户按输出名填 DATA_PATH 就变成 _packed_packed，匹配不到文件。
- **影响对象**：可用性/进度；训练样本流（报错）
- **影响详情**：glob 结果为空字典，decoder_packed_mtf_dataset.py:82 对 values()[0] 取长度抛 IndexError: list index out of range，报错完全不提路径或 _packed 后缀。
- **改进措施**：检测 启动时断言 packed_indexed_dataset 非空并打印实际 glob 模式；预处理后核对输出文件名与 DATA_PATH 是否一致；修复 issue 建议：文档写明 DATA_PATH 取 --output-prefix 原值、空数据集抛带 glob 模式的 ValueError、检测到 _packed 结尾自动去后缀并告警（open，未核实修复）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1792

### TRN-0399 `verl_agent_loop_prompt_cap_ignores_truncation_policy` verl agent loop 忽略 truncation 策略截头

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：数据管线 / verl / AgentLoop prompt cap
- **原因行为**：agent_loop 共享 prompt cap 对超长文本 prompt 无条件左截断，data.truncation 配置完全不生效；#4759 移除策略执行后未迁入 agent loop，无条件 cap 由 caf9fee 引入。
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：配置 error 的用户预期报错拒绝，实际静默左截断：system prompt/头部指令被丢弃、训练在残缺 prompt 上进行；CPU 可复现（4 种策略输出全相同 [6,7,8,9]），agent-loop 文本 prompt 路径（SingleTurn/ToolAgentLoop）。
- **改进措施**：检测 对 max_prompt_length 边界样本断言截断方向与配置一致；训练前 dump 首个 batch prompt 首部核对 system prompt。；修复 待定（issue open 2026-10-19，verl 0.10.0.dev 4b26c78；关联 #4600 针对旧 tokenization 路径，未覆盖 agent loop）
- **来源**：https://github.com/verl-project/verl/issues/8281

### TRN-0463 `trl_orpo_cpo_prompt_fills_maxlen_nan` ORPO/CPO 满长 prompt 除零写 NaN 入参数

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：数据管线 / trl / ORPO/CPO 平均 logprob
- **原因行为**：prompt 独自达到 max_length 时 completion 截成 0 token；平均 logprob 0/0 得 NaN（ORPO/CPO simpo/ipo），NaN 梯度写进参数；sigmoid 变体静默记 0。
- **影响对象**：梯度；模型权重；训练信号（数值异常）
- **影响详情**：数据集中存在 prompt≥max_length 的行时，ORPO/CPO(simpo/ipo) 单步把 NaN 写入全部参数；CPO sigmoid 变体静默按 logprob 0 打分空 completion。#6588 只交付截断+警告，未交付丢弃满 prompt 行。
- **改进措施**：检测 训练前统计 tokenized prompt≥max_length 行数；逐步参数 NaN 检查；修复 待定（#6548 计划的丢弃满 prompt 行未随 #6588 交付，issue open）
- **来源**：https://github.com/huggingface/trl/issues/7912

### TRN-0477 `mindformers_static_batch_resume_epoch_repeat` MindFormers 静态 batch 恢复后跨 epoch 重复数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：数据管线 / mindformers / Trainer 恢复偏移清除
- **原因行为**：PyNative Trainer 从 checkpoint 恢复时设置的初始跳过步数在静态 batch 路径 epoch 耗尽重建迭代器前不清除（只在 dynamic_batch 时 set_init_step(0)）
- **影响对象**：训练样本流（静默错误）
- **影响详情**：恢复训练后第 2 个 epoch 再次从 checkpoint 位置读起：10 条 batch2 偏移 3 复现实际 [6,7][8,9][6,7][8,9]（期望含 [0,1]）；8040 样本实测 epoch 边界重复恢复后首微批。
- **改进措施**：检测 恢复训练后检查第二个 epoch 首 batch 是否等于恢复后首 batch；样本 id 日志对比；修复 修复 PR https://atomgit.com/mindspore/mindformers/merge_requests/8886（open，2026-10-27）——首个 epoch 结束时清除一次性偏移；独立候选 7c1cf12a 回归 2 passed、集成后 11 passed
- **来源**：https://atomgit.com/mindspore/mindformers/issues/2618；https://atomgit.com/mindspore/mindformers/merge_requests/8886

### TRN-0495 `mindspeed_mtp_packed_first_segment_no_shift` MindSpeed MTP packed 边界语义错配致首段标签未左移

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：数据管线 / mindspeed / PackedSeqParams 边界构造
- **原因行为**：MindSpeed 的 actual_seq_len 是不含起始 0 的结束位置列表，未转换直接写入 PackedSeqParams.cu_seqlens_q；Megatron MTP packed Roll 按相邻边界处理区间，首段漏。
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：开启 MTP + reset-attention-mask + packing 时第一个子序列的 MTP 输入/标签/loss mask 不移位：每个位置预测目标仍是自身 token，段尾未清零，有效 token 数与 loss 归一化错；训练无报错继续跑。
- **改进措施**：检测 在 process_mtp_loss 打印首段移位结果对照（issue 附最小打印验证）；对比首段与后续段的标签移位一致性；修复 修复 PR https://gitcode.com/Ascend/MindSpeed/merge_requests/4115（open，2026-10-28）——创建 PackedSeqParams 时标记 MindSpeed 结束位置格式并在 CP=1 packed Roll 内局部补起始 0，附参数化回归 UT（修复前失败、修复后通过）；FB overlap 变体修复 !4123（open）——分段移位并清零段尾；issue #369 同时披露 012/016 版本边界语义不匹配与 FB overlap 适配缺失
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/369；https://gitcode.com/Ascend/MindSpeed/merge_requests/4115

### TRN-0548 `msswift_disabled_augment_still_consumes_rng` ms-swift 关闭增强仍消耗共享 RNG

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：数据管线 / ms-swift / load_dataset 种子消耗时序
- **原因行为**：load_dataset 在 init_decision_augment 前先求值 get_seed：增强关闭（config=None 立即返回）时也推进共享 NumPy RandomState，下游切分/shuffle 被改变
- **影响对象**：训练样本流（静默错误）
- **影响详情**：关闭数据增强时 train/valid 切分顺序与后续 shuffle 行为被静默改变（相对不调用 load_dataset 种子路径的期望），可复现性破坏；修复把种子抽取移入 enabled 分支
- **改进措施**：检测 对同一数据集配置两次加载断言切分行序一致；固定全部 RNG 种子做回归；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10468（open，仅 decision_augment_config 非 None 时初始化并抽种子，未合入）
- **来源**：https://github.com/modelscope/ms-swift/pull/10468

### TRN-0710 `megatron_padded_vocab_below_tokenizer_silent_zero` padded-vocab 低于 tokenizer 静默零嵌入

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：数据管线 / megatron-lm / vocab 填充校验
- **原因行为**：显式 padded_vocab_size 不与 tokenizer.vocab_size 比对；TP>1 时各 rank 切片外 id 被 mask 为零嵌入，CE 又把这些位置 mask 出 label
- **影响对象**：输入编码；训练样本流（静默错误）
- **影响详情**：TP>1 时超出 padded vocab 的 token 静默变零嵌入且不进 loss，训练无错误继续；TP=1 首 forward 设备 assert
- **改进措施**：检测 启动后断言 padded_vocab_size >= tokenizer.vocab_size；抽查高频 token 嵌入非零率；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9209 （closed 2026-11-09，"Reject a padded vocabulary smaller than the tokenizer's"；合入未核实）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9149
- **关联**：var:TRN-0086

### TRN-0743 `swift_streaming_resume_replays_consumed` ms-swift streaming resume 从头重放已训样本

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：数据管线 / ms-swift / _prepare_dataloader
- **原因行为**：streaming 分支在 build_streaming_dataloader 后直接 return，不带任何 resume 信息；skip_batches 快进基础设施已存在但不可达，构造 dispatcher 时未传入。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：断点续训把流从位置 0 重启，静默重训上次 ckpt 以来全部样本：生产实测 1200 步间隔 ~74 分钟数据/rank 被重放，唯一症状是 resume 后 loss 回退。
- **改进措施**：检测 resume 后首个 batch 与 ckpt 时消费位置对账；监控 resume 后 loss 是否出现回退跳变；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10520（open）：streaming 路径接 skip_batches 快进
- **来源**：https://github.com/modelscope/ms-swift/issues/10519；https://github.com/modelscope/ms-swift/pull/10520

### TRN-0768 `msswift_qwen_reasoning_content_dropped` Qwen SFT 丢 reasoning_content 且错切标签

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：数据管线 / ms-swift / RowPreprocessor/Qwen 模板
- **原因行为**：RowPreprocessor 只保留 role/content/loss/loss_scale，独立 reasoning_content 被删；并入 content 后模板把思考中字面标签当边界。
- **影响对象**：训练样本流；输入编码（静默错误）
- **影响详情**：reasoning_content='BEFORE quote 字面起始标签 then AFTER' 预处理后整字段消失；同一文本放进 content 后规范化只剩 '" then AFTER'，前文被删除；发生在 tokenization 之前。
- **改进措施**：检测 预处理后回读 messages，断言 reasoning_content 保留；用含字面标签的思考文本做模板渲染回归。；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10570 、https://github.com/modelscope/ms-swift/pull/10571（均 open 2026-11-14，未合入）
- **来源**：https://github.com/modelscope/ms-swift/issues/10569；https://github.com/modelscope/ms-swift/pull/10570；https://github.com/modelscope/ms-swift/pull/10571

### TRN-0808 `msswift_dynamic_sample_resample_same_batch` dynamic_sample 重采样反复取同一批 prompt

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：数据管线 / ms-swift / GRPO 重采样 dataloader
- **原因行为**：重采样流复用第二份 train dataloader，其 RepeatSampler 把每个 generation batch 连续重复 N 次；每次 resample 只取一次。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：开 gradient accumulation（steps_per_generation>1）时，std=0 的 prompt 被反复抽到、重试预算耗尽后回退原批；std>0 的 prompt 也连续占满多个 step，colocate TP>1 下同 seed 返回相同 completion。
- **改进措施**：检测 记录每次 dynamic_sample 重采样拿到的 prompt id/数据索引，检查同一 batch 是否在连续 step 内重复；修复 待定（issue #10629 open，2026-11-25；建议重采样流使用 repeat_count=1 的独立 sampler）
- **来源**：https://github.com/modelscope/ms-swift/issues/10629

### TRN-0840 `verl_tool_agent_loop_empty_response_prompt_dup` verl 空响应时整段 prompt 被复制进 response_ids

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：数据管线 / verl / ToolAgentLoop 响应组装
- **原因行为**：response_ids = prompt_ids[-len(mask):]；mask 为空时 -0 等于 0，切片得到整段 prompt，而 mask/logprobs 仍为空。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：空生成（prompt 已到长度预算或输出为空）时 response_ids 长度等于完整 prompt，len(mask)=0、len(logprobs)=0；下游拼样本时 prompt 被当响应重复，长度/mask 错位或样本丢失。
- **改进措施**：检测 对 ToolAgentLoop 输出断言 len(response_ids)==len(response_mask)==len(response_logprobs)；构造 response_mask=[] 的空生成用例做单测。；修复 待定（issue open，2026-11-30；建议 mask 为空时 response_ids=[]，并补空生成回归）
- **来源**：https://github.com/verl-project/verl/issues/8921

### TRN-0846 `msswift_grpo_response_prefix_bypass_loss_scale` ms-swift 模板前缀注入使自定义 loss_scale 失效

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-01

- **原因对象**：数据管线 / ms-swift / GRPO loss_scale 钩子
- **原因行为**：模板注入 response prefix 后生成整段 response 的显式 loss_scale 字段；LossScale._inner_call 见到该字段就直接使用，跳过用户 get_loss_scale() 回调。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：qwen3_5 + enable_thinking 默认前缀下四 rank 均未调用自定义 get_loss_scale，采样 token 全按权重 1 计 loss；显式 --response_prefix= 时才回调并可按 0 加权。
- **改进措施**：检测 自定义 loss_scale 插件打印每次回调的 rank/类型/长度；对比省略 --response_prefix 与 --response_prefix= 两步的首步回调次数与返回权重。；修复 待定（issue open，2026-11-30，无维护者回复与修复 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10652

### TRN-0861 `openrlhf_dpo_preprocess_collapses_pair_to_identical` OpenRLHF DPO 预处理按字符切分抹掉偏好差异

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-04

- **原因对象**：数据管线 / openrlhf / RewardDataset.preprocess
- **原因行为**：RewardDataset.preprocess_data 按 generation prompt 的字符长度切分完整对话再拼 token；Qwen3.5 模板注入空 thinking 块使 prompt 提前分叉，响应差异被覆盖。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：在 Qwen3.5 模板启用 apply_chat_template 的非截断场景，chosen/rejected 仅推理内容不同，预处理后 chosen_ids 与 rejected_ids 相同，响应差异被字符长度切分覆盖，偏好对静默退化成相同输入；训练不报错、loss 照常下降。
- **改进措施**：检测 比较 RewardDataset 产出的 chosen_ids 与 rejected_ids 是否完全相同；渲染完整对话保留 6*7/6+7 作对照；修复 待定（issue 评论指出 sft_dataset.py 的 [len(prompt):] 切片有同样假设；未见 PR）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1464；https://github.com/OpenRLHF/OpenRLHF/issues/1472
- **关联**：var:TRN-0181

### TRN-0889 `swift_nonassistant_toolcalls_silently_dropped` ms-swift 预处理静默丢弃非 assistant tool_calls

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：数据管线 / ms-swift / MessagesPreprocessor
- **原因行为**：MessagesPreprocessor 只归一 assistant 消息的 tool_calls，后续字段清理把非 assistant 消息上的 tool_calls 删除；strict=True 时也不报错
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：CPU 复现（ece3bcc6）：user 消息携带 tool_calls 的 agent 数据被接受并静默抹掉工具轮，对话语义与监督目标改变；严格模式同样不报错。
- **改进措施**：检测 待定；修复 待定（issue 期望 strict 模式抛 ValueError、非 strict 走 invalid-row 处理；未核实修复）
- **来源**：https://github.com/modelscope/ms-swift/issues/10718

### TRN-0901 `trl_online_trainers_pad_tokens_prompt_mask` 在线 trainer 把 prompt padding 当真实 token

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：数据管线 / trl / GRPO/RLOO prompt 批处理
- **原因行为**：Gemma4Processor 默认左 padding；online trainer 直接取 input_ids 作为每条 prompt，忽略 attention_mask，pad 被计入 prompt_mask。
- **影响对象**：输入编码；训练样本流；训练轨迹（静默错误）
- **影响详情**：两个 77/73 token prompt 同批时，73-token prompt 前 4 个 pad(0) 被标记为真实 prompt；标准 prompt 同样受影响；GRPO/RLOO/Distillation/GOLD/SDFT/SDPO 共用该代码，无报错。
- **改进措施**：检测 构造长短不一的 prompt 批，检查 _generate_and_score_completions 输出的 prompt_ids/prompt_mask：短 prompt 是否含前导 pad id 且 mask=1。；修复 规避：按 attention_mask 去掉 padding 后再组 batch；issue 建议恢复对 processors 默认 padding 的 unpadding；未见修复 PR。
- **来源**：https://github.com/huggingface/trl/issues/8871

### TRN-0913 `mindspeed_llm_gptdataset_mask_reuse_padding_pollution` GPTDataset 复用掩码被 padding 污染，样本依赖访问顺序

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：数据管线 / mindspeed-llm / GPTDataset loss_mask 缓冲复用
- **原因行为**：GPTDataset 复用同一块 loss_mask 缓冲，逐样本 padding 直接写入；前序样本的 padding 残留到后续样本，使同一样本的结果依赖它在 batch 中的访问顺序。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：DeepSeek-V4 进程恢复重放步 32/32 份 batch 的 loss_mask 与基线不同；隔离掩码后 forward/local loss 差异从 32/32 降到 2/32，剩余差异来自 expert_bias。
- **改进措施**：检测 固定样本集合按不同访问顺序重放，逐样本比较 loss_mask；检查 padding 是否写入复用的掩码缓冲而非每样本新分配。；修复 待定（issue open，2026-12-11；已定位到逐样本 padding 写入复用掩码，未见修复 PR）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/2018

### TRN-0933 `megatron_build_sample_idx_float_rounding_off_by_one` Megatron 样本索引 float 舍入差一

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：数据管线 / megatron-lm / build_sample_idx
- **原因行为**：build_sample_idx 在 drop_last_partial_sequence=False 时用 float 单精度计算 num_samples；超过 2^24 token 后尾数不足，样本数向上或向下差一。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：保留尾部partial且split超2^24token时，样本数差一，丢末尾样本或多出仅1真token样本；defer_npy_index_mmap=True且len(dataset)比索引大1时，取最后一个索引会从shuffle_index抛IndexError。
- **改进措施**：检测 构造 >2^24 token 的 split，比较 build_sample_idx 返回行数与 ceil((tokens-1)/seq_length)；在 defer_npy_index_mmap=True 下核对 len(dataset) 与 sample_index/shuffle_index 长度。；修复 待定（issue 给出整数 ceil 修复与测试，比较分支 chaitanya0305:fix/sample-idx-integer-ceil；未见上游 PR/发布）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10275

### TRN-0951 `trl_paligemma_vlm_collator_token_type_ids` PaliGemma SFT 未来 token 泄漏

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：数据管线 / trl / SFT VLM collator
- **原因行为**：PaliGemma 以 token_type_ids=0 双向注意力、=1 才因果；SFT VLM collator 调 processor 不传 suffix，整行全 0，训练 token 可见后续 token。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：多模态微调 PaliGemma（图像 token 全为 0）发生注意力泄漏：每个被训练 token 可双向看到未来 token，训练 loss/损失异常偏低；tiny PaliGemma 随机词回复可复现（因果模型不可能预测）。prompt-completion 行在 processor 阶段报错。
- **改进措施**：检测 对 PaliGemma 对话行跑 DataCollatorForVisionLanguageModeling，检查 token_type_ids 是否全 0；与 processor suffix 标记为 1 的参考对比或对随机词回复观察 loss。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/8998

### TRN-0995 `trl_assistant_only_loss_prompt_tokens` assistant_only_loss 训练生成提示符 token

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：数据管线 / trl / assistant_only_loss mask
- **原因行为**：assistant_only_loss=True 直接用 Hub 模板 {% generation %} 标签；SmolLM3/LFM 模板起点早于生成提示符结束，把 assistant 前缀 token 当 label。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：SmolLM3 训练序列开头含 <|im_start|>assistant（thinking 开/关都中）；LFM2.5/LFM3 训练含 <think> 及 think 块；这些 token 推理时随 prompt 预填、模型不生成。
- **改进措施**：检测 对目标 tokenizer 调 apply_chat_template(return_assistant_tokens_mask=True)，对比 add_generation_prompt 输出前缀是否被标成 assistant mask；检查 SFT loss 是否包含生成提示符 token。；修复 待定（#9006/#9007/#9011 open，2026-12-15；同 #8223 家族，未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9006；https://github.com/huggingface/trl/issues/9007；https://github.com/huggingface/trl/issues/9011

### TRN-1036 `msswift_v5_parallel_tool_response_misalign` ms-swift v5 并行工具结果错配调用

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：数据管线 / ms-swift / v5 工具消息转换
- **原因行为**：v5 OpenAIConverter 顺序发射并行 tool_calls/tool 与 tool_use/tool_result，normalize_messages 只回填 name 不对齐 batch；canonical 丢弃 id。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：OpenAI/Anthropic 并行工具结果乱序返回时，v5 按到达顺序生成 tool_response，与 tool_calls 错位（带图 tool_result 还错配 image 占位）；v4 #10174/#10293 已对齐，v5 遗漏；CPU 复现。
- **改进措施**：检测 构造 tool_calls=[call_nyc,call_tyo] 而 tool 消息按 [call_tyo,call_nyc] 到达，检查 OpenAIConverter().convert 与 normalize_messages 输出的 tool_response 内容顺序；Anthropic 同理检查 tool_use_id。；修复 待定（#10842 open，2026-12-17；v4 已有 #10174/#10293 可参考对齐实现，v5 未见 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10842；https://github.com/modelscope/ms-swift/issues/10917

### TRN-1165 `megatron_gptdataset_index_cache_key_missing_options` Megatron GPTDataset 缓存键漏两开关

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：数据管线 / megatron-lm / GPTDataset 索引缓存
- **原因行为**：GPTDataset 索引缓存键未包含 add_extra_token_to_sequence 与 drop_last_partial_validation_sequence；两开关改变索引，换值后仍从同一缓存目录加载旧索引
- **影响对象**：训练样本流（静默错误）
- **影响详情**：24 文档 CPU 复现：drop_last 改 False 仍得 6 个验证样本（空缓存 7）；add_extra_token True 时 72 样本中 15 个不同；3000 文档 seq512 时 4/2000 训练样本不同
- **改进措施**：检测 同数据先跑一种开关组合生成缓存，再只改一个开关重跑，比较样本数/首样本 token；默认 path_to_cache 共享 <data>/cache/GPTDataset_indices；修复 待定（#10977 open，2026-12-23；建议把两开关纳入 cache key 或隔离目录）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10977

## 优化器

### TRN-0013 `loss_scaler_swallows_overflow` 动态 loss scaler 把 SDC 引起的 inf 当普通溢出跳过

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 NUM.04

- **原因对象**：优化器 / 通用 / 动态 loss scaler 溢出跳过
- **原因行为**：动态 loss scaling 把出现 inf 的 step 丢弃并缩小 scale；偶发 SDC/内核尖峰表现为 inf 时被合法跳过，与普通溢出无法区分，且只拦 NaN/Inf，拦不住有限值坏梯度。
- **影响对象**：指标/日志；模型权重（静默错误）
- **影响详情**：日志里只有 overflow/skipped，看起来像一次普通 skip，没有坏节点信号；该更新的权重没有更新，坏的有限值仍被吃进 Adam。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.04213

### TRN-0019 `bf16_static_scaler_silent_skip_all_steps` DeepSpeed bf16 下非有限梯度每步静默跳步，权重从不更新

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-09-05 · 旧号 NUM.10

- **原因对象**：优化器 / deepspeed / ZeRO step 溢出跳步与静态 scaler
- **原因行为**：ZeRO-1/2 step() 检出非有限梯度时 zero_grad 并提前返回，无日志；bf16 拿到不打日志的静态 LossScaler，skipped_steps 仅在设了 steps_per_print 时上报，默认永不触发。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：bf16 + check_grad_overflow=True 的 RL run 每个 step 被静默跳过：step 正常返回、lr scheduler 照走、loss/reward 曲线合理，唯一症状是下游同步的权重逐字节相同；设为 False 时 Inf 梯度把 NaN 写进参数。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8415；https://github.com/deepspeedai/DeepSpeed/issues/8461
- **关联**：var:TRN-0013

### TRN-0025 `invalid_group_norm_sentinel_squared_to_healthy` DeepSpeed 无效组范数哨兵 −1 被平方成 1.0，溢出被当健康放行

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-28 · 旧号 NUM.16

- **原因对象**：优化器 / deepspeed / 组范数 −1 哨兵与平方组合
- **原因行为**：DeepSpeed 把 inf/NaN 组范数编码为 −1 哨兵，但 combine_grad_norm_groups 等组合路径把哨兵与 vector_norm 一起平方，(−1)²=1.0，溢出组与范数 1.0 的健康组不可区分。
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：无 crash；含 inf/NaN 梯度的组本应跳步并降 scale，却拿到有限范数：clip 放行 unclipped step、overflow 检查不触发、loss scaler 照常推进，坏梯度进入权重。涉及 ZeRO-3、SuperOffload、ZenFlow、FP16/BF16。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8638
- **关联**：var:TRN-0013

### TRN-0026 `onecycle_rebuilds_betas_hardcodes_beta2` DeepSpeed OneCycle 把 beta2 硬编码为 0.99

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-10 · 旧号 NUM.17

- **原因对象**：优化器 / deepspeed / OneCycle 动量初始化（betas）
- **原因行为**：OneCycle 在 cycle_momentum=True（默认）时于构造和每次 step() 把各 param group 的 betas 整对重建为 (mom, 0.99)，配置的及 per-group 的 beta2 被无条件替换。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：无 crash、无 warning、无日志：默认配置用 1Cycle 的 run 从构造起即以不同的二阶矩系数训练，momentum 窗口与方差衰减速率偏移，训练曲线无异常；repro 中 betas (0.9,0.999) 初始化后变 (0.8,0.99)。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8750；https://github.com/deepspeedai/DeepSpeed/pull/8751
- **关联**：var:TRN-0112

### TRN-0028 `invalid_grad_norm_check_ungated_overrides_opt_out` DeepSpeed 无效范数跳步判定绕过 check_grad_overflow

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-10-12 · 旧号 NUM.19

- **原因对象**：优化器 / deepspeed / ZeRO-1/2 step 无效范数溢出判定
- **原因行为**：PR #8638 在 ZeRO-1/2 step() 引入的无效范数→overflow=True 判定落在 check_grad_overflow 门控之外；开 gradient_clipping 时范数被强制计算，关闭开关后仍会跳步。
- **影响对象**：训练轨迹；模型权重（静默错误）
- **影响详情**：无 crash、无警告：bf16 用户显式设 check_grad_overflow: False 且开 clipping 时，仍回到静默跳步，两种配置训练动力学不可区分（skipped_steps 相同）；单 rank CI 跳过 world_size=2 用例而恒绿，≥2 rank 可复现。
- **改进措施**：检测 待定；修复 修复 PR #8818（open 未 merge）：invalid-norm overflow 判定改为受 bf16.check_grad_overflow 门控；双 H200 ZeRO-1/2 八配置修复前 4 组失败、修复后全过。https://github.com/deepspeedai/DeepSpeed/pull/8818
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8805；https://github.com/deepspeedai/DeepSpeed/pull/8818

### TRN-0060 `resume_resets_first_microbatch_flag` resume 重置 TE 首微批 flag，MTP 丢一个 depth 梯度

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 CKPT.11

- **原因对象**：优化器 / megatron-lm / TEGroupedLinear 首微批 flag
- **原因行为**：is_first_microbatch 是进程局部 flag、不入 ckpt，resume 后重置为 True；MTP 跨 depth 复用同层时首次调用由 accumulate 变 overwrite，丢一个 depth 的梯度。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：resume 后一步 grad-norm 分叉而 loss 暂时跟得上，resume 训练与不中断训练从此分叉；两个 fresh 进程错得一致，A/A 复查抓不住，需三进程对照。触发：MTP 层跨 depth 复用 + 梯度累积融合，关 grad-accum fusion 分叉即消失。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6965；https://github.com/NVIDIA/Megatron-LM/pull/7186

### TRN-0071 `cached_optimizer_state_stale_scalar_lr` TorchFT 缓存的优化器状态 LR 陈旧，加入副本以错误 LR 恢复

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 CKPT.22

- **原因对象**：优化器 / torchtitan / TorchFT 优化器状态缓存、LR 恢复
- **原因行为**：optimizer state dict 被缓存，标量 LR 是值拷贝，scheduler 更新后缓存 LR 陈旧；恢复 scheduler state 时不回写 optimizer param groups 的 LR。
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：TorchFT 拓扑变化或 replica 加入后，scheduler get_lr() 报告正确而各副本实际以不同 LR 更新，梯度 all-reduce 一致但权重静默分叉；无 crash、无 NaN，只有与不中断 run 的零偏差对齐能发现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/4598

### TRN-0102 `grad_clip_absorbs_sdc_spike` 全局 grad clip 吸收 SDC 梯度尖峰，范数正常但方向已污染

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 OPT.02

- **原因对象**：优化器 / 硬件 / 计算硅 SDC 致单步梯度尖峰
- **原因行为**：SDC 造成单步梯度扰动；全局 grad clip 把这次异常大梯度压回阈值，范数日志看似正常，但更新方向已被尖峰污染。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：无 NaN、无 scaler skip，grad norm 日志正常；权重被沿错误方向推了一小步。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：Ma et al. 2502.12340（SDC 可表现为单步梯度扰动）；

### TRN-0103 `lr_zero_phase_hides_bad_gradients` warmup LR=0 阶段掩盖错梯度，前 N step 一致被误读为实现正确

`结论` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 OPT.03

- **原因对象**：优化器 / 通用 / N/A
- **原因行为**：warmup 阶段 LR 被钉在 0，错误梯度不进入权重更新，梯度实现缺陷在此期间被掩盖。
- **影响对象**：梯度；测试判定（静默错误）
- **影响详情**：LR=0 阶段训练曲线与健康 run 重合，排障时「前 N step 完全一致」被误读为实现没问题；LR 一离开 0 故障才显形（DeepSpeed #8224 以此作对照）。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8224

### TRN-0104 `global_clip_rescales_corrupted_grad_norm` 全局 clip_grad_norm 把损坏梯度重缩放回阈值，抹掉幅值证据

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-08-20 · 旧号 OPT.04

- **原因对象**：优化器 / megatron-lm / 全局 clip_grad_norm
- **原因行为**：clip_grad_norm 只看整体 L2 范数，把被抬高范数的损坏梯度（如 PAR.05 的 2^N 倍 expert 梯度）按 clip_coef 重缩放回阈值，不校验方向与逐参数幅值，不触发 skipped iteration。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：clip 开启时 grad_norm 图正常、skipped iterations=0（实测 ×2^16 expert 梯度被重缩放）；N≤~64 时幅值假的更新持续写入权重，N=128 时范数溢出为 inf、clip_coef≈0，run 零梯度空转。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/6660
- **关联**：var:TRN-0102

### TRN-0105 `module_replacement_orphans_optimizer_params` DeepSpeed AutoEP 替换 MoE 模块后专家参数脱离优化器被冻结

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 OPT.05

- **原因对象**：优化器 / deepspeed / AutoEP 替换后 param group 绑定
- **原因行为**：_configure_expert_parallel 先于优化器配置替换 MoE 模块且不重映射 param group；调用方自建优化器仍持旧 expert/router 张量，新 GroupedExperts 权重不在任何组。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：HF Trainer/Accelerate 在 ds_config 无 optimizer 块时的默认路径 + zero3_init_flag:true 下完全静默：attention/norm 正常训练、loss 正常下降，全部专家与 router 不更新，ckpt 中专家权重等于预训练原值。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8354；https://github.com/deepspeedai/DeepSpeed/pull/8377

### TRN-0106 `unscaled_grad_divided_by_loss_scale` DeepSpeed fp16 ZeRO-0 梯度未放大却被除 scale

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-09-04 · 旧号 OPT.06

- **原因对象**：优化器 / deepspeed / ZeRO-0 fp16 loss scale 路径
- **原因行为**：fp16 + ZeRO stage 0 下 engine.backward() 直接调用 loss.backward()，未先乘 loss scale；FP16_Optimizer.step() 却无条件把梯度除以 cur_scale。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：仅 fp16 非 ZeRO 组合触发：有效参数更新比预期小约 cur_scale（典型 32768）倍，无 NaN、无 crash，loss 微降后停滞在高位（CIFAR-10 MoE 基准 acc 22–28%，修复后 49%），易被误判为超参问题。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8393
- **关联**：var:TRN-0013

### TRN-0107 `zerograd_set_to_none_unbinds_graph_bound_grads` CUDA graph 下 zero_grad 解绑 MFSDP 梯度，权重冻结

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 OPT.07

- **原因对象**：优化器 / megatron-lm / zero_grad 的 set_to_none
- **原因行为**：MFSDP v2 只在 Python 侧把 .grad 绑到 main_grad，CUDA graph replay 不重放该绑定；zero_grad() 默认 set_to_none=True 解绑后 .grad 恒为 None。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：MFSDP v2 + CUDA graph 时优化器跳过每个参数，权重冻结且 grad norm 恒为 0.0；无 crash、无 NaN、无报错，grad norm 0.0 易被当作正常的小梯度。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7075

### TRN-0108 `fused_gated_fc1_single_matrix_orthogonalization` Muon 把融合 gate/up fc1 当单一矩阵正交化

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 OPT.08

- **原因对象**：优化器 / megatron-lm / Muon NS 对融合 linear_fc1 处理
- **原因行为**：Muon/NorMuon 做 Newton-Schulz 正交化时把 gated MLP 融合的 linear_fc1（[gate; up] 物理拼接）当单一矩阵处理，两个独立投影被联合正交化，耦合本应独立的更新。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：SwiGLU/GEGLU 模型用 Muon 训练时无 crash、无 NaN，照常收敛但每步更新几何被污染；同类的 DeepSpeed AutoTP 对 shard 做 NS 使 update 随 TP 度变化（Llama tp=2 相对差 3.9e-01）。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6688；https://github.com/NVIDIA/Megatron-LM/pull/7085；https://github.com/deepspeedai/DeepSpeed/issues/8437；https://github.com/pytorch/torchtitan/issues/4692

### TRN-0109 `clip_dispatch_ignores_fsdp_owner_grad_location` Megatron MFSDP v2 下 clip 读错梯度张量而失效

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-06 · 旧号 OPT.09

- **原因对象**：优化器 / megatron-lm / clip_grad_norm 梯度位置判据
- **原因行为**：clip_grad_norm 按优化器是否 precision-aware 判梯度在 decoupled_grad，而 MFSDP v2 恒 reduce 进 .grad；判据不看参数归属哪版 FSDP，clip 读错张量。
- **影响对象**：梯度（静默错误）
- **影响详情**：use_precision_aware_optimizer=True + MFSDP v2 时 clip_grad 完全失效：梯度保持未裁剪范数（实测 213.6 vs clip=1.0），loss 曲线与 clip_grad=0.0 bit 级相同；训练继续，异常梯度不再被截住。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7074
- **关联**：var:TRN-0104

### TRN-0110 `muon_update_applied_per_microbatch` ZeRO-3 下 Muon 每个 micro-batch 都执行更新

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-07 · 旧号 OPT.10

- **原因对象**：优化器 / deepspeed / ZeRO-3 IPG 路径 Muon 更新
- **原因行为**：ZeRO-3 把 Muon 的 Newton-Schulz 与 momentum 更新挂在每个 micro-batch 都执行的 IPG bucket reduce 路径上，缺少梯度累积边界守卫，NS 作用于部分梯度。
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：梯度累积 gas=n 时 momentum 每步推进 n 次（β=0.95、gas=4 有效保留率 0.81），NS 计算量 ×n；stage3 gas=1 vs 4 权重相对差 1.0e-01（stage2 仅 3.3e-04）；无 crash、无 NaN、loss 正常。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8443

### TRN-0111 `muon_zero_stage0_skips_newton_schulz` DeepSpeed ZeRO-0 Muon 不做 NS，实际退化为 SGD

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-08 · 旧号 OPT.11

- **原因对象**：优化器 / deepspeed / Muon 非 flat 参数路径
- **原因行为**：DeepSpeed Muon 只在 flat/ZeRO 分片参数路径上执行 Newton-Schulz；ZeRO stage 0 下参数以 2-D 原样交给优化器、不进该路径，NS 从不执行，且无报错或回退日志。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：默认 ZeRO-0 配置 Muon() 时，自 step 1 起实际训练的是带动量的 SGD 加缩放；loss 照降、无 crash，以为是 Muon vs Adam 的对照实为 SGD vs Adam。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8441

### TRN-0112 `scheduler_override_rewrites_group_lr_bounds` Megatron 覆盖 scheduler 时把全局 LR 界写进每个参数组

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-10 · 旧号 OPT.12

- **原因对象**：优化器 / megatron-lm / ckpt 加载后参数组 LR 界赋值
- **原因行为**：--override-opt-param-scheduler 加载 ckpt 后的赋值段把全局 args.max_lr/min_lr 直接写进每个参数组的 LR 界，覆盖显式配置的 per-group max_lr/min_lr。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：带参数组 LR 分界的训练（MoE 冻结层、LoRA 高 LR 组等）resume 即静默换界，如 max_lr=5.0 的组按 1.0 训，warmup/decay 边界错位、分组语义被抹平；无 crash、无警告、无日志。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7173

### TRN-0113 `clip_averages_norms_across_disjoint_expert_owners` DeepSpeed FP32 梯度裁剪在 EP 下平均互不相交的专家范数

`故障` · `active` · `pretrain` · `verified` · `var` · 发现 2026-09-12 · 旧号 OPT.13

- **原因对象**：优化器 / deepspeed / clip_fp32_gradients 范数归约
- **原因行为**：FP32 梯度裁剪路径结尾把各 rank 局部范数在 DP 组上 all-reduce 取平均，假设各 rank 持有相同参数；AutoEP 下各 rank 拥有不同专家，局部范数对应互不相交的参数集。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：MoE + AutoEP 且裁剪生效时，clip_coef 取决于专家落在哪些 rank 而非梯度本身：sqrt(20) 与 sqrt(100) 平均得 7.24 而非 sqrt(120)=10.95，换布局 clip 系数差达 0.20；跨 EP 拓扑实验不可比，无 crash。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8475；https://github.com/deepspeedai/DeepSpeed/pull/8476；https://github.com/deepspeedai/DeepSpeed/pull/8478
- **关联**：var:TRN-0109

### TRN-0114 `fused_adam_shared_step_counter_bias_correction` FusedAdam 共享 step 计数器致偏差校正错值

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 OPT.14

- **原因对象**：优化器 / deepspeed / FusedAdam step 计数器
- **原因行为**：FusedAdam 每 dtype 只维护一个 step 计数器，只递增最后一个活跃参数的计数器并用于该 dtype 全部张量；参数间歇无梯度时计数漂移，多 dtype 组还重复递增，bias correction 按错误 t 计算。
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：LoRA 冻结/解冻、条件分支、MoE 冷专家等间歇梯度场景下 moment 估计产生平滑偏差，有效 LR 随参数训练历史分叉；无 crash、无 NaN，config/log 正常，纯 fp32 下也发生。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8471

### TRN-0115 `muon_scale_counts_alignment_padding_rows` Megatron Muon 谱缩放把 GTP 对齐填充行计入形状

`故障` · `active` · `pretrain` · `verified` · `var` · 发现 2026-09-12 · 旧号 OPT.15

- **原因对象**：优化器 / megatron-lm / Muon 谱缩放因子形状
- **原因行为**：GTP 行数不能等分时先补零行再切，Muon 谱缩放因子却按填充后的本地形状计算，把 padding 行计入逻辑行数，而非用 local_rows×gtp_size−pad_length。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：GTP 行数不对齐的矩阵 Muon 更新带 layout 相关缩放偏差（TP4×GTP2 [32,8]→逻辑 [20,8] 时 5.657 vs 4.472，约 27%）；无 crash、无 NaN，不同 GTP 度下有效更新幅度不同，跨并行度实验不可比。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7236
- **关联**：var:TRN-0110

### TRN-0116 `mixed_dtype_grad_list_single_multi_tensor_launch` 混 dtype 梯度共用一次 multi_tensor 调用致范数错值

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-16 · 旧号 OPT.16

- **原因对象**：优化器 / megatron-lm / clip_grads 梯度范数与裁剪
- **原因行为**：把 bf16 decoupled_grad 与 keep-in-fp32 参数的 fp32 梯度放进同一 TE multi_tensor launch 求范数/裁剪，kernel 按首张量 dtype 派发读全部张量。
- **影响对象**：梯度；指标/日志（静默错误）
- **影响详情**：precision-aware optimizer + bf16 梯度 buffer 下：bf16 梯度排前时 fp32 梯度被按 2 字节读，grad norm 与 clip 系数静默错值；fp32 排前时首次求范数即 illegal memory access crash，易误诊为通信故障。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7338；https://github.com/NVIDIA/Megatron-LM/pull/7279

### TRN-0119 `muon_update_rescaled_by_loss_scale` DeepSpeed fp16 Muon 更新被误按 loss scale 缩小

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-28 · 旧号 OPT.19

- **原因对象**：优化器 / deepspeed / unscale_and_clip_grads 路径
- **原因行为**：Newton-Schulz 输出的更新量与 loss scale 无关，但无 offload 的 fp16 step 路径把它当已放大梯度：unscale 时除以 loss scale、global norm 也按放大值计。
- **影响对象**：模型权重；训练轨迹（质量退化）
- **影响详情**：无 crash、无 NaN，fp16 Muon 参数几乎不动，loss 下降显著慢于 bf16 对照、接近停滞，表象与 lr 太小无法区分；fp16+Muon+ZeRO-1/2/3 且不带 CPU offload 时触发，PR 实测一步更新范数缩水约 1023 倍。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8655
- **关联**：var:TRN-0111

### TRN-0120 `stage0_fp16_hysteresis_config_dropped` ZeRO stage 0 fp16 丢弃 hysteresis 配置

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-09-28 · 旧号 OPT.20

- **原因对象**：优化器 / deepspeed / stage0 fp16 loss scaler
- **原因行为**：stage 0 fp16 的 loss scale 配置丢掉 delayed_shift 与 consecutive_hysteresis，_update_scale 也无 hysteresis 逻辑，每次溢出 scale 直接减半。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：无 crash，stage 0 fp16 的 loss scale 衰减比配置快 hysteresis 倍，频繁溢出时 scale 提前触底、被跳过的 step 增多，有效训练步数静默缩水；同配置在 ZeRO 1/2/3 正常，跨 stage 对照的 scaler 动力学不可比。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8647
- **关联**：var:TRN-0013

### TRN-0139 `overflow_grad_poisons_muon_momentum` DeepSpeed Muon 溢出梯度永久毒化 momentum

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-07 · 旧号 KER.08

- **原因对象**：优化器 / deepspeed / ZeRO-1/2 的 Muon 更新时序
- **原因行为**：ZeRO-1/2 的 Muon 路径在溢出检查之前对累积梯度执行 muon_update，momentum.lerp_ 把 inf/NaN 折进 momentum 且此后无人重置，nesterov 分支再把 NaN 原地写回梯度。
- **影响对象**：优化器状态；模型权重；测试判定（报错）
- **影响详情**：fp16+Muon+ZeRO-1/2 下首次溢出后每个 step 必然再溢出，loss scale 降到最小值后 Exception 退出，全程零参数更新；官方单测在 fp16 cast 前克隆参数，断言恒通过，run 太短的验证都报告成功。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8432
- **关联**：var:TRN-0013

### TRN-0169 `weight_norm_criticality_spike` 归一化 × weight decay 的权重范数临界性引发 loss spike

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 LOSS.05

- **原因对象**：优化器 / 通用 / weight decay × 尺度不变权重
- **原因行为**：归一化使权重尺度不变，weight decay 持续收缩其参数范数，接近临界边界时 loss landscape sharpness 快速抬升；这是与学习率临界性（EoS）正交的第二条临界轴。
- **影响对象**：训练轨迹（质量退化）
- **影响详情**：临界前曲线完全正常，随后突发 loss spike，可恢复但反复出现；weight decay 系数再大一点就跨界，可用尺度不变权重的范数轨迹检验。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2607.21005

### TRN-0262 `fp32_zero0_global_grad_norm_none` DeepSpeed fp32 ZeRO-0 丢梯度范数，grad_norm 缺失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-26 · 旧号 OBS.13

- **原因对象**：优化器 / deepspeed / engine 梯度裁剪后的范数记录
- **原因行为**：fp32+ZeRO-0 裁剪时 clip_fp32_gradients() 返回的范数被丢弃；engine 只读 optimizer._global_grad_norm，基础优化器不设它，故 grad norm 恒为 None。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：max_grad_norm>0 时 HF Trainer 经 Accelerate 读到 None，grad_norm 从日志静默消失；gradient_clipping 默认改为 1.0 后普通配置即触发，autocast+stage 0 同样命中。裁剪与更新不受影响，事后诊断缺范数序列。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8660；https://github.com/deepspeedai/DeepSpeed/issues/7255

### TRN-0263 `autocast_z0_overflow_skip_miscounted_as_applied` DeepSpeed autocast fp16 ZeRO-0 溢出跳步记为已应用

`故障` · `active` · `shared` · `verified` · `var` · 发现 2026-10-09 · 旧号 OBS.14

- **原因对象**：优化器 / deepspeed / _take_model_step 溢出探测
- **原因行为**：_take_model_step 只查 optimizer.overflow 属性探测溢出，该路径为裸 torch.optim、无此属性，overflow 恒 False；GradScaler 已跳过 step，engine 仍记已应用。
- **影响对象**：优化器状态；训练轨迹；指标/日志（静默错误）
- **影响详情**：溢出步 was_step_applied() 为 True、skipped_steps 恒 0、lr_scheduler 照常推进而参数未变；GradScaler 默认 init_scale 65536 使前几步常溢出，warmup 被静默烧掉、schedule 相位前移。fp16 配置块路径正常。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8723
- **关联**：var:TRN-0262

### TRN-0311 `ascend_fused_adamax_w_fp16_amp_storage_size_mismatch` NpuFusedAdamW BN 梯度 storage 与描述符长度失配

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-18

- **原因对象**：优化器 / pytorch / NpuFusedAdamW unscale_ 拼接
- **原因行为**：FP16 AMP 下 BN 小通道梯度 storage 容量(16)与 NPU 描述符长度(8)分叉；NpuFusedAdamW 按 storage().size() 累计 266、NPU 口径 250，首次 unscale_ 越界报错。
- **影响对象**：优化器状态；可用性/进度（报错）
- **影响详情**：首个反向后首次 GradScaler.unscale_ 抛 RuntimeError(266>250)，训练无法进入首个 optimizer step；910B2 单卡小模型可复现；报错指向 combined_tensor 越界而非 BN 梯度本身。
- **改进措施**：检测 对每个梯度张量比对 storage().size() 与 torch_npu.get_storage_size()，不一致即预警。；修复 待定（issue 2026-10-17 报于 Ascend/pytorch #5501，open；issue 提到 --bn-format3 强制 BN 参数 format 3 时两种长度一致、不触发，可作规避参考，作者未声称已验证为通用规避）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5501；https://gitcode.com/Ascend/pytorch/issues/6594

### TRN-0317 `deepspeed_bf16_safe_set_full_grad_wrong_buffer` BF16 safe_set_full_grad 写错缓冲致梯度掩蔽失效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：优化器 / deepspeed / safe_set_full_grad 分支
- **原因行为**：safe_set_full_grad() 对 BF16 写 staging param.grad，而 BF16_Optimizer 从独立累加缓冲 step；backward 与 step 之间的梯度掩蔽/替换被静默忽略。
- **影响对象**：梯度；优化器状态（静默错误）
- **影响详情**：BF16 训练下，backward 后、optimizer.step 前经 safe_set_full_grad 掩蔽/置零/替换梯度会被静默丢弃，更新用未修改梯度；梯度手术/掩蔽/替换类方法（如梯度裁剪定制、对抗训练、调试注入）失效。开启 immediate 累积且参数跨优化器分区时抛形状错误。
- **改进措施**：检测 回归含两真实 DP rank、双累加模式、BF16 ZeRO-1 与 ZeRO-2 兄弟路径、矩阵/偏置参数、双累加微批、零/非零替换梯度，检查公开 getter 与 SGD 参数更新；CPU repro 脚本随 PR 附带（无需编译 DeepSpeed ops）；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8856 （open 2026-10-18 未合入）：setter 改写既有的完整累加缓冲，匹配 getter 的 BF16 检测；普通梯度与 ZeRO 分片梯度分支不变
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8856

### TRN-0323 `megatron_chained_optim_loss_scale_divergence` Megatron 链式优化器 loss scale 分叉静默错误反缩放

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：优化器 / megatron-lm / 链式 FP16 loss scaler 更新
- **原因行为**：FP16 链式优化器 backward 用第一个优化器的 scale，但各优化器用各自 overflow 结果独立更新 scaler；只一侧溢出时 scale 分叉，后续 update 按错 scale 反缩放部分模型。
- **影响对象**：梯度；优化器状态（静默错误）
- **影响详情**：FP16 MoE 链式优化器训练中，一侧溢出后 dense/expert 的 loss scale 静默分叉，后续步部分参数按错误 scale 反缩放（实测 64 步后 32768 vs 1048576，expert 梯度被多除 32 倍）；无报错。
- **改进措施**：检测 监控各 scaler 的 scale 值是否始终相等；对 unscale 后梯度与 backward scale 对账。；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8249 （open，未合入未发布）：推迟 scaler 更新至全部优化器完成梯度检查后按合并 overflow 结果统一更新；嵌套链同理；ckpt 格式不变。含 64 步 EP2 FP16 复现与 AdamW 参考对照（两卡 RTX 5090）。
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8249；https://github.com/NVIDIA/Megatron-LM/issues/10097

### TRN-0349 `msllm_fsdp2_epochs_lr_total_steps_default` 只填 num_train_epochs 时 LR 调度按 100000 步算

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：优化器 / mindspeed-llm / FSDP2 lr scheduler
- **原因行为**：只配置 num_train_epochs、不配 max_steps 时，cosine scheduler 用默认 100000 当 total_steps，而 dataloader 按样本量实际只排 609 步。
- **影响对象**：训练轨迹；训练信号（静默错误）
- **影响详情**：同一次启动里 scheduler 打印 total_steps=100000、训练器打印 609 步；cosine 只走 0.6%，lr 从 2.000000E-05 到 1.999993E-05，等效恒定学习率跑完 3 个 epoch。
- **改进措施**：检测 启动后比对 scheduler 打印的 total_steps 与 Total optimization steps 是否一致；修复 issue #1294（closed）未给修复 PR；规避是显式配置 max_steps
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1294

### TRN-0354 `msllm_reuse_fp32_param_fp16_convert_nan` reuse-fp32-param 的 fp32→fp16 转换溢出成 NaN

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：优化器 / mindspeed / reuse_param fp32→fp16 转换
- **原因行为**：reuse-fp32-param 的 fp32→fp16 转换在 optimizer step 里做 view(-1,2).transpose(1,0).reshape，第一环就出 NaN。
- **影响对象**：模型权重；训练信号（数值异常）
- **影响详情**：qwen3-4b 32k LoRA 在 CP=4 下精度溢出（ulysses 与 megatron CP 都溢出，CP4→TP4 不溢出）；msprobe 首个 NaN 在该 transpose 输入，关掉 reuse-fp32-param 即正常。
- **改进措施**：检测 msprobe 精度溢出 dump 定位首个 NaN 算子，或直接对比开/关 reuse-fp32-param 的 loss；修复 issue #1404（closed）只给规避：关闭 reuse-fp32-param；未给修复 PR
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1404

### TRN-0382 `msformers_muon_ns_schedule_spectral_divergence_nan` mindformers Muon 分段 NS 谱爆炸写 NaN 入参数

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：优化器 / mindformers / Muon Newton-Schulz 分段系数
- **原因行为**：8 步分段 NS 系数下，归一化输入（谱≤1）经首步过冲至 σ≈1.3~1.97，中段负二次项交替放大，谱轨迹 1→1.30→1.97→4.52→588→2.4e13→inf，inf 参与后续迭代得 inf-inf=NaN 写入参数
- **影响对象**：模型权重；优化器状态；训练轨迹（数值异常）
- **影响详情**：形状选择性：8 组形状中 6 个近方阵形状触发、扁长矩阵不触发，与生产任务「仅特定层参数爆炸」吻合；12B 生产任务 step 37342 稳定复现参数 NaN→下一步前向全 NaN，重跑同位置复现，日志仅见 NaN、无 optimizer 内部异常
- **改进措施**：检测 监控 Muon update 谱半径/有限性（NS 迭代中间量 σ）；参数 NaN 告警前置到 optimizer step 后；修复 修复 MR https://atomgit.com/mindspore/mindformers/merge_requests/8882（open，2026-10-22）：双层防护——非有限输入清洗为零 + NS 输出非有限回退归一化输入；对收敛迭代 bitwise 恒等；8×910B3 deterministic 40 步端到端 loss/grad_norm 逐步 bitwise 一致
- **来源**：https://atomgit.com/mindspore/mindformers/merge_requests/8882

### TRN-0450 `deepspeed_universal_ckpt_resume_cpu_step_fused_adamw` DeepSpeed universal ckpt 恢复 step 留 CPU

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：优化器 / deepspeed / load_hp_checkpoint_state
- **原因行为**：universal checkpoint 恢复直接写 optimizer.state['step']=CPU 张量，绕过设备迁移；且 param_group 设置随 ckpt 写回，fused 标志被强制还原。
- **影响对象**：可用性/进度；优化器状态（报错）
- **影响详情**：universal ckpt 恢复后 fused AdamW 第一步报设备不一致 RuntimeError；换非 fused 无效；torch>=2.8、config 无 optimizer 段时 transformers 默认 adamw_torch_fused，HF Trainer 开箱即撞。
- **改进措施**：检测 resume 后首步 optimizer.step() 冒烟；检查 state['step'].device。；修复 待定（issue open，未见修复 PR；规避：resume 构建非 fused 优化器也无效，需等上游修恢复循环）。
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8884

### TRN-0462 `deepspeed_lowprec_optimizer_init_step` DeepSpeed 低精度优化器构造期推进 Adam

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：优化器 / deepspeed / FP16/BF16 优化器包装初始化
- **原因行为**：FP16/BF16 包装在初始化时对零梯度执行真实 optimizer.step()：计数器被推进、weight decay 在首步 backward 前修改 master 权重，首步用错 bias correction。
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：FP16/BF16 训练构造包装后未见过任何数据，master 权重已被 weight decay 改动（实测 0.5→0.4995）、Adam step=1；首步更新与独立初始化的 FP32 优化器不一致。静默。
- **改进措施**：检测 构造包装后立即比对 master 权重与 step 计数（应 0.5/0）；首步与 FP32 参考对照；修复 待定（issue 提出移除合成 step、改用不改参数的状态分配例程，open）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8910

### TRN-0494 `opsnn_inplace_apply_adagrad_da_l1_polarity_denormal` AdagradDA l1=NaN 极性反转与软阈值 t<0 失效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：优化器 / cann / inplace_apply_adagrad_da
- **原因行为**：l1T_/l2Tlr_ 推导与主分支按 l1<=0 判定：l1=NaN 时比较为 false 误入 l1>0 稀疏截断分支，l1T_=NaN·T 泄漏至全部元素输出全 NaN（TF 语义 if(l1>0) 应走直通）。
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：l1=NaN 时输出全 NaN；global_step<0（t=l1·T<0）时输出偏离软阈值公式含 2g/NaN；denormal 输入下与 TF CPU 结果不一致且被放大；Host 校验缺失使非法 shape/dtype/负维不 fail-fast。
- **改进措施**：检测 AdagradDA 更新后权重 NaN 断言；与 TF raw_ops.ApplyAdagradDA 参考对照；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/12578（open，2026-10-27）——kernel 503/503+GEIR 56/56+UT 41/41 全绿、NPU vs GPU A100 vs CPU 三方一致 534/534、CPU/GPU 参考 bitwise 一致 108/108 组
- **来源**：https://gitcode.com/cann/ops-nn/issues/7453；https://gitcode.com/cann/ops-nn/pull/12578

### TRN-0515 `deepspeed_zero_init_casts_rope_inv_freq_bf16` ZeRO-3 init 把 fp32 RoPE inv_freq 算成 bf16

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：优化器 / deepspeed / zero.Init 构造器包装
- **原因行为**：zero.Init 的 fp tensor constructor 包装把显式 dtype=torch.float 的构造结果也 cast 到 bf16，RoPE inv_freq 计算落 bf16
- **影响对象**：数值结果；隐状态；梯度（静默错误）
- **影响详情**：ZeRO-3 下 RoPE 角度=位置×频率，误差随位置增长；Qwen3.8-27B LoRA 单条 65k token 实测 grad norm 0.78 vs 单卡 7.91（差一个量级），ZeRO-0/2 与单卡 bit-identical
- **改进措施**：检测 对比 ZeRO-3 与 ZeRO-0/2/单卡的 grad norm 与 loss；检查 inv_freq buffer dtype 是否 bf16；修复 部分规避：data_types.keep_in_fp32_modules=["rotary_emb"]（#8699，0.19.8 起 opt-in，默认 "auto" 不覆盖 RoPE）；修复 PR 未出（issue open，讨论是否 "auto" 应保留显式 fp32 非 persistent buffer）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8948；https://github.com/deepspeedai/DeepSpeed/pull/9006

### TRN-0525 `deepspeed_zero12_boundary_drops_request_gradients` ZeRO-1/2 请求边界提前丢梯度

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：优化器 / deepspeed / stage_1_and_2 梯度生命周期
- **原因行为**：非 offload 路径每个累积边界清空 all_grad_tensors 丢弃 step 前各请求梯度；offload 路径边界兼首 backward 不刷新 host 累积器混入上一步存量
- **影响对象**：梯度；优化器状态（静默错误）
- **影响详情**：调用方对多个请求各设梯度累积边界、把 engine.step() 推迟到所有请求贡献完毕时，非 offload 路径更新静默缺少部分请求的梯度，offload 路径静默混入上一步存量梯度；权重更新方向错但 loss 无异常、无报错；标准单边界即 step 的用法不受影响
- **改进措施**：检测 多请求单 step 模式下对比单请求逐步 step 的权重轨迹；检查边界后梯度张量是否仍保留；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8949（open，未合入）：非 offload 保留累积张量到既有 step 清理点；offload 路径在每个边界首 backward 刷新 host 累积器
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8949；https://github.com/deepspeedai/DeepSpeed/pull/8749

### TRN-0526 `deepspeed_autoep_bf16_folding_rounds_fp32_before_accum` AutoEP BF16 折叠多一次舍入边界

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：优化器 / deepspeed / _update_hp_grad 折叠
- **原因行为**：BF16 折叠+FP32 累积下 _update_hp_grad 把 FP32 折叠结果先写回 BF16 再 cast 回 FP32 参与累积，插入可避免的 BF16 舍入边界
- **影响对象**：梯度；优化器状态（静默错误）
- **影响详情**：首 router 梯度、FP32 master 权重与 Adam 矩与数值参考不一致（实测两 exact BF16 输入 1 与 1.0078125 应均值为 1.00390625，绝对误差 0.00390625）
- **改进措施**：检测 对比 BF16 折叠路径与纯 FP32 参考的首步 master 权重/矩；两 exact BF16 输入均值回归（abs err 0.00390625）；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8920（open，未合入）：折叠校正作用于临时 FP32 staging 直接累积，镜像值回写 BF16 梯度维持既有契约
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8920；https://github.com/deepspeedai/DeepSpeed/issues/8913

### TRN-0528 `sparse_apply_proximal_adagrad_extreme_param_false_inf` SparseProximalAdagrad 极值虚假 inf

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：优化器 / cann / sparse_proximal_adagrad
- **原因行为**：var 更新链按未缩放次序计算 f32 中间量：accum 处于下界（~1e-6）且 lr 位于 f32 上限邻域（~3.4e38）时 lr/sqrt(accum) 远超 1，grad 乘积越过 f32 上限输出虚假 ±inf
- **影响对象**：模型权重；优化器状态（数值异常）
- **影响详情**：lr 位于 f32 上限邻域（~3.4e38）、accum 接近下界（~1e-6）时 var 通道成规模元素输出 ±inf（单用例数百元素），golden f64 真值有限；常规参数域不受影响，TTK e2e 比对可检出但训练日志无异常
- **改进措施**：检测 TTK e2e 精度比对（eager 与 graph static 均可检出）；对极值参数域跑 f64 参考对比；修复 修复 PR https://gitcode.com/cann/ops-nn/pull/13028（open）：var 更新链极值域虚假 ±inf 消除
- **来源**：https://gitcode.com/cann/ops-nn/issues/7682；https://gitcode.com/cann/ops-nn/pull/13028

### TRN-0543 `deepspeed_onecycle_first_adam_min_momentum` DeepSpeed OneCycle 首步 Adam 用最小动量

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：优化器 / deepspeed / OneCycle 动量调度初始化
- **原因行为**：OneCycle 开启动量循环时把 optimizer 初始 beta1 设为 cycle_min_mom，而调度器 get_mom() 报 cycle_max_mom：首个 Adam 更新消费的动量与反带动量计划相反
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：首个更新的一阶矩按 min 动量累积，偏差修正可掩盖第一步，第二步起权重偏离调度参考（实测 actual 0.7388 vs reference 0.7878）；fp64 双优化器对照脚本稳定复现
- **改进措施**：检测 断言 optimizer.param_groups beta1 与 scheduler.get_mom() 首步一致；双优化器对照训练；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8953（open，Initialize OneCycle momentum at the upper bound，未合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8951；https://github.com/deepspeedai/DeepSpeed/pull/8953

### TRN-0591 `deepspeed_cpuadam_load_state_dict_casts_fp32_moments` CPU 优化器 load_state_dict 舍入 fp32 矩

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：优化器 / deepspeed / CPUAdam load_state_dict
- **原因行为**：fp32_optimizer_states 默认开启时 bf16/fp16 参数保留 fp32 矩，但继承 torch 的 load_state_dict 把状态 cast 成参数 dtype，resume 在舍入后的矩上静默继续
- **影响对象**：优化器状态（静默错误）
- **影响详情**：load_checkpoint 后 131584 元素中仅 3 个未舍入（最大 0.39% 偏差）；resume 与连续运行偏差最高 1.0e-2
- **改进措施**：检测 resume 后读回优化器状态 dtype 与保存值比对；与不间断运行对拍第一步后参数；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8974（open，未合入）：override load_state_dict 从保存张量按 fp32 取回状态（修复后 resume bit-identical，未核实合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8974

### TRN-0595 `deepspeed_zero3_unused_param_stale_grad` ZeRO-3 未用参数梯度分区驻留：旧梯度被重复施加

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：优化器 / deepspeed / ZeRO-3 gradient partition
- **原因行为**：ZeRO-3 梯度分区跨步驻留、仅 micro-step 0 覆写；某步无梯度的参数（跳过分支、未用 expert）保留上一步梯度被 optimizer 再次施加，ZeRO-1/2 对同参数给零梯度
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：GH200 1 rank 实测：无梯度参数按过期方向持续更新，单参数最大错误权重变化 2.4e-2；梯度累积窗口叠加错误；offload 场景梯度范数本应 0.17 却为 0；fp16 残留 inf 使之后每步被当溢出跳过，训练无报错，loss 缓慢或停滞
- **改进措施**：检测 构造部分参数单步无梯度的 ZeRO-3 步进、对比 ZeRO-1/2 与 CPU 参考的权重更新量；检查未用 expert 参数的更新范数；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8981（open）：step()/zero_grad() 后首个梯度覆写分区；累积边界处无梯度分区清零；offload 时未收到的分区显式拷贝给优化器
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8981

### TRN-0598 `deepspeed_fp16_hysteresis0_scale_never_lowers` DeepSpeed fp16 hysteresis=0 时 scale 永不下降

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：优化器 / deepspeed / DynamicLossScaler
- **原因行为**：update_scale 仅在 cur_hysteresis==1 时降 scale，hysteresis 从 0/负数起步时计数只向远离 1 方向走，降 scale 永不触发；config 无校验、stage 0 优化器对 0 语义相反
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：fp16.hysteresis=0 或负数 + 动态 loss scale 时，每次溢出后 scale 停在初始值（如 2^16）不降，该步被跳过且『scale 已到最低』退出条件永不满足——从首个溢出起每个溢出步都被跳过直到训练结束，无最小值退出保护
- **改进措施**：检测 fp16+hysteresis<=0 配置探针：连续 40 次溢出后检查 cur_scale 是否仍为 65536；对照 hysteresis=1（降到 1.0）；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8983（open，Fixes #8982）：两处比较改 <=1，0/负数视为无延迟（对齐 stage 0 语义）；附带单测（main 上 2 failed/1 passed → 修复后 3 passed）。相关未合 #7856（config 解析时拒绝 <1）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8982；https://github.com/deepspeedai/DeepSpeed/pull/8983；https://github.com/deepspeedai/DeepSpeed/pull/8993

### TRN-0649 `deepspeed_autotp_replicated_kv_grad_norm_double_count` AutoTP 复制 K/V 行重复计入全局梯度范数，clip 系数被压低

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-07

- **原因对象**：优化器 / deepspeed / clip_grad_norm_ TP 计数
- **原因行为**：K/V 块每 TP rank 复制一份且被标 tensor_model_parallel，clip_grad_norm_ 本地范数后对 TP 组 all-reduce 求和，复制行计 TP 次。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：全局梯度范数被多算 (TP-1) 份 K/V 行平方和，clip 系数被压低 → K/V 行有效学习率被低估、更新量被过度缩放；2-norm 默认路径受害，inf 分支不受影响；ZeRO-3 分区组跨 TP 时路径差异另述。
- **改进措施**：检测 关 clip 时 TP>1 与单卡梯度对齐（#8962 修复后已可对齐）再开 clip 对比范数；直接检查 all-reduce 前各 rank K/V 行范数是否重复。；修复 待定：issue open（2026-11-06），明确指出为 pre-existing norm-accounting 问题、#8962 不改 clipping 路径，未见修复 PR。
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9024；https://github.com/deepspeedai/DeepSpeed/issues/8927
- **关联**：var:TRN-0472

### TRN-0683 `ds_gptbigcode_kv_rows_double_counted_clip` TP 下 GPTBigCode K/V 复制行范数重复计数

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：优化器 / deepspeed / clip_grad_norm 复制行标记
- **原因行为**：融合 attention 投影的 K/V 行在每个 TP rank 都存在，clip 范数的 all-reduce 把每份都加进去；K/V 行跨 rank 是同一份复制而非互斥分片
- **影响对象**：梯度（静默错误）
- **影响详情**：TP>1 且 K/V 占比越高，报告范数越大、clip_coef 被压小，有效更新比单卡弱，多卡结果与单卡不可比；梯度值本身与单卡一致，无报错或指标异常。
- **改进措施**：检测 同一步 TP>1 vs TP=1 对比 clip_coef/grad_norm（梯度值应相同、范数偏大）；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/9030（open，未发布）：融合层 weight/bias 记录首复制行/行数/TP world size，范数累加按复制标记去重
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/9030
- **关联**：var:TRN-0472

### TRN-0732 `sparse_adadelta_division_order_underflow` SparseApplyAdadelta 先除后乘中间量下溢

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-12

- **原因对象**：优化器 / cann / SparseApplyAdadelta
- **原因行为**：update 按 sqrtf(numer)*(g/sqrtf(denom)) 先除后乘，与 README/TF 参考 (sqrt(numer)/sqrt(denom))*g 浮点不等价，denom 大 g 小时中间商下溢为 0。
- **影响对象**：模型权重（静默错误）
- **影响详情**：构造 denom=1e20、g=1e-20 时 g/sqrt(denom) 中间结果下溢为 0，update 静默变 0（参考非 0），稀疏嵌入行更新被吞；同 issue 另有 tiling/infershape 缺校验的越界风险。
- **改进措施**：检测 极小 grad/极大 accum 组合与 TF 参考对账 update 是否为 0；长时间训练后 update 范数监控；修复 待定（issue open，未见修复 PR；期望按参考公式 (sqrt(numer)/sqrt(denom))*g 计算）
- **来源**：https://gitcode.com/cann/ops-nn/issues/8581
- **关联**：var:TRN-0519

### TRN-0825 `npu_grad_scaler_new_scale_tensor_alias_inplace_rewrite` GradScaler new_scale 别名致用户张量被改写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-27

- **原因对象**：优化器 / torch_npu / torch_npu GradScaler
- **原因行为**：GradScaler.update(new_scale=Tensor) 用 self._scale = new_scale 直接别名而非拷贝；溢出回退的 self._scale.mul_(backoff) 就地把结果写回调用方张量。
- **影响对象**：训练信号；优化器状态（静默错误）
- **影响详情**：update(new_scale=1024 tensor) 后用户 mul_(2) 会把 scaler scale 带到 2048；一次溢出回退后 scaler 与用户张量同为 512，用户张量被原地改写，全程无异常。
- **改进措施**：检测 update(new_scale=tensor) 后原地改该张量看 get_scale() 是否变化；再触发一次溢出回退，比较用户张量前后值；修复 待定（issue #6438 closed，2026-11-25，正文给最小修复 self._scale.copy_(new_scale) 并对照 sharded_grad_scaler.py:371，但未见关联 PR；master b707a3665 仍有缺陷）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6438

### TRN-0866 `deepspeed_torch_autocast_global_gradscaler_leak` DeepSpeed autocast 全局泄漏 GradScaler

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：优化器 / deepspeed / torch_autocast 全局
- **原因行为**：进程级全局存状态；一个引擎以torch_autocast enabled、dtype=float16初始化后，后续同进程ZeRO-1/2/3引擎无条件实例化torch.amp.GradScaler(init_scale=65536.0)。
- **影响对象**：梯度；优化器状态；模型权重（静默错误）
- **影响详情**：同进程先建 torch_autocast fp16 引擎，后续 fp32/bf16 引擎也被挂 GradScaler(65536)，backward 的 loss 被静默放大、梯度裁剪按缩放后范数；反向顺序则 comm_dtype 被动态改写。
- **改进措施**：检测 同进程多引擎下检查每个引擎的 needs_scaler()/grad scale 与 get_param_comm_dtype；对比引擎创建顺序；修复 报告者 2026-12-03 称正在复现并准备 PR（未见 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9219

### TRN-0891 `onlinedpo_loss_scaled_after_backward` OnlineDPO 在 backward 后才除梯度累积步数

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：优化器 / trl / OnlineDPOTrainer
- **原因行为**：training_step 用原始 loss 反传，只对返回的 detached loss 除以 gradient_accumulation_steps；梯度从未归一，Trainer 侧 GAS 又固定为 1
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：gradient_accumulation_steps=N>1 时 N 个 micro-batch 梯度未归一带权相加，等效学习率放大 N 倍、max_grad_norm 裁剪同步放松；日志 loss 仍被除过、看起来正常。
- **改进措施**：检测 待定；修复 修复 PR #8772（closed，未 merge；issue 记录回归测试：未除 backward ratio 1.0、正确 0.5、二次除 0.25）
- **来源**：https://github.com/huggingface/trl/issues/8842

### TRN-0894 `mindspeed_distrib_optimizer_mixed_dtype_shard_order` 混合 dtype 优化器组 ckpt 分片顺序错位

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-12-11

- **原因对象**：优化器 / mindspeed / DistributedOptimizer 分片索引
- **原因行为**：Megatron Core 0.12.1 先按梯度 buffer 顺序构建 model_param_group_index_map，实际分片顺序却把原生 FP32 排在 BF16 派生分片之前；同组混合 dtype 时查找表与真实分片错位。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：DeepSeek V4 BF16+mHC 的混合 dtype 优化器组保存/恢复时按错序解析分片，可能取到其他参数的 shard：保存报 512 vs 1024、4352 vs 1024 的形状不匹配，或静默加载错位；修复后 FP32 主权重与 Adam 一阶/二阶矩逐项相等。
- **改进措施**：检测 混合 dtype 优化器组做 save→新进程 load→step 2 再 save，逐项比较 FP32 主权重与 Adam exp_avg/exp_avg_sq；检查 model_param_group_index_map 与 model_fp32_groups+model_float16_groups 顺序是否一致。；修复 上游 Megatron-LM PR #5835（commit ceaa6c5d，已合并）重建索引表；MindSpeed !4248/!4249/!4250/!4261 分支回合（merged），MindSpeed-LLM !5317 注册 wrapper；多机 DeepSeek V4 端到端验证仍待补。https://github.com/NVIDIA/Megatron-LM/pull/5835
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/417；https://gitcode.com/Ascend/MindSpeed/merge_requests/4261；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5317；https://github.com/NVIDIA/Megatron-LM/pull/5835；https://github.com/NVIDIA/Megatron-LM/issues/2777
- **关联**：var:TRN-0070

### TRN-0904 `megatron_optimizer_cuda_graph_lr_wd_frozen` 优化器 CUDA graph 固化 lr 与 weight decay

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：优化器 / megatron-lm / CUDA graph 优化器 lr 捕获
- **原因行为**：torch optimizer + optimizer_cuda_graph 下 lr/weight_decay 仍是 float 传参；capture 后 graph 永远重放 warmup 常量。
- **影响对象**：模型权重；优化器状态；训练轨迹（静默错误）
- **影响详情**：最小复现：warmup 后 lr 从 0 调到 0.5、wd 从 0 调到 0.5，replay 后参数仍为 10.0（应 <10）；loss 正常下降但学习率/衰减实际不生效，无报错。
- **改进措施**：检测 每步比较 param_groups[0]['lr']/['weight_decay'] 与优化器实际使用的值；在 optimizer_cuda_graph 下打印 graph capture 前后的参数更新量，或直接对比关闭该开关的 loss 轨迹。；修复 issue 指出应把 lr/weight_decay 建成 0-D CUDA Tensor 再 capture（OptimizerParamScheduler 已有 Tensor 分支）；未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10336
- **关联**：cross:INF-1930

### TRN-0919 `npu_fused_optimizer_stale_grad_buffer` 融合优化器换梯度后仍更新旧缓冲

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-13

- **原因对象**：优化器 / torch_npu / NpuFusedSGD/AdamW 梯度缓冲
- **原因行为**：首次 step 后把 p.grad 缓存进内部缓冲；后续替换 p.grad 或 zero_grad 仍读写旧缓冲，加载断点后合并步数与动量也可能沿用旧状态。
- **影响对象**：模型权重；优化器状态；训练轨迹（静默错误）
- **影响详情**：SGD首次step后改p.grad=3再step，仍按首次grad=1更新，得-1.0非-3.0；zero_grad只清旧缓冲，新p.grad仍为3。标准AdamW张量型step=1载入融合实例再step，步数可达3（标准2）；BertAdam预热存档重建恢复与连续执行不一致，逐参数步数可能仍为0。
- **改进措施**：检测 替换 p.grad / zero_grad 后检查优化器实际消费的梯度：单参数 SGD 两次不同梯度 step 与解析解对拍；加载标准 AdamW/BertAdam 状态后核对逐参数 step 与动量。；修复 待定（issue open，2026-12-12；期望更换梯度时刷新合并缓冲、断点恢复重建步数与动量；未见修复 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6827
- **关联**：var:TRN-0317

### TRN-0934 `torchtitan_resume_optimizer_config_ignored` torchtitan 续训改优化器配置被 ckpt 覆盖

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：优化器 / torchtitan / optimizer load_state_dict
- **原因行为**：optimizer load_state_dict 除 params/param_names/capturable 外拷贝 checkpoint，lr/weight_decay/betas/eps 用旧值；调度器仅重算 lr，二者不同步。
- **影响对象**：优化器状态；训练轨迹（静默错误）
- **影响详情**：续训改配置后首步仍用 ckpt lr，第二步起用新 lr；weight_decay/betas/eps 整轮保持 ckpt 旧值且无告警。CPU/DCP 复现：调度器报 lr 0.00375，param group 最终 0.00075。
- **改进措施**：检测 保存 ckpt 后用不同 lr/weight_decay/betas/eps 续训，打印首步与第二步 param group 实际超参及 _last_lr；对比调度器配置与 optimizer param_groups。；修复 待定（issue 给出方向：_unflatten_optim_state_dict 保留 live lr，LRSchedulersContainer.load_state_dict 写 _last_lr 到 param groups，并更新既有测试；未见 PR）
- **来源**：https://github.com/pytorch/torchtitan/issues/6653

### TRN-0938 `megatron_fsdp_v2_tied_embedding_grad_norm_double` tied embedding 梯度在 FSDP v2 范数中重复计入

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：优化器 / megatron-lm / FSDP v2 梯度范数统计
- **原因行为**：共享参数属性表漏掉 shared，FSDP 包装后 tied embedding 的 .shared 丢失；梯度范数与 count_zeros 跨 PP 归约时不过滤共享参数，同一份梯度计两次。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：TP=1/PP=2/DP=2 实测 true_norm=0.049685，optimizer.get_grad_norm()=0.069515（+39.9%，恰为 sqrt(true²+emb²)）；clip_grad>0 时每层梯度被过度裁剪，count_zeros 也重复计数。
- **改进措施**：检测 PP≥2、share_embeddings_and_output_weights=True 时，比较 Megatron 原生 _filter_grads_for_norm 与 FullyShardedOptimizer._get_grad_norm 的结果；检查 FSDP 包装前后 output_layer.weight.shared 是否保留。；修复 上游建议在 _PARAMETER_ATTRIBUTES_TO_PRESERVE 加入 "shared"，并在 _get_grad_norm/count_zeros 跳过 param_is_not_shared 的参数；issue open，未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10536

### TRN-0939 `megatron_fsdp_v2_init_optimizer_state_decay` Megatron-FSDP v2 初始化优化器状态静默衰减权重

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：优化器 / megatron-lm / FSDP v2 优化器 state 初始化
- **原因行为**：init_optimizer_state 在零梯度上直接 step，不清零 lr/weight_decay，解耦 weight decay 静默衰减权重；部分 state 时提前返回，live grad 被清零。
- **影响对象**：模型权重；梯度（静默错误）
- **影响详情**：2×H200复现：B1a max_diff=0.003496；B1b uninitialized_indices=[2,3]；B1c live_weight_diff=0.1、grads_remaining=0；B2 retry_err=AssertionError()。
- **改进措施**：检测 在 fully_shard_optimizer 后、加载 checkpoint 前调用 init_optimizer_state，比较参数是否变化、所有参数是否都有非空 state、live .grad 是否保留；再模拟 optimizer.step 抛异常后重试。；修复 上游建议临时把 lr/weight_decay 置 0、按每个参数补齐 state、保留 live .grad；并在 step 异常时恢复 casted_grads 与 grad_dtype。issue open，未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10519

### TRN-0954 `torch_npu_fused_adamw_missing_grad_unscale` 融合 AdamW 漏 GradScaler 梯度反缩放

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：优化器 / torch_npu / 融合 AdamW
- **原因行为**：融合 AdamW 在 GradScaler.step 路径接收缩放倍率后，调用底层更新接口时直接使用已缩放梯度，未在矩更新前反缩放。
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：原始梯度 1、scale=8、betas=(0.5,0.75)：更新后 p.grad 仍 8，exp_avg=4、exp_avg_sq=16（应 0.5/0.25）；参数更新与后续训练轨迹随之错，无报错。910B2/CANN 9.2.0/torch_npu 2.15.0。
- **改进措施**：检测 GradScaler('npu', init_scale=8)+fused AdamW 最小复现，检查 scaler.step 后 grad/exp_avg/exp_avg_sq 是否等于未缩放梯度对应的理论值。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/6871

### TRN-0983 `opsnn_apply_adam_v2_subnormal` ApplyAdamV2 FP32 次正规分母更新失真

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：优化器 / cann / ApplyAdamV2 arch35
- **原因行为**：FP32 的 v_t、epsilon 或 m_t 落入次正规区间时，arch35 AdamDivVF 路径输出 varRef 偏差 107.9%-3000% 或 ±Inf/NaN。
- **影响对象**：优化器状态；模型权重（数值异常）
- **影响详情**：950PR 1000 例中 12/12 次正规用例 FAIL；4 例全正规输入也因 beta2*v 或 (1-beta2)g^2 下溢触发 107.9%-902.1% 偏差；另有 322 个 ±Inf、64 个 NaN。
- **改进措施**：检测 在 950PR 上对 ApplyAdamV2 FP32 构造 v_t/epsilon/m_t 次正规用例（含全正规输入下溢），逐槽对比 mRef/vRef/varRef 与 FP64 golden。；修复 待定（#12828 已 closed（2026-12-17）修复未核实；#13890 open，2026-12-26，已分派；均未见已核实修复/发布）
- **来源**：https://gitcode.com/cann/ops-nn/issues/12828；https://gitcode.com/cann/ops-nn/issues/13890

### TRN-1101 `deepspeed_zenflow_wrong_param_update_frozen` ZenFlow 冻结/未用参数致更新写错权重

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：优化器 / deepspeed / ZenFlow selective update
- **原因行为**：ZenFlow 选择性更新只遍历有 selected_grad 的参数计算，但按整组 params 下标回写；冻结/未用参数占位使后续参数整体错位，更新写入别的参数或越界。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：ZeRO-3 + ZenFlow；冻结层在前或参数未参与前向、传 model_parameters=model.parameters()：部分权重行被替换成 bias 拷贝，其他形状报 IndexError/shape mismatch；不报错时权重已错。
- **改进措施**：检测 冻结前层或含 unused 参数时跑 ZenFlow 若干步，比较 step 前后权重是否被其他参数值覆盖；与仅传 trainable 参数的对照组比对权重。；修复 待定（#9371 open，2026-12-22；issue 指出 #8506 修 ZeRO-1/2，ZeRO-3 未修；未见修复 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9371

### TRN-1169 `deepspeed_inf_norm_nan_lost_by_rank` DeepSpeed inf 范数按 rank 静默丢 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：优化器 / deepspeed / runtime.utils 范数归约
- **原因行为**：四个分布式 norm/clip 助手把本地最大值送入 MAX collective；NaN 在 MAX 中丢失，NaN 位于 rank1 时有限 peer 的 3.0 胜出，rank0 持 NaN 才返回 -1/NaN
- **影响对象**：梯度；优化器状态（静默错误）
- **影响详情**：2 rank CPU/Gloo：NaN 在 rank0 时 4 助手返回 -1 或 NaN，在 rank1 时全返回 3.0；clip_grad_norm_ 误放行；DeepSpeed 0.20.5（5ce1a8720）
- **改进措施**：检测 2 rank Gloo 跑 get_weight_norm/get_flattened_grad_norm/get_global_norm_of_tensors/clip_grad_norm_，交换 NaN 所在 rank 观察返回值；修复 待定（#9391 open；建议本地 NaN 映射 +inf 后再 MAX，参考 ZeRO-3 #9325 口径）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9391

### TRN-1170 `deepspeed_fp32_zero0_clip_writes_nan_weight` DeepSpeed FP32 ZeRO-0 报 Inf 范数仍写 NaN

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：优化器 / deepspeed / engine FP32 裁剪步进
- **原因行为**：FP32 ZeRO-0+AutoTP 下 clip_grad_norm_ 对 Inf 范数算裁剪系数 0，Inf*0=NaN；_take_model_step 只记录范数仍执行 optimizer.step，复制权重被写 NaN
- **影响对象**：模型权重；优化器状态（数值异常）
- **影响详情**：分布式 FP32 训练梯度溢出（Inf）后不跳过更新、权重变坏：2 rank grad_norm=Inf、skipped_steps=0，rank1 GPTBigCode K/V 权重变 NaN、rank0 仍有限；SGD lr=0.2/clip=0.1。
- **改进措施**：检测 2 rank CPU/Gloo FP32 ZeRO-0 AutoTP2 + gradient_clipping，第 2 步 backward 后对 rank1 参数注入 Inf，检查 grad_norm/skipped_steps/K-V 权重；修复 待定（#9392 open；issue 讨论非有限范数时显式报错或一致跳步的兼容性）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9392

## 损失计算

### TRN-0015 `low_precision_absorption_slingshot` 低精度浮点吸收使正确类梯度归零，引发 Slingshot loss spike

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 NUM.06

- **原因对象**：损失计算 / 通用 / 交叉熵梯度的低精度表示
- **原因行为**：高置信阶段正确类与其余 logit 之差超出浮点吸收阈值，正确类梯度被舍入为恰好 0 而错误类梯度仍非零，破坏类间梯度零和约束，形成分类器均值与特征均值指数增长的正反馈。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：训练进入高置信阶段后触发：完全吸收时出现周期性 Slingshot 式 loss spike；部分吸收时完全无可见 spike，但参数范数仍在持续疯长。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.06152

### TRN-0022 `gkd_jsd_mixed_precision_sign_flip` ms-swift GKD jsd_loss 混精输入致 loss 符号翻转

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-09-17 · 旧号 NUM.13

- **原因对象**：损失计算 / ms-swift / Megatron GKD 的 jsd_loss
- **原因行为**：jsd_loss 接受 student FP32 / teacher BF16 混精 logits，温度 scaling 前不统一提升精度，BF16 logits 进 log-softmax 时精度不足，使恒非负的 JSD 算出负值。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：无 crash、无 NaN；同输入仅把 loss 计算提到 FP32 得 +0.000509（与 FP64 参照吻合），原混精路径得 −0.000170，符号翻转、幅度错约 3×，日志只显示一个小负数 loss；gkd_logits_topk=64 稀疏化进一步放大敏感性。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10156；https://github.com/modelscope/ms-swift/pull/10102

### TRN-0044 `ddp_normalization_shrinks_aux_loss_grad_dp_factor` Megatron global aux loss 梯度被 DDP 缩小 DP 倍

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-19 · 旧号 PAR.16

- **原因对象**：损失计算 / megatron-lm / global-aux-loss 梯度归约
- **原因行为**：--global-aux-loss 把已全局归一化的 aux loss 梯度交给 DDP 归约，DDP 按 1/DP 平均；该梯度是各 rank 同份的标量损失梯度，应 SUM 却被 AVG。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash，loss 曲线无异常；DP=2 时 aux 梯度 norm 0.3794 vs 正确 0.7588。aux loss 有效系数随 DP 度缩小，负载均衡压力不足、专家分布漂向不均衡，DP 扩容即改变训练目标；Qwen3-Next Bridge recipe 走该路径。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452
- **关联**：var:aux_loss_normalization_domain

### TRN-0144 `chunked_ce_backward_inplace_overwrites_logits` ms-swift 分块 CE 反向就地覆写调用方 logits

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-15 · 旧号 KER.13

- **原因对象**：损失计算 / ms-swift / ChunkedCrossEntropyLoss
- **原因行为**：序列并行 ChunkedCrossEntropyLoss 为省显存把每个梯度 chunk 就地写进前向保存的 logits，并把该输入张量原样作为梯度返回，违反 autograd 保留 saved input 的契约。
- **影响对象**：数值结果（静默错误）
- **影响详情**：CELOSS_PARALLEL_SIZE>0 的 SP 训练中，单一 logits 消费者时静默跑通，但 backward 后调用方 logits 已被梯度覆写，后续依赖前向 logits 的计算拿到梯度值；复用前向图或带 aux loss 时 crash；单次 backward 梯度本身正确。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10129

### TRN-0145 `vocab_parallel_ce_label_smoothing_local_shard` 词表并行 CE 的 label smoothing 只算本地分片

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 KER.14

- **原因对象**：损失计算 / megatron-lm / vocab_parallel CE 平滑项
- **原因行为**：vocab_parallel_cross_entropy 的 label smoothing 尾项用 TP 本地分片宽度作 vocab_size、只在本地 shard 平均 log_probs，未归约就与完整 CE 基项相加。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：开启 label smoothing 且 TP>1 时无 crash，各 TP rank 打出不同 loss、梯度带 0.1 量级误差，单卡与 TP>1 的 run 从第一步起不可比；per-rank loss 差异常被误当数值噪声或归约顺序。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/pull/7466；https://github.com/NVIDIA/Megatron-LM/issues/7464

### TRN-0146 `gathered_logits_fed_to_vocab_parallel_ce` Megatron 全词表 logits 被当作 TP 分片计算 CE

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 KER.15

- **原因对象**：损失计算 / megatron-lm / language_module 的 CE 调用
- **原因行为**：输出层 gather 出 TP replicated 全词表 logits 时，带 labels 的 loss 路径仍无条件调 vocab-parallel CE，把最后一维当本地词表分片求和归一；非 fused 路径无 assert。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：无 crash、能训，但 loss 恒偏高 log(TP)，梯度中 target 项消失；TP=2、logits [0,1,2,3]、label 3 时 loss 为 1.1333，正确值 0.4402。两个触发项都是公开模型选项，「loss 略高」易被归因为超参或数据。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452

### TRN-0164 `sft_aux_loss_scaled_by_worldsize_and_gas` trl SFT 的 MoE aux loss 被卡数与累积步双重放大

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-10-10 · 旧号 MOE.15

- **原因对象**：损失计算 / trl / SFTTrainer 的 aux loss 缩放
- **原因行为**：compute_loss 把微批级 aux loss 并入 token 归一的 CE 后再乘 num_processes：aux 项未除以卡数；用 num_items_in_batch 时又不除以累积步，跨微批被求和。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：无 crash；aux 项放大 num_processes × gas 倍，router 更新实测 1 GPU 为 4.94、2 GPU 为 9.88、2 GPU+gas2 为 19.76，修复后均为 4.94；aux 系数效果随并行配置漂移。DPO/KTO 不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7570
- **关联**：var:TRN-0044

### TRN-0172 `gkd_mean_of_means_token_reweighting` ms-swift GKD 损失取均值的均值，token 权重随长度偏移

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-09-10 · 旧号 LOSS.08

- **原因对象**：损失计算 / ms-swift / Megatron GKD loss 归约
- **原因行为**：GKD loss_func 先在每个微批内除以自身有效 token 数，scheduler 再对各微批等权平均，且 calculate_per_token_loss 默认 False，token 梯度权重随所在微批长度变化。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash/NaN，蒸馏 loss 正常下降；micro_batch_size=1 时 10 与 1000 token 回复的 per-token 权重差 100×，训练被短回复支配；改全局 token 归一后 loss 0.499→0.396、grad norm 42.77→25.21。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10076

### TRN-0173 `dapo_family_gas_double_scaling` ms-swift DAPO 族 loss 在梯度累积下被二次除以 G

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-13 · 旧号 LOSS.09

- **原因对象**：损失计算 / ms-swift / GRPO dapo 族 loss 归一化
- **原因行为**：dapo/cispo/fipo loss 已按整个梯度累积窗口的 completion token 数归一，Trainer.training_step 在 backward 前又除以梯度累积步数且无补偿，形成二次缩放。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：loss_type=dapo 且梯度累积步数 G>1 时 loss 与梯度被缩小 G 倍（G=4 时更新量为 G=1 的 1/4），有效学习率随 G 漂移、日志 loss 也被除以 G；无 crash、无 NaN。grpo/bnpo/dr_grpo 不受影响。
- **改进措施**：检测 待定；修复 修复 PR #10116（merged 2026-09-15，issue 2026-09-28 closed completed）：撤销 DAPO/CISPO/FIPO loss 在梯度累积下的额外缩放
- **来源**：https://github.com/modelscope/ms-swift/issues/10117
- **关联**：var:TRN-0172

### TRN-0174 `cp_local_loss_means_averaged` Megatron CP 下默认 loss 按分片本地均值再平均致梯度方向偏

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 LOSS.10

- **原因对象**：损失计算 / megatron-lm / CP-local loss 均值归一
- **原因行为**：默认 calculate_per_token_loss=False 时，每个 CP rank 把 masked loss 和除以本 rank 有效 token 数，DDP 再跨 DP×CP 平均梯度，得到均值的均值而非全局均值。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：各 CP 分片有效 token 数不等时触发（--eod-mask-loss、任意 loss masking），梯度方向而非仅尺度改变（repro 梯度与参照明显不同），优化目标系统性偏离全局均值；无 crash、无 NaN。开启 per-token loss 时不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/pull/7513

### TRN-0175 `mtp_per_token_loss_local_token_ratio` Megatron MTP loss 用 rank 本地 token 比率缩放

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 LOSS.11

- **原因对象**：损失计算 / megatron-lm / MTP loss token 比率缩放
- **原因行为**：MTP 路径把每个 MTP loss 乘 original_num_tokens/num_tokens_safe，两个计数都取 rank 本地值；该非线性比率先作用于 loss，后续全局归一无法还原。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：MTP + calculate_per_token_loss=True 且各 DP/CP rank 有效 token 数不均时，MTP 梯度被本地比率加权（repro 4.67 vs 参照 4.0），MTP 损失权重随 rank 分布漂移，多卡与单卡 run 不可比；无 crash、无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452

### TRN-0176 `dsv4_indexer_aux_loss_path_grad_none` torchtitan DSV4 indexer 辅助 loss 缺失致投影无梯度

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-26 · 旧号 LOSS.12

- **原因对象**：损失计算 / torchtitan / DSV4 indexer 辅助 loss 未接入；模型定义 / torchtitan / Indexer.select 只返回整数索引
- **原因行为**：indexer 辅助 loss 被临时移除（TODO），Indexer.select() 只返回不带梯度的整数 top-k 索引，idx_q/idx_k/idx_w 投影从主 attention loss 拿不到梯度。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：torchtitan main 上训练 DeepSeek V4 时，三个投影 grad 全为 None、整个训练期停在初始化值，稀疏注意力选 token 的质量从不改进；训练曲线正常、无 crash 无 warning，损害不体现在 loss 上。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/4802；https://github.com/pytorch/torchtitan/pull/4835

### TRN-0185 `dpo_len_norm_denominator_unscored_token` trl DPO 长度归一化分母多计一个 token

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-08-24 · 旧号 SFT.08

- **原因对象**：损失计算 / trl / DPO 长度归一化分母掩码
- **原因行为**：_compute_loss 的 ipo/sigmoid_norm 分支中，token logprob 用移位掩码 completion_mask[..., 1:]，序列得分却除以未移位的 completion_mask.sum()。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：序列首位恰为 completion token（keep_end 截掉整个 prompt 或空 prompt）时分母多计 1 个 token，loss 与梯度系统性偏移（复现 ipo loss 0.0278 vs 正确 0）；常规非空 prompt 不受影响，短测全绿。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6879；https://github.com/huggingface/trl/issues/9001

### TRN-0191 `padding_free_ld_prefix_uses_physical_segment_length` ms-swift padding-free LD-DPO 按物理段长取共享前缀

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-09-13 · 旧号 SFT.14

- **原因对象**：损失计算 / ms-swift / padding-free LD-DPO 前缀长度
- **原因行为**：padding-free LD-DPO 用 logits_to_keep 产出的物理 packed 段长确定共享 completion 前缀长度，而非有效 completion token 计数，prompt/masked 位可挤进该前缀。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：label-discount 权重落在错误 token 集上：实测 ld_alpha=0 时 chosen 分数计入 3 个而非 2 个 response token（多出的是 prompt 位），训出的偏好边界偏移；有无 logits_to_keep 均错位，无 crash。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/10072
- **关联**：var:TRN-0185

### TRN-0192 `explicit_loss_type_path_drops_token_weights` ms-swift 显式 CE loss_type 丢弃 token 权重

`故障` · `active` · `sft` · `verified` · `var` · 发现 2026-09-13 · 旧号 SFT.15

- **原因对象**：损失计算 / ms-swift / CustomCrossEntropyLoss
- **原因行为**：Seq2SeqTrainer 把 token weights 传给 CustomCrossEntropyLoss，但回调重算 CE 时丢弃 weights，loss_scale 未在 reduce 前作用于 per-token loss。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：显式 --loss_type cross_entropy 时用户配置的 token 权重（如 last_round、工具位降权）不生效，按均匀权重训练，零权重 token 也计入 loss 与梯度；默认 trainer 路径正常。静默、无报错。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/10100
- **关联**：var:loss_scale_reweights_rounds

### TRN-0205 `seq_mean_token_length_bias` 先序列内 token 平均的 loss 归约压小长序列梯度

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-17 · 旧号 RL-ADV.03

- **原因对象**：损失计算 / 通用 / GRPO 策略 loss 的 token 归约
- **原因行为**：每条序列先对 token 取平均再进组聚合，而非按全局 token 数归一
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：长序列中每个 token 的梯度贡献被压小，形成与长度相关的偏置，与 RL-RWD.02 同族但落在 loss 归约而非奖励设计
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：DAPO；
- **关联**：var:TRN-0195

### TRN-0217 `stale_loss_copy_silently_drops_config` trl 变体 trainer 的 loss 副本漂移致配置静默失效

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-20 · 旧号 RL-KL.04

- **原因对象**：损失计算 / trl / _compute_loss 副本与 Liger
- **原因行为**：GSPO-token/GMPO 等复制粘贴的 _compute_loss 与主实现漂移，GRPO 的 Liger 路径又绕过 _compute_loss，新增正则项/开关在这些路径上没有对应代码
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：配置通过校验、resolved config 正确，但 KL 偏置校正、OPSM、entropy bonus、router aux loss 静默 no-op；Liger 路径下改 coef 后 loss bit 级不变，MoE 默认配置即中招
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6807；https://github.com/huggingface/trl/issues/6808；https://github.com/huggingface/trl/issues/7009；https://github.com/huggingface/trl/pull/7038；https://github.com/huggingface/trl/pull/7062；https://github.com/huggingface/trl/issues/7270
- **关联**：var:TRN-0055

### TRN-0307 `mindformers_per_token_loss_degenerate_to_per_microbatch` mindformers per-token loss 等价退化

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-10-17

- **原因对象**：损失计算 / cann / _extract_model_loss 归一
- **原因行为**：崩溃修复把 (numerator, denominator) 当场相除还原标量 loss，数值与开关关闭完全等价：每个 micro-batch 仍按自身 token 数归一，per-token 语义丢失
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：mindformers pynative（!8656 已入 r2.1.0-beta1、!8655 master open）开 calculate_per_token_loss 后 loss 行为与关闭完全等价、随 micro 分组/dp 切法变化，全局 per-token 归一未发生
- **改进措施**：检测 改变 micro-batch 大小/dp 切分对比 loss 是否漂移（等价退化即暴露）；8 卡对拍静态图基线（开关两态各自对基线偏差一致才中性）；修复 修复 MR !8875（open，Fixes #2509）：micro-batch 累加未归一 token-loss 与 token 数、每优化器步全局归约 (numerator, denominator) 后按平均 token 数缩放梯度（对齐 Megatron finalize_model_grads），MoE aux loss 接入配置、indexer loss 保持求和、MTP chunk 分支同语义；8 卡七组并行矩阵与静态图基线对拍中性。https://atomgit.com/mindspore/mindformers/merge_requests/8875
- **来源**：https://atomgit.com/mindspore/mindformers/merge_requests/8875
- **关联**：var:TRN-0175

### TRN-0334 `mindspeed_llm_dsv4_indexer_loss_coeff_microbatch_scale` DSv4 indexer 梯度漏乘 coeff 与 mbs 缩放

`故障` · `active` · `pretrain；sft` · `documented` · `var` · 发现 2026-10-20

- **原因对象**：损失计算 / mindspeed-llm / fused DSv4 indexer 梯度缩放
- **原因行为**：fused indexer loss 路径把 loss_coeff 只用于日志、未作用于反向梯度缩放，且未消费 MCore schedule 的 micro-batch loss scale，默认梯度缩放恒为 1.0。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：indexer-loss-coeff 从 1.0 调到 0.1 时日志 dsa_indexer_loss 降 10 倍而 gnorm 不变，只有设 0.0 才关分支；num_microbatches=8 时 fused indexer 辅助梯度约大 8 倍，主辅 loss 配比失衡。
- **改进措施**：检测 改 indexer-loss-coeff 后同时看 dsa_indexer_loss 与 gnorm：日志 loss 变而 gnorm 不变即为未生效；再把 fused 与非 fused 路径的 indexer 梯度逐元素对比。；修复 修复 PR https://gitcode.com/Ascend/MindSpeed-LLM/pull/4993 ：indexer_scale = grad_scale * loss_coeff / num_seqs，并让 SparseFlashMlaWithIndexerLossFunction 读取与未融合路径一致的 loss_scale/num_microbatches（状态未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1818；https://gitcode.com/Ascend/MindSpeed-LLM/pull/4993
- **关联**：var:TRN-0164

### TRN-0353 `msllm_mtp_loss_num_tokens_zero_nan` MTP num_tokens 为 0 致 mtp_1 loss 成 NaN

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：损失计算 / mindspeed-llm / MTP loss tracker
- **原因行为**：multi_token_prediction.py 用 sum(mtp_loss)/num_tokens 存 loss tracker，num_tokens 为 0 时结果成 NaN 被静默写进 tracker。
- **影响对象**：指标/日志；训练信号（静默错误）
- **影响详情**：glm5.2 SFT 开 --mtp-num-layers 1 后日志只剩 lm loss 与 global_load_balancing_loss，mtp_1 loss 字段整个消失（值为 NaN）；主 loss 看起来正常，MTP 层是否在学无法从日志判断。
- **改进措施**：检测 检查日志是否打印 mtp_1 loss；或直接在 MTPLossLoggingHelper.save_loss_to_tracker 入口断言 num_tokens>0；修复 issue #1841（closed）只指出 num_tokens=0 这一处，正文未附修复 PR，未核实
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1841

### TRN-0451 `verl_logprob_margin_fp32_rounds_to_zero` verl 确信标签 logprob 与梯度 fp32 舍入到 0

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：损失计算 / verl / logprobs_from_logits
- **原因行为**：logp_t=z_t-logsumexp(z) 把标签自身 exp(0)=1 计入和式：margin 超 ~16.6 后 fp32 的 1+exp(-m) 舍入为 1，logprob 与标签梯度变精确 0，其余梯度保留。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：30.0 margin 下 logprob=0、label_grad=0、other_grads_sum=-2.994e-09（fp64 参考 -2.994e-09）；bf16 分支 margin~5.5 即触发；Triton fused linear CE 同病。
- **改进措施**：检测 大 margin 标签（如 30.0）单元对拍 fp64；检查梯度逐元素和是否为零。；修复 待定（issue open，未见修复 PR）。
- **来源**：https://github.com/verl-project/verl/issues/8376；https://github.com/verl-project/verl/issues/9087

### TRN-0466 `trl_gkd_onpolicy_dataset_token_denom` GKD on-policy 步按数据集 token 数归一化

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：损失计算 / trl / GKD loss 归一化口径
- **原因行为**：Trainer 在用生成 completion 替换 labels 前就从 dataset labels 数出 num_items_in_batch；JSD 和除以数据集 token 数，分母含已丢弃的参考答案 token。
- **影响对象**：训练信号（静默错误）
- **影响详情**：每个 on-policy/seq_kd 步的 loss 尺度取决于被扔掉的参考答案长度（默认 lmbda=0.5 约一半步受影响）；实测 num_items_in_batch=172 而生成 batch label token 远小。同仓 DistillationTrainer 已按生成侧重数。
- **改进措施**：检测 对照 DistillationTrainer 重数逻辑；打印 num_items_in_batch 与生成 batch label token 数；修复 待定（issue open）
- **来源**：https://github.com/huggingface/trl/issues/7924

### TRN-0511 `torchtitan_loss_parallel_confident_target_zero` torchtitan 并行 CE 确信标签 loss 梯度归零

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-29

- **原因对象**：损失计算 / torchtitan / 并行 CE 目标计入归约和
- **原因行为**：log_softmax 构造把目标自身 exp(0)=1 计入 all-reduce 求和：margin 超 ~16.6 后 fp32 和舍入为 1，per-token loss 与目标梯度成精确 0，非目标梯度保留。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：compute_logprobs 以 reduction=none 复用同一 Function，RL 中部分高确信 token 的 logprob 恒 0；TP>1 与 TP=1 的非 TP 路径（F.cross_entropy 未改）均含该舍入。
- **改进措施**：检测 高置信样本（margin>16.6）检查 per-token loss 是否精确 0、梯度是否和为零；修复 修复 PR https://github.com/pytorch/torchtitan/pull/5624 仍 open 未合入（2026-10-30 核对）
- **来源**：https://github.com/pytorch/torchtitan/issues/5623；https://github.com/pytorch/torchtitan/pull/5624
- **关联**：var:TRN-0451

### TRN-0547 `deepspeed_opsd_jsd_lowprec_mask_count_loss_zero` DeepSpeed OPSD JSD 低精 logits 掩码计数错

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：损失计算 / deepspeed / generalized_jsd_loss 掩码计数
- **原因行为**：OPSD JSD loss 把 response mask cast 成 logits dtype 再 sum：bf16 舍入 >256 计数（97992→97792），fp16 溢出 int64 max，loss 归 0
- **影响对象**：训练信号（静默错误）
- **影响详情**：bf16 下有效 token 计数被舍入（97992→97792），loss 归一化分母错；fp16 下计数溢出为 int64 max，JSD loss 归 0，蒸馏信号静默消失而训练照常跑完；新增 bf16/fp16 用例修前失败、修后 22 通过（CPU，未覆盖 GPU/ZeRO）
- **改进措施**：检测 对 bf16/fp16 logits 的 loss 路径断言 mask 计数与 int64 参考一致；监控 loss 是否异常趋 0；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8947（open，mask 以 int64 计数、逐 token JSD 至少 float32 求和，未合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8947

### TRN-0590 `swift_eval_loss_divided_by_accumulation` swift 评估 loss 被训练累积窗口相除

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：损失计算 / ms-swift / Trainer 评估路径
- **原因行为**：Trainer/RerankerTrainer/ScoringTrainer 的评估 loss 也被训练梯度累积窗口相除；num_items_in_batch 不能区分训练/评估调用，应仅对 training mode 施加缩放
- **影响对象**：训练信号；指标/日志（静默错误）
- **影响详情**：accumulation=8 时评估分类 loss 0.693147→0.086643；评估跟在完整/部分训练窗口后时除数变化，可反向影响 checkpoint 选择
- **改进措施**：检测 固定权重下比较 accumulation=1 与 8 的评估 loss 是否一致；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10487（open，未合入）：仅对 training mode 的模型施加累积缩放，附 CPU 复现与 36 项回归（原实现 9 项预期失败）（未核实合入）
- **来源**：https://github.com/modelscope/ms-swift/pull/10487

### TRN-0684 `verl_bf16_topk_tail_kl_gradient_flip` verl bf16 top-k tail-KL 梯度方向反转

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-09

- **原因对象**：损失计算 / verl / forward_kl_topk_tail 精度
- **原因行为**：use_chunked_topk=True 且 BF16 logits 时，被选 logprob 舍回 BF16 使被选集质量超 1（0.9999→1.0017），student tail 质量为负，tail clamp 删掉梯度甚至反号
- **影响对象**：梯度（静默错误）
- **影响详情**：梯度方向反转：CPU 对 FP64 参照的梯度余弦 -0.9999976；蒸馏/RL 的 KL 项推向错误方向
- **改进措施**：检测 BF16 下对 tail-KL 梯度与 FP64 参照比余弦；logits 接近均匀时重点检查；修复 修复 PR https://github.com/verl-project/verl/pull/8548（open，未发布）：被选 logprob 保 FP32（chunked helper 可选输出 dtype；非 chunked 路径显式 FP32 log_softmax）
- **来源**：https://github.com/verl-project/verl/pull/8548

### TRN-0688 `swift_label_smoothing_ga_renormalize` swift label smoothing 梯度累积下未按 token 归一

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：损失计算 / ms-swift / LabelSmoother 均值归一
- **原因行为**：label_smoothing_factor>0 时 Seq2SeqTrainer 对每个 microbatch 返回 mean 而不是 token 归一，transformers 跳过 fallback 累积除法
- **影响对象**：训练信号（静默错误）
- **影响详情**：同一有效 batch 拆不同 microbatch 划分 loss/梯度不同；不同 response 长度样本相对权重错
- **改进措施**：检测 同 batch 两种 microbatch 划分对拍 loss/梯度；不等长样本权重检查；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10532（open，未发布）：用本地有效 token 数与 num_items_in_batch 归一化平滑均值
- **来源**：https://github.com/modelscope/ms-swift/pull/10532
- **关联**：var:TRN-0173

### TRN-0701 `trl_dpo_sft_loss_grad_accum_split` DPO SFT loss 权重随梯度累积划分变化

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：损失计算 / trl / DPOTrainer SFT 辅助 loss 聚合
- **原因行为**：DPOTrainer 的 SFT 辅助 loss 对不等长 chosen 按微批聚合，同一有效 batch 换梯度累积划分产生不同梯度
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：batch_size=2×accum=1 与 batch_size=1×accum=2 一步梯度不同；含 SFC/MPO 配方受影响
- **改进措施**：检测 固定有效 batch 改累积划分捕获梯度对比（on_pre_optimizer_step）；不等长 completion 专项；修复 待定（issue open 2026-11-08，含 pinned tiny 模型六组单步 CPU 对照脚本，未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8176；https://github.com/huggingface/trl/issues/9207
- **关联**：var:TRN-0173

### TRN-0706 `megatron_masked_loss_cp_microbatch_domain` masked/MTP loss 按本域归一随划分漂移

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：损失计算 / megatron-lm / CP/微批 token 归一
- **原因行为**：3806ec2754 删掉跨 CP 的 loss/token all-reduce 后各 CP rank 用本地有效 token 数除 masked loss；MTP loss 按微批 valid 比例 re-weight 再除全局分母
- **影响对象**：梯度；训练信号（静默错误）
- **影响详情**：CP ranks 有效 token 数不同（mask/padding/--eod-mask-loss）时优化的是 CP 局部均值之均值，CP=1 与 CP=2 同数据梯度方向不同；MTP token 有效权重随微批/DP 划分变化
- **改进措施**：检测 同数据 CP=1/CP=2 梯度对拍；packed/masked 序列下改微批划分对比 MTP 梯度；修复 #9048（closed 2026-11-06）：forward_step_calc_loss 对 CP 组求和 count、loss 乘 CP size（与 #7513 同改、冲突关系未核实）；#8997（closed 2026-11-04）：opt-in --mtp-normalize-loss-by-main-tokens（默认关）
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/9048；https://github.com/NVIDIA/Megatron-LM/pull/8997
- **关联**：var:TRN-0173

### TRN-0730 `ce_loss_ignoreindex_int32_truncation` CE loss ignoreIndex 截断误吞合法 target

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：损失计算 / cann / cross_entropy_loss 路径
- **原因行为**：arch35 FullLoad 与 BigC 路径把 ignoreIndex 按 int32 截断后与 target 比较，超 int32 范围的合法配置值回绕撞上真实类索引。
- **影响对象**：训练信号（静默错误）
- **影响详情**：大词表/字节级词表场景 ignoreIndex 取超 int32 值时被截断，被截断值恰为某真实类索引的话该类全部样本被静默当作 ignore 从 loss 与梯度中剔除。
- **改进措施**：检测 ignoreIndex 配置超 int32 的用例做 loss 与逐类梯度贡献对账；FullLoad/BigC + int32/int64 target 回归；修复 修复 PR https://gitcode.com/cann/ops-nn/merge_requests/14223（open）：FullLoad 对 int64 target 用 64 位比较、int32 加超范围保护并在 Gather 前屏蔽；BigC 用 int64 保存 ignoreIndex；新增回归用例，未执行上板 ST；未发布
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/14223

### TRN-0762 `deepspeed_tiled_fused_logits_loss_head_grad_scaling` TiledFusedLogitsLoss 忽略外部 loss 缩放致头梯度偏大

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：损失计算 / deepspeed / TiledFusedLogitsLoss
- **原因行为**：前向用 sum 归约，反向对 LM-head 梯度按 tile 求和但未乘外部归一化系数，head 梯度被放大有效 token 数倍。
- **影响对象**：梯度（静默错误）
- **影响详情**：output_reduction=sum 后除以有效 token 数 11：loss 误差 0、hidden grad 误差 1e-17，但 head.weight.grad 范数比 11.0，20/20 元素不符；CPU FP64 可复现。
- **改进措施**：检测 对 loss 归一化/加权后的 head.weight.grad 与单卡参考梯度逐元素对拍。；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/9096（open，未合入）：把外部 loss 缩放一并作用到 LM-head 梯度；2026-11-17 回访新增
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9087；https://github.com/deepspeedai/DeepSpeed/pull/9096

### TRN-0799 `mindformers_moe_aux_loss_tp_grad_scaling_overdivide` aux-loss 反传多除 tp·cp 致 router 梯度偏小

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：损失计算 / mindspore / MoE aux-loss 反传缩放
- **原因行为**：MoE aux-loss 反传缩放取 main_loss_sense=1/(dp·tp·cp·accum)，对 replicated 的 router 权重梯度又除一次 tp·cp，aux 贡献被抹掉约 96%（0.234→0.0095）
- **影响对象**：梯度；训练信号（质量退化）
- **影响详情**：PyNative+TP≥4+MoE aux-loss≠0，纯并行重排（同一份权重重分片）即触发：loss 相对单卡系统性偏高、随步数累积且与 TP 度无关（tp4≈tp8，tp2≈0），sign_z 单边偏置，强制 fp32 后偏置不变；router.weight 梯度 tp4/tp1≈0.49
- **改进措施**：检测 同权重 tp1 与 tp≥4 对比逐权重梯度 |·| 之和（或看 sign_z 单边性）；用 moe_aux_loss_coeff=0 二分 aux 对 router 梯度的贡献；修复 issue 提出三种改法（aux 反传缩放只按 dp 平均不除 tp·cp、seq_aux_loss 改全局 token 归一并对 tp_cp_group 做 AllReduce、改后重跑 tp1/4/8 验证 sign_z→0），均待评审；无关联 PR 链接（issue 已关闭，未核实）
- **来源**：https://gitcode.com/mindspore/mindformers/issues/2362；https://gitcode.com/mindspore/mindformers/issues/2358

### TRN-0834 `trl_dpo_alpha_divergence_mirrored_convention` DPO alpha_divergence 实现镜像 α 约定

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-29

- **原因对象**：损失计算 / trl / DPOTrainer f-divergence
- **原因行为**：alpha_divergence 分支用 f'(u)=(u^(α-1)-1)/(α-1)，论文/配置说明是 f'(u)=(1-u^-α)/α；代码在 α 处的值等于论文 1-α 处。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：f_divergence_type='alpha_divergence' 且 α≠0.5 时实际优化镜像散度（α=0.3 等价论文 0.7，α=1 退化为 reverse KL）；默认 0.5 两式相同、不受影响，无报错。
- **改进措施**：检测 用 tiny policy 移动后按论文 Table 1 的 f'(u)=(1-u^-α)/α 从 logged rewards 重算 -logσ(β(Δf'))，与 trainer.eval_loss 对拍 α=0.3/0.7/1.0。；修复 待定（issue 给出复现脚本与论文公式对照，截至 2026-11-29 未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8647

### TRN-0848 `bco_pair_missing_reward_shift` bco_pair 丢失 BCO/MPO 的 reward 滑动均值偏移

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-02

- **原因对象**：损失计算 / trl / DPOTrainer bco_pair
- **原因行为**：bco_pair 直接用 beta*logratio 作 chosen/rejected reward，未从每个 reward 减去奖励滑动均值 delta；两项独立 BCE 不具平移不变性
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：tiny Qwen2 高 lr 后 eval_loss 1.50169=无偏移 BCE（带偏移 1.49954，论文式 0.80942）；两 reward 同加 1 时 loss 1.5017→1.7836
- **改进措施**：检测 待定；修复 待定（issue 建议恢复 #3906 删除的 RunningMoments delta，未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8720

### TRN-0868 `msswift_hybrid_mtp_missing_loss_mask_grad_pollution` HybridModel MTP 漏传 loss_mask 污染梯度

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-12-05

- **原因对象**：损失计算 / ms-swift / Megatron SFT MTP 掩码
- **原因行为**：forward_step 不传 loss_mask；HybridModel 把 None 交给 process_mtp_loss 默认 ones_like，labels==-100 的掩码 token 也参与 MTP loss/反向。
- **影响对象**：训练信号；梯度；模型权重（质量退化）
- **影响详情**：GLM-5.3-Flash LoRA SFT 631 步：mtp_1_loss 34 步内涨 303% 并停在 2.5×，grad_norm 早峰 2.94，主 loss 卡 0.72–0.74，Layer45(MTP) LoRA 权重增量最大（mean 2.35/max 4.00）。
- **改进措施**：检测 单独检查 MTP loss 在 labels==-100 位置是否贡献 loss/梯度；对比 HybridModel 与 GPTModel 的 loss_mask 传递路径；监控 mtp_loss 与主 loss 比例。；修复 PR https://github.com/modelscope/ms-swift/pull/10687 （merged 2026-12-04）：为 MTP 传递 loss_mask，并修正 per-token MTP loss 日志缩放
- **来源**：https://github.com/modelscope/ms-swift/issues/10686；https://github.com/modelscope/ms-swift/pull/10687

### TRN-0873 `msswift_grpo_real_loss_invalid_group_denominator` ms-swift GRPO REAL loss 分母计无效组

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-06

- **原因对象**：损失计算 / ms-swift / grpo_trainer real loss
- **原因行为**：loss_type='real' 先用 valid_mask 过滤掉全对/全错组，分母却仍用 group_rewards.size(0) 的总组数，无效组不贡献分子但继续占分母。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：混合 batch 中有效组比例变化时，loss 与梯度被静默乘 n_valid/n_total（2 有效/4 组实测 0.5 倍），等效学习率随 batch 组成漂移；无报错、无 NaN。
- **改进措施**：检测 构造含全对/全错组的 batch，比较 loss_type='real' 的 loss 与 valid_mask.sum() 归一化的参考值；监控有效组比例与 loss 量级的联动。；修复 待定（issue open 2026-12-05；建议分母改为 valid_mask.sum().clamp(min=1)，作者指出竞争 refactor PR #10683 仍用总组数）
- **来源**：https://github.com/modelscope/ms-swift/issues/10688

### TRN-0881 `opsnn_kl_div_loss_grad_broadcast_scaling` kl_div_loss_grad 广播时 mean 缩放取错 shape

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：损失计算 / cann / kl_div_loss_grad tiling
- **原因行为**：reduction=mean/batchmean 的除数按 input(self) shape 计算而非 broadcast 后输出 shape；self 被 target 放大时梯度缩放系数偏大
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：self 与 target 广播后，KL 反向梯度按 self 元素数而非输出元素数归一，短 self 场景梯度被放大；正向 loss 正常、无报错
- **改进措施**：检测 构造 self broadcast 到 target 的 KLDivLoss(reduction='mean'/'batchmean')，与 fp64 手算梯度对拍；检查 out=broadcast(self,target)；修复 修复 MR !18293（open，2026-12-02）：缩放系数改按输出 y shape，输出契约改为 broadcast(self,target)，UT 108/108
- **来源**：https://gitcode.com/cann/ops-nn/merge_requests/18293

### TRN-0883 `verl_triton_lce_ignore_index_uninit` verl Triton LCE 对 -100 读未初始化并产生伪梯度

`故障` · `active` · `rl；sft` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：损失计算 / verl / linear CE triton 后端
- **原因行为**：triton 后端不把 labels<0 并入 mask；_logprobs 用 empty 分配且掩码位置从不写入，_store_selected_logprobs 无条件 load，反向对 -100 注入 probs 梯度
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：labels=-100 时：sum/mean loss 可能 NaN 或看似有限；reduction='none' 时 logprob 为 -lse 或未初始化垃圾，2D labels 下可写入 -lse；反向仍注入非零梯度，实测 hidden.grad norm 30.7。
- **改进措施**：检测 对含 -100 的 labels 用 triton 后端与 liger/F.cross_entropy 对拍 logprob 与梯度；出参预填 poison 内存检测未写位置；修复 待定（issue open，2026-12-06；liger 后端已正确传 ignore_index=-100，triton 后端尚未修）
- **来源**：https://github.com/verl-project/verl/issues/9064

### TRN-0912 `openrlhf_kl_entropy_ignore_loss_agg_mode` OpenRLHF KL/entropy 未跟随 loss_agg_mode 聚合

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：损失计算 / openrlhf / ppo_actor 损失聚合
- **原因行为**：PolicyLoss 按 loss_agg_mode 传 token_level_loss，KL/entropy 的 aggregate_loss 未传该参数、默认 token-mean；两项仍按 token 加权。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：PPO/GRPO 中 --actor.loss_agg_mode=seq-mean-token-mean 且开启 KL 或 entropy loss、batch 响应长度不一时，长响应 KL/entropy 权重约按长度放大、短响应少正则；loss 曲线、KL 指标正常，只有拆开每项权重才发现
- **改进措施**：检测 固定两条不同长度响应，比较 policy/KL/entropy 三项的每响应梯度权重；断言三项都遵循同一个 loss_agg_mode。；修复 issue 给出改法：两处 aggregate_loss 传入 token_level_loss=self.args.actor.loss_agg_mode == 'token-mean'；未核实 PR/合入状态（issue open）。
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1475

### TRN-0937 `megatron_vocab_parallel_kl_zero_times_neg_inf_nan` vocab_parallel_kl_div 遇 -inf 出 NaN

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：损失计算 / megatron-lm / mtp_kl_loss._local_kl
- **原因行为**：p=exp(log_p) 后算 p*log_p；log_p 为 -inf 时 p=0，0*(-inf) 产生 NaN；两项熵相减 (p*log_p)-(p*log_q) 在分布接近时发生大数抵消，且做两次归约。
- **影响对象**：训练信号；梯度（数值异常）
- **影响详情**：teacher/student 任一词表项为 -inf 时 KL 全为 NaN；TP>1 时单个 rank 的 padding 词表项即可经 all_reduce 污染所有 rank。H200 fp32/bf16 复现：4×2×128 全 NaN。
- **改进措施**：检测 构造 padded_vocab_size > orig_vocab_size 或带 -inf mask 的 teacher/student logits 跑 vocab_parallel_kl_div，检查 NaN；TP>1 时逐 rank 查 NaN 来源。；修复 上游建议改为 torch.where(p==0, 0.0, p*(log_p-log_q)).sum(-1)，用一次归约并保留 p>0 的 +inf；issue open，未见 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10540

### TRN-0949 `trl_sdpo_dapo_local_microbatch_norm` SDPO dapo 归一化退化为 bnpo

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-15

- **原因对象**：损失计算 / trl / SDPOTrainer dapo
- **原因行为**：SDPOTrainer 的 dapo 分支与 bnpo 使用同一表达式，按当前进程 micro-batch 的 completion_mask 总数归一，忽略 num_items_in_batch 与跨进程/梯度累积窗口 token 数。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：gradient_accumulation_steps=2、变长 completion 时，SDPO dapo 的 loss/grad_norm 与 bnpo 完全一致、与 GRPO dapo 不同；文档承诺的全局 token 归一未生效，长回答被过度加权/短回答被压。
- **改进措施**：检测 对比 SDPOTrainer dapo/bnpo 与 GRPOTrainer dapo 在 GA>1、变长 completion 下的 loss/grad_norm；检查 compute_loss 是否使用 num_items_in_batch。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/8967
- **关联**：var:TRN-0173

### TRN-0953 `ms_swift_megatron_dpo_packing_pair_weights` ms-swift Megatron DPO packing 权重不均

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：损失计算 / ms-swift / Megatron DPO loss_func
- **原因行为**：loss_func 对 packed 序列内所有 pair 的 DPO loss 取 mean，Megatron 再按 num_microbatches 平均，pack 内 N 对各得 1/(N*num_microbatches)。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：48 长对+720 短对、max_length 4096、packing true：28 个 pack 内 20–73 对，长对占 6.2% 却拿 8.6% 梯度权重（1.4× 短对）；rpo_alpha NLL 也按整包 token 平均。无报错，长短样本权重依赖分箱结果。
- **改进措施**：检测 packed DPO 数据统计每 pair 梯度权重是否等权；对比 loss_func mean 与按 pair 总数归一；用偏斜长短偏好集检查每对等效学习率。；修复 issue 作者称已有修复（sum of pair losses / average pairs per pack，基于 PackingDataset.packed_idx）并将开 PR；未见 PR（open，2026-12-14）
- **来源**：https://github.com/modelscope/ms-swift/issues/10795

### TRN-1035 `trl_fused_lm_head_dory_per_token_logit_scale` TRL fused LM head 丢 Dory logit 缩放

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-12-18

- **原因对象**：损失计算 / trl / add_fused_lm_head 融合头
- **原因行为**：fused head 直传 lm_head.weight/bias，只读 config 标量 logit_scale；Dory 逐 token logit_scale 被跳过，继承 nn.Linear 又躲过 isinstance。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：Dory1.0-4B 实测：模型自身 loss 1.866，SFTTrainer 默认 fused head loss 11.562≈log(vocab)=11.784，lm_head.logit_scale.grad 为 None；逐行 scale 中位 114，融合路径只看到近余弦 logit。
- **改进措施**：检测 对 lm_head 自定义 forward 的模型（如 Dory）比较 SFTTrainer 默认 fused loss 与 model(input_ids, labels).loss；检查 lm_head.logit_scale 是否有梯度。；修复 待定（#9111 open，2026-12-17；报告者建议用模型自身 lm_head.forward 或拒绝自定义 head，或把 per-row scale 折入 weight）
- **来源**：https://github.com/huggingface/trl/issues/9111
- **关联**：var:TRN-0514

### TRN-1181 `msswift_seq2seq_eval_loss_scaled_by_num_processes` ms-swift Seq2SeqTrainer 评测loss放大进程数倍

`故障` · `pending_audit` · `sft` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：损失计算 / ms-swift / Seq2SeqTrainer
- **原因行为**：num_items_in_batch=None 时原地改成局部 token 数，触发末尾分支乘 num_processes；SP=1 时 loss 已按本地 token 平均，eval loss 被放大 N 倍。
- **影响对象**：训练信号；指标/日志；训练轨迹（静默错误）
- **影响详情**：多卡;average_tokens_across_devices=True、model_accepts_loss_kwargs=True;label_smoother空;loss_scale/dft/channel开;评测num_items_in_batch=None时loss×进程数,选错/早停
- **改进措施**：检测 多卡 eval 调 Seq2SeqTrainer.compute_loss(..., num_items_in_batch=None)，与单卡/手动计算本地平均 loss 比较；覆盖 average_tokens_across_devices=True/False、SP=1/>1 与 loss_scale 开启，检查是否出现 N 倍放大。；修复 待定（#10921 open，2026-12-25；建议保留 num_items_in_batch=None 并用独立 denom，SP>1 时按 sp_group all_reduce；未见修复 PR/发布）
- **来源**：https://github.com/modelscope/ms-swift/issues/10921

## MoE路由

### TRN-0017 `bf16_token_count_rounding_flips_bias_sign` BF16 token 计数舍入翻转 MoE 路由 bias 更新方向

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 NUM.08

- **原因对象**：MoE路由 / megatron-lm / router token 计数 buffer
- **原因行为**：aux-loss-free router 的 token 计数注册为浮点 buffer，被 Float16Module 转成 BF16 后累积并跨 rank 归约；计数约 40K 时 spacing=256，专家间小差异被舍入抹掉或翻转。
- **影响对象**：模型权重；训练轨迹（不可复现）
- **影响详情**：无 NaN、无 crash、loss 正常；bias 更新方向 sign(avg−count) 在两次合法运行间相反（W64 实测 −1 vs +1），router bias 沿错误方向更新、训练轨迹分叉，且随归约树/拓扑变化不可复现，eager-vs-eager 也复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7081

### TRN-0150 `router_entropy_collapse` MoE router 熵塌缩：token 涌向少数专家，其余专家饿死

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-08-17 · 旧号 MOE.01

- **原因对象**：MoE路由 / 通用 / router 负载均衡 aux loss 配置
- **原因行为**：负载均衡损失被关闭、系数过小或被错误的 aux 系数关掉时，router logits 锐化，token 集中到少数专家，其余专家得不到 token。
- **影响对象**：训练轨迹（质量退化）
- **影响详情**：无 NaN，总 loss 仍可下降（存活专家在过拟合），长跑后能力塌；本实验室 stability_monitor 观察到 per_token_entropy 从 ~4.0（64 专家近均匀）降到 <1.0，且早于 grad 爆炸。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：本实验室 `stability_monitor`：`per_token_entropy` 从 ~4.0（64 专家近均匀）掉到 <1.0，早于 grad 爆炸。

### TRN-0153 `dropless_capacity_silent_drop` 宣称 dropless 的 MoE 实现在容量约束下仍静默丢 token

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 MOE.04

- **原因对象**：MoE路由 / 待定 / dropless 路径的容量/对齐处理
- **原因行为**：宣称 dropless 的实现在容量或对齐约束下仍丢弃 token，或把溢出 token 静默改路由到其他专家，同时统计上报告 dropped=0。
- **影响对象**：隐状态；指标/日志（静默错误）
- **影响详情**：部分 token 的 MoE 输出近零或走错专家，loss 略噪、无报错；dropped 统计仍显示为 0，不可信。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：Megatron / DeepSpeed MoE 容量因子文献；

### TRN-0154 `expert_bias_buffer_dropped_on_replacement` DeepSpeed AutoEP 替换 MoE 模块时静默丢路由偏置

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 MOE.05

- **原因对象**：MoE路由 / deepspeed / AutoEP 模块替换的路由偏置迁移
- **原因行为**：AutoEP 迁移 e_score_correction_bias 时要求其为 nn.Parameter 且挂在 gate 下，而多数模型族存为 nn.Buffer 或挂在其他位置，两个判定缺陷叠加使偏置未被迁移。
- **影响对象**：模型权重；隐状态（静默错误）
- **影响详情**：无报错、无警告、loss 照降；替换后 top-k 选择偏置归零，专家选择退回未训练的均衡态，表现像换了一批专家。DeepSeek-V3 系 ckpt + ZeRO-3 + AutoEP 即触发，transformers 5.15.1 的 22 个模型族中 20 个中招。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8358

### TRN-0155 `expert_bias_hook_implicit_semantics_shift` torchtitan Qwen3 无条件注册均衡 hook，升级后轨迹分叉

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-02 · 旧号 MOE.06

- **原因对象**：MoE路由 / torchtitan / Qwen3 负载均衡 hook 注册
- **原因行为**：#3666 起 Qwen3 registry 无条件注册 aux-loss-free 负载均衡 hook，每步用累计计数更新持久 buffer expert_bias_E；该变更无独立开关，ckpt/配置也不记录更新模式。
- **影响对象**：训练轨迹；模型权重（静默错误）
- **影响详情**：同 ckpt、数据、seed 与确定性执行下，升级前后从 step 2 起 loss 分叉（235B 1000 步 MAE 0.042、最大差 0.129），grad_norm 首差在 step 19；无 crash、NaN 或日志差异，旧版本 run 无法复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/4394

### TRN-0157 `hash_router_aux_loss_optimizes_undispatched_route` Megatron hash 路由层 aux loss 优化未执行的路由

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-06 · 旧号 MOE.08

- **原因对象**：MoE路由 / megatron-lm / hash MoE 层的 aux loss 路由图
- **原因行为**：hash 路由 MoE 层按 tid2eid 表 dispatch，但开 aux loss 时 router 另从 learned logits 算一份 top-k 路由进 aux loss，优化的路由与执行的路由脱钩。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：无 crash、无 NaN；aux loss 数值正常下降，但 router logits 被训成纸面均衡，实际 token 分布不变，aux 梯度把 router 拉向与真实分配无关的方向。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7079

### TRN-0158 `load_balance_hook_scans_wrong_container` torchtitan 负载均衡 hook 漏掉 MTP MoE 层

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-06 · 旧号 MOE.09

- **原因对象**：MoE路由 / torchtitan / 负载均衡 hook 的层容器枚举
- **原因行为**：负载均衡 hook 只遍历 model.layers，而 DeepSeek MTP 块在 FSDP 后位于 model.mtp_layers，其 expert_bias_E/tokens_per_expert_E 从不上报、归约或更新。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：主干训练正常，MTP 专家的 aux-loss-free 偏置停在初值、跨 rank token 计数不归约；两 rank Gloo 复现中修复前 MTP bias 不动、counter 停在 [3,1]，修复后 bias 为 [-0.3,0.3]、counter 归零。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/4494
- **关联**：var:TRN-0155

### TRN-0160 `global_aux_loss_denominator_uses_current_microbatch` Megatron 全局 aux loss 分母误用当前微批 token 数

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-14 · 旧号 MOE.11

- **原因对象**：MoE路由 / megatron-lm / global aux loss 归一化分母
- **原因行为**：--global-aux-loss 下 expert 计数跨 microbatch 累积，但归一化分母取 ga_steps × 当前 microbatch 有效 token 数，累积分子配了瞬时分母。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：各 microbatch 有效 token 数不同时触发，物理等长 padding 会掩盖触发条件；同 12 token 下 balanced [4,4,4] 与 uneven [6,2,4] 的 router 梯度相对 L2 差 0.25（修复后 2.25e-7），无 crash、无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7213

### TRN-0161 `router_aux_loss_inplace_reduce_overwrites_token_count` Megatron MoE token 计数被就地归约覆写致 aux 梯度 ×TP

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 MOE.12

- **原因对象**：MoE路由 / megatron-lm / moe_utils 有效 token 计数
- **原因行为**：local_tokens_per_expert 被 TP 归约就地覆写为全局和，带 padding_mask 时据此推导的 local_num_tokens 也成全局值，被当作 valid_token_count 算 aux loss。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash、无 NaN；MoE aux loss + padding_mask + per-token loss + TP/CP>1 时 router 梯度恒放大 TP 或 CP 倍（TP=2 时 2.226 vs 1.113），负载均衡压力随并行度漂移，不同 TP 的 run 不可比。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7452；https://github.com/NVIDIA/Megatron-LM/pull/7481

### TRN-0162 `overdispersed_routing_importance_signal_collapse` 激进负载均衡致 MoE 路由过度分散，router 重要性信号塌缩

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-19 · 旧号 MOE.13

- **原因对象**：MoE路由 / 通用 / 负载均衡压力下的 router 概率
- **原因行为**：训练期 aux loss 把 token 分布推向近均匀时，router 概率在专家间失去区分度，不再能作为专家重要性信号。
- **影响对象**：训练轨迹；指标/日志（质量退化）
- **影响详情**：训练侧正常、无步级数值症状；gpt-oss-20B 专家剪枝中 perplexity 最低的配置数学推理最差，perplexity 与下游能力的关系反转；标准路由的 Mixtral-8x7B-Instruct 无此现象。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.04453

### TRN-0163 `aux_loss_coef_noop_without_router_logit_flag` trl SFTTrainer 靠可选字段判定 MoE，aux loss 静默失效

`故障` · `active` · `sft` · `documented` · `var` · 发现 2026-09-23 · 旧号 MOE.14

- **原因对象**：MoE路由 / trl / SFTTrainer 的 MoE 判定谓词
- **原因行为**：SFTTrainer 以 text_config 是否声明 output_router_logits 判定 MoE 并启用 aux loss，但该字段是可选声明，未声明的 MoE 架构被判为非 MoE，aux 系数不生效。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：无 crash、无警告，loss 曲线正常；transformers main 上 64 个 MoE config 有 30 个未声明（含 DeepSeek-V2/V3、GLM4-MoE、Qwen3-VL-MoE 等），这些架构的 SFT 负载均衡项从未生效，专家利用分布无约束漂移。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7222
- **关联**：var:TRN-0056

### TRN-0170 `router_backbone_update_coupling_spike` MoE 路由与主干同步更新放大 outlier 致 loss 尖峰

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-09-01 · 旧号 LOSS.06

- **原因对象**：MoE路由 / 通用 / router 与 backbone 的同步更新
- **原因行为**：router 与 backbone 同步更新形成正反馈：MoE 层 outlier 放大路由扰动，路由扰动又催生 outlier，恶性循环以 loss spike 爆发；路由功能本身正常。
- **影响对象**：训练轨迹；隐状态（质量退化）
- **影响详情**：反复出现 loss spike，且与 MoE 层 outlier 一致相关，常需 rollback，否则 derail run 或被迫用保守超参；无 crash。见于 DeepSeek-V4 1.6T/284B 预训练。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2606.19348；https://github.com/pytorch/torchtitan/issues/4349；https://github.com/pytorch/torchtitan/pull/4495

### TRN-0285 `moe_fused_topk_mapping_oob_and_overlapping_views` MoeFusedTopk 映射数异常越界读、重叠视图未拦截

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：MoE路由 / cann / moe_fused_topk 映射偏移与输出校验
- **原因行为**：开启专家映射时 kernel 以 mappingNum 原始值（无符号读取）作取模基数算映射表行内偏移，零/负/超表宽时偏移跨出本专家行读到其他专家映射项；host 不检查输出视图步长，内部元素重叠的 y/indices 视图被放行。
- **影响对象**：数值结果（静默错误）
- **影响详情**：映射数异常时 token 被路由到错误专家（读到他人映射项），无报错；重叠输出视图下输出语义不确定。MoE 训练中专家分布与路由结果静默错乱。
- **改进措施**：检测 对 topk 输出 indices 与 expert mapping 做越界/一致性抽检；避免零步长广播视图作输出。；修复 修复已合入：master PR #13819/#13848（mappingNum 按有符号读取、非正按 0、钳位到表宽 tableDim_ 后再取模；host 新增 CheckOutputLayout 按 stride/gcd 拒绝重叠视图返回 161002，合法转置/带间隔布局放行），并回迁 9.2.0 分支 MR !13857（含 UT/ST 回归）。issue #6151 closed。https://gitcode.com/cann/ops-transformer/pull/13819
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6151；https://gitcode.com/cann/ops-transformer/pull/13819；https://gitcode.com/cann/ops-transformer/merge_requests/13857

### TRN-0348 `msllm_capacity_auxloss_drop_denominator_nan` 专家容量 drop 与 aux_loss 并存致负载均衡 loss NaN

`故障` · `active` · `pretrain；sft` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：MoE路由 / mindspeed / capacity drop + aux_loss
- **原因行为**：drop与dropless策略在路由和aux_loss计算路径上互斥：drop下被丢token不计入aux_loss，分母偏小甚至为零；dropless下重路由后aux_loss的路由分布与实际专家计算分布不一致，梯度异常。
- **影响对象**：训练信号；模型权重（数值异常）
- **影响详情**：910C 上训练中途 loss 变 NaN；验证阶段 capacity padding/截断后的 hidden size reshape 也对不齐，报 shape 不匹配。
- **改进措施**：检测 分别只开 capacity 或只开 aux_loss 做 A/B；打印 aux_loss 的分母 token 计数；修复 issue #1399（closed）给出方案：drop 下 aux_loss 只算未 drop 的 token、dropless 下 aux_loss 按 pre-capacity 原始路由分布算；或对参数组合直接报冲突
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1399

### TRN-0362 `msllm_dualpipev_permute_fusion_capacity_conflict` DualPipeV 强绑 permute 融合与专家容量互斥

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：MoE路由 / mindspeed-llm / fused_moe_permute 参数校验
- **原因行为**：DualPipeV 依赖 moe-permute-fusion 而自动开启它，capacity 又要按 token 截断/重路由、改变 permute 语义与输入 shape，参数校验直接把两者判为互斥。
- **影响对象**：可用性/进度（报错）
- **影响详情**：同时开 DualPipeV 与 --moe-expert-capacity-factor，训练在 initialize_megatron 的 validate_args 阶段就 AssertionError 退出，流水 overlap 与容量限制无法共存。
- **改进措施**：检测 启动参数校验里列出 DualPipeV 自动打开的 feature 集，与 capacity/pad 类参数做交叉检查；修复 issue 给两档：短期改报错文案、直接说明 DualPipeV 与 capacity 冲突并建议用 aux_loss；长期解耦调度与 permute 融合，capacity 开启时自动降级为非融合 permute（closed，未附 MR，未核实）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1401

### TRN-0378 `opstransformer_moe_finalize_routing_v3_a2_range_ignored` MoeFinalizeRoutingV3 A2 忽略特殊专家区间静默按普通专家

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：MoE路由 / cann / MoeFinalizeRoutingV2/V3
- **原因行为**：zero/copy/constant 三类特殊专家区间实现只存在于 950 arch35 路径，A2 绑定的 membase tiling 与 kernel 完全不读这三个属性、也不校验，接口已暴露但实现缺失
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：Atlas A2 上无论三类 range 取何值（含非法 end<start、超上限、区间重叠）均 rc=0 且输出与不传完全相同，按普通专家累加；期望 100.0/114.0/120.0 的用例实测全为基线 97.41
- **改进措施**：检测 传任一 range 后断言输出与不传时不同；非法区间（end<start/重叠）应报 161002；修复 待定（issue 建议补 A2 实现或把资料 A2 改不支持二选一，并加 A2 回归用例）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6549
- **关联**：cross:INF-2590

### TRN-0391 `opstransformer_moe_token_unpermute_padded_false_outputs_unwritten` MoeUnpermute paddedMode=false 两输出从不写出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：MoE路由 / cann / MoeTokenUnpermute 写出分支
- **原因行为**：paddedMode=false 时 outIndex 与 permuteTokenId 两个输出从未被写：接口返回 0，buffer 保持调用方预填内容；文档明确两输出在该模式下有定义语义。
- **影响对象**：数值结果（静默错误）
- **影响详情**：非 padded MoE unpermute 路径下 outIndex（槽位索引）与 permuteTokenId 为未初始化显存（canary 全残留）；主输出两种模式都正确，paddedMode=true 对照正确写出。
- **改进措施**：检测 两输出预填哨兵 round-trip；paddedMode=false 下与 numpy.sort/argsort 参考对账。；修复 待定（issue open 2026-10-23，master 23cb0599，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6607
- **关联**：cross:INF-2174

### TRN-0393 `opstransformer_moe_permute_with_ep_wraparound_tail_unwritten` MoeTokenPermuteWithEp 环绕区间尾部 end 行输出未写

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-24

- **原因对象**：MoE路由 / cann / MoeTokenPermuteWithEp 搬运
- **原因行为**：环绕区间（start>end）时 tiling 按环绕语义算 numOutTokens，但 kernel 过滤条件的索引值域只到数组末尾，尾部 end 行从未写入，两段返回成功。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：EP 环绕窗口下 permuteTokensOut/permuteProbsOut 尾部恒缺 end 行（实测 8 行缺 4），输出为未初始化显存残留，形状正确、前段正确、无报错；76 组 (start,end) 扫描缺口恒等于 end。
- **改进措施**：检测 输出预填哨兵做 round-trip；环绕窗口（start>end）下校验实际写入行数==numOutTokens。；修复 待定（issue open 2026-10-23，根因定位至 moe_index_copy_with_ep.h:158/185 过滤条件，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6622
- **关联**：cross:INF-2173

### TRN-0410 `ops_transformer_moe_init_routing_v2_grad_oob_skip` MoeInitRoutingV2Grad 越界行 idx 静默当 -1 跳过

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-25

- **原因对象**：MoE路由 / cann / aclnnMoeInitRoutingV2Grad
- **原因行为**：kernel 侧对 idx<0 与 idx≥rows 一律按无效行跳过，host 侧未做值域校验；越界（≥行数）与小于 -1 的 expandedRowIdx 被当作 -1，两段返回 0，被跳过行的梯度静默丢失。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：MoE 路由反向展开行索引越界时（Drop/Pad 之外场景值域 [0,B*S*K)），该行梯度被静默丢弃——输出与 skip 语义逐元素一致（CPU 三语义标杆判据），梯度少加一项；接口无报错。
- **改进措施**：检测 含越界 idx 的输入对拍 CPU skip/clamp/mod 三语义标杆；上游路由 idx 生成处加值域断言。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6691；https://gitcode.com/cann/ops-transformer/issues/6710

### TRN-0429 `opstransformer_moe_init_routing_v3_a2_dtype_rank_check_skipped` MoeInitRoutingV3 A2 上 dtype/rank 校验整段跳过

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：MoE路由 / cann / aclnnMoeInitRoutingV3
- **原因行为**：Atlas A2 路径的入参 dtype/rank 校验被整段跳过：资料声明 uint8 应第一段 161002、rank=3 应 561002，实测第一段返回 0、错误延迟到第二段且码不同（561000/561103）。
- **影响对象**：可用性/进度（报错）
- **影响详情**：按资料构造的非法输入在第一段接口被放行，错误延迟到执行段且返回码与资料不一致；错误码契约失效。
- **改进措施**：检测 对拍资料错误码表逐一构造非法 dtype/rank 输入。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6702

### TRN-0435 `opstransformer_moe_init_routing_v4_activenum_ignored` MoeInitRoutingV4 activeNumOptional 完全不生效

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：MoE路由 / cann / aclnnMoeInitRoutingV4
- **原因行为**：activeNumOptional 不参与任何计算：按资料 Active 场景形状构造时第二段 561103；按全量形状传入时 activeNum=0/2/8/100 输出逐字节相同，数值被静默忽略。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：Active 场景按资料形状调用直接失败（561103）；绕过形状后 activeNum 语义丢失，输出全量行而非激活子集，静默偏离资料语义。
- **改进措施**：检测 activeNum 取 0/2/8/100 对照输出哈希；按资料形状构造首段调用。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6709

### TRN-0437 `opstransformer_moe_init_routing_v3_droppad_scale_unwritten` MoeInitRoutingV3 Drop/Pad 缺 scale 输出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：MoE路由 / cann / aclnnMoeInitRoutingV3
- **原因行为**：Drop/Pad 分支（dropPadMode=1）缺失 scale 写出路径：非量化且传 scaleOptional 时应输出 [expertNum*expertCapacity] 个 FLOAT32，实测两段返回 0 但整块未写。
- **影响对象**：数值结果（静默错误）
- **影响详情**：MoE 路由前向在 Drop/Pad 场景调用后读 expandedScaleOut 得到调用方预填的残留值而非 scale 数据；dropPadMode=0 对照组正常写出，无任何报错。
- **改进措施**：检测 出参预填金丝雀后调用并统计未写字节；对照 dropPadMode=0 分支。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6701

### TRN-0441 `opstransformer_moe_init_routing_v2_grad_oob_dirty_read` MoeInitRoutingV2Grad 越界 idx 读相邻显存当梯度累加

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-10-26

- **原因对象**：MoE路由 / cann / aclnnMoeInitRoutingV2Grad
- **原因行为**：expandedRowIdx 三条 tiling 分支校验均不完整（dropless 无校验、activate 只有上界、drop/pad 只查 -1），kernel 直接按 idx*cols 寻址，越界时把相邻内容当梯度累加。
- **影响对象**：梯度；数值结果（静默错误）
- **影响详情**：expandedRowIdx 越界时不报参数错误：偏移落在相邻已分配显存时把相邻张量内容当梯度累加（静默脏数据）；偏移极大时同步阶段报 507035 AI Core MTE invalid GM address。A2 910B3 / CANN 9.2.0 实测。
- **改进措施**：检测 idx 注入越界值对拍宿主侧区间校验；mssanitizer memcheck。；修复 待定（issue open，未见修复 MR）。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6710
- **关联**：var:TRN-0410

### TRN-0473 `opstransformer_moe_token_unpermute_negidx_family` CANN MoE token unpermute 族负索引缺下界校验

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：MoE路由 / cann / moe_token_unpermute 族索引。
- **原因行为**：moe_token_unpermute/moe_token_permute_grad/moe_index_copy 对 sortedIndices 只判上界不判下界，负值经 int64_t offset 直读 GM。
- **影响对象**：数值结果（静默错误）
- **影响详情**：sortedIndices 含负值时（上游 -1 padding，vLLM 标准行为）：{-1,1} 输出 [0,0,1.5,2]，无效槽未清零、无报错，两段接口返回 0；大负值（-2^30）sync fail 507035 KERNEL_ERROR。CANN 9.0.0、910_93 实测。
- **改进措施**：检测 训练/路由输入含 -1 padding 时输出对照 CPU 参考实现；大负值直接 KERNEL_ERROR；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/14742（open，2026-10-27）——按本仓 moe_token_unpermute_with_routing_map_not_pad.h:228-233 的 IsValidInputIndex 范本补 `in_token_index >= 0 && < num_out_tokens` 下界，三文件 4+4+2 处；同仓 commit 0c5c1ed15 为既有范本。用户自编译修复版实测 {-1,1} 用例通过
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6814；https://gitcode.com/cann/ops-transformer/merge_requests/14742
- **关联**：cross:INF-2214

### TRN-0522 `moegating_topk_softmax_310p_tiling_ub_overflow` MoeGatingTopKSoftmax 310P tiling 路由错乱

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：MoE路由 / cann / MoeGating tiling 310P
- **原因行为**：tiling 向上取整越过真实行数使输入塌缩为单尾块，非 8 倍数尾块走单整块 softmax 路径 UB 需求超限，输出被写坏产出垃圾专家索引
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：col=256 且行数落 (144,159] 非 8 倍数时 router 输出垃圾专家索引；vLLM+MoE GSM8K 动态 batch 约 21% 样本空输出（首 token 即 EOS），空输出样本 input_tokens 全落该区间；EP 机型 blockNum=8 未踩中
- **改进措施**：检测 对 row<16*blockNum 且非 8 倍数输入单算子对拍；监控 MoE 首 token EOS 率；修复 修复 PR https://gitcode.com/cann/ops-transformer/merge_requests/14811（open）：guard 310P 尾块防 softmax UB 溢出
- **来源**：https://gitcode.com/cann/ops-transformer/issues/6910；https://gitcode.com/cann/ops-transformer/merge_requests/14811
- **关联**：cross:INF-2259

### TRN-0527 `meg_sft_moe_aux_loss_mask_normalization_mismatch` SFT MoE aux loss 系数随 mask 漂移

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：MoE路由 / megatron-lm / router aux loss 归一化
- **原因行为**：per_token_loss 模式 router aux loss 乘输入 token 数而 finalize 除以目标 token 数，SFT mask prompt 时 aux 系数随 mask 比例漂移
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：SFT 训练 MoE 模型（mask prompt、calculate_per_token_loss=True）时，目标 token 占比不同的 DP 副本贡献的 aux 梯度没有按预期平均而是相加；路由正则强度随每步 prompt/目标 token 比例漂移，专家负载均衡效果偏离配置，全程无报错
- **改进措施**：检测 对比不同 prompt mask 比例下 aux loss/梯度尺度；检查 router aux 梯度与 moe_grad_scale 的关系；修复 修复/提案 PR https://github.com/NVIDIA/Megatron-LM/pull/8662（open，opt-in flag --moe-aux-loss-input-token-normalization）：缓冲一步 CPU batch 计算全局 scored/input 比，经 moe_grad_scale_func 组合；要求 PP=1、独立 PAD/EOD ID、无序列调度器；内部报告者 aamjad-nvidia
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8662

### TRN-0578 `opsnn_moe_grouped_topk_moe_expert_indices_layout` MoeGroupedTopK 输出 indices 形状错且第二维含无效元素

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：MoE路由 / cann / MoeGroupedTopK
- **原因行为**：MoeGroupedTopK 输出的 moeExpertIndices 未按官方 example layout 生成：第一维错位，第二维含非法/未过滤元素；分组 TopK 的完整前缀和滤波路径仅覆盖 k=4 特例，GTS 分支绕过
- **影响对象**：数值结果（静默错误）
- **影响详情**：分组 MoE 路由时 moeExpertIndices 形状与官方 example 不一致：第一维错位、第二维出现不该出现的元素；k 取非 4 的值或局部专家数超过 256（a6 之前的硬编码上限）时路由输出静默错乱，无报错无异常，下游专家分派直接用错值。
- **改进措施**：检测 对拍 PyTorch 参考 grouped_topk 输出（形状+值），非 4 的 k 与局部专家数>256 的组合重点覆盖；修复 待定
- **来源**：https://gitcode.com/cann/ops-transformer/merge_requests/15096

### TRN-0605 `meg_moe_aux_loss_counter_cast_stall` Megatron MoE aux loss 计数器被 cast 停滞在 256

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：MoE路由 / megatron-lm / MoE aux loss 计数器
- **原因行为**：MoE aux loss 全局步数计数器 fp32 注册，被 Float16Module cast 成 bf16/fp16：bf16 加到 256 后 256+1 舍回 256 停滞；fp16 溢出 inf
- **影响对象**：训练信号；数值结果；训练轨迹（静默错误）
- **影响详情**：bf16 训练中 aux loss 权重按停滞的 ga_steps 计算而不随步数衰减——路由平衡压力不再按计划退火，长跑（>256 步）的 MoE 负载均衡行为静默偏离配方；fp16 下计数 inf 直接产生 inf aux loss。触发需长累积窗口，短跑/测试不可见
- **改进措施**：检测 bf16 MoE 训练检查 ckpt 里 ga_steps 类全局 buffer 的 dtype 与数值是否停滞在 256；对照 #7081 已修的 local 计数器；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/8520（open）：补 cast 豁免；含单卡复现。core 评论复核：MEMBER yaox12 两次 /ok to test（CI 放行）+ 作者 inline 已处理，属测试放行非缺陷确认；11-01 起留观 48h 窗口（至 11-02T16:19Z）无维护者缺陷确认，按计划收录
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/8520；https://github.com/NVIDIA/Megatron-LM/pull/9104

### TRN-0643 `cann_moe_gating_topk_softmax_missing_k_check` MoeGatingTopKSoftmax 漏校验末维==k 致越界写

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：MoE路由 / cann / CheckOutShape 漏末维==k
- **原因行为**：CheckOutShape 只比维数/dim0/3D 时 dim1，从不比较最后一维==k；yOut 末维小于 k 时第一段放行（ret=0），kernel 按 k 列写越界覆盖调用方 buffer。
- **影响对象**：数值结果；模型权重（静默错误）
- **影响详情**：k=2 而 yOut=[8,1] 时第一段返回 0，kernel 按 2 列写、越界写 GM 无错误码（一轮 memcheck 观测，参数不可追溯已如实标注）；gating 是 MoE 每层必经算子。
- **改进措施**：检测 调用前本地断言 out 末维==k（三输出 host 侧 shape 可得，比较零成本）。；修复 待定：issue open（2026-11-06），建议 CheckOutShape 补 GetDim(dimNum-1)==k（一处改动三输出全覆盖）+ 负向回归用例，未见 MR。
- **来源**：https://gitcode.com/cann/ops-transformer/issues/7222；https://gitcode.com/cann/ops-transformer/issues/7155
- **关联**：cross:INF-2437

### TRN-0778 `op_plugin_moe_token_unpermute_grad_dtype_nan` npu_moe_token_unpermute_grad dtype 推导异常

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：MoE路由 / pytorch / unpermute_grad dtype 推导
- **原因行为**：grad_probs 的 dtype 推导依赖 grad_unpermuted_tokens 而非 probs；probs=fp32 与 grad_unpermuted_tokens=bf16 时 grad_probs 被推成 bf16。
- **影响对象**：梯度（静默错误）
- **影响详情**：混合精度反向中 probs=fp32 且 grad_unpermuted_tokens=bf16 时，grad_probs 被推成 bf16，与 probs 不一致，降低梯度精度；后续与 fp32 参数/优化器状态结合可能产生 nan，严重时训练异常。dtype 一致不触发。
- **改进措施**：检测 混合精度（probs=fp32、grad_unpermuted_tokens=bf16）下比对 grad_probs.dtype 与 probs.dtype，并检查是否出现 nan；修复 待定（issue closed，修复 PR 未在正文给出，合入与发布状态未核实）；方向：grad_probs 的 dtype 按 probs 推导
- **来源**：https://gitcode.com/Ascend/op-plugin/issues/193

### TRN-0859 `megatron_expert_bias_counted_after_token_drop` MoE 容量限制或填充下 expert bias 更新异常

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-04

- **原因对象**：MoE路由 / megatron-lm / TopKRouter expert_bias
- **原因行为**：TopKRouter 在 token 丢弃后才统计每专家 token 数；drop-and-pad 下每专家计数都等于 capacity，expert bias 更新恒为 0。
- **影响对象**：数值结果；模型权重；训练轨迹（静默错误）
- **影响详情**：开 --moe-expert-capacity-factor 与 --moe-pad-expert-input-to-capacity 时 expert bias 更新恒 0、负载均衡失效；不 pad 时计数被截到 capacity，冷专家 bias 被错误压低。loss 正常、无报错。
- **改进措施**：检测 打印 local_tokens_per_expert 与 get_updated_expert_bias 的更新量；drop-and-pad 下更新量不应全 0；修复 待定（issue open，未见修复 PR）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9962；https://github.com/NVIDIA/Megatron-LM/issues/10462

### TRN-0903 `deepspeed_zero_empty_expert_grad_inplace_mutation` 空专家清零就地改写共享梯度

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：MoE路由 / deepspeed / 空专家梯度清零 backward
- **原因行为**：backward 在 grad.is_contiguous() 时直接 grad[inactive]=0，改写上游共享的 grad_output；同一梯度被 AddBackward/正则/残差分支复用时兄弟分支被清零。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：最小复现 w 四专家 counts=[4,0,4,0]：期望 w.grad 对角 [2,1,2,1]，实测 [2,0,2,0]；bool(inactive.any()) 每层 3 次 host 同步，torch.compile(fullgraph=True) 报 UserError，梯度被静默改变。
- **改进措施**：检测 构造空专家 + 权重参与第二分支（如 z+w）的 MoE 反传，比较 w.grad 与解析值；或用 torch.compile(fullgraph=True) 捕获 data-dependent guard 失败。；修复 issue 建议改为 out-of-place grad.masked_fill(...) 并去掉 host 同步 bool；未见修复 PR。
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9262

### TRN-0936 `megatron_float16module_router_fp32_buffers_downcast` Float16Module 静默转型 Router FP32 计数

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-12-14

- **原因对象**：MoE路由 / megatron-lm / TopKRouter FP32 计数 buffer
- **原因行为**：TopKRouter 的 ga_steps 与 global_tokens_per_expert 两个 FP32 buffer 未受 keep-in-fp32 保护，Float16Module 转型时被降为 bf16/fp16。
- **影响对象**：训练信号；梯度（数值异常）
- **影响详情**：BF16 跑 260 个微批后 ga_steps 停在 256.0、global_tokens_per_expert.sum()=2048（应 2080）；FP16 单专家累计 >65504 token 时 buffer 变 inf，router 权重梯度出现 NaN。
- **改进措施**：检测 用 Float16Module 包 TopKRouter，跑 >256 个梯度累积微批后检查 ga_steps 是否仍递增、计数是否精确；FP16 下检查 buffer 是否 inf 及 router grad NaN。；修复 上游建议在 TopKRouter.__init__ 用 mark_keep_in_fp32 标记并在 _maintain_float32_expert_bias 中恢复；issue open，未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10535
- **关联**：var:TRN-0149

### TRN-0940 `megatron_fused_indices_multihot_stride_oob` fused_indices_to_multihot 忽略 stride 越界

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-14

- **原因对象**：MoE路由 / megatron-lm / fused_indices_converter
- **原因行为**：前向把 indices/probs_indices 直接交给按 row*topk+col 连续寻址的 kernel，不读 stride 也不 contiguous；mask 用 !=-1 而非 >=0，负索引 < -1 通过校验并越界写。
- **影响对象**：数值结果；隐状态（静默错误）
- **影响详情**：indices[:, :2] 被按紧凑布局读，示例行 1..3 全到专家 3；expand 视图越界读，compute-sanitizer 报 3 错并触发 unspecified launch failure；< -1 负索引通过并写坏 multihot_indices 等。
- **改进措施**：检测 用 [:, :topk] 切片与 expand 视图调 fused_indices_to_multihot，与 contiguous 参考对拍 multihot 路由图；负索引 -2/-10000000 检查是否被拒绝或报错；compute-sanitizer 跑 memcheck。；修复 上游建议 kernel 显式读取 stride、行偏移改 int64、mask 改为 (indices>=0)&(indices<num_local_experts)、输出按输入 device 分配，并处理空形状/None 梯度；issue open，未见修复 PR。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10541

### TRN-1038 `opstransformer_moe_fused_topk_flt_max_sentinel` MoeFusedTopk 用 -FLT_MAX 哨兵致错组越界

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：MoE路由 / cann / MoeFusedTopk 排序填充
- **原因行为**：910B 核函数用 -FLT_MAX（0xFF7FFFFF > -inf）填充 32 元素排序尾槽；有限大负值求和溢出 -inf 时填充组排在有效组前，或 -inf 输入下填充专家索引越界。
- **影响对象**：数值结果（静默错误）
- **影响详情**：910B4/CANN9.3：大负 addNum 错选 indices [[0,1]]（应 [[4,5]]）、max_abs_err 0.612；全 -inf 时返回越界 indices [[8,9]]（expertNum=8）并输出 -inf；小负值对照正确。
- **改进措施**：检测 910B4 上对 aclnnMoeFusedTopk 喂大负值 addNum（有限但两项和溢出 -inf）及全 -inf 输入，断言 indices < expertNum 且与 FP64 参考一致；检查尾槽哨兵是否用 -inf。；修复 待定（#10074 open，2026-12-17；源码定位 910B 核函数排序填充常量，未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10074；https://gitcode.com/cann/ops-transformer/issues/10306
- **关联**：cross:INF-2933

### TRN-1082 `deepspeed_moe_permute_indices_noncontiguous_tpeg` DeepSpeed MoE permute 索引非连续输入错

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：MoE路由 / deepspeed / ep_kernels fill_indices
- **原因行为**：tokens_per_expert_group 传非连续 strided 切片时 Triton 核按平坦连续偏移索引，permutation 索引错；CPU fallback 正常
- **影响对象**：数值结果；隐状态；训练轨迹（静默错误）
- **影响详情**：A6000/torch 2.14.1+cu126/Triton 3.8.0：tpeg [2,3,1,4,1,2,3,0] 非连续后 max_abs_diff=23；ref[:16] 含 11,12,-1，bad 多出 5,6,7,8 等错位值
- **改进措施**：检测 用 tpeg[:,0] 等 strided 切片与连续输入分别调 generate_permute_indices 比对输出；检查 tokens_per_expert_group/start_index_values/write_offsets 是否 contiguous。；修复 待定（issue #9354 open，2026-12-21，建议对三张量调 .contiguous()；未见 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9354

### TRN-1108 `ops_transformer_ffn_worker_batching_invalid_expert` ffn_worker_batching 越界专家号计为有效

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：MoE路由 / cann / ffn_worker_batching
- **原因行为**：arch35 NORM/同步接收只判 expert_id<1000000 无下界，越界/负专家号被计入 actualTokenNum 并搬进 y；out_num>session_num 未校验致越界写；V2 不拒非连续 Tensor。
- **影响对象**：数值结果；训练样本流；梯度（静默错误）
- **影响详情**：950DT/CANN9.3.0：expertNum=8、18token中6个越界/负专家号actualTokenNum=18而golden12，ΣgroupList≠actualTokenNum；out_num>session_num越界写仍成功；V2收stride=2H非连续y返回0按连续写回。
- **改进措施**：检测 用 expertNum=8 的调度上下文混入 8/9/999999/-1/-5 专家号跑 ffn_worker_batching，核对 actualTokenNum 与 ΣgroupList；测 out_num>session_num 与非连续 y。；修复 待定（#10208 open，2026-12-22；同问题 A2/A3 已由 #20203 修复，arch35 未修；未见修复 PR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10208
- **关联**：cross:INF-3102

### TRN-1159 `opstransformer_moe_init_routing_v2_scatter_tiling_rows` MoeInitRoutingV2 scatter 行循环上扩竞争

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-12-24

- **原因对象**：MoE路由 / cann / MoeInitRoutingV2 tiling
- **原因行为**：950PR dropPadMode=0、scatterMode=1 且多核分摊后 perCoreRows<8 时，Host tiling 将行循环行数上钳到8，kernel 未按本核行数截断。
- **影响对象**：数值结果；训练样本流（静默错误）
- **影响详情**：x=[32,128] FP16/K=2 下 needCoreNum=32、perCoreRows=2 被扩为 8：racecheck 90 处跨核 GM WAW、memcheck 29 条写越界，总写入 244 行 vs 逻辑 64 行
- **改进措施**：检测 950PR CANN 9.3.0 构造 N=32,K=2,activeNum=0、dropPadMode=0、expertNum=8 跑 mssanitizer racecheck/memcheck，检查 expandedXGm 写行数与越界；修复 待定（#10290 open；建议 Host 不再上钳行循环计数并按 coreRows 约束索引/写回，未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-transformer/issues/10290

## 重计算/卸载

### TRN-0121 `zero2_lowp_master_offload_scratch_stale_poisons_next_step` ZeRO-2 offload 残留 NaN 致后续有限 step 被跳过

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-10-10 · 旧号 OPT.21

- **原因对象**：重计算/卸载 / deepspeed / CPU offload 梯度恢复函数
- **原因行为**：_restore_cpu_offload_grad_to_gpu 只把本 rank 拥有的梯度分片拷进共享 scratch 张量，未清空非拥有区域，而 overflow 检查读整个恢复出的梯度，上一参数组溢出留下的 NaN 驻留其中。
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：一次真实溢出后，之后若干完全有限的 step 仍被判溢出而跳过，训练静默丢更新步、无 crash；ZeRO-2 CPU offload + BF16/FP16 master 权重 + 非托管梯度累积时触发，FP32 master 不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8728

### TRN-0122 `moe_data_dependent_recompute_diverge` MoE 重算时路由/RNG 与前向不一致

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 ACT.01

- **原因对象**：重计算/卸载 / 通用 / MoE 层 activation 重算
- **原因行为**：MoE dispatch 是数据依赖控制流，activation checkpoint 重算时随机数或路由决策与原前向不一致，重算图与保存的激活对不上。
- **影响对象**：梯度（数值异常）
- **影响详情**：反向得到静默 NaN 或错误梯度；若框架校验 checkpoint 一致性则直接硬失败，取决于框架是否校验；MoE 模型开启 activation checkpoint 时触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：交叉：推理编目模型图类「数据依赖 expert dispatch 破坏 checkpoint 重算契约」。；https://github.com/NVIDIA/Megatron-LM/issues/10624；https://github.com/NVIDIA/Megatron-LM/issues/10954

### TRN-0123 `selective_recompute_stale_rng` Megatron 选择性重计算漏存 dropout/router RNG

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-08-17 · 旧号 ACT.02

- **原因对象**：重计算/卸载 / megatron-lm / 选择性重计算 RNG 保存
- **原因行为**：选择性重计算没有保存 dropout 与 router 的 RNG 状态，重算时走了另一条噪声实现。
- **影响对象**：训练轨迹；梯度（质量退化）
- **影响详情**：开启 recompute 后训练曲线与关闭 recompute 的基线分叉，无 shape 错误。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6519
- **关联**：var:TRN-0122

### TRN-0126 `partitioned_activation_recompute_mangles_args` DeepSpeed 分区激活重算时非张量参数错位

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 ACT.05

- **原因对象**：重计算/卸载 / deepspeed / merge_tensors 参数表还原
- **原因行为**：partition_activations 下每个参数保存 (value, size) 成对条目，merge_tensors 的折叠启发式只对张量参数有效，非张量参数后会多插一个 None，其后所有参数右移。
- **影响对象**：梯度；隐状态（静默错误）
- **影响详情**：检查点函数带非张量参数（flag、标量超参、None）且开启 partition_activations 时，重算前向在错位参数表上执行：可能因形状错崩溃，更可能静默产出与原前向不一致的激活和错误梯度；全张量参数不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8455

### TRN-0127 `sar_recompute_skips_inplace_writes` torchtitan SAR 重算漏放 in-place 写入致梯度静默错误

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-16 · 旧号 ACT.06

- **原因对象**：重计算/卸载 / torchtitan / GraphTrainer SAR 重算 pass
- **原因行为**：SAR pass 只沿 dataflow producer 边选重算点、不建模副作用写入：对 clone 后就地写的 functional 包装算子只重放 clone，不重放 in-place 写。
- **影响对象**：梯度（静默错误）
- **影响详情**：无 crash、无 NaN、graph.lint() 通过，前向 loss 正确，但 backward 拿到变异前的值，梯度静默错误（复现中 6 变 4）；GraphTrainer+SAR 且重算涉及 in-place 包装算子（如 partial-RoPE）即触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/4688

### TRN-0128 `offload_reload_missing_stream_ordering_edge` 激活 offload inline reload 缺流排序读到陈旧数据

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-17 · 旧号 ACT.07

- **原因对象**：重计算/卸载 / megatron-lm / tensor_pop inline reload
- **原因行为**：ChunkOffloadHandler.reload() 的 H2D 拷贝与 D2H 的 _offload_event 无排序边；tensor_pop 的 inline reload 未补此边，可在 D2H 写 buffer 时读取。
- **影响对象**：隐状态；梯度（静默错误）
- **影响详情**：无报错、loss 照降，warmup 迭代及 backward 跑赢 prefetch 时重载的激活是新旧内容混合，梯度静默算在陈旧激活上；B300 上 20 次试验 19 次损坏，现有测试丢弃 warmup 迭代而漏检。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/7398；https://github.com/NVIDIA/Megatron-LM/pull/7399

### TRN-0129 `tp_checkpoint_recompute_drops_fp8_autocast` Megatron 重算未重入 fp8_autocast 致梯度分叉

`故障` · `active` · `pretrain` · `documented` · `var` · 发现 2026-09-28 · 旧号 ACT.08

- **原因对象**：重计算/卸载 / megatron-lm / CheckpointFunction 重算上下文
- **原因行为**：tensor_parallel.checkpoint 的 backward 重跑被 checkpoint 的函数时已跳出前向的 fp8_autocast，旧实现只恢复 RNG 状态，区域内 TE 模块以 FP8 关闭状态重算。
- **影响对象**：梯度；隐状态（静默错误）
- **影响详情**：BF16 参数 + FP8 激活时重算静默跑 BF16、前向跑 FP8，梯度自 iteration 2 起与无 recompute 的 run 分叉且无报错；FP8 参数路径则报 AttributeError；--recompute-modules core_attn 或 gdn 触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7538
- **关联**：var:TRN-0127

### TRN-0130 `checkpointing_state_flag_not_restored_on_exception_nesting` Megatron IS_CHECKPOINTING 标志在异常与嵌套下未恢复

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-10 · 旧号 ACT.09

- **原因对象**：重计算/卸载 / megatron-lm / IS_CHECKPOINTING 全局标志
- **原因行为**：CheckpointFunction 用进程级全局标志 IS_CHECKPOINTING 控制重算：抛异常时 unset 被跳过、标志残留 True；嵌套 checkpoint 的内层在外层仍运行时就清除标志。
- **影响对象**：梯度（静默错误）
- **影响详情**：训练中捕获异常后继续（如 fault-tolerant 框架 catch-and-retry）时，后续 forward 错误地按 checkpointing 语义执行或反之，RNG/保存策略错位产生错梯度而不 crash；嵌套场景外层语义被内层提前剥夺。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7975

### TRN-0131 `deepep_dispatch_replay_reorders_rows_wrong_grads` FullAC 重放 DeepEP dispatch 致 MoE 梯度错路由

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-10-10 · 旧号 ACT.10

- **原因对象**：重计算/卸载 / torchtitan / FullAC 重放 DeepEP dispatch
- **原因行为**：FullAC（及未保存 ep_communication 的 RegionAC）backward 重放前向使 DeepEP dispatch 再跑一次，接收槽由原子操作分配、行序可变，梯度却按首次 handle 路由。
- **影响对象**：梯度（静默错误）
- **影响详情**：routed-expert 与 router 梯度与正确值几乎不相关（cosine 约 0.01–0.03），loss 仅差约 0.0005、曲线照常；使用 FullAC，或 RegionAC 未保存 ep_communication 的 DeepEP MoE 训练时触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/5123

### TRN-0138 `activation_offload_bypasses_absorbed_mla` Megatron 激活 offload 静默绕过 absorbed MLA

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-09-06 · 旧号 KER.07

- **原因对象**：重计算/卸载 / megatron-lm / 细粒度 offload 模块选择
- **原因行为**：细粒度 activation offload 的模块选择逻辑不覆盖 absorbed MLA 投影，配置开启 offload 的模块在该路径下被静默绕过，既不报不支持也不下装。
- **影响对象**：性能/资源（性能退化）
- **影响详情**：无 crash、无日志差异，absorbed MLA 模型上 activation offload 的显存收益静默缺失、激活照常驻留显存；同配置在非 MLA 模型上生效，只有 A/B 显存对比能暴露。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/7090

### TRN-0261 `missing_dataloader_silently_disables_resampling` DeepSpeed ZenFlow 未传 dataloader 时列永不重选

`故障` · `active` · `shared` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 OBS.12

- **原因对象**：重计算/卸载 / deepspeed / ZenFlow 列重选间隔解析
- **原因行为**：epoch/auto 策略从 training_dataloader 取 epoch 步数，自管 dataloader 时其为空，设 select_interval=0 即永不重选；告警处误写 raise Warning，实为抛异常。
- **影响对象**：训练轨迹（静默错误）
- **影响详情**：默认配置、自管 dataloader 下无报错无日志，第 0 步选出的列沿用整个 run（40 步对照重选 1 次 vs 4 次），训练动态与配置语义背离；auto+整数 interval 组合在初始化期报错。既有 ZenFlow 测试都跑在这条错路径上，但只断言不 crash。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8456

### TRN-0330 `mindspeed_llm_dsa_shareindex_cache_overwritten_in_recompute` DSA ShareIndex TopK 缓存被后组覆盖，重算错读

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：重计算/卸载 / mindspeed-llm / DSA ShareIndex TopK 缓存
- **原因行为**：ShareIndex 的 TopK 只存在进程级全局变量里、仅保留最近一次写入，未与当前 forward/microbatch 及 source layer 绑定；开启 full recomputation 后多个共享组互相覆盖。
- **影响对象**：数值结果；梯度（静默错误）
- **影响详情**：正向 L3 计算、L4-L6 复用，L7 计算、L8-L10 复用时，反向逆序重算 L4-L6 会误读 L7 的 TopK，attention 结果与梯度错；动态长度场景进一步表现为 shape 不匹配报错，无 NaN。
- **改进措施**：检测 在 Compute 层记录 layer key 与 TopK 的对应关系，重算后校验 Share 层读到的 source layer 是否与正向一致；开 full recompute 后对比关重算的 loss 曲线。；修复 issue 给出实现方案（参考 Megatron-LM 在 forward carrier 上存 dict[source_layer, topk_indices]，holder 绑定 packed_seq_params/attention mask，checkpoint 反向后恢复同一 holder 引用）；issue 已 closed，未在正文给出合入 PR 号（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1701
- **关联**：cross:INF-0648

### TRN-0332 `mindspeed_llm_lora_uniform_recompute_grad_norm_zero` LoRA 开 uniform 重计算后 grad norm 恒为 0

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：重计算/卸载 / mindspeed-llm / LoRA 与 uniform full 重计算
- **原因行为**：LoRA 目标层与 --recompute-method uniform 的整层重计算组合时，重算路径下 LoRA 参数拿不到梯度，wgrad 全零；报告只定位到重计算开关，未给出代码级根因。
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：qwen3-14b-64k LoRA、CP=8、full+uniform 重计算时 grad norm 恒 0.000、loss 停在 12.2 附近 2000 iter；去掉重计算参数即正常，裁到 10 层不加载权重同样复现。
- **改进措施**：检测 LoRA 训练看 grad norm 是否恒 0（而非仅看 loss 曲线）；或对比开/关重计算同名 LoRA 参数的 grad 范数。；修复 待定（issue 已 closed，正文未给出修复 PR；报告给出「关掉 recompute」的规避方式）
- **来源**：https://gitcode.com/Ascend/MindSpeed-LLM/issues/1437

### TRN-0337 `mindspeed_fsdp_adamw_swap_no_stream_sync` AdamWSwap 计算流与 D2H 流无同步致动量错

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：重计算/卸载 / mindspeed / swap_optimizer 流同步
- **原因行为**：swap_optimizer 在用 _fused_adamw_ 更新参数后立刻 swap_tensors_to_host，计算流与 D2H 通信流之间没有同步或 wait，通信流可能在计算完成前就把未更新的一二阶动量搬到 CPU。
- **影响对象**：优化器状态；训练轨迹（不可复现）
- **影响详情**：fsdp 后端用 AdamWSwap、关 shuffle 并开确定性计算时，同一配置多次运行精度结果不一致，且与 adamw 的结果有差；加流同步后多次运行与 adamw 完全一致，无报错。
- **改进措施**：检测 关 shuffle + 确定性计算下同一配置重复运行，比对最终 loss/权重；或把 swap 关掉与 adamw 对照。；修复 报告者验证加 torch.accelerator.synchronize() 或计算流 wait 后精度完全一致；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed/issues/210

### TRN-0489 `mindformers_pynative_skip_recompute_single_card` MindFormers PyNative 单卡跳过 activation c

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：重计算/卸载 / mindformers / PyNative activation che。
- **原因行为**：PyNative Trainer 单卡（data_parallel=1）时 activation checkpoint / full recompute 配置未生效——配置了重算但实际未启用，配置面与执行面分叉。
- **影响对象**：性能/资源（性能退化）
- **影响详情**：单卡训练开了 activation checkpoint 配置却按未开跑：显存占用高于预期、重算与否与配置不符；无报错，用户按显存预算排布时被误导。
- **改进措施**：检测 单卡下显存占用与开启重算的预期对比；检查重算节点是否生效；修复 修复 PR https://atomgit.com/mindspore/mindformers/merge_requests/8884（open，2026-10-27）——PyNative 单卡正确启用 activation checkpoint
- **来源**：https://atomgit.com/mindspore/mindformers/issues/2615；https://atomgit.com/mindspore/mindformers/merge_requests/8884

### TRN-0497 `megatron_dp_reshardable_resume_adam_step_reset` dp_reshardable 恢复后 Adam step 重置为 1

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：重计算/卸载 / megatron-lm / dp_reshardable 加载器
- **原因行为**：dp_reshardable 加载用 dummy_step 的 step=1 占位张量覆写已恢复的 step，且不同步 HDO 子优化器状态。
- **影响对象**：优化器状态（静默错误）
- **影响详情**：恢复后首个更新用 t=2 而非 trained_steps+1：默认 betas 下偏差校正错，50 步检查点恢复后下一更新约 1.7 倍过大，loss 尖几个步骤后回到原曲线；矩与权重本身恢复正确。GPU 轮审实测 step 63 恢复成 1。
- **改进措施**：检测 恢复后立即打印优化器 step（param_groups 与各 param state）与 trained_steps 对比；修复 待定（issue #8632 已 closed 2026-10-28，未见关联修复 PR；另一报告 #8622 open。建议对齐 fully_reshardable/fully_sharded_model_space 两加载器：丢弃 step 后再 _set_main_param_and_optimizer_states 并同步 HDO 状态）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8632；https://github.com/NVIDIA/Megatron-LM/issues/8622

### TRN-0593 `deepspeed_zero_partial_offload_backup_optimizer` ZeRO-3 部分卸载设备子组优化器五项静默错误

`故障` · `active` · `pretrain；sft；rl` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：重计算/卸载 / deepspeed / backup_optimizer 设备子组
- **原因行为**：ratio<1时设备子组由独立torch优化器步进：忽略LR调度与超参变更、ckpt不含设备子组Adam状态、ckpt加载后param group共享致设备步多更新CPU子组、关adam_w_mode时用解耦weight decay
- **影响对象**：模型权重；优化器状态；训练轨迹（静默错误）
- **影响详情**：无报错改变训练结果：首步 lr=0 权重仍移动 3.0e-3、resume 一步后偏 4.9e-3、每步多更新 3.0e-3、4 步偏 2.4e-2
- **改进措施**：检测 ratio<1 时对设备子组核对 lr/超参是否随调度生效；resume 后与连续运行对拍；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8973（open，未合入）：每步前拷贝超参、保存设备子组 Adam 状态、param group 独立 dict、改用 torch.optim.Adam 语义（未核实合入）
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8973

### TRN-0599 `deepspeed_deepnvme_silent_io_failure` DeepNVMe 未检 I/O 结果：错位缓冲失败仍报成功

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：重计算/卸载 / deepspeed / DeepNVMe async I/O
- **原因行为**：DeepNVMe 不检查 I/O 请求结果，内核失败的请求报为完成；ZeRO-Infinity 在非对齐偏移读写 view，O_DIRECT 在 md RAID/LVM/老内核拒绝——swap-in 留陈旧数据、swap-out 零写入
- **影响对象**：模型权重；梯度（静默错误）
- **影响详情**：GH200 md RAID0 实测：非对齐偏移 I/O 零移动报成功；ZeRO-3 参数 offload 290 参数中 60 个错→修复后 0、首 loss 恢复基线；优化器 offload loss 第 2 步分叉→修复后一致
- **改进措施**：检测 ZeRO-Infinity NVMe offload 与 CPU offload 的首步 loss/参数 checksum 对比；strace 检查 O_DIRECT 短读；非对齐偏移探针；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8985（open）：每个完成请求检查结果、失败使 wait()/sync_pread()/sync_pwrite() 抛 RuntimeError；非连续/未对齐张量走 bounce buffer；快初始化经 padding staging 张量；io_submit 错误不再 assert、io_pgetevents EINTR 重试、io_queue_init 失败抛错
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8985

### TRN-0602 `deepspeed_nvme_offload_resume_no_optimizer_state` ZeRO-3 NVMe offload resume 丢失优化器状态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：重计算/卸载 / deepspeed / ZeRO ckpt load (NVMe)
- **原因行为**：#7613 起 load_checkpoint 跳过 ZeRO 优化器 ckpt，NVMe offload resume 丢 Adam 状态/lr/scale/小子组权重；根因是换出子组状态存为空张量、swapper 不读回
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：NVMe 优化器 offload 下断点续训：加载无报错但 Adam 动量/variance 从零开始、lr 调度重置、loss scale 重置、小子组权重丢失——恢复后的训练轨迹与断点前不可衔接，静默偏离
- **改进措施**：检测 NVMe offload resume 前后对比优化器状态 checksum（exp_avg/exp_avg_sq/lr/scale）；空张量状态探针；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/8984（open）：重新加载 ZeRO ckpt（在 swap 文件拷贝后）；swap-in 前每个空状态按子组大小恢复 size（不分配内存），swapper 从 swap 文件读回；Muon 内存 buffer 载入既有 buffer
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/8984

### TRN-0610 `ds_zero12_stale_fp32_grad_unused_param` ZeRO-1/2 CPU offload 旧梯度重复施加

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-11-04

- **原因对象**：重计算/卸载 / deepspeed / FP32 梯度分区跨步清理缺失
- **原因行为**：reset_cpu_buffers 只清 norm_for_param_grads 与 local_overflow，不清 FP32 分区梯度；未运行参数的旧 slice 被 optimizer 再次施加并遭本步 clip 重缩放
- **影响对象**：模型权重；梯度（静默错误）
- **影响详情**：某窗口某可训参数全程无梯度时，optimizer 用上一窗口旧 slice 更新（且已被本步 clip 系数重新缩放）；该参数下一窗口运行则被边界 copy_ 覆盖而安全
- **改进措施**：检测 交替遮蔽某参数梯度（conditionally unused）对照 zero-grad 语义的参数更新；修复 待定（issue 2026-11-03 open，无修复 PR；正文讨论须在 optimizer 消费后清零，与 #8949 累积窗口互补）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8991；https://github.com/deepspeedai/DeepSpeed/pull/9018
- **关联**：var:TRN-0595

### TRN-0634 `deepspeed_offload_states_reload_stale_states` DeepSpeed offload/reload_states 恢复陈旧状态

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-06

- **原因对象**：重计算/卸载 / deepspeed / offload/reload_states 重挂
- **原因行为**：offload_states 替换状态张量后视图/链接不重挂，或 reload 从首次 pinned 缓冲恢复：ZeRO-1/2 fragment 指向旧设备副本，ZeRO-3 恢复旧 pinned 值——训练静默接着旧参数跑。
- **影响对象**：优化器状态；模型权重（静默错误）
- **影响详情**：ZERO-1/2：offload(include=[optim_states]) 释放 0 字节、getters 返回 offload 前旧值或抛 TypeError；ZERO-3：pin 变化后 reload 参数回退到上次 offload 值（lr 1e-2 偏差至 1e-2）
- **改进措施**：检测 offload/reload 循环后对比参数与优化器状态 bit 一致性（修复 PR 附带前后对照）；监控 reload 后首个 step 的 param norm 突变；修复 修复 PR https://github.com/deepspeedai/DeepSpeed/pull/9015 （open 2026-11-04）与 https://github.com/deepspeedai/DeepSpeed/pull/9016 （open 2026-11-04）：#9015 修 ZeRO-3 frozen 参数映射+reload 一致性；#9016 修 ZeRO-1/2 fragment 视图重挂；均未合入未发布
- **来源**：https://github.com/deepspeedai/DeepSpeed/pull/9015；https://github.com/deepspeedai/DeepSpeed/pull/9016

### TRN-0838 `megatron_param_offload_d2h_resize_race` Megatron 参数 offload D2H 未同步即释放显存

`故障` · `active` · `shared` · `documented` · `var` · 发现 2026-12-01

- **原因对象**：重计算/卸载 / megatron-lm / ParamGradBuffer offload
- **原因行为**：offload_to_cpu 先发 non_blocking D2H 到 pinned CPU，再立即 resize_(0) 释放源显存，无 event 同步；后续分配复用该显存，DMA 读到覆盖内容。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：参数 offload 后 CPU 快照整块变成复用值（128MB fp32 缓冲 33,554,432/33,554,432 元素变 -999.0，10/10 次），无异常；reload 把坏快照写回模型。
- **改进措施**：检测 offload 前后逐元素比对 CPU 快照与 GPU 参数；D2H 后立刻分配并填充新张量触发显存复用，再 stream.synchronize 回读。；修复 待定（issue open；维护者 2026-11-29 已在单卡隔离复现 race，建议 copy 后 record_event 并等 event 完成再 resize_(0)；stock 训练路径传 move_params=False 不经过该分支，未发布修复）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9851
- **关联**：var:TRN-0128

### TRN-0976 `megatron_optimizer_offload_restore_cuda_graph` Megatron 优化器 offload 破坏 CUDA graph

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：重计算/卸载 / megatron-lm / OptimizerCudaGraphWrapper
- **原因行为**：offload_to_cpu/restore_from_cpu 重分配参数与优化器状态地址，OptimizerCudaGraphWrapper 捕获图仍重放旧地址，可致 CUDA Graph UAF 与权重静默污染。
- **影响对象**：模型权重；优化器状态（静默错误）
- **影响详情**：启用 --optimizer-cuda-graph 与 --rl-offload-optimizer-during-inference 时，offload/restore 后捕获图仍指向旧地址，可能无报错污染权重或 UAF；PR #10484 未覆盖该路径。
- **改进措施**：检测 开启 optimizer cuda graph + RL offload 后，对比 restore 前后张量 data_ptr 与关闭 graph 的权重轨迹，检查图指针是否重置。；修复 待定（#10679 open；作者称 open PR #10484 不处理该路径，未核实修复）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/10679

### TRN-1081 `deepspeed_hybrid_engine_offload_stale_decode_graph` DeepSpeed HybridEngine offload 图未失效

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：重计算/卸载 / deepspeed / HybridEngine offload
- **原因行为**：HybridEngine 继承 offload_states/reload_states 未失效 DecodeGraphCache 也未重挂 inference_container 的融合 qkvw；重载后图回放旧地址、权重脱钩
- **影响对象**：输出内容；训练信号（静默错误）
- **影响详情**：单 GPU GPTNeo ZeRO-1+graph_capture：offload/reload 后 bit16 地址迁移，qkvw 与 q_proj alias_diff=0.25；图回放 [1,2,3,4,4,0,0,0,0] vs eager [1,2,3,4,4,4,4,4,4]
- **改进措施**：检测 在 hybrid_engine+enable_graph_capture 下 offload_states 前后比对 qkvw 与 q_proj 别名、图回放与 eager 生成 token；检查 _decode_graphs 是否失效。；修复 待定（issue #9353 open，2026-12-21，给出 offload_states/reload_states override 建议 diff：invalidate DecodeGraphCache 并 reset_params；未见 PR）
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9353

## RL训练回路

### TRN-0011 `bf16_vs_fp16_rl_engine_mismatch` RL rollout 引擎与 trainer 精度不一致致 logprob 失配

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 NUM.02

- **原因对象**：RL训练回路 / 通用 / rollout 引擎与 trainer 数值精度
- **原因行为**：RL 的 rollout 引擎与 trainer 常一边用 BF16、一边用更激进的核，两侧对同一权重和序列的计算不一致；BF16 的大动态范围不保证两边算得一样。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：同权重同序列的 token logprob 出现差值 δₜ，极端 token 的 |δₜ| 可达 O(1)，足以掀翻 GRPO 训练。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2510.26788；https://arxiv.org/abs/2605.14220

### TRN-0021 `bf16_reward_rounds_away_group_baseline` BF16 reward 在组统计前被舍入，GRPO 组基线被抹平

`故障` · `active` · `rl` · `verified` · `var` · 发现 2026-09-12 · 旧号 NUM.12

- **原因对象**：RL训练回路 / openrlhf / 组统计 reward dtype 继承
- **原因行为**：组 advantage 统计直接继承 reward dtype，BF16 reward model 输出在组中心化前已被舍入，组内差小于 BF16 ULP 时基线被舍入掉：[1,1,1,1.0078125] 得≈[0,0,0,2]。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：使用 BF16 reward model 时无 crash，组内小幅 reward 差被抹平，GRPO 组相对信号劣化为阶跃（全零或放大），PPO 梯度改变、细粒度偏好学习静默失效；integer reward 在组统计/分数惩罚下失败，FP16 常数组可产生 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1334
- **关联**：var:TRN-0011

### TRN-0059 `zero3_lazy_teacher_init_reads_partitioned_state` trl SDPO teacher 在 ZeRO-3 分片后初始化读空 shard

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-21 · 旧号 CKPT.10

- **原因对象**：RL训练回路 / trl / PEFTAdapterEMACallback
- **原因行为**：该回调在 on_train_begin() 才创建 SDPO teacher adapter，此时 student 已被 ZeRO-3 分片，get_peft_model_state_dict() 读到未 gather 的空分区。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：teacher 与 EMA shadow 从空张量初始化（实测 28 个 adapter tensor numel()==0），训练照常、蒸馏目标从错误 anchor 出发；另一面：分片后插入的新参数脱离 ZeRO instrumentation，首个 forward 即崩。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6828

### TRN-0065 `async_rollout_buffer_state_lost_on_resume` 异步 RL resume 丢在途 rollout，prompt 被跳过或重复

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-06 · 旧号 CKPT.16

- **原因对象**：RL训练回路 / openrlhf / 异步 rollout 缓冲与 resume 契约
- **原因行为**：resume 只存 dataloader/模型/优化器、不存在途 rollout：OpenRLHF 的 rollout 缓冲不入 ckpt 且 loader 耗尽后被误清；verl 异步 trainer 恢复时无条件补交 warmup 批。
- **影响对象**：训练样本流；可用性/进度（静默错误）
- **影响详情**：ckpt 与指标正常、run 继续，但已生成未训练的 rollout 永久丢失，prompt 被跳过或重复，生成批边界结束的 episode 整段重放甚至无限循环；verl 相对未抢占 run 静默跳过 prompt 并超填 in-flight 窗口。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1322；https://github.com/OpenRLHF/OpenRLHF/pull/1323；https://github.com/OpenRLHF/OpenRLHF/issues/1320；https://github.com/OpenRLHF/OpenRLHF/pull/1321；https://github.com/verl-project/verl/issues/7759；https://github.com/verl-project/verl/pull/7762
- **关联**：var:TRN-0057

### TRN-0092 `secondary_eos_mask_misclassifies_terminated` GRPOTrainer 只认主 EOS id，多 EOS 模型边界错判

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-04 · 旧号 DATA.10

- **原因对象**：RL训练回路 / trl / GRPOTrainer EOS 边界判定
- **原因行为**：GRPOTrainer 判定 completion 边界只认 tokenizer.eos_token_id 单值，忽略 generation_config 里的次级 EOS id，EOS mask、截断率指标等四个消费点均错位。
- **影响对象**：训练样本流；训练信号；指标/日志（静默错误）
- **影响详情**：多 EOS 模型（Phi-3.5、Gemma-3、Qwen3）以次级 EOS 结束时：终止后 token 留在 loss；正常终止被记为截断（clipped_ratio≈0.97）；开 mask_truncated_completions 时几乎全部样本被掩掉，RL 零学习信号且无报错。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7039；https://github.com/huggingface/trl/issues/8566；https://github.com/huggingface/trl/issues/8758
- **关联**：var:TRN-0178

### TRN-0093 `minillm_advantage_mask_checks_wrong_tensor` MiniLLM 掩码查错张量，advantage 被 padding 污染

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-06 · 旧号 DATA.11

- **原因对象**：RL训练回路 / trl / MiniLLM advantage 计算
- **原因行为**：completion mask 判 input_ids!=-100，而 -100 写在 labels，mask 恒全 1；长度归一化把掩位填 1e-4 混入分母；gamma 折扣按绝对位置而非 i−t 索引。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：无crash：pad位reward被折进advantage，大小随batch padding量变化（reward=1.0、γ=1.0时单token pad到512得0.9514而非1.0），更新方向随batch组成漂移；gamma缺陷使后段token被指数级压制，或下溢致NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7044；https://github.com/huggingface/trl/issues/6626；https://github.com/huggingface/trl/issues/7295
- **关联**：var:TRN-0085

### TRN-0152 `train_infer_router_desync` MoE RL 中训练重算与 rollout 的 router 决策不一致

`故障` · `active` · `pretrain；rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 MOE.03

- **原因对象**：RL训练回路 / 通用 / 训练重算与 rollout 的路由决策
- **原因行为**：训练 mini-step 重算时的 router 决策（top-k、jitter）与 rollout 时不一致，同一权重在训练侧与推理侧走不同的专家组合。
- **影响对象**：训练轨迹；输出分布（质量退化）
- **影响详情**：同权重的 MoE 在 RL 中等效于另一张稀疏图，reward 先升后塌。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2510.11370；https://arxiv.org/abs/2610.21682

### TRN-0159 `colocate_reload_swallows_post_load_processing` ms-swift 重载吞掉 vLLM 后处理异常，rollout 用未处理权重

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-13 · 旧号 MOE.10

- **原因对象**：RL训练回路 / ms-swift / vLLM 权重重载的宽 except 处理
- **原因行为**：finish_vllm_weight_reload 用裸 except 包住 vLLM 权重后处理；Megatron colocate 路径传入 int 型 CUDA ordinal 而非 torch.device，后处理抛异常即被吞掉。
- **影响对象**：模型权重；输出分布（静默错误）
- **影响详情**：无 crash、无日志，训练照常推进；Megatron colocate 路径每次 weight reload 后，rollout 引擎在未做 packing、MoE fusion、量化 prep 的权重上采样，生成分布静默偏离训练策略。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10098
- **关联**：var:TRN-0156

### TRN-0177 `bypass_mode_token_mean_divides_by_prerejection_count` verl 拒采 bypass 模式 token-mean 分母用拒采前计数

`故障` · `active` · `rl` · `verified` · `var` · 发现 2026-10-10 · 旧号 LOSS.13

- **原因对象**：RL训练回路 / verl / rollout_rs bypass 分母计数
- **原因行为**：bypass 模式逐 micro-batch mask 被拒 token，但 batch_num_tokens 在拒采前已算好，token-mean 下 loss 为 kept token loss 和除以拒采前 token 数。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：rollout_rs bypass + loss_agg_mode=token-mean 时 loss 与梯度按 kept 比例缩小（各 keep 7/8 时 0.3199 vs 正确 0.3656），有效学习率随拒绝率动态缩水，无任何指标可见；decoupled 模式不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/8176
- **关联**：var:TRN-0173

### TRN-0182 `left_pad_scoring_uses_arange_positions` trl 左 pad 打分不传 position_ids，与采样位置分歧

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-08-20 · 旧号 SFT.05

- **原因对象**：RL训练回路 / trl / 打分路径 position_ids 缺失
- **原因行为**：左 pad batch 打分 logprob 时不传 position_ids，模型回落 torch.arange，pad 行位置整体平移；而 generate() 由 mask 推位置，采样与打分用两套位置。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：对 RoPE 模型无影响；对 ALiBi、学习式/绝对位置编码模型，左 pad 行 logprob 全错且偏移随 pad 宽度增长（gpt2 实测 max|Δlogp|=11.7）。OnlineDPO/XPO/Nash-MD 受影响、PPO 正确；无 crash、无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6800

### TRN-0194 `format_reward_hacking` 格式奖励权重过大，策略专刷格式分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RWD.01

- **原因对象**：RL训练回路 / 通用 / 格式奖励与正确性奖励权重
- **原因行为**：奖励设计中格式分（XML 标签、think 块）的权重大于正确性分。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：策略专门优化格式：格式分趋于 1、任务分趋于 0，总 reward 看起来在上涨。常见于 RLVR / R1 复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：RLVR / R1 复现中的常规失败；

### TRN-0195 `length_reward_explosion` GRPO序列级平均致更长错误回答惩罚不足、回复冲顶max_tokens

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RWD.02

- **原因对象**：RL训练回路 / 通用 / GRPO 序列级 loss 归一化
- **原因行为**：GRPO 的序列级平均让更长的错误回答受到的惩罚不足。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：策略把回复拉到 max_tokens 并重复，平均长度冲顶，下游分数掉到 0；无 NaN。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2503.20783

### TRN-0196 `reward_model_overoptimization` 策略过度优化奖励模型的虚假特征

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RWD.03

- **原因对象**：RL训练回路 / 通用 / 奖励模型 / rubric judge
- **原因行为**：奖励模型（或 rubric judge）含有虚假特征、与真实目标不一致，策略过拟合这些特征。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：代理奖励（RM/训练 judge 分）单调上升，人类/黄金评测变差或先峰后降；Rubric Dropout 实测 GRPO+rubric judge 下 HealthBench-Hard −3、ResearchQA −22。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2608.11669

### TRN-0197 `tool_schema_constraints_silently_weakened` verl 工具 schema 序列化静默丢弃 JSON Schema 约束

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-22 · 旧号 RL-RWD.04

- **原因对象**：RL训练回路 / verl / 工具 schema Pydantic 载体
- **原因行为**：OpenAIFunctionToolSchema 的 Pydantic 载体只声明少数键，model_dump() 把 minimum/maximum/additionalProperties 等未声明键整键丢弃。
- **影响对象**：输入编码（静默错误）
- **影响详情**：工具调用仍正常解析执行、训练无异常，但渲染进 prompt 的工具契约被削弱（如 limit≤128、offset≥0 约束消失）；@function_tool(schema=...) 同样丢失。reward 只认调用成功时越界参数可成得分路径（推断）。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7505；https://github.com/verl-project/verl/pull/7766

### TRN-0198 `prefilled_tag_reward_dead_zone` 模板预填 <think> 使 think_format_reward 恒为 0

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-29 · 旧号 RL-RWD.05

- **原因对象**：RL训练回路 / trl / think_format_reward 锚定正则
- **原因行为**：模板在 generation prompt 末尾预填 <think>，GRPO 送 reward 的 completion 只含生成 token，而 think_format_reward 的锚定正则要求以 <think> 开头。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：使用预填模板（如 DeepSeek-R1-Distill）时该 reward 通道全程为 0.0，无报错无警告；若组内其他 reward 也无区分则 advantage 全 0。reward 恒 0 易被误读为模型没学会格式。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6966

### TRN-0199 `reward_tokenizer_vocab_mismatch_silent_scores` trl XPO/NashMD 把策略 token id 直接喂给 RM 打分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-30 · 旧号 RL-RWD.06

- **原因对象**：RL训练回路 / trl / XPO/NashMD get_reward 输入
- **原因行为**：XPO/NashMD 的 get_reward() 把策略 token id 直接送入 RM，不做 re-tokenize；XPO 不用 reward_processing_classes，NashMD 硬编码策略 tokenizer。
- **影响对象**：训练信号；输入编码（静默错误）
- **影响详情**：RM 词表更小时则 embedding IndexError；同词表时即落入静默面，RM 对错位 token 打分，reward 量级正常但语义无效，reward 曲线照样能涨。Llama RM + Qwen policy 命中；同 model id 的 CI 测试不可见。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/6952；https://github.com/huggingface/trl/pull/6955；https://github.com/huggingface/trl/issues/6951

### TRN-0200 `verifier_error_group_correlation_sign_flip` GRPO 组内 verifier 误差相关致 advantage 符号翻转

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-10 · 旧号 RL-RWD.07

- **原因对象**：RL训练回路 / 通用 / GRPO 组相对 advantage 估计器
- **原因行为**：组相对 advantage 把同一 verifier 对组内 completion 的打分当独立测量做中心化，而组内 verifier 错误相关（ρ=0.530），8 样本组有效样本量仅 1.70
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：无 crash、无 NaN，reward 与训练指标正常；四种 rule-based verifier 重放下 0.83% 的组至少一条 advantage 符号翻转，策略被推向 verifier 错判方向，多采样去噪效率比名义低约 4.7 倍
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.06386

### TRN-0201 `unscored_rollout_defaults_to_zero_reward` trl OpenReward 未打分 rollout 与真实 0 分同值

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-24 · 旧号 RL-RWD.08

- **原因对象**：RL训练回路 / trl / OpenReward env.reward 默认值
- **原因行为**：environment.py 把 self.reward 初始化为 0.0，仅在打分工具返回非 null 时覆写，默认 reward 函数无条件返回 env.reward，未打分哨兵与合法 0 分坍缩成同一值
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：放弃、撞 max_tool_calling_iterations 或工具调用全抛异常的 rollout 被当真实 0 分参与 advantage，unscorable_mask 剔除失效，产生方向性梯度偏置，无 crash；PR #7467 合并后自定义 reward 函数仍受影响
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7364；https://github.com/huggingface/trl/pull/6430；https://github.com/huggingface/trl/pull/7371；https://github.com/huggingface/trl/pull/7467；https://github.com/huggingface/trl/pull/7541

### TRN-0202 `math_verifier_symmetric_unit_erasure` OpenRLHF 数学 grader 对称擦除单位，单位错判为正确

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-25 · 旧号 RL-RWD.09

- **原因对象**：RL训练回路 / openrlhf / grade_answer 的 _normalize
- **原因行为**：_normalize 对 gold 与 prediction 各自独立执行同一单位擦除 re.sub 循环，再比较擦除后的字符串，从不检查两侧单位是否一致（继承自 prm800k grader）
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：无 crash；5 hours 对 5 minutes、10 meters 对 10 miles 等均判 1.0，数值对单位错的样本获得与正样本同量级的正 advantage，单位正确性维度零梯度；shipped 示例 reward 脚本可达
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1364

### TRN-0203 `grpo_group_std_zero` GRPO 组内奖励全相同致 std 为 0 而除零或零信号

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-ADV.01

- **原因对象**：RL训练回路 / 通用 / GRPO advantage 组内 std 归一
- **原因行为**：一组 rollout 奖励全相同（全对或全错）时组标准差为 0，实现直接相除，或悄悄跳过该组却仍占 batch
- **影响对象**：训练信号；训练轨迹（数值异常）
- **影响详情**：直接相除时出现 Inf/NaN，一步毒化训练；跳过时该 prompt 零学习信号，表现为在训但学不到难题
- **改进措施**：检测 待定；修复 待定
- **来源**：https://huggingface.co/docs/trl/en/grpo_trainer

### TRN-0204 `grpo_std_difficulty_bias` GRPO 用组内 std 归一放大低方差题 advantage

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-ADV.02

- **原因对象**：RL训练回路 / 通用 / GRPO advantage 组内 std 归一
- **原因行为**：用组内标准差除 advantage，低方差题（几乎全对或全错）的 advantage 被放大
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：模型在已经会的题上步子过大，难题信号被压制
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2503.20783

### TRN-0206 `drop_group_ignores_nonbinary_std` OpenRLHF 动态过滤只判全 0/1，近零 std 组漏过

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-17 · 旧号 RL-ADV.04

- **原因对象**：RL训练回路 / openrlhf / dynamic filtering 无对比组判定
- **原因行为**：动态过滤「无对比」组时只检查奖励是否全 0 或全 1，未看标准差，非二值奖励下 std≈0 的组不会被丢弃
- **影响对象**：训练信号（静默错误）
- **影响详情**：软奖励任务里几乎同分的组仍进入更新，带来噪声 advantage
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1270
- **关联**：var:TRN-0203

### TRN-0207 `flat_group_zero_learning_signal` 零对比组无学习信号，OpenRLHF 过滤可清空整批经验

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-17 · 旧号 RL-ADV.05

- **原因对象**：RL训练回路 / openrlhf / 零对比组及 _generate_vllm 过滤
- **原因行为**：全对/全错组对 GRPO 是零对比；dynamic filtering 在 prompt loader 耗尽后拒绝一组时，_generate_vllm() 返回空列表，丢弃已累积的 accepted_experiences
- **影响对象**：训练样本流；可用性/进度（静默错误）
- **影响详情**：有效 batch 远小于名义 batch、进度虚标；小数据集上开启过滤的 shipped DAPO/REINFORCE recipe 可能清空唯一生成 batch，0 次 optimizer update 而 run 仍正常走完
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1310
- **关联**：var:TRN-0203

### TRN-0208 `replay_buffer_shape_contract_degenerates` trl GRPO replay buffer 形状契约错配致内容错位

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-23 · 旧号 RL-ADV.06

- **原因对象**：RL训练回路 / trl / GRPOWithReplayBuffer 形状契约
- **原因行为**：调用路径传 1-D (B,) 张量，update_with_replay_buffer 假设 (num_groups, num_generations) 2-D，组筛选与优先级退化成整批标量
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：每批只有组 0 进 buffer，存单样本 advantage 冒充整组；替换仅在整批零方差时触发，其余行沿用他人 advantage；run 无报错继续训练，单测用手搓 2-D 张量故 CI 全绿
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6804

### TRN-0209 `singleton_group_vectorized_zero_path` verl rloo_vectorized 将单样本组 advantage 清零

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-30 · 旧号 RL-ADV.07

- **原因对象**：RL训练回路 / verl / rloo_vectorized 单样本组掩码
- **原因行为**：向量化版用 loo * (c > 1) 把单样本组行乘成 0，而标量版 if response_num > 1 让其保留原始分数；等价测试断言每组 ≥2 样本，恰好绕开该情形
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：rollout.n=1 时 advantage 全零，RLOO run 无报错、无 NaN、指标齐全但永远不学习；过滤后只剩一条的 ragged 组中，幸存样本同样拿不到梯度
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7581；https://github.com/verl-project/verl/issues/7793
- **关联**：var:TRN-0203

### TRN-0210 `guess_path_spurious_advantage` GRPO 结果 advantage 无法区分猜中与推理而强化猜测

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 RL-ADV.08

- **原因对象**：RL训练回路 / 通用 / GRPO 组内 outcome advantage
- **原因行为**：组内 advantage 只看 outcome reward 统计，靠猜命中与靠推理命中正确答案的 rollout 拿到相同高 advantage，正确信号混入与能力无关的猜测分量
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：reward 曲线上涨、benchmark 分数可能也涨，但策略能力构成漂移、guess-like 行为被强化；见于 bounded-answer 小候选集、open-answer 的 bounded 子题与搜索 agent 多路径撞对
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.04063

### TRN-0211 `filter_metric_predicate_mismatch_phantom_advantage` GRPO 动态采样按 shaped 分过滤放行全失败组致伪优势

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-16 · 旧号 RL-ADV.09

- **原因对象**：RL训练回路 / verl / 动态采样 filter metric 谓词
- **原因行为**：动态采样的 filter metric 可配置为 shaped 训练分；复合 shaped reward 下全失败组内仍有非零离差而被判“有对比”放行，std 归一化把 shaping 差异提升为满幅 advantage。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：无 crash、指标看似正常推进，策略在全错解组上学习格式/过程分差异；同预算终值 EM 0.160，而按 accuracy 过滤为 0.763；filter refill 次数（0 vs 29/40 步）是唯一可观测异常。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.13866

### TRN-0212 `pfppo_v1_resampled_advantage_trajectory_mispair` verl v1 PF-PPO 重采样后 advantage 写回与轨迹错配

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 RL-ADV.10

- **原因对象**：RL训练回路 / verl / v1 _compute_advantage 写回
- **原因行为**：PF-PPO 有放回重采样整批后，v1 _compute_advantage 从 TransferQueue 取原始行序的 response_mask，再把重采样后的 advantages/returns 按原键写回，原轨迹仍留原位
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：use_pf_ppo=true 且走 GAE 路径时无异常，策略梯度把 credit assignment 赋给错误轨迹；来源仅有 CPU 复现，未提供长程训练回报或任务指标实测
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7956

### TRN-0213 `vectorized_grpo_intermediate_rewards_pollute_group_stats` verl grpo_vectorized 中间输出重复 reward 污染组统计

`故障` · `active` · `rl` · `verified` · `var` · 发现 2026-10-10 · 旧号 RL-ADV.11

- **原因对象**：RL训练回路 / verl / grpo_vectorized 估计器分组
- **原因行为**：grpo_vectorized 跳过 session-aware 路径，多输出 session 的 reward 被复制到每个中间输出后进组统计，同一 session 在均值/标准差中被计 n 次，advantage 按中间输出计算
- **影响对象**：训练信号（静默错误）
- **影响详情**：无 crash；多轮 agent session 中长 session 的 reward 被超权，中间与最终输出的 advantage 错配甚至翻号（实例 −0.104→+0.320）
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/8100
- **关联**：var:TRN-0209

### TRN-0215 `reverse_kl_as_loss_wrong_is_weight` OpenRLHF reverse-KL 损失的梯度与 IS 权重写错

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-KL.02

- **原因对象**：RL训练回路 / openrlhf / reverse-KL 损失及 IS 权重
- **原因行为**：把 reverse-KL 当损失时，梯度形式和 off-policy 重要性权重写错，更新指向错误的散度
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：KL 项在下降但策略并不靠近参照策略，或反过来
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1309

### TRN-0216 `entropy_collapse_to_repetition` RL 策略熵塌缩致解码陷入重复循环

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-KL.03

- **原因对象**：RL训练回路 / 通用 / RL 训练的策略熵动力学
- **原因行为**：RL 训练中策略熵塌缩（原文未给出具体实现缺陷）
- **影响对象**：输出内容；训练轨迹（质量退化）
- **影响详情**：解码陷入重复循环、文本不可用，而 reward 或格式分仍高；常与长度爆炸一起出现
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：GRPO 失败复盘（Interconnects / R1-zero-like）。

### TRN-0218 `entropy_bonus_unscaled_logits_temperature_split` OpenRLHF entropy bonus 用未除温度的 logits 计算

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-06 · 旧号 RL-KL.05

- **原因对象**：RL训练回路 / openrlhf / Actor.forward 熵计算时序
- **原因行为**：compute_entropy 在 logits 原地除以 rollout.temperature 之前调用，entropy 基于 softmax(logits)，而训练策略与 vLLM 采样器基于 softmax(logits/T)
- **影响对象**：训练信号；指标/日志（静默错误）
- **影响详情**：无 crash；T≠1 时 entropy 项系统性错值（T=0.5 每 token 偏差达 1.03 nats），T<1 高估、T>1 低估，探索/坍缩平衡调不对，entropy_loss 曲线也在报错值
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1319

### TRN-0219 `kl_estimator_choice_varies_by_trainer` trl RLOOTrainer 仍用高方差 k1 KL 估计器

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-07 · 旧号 RL-KL.06

- **原因对象**：RL训练回路 / trl / RLOOTrainer KL 估计器
- **原因行为**：trl RLOOTrainer 仍用高方差的 k1 式 KL 估计，而 GRPOTrainer 用低方差 k3 近似（PPOTrainer 已在 PR #3240 切换）；同一仓库、同一 KL 语义下估计器选择未对齐。
- **影响对象**：训练信号（静默错误）
- **影响详情**：RLOO 的 KL 信号噪声更大，KL 惩罚实际强度时紧时松；跨 trainer 比较 KL 系数时会把估计器差异误当成算法/任务差异；无 crash，数值有限。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7086
- **关联**：var:TRN-0255

### TRN-0220 `k3_clip_saturates_but_gradient_nans` OpenRLHF k3 KL 先 exp 后 clamp 致反向 NaN 梯度

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-09-12 · 旧号 RL-KL.07

- **原因对象**：RL训练回路 / openrlhf / k3 KL 估计器 clamp 位置
- **原因行为**：k3 KL 估计器在 exp 之后才对输出 clamp：极端 log-prob 差经 exp 变 inf，返回值被拉回有限，但 autograd 图中 exp 留下 0×inf 型 NaN 梯度
- **影响对象**：梯度；模型权重（数值异常）
- **影响详情**：无 crash、KL 指标正常有限，但 grad_norm 突然 NaN，一次 KL 正则更新即污染参数；off-policy 漂移或 rollout-train 失配大、log-prob 差极端时更易触发
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1335

### TRN-0221 `sequence_mean_is_weight_broadcast_to_token_kl` trl 序列级 IS 权重广播到 token 级 KL 产生伪梯度

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-16 · 旧号 RL-KL.08

- **原因对象**：RL训练回路 / trl / GRPOTrainer KL 偏置校正权重
- **原因行为**：KL 偏置校正用 exp(log_importance_weights) 乘 per-token KL；sequence 级 IS 下该权重是序列均值 (B,1)，广播到 (B,T) 后梯度多出伪项
- **影响对象**：梯度；训练轨迹（静默错误）
- **影响详情**：无 crash、loss 正常下降，但每个 token 的 KL 惩罚梯度带全序列聚合的伪分量，KL 约束方向系统性偏移；该开关默认开启，sequence 级 IS 配置下默认即中招
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/6594；https://github.com/huggingface/trl/issues/6586；https://arxiv.org/abs/2608.02786

### TRN-0222 `fp8_noise_clips_negative_tokens_out_of_trust_region` 全管线 FP8 噪声使负 advantage token 被 clip 屏蔽

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-23 · 旧号 RL-KL.09

- **原因对象**：RL训练回路 / 通用 / 全管线 FP8 下的 ratio clip
- **原因行为**：训练侧与 rollout 侧 FP8 量化噪声逐级复合进 importance ratio，使其系统性偏移，负 advantage token 被不成比例地推出 trust region，梯度被错误归零
- **影响对象**：训练信号；梯度；训练轨迹（质量退化）
- **影响详情**：无 crash、无 NaN；训练中期 entropy 涌现式激增并输出乱码，病态输出得不到惩罚且随训练累积；BF16 rollout + FP8 trainer 无此不稳定
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.22870

### TRN-0223 `tim_rollout_trainer_logprob_delta` rollout 与 trainer 对同一序列 logprob 不一致（TIM）

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RO.01

- **原因对象**：RL训练回路 / 通用 / rollout 与 trainer 概率失配
- **原因行为**：rollout 引擎（vLLM/SGLang）与 trainer（FSDP/Megatron）因核实现不同和非 batch-invariant 归约，对同一权重同一序列给出不同 token 概率
- **影响对象**：输出分布；训练轨迹（质量退化）
- **影响详情**：δ=log π_train−log π_rollout 均值小、极值可达约 1.0，甚至 argmax 翻转；REINFORCE 下仅 TIM 就使 MoE 验证奖励从 0.29 掉到 0.07，零错配的 VeXact 升到 0.53
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.14220；https://arxiv.org/abs/2604.07853；https://arxiv.org/abs/2606.29526；https://arxiv.org/abs/2602.01826；https://arxiv.org/abs/2606.09821；https://arxiv.org/abs/2601.18150；https://arxiv.org/abs/2512.23087；https://arxiv.org/abs/2511.17826；https://arxiv.org/abs/2607.15810；https://arxiv.org/abs/2609.22870；https://arxiv.org/abs/2609.20807；https://arxiv.org/abs/2609.32444；https://github.com/huggingface/trl/issues/8644

### TRN-0224 `recompute_vs_bypass_objective_skew` π_old 取 recompute 或 bypass 都会扭曲优化目标

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RO.02

- **原因对象**：RL训练回路 / 通用 / π_old 取法 recompute/bypass
- **原因行为**：recompute 以 trainer 重算值作分母，使优势加权的零中心贡献对正负样本不对称扭曲；bypass 以 rollout 作分母，但分子与 ∇logπ 仍在 trainer 数值景观上
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：recompute 可把奖励塌到近 0；bypass 奖励掉到约 0.4，且不一定伴随 loss 尖峰，更新到 rollout 侧不兑现；PPO clip 盖不住
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.14220

### TRN-0225 `seq_mask_tis_skips_token_clamp` OpenRLHF seq-mask-tis 不 clamp 致梯度溢出

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RO.03

- **原因对象**：RL训练回路 / openrlhf / seq-mask-tis 系数计算
- **原因行为**：注释称序列几何平均只做过滤、系数仍走 token TIS，实现却对 exp(rollout_log_ratio) 不做 clamp，极端 off-policy 下 exp 溢出
- **影响对象**：梯度（数值异常）
- **影响详情**：中等比值已偏离文档语义；极端时接受序列得 inf 梯度、拒绝序列得 0*inf=NaN，单条陈旧序列毒化整步 PPO；opt-in 但一开就中招
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1295

### TRN-0226 `gspo_ratio_exponent_overflow` OpenRLHF GSPO 序列级比值指数溢出

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-17 · 旧号 RL-RO.04

- **原因对象**：RL训练回路 / openrlhf / GSPO 序列级重要性比
- **原因行为**：GSPO 序列级重要性比把对数比乘长度再 exp，未对指数设界
- **影响对象**：梯度（数值异常）
- **影响详情**：长回复一步即出现 inf/NaN 非有限梯度；与 #1295 相邻但位于另一条分支
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1293
- **关联**：var:TRN-0225

### TRN-0227 `moe_router_not_replayed` MoE RL 未回放 rollout 路由，verl 回放配置键失效

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-17 · 旧号 RL-RO.05

- **原因对象**：RL训练回路 / verl / MoE 路由回放配置
- **原因行为**：训练侧未回放 rollout 的 MoE 路由，top-k 专家集合可与推理侧不一致，IS 校正的是错误计算图；verl 文档所教的 actor.router_replay.mode 为死键，引擎不读。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：MoE RL 比 dense 更早崩塌；按官方 Ascend 文档配置时 routing replay 静默为 disabled，无报错，大 MoE 的 train/infer 路由不一致无人拦截。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2510.11370；https://github.com/verl-project/verl/issues/7463；https://github.com/verl-project/verl/pull/7805
- **关联**：var:TRN-0152

### TRN-0228 `untruncated_is_heavy_tail` 重要性权重未截断，训推错配的重尾变成重尾比率

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-RO.06

- **原因对象**：RL训练回路 / 通用 / 重要性采样权重截断
- **原因行为**：重要性权重未做截断，训推错配（TIM）的重尾 δₜ 直接变成重尾的重要性比率。
- **影响对象**：训练信号；梯度（质量退化）
- **影响详情**：偶发巨大梯度；改用 TIS + 基于 r_corr 的序列拒绝虽可贴近零错配基线，但会有大量样本被拒，有效数据远小于名义 batch。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.14220

### TRN-0229 `nucleus_truncation_is_bias` 截断采样 logprob 口径不一致致 IS ratio 偏置

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-19 · 旧号 RL-RO.07

- **原因对象**：RL训练回路 / trl / rollout/trainer logprob
- **原因行为**：top_p/top_k/min_p 截断采样时 vLLM 返回截断后重归一化分布的 logprob，trainer 重算全词表 log-softmax，温度对称处理而截断没有；AsyncGRPO 还直接拿它作 old_log_probs。
- **影响对象**：训练信号（静默错误）
- **影响详情**：无 NaN、无 clip 迹象，IS ratio 带逐 token 恒负偏置，off-policy 校正系统性失真；AsyncGRPO 中策略未动时 coef_1 即等于幸存质量（top_p=0.7→0.7），负优势 token 的 clip 每步误触发。
- **改进措施**：检测 待定；修复 AsyncGRPO 修复方向（PR #7627，open 未 merge）：trainer 侧按与 sampler 相同的 top-k/top-p 候选集重归一化 log-probs（vLLM --return-sampling-mask 返回候选集，keep-sampling-mask 策略，DeepSeek-V3.2/prime-rl 同路线）。https://github.com/huggingface/trl/pull/7627
- **来源**：https://github.com/huggingface/trl/issues/6789；https://github.com/huggingface/trl/issues/6945；https://github.com/huggingface/trl/pull/7627；https://github.com/huggingface/trl/issues/7865；https://github.com/huggingface/trl/issues/7914；https://github.com/huggingface/trl/issues/7936；https://github.com/huggingface/trl/issues/7954；https://github.com/huggingface/trl/pull/8145；https://github.com/huggingface/trl/pull/8139；https://github.com/huggingface/trl/issues/7915；https://github.com/huggingface/trl/issues/8835

### TRN-0230 `adapter_omitted_from_weight_sync` verl 异步 RL 的 LoRA adapter 从不进入权重同步

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-21 · 旧号 RL-RO.08

- **原因对象**：RL训练回路 / verl / checkpoint_engine 权重同步
- **原因行为**：checkpoint_engine 后端非 naive 且 LoRA merge=False（默认）时，每次权重同步推送的都是冻结的 base model，训练中的 LoRA adapter 从不传输。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：所有 async RL recipe 均受影响：rollout 整个 run 从初始策略采样，RL 循环被静默切断，错配随训练单调增长；loss 降、reward 动、grad_norm/entropy/ESS 看似合理且无警告。colocated（backend: naive）路径正常。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7495
- **关联**：var:TRN-0227

### TRN-0231 `fused_expert_view_frozen_at_capture` Megatron colocated RL 生成引擎使用捕获时冻结的陈旧专家权重

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-30 · 旧号 RL-RO.09

- **原因对象**：RL训练回路 / megatron-lm / colocated RL 专家 fused 张量
- **原因行为**：serving 侧在捕获时另行 fuse 了一份 expert 张量，distributed optimizer 只更新自身参数 buffer，这份独立张量的值冻结在捕获时刻，不随优化器写回刷新。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：colocated RL 的生成引擎一直用陈旧专家权重采样，训练侧却在更新当前策略：rollout 与 train 权重静默脱钩，RL 循环被切断，mismatch 随训练增长，无任何警告。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/NVIDIA/Megatron-LM/pull/6963
- **关联**：var:TRN-0230

### TRN-0232 `zero3_layout_mutation_not_persisted` DeepSpeed Hybrid Engine 的 QKV 布局互转未持久化

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-03 · 旧号 RL-RO.10

- **原因对象**：RL训练回路 / deepspeed / Hybrid Engine QKV 布局互转
- **原因行为**：Hybrid Engine 在 GatheredParameters 内就地改写 QKV 布局却未指定 modifier_rank，ZeRO-3 repartition 时修改不被持久化，交错 QKV 被推理层按连续布局解读。
- **影响对象**：模型权重；输出分布（静默错误）
- **影响详情**：rollout 用布局损坏的权重采样，训练侧重算的 logprob 与真实采样分布脱节，无 crash、无警告，易被误判为 RL 训坏；Pythia-410M + ZeRO-3 复现中 QKV max_abs=20.5625，首个不匹配在 layer-0 attention。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/8391；https://github.com/deepspeedai/DeepSpeed/pull/8392；https://github.com/verl-project/verl/pull/7986
- **关联**：var:TRN-0230

### TRN-0233 `decode_reencode_drifts_trajectory` rollout 的 decode/re-encode 使训练序列偏离采样

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-04 · 旧号 RL-RO.11

- **原因对象**：RL训练回路 / ms-swift / rollout decode/re-encode
- **原因行为**：多步 rollout 把引擎采样的 assistant token ids decode 成文本，构造后续历史或训练输入时再 re-encode；tokenization 非双射，round-trip 后的 token 序列不等于采样序列。
- **影响对象**：输入编码；训练信号（静默错误）
- **影响详情**：无 crash、无 NaN；logprob/IS ratio 带结构性偏置，策略按自己未产生过的序列更新，轨迹越长、工具轮次越多偏差越大，off-policy 校正补不齐；漂移点含特殊 token 拼接、空格归并、工具观察插入、多模态 chunk 重建。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/pull/10012
- **关联**：var:TRN-0223

### TRN-0234 `stale_completion_rolls_into_next_weight_version` verl Mooncake 权重同步复用 buffer，接收端读到上一版本张量

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-06 · 旧号 RL-RO.12

- **原因对象**：RL训练回路 / verl / Mooncake 权重同步 slot 回收
- **原因行为**：send_weights() 只消费最后一个 bucket 的 slot，转发 rank 的下游 slot 从不消费、barrier 也不清 marker，跨版本复用 buffer 时旧 marker 在接收者读完前释放它。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：传输 READ/WRITE 全部返回 success，接收 rank 却读到上一版本张量（复现中应为 2.0、实读 2.125）；rollout 用部分陈旧权重采样，与正在训练的策略静默错位，TIM/IS 校正失准。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/pull/7764
- **关联**：var:TRN-0230

### TRN-0236 `rollout_context_compression_conditions_diverged_history` rollout 中上下文压缩使训练条件历史与生成时不一致

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-07 · 旧号 RL-RO.14

- **原因对象**：RL训练回路 / 通用 / 压缩上下文 rollout 的训练线性化
- **原因行为**：agent harness 在 rollout 中压缩上下文（evict 旧轮次）使训练对象成为树，现有线性化不保真：保留最右路径导致 time-travel leakage，depth-first 重放与生成时条件序不一致。
- **影响对象**：训练样本流；训练轨迹（质量退化）
- **影响详情**：无 crash；agent RL 在训练条件不等于生成条件上更新，策略被优化去利用训练侧虚构的完整历史，部署侧（真实压缩）行为漂移；eviction 密度越高的长程 agent 任务偏差越大，与数值 TIM 叠加后更难归因。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2609.00865
- **关联**：var:TRN-0233

### TRN-0239 `vllm_encoder_cache_survives_weight_sync` trl 权重同步后未清 vLLM 多模态 encoder 缓存

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-14 · 旧号 RL-RO.17

- **原因对象**：RL训练回路 / trl / sync_weights 缓存重置
- **原因行为**：sync_weights 权重同步后只调 reset_prefix_cache() 清 KV 前缀缓存，未清 vLLM 对 vision encoder 输出（image embedding）的 per-image 缓存。
- **影响对象**：输出分布；隐状态（静默错误）
- **影响详情**：训练含 vision encoder 的多模态 RL 中，同一图像复现时命中旧权重算出的视觉 embedding，rollout 分布落后训练策略，IS/KL 在视觉条件上系统性失准，误差随同步周期与图像复现率增长；扰动 encoder 权重后 logprob 不变可复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7198

### TRN-0240 `vllm_sleep_resume_corrupts_rollout_weights` vLLM sleep/resume 周期损坏 verl rollout 权重

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-18 · 旧号 RL-RO.18

- **原因对象**：RL训练回路 / verl / vLLM sleep/resume 周期
- **原因行为**：colocated 模式默认 free_cache_engine=true，每次 weight sync 前后对 vLLM 执行 sleep(level=1)/resume，resume 重建的权重与刚同步的权重不一致；具体根因原文未定位。
- **影响对象**：模型权重；输出内容；训练信号（质量退化）
- **影响详情**：verl 0.8.0/vllm 0.28.0 从第二次 update_weights 起 rollout 输出变成多语言乱码，reward 与 advantage 全零且无报错，外观像 reward collapse；关闭 free_cache_engine 后 0 损坏。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7904

### TRN-0241 `weight_sync_ack_precedes_tp_barrier_buffer_reuse` ms-swift IPC 权重同步过早 ACK，共享 buffer 被提前复用

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-20 · 旧号 RL-RO.19

- **原因对象**：RL训练回路 / ms-swift / Ray Megatron IPC 权重同步 ACK
- **原因行为**：接收侧只做本进程 CUDA 同步，driver rank 在 TP barrier 前即发 ACK，发送端收到 ACK 就复用同一共享 buffer 写下一桶，慢 TP rank 可能仍在读上一桶。
- **影响对象**：模型权重；输出内容（静默错误）
- **影响详情**：若坐实：rollout 引擎收到名形合法但值被部分覆写的权重，静默在新旧混合参数上采样，无同步异常；环境症状为 Ray + Megatron GRPO 首次 rollout 后输出损坏（MI308X/ROCm、TP=4/PP=2）。该 race 是否即根因尚未端到端验证。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/modelscope/ms-swift/issues/10204

### TRN-0242 `kept_mass_shift_rejects_all_rollout_correction` verl 截断采样的 kept-mass 偏置使校正拒绝全部序列

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-09-26 · 旧号 RL-RO.20

- **原因对象**：RL训练回路 / verl / rollout.logprobs_mode 口径
- **原因行为**：默认向 vLLM 请求 processed_logprobs，截断采样下按保留集归一化，而 trainer 的 old_log_probs 按全词表 log-softmax，两者之差逐 token 带 log(kept mass) 偏置。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：Geo-RS/Seq-MIS 预设拒绝每条序列、actor 梯度恒 0：top_p=0.8 时 100/100 步全拒，reward 停在 0.13–0.14 而对照升至 0.83；只有通用 warning 与 advantages NaN，不点名原因；k3 预设下偏置不可见。
- **改进措施**：检测 待定；修复 修复方向（PR #8207，open 未 merge）：validate_config 在 rollout_is/rollout_rs 校正与截断采样+processed logprobs 组合时直接报错；批内全拒/全零权重时 warning 点名；ESS 除零改报 0.0。https://github.com/verl-project/verl/pull/8207
- **来源**：https://github.com/verl-project/verl/issues/8020；https://github.com/verl-project/verl/pull/8207
- **关联**：var:TRN-0229

### TRN-0243 `group_prefix_dedup_discards_tool_continuations` trl GRPO server 模式组内去重使工具多轮续写共用首个成员历史

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-09-27 · 旧号 RL-RO.21

- **原因对象**：RL训练回路 / trl / VLLMGeneration 组内去重
- **原因行为**：server 模式按 all_prompts[::num_generations] 做组内去重，默认组内前缀相同；工具调用第二轮起各成员历史互不相同，切片只保留首成员历史并以 n=num_generations 为全组采样后回填。
- **影响对象**：跨请求/跨样本数据；训练信号（静默错误）
- **影响详情**：无 crash、无 warning；其他成员续写在首成员的工具结果条件下采样，却按各自历史计 reward 与 logprob，组内方差被压扁、advantage 失真；触发于 server 模式、num_generations>1、多轮工具且首轮分叉，v0.26.0 起各版受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7416；https://github.com/huggingface/trl/pull/7418；https://github.com/huggingface/trl/issues/9138

### TRN-0245 `fp32_lm_head_not_applied_to_generation_backends` trl cast_lm_head_to_fp32 未作用于生成后端

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-09-29 · 旧号 RL-RO.23

- **原因对象**：RL训练回路 / trl / FP32 lm_head 生成路径
- **原因行为**：cast_lm_head_to_fp32 只接到训练打分路径：替换 head forward 时未禁用 autocast，generate 仍按 BF16 投影；构建 VLLMGeneration 时也不传 head dtype 覆盖。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：无 crash、无 warning；BF16 训练下 transformers 与 vLLM 生成后端都从 BF16 head 采样，训练侧 logprob 按 FP32 算，IS 权重与 KL 系统偏置；CPU repro 中 logits 误差 3.7e-4。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7430；https://arxiv.org/abs/2510.13786

### TRN-0247 `resume_step_modulo_gating_skips_rollout_weight_sync` trl IWOPDTrainer resume 后取模门控跳过权重同步

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-10-09 · 旧号 RL-RO.25

- **原因对象**：RL训练回路 / trl / IWOPDTrainer vLLM 同步门控
- **原因行为**：同步门控写成 global_step % vllm_sync_frequency == 0 且 _last_vllm_sync_step=-1，构造或 resume 后不强制同步一次，resume 步数非倍数时同步被跳过直到下一个倍数步。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：无 crash，loss 与指标正常；resume 后到下一个倍数步前 rollout 都用陈旧权重生成，策略梯度对旧策略样本计算；触发于 jsd 目标 + use_vllm + vllm_sync_frequency>1，如 resumed_step=37、freq=5。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7544

### TRN-0249 `dp_vllm_seedless_group_sampling_collapses_diversity` trl AsyncGRPO 采样请求不带 seed，组内样本重复

`故障` · `active` · `rl` · `verified` · `NEW` · 发现 2026-10-10 · 旧号 RL-RO.27

- **原因对象**：RL训练回路 / trl / AsyncGRPO rollout 采样 seed
- **原因行为**：把组内每个 generation 作为独立 n=1 请求发给 data-parallel vLLM server 且不携带 seed，各 engine 分发同源的请求种子序列。
- **影响对象**：输出内容；训练信号（静默错误）
- **影响详情**：无 crash，组内 generations 常逐字相同：8 个 run（DP=8、16 gen/prompt、T=1.0）重复占比 6.1%–70%，短 completion 最重，带 seed 基线 0.00–0.13%；组 std 被压小、advantage 失真、探索受抑。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7549

### TRN-0289 `verl_prime_reward_dict_keyerror_batch_zero` verl PrimeRewardManager dict 分数整批置 0

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：RL训练回路 / verl / dict 分数分支缺失
- **原因行为**：PrimeRewardManager 缺少 dict 分支：reward 函数返回 dict 时抛 KeyError: 0，被 verify 的 except Exception 吞掉，整批奖励置 0.0。
- **影响对象**：训练信号（静默错误）
- **影响详情**：RL 训练整批 reward 静默变 0.0，仅一行 print；reward 曲线归零、advantage 全 0，训练继续但奖励信号已毁。
- **改进措施**：检测 监控 reward 均值是否异常归零；reward 函数返回 dict 时留意 [Error] Unexpected error during scoring 单行日志。；修复 待定（issue open 无评论；对照修复即比照 NaiveRewardManager/BatchRewardManager/DAPORewardManager 补 dict→score["score"] 分支，未核实上游进展）
- **来源**：https://github.com/verl-project/verl/issues/8216

### TRN-0298 `verl_prime_code_apps_taco_layout_zero_score` verl prime_code 对 APPS/TACO 布局静默 0 分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-16

- **原因对象**：RL训练回路 / verl / prime_code 测试布局解析
- **原因行为**：default_compute_score 无 sandbox 回落 prime_code，call-based 路径按 JSON 行 .split 解析输入；APPS/TACO 测试是列表布局，.split 抛异常，未跑任何测试即记 0。
- **影响对象**：训练信号（静默错误）
- **影响详情**：apps/taco/codecontests/codeforces 数据源的 call-based 任务：正确解答也得 0 分且无任何日志（30 个种子样本 0/30 满分，重编码为 JSON 行布局后 28/30），RL 训练在这些任务上奖励信号完全失真。
- **改进措施**：检测 抽查各 data_source 的奖励分布是否异常偏低；用数据集自带首解跑 reward 校准（应为满分）。；修复 待定（issue open 无评论；规避=设置 sandbox_fusion_url 或将测试重编码为 JSON 行布局）
- **来源**：https://github.com/verl-project/verl/issues/8174

### TRN-0309 `trl_async_opd_rollout_policy_version_mislabel` trl Async OPD rollout 样本策略版本错标

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-18

- **原因对象**：RL训练回路 / trl / rollout 版本快照
- **原因行为**：rollout worker 任务入口读一次共享 model_version 盖章样本，发给 vLLM 的模型名 dispatch 时二次活读；期间 trainer 发布新 adapter 时样本被盖旧版本号。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：无报错。provenance 错标；staleness 门把刚生成的全新 rollout 当陈旧丢弃（max_staleness=0 时必丢），非零门限下 batching 与 staleness 观测失真。
- **改进措施**：检测 对同一 batch 比对样本 model_version 与生成请求 payload 中的模型名版本（两者应恒等）。；修复 报告者已备窄修复 fork（在 HTTP 请求构造边界快照版本、用它选 adapter 并随 token 返回），含确定性 CPU 测试：https://github.com/lindicaphxag-tech/trl/tree/fix/async-opd-pin-rollout-sampling-policy-version-20261017 （未合入上游，状态未核实）。
- **来源**：https://github.com/huggingface/trl/issues/7781；https://github.com/huggingface/trl/issues/7857

### TRN-0310 `trl_merged_weight_sync_publish_after_resume` trl merged 权重同步先 resume 后发布版本号

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-10-18

- **原因对象**：RL训练回路 / trl / merged 同步发布顺序
- **原因行为**：rank0 的 _sync_weight_merged 按 resume()→model_version+=1→update_model_version() 执行，版本发布在 resume 之后。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：非 LoRA merged/dense 每次同步的 resume 与版本发布间隙训练照常、无报错；vLLM 已用新权重出 token 但样本标旧版本，新样本可被 max_staleness 门当过期丢弃（门限 0 时尤甚），staleness 观测/批次构成偏离。
- **改进措施**：检测 对版本发布与 resume 的相对顺序做单元断言（issue 提供了六场景生产方法级回归，fork CI PASS）。；修复 报告者修复：把版本发布移到 resume 之前（publish while paused → resume），fork https://github.com/lindicaphxag-tech/trl/tree/fix/async-dense-policy-publish-before-resume-20261017 含两个 trainer 的生产方法级单测与 fork CI PASS（未合入上游，状态未核实）。
- **来源**：https://github.com/huggingface/trl/issues/7782
- **关联**：var:TRN-0309

### TRN-0316 `grpo_resume_inside_generation_block_shifts_schedule` GRPO 块内 resume 使 prompt 训练计划错位

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-19

- **原因对象**：RL训练回路 / trl / _step 与 skip 基准分叉
- **原因行为**：resume 后 self._step 重启为 0 而 Trainer 按 global_step 跳过 dataloader；ckpt 落在 generation 块内时两套计数基准分叉，块边界整体移动。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：resume 后奇数 optimizer step 训练的是上一块的 prompt（prompt 0,1 被第三次训练、最后一块只得一次更新），与不中断 run 的每步 prompt 集合从第 3 步起持续不同；无报错，loss 表面正常
- **改进措施**：检测 固定 shuffle_dataset=False、逐 optimizer step 记录 prompt id 集合，对比中断/连续 run（repro 脚本 exit 1 on mismatch）；resume 于块边界（checkpoint-2 对照）则完全一致可作判别；修复 待定（issue open 2026-10-18，无评论；报告者含 CPU repro：8 prompts、num_iterations=2、steps_per_generation=1、Qwen2 tiny）
- **来源**：https://github.com/huggingface/trl/issues/7787；https://github.com/huggingface/trl/issues/8552

### TRN-0325 `trl_accuracy_reward_text_unit_false_equation_full_credit` trl accuracy_reward 对否定句与假等式给满分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：RL训练回路 / trl / accuracy_reward 解析与判定
- **原因行为**：accuracy_reward 把 box 尾部 \text{...} 当单位剥掉，且 math-verify 接受右边等于 gold 的等式，否定句与假等式拿满奖励。
- **影响对象**：训练信号（静默错误）
- **影响详情**：以 accuracy_reward 为 reward 的 RLVR 训练中，模型写「R is wrong」或「W = R」即可拿满分：249 行样本否定句全满分、假等式 190 行满分；奖励与真实正确性脱钩、向 reward hack 漂移，无报错。
- **改进措施**：检测 对 reward=1 的 completion 抽样人工/LLM 复核真实正确率；监控含 \text{} 或等式形态 box 的占比与 reward 曲线的相关性。；修复 待定（issue open 提出两个部分缓解：completion 侧 units=False 或收紧 verify；均引入误杀，见 issue 实测数据；无修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/7794

### TRN-0339 `mindspeed_rl_grpo_reward_norm_no_cross_rank_sync` GRPO reward 归一化未跨 rank 同步致 advantage 不一致

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：RL训练回路 / mindspeed-rl / GRPO reward 归一化的跨 rank 同步
- **原因行为**：GRPO reward 归一化未先 allgather 所有 rank 的 reward，仅用本 rank 局部 reward 计算 mean/std。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：TP=2+DP=4 双机 GRPO 时同一 step 各 rank loss 差距最大 15%；rank 上 prompt 偏难或偏易时本地 mean/std 偏离全局，同一 pair 在不同 rank 上的 loss 不同，方向被拉偏但无报错。
- **改进措施**：检测 同一 step 打印各 rank 的 reward mean/std 与 advantage 均值做跨 rank 比对；或让单 rank 与全局归一化的 advantage 对照。；修复 issue 建议先 all_gather(rewards) 得到 [dp_size*batch] 再算全局 mean/std（veRL/OpenRLHF 参考实现如此）；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-RL/issues/162

### TRN-0340 `mindspeed_rl_grpo_group_norm_contiguous_assumption` GRPO group_norm 依赖同 prompt 连续排布的隐式假设

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：RL训练回路 / mindspeed-rl / group_norm 组对齐
- **原因行为**：组内归一化直接按行序 reshape(-1, n)，隐含假设连续 n 行同属一个 prompt；调用侧异步取数不保证顺序，也不校验 micro_batch_size 为 n 的整数倍。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：异步 rollout 下样本顺序不保证；micro-batch 横跨 prompt 组或多组交错时，只要总数能被 n 整除，reshape 不报错但归一化不同 prompt 的 reward，组基线失真、静默污染；总数不能被 n 整除则直接抛 shape 错误。
- **改进措施**：检测 给 experience 带 prompt_id，reshape 后校验每组 prompt_id 一致；或在 validate_config 里断言 micro_batch_size % n_samples_per_prompt == 0。；修复 issue 建议两条：compute_advantage 中显式校验组对齐（prompt_id 一致），或把优势计算改为完整 global batch 收齐后做、不再依赖 micro-batch 取数顺序；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-RL/issues/166

### TRN-0341 `mindspeed_rl_dapo_reward_labels_nested_loop_reversed` DAPO rule_reward labels 两层循环顺序反致奖励错配

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-20

- **原因对象**：RL训练回路 / mindspeed-rl / rule_reward labels 展开
- **原因行为**：rule_reward.py 展开 labels 时把两层循环写反（外层 n_samples_per_prompt、内层 batch_data['labels']），得到的是按样本优先的顺序，而下游按样本内 n 次重复消费。
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：reward_dispatch_size 与 n_samples_per_prompt 不一致时，labels 顺序与 rollout 样本不匹配，同一 prompt 的多次采样拿到别条样本的 label，reward/advantage 错配；无报错无 NaN。
- **改进措施**：检测 构造 batch 内 label 可区分的小样例跑一遍 rule_reward，检查展开后 labels 与样本的对应关系；或断言 len(labels) 与 reward 数一致且逐项对齐。；修复 issue 给出改法：外层改为 for label in batch_data['labels']、内层 for _ in range(self.n_samples_per_prompt)；issue 已 closed，正文未给出合入 PR（未核实）。
- **来源**：https://gitcode.com/Ascend/MindSpeed-RL/issues/83

### TRN-0345 `mswift_dynamic_num_samples_gdpo_ignored_chunk_rescale` ms-swift 动态 GRPO 丢 gdpo 归一化且分块重缩放 loss

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-21

- **原因对象**：RL训练回路 / ms-swift / 动态 advantage/分块 loss
- **原因行为**：动态路径的 advantage 函数未实现 gdpo 分支而静默退化为无缩放；分块 loss 按样本数加权平均，把已按全局 token 归一的窗口归一化损失再除以块数，梯度被静默缩小。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：dynamic_num_samples=True 时 gdpo advantage 与静态路径不一致（实测 -1.895 vs -2.786）；本地 batch 触发分块时 dapo/cispo/fipo 损失缩为 1/k，等效学习率静默下降，无报错。
- **改进措施**：检测 对同一批数据并行跑 compute_advantages 与 compute_advantages_dynamic 比对（gdpo 分支应一致）；分块前后 loss 数值比对（窗口归一化类应相等而非 /k）。；修复 待定（issue 建议支持 gdpo 或拒绝该组合；分块对窗口归一化类求和、bnpo 按 token 数加权；该路径已计划移除）
- **来源**：https://github.com/modelscope/ms-swift/issues/10405

### TRN-0447 `verl_sglang_rollout_logprobs_mode_ignored` verl SGLang rollout 忽略 logprobs_mode 配置

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：RL训练回路 / verl / SGLang rollout
- **原因行为**：rollout.logprobs_mode 只传给 vLLM，SGLang rollout 不消费：固定返回全词表 log(softmax(logits/T))，raw 模式所需环境变量从不被 verl 设置。
- **影响对象**：训练信号；输出分布（静默错误）
- **影响详情**：同一配置切后端 rollout logprobs 语义不同：top_p=0.8 时 vLLM rollout_corr 0.951/kl 0.053，SGLang 0.9994/0.0010；IS 权重、拒绝掩码、失配指标随后端静默变化。
- **改进措施**：检测 同配置双后端对比 rollout_is_mean/kl/probs_diff 指标（issue 附量化表）。；修复 待定（issue open；issue 提到有 PR 在 SGLang 侧补 raw logprobs 透传，未核实合入状态）。
- **来源**：https://github.com/verl-project/verl/issues/8362

### TRN-0448 `verl_agent_loop_masked_suffix_reward_dropped` verl agent-loop 掩码后缀 reward 被丢弃

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-26

- **原因对象**：RL训练回路 / verl / agent_loop+GAE/RF++
- **原因行为**：agent_loop 把轨迹分数放在最后一个响应 token，而模板后缀（如 '\n'）response_mask=0：GAE/REINFORCE++/ReMax/OTB 忽略 mask=0 上的 reward，outcome 分数丢失。
- **影响对象**：训练信号（静默错误）
- **影响详情**：两轮轨迹末 3 token ['```','<|im_end|>','\n'] mask [1,1,0]：分数落在 mask=0 的 '\n' 上，GAE/RF++ returns 全零；mask 假设被模板后缀打破。
- **改进措施**：检测 检查 reward 张量落点 token 的 response_mask；对照 compute_gae_advantage_return 手工核算。；修复 待定（issue open，未见修复 PR）。
- **来源**：https://github.com/verl-project/verl/issues/8367

### TRN-0449 `msswift_multiturn_nonthinking_prefix_context_mismatch` ms-swift 多轮非思考模板中间轮上下文错位

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-10-26

- **原因对象**：RL训练回路 / ms-swift / multi_turn_scheduler
- **原因行为**：rollout 给每轮 assistant 加非思考前缀采样，训练侧重编码只给最后一轮注入前缀、中间轮原样插入：中间轮训练上下文与采样上下文不同。
- **影响对象**：训练信号（静默错误）
- **影响详情**：中间轮 token 在从未采样过的上下文里计分；两遍 logprob 同用 train 编码，IS ratio 恒 1，无指标暴露该错位。
- **改进措施**：检测 rollout/train 双侧 tokenize 后 diff 中间轮上下文；检查 prefix 前后的 token 序列。；修复 待定（issue open；related #10106/#10107 同类 response_prefix 已修（merged），本条为多轮非思考模板路径）。
- **来源**：https://github.com/modelscope/ms-swift/issues/10429
- **关联**：var:TRN-0238

### TRN-0460 `trl_repetition_penalty_is_ratio_zero` GRPO vLLM 重复惩罚使 IS ratio 归零停滞

`故障` · `merged` · `rl` · `documented` · `var` · 发现 2026-10-27

- **原因对象**：RL训练回路 / trl / vLLM 采样 logprob 口径
- **原因行为**：repetition_penalty 传入 vLLM 后其返回 logprobs 已含惩罚；trainer 用无惩罚 raw logits 重算取比值，被惩罚 token 给 log-ratio 加偏置并连乘。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：use_vllm=True 且 repetition_penalty≠1.0 时 IS 权重每个 completion 都≈0，grad_norm 无报错跌到 0、训练停滞；presence/frequency penalty 同点位施加应同病。#7866 修复不覆盖。
- **改进措施**：检测 监控 sampling_logp_difference 与 IS ratio 分布；grad_norm→0 告警；修复 待定（同机制 #7865 修复 #7866 不覆盖此触发面，issue open）
- **来源**：https://github.com/huggingface/trl/issues/7914
- **关联**：var:TRN-0229

### TRN-0461 `trl_cispo_epsilon_high_default_clip` TRL cispo 默认 epsilon_high 截死全部权重

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：RL训练回路 / trl / GRPO cispo 默认参数
- **原因行为**：CISPO 用绝对上界 clamp(coef_1, max=epsilon_high)；epsilon_high 未设置时回退 0.2（对绝对界无意义），on-policy coef_1=1 也被截到 0.2；推荐值 5.0 无代码生效。
- **影响对象**：梯度；训练信号（静默错误）
- **影响详情**：loss_type=cispo 未显式设 epsilon_high 时梯度比预期小 5 倍（实测 grad_norm 0.054 vs 0.269），cispo_clip_ratio 把每个正 advantage token 报为 clipped；静默减速无报错。
- **改进措施**：检测 监控 cispo_clip_ratio 是否恒 ≈1；检查 epsilon_high 是否显式设置；修复 待定（作者建议未设置时默认 5.0 或报错，issue open）
- **来源**：https://github.com/huggingface/trl/issues/7916

### TRN-0464 `trl_dpo_stale_ref_scores_collator_limit` DPO 复用陈旧参考分数缓存致梯度错

`故障` · `active` · `sft` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：RL训练回路 / trl / precompute_ref 缓存键
- **原因行为**：precompute_ref_log_probs=True 时参考分缓存以数据集目录为键、不含 collator 截断长度；collator 限制改变后模型分数对新序列计算、参考分数仍来自旧序列，不同序列的分数进入同一 DPO loss。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：缓存目录存在旧参考分且 collator 截断长度改变时，初始 loss/梯度即错且依赖缓存历史：同配置同数据，仅因是否命中旧缓存目录，初始 loss/梯度不同；静默无告警。
- **改进措施**：检测 清理缓存目录对比初始 loss/梯度是否变化；缓存键纳入 collator 截断参数指纹；修复 待定（issue open）
- **来源**：https://github.com/huggingface/trl/issues/7897

### TRN-0465 `trl_rloo_exp_before_clip_nan_grad` RLOO 先 exp 后 clip 致 NaN 梯度

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-27

- **原因对象**：RL训练回路 / trl / RLOO 序列 ratio 裁剪顺序
- **原因行为**：RLOO 对正 advantage completion 先对序列 log-ratio 求和取 exp 再 clamp：复用旧 completion 时增量和超 FP32 指数域，exp 溢出 inf 后才裁剪，反传 NaN。
- **影响对象**：梯度（数值异常）
- **影响详情**：num_iterations>1 且被复用的正 advantage 长 completion 序列 log-ratio 增量超 FP32 指数域时，loss 数值有限但反传 NaN 梯度；真实 tiny-Llama 复现。默认 num_iterations=1 不触发。
- **改进措施**：检测 clip 前检查序列 log-ratio 上界（>~88 for fp32 exp）；先 clamp log-ratio 再 exp；修复 待定（issue open，建议先裁剪后指数化）
- **来源**：https://github.com/huggingface/trl/issues/7896；https://github.com/huggingface/trl/issues/9236

### TRN-0469 `trl_vespo_token_mask_sequence_collapse` trl VESPO+token_mask 单 token 出界压零整条序列权

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-10-28

- **原因对象**：RL训练回路 / trl / VESPO get_gamma_weights
- **原因行为**：token_mask 把出界 token 的 IS ratio 置 0 后，VESPO 的 get_gamma_weights 对置零 ratio 取 log 并按序列求和：单个被掩 token 给整条序列加 log(1e-8)≈-18
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：含任一出界 token 的整条 completion 的 gamma 权重塌到 ~1e-15/~1e-24 量级，序列级梯度被整体抹掉；无报错、grad_norm 仅显示变小。
- **改进措施**：检测 cispo_clip_ratio/IS 权重直方图：单 token 出界序列整体塌零；γ 权重分布双峰；修复 待定（issue open，2026-10-27；文档口径与实现矛盾待维护者裁决）
- **来源**：https://github.com/huggingface/trl/issues/7952
- **关联**：var:TRN-0229

### TRN-0470 `trl_asyncgrpo_minp_is_bias` trl AsyncGRPO min_p 单独开启时 IS ratio 偏低偏

`故障` · `merged` · `rl` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：RL训练回路 / trl / AsyncGRPO rollout 候选集请求
- **原因行为**：AsyncGRPOTrainer 的 rollout worker 只为 top_p/top_k 请求候选集；min_p 单独开启时请求不带采样掩码，vLLM 按 min_p 截断后词表归一化 logprob
- **影响对象**：训练信号（静默错误）
- **影响详情**：min_p 采样下 IS 修正权重整体偏低，on-policy 偏置进入每个 completion 的梯度；无报错。
- **改进措施**：检测 min_p>0 时对比 sampling_logp_difference/importance_sampling_ratio 指标是否系统性 <1；修复 待定（#7866 修复不覆盖 min_p；issue open 2026-10-27，由 qgallouedec 在 #7866 review 中报告）
- **来源**：https://github.com/huggingface/trl/issues/7936
- **关联**：var:TRN-0229

### TRN-0471 `trl_gkd_think_format_reward_leak` trl think 格式示例给 think 内 boxed 答案记分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-28

- **原因对象**：RL训练回路 / trl / rloo/gspo math 示例 rewar。
- **原因行为**：六个官方示例在 prompt 要求 <think></think> 块的同时用 accuracy_reward 计分：reasoning 块内出现的 \boxed{} 答案也被记为正确
- **影响对象**：训练信号（质量退化）
- **影响详情**：把答案写进 <think> 内的 completion 同样拿 accuracy 满分，reward 无法区分「先答后想」的退化行为；策略可能学会把答案前置进推理块。
- **改进措施**：检测 抽查高 reward completion 的 </think> 后内容是否为空/无答案；修复 待定（issue open 2026-10-27，示例代码修复未出）
- **来源**：https://github.com/huggingface/trl/issues/7950

### TRN-0498 `trl_server_peft_last_chunk_unmerged_broadcast` TRL server 模式 LoRA 权重同步尾块未合并

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：RL训练回路 / trl / 权重同步生成器
- **原因行为**：PEFT 权重同步在 yield 完后于生成器内 unmerge_adapter()（就地减 delta）；vLLM 尾块直到迭代器耗尽才 cat 读取视图，unmerge 先执行，尾块 LoRA 目标权重以未合并值发出。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：vllm_mode=server+PEFT 下每次同步尾块发送未加 LoRA delta 的 base 权重（fp32 默认 dtype 必触发）；rollout 持续用接近原模型的权重生成，与 trainer 脱节，IS ratio/KL 静默失真。
- **改进措施**：检测 server 侧抽样比对收到的权重与 trainer merge 后参数；监控 rollout logprob 与 train logprob 漂移；修复 待定（issue open 2026-10-29，无修复 PR；colocate 模式不受影响；规避：增大 buffer_size_bytes 使尾块非耗尽触发或暂停 unmerge 时序）
- **来源**：https://github.com/huggingface/trl/issues/8003

### TRN-0509 `openrlhf_group_norm_uniform_reward_noise_advantage` OpenRLHF 同酬组 group_norm 噪声 advantage

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：RL训练回路 / openrlhf / group_norm 除以 std+1e-9
- **原因行为**：group_norm 分支除以 std+1e-9：fp32 下相同值组的 std≈3.1e-8 而非 0，epsilon 压不住比值，同酬组每响应得 ±0.9 量级舍入噪声 advantage。
- **影响对象**：训练信号（静默错误）
- **影响详情**：全等酬赏组（部分得分/可验证酬赏常见）advantage 应全零，实测组 8/16/64 下 max|adv| 0.907/0.938/0.960（酬赏 0.3）；噪声信号驱动无效更新，方向由舍入决定。
- **改进措施**：检测 对全等酬赏组断言 advantage 全零；监控同酬组 advantage 分布；修复 修复 PR https://github.com/OpenRLHF/OpenRLHF/pull/1383 已 merged（2026-11-27，fix(ppo): give uniform reward groups exactly zero advantage in group_norm）；发布版本未核实
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1383

### TRN-0510 `verl_k3_kl_cancellation_wrong_rejection` verl k3 KL 相减消去致拒绝判定反转

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-10-29

- **原因对象**：RL训练回路 / verl / k3 估计 exp(x)-1-x
- **原因行为**：k3 KL 估计用 exp(x)-1-x：x 接近 0 时对接近 1 的指数减 1 发生灾难性消去，x=-1e-4 时统计量为负（-1.66e-8，应为 +5e-9）。
- **影响对象**：训练信号（静默错误）
- **影响详情**：seq_sum_k3 阈值 1e-4 时本应拒绝的序列被保留、token_k3 阈值 1e-8 时 x=+1e-4 被误拒——KL 惩罚、rollout 拒绝采样与 off-policy 诊断三处 k3 表达式同病；作者明示未确立端到端训练回归。
- **改进措施**：检测 小 log-ratio 输入下与 fp64 基准或 expm1(x)-x 对照 k3 值与符号；修复 修复 PR https://github.com/verl-project/verl/pull/8386（open，2026-10-26）——三处 k3 表达式改用数学等价的 torch.expm1(x)-x；Windows/py3.12/torch2.13 CPU 验证
- **来源**：https://github.com/verl-project/verl/pull/8386
- **关联**：var:TRN-0220

### TRN-0512 `trl_continuous_batching_inplace_bf16_cast` TRL 连续批采样把训练权重就地 cast bf16

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-29

- **原因对象**：RL训练回路 / trl / generate_batch 前就地 cast
- **原因行为**：连续批每次生成前把模型就地 cast bf16 且不 cast 回（FlashAttention 拒 fp32）；nn.Module.to 换掉优化器所持 Parameter 的 .data，第一次生成起纯 bf16 训练。
- **影响对象**：模型权重；训练轨迹（静默错误）
- **影响详情**：策略按 GRPOTrainer 默认 fp32 加载、bf16=True 期望优化器保 fp32 master 权重；实际第一次生成后优化器状态绑定 bf16 参数，更新精度与预期配置静默不符。
- **改进措施**：检测 首步生成后打印 policy 参数 dtype 与优化器 state dtype；对比同配置非连续批路径 loss 曲线；修复 待定（issue open 2026-10-28，1.17.0.dev0；非连续批路径不受影响）
- **来源**：https://github.com/huggingface/trl/issues/7965

### TRN-0516 `swift_grpo_masked_token_log_ratio_overflow_nan` swift GRPO 掩码 token log-ratio 溢出 NaN

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：RL训练回路 / ms-swift / GRPO per-token IS ratio
- **原因行为**：per-token IS ratio 先 exp(Δlogp) 再在 reduce 时乘 completion_mask，被排除 token 的 log-ratio 溢出为 inf 后 inf*0 变 NaN 污染 loss 与梯度
- **影响对象**：训练信号；梯度（数值异常）
- **影响详情**：completion_mask 排除的 token（如 padding/截断段）Δlogp 大于 ~88（fp32 exp 上限）时 loss=NaN 且梯度 NaN；修复把掩码提到 exp 之前
- **改进措施**：检测 监控 loss/梯度 NaN；检查被 mask token 的 Δlogp 分布；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10433（commit 3f6d7cde 已在 main，PR 关闭未标 merged，等价修复已入主干）：exp 之前先把被排除 token 的 log-ratio 置 0
- **来源**：https://github.com/modelscope/ms-swift/issues/10431；https://github.com/modelscope/ms-swift/pull/10433

### TRN-0532 `swift_v5_rl_precision_fp32_override_ignored` swift v5 RL FP32 计算精度被覆盖

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：RL训练回路 / ms-swift / v5 RL 共共 builder 精度解析
- **原因行为**：FP32 参数加载覆盖与计算精度未独立处理，显式 FP32 配置的计算精度被加载覆盖静默降为混精
- **影响对象**：训练轨迹；数值结果（质量退化）
- **影响详情**：显式 FP32 配置的 RL 训练实际按非 FP32 计算精度运行，与用户配置意图不符；修复后 BF16/FP16 保留对应 mixed_precision、显式 FP32 保持 no
- **改进措施**：检测 检查训练日志 mixed_precision 是否与显式 dtype 配置一致；对比半精/全精 loss 曲线；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10451（merged 至 dev-swift-v5 2026-10-29T02:49Z，目标分支 dev-swift-v5 非 main）：FP32 加载覆盖与计算精度独立，覆盖 GRPO/PPO/在线蒸馏公共 builder
- **来源**：https://github.com/modelscope/ms-swift/pull/10451

### TRN-0544 `trl_iwopd_resume_skip_vllm_weight_sync` TRL IW-OPD resume 后跳过 vLLM 同步

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-10-30

- **原因对象**：RL训练回路 / trl / IWOPDTrainer vllm 同步步计数
- **原因行为**：IWOPDTrainer 的 _last_vllm_sync_step 初始 -1 且仅整倍数步同步：resume 到非整倍数步时首步同步被跳过，vLLM 引擎仍用构造时初始权重生成
- **影响对象**：训练信号（静默错误）
- **影响详情**：从 checkpoint resume 到非整倍数步（如 frequency=5 时 resume 到 37，则 37-39 步）时，头几步 rollout 由初始模型权重生成，训练侧却按新权重算损失，重要性偏离静默扩大、日志无异常；需 jsd+use_vllm+frequency>1
- **改进措施**：检测 resume 后首步强制 sync 并断言引擎权重指纹与 trainer 一致；修复 修复 PR https://github.com/huggingface/trl/pull/7994（open，对齐 GOLDTrainer：初始值 -vllm_sync_frequency + >= 判定，未合入）
- **来源**：https://github.com/huggingface/trl/pull/7994

### TRN-0592 `trl_grpo_tp_ranks_different_completions` GRPO 张量并行各 rank 采样不同 completions

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-02

- **原因对象**：RL训练回路 / trl / GRPOTrainer TP 种子
- **原因行为**：GRPOTrainer 用 set_seed(seed, device_specific=True)（加进程索引）重播种，但 TP 组各 rank 本应共用同一模型/同一 batch，组内各 rank 因此各自采样 completions
- **影响对象**：训练信号；训练样本流（静默错误）
- **影响详情**：TP>1 时同组 rank 的 completions 不一致（all_gather 实测 agreement=False），reward/advantage 组统计建立在互相矛盾的样本视图上
- **改进措施**：检测 TP 组内 all_gather_object 比对 completions 是否一致（issue 附探针 reward 函数）；修复 待定（issue open，未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8056

### TRN-0687 `trl_rollout_trainer_logprob_asymmetry_family` trl rollout/trainer logprob 口径不对称 IS 偏置族

`故障` · `merged` · `rl` · `documented` · `var` · 发现 2026-11-09

- **原因对象**：RL训练回路 / trl / 采样变换/候选集口径
- **原因行为**：rollout 引擎返回的 logprob 含采样变换（重复惩罚、语法 mask 后重归一化）或只在受限候选集上定义，trainer 用原始 logits 全词表重算——同 token 两套口径直接取比值
- **影响对象**：训练信号（静默错误）
- **影响详情**：IS ratio 系统性偏置：GRPO #7914 ratio~1e-28 梯度归零；structured outputs ratio~1e-17 停止学习；AsyncGRPO repetition_penalty!=1 持续偏置；logprob 差最大 5.5~8.9 nats
- **改进措施**：检测 对账 rollout 返回 logprob 与 trainer 重算值（逐 token 差）；watch grad_norm 无故趋零且 frac_reward_zero_std 正常；修复 已出修复：#7915 加警告（GRPO）；#8139 删 AsyncGRPO repetition_penalty 配置项（open）；#8145 structured outputs 要求 top_k>0 走候选集重归一化（open，logprob 差 5.5/8.9→<0.03 nats、ratio 回 ~1）；#7866 候选集重归一化机制
- **来源**：https://github.com/huggingface/trl/issues/7954；https://github.com/huggingface/trl/pull/8145；https://github.com/huggingface/trl/pull/8139；https://github.com/huggingface/trl/issues/7915
- **关联**：var:TRN-0229

### TRN-0709 `megatron_rl_refit_sequential_mlp_local_index` RL refit 局部专家索引错配 rollout 权重

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-11-10

- **原因对象**：RL训练回路 / megatron-lm / refit EP 名字重写
- **原因行为**：refit 名字重写只识别 TEGroupedMLP weightK/biasK；SequentialMLP 的 local_experts.K 局部名不改写，训练/推理 EP 尺寸不同时按名字拷错专家权重
- **影响对象**：模型权重；输出分布（静默错误）
- **影响详情**：训练 EP1→推理 EP2 静默拷错专家权重无报错（--rl-verify-model-weights-swap 报 max_diff=1.54）；EP2→EP1 反向 planner 报缺参数
- **改进措施**：检测 RL 独立推理并行度下开 --rl-verify-model-weights-swap 对拍 logits；refit 后抽查专家权重 checksum；修复 修复 PR https://github.com/NVIDIA/Megatron-LM/pull/9141 （closed 2026-11-09，合入未核实）：SequentialMLP 专家名解析为全局索引
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9140
- **关联**：var:TRN-0244

### TRN-0726 `trl_asyncgrpo_prefix_cache_stale_kv_weight_sync` AsyncGRPO 前缀缓存跨权重同步保留旧权重 KV

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-11

- **原因对象**：RL训练回路 / trl / AsyncGRPO 前缀缓存
- **原因行为**：TRL 未按策略版本 salt 前缀缓存（SkyRL/prime-rl 已做），权重同步不失效前缀缓存：共享前缀的 rollout 部分基于陈旧策略 KV 计算，rollout↔train 一致性被破坏且不可观测（kl 指标本身被污染）。
- **影响对象**：KV状态；训练信号（静默错误）
- **影响详情**：AsyncGRPO 训练带长共享前缀（system prompt/工具 schema）时，权重同步后 rollout 仍用最初权重算出的前缀 KV；实测 KL 虚高 80 倍（0.082 vs 0.0010）、采样掩码错误率 3.2%；训练照常、指标看似合理，on-policy 假设被静默破坏。
- **改进措施**：检测 待定；修复 待定（SkyRL/prime-rl 的 cache_salt 方案可借鉴；TRL 侧未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/8212

### TRN-0739 `verl_gspo_seq_is_includes_rejected_tokens` verl GSPO 序列 IS 比率混入被拒 token

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：RL训练回路 / verl / compute_policy_loss_gspo
- **原因行为**：序列级 importance ratio 在 rollout-correction 权重应用前对全部有效 token 求均值，IcePop 置 0 的 token 的 log-ratio 仍进入序列 KL 均值。
- **影响对象**：训练信号（静默错误）
- **影响详情**：复现：1 个被拒 token（log-ratio +3.0）使序列 IS 均值 0.75（正确 0），pg_loss -0.90（应 -1.00）、pg_clipfrac 1.00（应 0.00）——被拒 token 反转全部幸存 token 的裁剪判定与损失幅度。
- **改进措施**：检测 rollout_correction 开启时对 IS 权重为 0 的 token 构造单边复现（序列其余 token on-policy）断言 clipfrac=0；单测化 seq IS 只含幸存 token；修复 待定（issue open；同语义问题在 GMPO/geo_mean #8406 已由 PR #8421 修复，GSPO 路径未同步）
- **来源**：https://github.com/verl-project/verl/issues/8636

### TRN-0740 `verl_prime_code_eq_spoof_full_reward` verl prime_code 被 __eq__ 恒真答案骗满奖励

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：RL训练回路 / verl / prime_code run_test
- **原因行为**：call-based 任务以 output == expected 判定且答案对象在 == 左侧，返回 __eq__ 恒 True 的 int/list 子类即可通过全部测试且 json.dumps 不报错。
- **影响对象**：训练信号（静默错误）
- **影响详情**：compute_score 实测：正确答案 True、真错答案 0.0、_Any(int)/_Any(list) 恒等类均 True——策略可用一个类定义在全部 APPS/TACO call-based 题拿满奖励，奖励涨能力掉。
- **改进措施**：检测 奖励沙箱内注入 __eq__ 恒真哨兵答案断言得 0 分；对 call-based 任务监控答案源码含 __eq__ 定义的样本；修复 待定（issue open；sandbox_fusion 路径是否同判未测；continuous=False 时失败答案还会 UnboundLocalError）
- **来源**：https://github.com/verl-project/verl/issues/8656

### TRN-0741 `orl_grade_answer_equal_marked_wrong` OpenRLHF grade_answer 数学等价答案判错

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：RL训练回路 / openrlhf / grade_answer_sympy 短路
- **原因行为**：元素循环里双侧分数形式走 gt_elem==given_elem 字符串比较、单侧整数字面量直接判 False，两分支都在 are_equal_under_sympy 符号等价判定之前短路。
- **影响对象**：训练信号（静默错误）
- **影响详情**：实测 2/4 vs 1/2、8/2 vs 4、2*2 vs 4、sqrt(4) vs 2、0.5+0.5 vs 1 全判 False——数学 RLVR 中写法不同的正确答案得零奖励，模型学到形式大于值。
- **改进措施**：检测 等价形式答案对（分数/根号/算式）作为 grader 回归用例；抽查零奖励样本里 sympy 可证等价的比例；修复 修复 PR https://github.com/OpenRLHF/OpenRLHF/pull/1395（open）：短路前先符号化归约，9**9**9 指数防护不变
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1394；https://github.com/OpenRLHF/OpenRLHF/pull/1395

### TRN-0742 `orl_k3_cancellation_zero_gradient` OpenRLHF k3 KL 相减消去把梯度舍入为 0

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-11-12

- **原因对象**：RL训练回路 / openrlhf / k3 KL 估计器
- **原因行为**：actor 与参考 logprob 接近时 k3 的 FP32 表达式 exp(-d)-1+d 发生相减消去，前向值变负或梯度舍入为 0。
- **影响对象**：训练信号（静默错误）
- **影响详情**：CPU 复现：k3 从 -4.47e-8 修到 +1.36e-13（FP64 参考同值）；KL 项梯度由 0 变 -2.98e-11 与 FP64 一致——近 on-policy 时 KL 正则静默失效或符号错。
- **改进措施**：检测 k3 对近零 d 的 FP64 参考回归（近 on-policy 用例）；KL 系数非零但 KL 梯度范数恰为 0 的告警；修复 修复 PR https://github.com/OpenRLHF/OpenRLHF/pull/1406（open）：改 expm1(-d)+d，|d|<1e-3 用三阶泰勒展开稳定前向值与梯度；62 CPU 测试通过
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1406
- **关联**：var:TRN-0510

### TRN-0745 `verl_rollout_tq_cache_drops_relabel` verl rollout_tq 缓存重放丢轨迹并跨会话改标

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-12

- **原因对象**：RL训练回路 / verl / RolloutTqSkip 重放
- **原因行为**：缓存重放循环把轨迹键硬编码 index=0 后缀，并按新 prompt 数强行填 rollout.n 行、以循环计数当 session_id 选组——不读缓存键的真实 session/index 语义。
- **影响对象**：训练样本流（静默错误）
- **影响详情**：agentic RL 单会话产多条轨迹时，index>0 的缓存轨迹被静默丢弃；n=2 下 old_0_1 被重放为 new_1_0，即会话 0 的 index=1 轨迹被标为会话 1，old_0_2 与 old_1_0 丢失；重放尺寸由新 prompt 数推导，训练无报错但数据错位。
- **改进措施**：检测 缓存重放步对 dump 的键集合与重放产出键集合做全量 diff；单会话多轨迹回归（old_0_0..2+old_1_0）断言无丢行不错标；修复 待定（issue open；触发功能 skip.rollout_tq.enable=True + action=cache + steps 含该步）
- **来源**：https://github.com/verl-project/verl/issues/8651

### TRN-0749 `verl_megatron_snapshot_persistent_buffer_missing` verl Megatron 策略快照漏存 persistent buffer

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：RL训练回路 / verl / 策略快照拷贝函数
- **原因行为**：快照只存参数与 DDP 参数桶，不存 persistent nn.Module buffer；restore 时 buffer 保留新值，旧参数与新路由偏置被拼在一起
- **影响对象**：训练信号（静默错误）
- **影响详情**：Decoupled PPO 旧策略 logprob 恢复误差 0.0589986（两层 MoE 诊断），补存 buffer 后归零；router bias 更新开、router replay 关时触发
- **改进措施**：检测 快照前后修改 expert_bias 等 persistent buffer，restore 后断言 buffer 回到旧值；或对拍旧策略 logprob；修复 修复 PR https://github.com/verl-project/verl/pull/8633 （open，fixes #8632：随参数保存并原地恢复 persistent buffer，排除 nonpersistent 计数与缓存）
- **来源**：https://github.com/verl-project/verl/issues/8632；https://github.com/verl-project/verl/pull/8633

### TRN-0750 `verl_clip_cov_microbatch_dependent_selection` verl Clip-Cov 选点随 PPO 微批大小变化

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：RL训练回路 / verl / clip_cov loss 统计配额
- **原因行为**：协方差统计与 clip 配额都按到达 loss 函数的 microbatch 张量计算，配额 max(int(ratio*n_mb),1) 每微批各保底 1，选点再用未固定种子的 randperm
- **影响对象**：训练信号（不可复现）
- **影响详情**：ratio=0.0002 时全批裁 1 个 token、8 微批共裁 8 个：pg_clipfrac 0.000977→0.007812，pg_loss +0.001451→-0.005974（变号）；ratio=0.05 时反向欠裁
- **改进措施**：检测 固定同一 minibatch，改变 ppo_micro_batch_size 后比对 pg_clipfrac 与 pg_loss；两者应一致；修复 修复 PR https://github.com/verl-project/verl/pull/8635 （open，fixes #8634：把协方差统计、配额与选点移到 optimizer minibatch 上，同 KL-Cov #7829/#7830 的做法）
- **来源**：https://github.com/verl-project/verl/issues/8634；https://github.com/verl-project/verl/pull/8635

### TRN-0754 `openrlhf_entropy_logsumexp_offset_cancellation` OpenRLHF entropy 用 logsumexp 相减致偏移抵消

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-13

- **原因对象**：RL训练回路 / openrlhf / compute_entropy 相减实现
- **原因行为**：entropy 由 logsumexp(logits) 减期望 logit 两个大数相减得到，logits 有公共偏移时两项相消，float32 上把熵抹成 0 并留下非零梯度
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：四个相等的 float32 logits=1e8 实测 entropy=0、梯度非零（应为 log4 与零梯度）；接近 dtype 极值的有限 logits 还会给出非有限结果
- **改进措施**：检测 对同一 logits 加减公共常数后比对 entropy 与 d(entropy)/d(logits)；理论上应不变，实测会变即命中；修复 修复 PR https://github.com/OpenRLHF/OpenRLHF/pull/1411 （open）：改用 log_softmax 与概率计算，零概率项的 log prob 置 0 以保持 0*log0 极限；新增 33 例（主干 27 失败）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1411

### TRN-0765 `openrlhf_unbiased_kl_forward_value_rounding` OpenRLHF unbiased KL 前向值被大代理项舍掉

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-16

- **原因对象**：RL训练回路 / openrlhf / compute_approx_kl
- **原因行为**：返回式先算 value+grad_surrogate 再减 detached surrogate；有限但很大的代理项把裁剪后的前向 KL 值舍掉，前向 loss 改变。
- **影响对象**：训练信号（静默错误）
- **影响详情**：logprob -12000/-1 时有限平方代理远大于裁剪 k2 值 10，loss 与预期不同；44 个新测试在原实现 42 失败、修复后 44 通过；默认 unbiased_gradient=False 不受影响。
- **改进措施**：检测 unbiased_gradient=True 时对前向 loss 与所选估计器公式对拍；覆盖大 logprob 差距与 k1/k2/k3。；修复 修复 PR https://github.com/OpenRLHF/OpenRLHF/pull/1416（open 2026-11-13，未合入）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/pull/1416

### TRN-0767 `megatron_perform_rl_step_silently_ignored` pretrain 入口接受 --perform-rl-step 却静默不跑 RL

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-11-16

- **原因对象**：RL训练回路 / megatron-lm / RL 参数注册/pretrain
- **原因行为**：RL 参数对所有入口注册，但 perform_rl_step 只在 train_rl.py 读取；pretrain 入口不传 next_train_iterator，标志解析后无消费。
- **影响对象**：训练轨迹（静默错误）
- **影响详情**：带 --perform-rl-step 的 pretrain 入口按普通预训练跑完，不执行 rollout/GRPO、无警告；RLConfig 校验仍生效（batch 不整除 128 报 GRPO 错、offload 开关改 grad_buffer）。
- **改进措施**：检测 入口启动时断言：若 perform_rl_step 为真且未走 train_rl.py 的 hooks，直接报错；检查 RLConfig 校验是否误作用到预训练 run。；修复 未修复：issue 2026-11-09 closed as not_planned，0 评论，无 PR（未核实替代实现）
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/9182
- **关联**：var:TRN-0056

### TRN-0805 `deepspeed_hybrid_rollout_vocab_shard_token_pick` HybridEngineRollout 从词表分片取 token

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：RL训练回路 / deepspeed / HybridEngineRollout
- **原因行为**：输入embedding与输出头tied且未设tensor_parallel.vocab_parallel_lm_head时，AutoTP将lm_head换为gather_output=False的词表并行层，解码复用时每rank取本地下标。
- **影响对象**：输出内容；训练信号（静默错误）
- **影响详情**：TP>1 且 tied 时 rollout 正常返回，但 token 只来自 rank0 词表前缀，其余 rank 记录分片下标；同一 prompt 各 rank completion 不同、reward 与文本质量对不上，温度>0 且种子按 DP rank 偏移时同 TP 组采出不同 token。
- **改进措施**：检测 对比 rollout 返回 token 与 gather 后全词表 logits 的 argmax/采样结果；检查 VocabParallelLinear 的 gather_output 与各 rank 记录 token 的一致性；修复 issue #9158 于 2026-11-25 closed（completed）；修复 PR 未核实
- **来源**：https://github.com/deepspeedai/DeepSpeed/issues/9158

### TRN-0809 `msswift_gdpo_dynamic_sample_drops_signal_groups` GDPO dynamic_sample 按原始 reward 和错杀组

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：RL训练回路 / ms-swift / GRPO 动态采样过滤器
- **原因行为**：DAPO 过滤器以 std(sum(w*r))>0 判组是否有梯度；GDPO 先按各 reward 组内归一化再加权，原始加权和 std=0 不代表 advantage 为 0。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：3 个二值 reward、4 个 completion 的构造例中 R 全为 1（std=0）被整组丢弃，而 GDPO advantage 为 ±0.866、logits 梯度范数 1.732；one-hot reward 下 100% 混合组被误杀，dynamic_sample 退化为空转。
- **改进措施**：检测 对 GDPO 配置比较过滤判据与 compute_advantages 的实际输出：保留组的 std(R) 可为 0，丢弃组的 advantage 可非 0；修复 待定（issue #10626 open，2026-11-25；issue 给出按估计器重定义过滤判据的方向，未见 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10626

### TRN-0810 `msswift_judge0_error_scores_zero_reward` Judge0 429/503 被当成 0 分 reward

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-11-26

- **原因对象**：RL训练回路 / ms-swift / CodeRewardByJudge0
- **原因行为**：批量提交后读 error body 的 status 触发 KeyError，except 捕获所有异常并 return 0.0，只留一条 warning；没有重试或并发上限。
- **影响对象**：训练信号（静默错误）
- **影响详情**：14 个 completion（7 对 7 错）在 Judge0 限流时返回 [1,0,1,0,1,0,1,0,0,0,0,0,0,0]，3 个正确解被判 0；GRPO 用错误 reward 继续更新，无失败信号。
- **改进措施**：检测 统计 reward 分布与 Judge0 HTTP 状态；对同一 completion 重放打分，检查 429/503 后是否变成 0；修复 待定（issue #10613 open，2026-11-22；建议 429/5xx 按 Retry-After 退避重试并限制在飞请求数，报告者愿提 PR）
- **来源**：https://github.com/modelscope/ms-swift/issues/10613
- **关联**：var:TRN-0201

### TRN-0814 `trl_asyncgrpo_raw_logprobs_temperature_bias` AsyncGRPO 用 raw logprob 算 IS ratio 偏置

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-11-26

- **原因对象**：RL训练回路 / trl / AsyncGRPOTrainer
- **原因行为**：score_centering=False 时 _check_sampling_replay 不检查 server 的 logprobs 模式；vLLM 默认 raw_logprobs 是温度缩放前的值，trainer 却按采样温度重算。
- **影响对象**：训练信号（静默错误）
- **影响详情**：异步强化训练中重要性比值（IS ratio）偏移：temperature=0.7 时逐 token ratio 0.18~2.04（中位 1.05），3.0% 样本落到 clip 0.5 以下被静默丢出 loss；日志只显示 ratio 略噪声，策略更新已带系统偏置。
- **改进措施**：检测 启动时校验 vLLM 是否为 processed_logprobs；对同一批 token 比较 trainer 重算 logprob 与 server 返回值，ratio 不应随 temperature 系统漂移；修复 修复 PR #8556（merged 2026-11-26 到 main）：score_centering=False 时也校验 vLLM server 的 logprobs mode，并要求 processed_logprobs。
- **来源**：https://github.com/huggingface/trl/issues/8555
- **关联**：var:TRN-0229

### TRN-0815 `trl_grpo_resume_buffer_slice_replay` GRPO resume 重放已用过的 buffer 切片

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：RL训练回路 / trl / GRPOTrainer buffer 索引
- **原因行为**：_step 只在 training_step 中递增，resume 时未恢复；generation buffer 不保存，重建后按 self._step % steps_per_generation 从 slice 0 开始读。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：save_steps 不是 generation interval 整数倍时，续跑不报错、step 数和 loss 正常，但 step 2/3 重训已用 slice 0/1，第二次生成的 slice 2/3 不被使用，同一 prompt 重复训练、部分 prompt 被跳过。
- **改进措施**：检测 记录每个 global_step 实际训练的 buffer slice 与 prompt id，续跑后与不间断 run 的调度逐 step 对比；修复 待定（#8552 于 2026-11-26 作为 #7787 的重复关闭；修复补丁在 #7787 跟踪，未合并）
- **来源**：https://github.com/huggingface/trl/issues/8552
- **关联**：var:TRN-0316

### TRN-0816 `verl_advantage_whitening_scope_minibatch_mismatch` advantage 白化范围与 PPO 更新 chunk 不一致

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-26

- **原因对象**：RL训练回路 / verl / PPOTrainer/TrainingWorker
- **原因行为**：advantage 在整批 sample 上只做一次 masked_whiten；actor 更新按 ppo_mini_batch_size 切成多个 optimizer chunk，worker 不按 chunk 重新归一化。
- **影响对象**：训练信号；训练轨迹（质量退化）
- **影响详情**：同步 V1 + GAE、sampled batch 大于 actor mini-batch 时，全局 advantage 均值≈0 但各 chunk 均值非 0；ratio≈1 时 pg_loss≈-mean(A_chunk)，actor/loss 明显偏大、熵更快塌缩，无报错。
- **改进措施**：检测 在每个 train_batch chunk 内记录 response_mask 加权 advantage 均值/方差，与整批统计对比；同时看 pg_loss 是否随 chunk 均值漂移；修复 待定（issue #8766 open，2026-11-19；未见修复 PR）
- **来源**：https://github.com/verl-project/verl/issues/8766

### TRN-0839 `msswift_grpo_sampler_transform_false_is_mismatch` ms-swift GRPO 采样截断被误判为训推不一致

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-01

- **原因对象**：RL训练回路 / ms-swift / rollout IS 修正
- **原因行为**：use_vllm 的 rollout 存 processed_logprobs（已截断重归一化），trainer 只用 temperature 在全词表重算；IS 修正与 off-policy mask 直接消费差值。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：权重一致时，top_p=0.9 下 2367/5009 token 差值超 1e-3、1460 个 IS 权重低于 0.99、KL 0.0148，delta=0.005 时 32/32 序列被 mask；repetition_penalty=1.1 时权重 0.035–8.29。
- **改进措施**：检测 固定模型、纯 CPU 下对比 rollout processed_logprobs 与 trainer 全词表重算；开 top_p/top_k/min_p/repetition_penalty 时检查 rollout_correction/kl 是否脱离 0、token IS 权重是否系统性偏离 1。；修复 维护者 2026-11-30 回复：将拒绝 rollout_importance_sampling_mode/off_policy_sequence_mask_delta 与 top_k/top_p/min_p/repetition_penalty/structured_outputs 的组合（仅 metrics 时告警）并补文档；issue 仍 open，未发布
- **来源**：https://github.com/modelscope/ms-swift/issues/10649
- **关联**：var:TRN-0229

### TRN-0857 `verl_async_weight_export_reads_preupdate` verl 异步权重导出读到优化器更新前的旧权重

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-04

- **原因对象**：RL训练回路 / verl / bucketed_weight_transfer
- **原因行为**：async_send_weights 在 update_actor 的分布式优化器 step 尾声与 CPU offload/recall 未完成时就开始消费 export_weights 生成器，导出与优化器之间无 device 同步。
- **影响对象**：模型权重；训练信号；训练轨迹（静默错误）
- **影响详情**：verl 0.9.1 + Megatron PP2×EP8 + colocate_async + 参数/优化器全 offload：每轮 9841 个张量发给 rollout 的字节与上一轮逐位相同；训练 loss 降、reward 在冻结策略水平震荡，无报错。
- **改进措施**：检测 每轮对 sender/receiver 每个张量做 sha256 清单比对；多轮间应有 ~99% 张量变化；修复 在 async_send_weights 入口加显式 torch.cuda.synchronize()（issue 内验证 500+ 轮无复发；未见 PR）
- **来源**：https://github.com/verl-project/verl/issues/8976
- **关联**：var:TRN-0230

### TRN-0869 `verl_kl_in_reward_non_k1_wrong_policy_gradient` verl KL 奖励惩罚非 k1 估计器梯度方向错

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-05

- **原因对象**：RL训练回路 / verl / apply_kl_penalty 奖励惩罚
- **原因行为**：use_kl_in_reward 把 abs/mse/low_var_kl 的 KL 估计值当 token 奖励惩罚，但只有 k1 的期望 REINFORCE 梯度等于 -∇KL；其余估计器梯度方向系统性偏离且无校验。
- **影响对象**：训练信号；梯度；模型权重（静默错误）
- **影响详情**：200 个随机 (π,π_ref)：low_var_kl 0.388/-0.867，56/200 使 KL 上升；abs 6/200、mse 8/200 使 KL 上升；k3+ 同 low_var_kl；近参考 eps=0.1 时 low_var_kl 0.051/0.211。
- **改进措施**：检测 用单 token、小词表精确枚举 Σπ(y)r(y)∇logπ(y) 与 -∇KL 的余弦；近参考策略检查 KL 是否被拉回；监控 use_kl_in_reward 下的实际 KL 漂移。；修复 PR https://github.com/verl-project/verl/pull/9034 （open，2026-12-04，BREAKING：in-reward KL 只接受 k1；未合入未发布）
- **来源**：https://github.com/verl-project/verl/issues/9032；https://github.com/verl-project/verl/pull/9034

### TRN-0878 `msswift_weight_sync_invents_param_names` ms-swift 权重同步反向改名虚构参数名

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：RL训练回路 / ms-swift / _build_reverse_renamings
- **原因行为**：别名表先于 model._weight_conversions 生效，空列表又被当无转换而落到 get_model_conversion_mapping；反向改名给视觉塔/text-only 键硬加 language_model 前缀
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：Qwen3.5-0.8B 多模态 153 键被改成模型不存在的名字（tiny 21/35）；vLLM 权重同步缺视觉权重，rollout 与训练权重不一致且无报错
- **改进措施**：检测 对 revert_runtime_names_to_checkpoint 输出与 model.state_dict() 键集合做双向差集；重点检查 _weight_conversions 为空的多模态模型；修复 issue 2026-12-06 以 completed 关闭；修复提交/PR 未在正文给出，未核实
- **来源**：https://github.com/modelscope/ms-swift/issues/10709

### TRN-0882 `verl_v1_ppo_ignores_legacy_reward_overrides` verl V1 PPO 静默忽略旧版 reward 配置

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-07

- **原因对象**：RL训练回路 / verl / reward 配置迁移
- **原因行为**：V1 只读 reward 嵌套段，migrate_legacy_reward_impl 已无调用；reward_model.* 的 manager/kwargs 与顶层自定义 reward 路径组合成功但不生效
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：DAPO overlong penalty 与自定义 reward 静默丢失，仓库自带 launcher 直接跑成 naive reward；reward 曲线与策略优化目标偏离，无报错
- **改进措施**：检测 对比 --cfg job 输出与运行时实际 reward manager；在 launcher 中打印或断言 reward.reward_manager.name；修复 待定（issue open；维护者待选兼容迁移/启动报错/改 launcher，贡献者称将提 PR，未核实）
- **来源**：https://github.com/verl-project/verl/issues/9059

### TRN-0892 `verl_delta_loader_nested_exp_mamba` verl delta 同步把 Mamba A 反复套 exp

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-08

- **原因对象**：RL训练回路 / verl / sglang delta_loader
- **原因行为**：_masked_copy 只按 NaN 掩码更新，变换 loader 的第二段 copy_(-exp(param)) 全程无 NaN，导致整张量被再次变换，A=-exp(A_log) 变成 -exp(-exp(A_log))
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：增量/稀疏 delta 同步（encoding=indices）每步把未更新的 Mamba head 再套一层 -exp；推理侧（rollout）参数与训练侧悄悄不一致、权重对不上，logprob/reward 逐步漂移，无报错。
- **改进措施**：检测 待定；修复 待定（issue 未给出修复 PR；建议 _masked_copy 区分原始 checkpoint 加载与变换后写入）
- **来源**：https://github.com/verl-project/verl/issues/9065

### TRN-0899 `openrlhf_agent_executor_zero_rollout_logprobs` Agent executor 缺省 rollout logprob 为 0

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-11

- **原因对象**：RL训练回路 / openrlhf / agent executor 会话拼接
- **原因行为**：_stitch_session 把 rollout_log_probs 初始化为全 0.0，只有 client 带 logprobs=True 的 trace 才回填；外部 agent 覆写未传时整段保持 0。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：IS ratio 变成 exp(actor_logprob-0)，等于 actor 自身概率而非约 1；Qwen2.5-0.5B/GSM8K 实测 token 级 10.6% 被丢、保留 token loss 按自身概率缩放（均值 0.96），seq 级几何均值 0.54–0.92；无报错。
- **改进措施**：检测 开 --algo.advantage.is_correction_level 时打印 rollout_log_probs 与 actor logprob；若前者恒 0 而后者非 0，检查 agent 请求是否带 logprobs=True。；修复 规避：在自定义 run_agent 的 chat.completions.create 中显式传 logprobs=True；issue 建议 executor 无条件向 vLLM 请求 logprobs、仅按 client 需求决定是否返回；未见修复 PR。
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1477

### TRN-0908 `torchtitan_rollout_cap_exceeds_context_silent_drop` rollout 上限超生成上下文，长多轮样本静默丢弃

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-12

- **原因对象**：RL训练回路 / torchtitan / TokenEnv rollout 上限
- **原因行为**：TokenEnv 仅以 max_rollout_tokens 判断 prompt 过长，未与生成侧 vLLM 的 max_model_len/max_context_length 交叉校验。
- **影响对象**：训练样本流；训练轨迹（静默错误）
- **影响详情**：max_rollout_tokens=2048、seq_len=256 的 alphabet-sort GRPO 5 步：error_infra 0.09→0.50，累计 164 条长多轮 rollout 未训练；exit 0，训练分布偏向短回合。
- **改进措施**：检测 启动时断言 max_rollout_tokens ≤ 生成模型 max_context_length；监控 rollout/status_rate/error_infra 与 training_sample_builder/num_rollouts_dropped/untrainable。；修复 待定（issue open，2026-12-10；Controller.Config.__post_init__ 已有 TODO，未给修复 PR）
- **来源**：https://github.com/pytorch/torchtitan/issues/6699

### TRN-0911 `msswift_gdpo_constant_reward_noise_advantage` ms-swift gdpo 同酬组浮点残差放大 advantage

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-12

- **原因对象**：RL训练回路 / ms-swift / gdpo 组内归一化
- **原因行为**：gdpo 对每个 reward 做 (r-mean)/(std+1e-8) 组内归一化；常数 reward 的 fp32 mean 有 ~1e-8 残差，std 同量级，epsilon 压不住，归一化后得到 ±0.5~0.7。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：scale_rewards='gdpo' 且某 reward 组内常数时，K=6/7/12 的 advantage 应 0，实测 +0.724/+0.728/−0.509，K=8 为 0；0.1..0.9 扫描部分 K 有 |advantage|>0.01。
- **改进措施**：检测 对组内 max==min 的 reward 断言归一化后 advantage 全零；监控同酬组的 advantage 分布，而不是只看 reward 均值。；修复 issue 建议在除以 std 前把 max==min 组的中心化 reward 置零（忽略 NaN）；issue 已 closed，未核实修复 PR 与发布版本。
- **来源**：https://github.com/modelscope/ms-swift/issues/10763；https://github.com/modelscope/ms-swift/issues/10803
- **关联**：var:TRN-0509

### TRN-0930 `openrlhf_nonfinite_reward_poisons_batch_advantage` OpenRLHF 非有限 reward 污染整批 advantage

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-13

- **原因对象**：RL训练回路 / openrlhf / HTTP reward 归一化
- **原因行为**：HTTP reward 返回 NaN/Inf 时不做有限性校验，reward_clip_range 的 clamp 对 NaN 透明，全局 advantage 均值/方差把 NaN 传播到 batch 内所有轨迹。
- **影响对象**：训练信号；模型权重（数值异常）
- **影响详情**：单条轨迹 reward=NaN 经 clip(-1,1) 仍为 NaN；gae/reinforce 的跨轨迹均值/方差广播 NaN，全 batch advantage 变 NaN，下一步 AdamW 参数变 NaN；no_advantage_std_norm 也受影响。
- **改进措施**：检测 对 HTTP/custom reward 做 torch.isfinite 断言；构造一条 NaN/Inf + 一条正常 reward 的两轨迹 batch，检查所有 advantage 是否有限，再跑一步 AdamW 看参数。；修复 待定（issue open，2026-12-12，v0.12.0/main 83b31ec；建议 fetch 后校验有限性、clamp 前替换非有限值、全局归一化前加 isfinite 防护；未见 PR）
- **来源**：https://github.com/OpenRLHF/OpenRLHF/issues/1491

### TRN-0932 `verl_gsm8k_reward_trailing_period_false_negative` verl gsm8k 答案带句号被判 0 奖励

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-13

- **原因对象**：RL训练回路 / verl / gsm8k reward scorer
- **原因行为**：extract_solution 的 [0-9.,] 会吞入句末句号，两种模式都不 strip 末尾 '.'；flexible 不移除千分位，strict 移除，规则不一致；compute_score 严格字符串相等。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：'... is 48.' 提取为 '48.' 判 0（'**48**' 判 1）；'1,234' flexible 不去千分位判 0。GRPO 组内全对时该样本 advantage -1.5、其余 +0.5，策略被推离正确答案。
- **改进措施**：检测 对 gsm8k scorer 跑边界用例：句末句号、加粗、千分位、strict/flexible；检查组内全对样本的 reward 是否一致，并回算 advantage。；修复 修复 PR https://github.com/verl-project/verl/pull/9206 （open，未发布）：strict/flexible 共用归一化，去尾部句号与千分位，含 CPU 回归测试
- **来源**：https://github.com/verl-project/verl/issues/9205
- **关联**：var:TRN-0741

### TRN-0948 `trl_ref_model_quantized_config_leak` TRL 参考模型被静默量化

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：RL训练回路 / trl / GRPO/RLOO 参考模型加载
- **原因行为**：trainer 收到实例化模型时警告 quantization_config 被忽略、策略保持全精度，但构建 reference model 仍把它加入 init kwargs，参考模型静默转 4/8bit。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：v1.8.0–v1.20.0，beta!=0 时 KL 从首步即非零并偏离：RLOO 默认 beta=0.05 实测 step-1 KL 1.41e-4（应为 0）；GRPO beta=0.04 为 2.45e-6；训练继续无报错。
- **改进措施**：检测 传实例化模型 + quantization_config 跑一步 lr=0，检查 policy 与 ref_model 的 is_loaded_in_4bit 标记及 step-1 KL 是否为 0。；修复 待定（issue open，2026-12-14；建议实例化模型路径不要向 reference model 传播 quantization_config；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/8968

### TRN-0950 `trl_onlinedpo_full_truncation_off_by_one` OnlineDPO 全截断 prompt 错位打分

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：RL训练回路 / trl / OnlineDPOTrainer._forward
- **原因行为**：prompt 截断到长度 0 时 _forward 走 start_idx=0、end_idx=None 分支，logits 从 0 起与 completion_ids 配对，token t 用自身位置 logits 打分，错位一位。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：仅 max_new_tokens>=max_length 时触发（默认 64/512 不触发）：completion token 与其后一位 logprob 配对，policy/ref 打分、DPO loss、logps/rewards 全错位；配置警告未说明 loss 变错，训练静默继续。
- **改进措施**：检测 设 max_new_tokens>=max_length，比较 OnlineDPOTrainer 的 completion logprob 与逐 token 手工 shift 参考；检查 logits 是否应为 [:, :-1]。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/8996

### TRN-0952 `trl_grpo_tool_results_out_of_order` GRPOTrainer 工具结果错序

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-15

- **原因对象**：RL训练回路 / trl / GRPOTrainer tool loop
- **原因行为**：GRPOTrainer 含 async def 工具，且同一 assistant turn 中 async 调用后跟 sync 工具/失败调用时，同步结果先入列、异步结果 gather 后入列，消息按列表顺序构造，致结果与调用错序。
- **影响对象**：训练样本流；训练信号（静默错误）
- **影响详情**：调用 [async_add(2,3), multiply(4,5)] 生成 [multiply→20, async_add→5]；tool 结果 token 被 mask 不直接训练，但后续 assistant turn 与 reward 看到错误配对。需含 async 工具。
- **改进措施**：检测 构造含 async 与 sync 工具混合的单轮调用，检查生成 tool 消息顺序/内容与调用顺序；对照 AsyncGRPOTrainer 的按序 await。；修复 待定（issue open，2026-12-14；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/8994

### TRN-0979 `msswift_grpo_gym_reward_dropped` ms-swift GRPO 丢弃 Gym 奖励致优势全零

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-16

- **原因对象**：RL训练回路 / ms-swift / GRPOTrainer reward
- **原因行为**：use_gym_env=true 且 use_vllm=false 时，_prepare_rewards 未将 gym_reward 注册为 reward source；奖励丢失，所有 advantage 为 0，训练继续但无学习信号。
- **影响对象**：训练信号（静默错误）
- **影响详情**：use_vllm=false 且 use_gym_env=true 时，CPU 两轮复现中一条 completion 正确、一条错误，二者均无 gym_reward 列，advantages 全 0，环境奖励被静默丢弃。
- **改进措施**：检测 GRPO + Gym 环境 + Transformers 后端最小 CPU 复现，检查 _prepare_rewards 后 reward_fun/use_gym_env 与 advantage 是否全 0。；修复 待定（#10786 已于 2026-12-14 closed completed；修复 PR/发布版本未核实）
- **来源**：https://github.com/modelscope/ms-swift/issues/10786

### TRN-0996 `trl_bias_correction_kl_vllm_mis` GRPO bias-correction KL 漏 IS 且 MIS 泄漏

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-16

- **原因对象**：RL训练回路 / trl / GRPOTrainer KL
- **原因行为**：use_bias_correction_kl 的 KL 权重未乘 vLLM 采样/训练分布比；MIS 拒绝序列的策略 ratio 清零后仍反传全部 beta*per_token_kl 梯度。
- **影响对象**：训练信号；梯度（静默错误）
- **影响详情**：tiny Qwen2 GRPO toy：sampling_per_token_logps 平移 -0.15/token 后 KL 梯度变化 0（应>0）；全 MIS 拒绝 batch loss=0.03516、lm_head grad_norm=0.199991（应 0）。
- **改进措施**：检测 开 use_vllm+vllm_importance_sampling_correction+use_bias_correction_kl，平移 sampling_per_token_logps 检查 KL 梯度是否变化；构造全 MIS 拒绝 batch 检查梯度是否为 0。；修复 待定（#9002 open，2026-12-15，main 273530a7；未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9002
- **关联**：var:TRN-0221

### TRN-0997 `verl_bf16_nonfused_logprobs` verl 非融合 bf16 logprob 停在 bf16

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-16

- **原因对象**：RL训练回路 / verl / logprobs_from_logits_v2
- **原因行为**：flash-attn CE与Ascend kernel均未启用而走logprobs_from_logits_v2时，temperature=1的bf16分支仍直接对bf16行调用F.log_softmax并返回bf16 logprob。
- **影响对象**：输出分布；训练信号（静默错误）
- **影响详情**：Qwen2.5-0.5B 4 prompt×160 token：640 token 全部偏离 fp32，mean |d| 1.68e-3、max 3.55e-2；batch_invariant=True 走 chunk fp32 则 0 差异。
- **改进措施**：检测 设 VERL_DISABLE_FLASH_ATTN_CE=1，比较 logprobs_from_logits 输出 dtype 与 fp32 log_softmax 参考；对比 batch_invariant=True。；修复 待定（#9278 open，2026-12-15；建议 bf16 时给 F.log_softmax 传 dtype=torch.float32）
- **来源**：https://github.com/verl-project/verl/issues/9278
- **关联**：var:TRN-0451

### TRN-1017 `verl_gsm8k_math_reward_parser_false_accept` verl 数学奖励解析误接受畸形答案

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：RL训练回路 / verl / gsm8k/math_dapo 奖励解析
- **原因行为**：gsm8k.py 的 #### 正则未锚定，捕获前导数字后忽略尾随垃圾/单位；math_dapo 的归一化删单位/空格、label 正则任意位置取最后匹配，300 字符尾窗可被填充+答案利用。
- **影响对象**：训练信号（静默错误）
- **影响详情**：'#### 42 is not right; the real answer is 43'、'#### 42%'、'#### 42 km'、'Answer: 42 dollars' 对 gold 42 均得 1.0；26 个 CPU 对抗攻击显示两解析器接受不含唯一正确承诺答案的畸形/对冲答案。
- **改进措施**：检测 对 gsm8k/math_dapo scorer 跑对抗集：尾随文本/单位/百分号/零宽字符/重复 ####/长填充+末尾答案，断言畸形或未承诺答案得分<=0。；修复 待定（#9333 open，2026-12-17；报告附 26 攻击与建议测试，未见 PR）
- **来源**：https://github.com/verl-project/verl/issues/9333

### TRN-1030 `trl_ref_model_lora_init_wrong_reference` TRL 遗漏 CorDA 等改基座 LoRA 初始化致参考模型错误

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-18

- **原因对象**：RL训练回路 / trl / DPO/GRPO ref adapter 副本
- **原因行为**：仅在 init_lora_weights 以 pissa/olora 开头时保留冻结 ref adapter；CorDA、ASTRA、LoRA-GA、LoftQ 及大写 OLoRA 绕过检查，ref 变成已被 adapter 改过的基座。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：Qwen2.5-0.5B r=16、lr=0 单步 DPO：正常 init loss=0.6931(ln2)，OLoRA=0.5936、corda=0.6893；无报错/警告；DPO/GRPO(beta!=0)/KTO/RLOO 均受影响。
- **改进措施**：检测 用 CorDA/ASTRA/LoRA-GA/LoftQ 及大小写变体 OLoRA 创建 LoRA，学习率 0 跑 1 步 DPO/GRPO，断言 loss==ln(2) 且 reference 与初始策略 logits 一致；检查 peft_config 中是否存在冻结 ref adapter。；修复 待定（#9092 open，2026-12-17；报告者称由测试 PEFT LoRA init 时发现，未见 PR）
- **来源**：https://github.com/huggingface/trl/issues/9092

### TRN-1064 `trl_grpo_constant_reward_sum_then_normalize` TRL GRPO 同酬组浮点残差致非零 advantage

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-12-20

- **原因对象**：RL训练回路 / trl / GRPO sum_then_normalize
- **原因行为**：默认 sum_then_normalize 对组内加权总酬减均值再除(nanstd+1e-4)；同酬组 fp32 均值有 1-ULP 残差，被小 std 放大成非零 advantage。
- **影响对象**：训练信号；训练轨迹（静默错误）
- **影响详情**：同 prompt 8 条 completion 两 reward 全等时，默认聚合+reward_weights=[1,0.2] 得 advantage=0.0011906、首步 grad_norm=0.000845（应全 0）；权重 0.3 为 -0.0011906，0.25 才 0。
- **改进措施**：检测 待定；修复 待定（issue open，2026-12-19；建议加权总酬 max==min 的组中心化后置零，延续 #8944 对 normalize_then_sum 的修复；未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/9137
- **关联**：var:TRN-0911

### TRN-1065 `trl_sync_ref_model_resume_resets_ref` TRL sync_ref_model resume 参考模型重置

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：RL训练回路 / trl / SyncRefModelCallback 检查点
- **原因行为**：sync_ref_model=True 时 SyncRefModelCallback 周期把策略混入 ref_model，但 checkpoint 只存 policy；resume 后 ref_model 回到初始权重且无告警。
- **影响对象**：模型权重；训练信号（静默错误）
- **影响详情**：DPO 4 步在 step2 存 ckpt，resume 跑 step3-4 后 ref_model 与不中断 run 最大差 3.603e-2（期望 0）；KTO/GRPO/RLOO 共用同一路径，resume 后 DPO loss 偏离。
- **改进措施**：检测 待定；修复 待定（issue #9144/#9163 open，2026-12-21；报告者称已有修复与测试但未给 PR，未核实合入/发布）
- **来源**：https://github.com/huggingface/trl/issues/9144；https://github.com/huggingface/trl/issues/9163；https://github.com/huggingface/trl/issues/9164

### TRN-1066 `verl_lora_bucket_overwrite_layerwise_logprob` verl 未合并 LoRA bucket 同步读错权重

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-20

- **原因对象**：RL训练回路 / verl / BucketReceiver 零拷贝视图
- **原因行为**：接收端把复用 IPC buffer 的零拷贝视图交给回调后即 ack，sender 用下一桶覆盖；vLLM layerwise reload 延迟消费旧视图，读到下一桶字节。
- **影响对象**：模型权重；输出分布；训练信号（静默错误）
- **影响详情**：Qwen3-4B 2048MB、未合并LoRA+dummy时L6/L27 gate_up_proj读错；step1 logprob差mean0.761/max48.8；4096MB为0.011/1.80/0.998/0.088，clone后2048MB为0.011/1.76/0.998/0.094
- **改进措施**：检测 待定；修复 待定（issue open，2026-12-19；报告者给出 one-line 修复：load_weights 前对每个 bucket tensor clone，并称已有 PR + CPU 测试但未附 PR 编号）
- **来源**：https://github.com/verl-project/verl/issues/9371

### TRN-1086 `trl_fp8_ckpt_vllm_server_weight_sync_garbage` TRL FP8 ckpt 接 vLLM server 同步错权重

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-22

- **原因对象**：RL训练回路 / trl / vllm server weight sync
- **原因行为**：server 模式 init_communicator 不检查 /server_info 的 quantization；trainer 发反量化 bf16 权重，vLLM<0.35 写 FP8 参数留旧 scale，0.35 首同步 500
- **影响对象**：模型权重；输出分布；训练信号（静默错误）
- **影响详情**：Qwen3-0.6B-FP8 GRPO server：vLLM0.35首同步返回500，报112参数未加载；vLLM<0.35或0.35设layerwise不报错，sampling logp差3.4~4.2（对照0.012~0.020），AsyncGRPO3.9~12.2
- **改进措施**：检测 GRPO/AsyncGRPO server 模式启动后检查 /server_info 的 quantization 字段；用 FP8 checkpoint 对比 trainer 与 vLLM 的 sampling logp 差（正常 ~0.01，异常 3~4）。；修复 待定（#9172 open，2026-12-21；建议 server mode 检查 server_info quantization，colocate 已有 #8962 明确报错；未见修复 PR）
- **来源**：https://github.com/huggingface/trl/issues/9172

### TRN-1103 `verl_delta_sharded_retry_false_commit_stale_weights` verl delta_sharded 重试假成功致旧权重

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-12-23

- **原因对象**：RL训练回路 / verl / delta_sharded 权重同步
- **原因行为**：delta_sharded默认verify_every=0，apply失败后失败尝试未让所有sender/rank的delta基线失效，trainer权重未变时重试update_weights仍返回成功并推进step，缺失更新未安装。
- **影响对象**：模型权重；训练信号；训练轨迹（静默错误）
- **影响详情**：rollout 侧 apply 失败可见，但按其提示重试在 trainer 权重不变时返回成功；applied step 前进、generation 恢复，rollout 仍用旧权重生成，logprob/reward 随之偏离；单稠密 BF16 参数即可复现。
- **改进措施**：检测 用单稠密 BF16 参数注入 rollout apply 失败，按 update_weights 提示重试且 trainer 权重不变，检查 applied step 与 rollout 实际权重是否等于目标版本。；修复 待定（#9420 open，2026-12-22；建议失败后跨所有 sender 失效 delta 基线并重播种；未见修复 PR）
- **来源**：https://github.com/verl-project/verl/issues/9420

### TRN-1182 `verl_opo_otb_zero_mask_padding_nan_grad` verl OPO/OTB 零mask行污染梯度与基线

`故障` · `pending_audit` · `rl` · `documented` · `NEW` · 发现 2026-12-26

- **原因对象**：RL训练回路 / verl / verl OPO/OTB/GRPO_PASSK
- **原因行为**：OPO/OTB/GRPO_PASSK 组统计未跳过 response_mask 全零行：全零组 0/0 得 NaN advantage 经 0*NaN 污染 backward；1活跃被零行拆成多成员致基线自消/归零；PASSK 仅1样本崩。
- **影响对象**：训练信号；梯度；可用性/进度（数值异常）
- **影响详情**：verl 0cdfe250d131：组内≥2零mask行且无有效token时OPO 0/0致adv含NaN；masked_sum使pg_loss有限（如0.0），梯度含NaN。1活跃+零行OPO adv归0；1活跃+3零行OTB约1.19e-7；GRPO_PASSK遇1零行抛ValueError。
- **改进措施**：检测 在 CPU 上对 compute_opo_outcome_advantage / compute_optimal_token_baseline_advantage / compute_grpo_passk_outcome_advantage 构造 pad_uid 零 mask 行、全零组、1 活跃+3 零行组，检查 adv 是否 NaN、活跃行 advantage 是否归零/自消、PASSK 是否崩，并 backward 检查 log_prob.grad 是否 NaN。；修复 待定（#9518 open，2026-12-25；建议组统计前过滤 response_mask 全零行并保留真实组 <2 的报错；未见修复 PR/发布）
- **来源**：https://github.com/verl-project/verl/issues/9518

### TRN-1189 `trl_grpo_vllm_tp_ranks_different_completions` GRPO vLLM路径TP组各rank采样不同

`故障` · `pending_audit` · `rl` · `documented` · `var` · 发现 2026-12-27

- **原因对象**：RL训练回路 / trl / GRPOTrainer vLLM TP
- **原因行为**：TP>1 且 use_vllm=True 时 vLLM 打破 TP 组同模型同采样不变量，同组各 rank 收到不同 completions；#8405 只覆盖 transformers generation。
- **影响对象**：输出内容；训练样本流；训练信号（静默错误）
- **影响详情**：2 GPU torchrun、colocate vllm_tensor_parallel_size=1/2：两 rank 同 prompt 返回不同 completions（all_gather 比对 False）；forward/backward 在不同序列上跑，训练正常结束无报错。
- **改进措施**：检测 2 GPU 上让 GRPOTrainer 使用 DistributedConfig(tp_size=2)+use_vllm=True（colocate 与 server 模式），在 reward 函数里对 TP 组各 rank 的 completions 做 all_gather_object 比对是否一致，并检查训练是否报错。；修复 待定（#9237 open，2026-12-26；未见修复 PR；#8405 只让 transformers generation 的 TP 采样一致，vLLM 路径仍未处理）
- **来源**：https://github.com/huggingface/trl/issues/9237
- **关联**：var:TRN-0592

## 观测/评测

### TRN-0096 `metric_flush_key_set_rank_local_contamination` GRPO/RLOO 指标 flush 按本地 key 集合聚合致混列/死锁

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-21 · 旧号 DATA.14

- **原因对象**：观测/评测 / trl / GRPO/RLOO metric flush
- **原因行为**：metric flush 遍历本 rank 本地 pending key 集合并逐 key 调 collective，而 key 集合由条件触发的 reward 函数决定、随 rank 而异；对各 rank 均值再做未加权平均。
- **影响对象**：指标/日志；可用性/进度（静默错误）
- **影响详情**：key 仅单边存在时分布式死锁；各 rank key 集合不同时两条无关指标混进对方聚合；样本数不同时全局指标被触发频次加权。后两者无报错，reward/KL 曲线静默失真，训练 loss 不受影响。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7310；https://github.com/huggingface/trl/pull/7382

### TRN-0168 `long_run_quality_drop_without_nan` loss 正常而下游能力长跑退化：单看标量 loss 会误判健康

`结论` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 LOSS.04

- **原因对象**：观测/评测 / 通用 / 仅依赖标量 loss 的健康判定
- **原因行为**：数据污染、学习率过期、MoE 塌缩或 SDC 累积等导致下游能力下降时，loss 仍缓降或在可接受带内震荡，仅凭标量 loss 判定训练健康会漏检。
- **影响对象**：训练轨迹；指标/日志（质量退化）
- **影响详情**：无显式失败，ckpt 能 resume，评测却一代不如一代；谱/熵/鞅时钟在 loss 之前动。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：本实验室 monitor 的存在理由：谱/熵/鞅时钟在 loss 之前动。

### TRN-0214 `k1_cancels_tim_early_collapse` KL 探针（K1/K3）贴零基线，策略塌缩时仍显示健康

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 RL-KL.01

- **原因对象**：观测/评测 / 通用 / KL 监控探针（K1/K3 估计器）
- **原因行为**：K1=−log r 有符号，batch 内正负抵消；TIM 已在扭曲训练目标时，K1/K3 仍可贴着零基线
- **影响对象**：指标/日志（静默错误）
- **影响详情**：看板显示 KL 健康，而策略已在塌缩；VeXact 文中 recompute 模式前 700 step 奖励已下降，KL 探针几乎不动
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2605.14220

### TRN-0250 `stability_monitor_env_lost_in_torchrun` 稳定性监控开关环境变量经 torchrun 丢失，监控静默未启用

`故障` · `active` · `pretrain` · `verified` · `NEW` · 发现 2026-08-17 · 旧号 OBS.01

- **原因对象**：观测/评测 / megatron-lm / stability monitor 启用开关
- **原因行为**：监控靠 export STABILITY_MONITOR_ENABLED=1 开启，该变量经 torchrun 子进程丢失，_is_enabled() 读到空值即跳过初始化且不报错。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：监控目录里有 JSONL 文件但为 0 字节，排障者以为没有故障；以 export 环境变量经 torchrun 启动即触发。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：`opensource_training_megatron` / megatron-lm-training skill。

### TRN-0251 `empty_metrics_read_as_healthy` 监控文件为空或只有 header 时 dashboard 判为无报警

`故障` · `active` · `shared` · `verified` · `var` · 发现 2026-08-17 · 旧号 OBS.02

- **原因对象**：观测/评测 / 通用 / dashboard 空指标判定
- **原因行为**：监控路径写出的文件为 0 字节或只有 header，dashboard 把无数据当作「无报警」处理。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：KER.01 一类注入可整段跑完无人知道，dashboard 显示健康。
- **改进措施**：检测 待定；修复 待定
- **来源**：引用：同 OBS.01。
- **关联**：var:TRN-0250

### TRN-0252 `job_green_zero_step_progress` 作业显示 Running 但 step 不前进，健康检查看不出

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-08-17 · 旧号 OBS.03

- **原因对象**：观测/评测 / 通用 / 作业健康检查（进程存活/GPU util）
- **原因行为**：调度器/健康检查只看进程存活和 GPU util 非零，不看 step 计数是否增长。
- **影响对象**：可用性/进度；指标/日志（挂起）
- **影响详情**：进程 hang 在集体通信或数据加载时，任务仍显示 Running、GPU util 非零，但 step 计数不涨、ckpt 停在旧 iteration，训练正确性监控收不到新样本。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://arxiv.org/abs/2509.16293

### TRN-0253 `zero_signal_run_reports_success` verl 零信号 GRPO run 无护栏、照常报告成功

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-18 · 旧号 OBS.04

- **原因对象**：观测/评测 / verl / fit loop grad_norm 护栏
- **原因行为**：fit loop 对 grad_norm 只记日志不设护栏，全组同分使 advantage 全 0、grad_norm≈0 时不中止也不告警。
- **影响对象**：指标/日志；训练轨迹（静默错误）
- **影响详情**：全组同分时整个 GRPO run 是 no-op，但正常 exit 0、任务显示成功、指标图全平，ckpt 出的模型与初始化相同，烧完整轮 GPU 才从图表发现什么都没学。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7405
- **关联**：var:TRN-0203

### TRN-0255 `rl_diagnostics_unmasked_padding_positions` trl RL 诊断指标未掩 padding，KL/entropy 失真

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-08-23 · 旧号 OBS.06

- **原因对象**：观测/评测 / trl / Online DPO/PPO/XPO 指标计算
- **原因行为**：指标与 loss 掩码不一致：Online DPO 以未掩码张量算 kl/reward/entropy；PPO 的 approxkl/entropy/ratio 含 padding；XPO 报 policy+ref logprob。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：训练 loss 不受影响，但看板上 objective/kl、entropy、rlhf_reward 等曲线被 padding 系统性拉偏（Online DPO 的 pad 位置贡献有限负值、entropy 膨胀），恰是用来发现 KL 塌缩的探针失准。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/6809；https://github.com/huggingface/trl/issues/6803

### TRN-0257 `loss_path_metrics_weighted_by_window_size` trl GRPO 诊断指标按 micro-batch 平摊，尾窗致偏 2 倍

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-05 · 旧号 OBS.08

- **原因对象**：观测/评测 / trl / GRPOTrainer 指标记录与平均
- **原因行为**：指标每个 micro-batch append 一次，log() 对区间内条目扁平平均而非按 optimizer window 平均；policy_loss 记录时点随 loss_type 在 rescale 前后不一。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：transformers 5.11 把 epoch 尾部 accumulation window 截短为余数时，长短窗按条目数 3:1 加权，policy_loss 记录值与窗口均值差 2 倍（−0.000557 vs −0.001114）；跨 run、跨 loss_type 对比失真。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7047；https://github.com/huggingface/trl/issues/7011

### TRN-0258 `gathered_mean_metrics_double_count_padding` trl 指标先本地归约再 gather，尾批 padding 重复计入

`故障` · `active` · `sft；rl` · `documented` · `var` · 发现 2026-09-06 · 旧号 OBS.09

- **原因对象**：观测/评测 / trl / 多个 trainer 的指标 gather 聚合
- **原因行为**：指标先在 rank 本地 reduce 成标量再 gather_for_metrics，其沿 batch 维切片去 padding 对标量失效；PPO micro-batch 指标按槽位取均值，未写入槽位的零值也被计入。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：数据集不整除 rank 数时，每个 epoch 尾批的 accuracy、KL、margins、entropy 等指标系统性偏移，小数据集/大 world_size 偏差最大；涉及六个 trainer 共 11 处，另有全 1 ratio 下 val/ratio_var 记为 0.2667。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/pull/7045
- **关联**：var:TRN-0257

### TRN-0259 `tp_replicated_tokens_summed_in_metrics` trl 在 TP 下对全部进程累加 num_tokens，计数虚高

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-09-08 · 旧号 OBS.10

- **原因对象**：观测/评测 / trl / num_tokens 指标跨进程累加
- **原因行为**：TP 下各 rank 收到同一份 batch，trl 自建的 num_tokens 指标仍对全部进程求和，漏了 Trainer 基类对 num_input_tokens_seen 已做的 TP 除法；EP 同理。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：无 crash、训练本体正确；tp_size=2 时 num_tokens 恰为真实值 2 倍、tp_size=32 时 32 倍，tokens/s、token 预算与成本核算随之按 TP 度虚高。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7100

### TRN-0260 `synthetic_padding_dilutes_rollout_correction_metrics` verl 离策略诊断均值计入合成 padding 行，训推偏移被低估

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-09-09 · 旧号 OBS.11

- **原因对象**：观测/评测 / verl / compute_offpolicy_metrics
- **原因行为**：_balance_batch 补入 response_mask=0 的 padding 行，compute_offpolicy_metrics 对所有行取平均，padding 行以 logprob 均值 0 / PPL 1 计入而未剔除。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：无 crash；padding 行越多，rollout_corr/log_ppl_abs_diff、training_ppl 等训推 gap 指标越小（同批加 0/1/3 行单调漂移），真实 token 的 logprob 不变；下游 is_padding 过滤救不回已算入的均值。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7771；https://github.com/verl-project/verl/issues/9342

### TRN-0265 `wandb_step_commit_drops_later_logs_same_step` torchtitan W&B 每次 log 即提交 step，验证指标被丢

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-10 · 旧号 OBS.16

- **原因对象**：观测/评测 / torchtitan / WandBLogger.log 的 step 提交
- **原因行为**：WandBLogger.log 以 commit=True 调 wandb.log，每次 log 即提交该 step 行，未把同一 step 的多次 log 累积成一行；验证指标随后才 log 到同一 step。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：无 crash、无 warning，W&B 丢弃已提交 step 的后续 log：默认 log_freq=10 与 validator freq=10 下每次核心验证的指标都缺失，RL post-training 验证同样被吞，validation 面板为空或停在旧值。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/pull/5227

### TRN-0274 `msprof_silent_device_data_loss` msprof 偶发静默丢失 device 侧全部采集数据

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-15

- **原因对象**：观测/评测 / cann / msprof device 侧采集通道
- **原因行为**：aclgraph+superkernel负载下，msprof采集疑似因profiling通道初始化与图捕获/静态kernel编译时序竞态导致device侧数据完全丢失。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：msprof采集aclgraph+superkernel时约13%(15轮失败2次)device侧数据完全丢失：三个CSV不生成、trace设备kernel事件为0；host/AICPU正常、退出码0无报错。与迭代次数无关。--delay在图capture后开启则确定性完全无产出或空trace。
- **改进措施**：检测 采集后校验 op_summary/task_time CSV 存在性与 device flips 数（collection_device_0.log 中 0 device flips 与失败 100% 相关）。；修复 待定（issue open，未见修复 MR；#1099 确定性变体同开）
- **来源**：https://gitcode.com/cann/runtime/issues/1098；https://gitcode.com/cann/runtime/issues/1099

### TRN-0304 `torchair_benchmark_check_recompile_false_negative` torchair benchmark --check 校验别的 kernel

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：观测/评测 / cann / benchmark.py --check 精度校验
- **原因行为**：--check 把 eager_fn 片段重交 torch.compile，重编 kernel 与整网 kernel 不同构（kernel 数与 md5 不同），校验通过不代表整网 kernel 正确
- **影响对象**：测试判定（静默错误）
- **影响详情**：结构校验假阴性：整网 kernel 在 CANN 0923 上实测产生 23% NaN 导致训练 grad_norm=nan，同一 kernel 的 benchmark.py --check 却报 Precision check passed（CosineSim=1.0）；校验工具给出错误通过结论
- **改进措施**：检测 对 --check 结果保持怀疑：对比 TORCH_COMPILE_DEBUG=1 下整网与重编产物 kernel 目录数量与 md5（整网 1 个 vs 重编 2 个即暴露）；以固定 commit 源码核对 asc_graph.py 重复链；修复 待定（issue open；已给出直观对比与根因分析（整网 kernel 重复子计算 vs 片段逻辑语义），尚无修复 MR）
- **来源**：https://gitcode.com/Ascend/torchair/issues/870

### TRN-0381 `pytorch_npu_flight_recorder_hccl_matcher_false_matched` Flight Recorder HCCL 匹配器把不匹配集体通信报全匹配

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-23

- **原因对象**：观测/评测 / torch_npu / Flight Recorder matcher
- **原因行为**：匹配器读首个栈帧名当 HCCL 操作而非 profiling_name，比较内置 type 而非 self.type，dtypes 与自身比——不同 size/dtype 的 collective 判 FULLY_MATCHED，端点不解析
- **影响对象**：测试判定；指标/日志（静默错误）
- **影响详情**：构造 input_sizes=(2,) 与 (3,) 的两个 Op 返回 FULLY_MATCHED；Float 与 Half 同样；hccl:send 0->1 事件 src=dst=-1。排障分布式训练挂起的开发者拿到假阴性干净结果
- **改进措施**：检测 用已知 size/dtype 不同的两个 collective 事件构造单测断言必须 mismatch；修复 修复 MR https://gitcode.com/Ascend/pytorch/merge_requests/48400（open，2026-10-22）：用 profiling_name 识别 HCCL 操作、解析 P2P 端点、比较两个操作的 size/dtype，不一致报 mismatch（关联 issue 自带 CPU-only 复现探针）
- **来源**：https://gitcode.com/Ascend/pytorch/issues/5616；https://gitcode.com/Ascend/pytorch/merge_requests/48400

### TRN-0571 `ops_math_silent_check_step0_and_zero_state_freeze` aclnnSilentCheck 首步漏报与零值状态冻结

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：观测/评测 / cann / SilentCheckV2 判定与状态更新
- **原因行为**：stepRef==0 分支（V2 语义错误下沉到 V1 kernel）跳过全部阈值判定一律返回正常并抹平 sfdaRef 历史；val==0.0 时跳过状态更新返回成功但状态冻结。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：910B3：stepRef=0 时 val=5000（阈1000）应 L1 得 result=0，inf/nan/1e9 阈全放行，stepRef=1 时恢复；val=0.0（含 -0.0）时入参 [70,70,400]/7 出参原样未变（资料要求 [0,0,400]/8），1e-45 正常更新。
- **改进措施**：检测 首步注入已知超阈/NaN 值验证 result 是否仍 0；stepRef=0/1 同输入对照；检查 val=0 调用后 sfdaRef/stepRef 是否前进。；修复 待定（两 issue open：#4364/#4367；修复 PR !6956 仅修 result 空指针，判定分支与状态冻结未见修复 MR）
- **来源**：https://gitcode.com/cann/ops-math/issues/4364；https://gitcode.com/cann/ops-math/issues/4367
- **关联**：cross:INF-2328；cross:INF-2329

### TRN-0576 `msprobe_cosine_compare_overflow_underflow_misjudge` msprobe Cosine 比对大数溢出与微小值误判

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-01

- **原因对象**：观测/评测 / cann / cosine 相似度数值稳定性
- **原因行为**：直接用原始数值算点积与 L2 范数（float64 机器精度判零向量）：有限大数平方/点积溢出产生 inf/inf、0/inf；很小的非零向量因范数下溢被当全零，正交/反向微小向量返回 1.0。
- **影响对象**：测试判定；指标/日志（静默错误）
- **影响详情**：实测：相同大数向量报「Nan 数据含 NaN」（应 1.0）；大数 vs 非平行向量得 0.0（应 0.707）；正交微小向量得 1.0（应 0）；反向微小向量得 1.0（应 -1.0）——相同数据被误报或真实方向差异被掩盖。
- **改进措施**：检测 用 issue 附带 4 组边界用例（±1e200/±1e308/1e-200）做比对器自测。；修复 修复方案已在 issue 给出（按最大绝对值预缩放再算点积/范数、仅真零走全零分支、原地缩放不动调用方输入）；未见独立修复 MR 合入记录，未核实。
- **来源**：https://gitcode.com/Ascend/msprobe/issues/665
- **关联**：cross:INF-2327

### TRN-0600 `opsnn_foreach_log_ut_always_green` foreach log 族 UT 校验失效：kernel 全错也 PASSED

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-03

- **原因对象**：观测/评测 / cann / ops-nn UT compare_data.py
- **原因行为**：三个接口的 compare_data.py 算出 diff_idx 却不用、无条件打印 PASSED、无 sys.exit(1)；log1p golden 用 np.log(x+1) 与错误实现同源；C++ 只看 system() 退出码
- **影响对象**：测试判定；数值结果（静默错误）
- **影响详情**：foreach_log/log1p/log2 的内核 UT 无论 kernel 输出多错都打印 PASSED 并判定通过，CI 长期绿；#7977 的 log1p 小输入返 0 精度缺陷即使值域命中也被同源 golden 掩盖，UT 永久绿，缺陷可跨版本静默存续。
- **改进措施**：检测 故意注入错误输出验证 UT 判定链；对照 foreach_log10 修好的正确写法；修复 待定（issue open；修法明确：diff_idx 判定分支 + sys.exit(1) + golden 改 np.log1p + system() 退出码传播，参照 foreach_log10 已修写法）
- **来源**：https://gitcode.com/cann/ops-nn/issues/7998

### TRN-0613 `opsnn_kl_div_grad_golden_scalar_broadcast` KL 梯度 golden 标量/广播参考错误

`故障` · `retired` · `shared` · `documented` · `var` · 发现 2026-11-04

- **原因对象**：观测/评测 / cann / kl_div 两算子 CPU golden
- **原因行为**：两 golden 无条件读 shape[0]（标量 IndexError）；广播输入 mean 分母用未广播元素数、batchmean 未按 self batch 维，参考梯度错
- **影响对象**：测试判定（静默错误）
- **影响详情**：标量输入四种 reduction 全部无法生成参考；混合广播输入 mean 梯度放大 2 倍、batchmean 分母错——kernel 与 golden 同错时 UT 给假阳性，kernel 对 golden 错时给假阴性，精度回归判定失真
- **改进措施**：检测 golden 与真实 PyTorch autograd 对拍（修复 PR 以 336 例 autograd 对照验证）；修复 修复 MR https://gitcode.com/cann/ops-nn/merge_requests/13570 （open）：mean 分母按 pointwise 广播 shape、batchmean 按 self batch 维（标量 self 按 1）、保持标量输出 shape/dtype，20 个 ST CSV 用例；336 例 autograd 对照 210→336 全过；未核实合入
- **来源**：https://gitcode.com/cann/ops-nn/issues/8064；https://gitcode.com/cann/ops-nn/merge_requests/13570
- **关联**：var:TRN-0600

### TRN-0628 `msprobe_nan_check_backward_direction_swap` msprobe nan_check 反向方向搞反漏存误存

`故障` · `retired` · `shared` · `documented` · `NEW` · 发现 2026-11-05

- **原因对象**：观测/评测 / msprobe / nan_check backward hook
- **原因行为**：API backward hook 交换两侧梯度后内部 output 才是反向计算梯度，isnan 保存逻辑误用内部 input 作条件，判断方向错误。
- **影响对象**：指标/日志；测试判定（静默错误）
- **影响详情**：反向新产生 NaN 时不保存（漏存：sqrt(0) 零梯度反向 NaN 无 .pt）；传入梯度含 NaN 而反向正常时反而保存（误存）。12 项验证修复前 6 项失败。
- **改进措施**：检测 sqrt(0) 零梯度反向与 relu(-1) NaN 传入梯度两组金丝雀场景对照 dump 文件存在性。；修复 修复 PR https://gitcode.com/Ascend/msprobe/pull/1138（open）：按反向计算结果决定保存，补经过真实 backward hook 的回归；179 上 3 场景×2 detail×2 data_mode 12 项修复后全过、85 项 UT 通过。未发布。
- **来源**：https://gitcode.com/Ascend/msprobe/issues/669；https://gitcode.com/Ascend/msprobe/pull/1138

### TRN-0651 `megatron_moe_aux_loss_substring_misreport` aux_loss 子串误判上报伪 0 指标

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-11-07

- **原因对象**：观测/评测 / megatron-lm / aux loss 键名子串判断
- **原因行为**：training_log 用 "aux_loss" in <type字符串> 子串测试，seq_/global_aux_loss 均命中；router 从不记录该指标，tracker 预创建为全 0。
- **影响对象**：指标/日志（静默错误）
- **影响详情**：控制台/TensorBoard/W&B 在真实 seq/global_load_balancing_loss 旁恒 0 上报（实测 tensor(0.) vs 真实 0.5）；误导读表与基于日志的均衡性告警。
- **改进措施**：检测 检查 tracked 键集合是否只含配置类型对应指标；日志里出现恒 0 且与真实指标并存的 load_balancing_loss 即该缺陷签名。；修复 待定：issue open（2026-11-01，comments=1 未取），未见修复 PR；aux_loss 列表值、sinkhorn、none、quantile_balancing 行为正确。
- **来源**：https://github.com/NVIDIA/Megatron-LM/issues/8808

### TRN-0664 `verl_rollout_logprob_refit_last_round_only` verl rollout logprob 对拍只查末轮假 PASS

`故障` · `active` · `rl` · `documented` · `NEW` · 发现 2026-11-08

- **原因对象**：观测/评测 / verl / rollout_logprob_diff 脚本
- **原因行为**：scripts/rollout_logprob_diff.py --refit-rounds N 记录每一轮但只检查最后一轮摘要：早期 refit 轮可超阈值或产出非有限指标，最终轮健康即返回成功。
- **影响对象**：测试判定；训练信号（静默错误）
- **影响详情**：第 1 轮 refit 超阈或 NaN/Inf、末轮恢复正常时脚本打印 PASSED、退出码 0；29 项 CPU 回归测试在原脚本上 27 项失败/2 项通过，其中 17 项证实假成功退出码；QAT/低精度对齐验收结果失真。
- **改进措施**：检测 对每轮 refit_runs 历史断言 finite kl 与 k3_kl<阈值；检查退出码与逐轮记录一致性。；修复 修复 PR https://github.com/verl-project/verl/pull/8564（open 2026-11-05）：校验每个已记录轮次（finite kl/k3_kl + k3_kl<--max-k3-kl），任一轮失败即失败并报轮号与指标；29 项 CPU 回归（原始脚本 27 失败/2 过）。未合。
- **来源**：https://github.com/verl-project/verl/pull/8564

### TRN-1200 `msswift_compute_acc_cu_seqlens_cross_boundary` ms-swift padding_free seq_acc 跨样本配对

`故障` · `pending_audit` · `sft；pretrain` · `documented` · `NEW` · 发现 2026-12-28

- **原因对象**：观测/评测 / ms-swift / compute_acc 指标
- **原因行为**：compute_acc(seq, cu_seqlens) 先移位 labels/preds，却用未调整 cu_seqlens 切 masks，把序列 i 末 token 预测与 i+1 首 token 标签配对。
- **影响对象**：指标/日志；测试判定（静默错误）
- **影响详情**：padding_free+seq 模式下首 token 被监督（pretraining、--loss_scale all、completion_only_loss=False）或含 1-token 序列时，seq_acc 被跨边界配对污染；标准 SFT mask=-100 时隐藏；CPU 复现。
- **改进措施**：检测 在 CPU 上构造两条各 4 token 的 packed batch，分别以 padded（[2,4]）与 padding_free（[1,8]+cu_seqlens=[0,4,8]）调用 swift.metrics.compute_acc(acc_strategy='seq')，令首 token 有监督，比较两者 seq_acc 是否一致。；修复 修复 PR https://github.com/modelscope/ms-swift/pull/10935 （open，2026-12-27；调整 cu_seqlens 对应的 masks 边界以排除跨序列配对；未合入/发布未核实）
- **来源**：https://github.com/modelscope/ms-swift/issues/10934；https://github.com/modelscope/ms-swift/pull/10935

## 配置/参数

### TRN-0024 `training_args_env_leak_sticky_bf16_precision` TrainingArguments 环境变量泄漏使 fp32 配置沿用 bf16

`故障` · `active` · `sft；rl` · `documented` · `NEW` · 发现 2026-09-22 · 旧号 NUM.15

- **原因对象**：配置/参数 / transformers / TrainingArguments 混精环境变量
- **原因行为**：transformers<5 的 TrainingArguments 把混精写进进程级环境变量，下次实例化再读回作默认值，bf16=False 与未设置不可区分；旧版 accelerate 未显式传参时也回落读该变量。
- **影响对象**：数值结果；输出分布（静默错误）
- **影响详情**：同进程先建 bf16 配置（TRL 默认 bf16=True）后，bf16=False 的 trainer 或 bare Accelerator 静默继承 bf16 autocast，评测/打分/第二阶段误差约 1e-4、易被当噪声；trl CI 实测 1709/2200 元素 mismatch。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/huggingface/trl/issues/7320；https://github.com/huggingface/trl/pull/7321

### TRN-0056 `dead_or_shadowed_arg_silent_noop` 配置参数声明未消费或被硬编码覆盖而静默无效

`故障` · `active` · `pretrain；rl` · `documented` · `var` · 发现 2026-08-19 · 旧号 CKPT.07

- **原因对象**：配置/参数 / ms-swift / mtp_shared_weights 死参数
- **原因行为**：参数声明后从未被消费（死参数）或被硬编码覆盖：ms-swift --mtp_shared_weights 无 consumer；verl 用硬编码 value_model 覆盖 critic model_type；另有多个同型键。
- **影响对象**：模型权重；性能/资源（静默错误）
- **影响详情**：无报错、无日志差：ms-swift 训出 N 层独立 MTP 权重而非部署用的单层重复 drafter；verl 自定义 critic 引擎静默退回 stock；SP、FSDP2、router replay 等设置静默不生效，曾被误读成显存容量问题。
- **改进措施**：检测 待定；修复 修复 PR https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5412 （open，2026-12-27；统一 12 组废弃参数迁移并追踪显式 CLI 传参；未合入/发布未核实）
- **来源**：https://github.com/modelscope/ms-swift/issues/9936；https://github.com/verl-project/verl/issues/7460；https://github.com/verl-project/verl/issues/7463；https://github.com/verl-project/verl/issues/7462；https://github.com/verl-project/verl/issues/7476；https://github.com/huggingface/trl/issues/6791；https://github.com/verl-project/verl/pull/7597；https://github.com/verl-project/verl/issues/7662；https://github.com/NVIDIA/Megatron-LM/issues/9376；https://gitcode.com/Ascend/MindSpeed-LLM/issues/2029；https://gitcode.com/Ascend/MindSpeed-LLM/merge_requests/5412
- **关联**：var:TRN-0055

### TRN-0246 `fsdp_engine_dtype_config_ignored_rollout_trainer_split` verl FSDP 引擎不读 dtype 配置，训练侧静默保持 BF16

`故障` · `active` · `rl` · `verified` · `var` · 发现 2026-10-09 · 旧号 RL-RO.24

- **原因对象**：配置/参数 / verl / FSDP 引擎 dtype 配置读取
- **原因行为**：FSDP 引擎从不读取 fsdp_config.dtype，compute dtype 只来自 mixed_precision.param_dtype，mixed_precision 为默认 None 时硬编码为 bfloat16。
- **影响对象**：训练信号（静默错误）
- **影响详情**：无报错；设 rollout.dtype 与 fsdp_config.dtype 为 float16 时 rollout 为 FP16、trainer 仍为 BF16，GradScaler 也被跳过；k3_kl 约为真 FP16 配置的 63 倍。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/8076
- **关联**：var:TRN-0245

### TRN-0308 `mindspeed_msswift_fsdp_decoupled_grad_mapping_missing` ms-swift Megatron-FSDP 精度优化器梯度静默丢失

`故障` · `active` · `shared` · `documented` · `NEW` · 发现 2026-10-17

- **原因对象**：配置/参数 / ms-swift / DDPConfig 同名拷贝构造
- **原因行为**：swift 同名字段拷贝构造 DDPConfig，漏掉 use_precision_aware_optimizer→megatron_fsdp_use_decoupled_grad 映射，FusedAdam 跳过无梯度参数且不报错
- **影响对象**：梯度；模型权重（静默错误）
- **影响详情**：Megatron-FSDP v1 + use_precision_aware_optimizer=True（MCore 0.19.x）出现零梯度范数、参数不更新；训练继续跑、无报错，官方 Megatron-LM 入口同配置正常，swift 封装下静默失效
- **改进措施**：检测 开启精度优化器时核对 megatron_fsdp_use_decoupled_grad 实际取值；观察 grad_norm 是否恒 0/参数指纹不变；修复 待定（issue open：最小示例已隔离 swift 配置构造缺陷，期望按官方入口把 decoupled-gradient 跟随 use_precision_aware_optimizer；swift 侧修复未提交）
- **来源**：https://github.com/modelscope/ms-swift/issues/10351

## 构建/发布

### TRN-0135 `rocm_wheel_silent_loss_parity_regression` ROCm wheel 7.2→7.14 致梯度 NaN 与 loss 失配

`故障` · `active` · `pretrain` · `documented` · `NEW` · 发现 2026-08-23 · 旧号 KER.04

- **原因对象**：构建/发布 / pytorch / ROCm 7.14 wheel 内 kernel
- **原因行为**：同一训练代码与配置仅把 ROCm 7.2 PyTorch wheel 换成 7.14 wheel，错值来自发行版 kernel/builder 差异，训练框架侧无从断言。
- **影响对象**：梯度；训练信号（数值异常）
- **影响详情**：torchtitan Qwen3 MoE FSDP+TP+EP 配置下部分 run 梯度范数极大或 NaN，另一些仅 loss parity 偏差；不跑 parity golden 只能看到梯度范数异常大，本地极难归因到 wheel；7.2 wheel 对照稳定。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/pytorch/torchtitan/issues/4205

## 待定

### TRN-0136 `framework_version_drift_silent_loss_divergence` verl 版本升级后蒸馏 loss 自第一步静默分叉

`故障` · `active` · `rl` · `documented` · `var` · 发现 2026-08-26 · 旧号 KER.05

- **原因对象**：待定 / verl / 共有 trainer/数据/kernel 路径
- **原因行为**：verl v0.9.0 到 HEAD 之间的未定位变更使同脚本、同数据、同种子的蒸馏数值路径漂移，框架侧无 assert、无警告；根因尚未定位。
- **影响对象**：训练信号（静默错误）
- **影响详情**：多教师 OPD（GRPO+FSDP2+vLLM rollout/teacher）下 distillation/loss、teacher_mass、student_mass 自第一步起与基线版本不一致，全程有限、无 NaN、无 crash；B300 与寒武纪 MLU 均复现。
- **改进措施**：检测 待定；修复 待定
- **来源**：https://github.com/verl-project/verl/issues/7540；https://github.com/verl-project/verl/pull/7597
- **关联**：var:TRN-0135
