# Midscene AI E2E 编写与验证规范

面向全局 E2E 集中测试的 `.spec.ts`（默认 `e2e/<spec_id>.spec.ts`）必须是**真正调用 Midscene AI 模型执行界面交互与视觉断言的端到端测试**，不能写成只挂载了 Midscene fixture/reporter、正文却全是原生 Playwright 选择器（`getByRole` / `locator` / `click` / DOM `expect`）的普通测试。

## 1. 编写前必读顺序

1. **项目配置与接入形态**：读取 `playwright.config.*`、自定义 fixture（如 `e2e/fixture.ts`）、`package.json`（确认 `@midscene/web` 版本与脚本）及项目 E2E 文档。
   - **警惕假样本**：若项目已有 `.spec.ts` 虽然从 `./fixture` 导入 `test` 或配置了 `@midscene/web/playwright-reporter`，但正文只用 `getByRole`/`click`/`expect`、未调用任何 `ai*` 方法，说明项目仅接入了框架外壳；**不得照抄其写法作为 Midscene AI 用例范例**。
2. **本地类型与官方文档**（按项目实际版本核对，禁止凭记忆臆造 API）：
   - 本地：`node_modules/@midscene/web` / `node_modules/@midscene/core` 的 README 与 `.d.ts` 类型定义、当前环境已安装的 Midscene Skill。
   - 官方 v1.x 文档（支持直接读取 AI 友好 Markdown）：
     - 文档索引：`https://www.midscenejs.com/zh/llms.txt`
     - Playwright Test 接入：`https://www.midscenejs.com/zh/integrate-with-playwright`（`/zh/integrate-with-playwright.md`）
     - 独立脚本与 `PlaywrightAgent`：`https://www.midscenejs.com/zh/sdk/standalone`（`/zh/sdk/standalone.md`）
     - Web / Playwright SDK：`https://www.midscenejs.com/zh/sdk/playwright`（`/zh/sdk/playwright.md`）
     - 通用 Agent API：`https://www.midscenejs.com/zh/reference/`（`/zh/reference/index.md`）

## 2. 真 Midscene AI E2E 硬性要求

- **必须真实调用 Midscene AI 方法**：每条 E2E 用例的核心交互与视觉/行为验收必须调用 Midscene AI API（`aiTap`、`aiInput`、`aiAct`、`aiAssert`、`aiWaitFor`、`aiQuery`、`startObserving` + `observation.aiAssert` 等）。
- **Playwright 与 Midscene 职责分工**：
  - Playwright（`page.goto`、`page.waitForLoadState`、`page.waitForTimeout`、登录态/路由准备、确定性 URL 校验）负责页面导航、环境准备与时机控制。
  - Midscene AI 负责以自然语言驱动真实页面交互与视觉断言（如弹窗/面板是否完整可见、是否被遮挡、Toast 是否出现、业务文案与状态是否符合预期）。
  - **禁止**仅因配置了 `PlaywrightAiFixture` 或 `@midscene/web/playwright-reporter` 就把纯 `getByRole`/`locator`/`click`/`expect` 用例当成 Midscene AI E2E。
- **默认面向真实业务链路**：E2E 用例默认访问真实应用页面与后端接口，**不擅自用 `page.route` 模拟核心业务 API**；仅当 AC 明确要求隔离不可控外部依赖时才允许局部 stub，并在验收记录中显式注明。
- **操作后必须显式断言**：执行完 `aiTap` / `aiInput` / `aiAct` 并不代表业务预期成立，必须紧跟 `aiAssert`（或 `aiQuery` + JS `expect`，或瞬态 `observation.aiAssert`）校验可观察结果。

## 3. 两种标准编写形态

### 形态 A：Playwright Test + `PlaywrightAiFixture`（项目已接入 fixture 时优先）

项目 fixture 通常通过 `PlaywrightAiFixture()` 扩展 `test`（`playwright.config.ts` 顶部需 `import 'dotenv/config'`、调大 `timeout` 如 `90_000`，使用 Chromium 并注册 `@midscene/web/playwright-reporter`）：

