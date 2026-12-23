# NPU 训练故障历史补录

截至 2026-12-23 15:47（北京时间），训练侧有 170 条公开来源进入下表，归为 78 组。新编目 23 条，测试盲区 13 组，留观 34 组，不收录 8 组。

## 范围和核查方式

| 公开仓库 | Issue | PR 或 MR | 本侧来源 | 本侧主库候选 |
|---|---:|---:|---:|---:|
| cann/ops-cv | 2876 | 4052 | 9 | 2 |
| cann/ops-test-kit | 686 | 852 | 15 | 0 |
| flashserve/flash-linear-attention-npu | 529 | 1213 | 146 | 21 |

按创建时间分页取回公开记录，包含开放、关闭和已合入的条目。两库合计盘点 10,208 条。扣除[此前核查](npu_backfill_2026-12-23.md)涉及的 23 个问题、7 条相关修复，以及保守过滤的 72 项后，GLM-5.4 对 10,106 条标题及相关片段做了 29 批初筛，共标出 1,010 条。过滤项中有两份比较器报告经核对属于测试误判，已纳入对应盲区。

结合独立筛查与同因修复追溯，1,038 项公开来源在两库留下逐组判断。初筛未入选的记录没有逐条作出拒收判断。按源链接、调用路径和触发条件查重，分支回移合在同一组。三个根因同时涉及训练与推理，分别描述各自症状并用双向关系关联。

各项设备结果来自公开报告或维护者的验证记录。本次没有在 NPU 上独立复跑。只由代码和公式支持的结论已标明证据边界。候选写入为 pending_audit，后续按日常流程审计。未改日扫水位或生产检索快照。

## 候选复核与证据边界

逐条复核时，GLM-5.4 对本侧候选给出 16 条支持、5 条需核查、2 条建议留观。模型仅看到材料片段。以下记录说明建议留观后保留为待审候选的依据，以及部分额外核查。

- [TRN-1132](../../catalog/entries/TRN-1132.yaml)　哨兵和参考梯度对照显示非整块的尾行未被写入。原 Triton 路径已停止维护，提案未合入。记录历史行为，修复状态保持未核实。
- [TRN-1138](../../catalog/entries/TRN-1138.yaml)　训练报告有跳步和拆分回放，支持记录梯度异常。报告者的本地修改与未合入的 PR 分开处理，不外推到 A5。
- [TRN-1125](../../catalog/entries/TRN-1125.yaml)　本机按 B=2、H=2、T=7、K=4 复算读地址，第二批的两个头读到的块号从旧式的 1、2 变为 2、3。只验证索引公式。
- [TRN-1146](../../catalog/entries/TRN-1146.yaml)　本机对单步自然对数增量 −ln(2) 复算，旧式一、两步的衰减分别为 0.618503 和 0.382546，转换底数后分别为 0.5 和 0.25。只验证数学表达式。
- [TRN-1145](../../catalog/entries/TRN-1145.yaml)　训练方在 #859 回访中确认 #869 解决问题。主线合入和 v26.9.1 回移无法证明任意一个 26.10.0 安装包都包含该修复。
- [TRN-1147](../../catalog/entries/TRN-1147.yaml)　2D 与 3D 实测来自 #2176 和 #1543。!2426 合入于 11 月 12 日，!3085 和 !3106 合入于 11 月 28 日，以合入字段为准。

## 主库候选

