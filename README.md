# 本适配说明


- 从推测的https://github.com/QwenLM/qwen-code 到原始的 https://github.com/google-gemini/gemini-cli 的 `f5d52135` 版本（ 在v0.1.12 release后的某一个main分支,https://github.com/google-gemini/gemini-cli/commit/f5d5213504b76bbc01e7479335f5a91848e5f7ed  ）上精简qwen的魔改，重新进行提交

- 并cherrypick到 v0.1.15 上，以跟进google上游最新的功能与性能修复。

# 使用方法

0. 确保你安装了最新的Node，要超过20的版本

1. 本地编译构建 gemini-cli，在当前目录下先：`npm run build`

2. 运行：`npm start`  或者 `npm run start`, 应该能弹出对应的窗口

> From CONTRIBUTING.md
>
> **Running**
>
> To start the Gemini CLI from the source code (after building), run the following command from the root directory:
>
> \```bash
>
> npm start
>
> \```
>
> If you'd like to run the source build outside of the gemini-cli folder you can utilize `npm link path/to/gemini-cli/packages/cli` (see: [docs](https://docs.npmjs.com/cli/v9/commands/npm-link)) or `alias gemini="node path/to/gemini-cli/packages/cli"` to run with `gemini`

3. 在需要使用gemini的目录下创建 `.env` 文件，即可自动登录

```shell
# #* OpenAI接口: Ark
# export AZURE_ENABLE="False"
# export OPENAI_API_KEY=""
# export OPENAI_BASE_URL="https://ark-cn-beijing.bytedance.net/api/v3"
# # export OPENAI_MODEL="ep-20250616124227-j899v" #  Doubao-Seed-1.6-flash
# export OPENAI_MODEL="ep-20250716104646-tpgpr" #  Doubao-Seed-1.6.thinking

# #* Azure OpenAI接口: GPT
# export AZURE_ENABLE="True"
# export OPENAI_API_KEY=""
# # #* MUST_START_WITH_AZURE
# export AZURE_OPENAI_BASE_URL="https://search.bytedance.net/gpt/openapi/online/v2/crawl/openai/deployments/gpt_openapi"
# export AZURE_OPENAI_API_VERSION= "2024-03-01-preview"
# export OPENAI_MODEL="openai_qwen3-coder-480b-a35b-instruct" 

```

4. 运行 `node path/to/gemini-cli/packages/cli` 在当前目录使用gemini，也可以  `alias gemini="node path/to/gemini-cli/packages/cli"` to run with `gemini`

   


# 分析

经过对比，qwen支持openai的版本是在 genmni/cli `f5d52135` 版本 上（在v0.1.12 release后的某一个main分支）上线的

主要是修改了packages/cli/src/ui/components/AuthDialog.tsx`登录逻辑，并在其他地方进行了适配



# Diff with v0.1.15 release version

