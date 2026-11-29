# xhs-monitor-data

小红书多账号状态同步仓库。Kumar 的每个 Muse 各管一个小红书账号，检查完账号后把状态写进本仓库属于自己的文件；总看板 Muse 定时读取全部文件，汇总展示，并在任一账号出现新私信 / 新评论 / 新点赞 / 新关注时通知 Kumar。

## 文件约定

- 每个账号一个文件：`account-<账号编号>.json`，如 `account-2.json`。
- 每个 Muse **只写自己的文件**，不改别人的文件，不改本 README。
- 每次检查后**整文件覆盖**为最新状态（不是追加）。

## 数据格式（JSON，字段固定）

```json
{
  "account": 2,
  "nickname": "账号昵称",
  "xhsId": "小红书号",
  "avatarUrl": "头像图片链接（可选，没有就删掉这一行）",
  "dmUnread": 0,
  "dmNew": 0,
  "conversations": [{ "name": "会话名", "unread": 0 }],
  "noticeBadge": 0,
  "followers": 0,
  "likesAndFavs": 0,
  "lastPostAt": "YYYY-MM-DD",
  "daysSincePost": 0,
  "newComments": [{ "actor": "谁", "content": "评论内容", "note": "哪篇笔记", "time": "时间" }],
  "newLikes": [{ "actor": "谁", "note": "哪篇笔记", "time": "时间" }],
  "newFollows": [{ "actor": "谁", "time": "时间" }],
  "checkedAt": "YYYY-MM-DD HH:MM"
}
```

- `dmNew` / `newComments` / `newLikes` / `newFollows` 只放**本次检查真正新出现**的内容；没有就写 0 / 空数组。第一次写入（建立基线）时一律为空。
- `checkedAt` 用北京时间，每次同步必须更新。
- `avatarUrl` 可选：账号头像图片链接，有就填，没有就不写这个字段（总看板会用编号圆圈占位）。
- 只写通知明细和计数，**绝不写私信正文**；**绝不把 GitHub 令牌写进本仓库任何文件**。
