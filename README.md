# Tulane Flag Football – ICP website

One page, three tabs (Offense, Defense, Practice), served from an Internet Computer
**asset canister**. The whole site is `src/frontend/dist/index.html`.

Every push to `main` deploys it with GitHub Actions (`.github/workflows/deploy.yml`).

## One-time setup

1. **Make a deploy identity** on your computer (install dfx first:
   `sh -ci "$(curl -fsSL https://internetcomputer.org/install.sh)"`):

       dfx identity new tulane-deploy --storage-mode=plaintext
       dfx identity export tulane-deploy > tulane-deploy.pem
       dfx identity get-principal --identity tulane-deploy

2. **Give it cycles.** Deploying to mainnet costs cycles. Fund the principal
   printed above (for example, buy ICP and convert it with
   `dfx cycles convert`, or use the cycles faucet if you have a coupon).

3. **Add the secret.** In the GitHub repo: Settings → Secrets and variables →
   Actions → New repository secret. Name: `DFX_IDENTITY_PEM`.
   Value: the full contents of `tulane-deploy.pem`. Then delete the .pem file
   from your computer or store it somewhere safe — it controls the canister.

4. **Run it.** Actions tab → "Deploy to ICP" → Run workflow (or push to main).
   The first run creates the canister and commits `canister_ids.json` back to
   the repo, so later runs update the same site. The log prints the URL:
   `https://<canister-id>.icp0.io`.

## Updating the site

Edit `src/frontend/dist/index.html` (or ask Claude to regenerate it) and push.

## Test locally (optional, free)

    dfx start --background
    dfx deploy
    dfx stop
