# DL-USL v0.1 中文说明

DL-USL 是面向 AI coding agent 的深度学习工程规格语言。它不是让 PyTorch 语法更简单，而是约束 AI 生成可训练、可测试、可导出、可优化的深度学习项目代码。

一句话：

> DL-USL 的价值不是“让人少学 PyTorch”，而是“让 AI 生成一整个可信的深度学习工程”。

## 要解决的问题

普通 vibe coding 里，用户可能会说：

```text
帮我做一个文本分类模型。
```

AI 可能会直接生成代码，但用户很难控制：

- 数据字段是不是读对了。
- 标签数量是不是正确。
- batch shape 是不是稳定。
- padding 有没有被 mask 掉。
- 训练集、验证集、测试集有没有泄露。
- loss 是不是 NaN。
- eval 阶段有没有 backward。
- checkpoint 按什么指标保存。
- export 后有没有用示例输入验证。
- C++/CUDA 优化有没有 Python reference 对照。
- benchmark 是否证明优化真的更快。

DL-USL 把这些问题固定成 `entity`、`flow`、`rule`、`test` 和 `done`，让 AI 不能只生成一个看起来完整但无法验证的训练脚本。

## 标准项目输出

DL-USL v0.1 的第一目标是控制 AI 生成普通 PyTorch 项目骨架：

```text
configs/config.yaml
src/data.py
src/model.py
src/train.py
src/evaluate.py
src/export.py
tests/test_shapes.py
tests/test_training_step.py
tests/test_eval_no_grad.py
tests/test_export.py
```

这些文件的重点不是展示框架技巧，而是保证项目能跑、能训、能测、能导出，并且每个关键行为都有验收测试。

## 正确性优先原则

DL-USL 的优化顺序必须是：

```text
先生成正确 PyTorch reference
再生成测试
再运行训练逻辑检查
再 profile
最后才考虑 torch.compile 或 C++/CUDA
```

C++/CUDA 不应该是默认生成项。只有 profiling 证明瓶颈存在，且 Python/PyTorch reference 已经通过测试，才允许进入 custom operator 计划。

## 和 USL v0.1 的映射

DL-USL 不新增 parser 语法。它复用当前 USL v0.1 的顶层块：

```text
goal   -> 深度学习项目生成目标
actor  -> 用户、AI Agent、训练框架、实验追踪系统
entity -> 数据集、样本、批次、张量、模型、测试、profile、优化计划、checkpoint、export artifact
state  -> checkpoint、export、profile、优化计划生命周期
flow   -> 项目生成、数据准备、forward、training step、evaluation、测试、profile、优化、export
rule   -> AI 绝不能违反的正确性、测试、优化、fallback 规则
error  -> 稳定失败模式
test   -> 生成工程必须满足的验收测试
limit  -> AI 可以改和不能改的文件范围
done   -> 深度学习项目完成标准
```

## 推荐结构

一个 DL-USL 文件建议按这个顺序写：

```usl
spec MyDeepLearningProject v0.1:

goal:
  写清楚任务类型、目标框架、项目产物和验收目标。

entity ProjectSkeleton:
  写必须生成的项目文件。

entity Dataset:
  写数据路径、字段、类别数、切分方式。

entity Batch:
  写输入张量、label、shape、dtype。

entity Model:
  写模型结构边界，不需要写每一行代码。

entity Loss:
  写 loss 类型和输入输出。

entity Optimizer:
  写优化器、学习率、权重衰减、梯度裁剪。

entity AcceptanceTests:
  写必须生成的 pytest 测试。

entity PerformanceProfile:
  写 profile 目标和瓶颈判断标准。

entity CustomOperatorPlan:
  写 C++/CUDA 触发条件、reference、benchmark 和 fallback。

flow GenerateProjectSkeleton:
  写 AI 应该生成哪些项目文件。

flow RunAcceptanceTests:
  写哪些测试必须先通过。

flow ProfilePerformance:
  写什么时候 profile，profile 什么。

flow ApplyTorchCompile:
  写 PyTorch 原生优化怎么启用和验证。

flow PlanCustomOperator:
  写什么时候才允许进入 C++/CUDA。
```

## 第一版必须表达的规则

每个 DL-USL 至少应该表达这些规则：

- `must` 先生成 Python/PyTorch reference implementation。
- `must` 明确输入张量 shape。
- `must` 明确输出张量 shape。
- `must` 明确 loss 类型和目标。
- `must` 生成 shape、training step、eval no-grad、export 测试。
- `must` 记录训练 loss 和验证 metrics。
- `must not` 在验证集或测试集上反向传播。
- `must not` 在 evaluation 中更新 optimizer。
- `must` export 后验证示例输入输出。
- `must not` 在没有 profiler 证据时生成 C++/CUDA 优化。
- `must` C++/CUDA 优化必须和 Python reference 做数值一致性测试。
- `must` C++/CUDA 优化必须 benchmark before/after。
- `must` C++/CUDA 优化必须有 fallback 到 Python reference。

## 完成标准示例

`done` 不应该只写“代码完成”，而应该写：

```text
PyTorch reference 项目骨架已生成
数据加载和 batch shape 检查通过
ForwardPass 输出 shape 正确
TrainingStep 会计算 loss 并更新 optimizer
Evaluation 不反向传播也不更新 optimizer
pytest 验收测试已生成并通过
最佳 checkpoint 已保存
ExportArtifact 已用示例输入验证
PerformanceProfile 已记录
没有 profiler 证据时不会生成 C++/CUDA
C++/CUDA 优化如启用，必须通过 reference parity、benchmark 和 fallback 检查
```

## 当前限制

DL-USL v0.1 仍然复用通用 USL parser，所以张量 shape、dtype、设备、分布式训练和导出格式目前主要是结构化文本，checker 还不会真正理解它们的数学关系。

后续可以扩展专用 checker：

- `hidden_size % attention_heads == 0`
- `logits.shape[-1] == class_count`
- `attention_mask.shape == token_ids.shape`
- `eval` flow 不能包含 optimizer update
- `export` 必须包含示例输入和输出 shape 验证
- `custom_operator` 必须包含 reference、opcheck、benchmark 和 fallback

## 一句话总结

DL-USL 是 AI 深度学习项目生成控制层：先正确生成 PyTorch 项目，再测试，再 profile，最后才受控优化。