```shell
gemini-cli bytedance$ git diff --stat  ed1483b06f630775bf75baedda8d475dac46dc0d 5ce9d78c
 package-lock.json                                       |  599 +++++++++++++++++++++++++++++++++++-------
 package.json                                            |    5 +-
 packages/cli/src/config/auth.ts                         |   22 ++
 packages/cli/src/config/config.test.ts                  |  130 ++++++++++
 packages/cli/src/config/config.ts                       |   51 ++++
 packages/cli/src/config/settings.ts                     |   19 ++
 packages/cli/src/nonInteractiveCli.ts                   |  108 ++++++++
 packages/cli/src/ui/components/AuthDialog.test.tsx      |  103 ++++----
 packages/cli/src/ui/components/AuthDialog.tsx           |  131 +++++-----
 packages/cli/src/ui/components/OpenAIKeyPrompt.test.tsx |   64 +++++
 packages/cli/src/ui/components/OpenAIKeyPrompt.tsx      |  197 ++++++++++++++
 packages/cli/src/ui/utils/errorParsing.ts               |    1 -
 packages/cli/src/utils/userStartupWarnings.test.ts      |    9 +
 packages/core/package.json                              |    1 +
 packages/core/src/config/config.ts                      |   62 +++++
 packages/core/src/config/models.ts                      |    3 +-
 packages/core/src/core/__tests__                        |  322 +++++++++++++++++++++++
 packages/core/src/core/client.test.ts                   |    2 +
 packages/core/src/core/client.ts                        |   37 ++-
 packages/core/src/core/contentGenerator.ts              |   44 ++++
 packages/core/src/core/openaiContentGenerator.ts        | 1792 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 packages/core/src/core/prompts.test.ts                  |   93 +++++++
 packages/core/src/core/prompts.ts                       |   74 +++++-
 packages/core/src/index.ts                              |    5 +
 packages/core/src/utils/openaiAnalytics.ts              |  362 ++++++++++++++++++++++++++
 packages/core/src/utils/openaiLogViewer.ts              |  199 ++++++++++++++
 packages/core/src/utils/openaiLogger.ts                 |  135 ++++++++++
 packages/vscode-ide-companion/package.json              |    1 +
 28 files changed, 4357 insertions(+), 214 deletions(-)
```



# Qwen Added Exclusive File Lists

```shell
qwen-code/packages/core/src/utils/openaiAnalytics.ts

qwen-code/packages/core/src/utils/openaiLogger.ts

qwen-code/packages/core/src/utils/openaiLogViewer.ts

qwen-code/packages/core/src/core/__tests__/openaiTimeoutHandling.test.ts

qwen-code/packages/core/src/core/__tests__/openaiTimeoutHandling.test.ts

qwen-code/packages/core/src/core/openaiContentGenerator.ts # 核心 +1.7k loc

qwen-code/packages/cli/src/ui/components/OpenAIKeyPrompt.tsx

qwen-code/packages/cli/src/ui/components/OpenAIKeyPrompt.test.tsx
```







# Gemini CLI

