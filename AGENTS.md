# NPM 发布

发布默认通过 GitHub Actions 自动完成：本机修改版本号并推送 `main`，再推送 SSH 签名 tag `vX.Y.Z`，远程 `release` 工作流检查、测试并通过 Trusted Publishing 发布。npm 发布成功后立即回写市场索引，不等待 npm registry 可查；registry 核验仅作可选复核。GitHub Release 只用于发布说明，不是发布触发器。

## 发布步骤

1. 确认当前分支为 `main`、没有与本次发布无关的未提交改动，且不落后于 `origin/main`。运行并确认通过：
   ```sh
   node --check client.js
   node --check index.js
   node test/smoke.mjs
   node -e "const fs=require('fs'); for (const f of ['package.json','index.json',...fs.readdirSync('locale').filter(x=>x.endsWith('.json')).map(x=>'locale/'+x)]) JSON.parse(fs.readFileSync(f,'utf8')); console.log('JSON OK')"
   ```
2. 决定版本号：遵循 SemVer；用户未指定时默认升 patch；需要升 minor/major 时先向用户确认。确认目标版本尚未发布：
   ```sh
   npm view "dsh-quick-phrases-fork@<version>" version
   ```
3. 修改 `package.json` 的 `version` 和 `CHANGELOG.md`，只提交这两个文件；不要提前更新 `index.json`：
   ```sh
   git add package.json CHANGELOG.md
   git commit -m "chore(release): <version>"
   git push origin main
   ```
4. 打 SSH 签名 tag 并推送；推送 tag 即触发发布：
   ```sh
   git tag -s v<version> -m "v<version>"
   git push origin v<version>
   ```
   tag 必须等于 `v<version>` 并与 `package.json` 的 `version` 一致，工作流会校验。
5. 等待 GitHub Actions 的 `release` 工作流完成。**发布成功标准**：工作流成功，且 `Publish` 步骤成功（npm 输出 `+ dsh-quick-phrases-fork@<version>`，或提示 `Your package is being processed` / 已进入 processing）。达到该标准即可回复发布成功，无需等待 npm registry 可查，也无需等待 stage 或人工审批。工作流失败时报告失败步骤，不要擅自改为本地 `npm publish`。
6. 可选核验（不阻塞发布成功判定）：
   ```sh
   git rev-parse HEAD
   git rev-parse "v<version>^{commit}"
   npm view "dsh-quick-phrases-fork@<version>" version gitHead dist.attestations --json
   ```
   `npm view` 暂时 404 不应判定为发布失败。registry 可查后再检查版本、提交和 provenance。
7. npm 发布成功后立即更新市场索引，不等待 npm registry 可查：在 `index.json` 的 `plugins[0].versions` 首位新增条目，`publishTimestamp` 使用更新索引时的 UTC epoch 秒数或 Actions `Publish` 步骤完成时间，用当前 DSH 自带市场索引校验器验证通过后提交：
   ```sh
   git add index.json
   git commit -m "chore(market): 更新 <version> 索引"
   git push origin main
   ```

## 发布约束

- 只有推送 `v*` tag 才会触发发布；普通 `main` 推送不发布。
- npm 受理发布并进入 `processing` 即视为发布成功，并立即更新市场索引；不要等待 registry 可查，也不要等待 staged publishing 的人工审批。
- 默认不要执行本地 `npm publish`，不需要 npm 登录、OTP 或 `NPM_TOKEN`；本地应急发布仅在用户明确要求时使用。
- 发布工作流为 `.github/workflows/release.yml`；Trusted Publisher 绑定仓库 `tangjiahui-cn/dsh-quick-phrases-fork` 和该文件名，不要随意改名。
- 工作流必须包含 `permissions: id-token: write`，并使用 `npm publish --provenance`；不要配置 `registry-url`、`NODE_AUTH_TOKEN` 或 npm token secret。
- CI 使用的 npm 必须 `>= 11.5.1`（当前工作流安装 `npm@latest`）。
- 修改 Trusted Publisher 时使用 `npm trust github ...` CLI，并按提示完成 npm 账户二次认证。
- tag 必须 SSH 签名，不得使用 `git tag -a` 或未签名 tag，也不得移动或覆盖已有 tag；发布失败需要重发时，提升到新的 patch 版本重新走流程。
