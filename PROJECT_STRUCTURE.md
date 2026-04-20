playwright-selfheal/
│
├── environments/                         # All env files live here
│   ├── .env.epistola                     # Epistola environment
│   ├── .env.staging                      # Staging environment
│   └── .env.prod                         # Production environment
│
├── playwright.config.ts
├── package.json
│
├── constants/
│   ├── messages.ts                       # Teams message templates & log strings
│   ├── urls.ts                           # App URLs
│   └── controller.ts                     # Controller flag constants
│
├── utils/
│   ├── aiHealer.ts                       # Claude AI locator healing logic
│   ├── teamsNotifier.ts                  # Teams webhook notification
│   ├── healingLogger.ts                  # Writes healing-log.json
│   └── envLoader.ts                      # Loads correct env file from /environments
│
├── base/
│   └── BasePage.ts                       # Self-healing wrappers (respects AI_HEALING flag)
│
├── pages/
│   ├── LoginPage.ts
│   ├── DashboardPage.ts
│   └── ProfilePage.ts
│
├── fixtures/
│   └── baseTest.ts
│
├── tests/
│   ├── login.spec.ts
│   ├── dashboard.spec.ts
│   └── profile.spec.ts
│
└── logs/
    └── healing-log.json