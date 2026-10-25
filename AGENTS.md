# Deployment

## Runtime and source

- Live site: https://recipes.infiniter.tech/.
- SSH from the Mac: `infiniter@nixpi.tail6650cb.ts.net` (hostname `nixpi`).
- Runtime checkout: `/home/infiniter/services/recipes`, branch `main`.
- Mac `origin`: `git@github.com:nagy135/recipes`; runtime `origin`:
  `https://github.com/nagy135/recipes.git`. Publish to GitHub first. This project
  does not use the sensory-minds Git relay.
- nginx serves `/var/www/recipes/current`, a symlink to a versioned directory
  under `/var/www/recipes/releases`. nginx/ACME and release-directory permissions
  are declared in `nix-server/hosts/nixpi/nginx.nix`.

## Delivery procedure

1. Review task changes and run `npm run build` and `git diff --check` on the Mac.
   The build validates recipe source files, cards, nutrition, and provenance hashes.
2. Inspect recent commits with authors and use Viktor's Conventional Commits
   style (for example, `feat: add Raffaello protein cake`). Commit only task work.
3. Fetch `origin`, verify no unexpected remote advance, then run
   `git push origin main`. Never force-push.
4. Check the runtime host, branch, remotes, and working tree before updating:

   ```sh
   ssh infiniter@nixpi.tail6650cb.ts.net 'hostname; cd /home/infiniter/services/recipes && git status --short --branch && git remote -v && git rev-parse HEAD'
   ```

   Preserve any local changes and stop before changing a dirty runtime checkout.
5. Pull the published branch and validate/build on nixpi:

   ```sh
   ssh infiniter@nixpi.tail6650cb.ts.net 'cd /home/infiniter/services/recipes && git pull --ff-only origin main && npm run build && git rev-parse HEAD'
   ```

   Verify the resulting SHA equals the published commit. Node, npm, and
   `node_modules` are available there. Run `npm ci` before the build if dependencies
   are missing or `package-lock.json` changed.
6. From the clean, committed Mac checkout, run `npm run deploy:nixpi`.
   `scripts/deploy-nixpi.sh` builds on the Mac, pushes `HEAD:main` to the runtime
   checkout over SSH, uploads `dist/` with rsync into a new release, and atomically
   switches `current`. The runtime repo uses
   `receive.denyCurrentBranch=updateInstead`; its GitHub `origin` is preserved.
   `RECIPES_DEPLOY_HOST` can override the default SSH destination.
7. Verify delivery:

   ```sh
   ssh infiniter@nixpi.tail6650cb.ts.net 'cd /home/infiniter/services/recipes && git rev-parse HEAD && git status --short && readlink -f /var/www/recipes/current && systemctl is-active nginx'
   curl --fail --silent --show-error https://recipes.infiniter.tech/
   ```

   Confirm nginx is active, the runtime SHA matches the published SHA, and the
   active release name starts with its first 12 characters. Check the live
   HTML's referenced JavaScript and changed recipe-card images against the local
   `dist/` files (SHA-256), so a successful build or pull alone is not treated as
   a successful deployment. HTTP should redirect to HTTPS.

No service restart, migration, or NixOS rebuild is needed for recipe/static asset
updates. Keep previous releases for rollback. If deployment instructions are
clarified after the task commit, commit/push the documentation and pull it on
nixpi; redeploy only if runtime behavior changed.