```ts
import { expect } from '@playwright/test';
import { test } from './fixture'; // 若项目 fixture 已重导出 expect，按项目约定导入

test.describe('[<spec_id>] <功能名称>', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
    await page.waitForLoadState('networkidle');
  });

  // 方式 1：直接解构 fixture 提供的 AI 方法
  test('[<spec_id>:AC-01] 更多筛选面板不被下方表格卡片遮挡', async ({ page, aiTap, aiAssert }) => {
    await aiTap('右上角的"更多筛选"按钮');
    await page.waitForTimeout(700);
    await aiAssert(
      '"更多筛选"弹出的面板完整可见，能看到里面"注册时间""状态"两组下拉，面板没有被下方的表格卡片盖住',
    );
  });

  // 方式 2：通过 agentForPage 获取 Agent 实例（适用于 startObserving 捕获 Toast/瞬态 UI 或多页面）
  test('[<spec_id>:AC-02] 发送邀请后展示完整可见的成功提示 toast', async ({ page, agentForPage }) => {
    const agent = await agentForPage(page);
    const observer = await agent.startObserving();
    await agent.aiTap('"发送邀请"按钮');
    await page.waitForTimeout(1500);
    const observation = await observer.stop();
    await observation.aiAssert('提交过程中出现了完整可见的成功提示 toast，没有被顶部导航栏挡住');
    await observation.dispose();
  });
});
```

- 由 `PlaywrightAiFixture` 管理的 Agent 会在页面关闭或测试结束时自动调用 `agent.destroy()` 并汇总报告，无需手动销毁。

### 形态 B：显式实例化 `PlaywrightAgent`（无 fixture 或独立脚本）

当项目未封装 `PlaywrightAiFixture`（或需编写类似官方 `standalone` 模式的独立 E2E 脚本）时，直接从 `@midscene/web/playwright` 创建 `PlaywrightAgent`（`PlaywrightPageAgent` 的别名；多标签页切换场景用 `PlaywrightBrowserAgent.create(context)`）：

```ts
// 1) 在 Playwright Test 中显式使用 PlaywrightAgent
import { test } from '@playwright/test';
import { PlaywrightAgent } from '@midscene/web/playwright';

test('[<spec_id>:AC-01] <验收行为>', async ({ page }) => {
  await page.goto('/');
  const agent = new PlaywrightAgent(page);
  try {
    await agent.aiWaitFor('页面主内容已加载完成');
    await agent.aiAct('添加一条名为 Try Midscene 的待办事项并将其标记为已完成');
    await agent.aiAssert('列表中存在名为 Try Midscene 且已勾选完成的待办事项');
  } finally {
    await agent.destroy();
  }
});
```

