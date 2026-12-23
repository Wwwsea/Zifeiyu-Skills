---
name: wecom-git-notify
description: Send a concise WeCom project update after a successful Git commit or issue-tracker change. Use the configured project webhook and avoid duplicate notifications.
---

# WeCom project notifications

Use the configured project webhook to report completed commits or issue-tracker changes. The global Git hook only runs after a local commit; API-created issues, web edits, and other tracker changes need an explicit notification after they succeed.

## Message format

Use plain Chinese field labels. Do not add decorative brackets, Markdown hashes, emoji, duplicate ticket numbers, or bullet symbols.

```text
项目名称：研发部 - ContentLargeModel 内容大模型
负责人：Wwwsea
修改内容：代码修改内容，确定内容大模型审核与编排平台规格
项目地址：git@192.168.1.16:wy/contentlargemodel.git
上传时间：2026-12-15 16:52:17
```

For issue creation, add a short execution-order sentence and list each title once with its direct URL. Strip numeric prefixes already present in issue titles; the issue URL identifies the ticket. Describe dependencies in prose, such as “审核平台与模型编排层并行，资料抽取接入两者，之后依次接入本机模型、知识问答和私有云部署。”

## Sending

- After a successful Git commit, the global `post-commit` hook sends one notification. Do not manually repeat it unless the user asks for a correction.
- After creating or updating issues through an API or web interface, verify the tracker changes first, then explicitly run the shared sender at `C:\Users\wwwse\.githooks\send-wecom.ps1` with category `Issue 更新`, a concise summary, execution order when needed, and each title/link pair. Use `-Preview` to inspect formatting without sending.
- The sender reads the webhook from `%USERPROFILE%\.wecom-git-notify.json`; never print, copy into a skill, or commit the webhook secret.
- If tracker creation partially fails, report the actual created items and do not describe the full batch as complete. If WeCom sending fails, retry only the notification; do not recreate the issues.
- Report send status based on the webhook response. Do not claim the notification succeeded unless `errcode` is zero.