| 主要来源 | 记录 | 判断依据 | 核查方法 |
|---|---|---|---|
| [flash-linear-attention-npu PR #31](https://github.com/flashserve/flash-linear-attention-npu/pull/31) 等 2 项 | [TRN-1125 Triton 因果卷积反向按单头宽度跨批读取梯度](../../catalog/entries/TRN-1125.yaml) | 定长分支把批次起点乘以单头宽度 K 寻址 dy，实际每步跨 H 个头、宽度为 D。第二个批次起会读到别的头或批次的上游梯度。 | 令 B=2、H=2，给四个批头组合赋不同的常量 dy。比较整批反向和逐样本反向的 dx，再测单头、变长对照。 |
| [flash-linear-attention-npu #448](https://github.com/flashserve/flash-linear-attention-npu/issues/448) 等 2 项 | [TRN-1126 A5 KDA 强门控拆分指数使反向梯度变成 NaN](../../catalog/entries/TRN-1126.yaml) | 融合反向用共享锚点拆分门控指数。强衰减下一个因子溢出为无穷，另一个下溢为零，两者相乘得到 NaN。 | 固定同源前向保存值和输入，分别以 -1、-5 为门控下界，比较每路梯度的有限性和解析零值，覆盖短序列和长序列。 |
| [flash-linear-attention-npu #544](https://github.com/flashserve/flash-linear-attention-npu/issues/544) 等 2 项 | [TRN-1127 KDA 反向尾块矩阵乘读到未清零的对齐行](../../catalog/entries/TRN-1127.yaml) | A2 反向把 Upper GEMM 的归约长度 2×future 向上对齐到 16，却只写有效行。对齐区残留数据会进入矩阵乘。 | 保持前向保存量相同，对照整包与分段的五路梯度。分别测 T=640+768 和 640+783，再改变尾块对齐余数。 |
| [flash-linear-attention-npu #873](https://github.com/flashserve/flash-linear-attention-npu/issues/873) 等 3 项 | [TRN-1128 A5 KDA 反向重算短尾时误用累加前的门控值](../../catalog/entries/TRN-1128.yaml) | 短块向量计算在累加门控 gk 写回完成前重新加载数据，exp2 可能使用原始 g，随后才写出的 gk 本身仍正确。 | 用 512+1536、513+1535、65+63 三组长度，按段比较最后一个有效 token 的 w、qg、kg，保留 gk 与 u 作对照。 |
| [flash-linear-attention-npu #874](https://github.com/flashserve/flash-linear-attention-npu/issues/874) 等 3 项 | [TRN-1129 KDA 单头反向窗口把工作区残留带进梯度](../../catalog/entries/TRN-1129.yaml) | 通用架构的 WY 方阵乘在末尾单头窗口只运行一次，临时区没有被完整覆盖。旧值传入 dAkk，再污染后续梯度。 | 用 H=1 与 H=2、T=64 的相同输入，分别预填不同字节值，比较每路梯度，再以单独的数值参考检查精度。 |
| [flash-linear-attention-npu #819](https://github.com/flashserve/flash-linear-attention-npu/issues/819) 等 4 项 | [TRN-1130 SolveTri 接受定长布局和变长边界后跨样本求解](../../catalog/entries/TRN-1130.yaml) | 主机端允许定长布局和变长元数据同时传入。内核沿拼接后的总序列等距切块，忽略各段起点，未对齐的块会跨越样本边界。 | 用段长 [37,64,100,120,80,512,90,200]、chunk_size=64 验证定长布局附带变长元数据会明确报错，再比较 TND 和逐段参考的输出与梯度。 |
| [flash-linear-attention-npu #924](https://github.com/flashserve/flash-linear-attention-npu/issues/924) 等 4 项 | [TRN-1131 GDN 与 KDA 共用 DHU 反向扫描忽略非零末态梯度](../../catalog/entries/TRN-1131.yaml) | 接口接收 dht，但设备端总从零开始反向扫描。每条序列和每个 value head 的非零末态梯度都没有用作初值。 | 固定其他输入，依次传空、全零和非零 dht。令局部贡献为零、衰减为 1 时应有 dh0=dht，再用 one-hot k 检验 dv2。 |
| [flash-linear-attention-npu #958](https://github.com/flashserve/flash-linear-attention-npu/issues/958) 等 3 项 | [TRN-1132 Triton L2Norm 反向向下取整漏写尾行梯度](../../catalog/entries/TRN-1132.yaml) | D≤512 融合路径以 T//16 计算工作量，末尾不足 16 行的块没有分配给任何程序，dx 保留了分配时的内容。 | 对照 T=64、70、137，按完整块与尾行分别比对 dx。用已知哨兵预填输出核查写入覆盖，保持输入与上游梯度有限。 |
| [flash-linear-attention-npu #964](https://github.com/flashserve/flash-linear-attention-npu/issues/964) 等 3 项 | [TRN-1133 A2 KDA 反向重算的 w 在相同输入下重复执行不一致](../../catalog/entries/TRN-1133.yaml) | A2 重算内核的 beta 乘法后缺少显式向量流水依赖。补丁同时改了 FP32 beta 的尾块复制对齐，原 BF16 用例的单一根因待消融确认。 | 固定原 Stable 后端、Hv=4、T=129，分槽重复比较。分别应用向量屏障和复制长度修改，并区分 BF16 与 FP32 beta。 |
| [flash-linear-attention-npu #1027](https://github.com/flashserve/flash-linear-attention-npu/issues/1027) 等 3 项 | [TRN-1134 旧版 KDA 反向 WY 未等写回完成便读取中间量](../../catalog/entries/TRN-1134.yaml) | 旧 WY 内核中 S3a 写 dW 后 S3b 立即读，S6 写 Tza 后 S7 立即读。两处都缺少 FIX 写回到 MTE2 读取之间的完成依赖。 | 先核实实际入口是否选择旧 key 101，再逐项对照 dW、Tza 的完成顺序和中间量。用同一检查点分别长跑并记录首次非有限梯度。 |
| [flash-linear-attention-npu #1156](https://github.com/flashserve/flash-linear-attention-npu/issues/1156) 等 3 项 | [TRN-1135 KDA 反向 WY 多次降为 BF16 放大归约相消误差](../../catalog/entries/TRN-1135.yaml) | arch22 的 WY 路径将 dW、kE、Zb、Tza 依次舍入到 BF16，中间量偏差在有抵消的 dA_log 归约中被放大。 | 沿用原始 4547、6404、9110 的输入与阈值，逐项比较 dA_log 的绝对误差和 100 次 CT 统计，保留两档参考和中间量。 |
| [flash-linear-attention-npu #1192](https://github.com/flashserve/flash-linear-attention-npu/issues/1192) 等 3 项 | [TRN-1136 KDA 前向低精度幂链求逆使视觉语言模型首步损失为 NaN](../../catalog/entries/TRN-1136.yaml) | arch22 在 16 阶块内通过低精度幂链求逆。键向量方向高度一致时，较大中间量反复舍入再相消，误差经状态递推放大。 | 回放首个非有限输出所在层的有限输入，对照 FP64 三角求逆、FP32 前代与设备 akk，跟踪各块状态并在原训练路径核验首步 loss。 |
| [flash-linear-attention-npu #900](https://github.com/flashserve/flash-linear-attention-npu/issues/900) 等 3 项 | [TRN-1137 A5 上下文并行合并过早释放多头共用的 UB](../../catalog/entries/TRN-1137.yaml) | A5 上同一向量核的多个头复用 fp32Buf。原序言在装完所有头前就通知 Cube 可以写入，上一头的矩阵乘结果可能覆盖下一头仍要用的数据。 | 比较 Hv=64、128、256 的整条合并路径，分别取 N=1、2、3，固定输入重复运行并按头对照 CPU 正向和反向转置结果。 |
| [flash-linear-attention-npu #1312](https://github.com/flashserve/flash-linear-attention-npu/issues/1312) 等 2 项 | [TRN-1138 饱和门控下 KDA 反向分带矩阵乘中间积溢出](../../catalog/entries/TRN-1138.yaml) | 分带矩阵乘在恢复缩放前先把梯度与放大的门控因子相乘。强衰减和较大上游梯度叠加时，有限输入的中间乘积可超出 FP32 范围。 | 逐段回放 Prepare、DHU、Finalize，记录第一次出现非有限值的带和通道，与 FP64 比较。对不同门控深度及上游梯度量级分别回归。 |
| [flash-linear-attention-npu #1402](https://github.com/flashserve/flash-linear-attention-npu/issues/1402) 等 3 项 | [TRN-1139 A5 KDA 反向以饱和 sigmoid 值求导过早归零](../../catalog/entries/TRN-1139.yaml) | 正饱和区 sigmoid(x) 在有限精度下先舍入为 1，再用 sigmoid(x) 乘以 1−sigmoid(x) 求导时，原本非零的小梯度会过早变成零。 | 扫描 raw_g 的正饱和区，对照稳定的 FP64 导数及逐项 dg、ddt_bias。保持矩阵乘与重算缓存不变，单独替换导数公式复测。 |
| [flash-linear-attention-npu #1447](https://github.com/flashserve/flash-linear-attention-npu/issues/1447) 等 2 项 | [TRN-1140 GDN 训练示例在反向调用时丢弃初态和末态梯度](../../catalog/entries/TRN-1140.yaml) | 示例的自动求导反向固定调用阶段算子链，将 h0、dht 和 dh0 硬编码为 None，末态的上游梯度没有传入，也没有向初态返回梯度。 | 比较只依赖末态的损失和只依赖主输出的损失，检查 initial_state.grad 与受 dht 影响的参数梯度，再以独立 DHU 及有限差分核对。 |
| [flash-linear-attention-npu #1705](https://github.com/flashserve/flash-linear-attention-npu/issues/1705) 等 4 项 | [TRN-1141 A5 GDN 前向过早导出供反向使用的归一化 Q](../../catalog/entries/TRN-1141.yaml) | 融合前向在向量核完成 q_hat 的布局转换前就允许 MTE3 搬出，导出的保存值可能不完整，反向会读取该值。 | 固定变长输入逐次对齐布局，比较第七项 q_hat 和独立 Prepare 的 Q，同时回放反向并记录各路梯度。短轮次可能漏检。 |
| [flash-linear-attention-npu #242](https://github.com/flashserve/flash-linear-attention-npu/issues/242) 等 4 项 | [TRN-1142 SolveTri 的非对齐尾块污染 GDN 前向和反向梯度](../../catalog/entries/TRN-1142.yaml) | 最后一个对角块不足 16 行时，原实现仍按整块搬运。无效填充区中的非有限数据可能参与三角求逆，污染有效结果。 | 保留相同输入，比较最后一段尾长为 32、39、48 的逐段参考和整包结果。重复运行并同时检查前向及五路梯度是否有限。 |
| [ops-cv #1156](https://gitcode.com/cann/ops-cv/issues/1156) 等 2 项 | [TRN-1143 GridSampler2D 反向在空采样网格下返回残留梯度](../../catalog/entries/TRN-1143.yaml) | 空 grid 使 Host 直接置 workspaceSize=0 并返回成功，未给仍非空的 inputGrad 安排清零。调用方预分配的梯度缓冲保留旧值。 | 按 MR 的合法形状取 FP32 input/dx=[1,1,5,8]、grid=[1,0,3,2]、gradOutput=[1,1,0,3]，预填非零哨兵后运行完整反向，逐元素断言 dx 为零。分别覆盖仅请求 dx、同时请求两个梯度、C=0 且 gridGrad 非空。另用非空网格对照。 |
| [flash-linear-attention-npu PR #569](https://github.com/flashserve/flash-linear-attention-npu/pull/569) 等 3 项 | [TRN-1144 KDA 反向状态更新先降精度再相减，放大块尾门控梯度误差](../../catalog/entries/TRN-1144.yaml) | 反向状态扫描先把 QGᵀ·dO 和 Wᵀ·dVscan 的矩阵乘结果各自舍入到 BF16 或 FP16，再相减并更新状态。两项接近时丢失的低位会放大差值误差，传至块尾的门控梯度 dg。 | 固定输入、双标杆及阈值，对照旧版和 FP32 更新版的 dg。检查第 63 个零基下标及前后位置，分别记录两路矩阵积在相减前后的数值。 |
| [flash-linear-attention-npu #859](https://github.com/flashserve/flash-linear-attention-npu/issues/859) 等 6 项 | [TRN-1145 KDA 重算漂移改变专家路由并触发检查点形状错误](../../catalog/entries/TRN-1145.yaml) | KDA 前向准备阶段的乘数缓存与下一任务共享地址，归还时读取仍可能在途。重算得到的激活偏离原前向结果，改变后续专家分派。 | 在检查点前后保存 KDA 输出、路由选择和各专家接收数量。多流回放同一变长输入，找出最早出现分歧的张量。 |
| [flash-linear-attention-npu PR #1424](https://github.com/flashserve/flash-linear-attention-npu/pull/1424) 等 3 项 | [TRN-1146 KDA 反向重算漏做指数底数转换](../../catalog/entries/TRN-1146.yaml) | 关闭内部门控且启用 exp2 时，A5 标量路径直接累加自然对数域的输入，后续按以 2 为底的对数解释，漏乘 1/ln(2)。 | 用单步 −ln(2) 和重复两步分别检查衰减 0.5 和 0.25。比较 exp 与 exp2 在相同自然对数输入上的重算结果。 |
| [ops-cv #2176](https://gitcode.com/cann/ops-cv/issues/2176) 等 5 项 | [TRN-1147 GridSampler 确定性反向将工作区残留值累加到输入梯度](../../catalog/entries/TRN-1147.yaml) | 确定性内核的发射线程清零 tmpOut，但 VF 线程可能未读到新值。2D 小网格只写少量槽，汇总时扫描全部 256 个槽，索引为零的旧值会累加到 dx[0]。 | 固定输入，在干净和预填已知非零值的工作区下分别跑小网格反向，另测大网格后复用工作区。逐元素对照独立参考，单独检查 dx[0]，比较同一进程首次与后续执行及多进程首轮结果。3D 另测 BF16 反射填充与 FP32 对照。 |

## 测试盲区

| 主要来源 | 记录 | 判断依据 | 核查方法 |
|---|---|---|---|
| [ops-test-kit #157](https://gitcode.com/cann/ops-test-kit/issues/157) 等 2 项 | [重建输入丢失 requires_grad，旋转位置编码反向的两路输出恒为零](../../catalog/blindspots.md) | 输入插件执行后，框架从原数组重建张量，丢失求导标记。上层接口因而没有将 x 送到底层反向计算。 | 分别开启和关闭旋转因子的求导标记，逐项核对 dx、dcos 和 dsin，并在设备调用前记录 requires_grad。 |
| [ops-test-kit #646](https://gitcode.com/cann/ops-test-kit/issues/646) 等 2 项 | [PyTorch 多输出反向测试跳过可求导分量](../../catalog/blindspots.md) | 仅前向通过掩盖梯度未生成。 | 同时检查前向值、索引和梯度数量，单独篡改梯度应失败。 |
| [ops-test-kit #647](https://gitcode.com/cann/ops-test-kit/issues/647) 等 2 项 | [TensorList 输入反向测试只比较前向输出](../../catalog/blindspots.md) | 只遍历顶层输入会漏掉全部列表成员。 | 保留调用层级，按输入顺序核查每一项梯度和缺失项。 |
| [ops-test-kit #649](https://gitcode.com/cann/ops-test-kit/issues/649) 等 2 项 | [PyTorch 反向只接受实浮点输入，复数梯度缺失](../../catalog/blindspots.md) | 复数前向通过不能证明反向正确。 | 分别用实数、复数与整型输入，核查可导集合和设备、参考两端梯度。 |
| [ops-test-kit #652](https://gitcode.com/cann/ops-test-kit/issues/652) 等 2 项 | [原地算子反向多轮执行未关联原始输入梯度](../../catalog/blindspots.md) | 仅验证改写后的前向结果，无法覆盖反向。 | 执行多轮原地和等价非原地操作，核对每轮梯度和输出槽。 |
| [ops-test-kit #655](https://gitcode.com/cann/ops-test-kit/issues/655) 等 2 项 | [关键字张量没有进入反向梯度采集](../../catalog/blindspots.md) | 位置参数的梯度正常会掩盖其他输入漏检。 | 对 aweights 单独构造梯度偏差，与整数 fweights 和 out 缓冲区区分。 |
| [ops-test-kit !796](https://gitcode.com/cann/ops-test-kit/merge_requests/796) | [TF ResourceApply 三方参考未传资源句柄，优化器核验退化为两方](../../catalog/blindspots.md) | 三方检查缺失了对更新后变量和累积状态的独立核验。尚无修复后 GPU 证据。 | 检查远端是否收到资源句柄，比较更新后 var、m、v 或 accum 的逐槽结果及回包来源。 |
| [flash-linear-attention-npu #250](https://github.com/flashserve/flash-linear-attention-npu/issues/250) | [测试导入顺序混用不同的 OPP 库](../../catalog/blindspots.md) | 测试初始化直接报错，未证实内核计算失真。 | 隔离进程，先加载 fla_npu，核实实际加载的 tiling 库。 |
| [flash-linear-attention-npu #305](https://github.com/flashserve/flash-linear-attention-npu/issues/305) 等 2 项 | [GQA 标杆只遍历 Q/K 的头数](../../catalog/blindspots.md) | 标杆循环上界和映射错误，有合入修正。 | 遍历所有 dO 头，并用分组比例映射至 Q/K 头。 |
| [flash-linear-attention-npu #456](https://github.com/flashserve/flash-linear-attention-npu/issues/456) 等 2 项 | [DV Local 测试错误生成非单调累计门控](../../catalog/blindspots.md) | 数据未按真实门控累计过程生成，修正参考和文档，缺少合法输入失效。 | 按段和块重置累计门控，覆盖同值和单调下降两种输入。 |
| [flash-linear-attention-npu #891](https://github.com/flashserve/flash-linear-attention-npu/issues/891) | [KDA 示例余弦判据与低幅值参考不一致](../../catalog/blindspots.md) | 更像测试判据敏感性问题，尚未确认设备缺陷。 | 固定随机数并分幅度报告余弦与绝对误差。 |
| [flash-linear-attention-npu #1285](https://github.com/flashserve/flash-linear-attention-npu/issues/1285) 等 2 项 | [KDA 反向 ATK 使用已移除的布局参数](../../catalog/blindspots.md) | 测试没执行到算子，导致精度看护失效。 | 确认执行计数及输出分槽校验结果，防止把全量调用异常计为零失败。 |
| [flash-linear-attention-npu PR #1579](https://github.com/flashserve/flash-linear-attention-npu/pull/1579) | [KDA 高精度测试输出路径修正](../../catalog/blindspots.md) | 改动限于 ATK，未证实算子本身故障。 | 检查六个输出的 CPU 参考计算和类型，逐条回放旧失败输入。 |

## 留观

| 主要来源 | 记录 | 判断依据 | 核查方法 |
|---|---|---|---|
| [ops-test-kit #435](https://gitcode.com/cann/ops-test-kit/issues/435) | [SmoothL1Loss 示例标杆先平方溢出](../../catalog/rejected.md) | 未证实实际算子测试集复用这段参考。 | 用高精度参考覆盖有限大差值和无限 sigma。 |
| [ops-test-kit #701](https://gitcode.com/cann/ops-test-kit/issues/701) | [稀疏反向梯度回读中断](../../catalog/rejected.md) | 尚无丢梯度仍通过证据，与 #646 等分别处理。 | 在相同输入下核对稠密和稀疏梯度的逻辑值与产出数量。 |
| [flash-linear-attention-npu #21](https://github.com/flashserve/flash-linear-attention-npu/issues/21) | [Qwen3.5 训练精度随 torch_npu 包变化](../../catalog/rejected.md) | 尚未给出具体算子和缺陷提交。 | 固定输入与 FLA 版本，仅替换 torch_npu 核对首个偏差。 |
| [flash-linear-attention-npu #105](https://github.com/flashserve/flash-linear-attention-npu/issues/105) | [旧版 GDN 训练梯度爆炸](../../catalog/rejected.md) | 无实际升级对照和首个非有限算子记录，不合并到 #21。 | 核对版本、前向和反向第一个非有限值。 |
| [flash-linear-attention-npu PR #106](https://github.com/flashserve/flash-linear-attention-npu/pull/106) | [GVA 的 dq 与 dk 头数沿用了 value 头](../../catalog/rejected.md) | 旧调用方是否自行规约、是否静默进入错误训练计算未确认。 | 比较旧适配层和新实现按 key 头归约后的梯度。 |
| [flash-linear-attention-npu PR #111](https://github.com/flashserve/flash-linear-attention-npu/pull/111) 等 2 项 | [GVA 的 PrepareWyReprBwdFull 按 key 头而非 value 头读取 dw](../../catalog/rejected.md) | 新旧入口接受的 dw 形状不同。旧版可能直接拒绝 VH，旧调用方能否在合法约定下静默收到错误梯度缺少实例，不能单凭改动认定错算。 | 令 KH=1、VH=2，给两个 value 头不同的 dw，核验主机校验、每头实际读取和独立参考梯度，另以 KH=VH 对照。 |
| [flash-linear-attention-npu PR #177](https://github.com/flashserve/flash-linear-attention-npu/pull/177) 等 2 项 | [DQKWG 的 GVA 分组累加精度与 A5 流水时序](../../catalog/rejected.md) | 多个 value 头向同一 key 头累加 dq、dk 时反复写回 BF16 可能造成舍入误差。没有给出同一合法输入下仅切换该步骤的失败与恢复对照，无法切分时序影响。 | 固定各头贡献及种子，分开切换 FP32 累加和同步补丁，对照逐头高精度求和及重复执行稳定性。 |
| [flash-linear-attention-npu #188](https://github.com/flashserve/flash-linear-attention-npu/issues/188) 等 7 项 | [A5 GDN 定长多批反向出现非有限梯度](../../catalog/rejected.md) | 原 #191 已关未合。#486 的直接 FwdH 重建测试通过，但缺少原始中间量，无法锁定独立原因。 | 回放原始保存量，分别替换 SolveTri、FwdH 和反向入口，记录最先失真的槽位。 |
| [flash-linear-attention-npu #232](https://github.com/flashserve/flash-linear-attention-npu/issues/232) 等 2 项 | [A2 GDN 长序列 TND 反向非有限](../../catalog/rejected.md) | 提案未合入，一起替换多步计算且包括求逆，尚不能排除与 #242 同源。 | 保留原 cu_seqlens，分别应用 #284 尾块补丁和 WY 公式改动。 |
| [flash-linear-attention-npu #307](https://github.com/flashserve/flash-linear-attention-npu/issues/307) | [多块 DHU 的 FP16 小值误差计数失败](../../catalog/rejected.md) | 需统一输入与二进制。 | 取得原种子、输入和双标杆缓存后分段复检。 |
| [flash-linear-attention-npu #308](https://github.com/flashserve/flash-linear-attention-npu/issues/308) | [DV Local 精度通过率偏低](../../catalog/rejected.md) | 缺少固定失效样本和标杆交叉复核。 | 对照相同输入下的设备输出与高低精参考。 |
| [flash-linear-attention-npu #529](https://github.com/flashserve/flash-linear-attention-npu/issues/529) | [DV Local 在 A2 和 A5 的精度复检失败](../../catalog/rejected.md) | 未核实头映射、累计门控契约及单点失效机制。 | 先排除 #305、#456 涉及的测试问题，保留原始样本复测。 |
| [flash-linear-attention-npu PR #735](https://github.com/flashserve/flash-linear-attention-npu/pull/735) | [KDA 反向重算非对齐尾块可能读到前块遗留行](../../catalog/rejected.md) | 补丁支持尾块数据污染的假设，但不足以独立证明现场错算。与 #873 已有的累加门控读写时序问题不能直接等同。 | 固定末尾有效行，仅改变前一个完整块的数据，比较尾长 1、15、16、17 时 w、qg、kg 的独立参考。 |
| [flash-linear-attention-npu #736](https://github.com/flashserve/flash-linear-attention-npu/issues/736) | [融合 GDN 反向少量泛化用例超差](../../catalog/rejected.md) | 没有能够锁定算子或参考修正的材料。 | 补原始种子、设备二进制和失败槽位。 |
| [flash-linear-attention-npu #760](https://github.com/flashserve/flash-linear-attention-npu/issues/760) 等 4 项 | [KDA 融合反向尾块精度及确定性投诉](../../catalog/rejected.md) | 多个独立修改同时生效，现有材料未把特定错误梯度归到某一处改动。 | 保留 A3、A5 原样本做分步替换，分别核对误差和重复性。 |
| [flash-linear-attention-npu #921](https://github.com/flashserve/flash-linear-attention-npu/issues/921) 等 3 项 | [GDN Finalize 过早降精使门控残差非零](../../catalog/rejected.md) | #923 仍开放，当前精度契约及模型影响待定。 | 按 FP32 点积、BF16 点积进行单变量对照，记录训练影响。 |
| [flash-linear-attention-npu #963](https://github.com/flashserve/flash-linear-attention-npu/issues/963) | [A5 KDA Finalize 的 dq 小值计数超限](../../catalog/rejected.md) | 维护者指出 #1390 使用另一组判据，不能当作这两个 CT 用例已修复。 | 复用原始双标杆和两种布局核验。 |
| [flash-linear-attention-npu PR #1324](https://github.com/flashserve/flash-linear-attention-npu/pull/1324) 等 2 项 | [A5 重算门控的指数截断与单位不一致](../../catalog/rejected.md) | #1523 已关未合，包含多个不同修正。需核对主线原始输入上的独立误差。 | 分别固定门控打开和关闭场景，按 FP64 指数核实各处误差。 |
| [flash-linear-attention-npu PR #1335](https://github.com/flashserve/flash-linear-attention-npu/pull/1335) | [融合短卷积的 SiLU 梯度中间舍入口径不同](../../catalog/rejected.md) | 原有模式使用 FP32 中间值。仅凭拆分实现与融合实现不逐位一致无法判定原梯度错误。与极负输入产生 NaN 的 #1550 分开。 | 在同一输入上比较两种中间类型以及高精度导数，独立检查极值是否有限。 |
| [flash-linear-attention-npu #1385](https://github.com/flashserve/flash-linear-attention-npu/issues/1385) | [A5 GDN GVA3 梯度统计偏差](../../catalog/rejected.md) | 缺少需求前基线的同输入结果。 | 在 2fb57c34 用同一批数据重放，分开核对单轮和置信区间。 |
| [flash-linear-attention-npu PR #1412](https://github.com/flashserve/flash-linear-attention-npu/pull/1412) | [GDN 五路梯度对中间 BF16 舍入敏感](../../catalog/rejected.md) | 误差下降有 A/B 数据，未见原先超过验收线或训练出现异常的证据。提案尚未合入。 | 固定正向保存值及精度合同，比较训练曲线与控制变量下的五路误差。 |
| [flash-linear-attention-npu #1494](https://github.com/flashserve/flash-linear-attention-npu/issues/1494) | [A5 GDN 前向对齐但反向幅值偏大](../../catalog/rejected.md) | 未核实前向缓存、缩放与反向参数是否逐一对应，未见独立复现。 | 固定缩放、归一化和保存值，按反向阶段同时对照解析导数与实现。 |
| [flash-linear-attention-npu #1601](https://github.com/flashserve/flash-linear-attention-npu/issues/1601) 等 6 项 | [A5 GDN Intra 尾块清零和搬入顺序待验证](../../catalog/rejected.md) | 未有单一操作前后的数值差异证据，不能从同步检查直接认定实测错算。 | 同一输入逐块对比修改前后输出，单独核对 dg 的精度判据。 |
| [flash-linear-attention-npu PR #1619](https://github.com/flashserve/flash-linear-attention-npu/pull/1619) | [A5 反向准备阶段的 dq_raw 累加精度](../../catalog/rejected.md) | 提案未附原始失败样本和复测数据，无法确认原路径超过精度约定。 | 用固定输入比较拆分前后的绝对误差和相对误差，并核对阈值。 |
| [flash-linear-attention-npu #1674](https://github.com/flashserve/flash-linear-attention-npu/issues/1674) 等 3 项 | [GDN 反向 Finalize 的 WY 临时区存在复用次序风险](../../catalog/rejected.md) | 原文为潜在冲突，未给出可归因的真实梯度错误。 | 相同输入分别检验屏障前后数值和重复性。 |
| [flash-linear-attention-npu #1680](https://github.com/flashserve/flash-linear-attention-npu/issues/1680) 等 2 项 | [A3 长序列 KDA 保存路径的 dA 单个种子超差](../../catalog/rejected.md) | #1681 已关闭未合。尚未证实 A3 的系统性偏差。 | 回到 A3 固定单头输入复核原种子与多种子统计。 |
| [flash-linear-attention-npu #1683](https://github.com/flashserve/flash-linear-attention-npu/issues/1683) 等 2 项 | [Bailing 微调时 KDA 的 WY 乘法顺序与舍入次数不同](../../catalog/rejected.md) | 作者称逐层误差有改善，没有给出独立的精度阈值、损失或同一输入的误差表，提案尚未合入。 | 固定权重与输入，分别只改运算顺序和只去掉中间舍入，测量前向、反向及损失。 |
| [flash-linear-attention-npu #1692](https://github.com/flashserve/flash-linear-attention-npu/issues/1692) | [DQKWG 多组组合的四路梯度系统性超差](../../catalog/rejected.md) | 未给出计算链与标杆差异的独立定位。 | 优先排除 #1558 造数问题，核验门控和累计尺度。 |
| [flash-linear-attention-npu #1694](https://github.com/flashserve/flash-linear-attention-npu/issues/1694) | [PrepareWyReprBwd 的 BF16 dbeta 临界超差](../../catalog/rejected.md) | 未确认是否使用 #1557 指出的存在额外窄化的参考。 | 在同一组输入上比较修正参考前后的逐槽误差。 |
| [flash-linear-attention-npu #1695](https://github.com/flashserve/flash-linear-attention-npu/issues/1695) | [PrepareWyReprBwdFull 的两路梯度批量超差](../../catalog/rejected.md) | 尚未隔离输入分布与参考实现差异。 | 使用实际训练保存量复查，分离归约相消与参考偏差。 |
| [flash-linear-attention-npu #1711](https://github.com/flashserve/flash-linear-attention-npu/issues/1711) | [A5 GDN 反向 Finalize 两个用例精度失败](../../catalog/rejected.md) | 缺少逐项指标，不能确认和 #921 同源。 | 补各输出误差、种子和高低精参考。 |
| [flash-linear-attention-npu #1713](https://github.com/flashserve/flash-linear-attention-npu/issues/1713) 等 4 项 | [A5 重算从片上缓冲区过早读取 A_log](../../catalog/rejected.md) | 代码已补标量读取前的 MTE2_S 等待，现有报告未给出可核实的错误梯度或运行输出。 | 用非零 A_log 重放慢路径，同时检查梯度和时序报告。 |
| [flash-linear-attention-npu PR #1735](https://github.com/flashserve/flash-linear-attention-npu/pull/1735) 等 2 项 | [因果卷积反向 FP32 线性累加在相消时放大 db 误差](../../catalog/rejected.md) | 与 TRN-1123 的导数 NaN 不同。当前仍可能属于合法归约顺序误差，缺少独立复核。 | 复查误差阈值、原始输入及更大样本的双标杆统计。 |
| [flash-linear-attention-npu #1739](https://github.com/flashserve/flash-linear-attention-npu/issues/1739) | [A5 因果卷积反向两条 CT 复检失败](../../catalog/rejected.md) | 没有明确的 PR 引用，不按同名算子直接归入 #1736。 | 核对失败输出、激活模式、用例编号与输入指纹。 |

## 不收录

| 主要来源 | 记录 | 判断依据 | 核查方法 |
|---|---|---|---|
| [ops-cv #1252](https://gitcode.com/cann/ops-cv/issues/1252) 等 2 项 | [三维网格采样反向空输入可能保留旧输出](../../catalog/rejected.md) | 与二维反向的 Host 早退机制相近。未找到三维调用进入大模型训练的实例，二维 SAM3 报告不足以证明三维路径。 | 如补到实际大模型调用栈和合法空网格回归，再复核关联。 |
| [flash-linear-attention-npu #272](https://github.com/flashserve/flash-linear-attention-npu/issues/272) | [强化学习训练在 FwdH 工作区查询阶段失败](../../catalog/rejected.md) | 调用在前向工作区查询阶段中止。维护者建议核对实际加载的 tiling 和 OPP 版本，尚不能确定同一环境下的唯一原因。 | 核对实际加载的接口、属性数量和分支，先确认能运行到反向。 |
| [flash-linear-attention-npu #289](https://github.com/flashserve/flash-linear-attention-npu/issues/289) 等 2 项 | [CausalConv1dBwd 的 ctypes 参数表缺少可选输出](../../catalog/rejected.md) | 错误在内核启动前显式触发，不能据此认定反向计算发生静默数值偏差。 | 按声明顺序校验 ctypes 参数表并覆盖有无 dh0 两种调用。 |
| [flash-linear-attention-npu #312](https://github.com/flashserve/flash-linear-attention-npu/issues/312) | [原始 DHU 状态形状报告包含超出支持范围的维度](../../catalog/rejected.md) | 该形状超出提案说明的支持范围。非空末态梯度的独立证据归入 #924。 | 在 K=V=128 下固定其他输入，分别传空、零和非零 dht，核对 dh、dh0、dv2 以及 CPU 标杆是否参与该输入。 |
| [flash-linear-attention-npu #408](https://github.com/flashserve/flash-linear-attention-npu/issues/408) 等 3 项 | [A5 DQKWG 性能优化未提供独立精度退化样例](../../catalog/rejected.md) | 仅凭标题和改动规模无法确认独立梯度错误或认定解决了 #177、#402 的问题。 | 若补充固定输入的实测失败和对应修复，可回查 DQKWG 分组累加。 |
| [flash-linear-attention-npu #445](https://github.com/flashserve/flash-linear-attention-npu/issues/445) 等 2 项 | [DFX 列表参数和顺序不一致](../../catalog/rejected.md) | 没有同键异值调用错算的证据，不能据同类宏遗漏并入 TRN-1124。 | 保留记录，出现真实计算结果异常时复核。 |
| [flash-linear-attention-npu #508](https://github.com/flashserve/flash-linear-attention-npu/issues/508) 等 2 项 | [KDA 反向长序列容量限制与短尾策略验证](../../catalog/rejected.md) | 两条都不构成运行成功后的梯度超差证据。#569 的状态更新精度问题已另列。 | 区分 1024 和 1025 个完整块，先验证工作区分配能否成功，再统计真实执行的数值结果。 |
| [flash-linear-attention-npu PR #1529](https://github.com/flashserve/flash-linear-attention-npu/pull/1529) | [A6 的 GDN 反向扩充 BSND 和 TND 布局](../../catalog/rejected.md) | 原入口提前拒绝了请求，未证实可运行的既有路径返回错误数值。 | 对新布局用逐头参考核对跨步读写。 |
