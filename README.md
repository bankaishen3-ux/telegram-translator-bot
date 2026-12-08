# Telegram 自动翻译机器人（DeepLX）

基于 [DeepLX-Bot](https://github.com/OwO-Network/DeepLX-Bot) + [DLX](https://github.com/OwO-Network/DLX) 的自托管 Telegram 自动翻译机器人。

别人发英文，机器人自动翻译成中文

## 功能

- 自动检测非中文消息并翻译成中文
- 支持群组和私聊
- 使用 DeepL 非官方接口（翻译质量较高）
- 完全自托管，无调用次数限制（受 DeepL 风控影响）

## 部署步骤

### 1.创建机器人

找 [@BotFather](https://t.me/BotFather) 创建机器人，拿到 `BOT_TOKEN`

关闭隐私模式：
   - 给 BotFather 发送 `/setprivacy`
   - 选择你的机器人 → **Disable**

### 2.配置

```bash
cp .env.example .env
nano .env

把 .env 文件里的 BOT_TOKEN 改成你自己的

### 3.启动

docker compose up -d

查看日志：
docker compose logs -f

### 4.使用
把机器人拉进群，发送英文消息测试即可

常用命令
启动
docker compose up -d

停止
docker compose down

查看日志
docker compose logs -f deeplx-bot

更新镜像并重启
docker compose pull
docker compose up -d

注意事项
服务器最好在海外，国内服务器访问DeepL可能不稳定
DeepL免费接口有隐性限制，用量过大可能被临时封禁IP
不建议把1188端口暴露到公网
