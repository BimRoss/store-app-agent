# store-app-agent

![store-app-agent](store-agent.png)

End-to-end agent for submitting apps to the Apple App Store and Google Play Store. Handles the full lifecycle from binary to live — with human-in-the-loop checkpoints at exactly the right friction points.

## What it does

- Drives the full submission pipeline for both stores from a single app profile
- Automates everything the APIs support: metadata, screenshots, build upload, pricing, review submission, phased rollout
- Guides developers through questionnaires the APIs don't cover: IARC content rating, Apple age rating declaration, privacy nutrition labels, Google data safety form
- Pre-validates submissions against common rejection reasons before hitting the store
- Triages rejections: reads the reason, explains it in plain language, generates the specific fix

## Architecture

```
AppProfile (source of truth)
    │
    ├── Apple pipeline (App Store Connect API v3)
    │       ├── Auth (.p8 key)
    │       ├── Version + metadata
    │       ├── Screenshots + assets
    │       ├── Build link
    │       ├── Age rating (HITL)
    │       ├── Privacy labels (HITL)
    │       └── Submit for review
    │
    └── Google pipeline (Play Developer API v3)
            ├── Auth (service account)
            ├── Edit session
            ├── AAB upload
            ├── Listings + metadata
            ├── Screenshots
            ├── Track + rollout
            ├── IARC questionnaire (HITL)
            ├── Data safety CSV (HITL)
            └── Commit edit
```

## Status

Early development — see [Issues](https://github.com/BimRoss/store-app-agent/issues) for the roadmap.
