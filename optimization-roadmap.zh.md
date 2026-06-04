# DL-USL 优化路线

DL-USL 的优化策略不是“让 AI 一上来写 C++/CUDA”，而是分层控制。

核心原则：

```text
先生成正确 PyTorch
再测试
再 profile
最后才优化
```

## 第一层：普通 PyTorch 项目生成

第一层只要求 AI 生成可运行、可训练、可测试、可导出的 PyTorch 项目。

标准输出：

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

这一层的成功标准：

- 数据字段和 label_count 正确。
- batch shape 稳定。
- forward 输出 shape 正确。
- training step 会计算 loss、backward 和 optimizer update。
- evaluation 不 backward，不更新 optimizer。
- checkpoint 按验证指标保存。
- export 后用示例输入验证输出。

## 第二层：PyTorch 原生优化

在 reference 项目和测试都通过以后，才考虑 PyTorch 原生优化。

可控选项：

```text
torch.compile
AMP mixed precision
DataLoader num_workers / pin_memory / prefetch_factor
gradient accumulation
channels_last for image workloads
```

`torch.compile` 应该作为 C++/CUDA 之前的优先选项，因为它通常只需要较少代码改动。PyTorch 官方文档说明它通过 JIT 编译 PyTorch 代码为优化 kernel 来加速，但 tracing 困难可能造成 graph break，从而减少优化收益：

https://docs.pytorch.org/tutorials/intermediate/torch_compile_tutorial.html

DL-USL 对这一层的要求：

```text
must benchmark before and after
must check graph break risk
must keep eager PyTorch fallback
must not change model numerics beyond tolerance
```

## 第三层：C++/CUDA custom operator

C++/CUDA 只能作为后期优化项。

触发条件：

```text
profiling 证明存在瓶颈
PyTorch reference 已通过测试
torch.compile 或原生优化不足以解决瓶颈
目标算子边界清晰
维护成本可以接受
```

PyTorch 官方支持 C++/CUDA custom operators，并提供 `torch.library.opcheck` 和 `torch.utils.cpp_extension` 相关教程：

https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html

DL-USL 对 C++/CUDA 的硬规则：

```text
must 先生成 Python/PyTorch reference implementation
must 生成 C++/CUDA 版本后和 reference 做数值一致性测试
must benchmark before/after
must fallback 到 Python reference
must not 在没有 profiler 证据时生成 C++/CUDA 优化
```

## 推荐规格片段

```text
entity CustomOperatorPlan:
  target: custom_operator
  language: c++ | cuda
  trigger: only_after_profiling
  compare_against: PythonReference
  tolerance: 1e-5
  speedup_required: 1.5x
  fallback: use_python_reference_if_build_fails
```

这段规格的目的不是马上写 C++，而是防止 AI 为了“看起来高级”跳过 reference、测试、profile 和 fallback。

## 路线图

```text
v0.1: 生成 PyTorch 项目骨架
v0.2: 生成 pytest 验收测试
v0.3: 加 semantic checker，检查 shape / loss / eval / export
v0.4: 加 torch.compile / AMP / DataLoader 优化选项
v0.5: 加 C++/CUDA custom operator 生成，但必须有 reference + benchmark + fallback
```

## 一句话总结

DL-USL 的 C++/CUDA 亮点不是“能写底层代码”，而是“只有在正确性、测试和 profile 都满足后，才允许 AI 受控生成底层优化”。
