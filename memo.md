get only actual markdown
```terminal
gh issue view 1211 --json body --jq '.[]'
```