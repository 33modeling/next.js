# next.js 소프트웨어 설계

The React Framework


### 실행과 구성

`packages/create-next-app/index.ts`, `packages/next-bundle-analyzer/index.js`, `packages/next-env/index.ts`, `packages/next-mdx/index.js`, `packages/next-rspack/index.js`, `packages/next/app.js`, `packages/next/server.js`, `rspack/lib/index.js`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `packages/create-next-app/index.ts` | `packages/create-next-app/create-app.ts`, `packages/create-next-app/helpers/get-pkg-manager.ts`, `packages/create-next-app/helpers/is-folder-empty.ts`, `packages/create-next-app/helpers/validate-pkg.ts`, `packages/create-next-app/package.json`, `packages/create-next-app/templates/index.ts` |
| `apps/bundle-analyzer/components/index.ts` | `apps/bundle-analyzer/components/import-chain.tsx`, `apps/bundle-analyzer/components/route-typeahead.tsx`, `apps/bundle-analyzer/components/treemap-visualizer.tsx`, `apps/bundle-analyzer/components/error-state.tsx` |
| `bench/module-cost/pages/index.jsx` | `bench/module-cost/components/client.js` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `packages/create-next-app/index.ts` | `run`, `getDistTag`, `notifyUpdate`, `exit` |
| `packages/next-env/index.ts` | `updateInitialEnv`, `replaceProcessEnv`, `processEnv`, `resetEnv`, `loadEnvConfig` |
| `bench/app-router-server/pages/index.js` | `getServerSideProps` |
| `bench/module-cost/pages/index.jsx` | `Home` |
| `bench/nested-deps/pages/index.jsx` | `Home` |
| `crates/next-api/src/app.rs` | `project`, `app_dir`, `client_ty`, `rsc_ty`, `route_ty` |

### 변경 검증

프로젝트가 제공하는 명령은 `npm run build`, `npm test`, `npm run lint`입니다.
관련 검사는 `.github/workflows/build_and_test.yml`, `.github/workflows/retry_deploy_test.yml`, `.github/workflows/retry_test.yml`, `.github/workflows/test_e2e_deploy_release.yml`, `.github/workflows/test_e2e_project_reset_cron.yml`, `.github/workflows/test_examples.yml`, `crates/next-custom-transforms/tests/errors.rs`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`.github/AGENTS.md`, `AGENTS.md`, `contributing.md`, `packages/next/AGENTS.md`, `test/AGENTS.md`

### 적용 문서

- `.github/AGENTS.md` (78행)
- `AGENTS.md` (560행)
- `contributing.md` (53행)
- `packages/next/AGENTS.md` (7행)
- `test/AGENTS.md` (3행)
- `turbopack/AGENTS.md` (5행)

### 빌드와 입력 데이터

- Rust 작업 공간 구성은 `Cargo.toml`의 `workspace.members`에서 관리합니다. 구성 항목에는 `scripts/send-trace-to-jaeger`, `crates/next-napi-bindings`, `crates/wasm`, `crates/next-api`, `crates/next-build-test`, `crates/next-build`이 있습니다.

검토 기준 커밋은 `fb4c498852c0884cbc356cac4c2a6efec98da50f`입니다.
