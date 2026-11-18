```mermaid
flowchart LR
  PR[Pull request] --> WF[Workflow] --> Agent[Claude agent]
```

```diff
- notifyManager(site.managerId, defect.title);
+ const foremen = await getSiteForemen(site.id);
```