# hermes-panel (飞牛 fpk)

Hermes Agent 的独立管理面板：运行状态、服务控制、版本管理、日志、配置、快照、授权与访问、面板自更新。

- 端口：2281（对外）/ 12281（内部）；网关 `/app/hermes-panel`
- 依赖：`python312`；需搭配本体 [hermes-fnos](https://github.com/xiguan99/hermes-fnos)（本体端口 2280）
- 版本线：面板独立 1.x（当前 1.0.5）

## 构建 / 打包

本仓是 fpk 的 `fnpack` 源目录（manifest + cmd + app + config）。打包使用 fnOS 官方 `fnpack`：

```bash
fnpack build            # 产出 <appname>_<version>_<platform>.fpk
```

## 升级

用共享升级器（本机 `/vol1/1000/work/deepseek/fnos-apps/tools/fnos-upgrade.sh`）：

```bash
fnos-upgrade.sh hermes-panel hermes-panel_v1.0.5_x86.fpk --health http://127.0.0.1:2281/
```

飞牛 CLI 没有真正的 update：`install-fpk` 对已装应用是 no-op；升级 = stop → uninstall（保留 @appdata）→ install-fpk → 修正属主 → start。详见 `docs/projects/ports.md` 与 `skills/fnos-app-lifecycle`。
