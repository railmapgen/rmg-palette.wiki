# Automated Submission Flow Troubleshooting

## Scenario 1: Changes committed successfully but failed to open a PR

> Unable to retrieve default branch: 403: rate limit exceeded
<img width="1283" alt="image" src="https://user-images.githubusercontent.com/9390786/216682056-a237025c-7912-41d3-8813-9c6599862275.png">

How to fix it:

1. Go to [View all branches](https://github.com/railmapgen/rmg-palette/branches)
2. Delete the branch related to the issue (with issue number as the branch name)
3. Perform null update on the issue to trigger IssueBot rerun