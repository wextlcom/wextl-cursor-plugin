---
name: review-pending-changes
description: "Show what changed in the draft of a workflow and put it live, or drop it, as the person decides."
---

# Review changes that are not live

Review the changes of workflow <workflow id> that are not live yet.
1. get_workflow: deployState says whether it is live and has changes that are not live.
2. get_workflow_diff: show the changes in plain words.
3. Ask the person: go live with them, keep them in the draft, or drop them.
4. Go live: go_live with the draftExecHash you showed (expectedExecHash). Drop: discard_draft. Only after their explicit yes.
