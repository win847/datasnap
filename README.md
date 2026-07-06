# datasnap

周期性临时数据快照，供内网 Hermes Agent 读取。

**性质：临时数据，过期即删，定期清理历史。**

## 目录

```
patchwork/     # Patchwork API 快照 (netdevbpf patches/CI/comments)
lore/          # lore.kernel.org 邮件快照
misc/          # 其他临时采集
```

## 格式

每个目录下按 `YYYY-MM-DD.json` 组织，内网读本地 JSON 替代 API 调用。

## 清理

保留最近 N 天，过期文件在同步时自动删除。
