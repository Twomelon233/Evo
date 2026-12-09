# Evo H.265 补丁包

## 内容

| 文件 | 说明 |
|---|---|
| `0001-H.265.patch` | H.265 支持的完整提交（8 个文件，+130/−36） |
| `pr1-h265.md` | PR 描述，可直接贴到 GitHub |

## 补丁信息

- 作者：`Twomelon233 <anmaybeiloveyou@gmail.com>`
- 提交：`0279d54` 录像：加 H.265（三家的硬件编码器）
- 基于：`Evo-Apex/Evo` 的 `beta` @ `ccd3964`（版本 0.8.5）

## 怎么应用

```bash
# 保留提交信息（推荐，等于把这次提交搬过来）
git am 0001-H.265.patch

# 只应用改动，不建提交
git apply 0001-H.265.patch

# 先看看能不能干净应用（不落盘）
git apply --check 0001-H.265.patch
```

**前提**：目标仓库要在 `ccd3964`（0.8.5）或之后的 `beta` 上，否则可能冲突。

## 改了什么

| 文件 | 改动 |
|---|---|
| `config/recording.json` | `encoders` / `obs_encoders` / `codec_factor` 加 `hevc`；AMF 参数走 `ffmpeg_opts` |
| `code/obs_engine.py` | 新增 `is_hevc()`；AMF 参数按编码格式拼 `ffmpeg_opts` |
| `code/panel_recordings.py` | `CODEC_NAMES` / `CODEC_NEEDS` 加 H.265；`CHECK_VERSION` 5→6 |
| `code/recorder.py` | `Options.codec` 注释 |
| `panel/templates/_settings_recording.html` | `canPlayType` 检测扩到 AV1 + H.265 |
| `tests/test_obs_engine.py` | 3 条新断言 |
| `tests/test_recordings_page.py` | 6 处断言更新 |
| `docs/录像.md` | 第 6、72、112 条 |

## 应用后怎么验证

```bash
python tests/test_obs_engine.py        # 应 70 项全过
python tests/test_obs.py               # 应 56 项全过
python tests/test_recordings_page.py   # 应 182 项全过
```

三个都 `exit=0` 才算应用成功。

## 注意

- 补丁**不含** `tools/dev_*.py`（开发工具是另一次提交，没放进这个 PR）
- NVIDIA / Intel 的真机编码没有验证过，只有 AMD RX 6800 实测
