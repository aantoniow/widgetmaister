# widgetmaister
Spring boot backend with Swift fronend for iOS app.



MVP overwiew
```
(Offline on ios working version)
┌──────────────────┐
│ SwiftUI App      │
│                  │
│ - Editor         │
│ - Settings       │
│ - Preview        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Shared Storage   │
│ App Groups       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ WidgetKit        │
│ Widget Renderer  │
└──────────────────┘
```



In the (most probably NEVER) future
Application project overview

```
┌───────────────────────┐
│       iPhone/iPad     │
│                       │
│  SwiftUI App          │
│  - configuration      │
│  - widget editor      │
│  - preview            │
│                       │
│  WidgetKit Extension  │
│  - widget render      │
│  - timeline provider  │
└──────────┬────────────┘
           │
           │ HTTPS / REST
           ▼
┌───────────────────────┐
│     Spring Boot API   │
│                       │
│  - auth               │
│  - sync               │
│  - widget presets     │
│  - storage            │
│  - sharing            │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│      PostgreSQL       │
└───────────────────────┘
```
