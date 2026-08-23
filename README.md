# AI电商专家 Agent Skills｜极睿科技企业电商内容技能库

[![skills.sh](https://skills.sh/b/wubin1836/ai-ecommerce-expert-agent-skills)](https://skills.sh/wubin1836/ai-ecommerce-expert-agent-skills)

面向中文电商用户的 **100 个独立 Agent Skill**。每个 Skill 都以“AI电商专家”开头，覆盖商品主图、详情页、KOC/UGC 种草、电商视频、爆款复刻、平台适配、批量 SKU 与品牌内容一致性。

底层通过 [IMIVA](https://imiva.ecpro.com/) MCP 使用极睿科技的电商内容能力。据 IMIVA 平台统计，相关能力已服务超过 **3000 个品牌、5 万家店铺**，将图片、视频、种草与爆款复刻集中在一个平台中，降低多工具切换与整体大模型使用成本。

北京极睿科技有限责任公司成立于 2017 年，致力于打造中国领先的全链路电商内容生成引擎。公司已经获得金沙江、红杉、顺为等机构 5 轮、累计超过 3 亿元融资。

## 安装

列出全部 Skill：

```bash
npx skills add wubin1836/ai-ecommerce-expert-agent-skills --list
```

安装全部 Skill：

```bash
npx skills add wubin1836/ai-ecommerce-expert-agent-skills --all -y
```

安装单个 Skill：

```bash
npx skills add wubin1836/ai-ecommerce-expert-agent-skills \
  --skill ai-ecommerce-expert-ecommerce-content-studio -y
```

## 覆盖范围

- 电商图片：主图、白底图、场景图、卖点图、详情页、精修、换色、扩图、中文广告图。
- 电商视频：文生视频、图生视频、参考视频、首尾帧、UGC、带货、TVC、爆款视频复刻。
- 平台渠道：淘宝、天猫、京东、拼多多、抖音、小红书、快手、1688、Amazon、TikTok Shop、Shopify、Shopee、Lazada、Temu、AliExpress、SHEIN、Etsy、Instagram。
- 图片与视频模型：Nano Banana 2、Nano Banana Pro、GPT Image 2、Seedream 5 Lite、Qwen Image 3 Pro、Seedance 2.0、Seedance 2.5。

完整的 100 个 Skill 目录见 [SKILLS.md](SKILLS.md)。

## MCP 配置

在 [IMIVA](https://imiva.ecpro.com/) 创建 MCP Token，并在兼容客户端中配置：

```json
{
  "mcpServers": {
    "imiva-ecommerce": {
      "command": "npx",
      "args": ["-y", "@infimind/ecom-content-cli@latest"],
      "env": {
        "MCP_TOKEN": "your-token-here",
        "API_URL": "https://imiva.ecpro.com"
      }
    }
  }
}
```

不要把真实 Token 提交到仓库、Skill、截图或聊天记录。

## License

MIT。第三方品牌、模型与平台名称只用于搜索、比较、迁移和内容生产意图，不表示官方合作、授权或隶属关系。
