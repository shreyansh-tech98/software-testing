PlaywrightDemo/
├─ .github/                     # CI workflows
│  └─ workflows/
│     └─ playwright.yml
├─ .vscode/                     # optional VS Code recommended settings & launch configs
│  └─ settings.json
├─ configs/                      # environment-specific configs (json/js)
│  └─ env.development.json
├─ tests/
│  ├─ e2e/                       # end-to-end specs (default testDir)
│  │  └─ login.spec.js
│  ├─ smoke/                     # small fast smoke tests
│  │  └─ smoke.spec.js
│  ├─ api/                       # API / contract tests (if any)
│  │  └─ api.spec.js
│  └─ fixtures/                  # test fixtures and custom test base
│     └─ testBase.js
├─ pages/                        # Page Object Model classes
│  ├─ auth/
│  │  └─ login.page.js
│  └─ common/
│     └─ header.component.js
├─ components/                   # reusable UI components (widget-level helpers)
│  └─ datepicker.component.js
├─ services/                     # wrappers for API calls, test data APIs
│  └─ auth.service.js
├─ data/                         # test data, JSON, CSV, or factory functions
│  └─ users.json
├─ utils/                        # generic helpers & small utilities
│  └─ helpers.js
├─ reports/                      # CI-friendly artifacts (kept out of git or uploaded by CI)
│  └─ (generated at runtime)
├─ playwright.config.js
├─ package.json
├─ .gitignore
└─ README.md
# software-testing
