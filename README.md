# Remote systemd Service Setup

Move a user-run service to systemd: resolve each address from where the service runs, hand over one service at a time in port-safe order, and preserve configuration across the switch.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

Build and cat-verify the unit file first, then stop the old process and immediately start the systemd service that owns the same fixed port.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/remote-systemd-service-setup.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Remote systemd Service Setup（中文说明）

把手动运行的服务迁移到 systemd：按服务实际运行位置确定地址，一次交接一个服务并注意端口顺序，切换时保全全部配置。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

先建好 unit 文件并 cat 核对，再停旧进程、立即启动占用同一固定端口的 systemd 服务。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/remote-systemd-service-setup.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=remote-systemd-service-setup).
