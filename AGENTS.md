# Portfolio Deployment & Workflow Rules

- **Auto-Publish on Completion**: Whenever the user requests a change to this website, automatically stage, commit, and push the verified changes to `origin main` (`git push origin main`) so Cloudflare Pages (`https://mohamedelqalshany.pages.dev`) deploys them immediately—do not wait for a separate confirmation to push.
- **Verify Before Pushing**: Always run `npm.cmd run build` and confirm it exits cleanly before committing and pushing.
- **Windows PowerShell**: Use `npm.cmd` instead of `npm` in PowerShell commands (as `npm.ps1` is blocked by execution policy).
