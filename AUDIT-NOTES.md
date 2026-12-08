# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/pion/turn |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_pion_turn |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 2,290（2026-12-09 查询） |
| 仓库体积 | 约 2.6 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样备份。使用前建议先做一次静态审查，重点看依赖、外发域名、启动钩子与遥测上报。

## 用途与要点

- TURN 中继服务器实现，用于 NAT 打洞失败时转发媒体流。
- 生产环境需配合鉴权与带宽规划

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/pion/turn.git
git fetch upstream && git merge upstream/main
```
