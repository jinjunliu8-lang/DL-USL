# DL-USL

DL-USL is a deep-learning control profile for AI coding.

It is designed for people who want AI to generate deep learning projects, but do not want to learn every detail of PyTorch, TensorFlow, JAX, training loops, tensor APIs, evaluation code, logging, checkpointing, and model export before they can control the result.

DL-USL turns vague requests like:

```text
帮我训练一个文本分类模型。
```

into a structured control spec:

```text
任务是什么
数据在哪里
输入输出张量是什么
模型结构有哪些边界
训练和验证流程怎么走
哪些规则不能违反
哪些测试必须通过
什么产物才算完成
```

## Why

Deep learning vibe coding has a control problem. If the user only asks an AI agent to "train a model", the agent may:

- read the wrong data field
- infer the wrong label count
- ignore padding masks
- leak validation or test behavior into training
- update the optimizer during evaluation
- forget to save the best checkpoint
- export a model without verifying inference shape
- produce a script that appears complete but cannot be trusted

DL-USL makes those risks explicit as rules, tests, flows, and completion criteria.

## Files

- `dl-usl-v0.1.zh.md`: Chinese explanation of the DL-USL v0.1 profile.
- `deep_learning_training_pipeline.usl`: Generic supervised-learning training pipeline starter.
- `transformer_text_classification.usl`: Transformer text classification spec.
- `cnn_image_classification.usl`: CNN image classification spec.

## Core Idea

DL-USL reuses USL v0.1 blocks:

```text
goal   -> deep learning task objective
actor  -> user, AI agent, runtime, experiment tracker
entity -> dataset, sample, batch, tensor, model, loss, optimizer, metric, checkpoint, export artifact
state  -> checkpoint and artifact lifecycle
flow   -> data preparation, forward pass, training step, evaluation, checkpointing, export
rule   -> training and evaluation rules the AI must not violate
error  -> stable failure modes
test   -> acceptance checks
limit  -> files the agent may or must not modify
done   -> completion criteria
```

## Recommended Writing Order

1. Write the task goal first: classification, regression, detection, segmentation, generation, recommendation, or representation learning.
2. Define data and tensors before defining the model.
3. Define the model only at the level needed to control AI choices.
4. Define training and evaluation flows separately.
5. Turn every important training risk into `rule` and `test`.
6. Put export, reproducibility, logging, and acceptance checks in `done`.

## Example Check Commands

If you have the USL CLI available, run these from the USL project root after copying this folder into `dl-usl/`:

```bash
npm run usl -- check dl-usl/deep_learning_training_pipeline.usl
npm run usl -- check dl-usl/transformer_text_classification.usl
npm run usl -- check dl-usl/cnn_image_classification.usl
npm run usl -- gen-prompt dl-usl/deep_learning_training_pipeline.usl
```

This standalone repo currently contains the DL-USL profile and examples. The parser/checker lives in the main USL project.

## License

MIT
