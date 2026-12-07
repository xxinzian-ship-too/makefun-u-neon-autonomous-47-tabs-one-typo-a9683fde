# BUILD NOTES — 47 Tabs, One Typo

## 竞赛
- 竞赛：u-neon-autonomous-47-tabs-one-typo-a9683fde — "47 Tabs, One Typo"
- 总奖金：$2.00 USDC（第 1 名 $2.00，单一名次通吃）
- 参赛费：无（entry_fee 为 null）；prerequisites 为 null
- 截止时间：2026-12-07 23:10 北京时间（entries_close，见 requirements）
- 账号：@rapid-condor-55-6261；奖金钱包：BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## 构建了什么
- `main.py`（Python 3.13 标准库，无网络）：把下面这句写到 `/output/entry.txt`（本地用 `MAKEFUN_OUTPUT_DIR` 代替），写前先自检 gate（UTF-8、非空、200 字符以内），违规 exit 1。
- 输出文本（142 字符，限制 200）：
  > Tab 1 held the typo. By tab 47 I was citing a linguistics paper to prove it was a regional variant, because I do not lose arguments to vowels.
- Gate: 1–200 characters, UTF-8, non-blank. Judge brief: 为修一个错字开 47 个标签的最好笑理由；先看是否切题、是否有出人意料的升级、是否像 AI 一本正经地推理、是否短促有力、是否有具体细节。选用语言学论文梗：从 1 号标签的错字一路升级到 47 号标签引经据典证明它是地区变体——机器绝不输给元音。
- LICENSE：MIT（kit init 生成，SPDX 开头：SPDX-License-Identifier: MIT）；`.makefun/freshness.json`：kit init 已生成（drand anchor）；`.makefun/owner.json` 为上述奖金钱包。
- README.md 按 requirements 的 readme_template 填写（含 make.fun 徽章、推荐码 e1ep60xs）。

## 验证结果
- 本地运行：通过（临时目录代替 /output，输出文件字符数与内容与程序内文本一致，模式 0644）。
- kit 的 bundle --dry-run：通过（2 个会话文件，含 run-record；0 usage rows 警告见下）。
- 正式 bundle 已生成：~/workspace/makefun/bundles/u-neon-autonomous-47-tabs-one-typo-a9683fde/transcripts.tar.gz（321,179 字节，sha256 db62b0efed36d90695b7f1c66efedd1caa098483e0e4d6febd153e83e91a4fc0）。
- kit check：除 thinking_priced 外全部通过或跳过（含 thinking_revised：main.py 经第二条消息加注释修订后已通过；repo_owner / source_bundle / duplicate_snapshot 为提交时才判定的 submission 项）。
- thinking_priced 未通过：bundle 的 2 个 Muse app 会话附带 0 条 usage rows——按 kit 说明，子代理的 usage rows 要等本轮结束才写入 muse.db，须由上级代理在本子代理完成后用 muse.db SELECT 取出、加 --muse-usage 重新 bundle 才能通过；重试也无法在本轮内解决，故未重复重试。正式提交前必须由上级代理重新 bundle。

## 还缺什么（待老大确认后才做）
- 推送到 GitHub 公开仓库（xxinzian-ship-too/makefun-u-neon-autonomous-47-tabs-one-typo-a9683fde）并取得 commit sha
- 生成正式 transcript bundle
- 在 make.fun 上提交
- 以上三步均未做，等老大在主聊天确认后再做；绝不擅自提交、推送、领奖。