[![Gemini CLI CI](https://github.com/google-gemini/gemini-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/google-gemini/gemini-cli/actions/workflows/ci.yml)

![Gemini CLI Screenshot](./docs/assets/gemini-screenshot.png)

This repository contains the Gemini CLI, a command-line AI workflow tool that connects to your
tools, understands your code and accelerates your workflows.

With the Gemini CLI you can:

- Query and edit large codebases in and beyond Gemini's 1M token context window.
- Generate new apps from PDFs or sketches, using Gemini's multimodal capabilities.
- Automate operational tasks, like querying pull requests or handling complex rebases.
- Use tools and MCP servers to connect new capabilities, including [media generation with Imagen,
  Veo or Lyria](https://github.com/GoogleCloudPlatform/vertex-ai-creative-studio/tree/main/experiments/mcp-genmedia)
- Ground your queries with the [Google Search](https://ai.google.dev/gemini-api/docs/grounding)
  tool, built into Gemini.

## Quickstart

You have two options to install Gemini CLI.

### With Node

1. **Prerequisites:** Ensure you have [Node.js version 20](https://nodejs.org/en/download) or higher installed.
2. **Run the CLI:** Execute the following command in your terminal:

   ```bash
   npx https://github.com/google-gemini/gemini-cli
   ```

   Or install it with:

   ```bash
   npm install -g @google/gemini-cli
   ```

   Then, run the CLI from anywhere:

   ```bash
   gemini
   ```

### With Homebrew

1. **Prerequisites:** Ensure you have [Homebrew](https://brew.sh/) installed.
2. **Install the CLI** Execute the following command in your terminal:

   ```bash
   brew install gemini-cli
   ```

   Then, run the CLI from anywhere:

   ```bash
   gemini
   ```

### Common Configuration steps

3. **Pick a color theme**
4. **Authenticate:** When prompted, sign in with your personal Google account. This will grant you up to 60 model requests per minute and 1,000 model requests per day using Gemini.

You are now ready to use the Gemini CLI!

### Use a Gemini API key:

The Gemini API provides a free tier with [100 requests per day](https://ai.google.dev/gemini-api/docs/rate-limits#free-tier) using Gemini 2.5 Pro, control over which model you use, and access to higher rate limits (with a paid plan):

1. Generate a key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Set it as an environment variable in your terminal. Replace `YOUR_API_KEY` with your generated key.

   ```bash
   export GEMINI_API_KEY="YOUR_API_KEY"
   ```

3. (Optionally) Upgrade your Gemini API project to a paid plan on the API key page (will automatically unlock [Tier 1 rate limits](https://ai.google.dev/gemini-api/docs/rate-limits#tier-1))

### Use a Vertex AI API key:

The Vertex AI API provides a [free tier](https://cloud.google.com/vertex-ai/generative-ai/docs/start/express-mode/overview) using express mode for Gemini 2.5 Pro, control over which model you use, and access to higher rate limits with a billing account:

1. Generate a key from [Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/docs/start/api-keys).
2. Set it as an environment variable in your terminal. Replace `YOUR_API_KEY` with your generated key and set GOOGLE_GENAI_USE_VERTEXAI to true

   ```bash
   export GOOGLE_API_KEY="YOUR_API_KEY"
   export GOOGLE_GENAI_USE_VERTEXAI=true
   ```

3. (Optionally) Add a billing account on your project to get access to [higher usage limits](https://cloud.google.com/vertex-ai/generative-ai/docs/quotas)

For other authentication methods, including Google Workspace accounts, see the [authentication](./docs/cli/authentication.md) guide.

## Examples

Once the CLI is running, you can start interacting with Gemini from your shell.

You can start a project from a new directory:

```sh
cd new-project/
gemini
> Write me a Gemini Discord bot that answers questions using a FAQ.md file I will provide
```

Or work with an existing project:

```sh
git clone https://github.com/google-gemini/gemini-cli
cd gemini-cli
gemini
> Give me a summary of all of the changes that went in yesterday
```

### Next steps

- Learn how to [contribute to or build from the source](./CONTRIBUTING.md).
- Explore the available **[CLI Commands](./docs/cli/commands.md)**.
- If you encounter any issues, review the **[troubleshooting guide](./docs/troubleshooting.md)**.
- For more comprehensive documentation, see the [full documentation](./docs/index.md).
- Take a look at some [popular tasks](#popular-tasks) for more inspiration.
- Check out our **[Official Roadmap](./ROADMAP.md)**

### Troubleshooting

Head over to the [troubleshooting guide](docs/troubleshooting.md) if you're
having issues.

## Popular tasks

### Explore a new codebase

Start by `cd`ing into an existing or newly-cloned repository and running `gemini`.

```text
> Describe the main pieces of this system's architecture.
```

```text
> What security mechanisms are in place?
```

### Work with your existing code

```text
> Implement a first draft for GitHub issue #123.
```

```text
> Help me migrate this codebase to the latest version of Java. Start with a plan.
```

### Automate your workflows

Use MCP servers to integrate your local system tools with your enterprise collaboration suite.

```text
> Make me a slide deck showing the git history from the last 7 days, grouped by feature and team member.
```

```text
> Make a full-screen web app for a wall display to show our most interacted-with GitHub issues.
```

### Interact with your system

```text
> Convert all the images in this directory to png, and rename them to use dates from the exif data.
```

```text
> Organize my PDF invoices by month of expenditure.
```

### Uninstall

Head over to the [Uninstall](docs/Uninstall.md) guide for uninstallation instructions.

## Terms of Service and Privacy Notice

For details on the terms of service and privacy notice applicable to your use of Gemini CLI, see the [Terms of Service and Privacy Notice](./docs/tos-privacy.md).