```ts
// 2) 独立 Node/tsx 自动化脚本（不依赖 Playwright Test Runner 时）
import 'dotenv/config';
import { chromium } from 'playwright';
import { PlaywrightAgent } from '@midscene/web/playwright';

async function main() {
  const browser = await chromium.launch();
  try {
    const page = await browser.newPage();
    await page.goto('https://example.com');
    const agent = new PlaywrightAgent(page);
    try {
      await agent.aiWaitFor('目标输入框可见');
      await agent.aiAct('完成关键业务操作');
      await agent.aiAssert('页面展示预期结果');
    } finally {
      await agent.destroy();
    }
  } finally {
    await browser.close();
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

- 手动 `new PlaywrightAgent(page)` **必须**在 `try / finally` 中调用 `await agent.destroy()` 以完成报告刷盘与资源释放；外部自行启动的 `browser` 仍需单独 `await browser.close()`。

## 4. Midscene v1.x 核心 API 速查与常见坑

| 类别 | 推荐方法与签名 | 说明与注意 |
| --- | --- | --- |
| 自动规划 | `aiAct(prompt, { deepThink?, deepLocate?, fileChooserAllowedDir?, abortSignal?, context? })` | 多步自然语言规划；复杂长链路开 `deepThink: true`（仅控制规划拆分，不控制底层模型推理） |
| 即时单步 | `aiTap(locate, { deepLocate?, fileChooserAccept? })`、`aiHover`、`aiDoubleClick`、`aiRightClick`、`aiLongPress` | 单步精准定位与操作，定位困难时开 `deepLocate: true` |
| 输入与键盘 | `aiInput(locate, { value, mode?: 'replace' \| 'clear' \| 'typeOnly' })`、`aiClearInput(locate)`、`aiKeyboardPress(locate \| undefined, { keyName })` | **v1.x 推荐 locate 在前、配置对象在后**；勿沿用旧签名 `aiInput(value, locate)` |
| 滚动 | `aiScroll(locate \| undefined, { scrollType?, direction?, distance? })` | 同样 locate 在前；`direction: 'down'` 表示下方内容向上露出 |
| 视觉断言 | `aiAssert(assertion, errorMsg?, { domIncluded?, context? })` | 失败即抛错；精确数值/列表校验可改用 `aiQuery` + `expect` 降低幻觉风险 |
| 数据提取 | `aiQuery<T>(dataDemand, { domIncluded? })`、`aiBoolean`、`aiNumber`、`aiString`、`aiAsk` | 需读取链接/属性等不可见 DOM 信息时传 `domIncluded: true` 或 `'visible-only'` |
| 条件等待 | `aiWaitFor(assertion, { timeoutMs?, checkIntervalMs? })` | 每次轮询消耗模型调用；有确定性页面/接口就绪信号时优先复用 |
| 瞬态观察 | `const observer = await agent.startObserving({ intervalMs?, maxFrames? })` → `const obs = await observer.stop()` → `await obs.aiAssert(...)` → `await obs.dispose()` | 专用于 Toast、横幅、动画等短暂 UI；`UIObservation` 基于录制帧分析，**不支持 `domIncluded`** |
| 多标签页 | `PlaywrightBrowserAgent.create(context, { autoFollowNewPage })` + `waitForNewPage` + `setActivePage`；或 fixture `agentForPage(newPage)` | `PlaywrightPageAgent` 默认 `forceSameTabNavigation: true`；跨标签操作用 BrowserAgent 或 `agentForPage` |

- **环境与稳定性注意点**：
  - 优先使用 Chromium（`startObserving` 的 CDP Screencast、触摸等能力依赖 CDP）。
  - `waitForNetworkIdleTimeout` 对 Playwright **不生效**（仅 Puppeteer 生效）；页面等待使用 `page.waitForLoadState` 或 `aiWaitFor`。
  - 截图报字体加载超时时，可设环境变量 `PW_TEST_SCREENSHOT_NO_FONTS_READY=1`。
  - 未安装 `@midscene/web`、缺少模型配置或无可用浏览器时，明确报告缺口，不擅自安装依赖，也不降级成纯 DOM 选择器测试冒充 Midscene E2E。

## 5. 运行与真 AI 执行核验

1. **模型连通性预检（可选）**：`pnpm dlx @midscene/test@latest model verify`（确认 `.env` 或 Shell 中模型环境变量有效）。
2. **执行用例**：
   - Playwright Test：`npx playwright test e2e/<spec_id>.spec.ts` 或 `npx playwright test --grep "<spec_id>"`
   - 独立脚本：`pnpm exec tsx <script>.ts`
3. **真 AI 执行核验（防空壳测试）**：
   - 检查代码：确认测试中实际调用了 Midscene AI 方法（`aiTap`/`aiInput`/`aiAct`/`aiAssert`/`aiWaitFor`/`aiQuery`/`startObserving` 等），而非仅导入 `./fixture` 或仅跑原生 Playwright `getByRole`/`click`/`expect`。
   - 检查运行产物：确认 `midscene_run/report/` 下生成了含 AI 步骤截图与断言记录的 HTML 报告（或通过 `agent.metrics` / `DEBUG=midscene:ai:profile:stats` 确认存在实际模型调用）；若模型调用次数为 0，判定为**未执行 Midscene AI E2E**，不得标记对应 E2E AC 为通过。
