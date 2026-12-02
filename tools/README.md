# tools/ — run 脚本谱系与判分插件约定

## run 脚本谱系纪律

- 全部脚本由 `python3 -m labkit.runscript --spec <spec.json> --out tools/run_<波>.sh` 生成
  （spec 入库：一个 run 一个 spec json，改参数改 spec 重生成，勿手改脚本）
- 头注必须写明"与母版只差什么"（单变量纪律）
- spec 命名：`spec-<波>-<臂>.json`（如 spec-w1-sft-f1.json）

## 判分插件（EvalPlugin）

- 入口固定：`tools/eval_plugin.py` 暴露 `PLUGIN = EvalPlugin(...)`
  （结构参照 ft-labkit labkit/toy_plugin.py）
- 判分口径改动 → 必须重过 gold 门 + 阴性对照，且在 PLAN 记口径变更
- 评测器先行：跑模型列之前 `python3 -m labkit.evalkit --plugin tools.eval_plugin:PLUGIN gold <集>`
  必须退出码 0

## 对拍器（前置检查）

- 首次训练前：crosscheck 模板对拍双半场（ref jinja vs swift 实效 encode）
- DPO 训练前：crosscheck dpo 对偏好对 encode 对拍
- swift 升级后：重跑对拍再信任任何命令形态
