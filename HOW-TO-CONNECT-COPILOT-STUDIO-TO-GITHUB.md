# 🔗 Connecting Copilot Studio to GitHub

This guide walks you through connecting your **Copilot Studio agent** to this **GitHub repository** so that every change to the agent (topics, entities, flows) is version-controlled.

There are **two supported approaches**. Pick whichever fits your tenant.

---

## ✅ Approach 1: Git Integration via Power Platform (Recommended)

Power Platform now supports native Git source control for solutions, including Copilot Studio agents.

### Step 1 — Prep your GitHub repo

1. Create a new GitHub repo named `logiflow-ai` (public or private).
2. Push this starter code to it (see the "Pushing to GitHub" section in the main [README](../README.md)).
3. Create a **Personal Access Token (PAT)** in GitHub:
   - Go to **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens**
   - Permissions needed: `Contents: Read & write`, `Metadata: Read-only`, `Pull requests: Read & write`
   - Scope it to only the `logiflow-ai` repo
   - Save the token — you'll paste it into Power Platform

### Step 2 — Enable source control on your Power Platform environment

1. Go to the [Power Platform Admin Center](https://admin.powerplatform.microsoft.com).
2. Pick the environment hosting your Copilot Studio agent.
3. Open **Settings → Product → Features**.
4. Enable **"Source control integration (preview)"** if it isn't already on.

### Step 3 — Link the environment to GitHub

1. In the same environment, go to **Settings → Source control**.
2. Choose **GitHub** as the provider.
3. Paste:
   - **Repo URL:** `https://github.com/<your-username>/logiflow-ai`
   - **Branch:** `main` (or create `copilot-studio-dev`)
   - **Folder path:** `copilot-studio/`
   - **PAT:** the token from Step 1
4. Save and validate the connection.

### Step 4 — Commit your Copilot Studio agent

1. Open [Copilot Studio](https://copilotstudio.microsoft.com).
2. Open your **LogiFlow AI** agent.
3. Go to **Settings → Versions → Source control**.
4. Click **"Commit to GitHub"**.
5. Add a commit message (e.g. *"Initial LogiFlow agent commit"*).
6. The agent's topics, entities, and metadata get serialized as YAML/JSON into the `copilot-studio/` folder of your repo.

### Step 5 — Verify on GitHub

Refresh your GitHub repo — you should now see files like:

```
copilot-studio/
├── bot/
│   └── logiflow-agent.yaml
├── topics/
│   ├── shipment-tracking.yaml
│   ├── delivery-scheduling.yaml
│   └── inventory-alerts.yaml
└── entities/
    └── shipment-id.yaml
```

From now on, every change to the agent can be committed → reviewed via PR → merged.

---

## ✅ Approach 2: Manual Export / Import (Always Works)

If your tenant doesn't have Git integration enabled, use this:

### Export

1. In Copilot Studio, open your agent.
2. Go to **... (More) → Export → Download as solution package** (`.zip`).
3. Save the file as `copilot-studio/LogiFlowAI_Solution.zip`.
4. Commit and push to GitHub:
   ```bash
   git add copilot-studio/LogiFlowAI_Solution.zip
   git commit -m "feat: export LogiFlow agent v1.0"
   git push origin main
   ```

### Import (anywhere else)

1. Clone the repo on the target machine / environment.
2. In Copilot Studio of the target tenant: **... → Import → Upload solution package**.
3. Pick `copilot-studio/LogiFlowAI_Solution.zip`.
4. Done.

> 💡 **Pro tip:** Use semantic version tags (`v1.0.0`, `v1.1.0`) on releases so you can roll back to any previous agent state.

---

## 🔄 Recommended Branching Strategy

```
main              ← production-ready agent (auto-deployed to prod env)
  └── develop     ← integration branch (auto-deployed to test env)
       ├── feature/shipment-tracking
       ├── feature/whatsapp-channel
       └── bugfix/eta-calculation
```

Open a Pull Request for every change. Use the bundled [`.github/workflows/validate-solution.yml`](../.github/workflows/validate-solution.yml) to lint YAML and validate the exported solution on every PR.

---

## 🆘 Troubleshooting

| Issue | Fix |
|---|---|
| "PAT validation failed" | Re-check token scope — needs `Contents: write` on the repo |
| Commits not appearing | Wait 30–60 sec — Power Platform sync is async |
| Merge conflicts on YAML | Edit in Copilot Studio (not directly in YAML), then re-commit |
| "Feature not available in your region" | Source control is preview — try a different environment region (US/EU) |

---

Next: [Setup Copilot Studio →](setup-copilot-studio.md)
