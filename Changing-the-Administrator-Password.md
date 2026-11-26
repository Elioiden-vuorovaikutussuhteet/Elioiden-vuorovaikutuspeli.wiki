# Changing the Admin Password

This guide explains how to change the admin password of the web app. The app is hosted on the university OpenShift cluster, and the password is stored there as a **bcrypt hash** inside an OpenShift Secret. The plain-text password is never stored anywhere.

> **TL;DR**
> 1. Generate a new bcrypt hash locally.
> 2. Write the hash into the OpenShift Secret (staging first, then production).
> 3. Restart the deployment so the pod picks up the new value.
> 4. Verify by logging in.
>
> No code change, Git commit, or Docker image rebuild is needed.

---

## Table of contents

1. [How it works](#1-how-it-works)
2. [Prerequisites](#2-prerequisites)
3. [Environment reference (fill in)](#3-environment-reference-fill-in)
4. [Step 1: Log in to OpenShift](#4-step-1-log-in-to-openshift)
5. [Step 2: Generate the new bcrypt hash](#5-step-2-generate-the-new-bcrypt-hash)
6. [Step 3: Update the Secret](#6-step-3-update-the-secret)
7. [Step 4: Restart the deployment](#7-step-4-restart-the-deployment)
8. [Step 5: Verify](#8-step-5-verify)
9. [Rollback](#9-rollback)
10. [Troubleshooting](#10-troubleshooting)
11. [Security notes](#11-security-notes)
12. [Checklist](#12-checklist)

---

## 1. How it works

| Piece | Detail |
|---|---|
| Runtime | Node.js |
| Where the hash lives | OpenShift Secret `ADMIN_PASSWORD_HASH` |
| How the app reads it | `process.env.ADMIN_PASSWORD_HASH` |
| Hash algorithm | bcrypt (the `bcrypt` npm package, installed with the project dependencies) |
| Deployment | GitHub Actions builds Docker images and pushes them to GHCR (`ghcr.io/Elioiden-vuorovaikutussuhteet/Elioiden-vuorovaikutuspeli`); OpenShift pulls them |
| Environments | **Staging** and **Production**, each with its **own separate Secret** |

Two points that matter for this procedure:

- **The password is not baked into the Docker image.** It is injected at runtime from the Secret. Changing the password therefore does **not** require running the GitHub Actions workflow.
- **Environment variables are read once, when a pod starts.** Editing the Secret alone changes nothing for already-running pods. You must restart the deployment (Step 4).

For reference, the CI workflow (`main.yaml`) publishes these image tags:

| Tag | Published when |
|---|---|
| `staging` / `server-staging` | push to `main`, or manual run targeting *staging* |
| `latest` / `server-latest` | a release is published, or manual run targeting *production* |
| `<version>` (semver) | a release is published |

---

## 2. Prerequisites

- A **university account** with permission to **edit** the OpenShift project (at minimum the `edit` role, and the ability to update Secrets and restart deployments). Ask the current maintainer or the university IT/OpenShift admin to grant access if you don't have it.
- Network access to the cluster (if the cluster is only reachable from the campus network, connect to the **university VPN** first).
- The [`oc` CLI](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html) installed.
- A local clone of the repository with dependencies installed (so `bcrypt` is available):
  ```bash
  git clone https://github.com/Elioiden-vuorovaikutussuhteet/Elioiden-vuorovaikutuspeli.git
  cd Elioiden-vuorovaikutuspeli
  npm install
  ```
- Node.js, using the version the project specifies (see `.nvmrc`, `package.json` `engines`, or the `Dockerfile`).
- A way to choose and store the new password securely (e.g. a password manager).

Check that you can edit Secrets (after logging in, Step 1):

```bash
oc auth can-i update secrets -n <PROJECT_NAME>
# expected output: yes
```

---

## 3. Environment reference (fill in)

> ⚠️ **Maintainers: fill in this table** so future developers don't have to guess. Do **not** put passwords or hashes here.

| Item | Staging | Production |
|---|---|---|
| OpenShift web console URL | `?` | `?` |
| OpenShift API server URL (for `oc login`) | `https://api.ocp-test-0.k8s.it.helsinki.fi:6443/` | `https://api.ocp-prod-0.k8s.it.helsinki.fi:6443/` |
| Project / namespace | `eliopeli` | `eliopeli` |
| Secret name | `admin-auth` | `admin-auth` |
| Key inside the Secret | `ADMIN_PASSWORD_HASH` | `ADMIN_PASSWORD_HASH` |
| Deployment name(s) using the Secret | `server-staging-dep` | `server-prod-dep` |
| App URL (for testing the login) | `https://eliopeli-staging.ext.ocp-test-0.k8s.it.helsinki.fi/login` | `https://eliopeli-prod.ext.ocp-prod-0.k8s.it.helsinki.fi/login` |

The commands below use shell variables so you can set them once per session. Set them for the environment you are working on:

```bash
export NS="<project-namespace>"        # e.g. the staging or production project
export SECRET="<secret-name>"          # the Secret that holds the hash
export KEY="ADMIN_PASSWORD_HASH"       # the key inside that Secret
export DEPLOY="<deployment-name>"      # the deployment that consumes the Secret
```

> **Note on naming:** the Secret and the key inside it may share the name `ADMIN_PASSWORD_HASH`. To see what's actually there:
> ```bash
> oc -n "$NS" describe secret "$SECRET"      # lists key names (not values)
> ```

---

## 4. Step 1: Log in to OpenShift

1. Open the OpenShift web console URL for the environment (see the table above) and sign in with your university account.
2. Click your username (top right) → **Copy login command** → **Display Token**.
3. Copy the `oc login ...` command and run it in your terminal:
   ```bash
   oc login --token=<token> --server=<api-server-url>
   ```
4. Select the correct project and confirm where you are:
   ```bash
   oc project "$NS"
   oc whoami
   oc whoami --show-server
   ```

> ✅ Always double-check that you're pointing at the **intended environment** before changing anything. Staging and production use different Secrets, and it's easy to mix them up.

---

## 5. Step 2: Generate the new bcrypt hash

Run this from the root of the project (where `node_modules/bcrypt` exists). The commands read the password from a hidden prompt, so it is **not** saved in shell history or visible in the process list.

```bash
read -s -p "New admin password: " NEW_PW; echo
NEW_HASH=$(NEW_PW="$NEW_PW" node -e "require('bcrypt').hash(process.env.NEW_PW, 12).then(h => console.log(h))")
unset NEW_PW
echo "$NEW_HASH"
```

> **Cost factor (`12` above):** use the same number of salt rounds as the app's existing code/hash if it differs. You can read it from the current hash: in `$2b$12$...` the `12` is the cost. Higher is slower and stronger; 10–12 is typical.

### Sanity-check the hash

```bash
echo "${#NEW_HASH}"     # should print 60
echo "${NEW_HASH:0:7}"  # should print something like $2b$12$
```

### Optionally verify that the hash matches your password

```bash
read -s -p "Re-enter password to verify: " CHECK_PW; echo
CHECK_PW="$CHECK_PW" HASH="$NEW_HASH" node -e "
require('bcrypt').compare(process.env.CHECK_PW, process.env.HASH).then(ok => console.log(ok ? 'MATCH' : 'NO MATCH'))
"
unset CHECK_PW
```

### ⚠️ Gotchas with bcrypt hashes

A bcrypt hash looks like `$2b$12$abcdef...` and contains **`$` characters**, which shells, YAML, and `docker-compose` can treat as variable references.

- In a shell, **never** put a hash in double quotes by hand. Use **single quotes** (`'...'`) or, as in this guide, keep it in a variable and reference it as `"$NEW_HASH"` (the value is not re-expanded).
- If the hash ends up shorter than 60 characters, `$` expansion has probably mangled it. Start over.

### If `require('bcrypt')` fails

Native module problems (e.g. `Cannot find module`, or build errors after `npm install`) are common with `bcrypt`. Options:

1. Make sure you ran `npm install` in the project root and are running the command from that directory.
2. Use the same Node.js version as the project.
3. Generate the hash in a container with the project's Node version:
   ```bash
   docker run --rm -it -v "$PWD":/app -w /app node:<version> sh -c '
     npm ci --omit=dev >/dev/null 2>&1
     read -s -p "New admin password: " P; echo
     NEW_PW="$P" node -e "require(\"bcrypt\").hash(process.env.NEW_PW, 12).then(console.log)"
   '
   ```

---

## 6. Step 3: Update the Secret

**Do staging first**, verify it works (Steps 4–5), and only then repeat everything for production.

### Option A: `oc` CLI (recommended)

This changes only the one key and leaves any other keys in the Secret untouched:

```bash
oc -n "$NS" patch secret "$SECRET" --type merge \
  -p "{\"stringData\":{\"$KEY\":\"$NEW_HASH\"}}"
```

Expected output: `secret/<name> patched`

> `stringData` lets you provide the value in plain text; OpenShift base64-encodes it for you.

### Option B: Web console

1. Open the console → **Workloads → Secrets** (Administrator view) or **Secrets** (Developer view).
2. Select the Secret → **Actions → Edit Secret**.
3. Paste the hash into the `ADMIN_PASSWORD_HASH` value field and **Save**.

The console treats the text literally, so there are no `$` escaping issues. Make sure you don't paste a trailing space or newline.

### Confirm the stored value

```bash
oc -n "$NS" get secret "$SECRET" -o jsonpath="{.data.$KEY}" | base64 -d | wc -c
# expected: 60  (anything else suggests truncation or a stray newline)
```

---

## 7. Step 4: Restart the deployment

Pods only read environment variables when they start, so restart the deployment that uses the Secret:

```bash
oc -n "$NS" rollout restart deployment/"$DEPLOY"
oc -n "$NS" rollout status deployment/"$DEPLOY"
```

If the project uses a `DeploymentConfig` instead of a `Deployment`:

```bash
oc -n "$NS" rollout latest dc/"$DEPLOY"
oc -n "$NS" rollout status dc/"$DEPLOY"
```

> Which deployment? The CI builds **two images** (the main image and the `server` image from `Dockerfile.server`). The Secret is read by whichever component runs the authentication code. Restart that one. If you're unsure, check which deployment references the Secret:
> ```bash
> oc -n "$NS" get deploy -o yaml | grep -B5 -A5 "$SECRET"
> ```

### ⚠️ A restart may also pull a newer image

When pods restart, OpenShift may pull the **current** image for the configured tag again (for example when `imagePullPolicy: Always`, or when the image stream tracks the tag):

- **Staging** tracks the `staging` tags, which are rebuilt on **every push to `main`**. A restart can therefore deploy whatever is newest on `main`.
- **Production** tracks `latest` / `server-latest`, which only change on a published release or a manual production workflow run.

Before restarting production, check that no unexpected release/build has changed `latest` since the last deploy.

---

## 8. Step 5: Verify

1. **Pods are healthy**
   ```bash
   oc -n "$NS" get pods
   oc -n "$NS" logs deploy/"$DEPLOY" --tail=50
   ```
   Look for a successful startup and no crash loops or errors mentioning bcrypt or the env var.

2. **The pod sees the new hash** (prints only the first 7 characters, which is safe):
   ```bash
   oc -n "$NS" exec deploy/"$DEPLOY" -- sh -c 'printenv ADMIN_PASSWORD_HASH | cut -c1-7'
   # e.g. $2b$12$
   ```

3. **Log in** at the app's admin login page with the **new** password. It should succeed.

4. **Confirm the old password no longer works.**

5. Check whether the app keeps long-lived admin sessions or tokens (cookies, JWTs). If it does, an already logged-in admin may stay logged in until the session expires. Log out and back in to test properly.

Once staging passes, repeat Steps 1–5 against **production** (switch `NS`, `SECRET`, `DEPLOY`, and log in to the production project if it's on a different cluster).

---

## 9. Rollback

If something goes wrong and you need the old hash back:

- **Before** changing the Secret, you can back up the current value:
  ```bash
  oc -n "$NS" get secret "$SECRET" -o jsonpath="{.data.$KEY}" | base64 -d > /tmp/old_hash.txt
  chmod 600 /tmp/old_hash.txt
  ```
  Treat this file as sensitive and **delete it** once the change is confirmed good (`shred -u /tmp/old_hash.txt` or `rm`).
- To roll back, set `NEW_HASH=$(cat /tmp/old_hash.txt)` and repeat Steps 3 and 4.
- Alternatively, if you simply made a mistake, generate a fresh hash for a password you know and run Steps 2–4 again. That's always possible since the hash is just a derived value.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Login fails with the new password | Pods not restarted | Run Step 4 and wait for `rollout status` to finish |
| Login fails; stored value isn't 60 chars | `$` was expanded by the shell, or a trailing newline/space was added | Regenerate the hash and use the patch command as written in Step 3 (or the web console) |
| Login fails; hash length is right | Typo when generating, or you generated the hash with a different password than you're typing | Re-run the verification snippet in Step 2 |
| Changed the wrong environment | Wrong `oc project` / variables | Check `oc project`, `oc whoami --show-server`, and your env vars; fix the correct environment |
| `Forbidden` when patching or restarting | Your account lacks the edit role | Ask the maintainer/IT to grant `edit` on the project |
| `oc login` fails or times out | Not on campus network/VPN, or token expired | Connect to the VPN, copy a fresh login command |
| `Error: Cannot find module 'bcrypt'` | Dependencies not installed or wrong directory | Run `npm install` in the repo root; see the container fallback in Step 2 |
| `invalid ELF header` / native module errors | `node_modules` built on another OS/Node version | Delete `node_modules`, re-run `npm install`, or use the Docker fallback |
| Pod `CrashLoopBackOff` after restart | App error unrelated to password (e.g. a newer image pulled) | Check `oc logs`; see the image-pull warning in Step 4; use `oc rollout undo deployment/$DEPLOY` |
| Password reverts after some time | Secret is managed externally (GitOps, a pipeline, a template re-applied) | Find what manages the Secret and update the source of truth there |

---

## 11. Security notes

- **Never** commit the plain-text password or the hash to Git, and never include either in GitHub issues, PRs, chat messages, or screenshots.
- Use a strong, unique password and store it in a password manager.
- Prefer the hidden-prompt commands in this guide over typing the password inline, which would end up in shell history.
- If you accidentally typed a password into a command, clear it from history (`history -d <n>` or edit `~/.bash_history` / `~/.zsh_history`).
- Staging and production should use **different** passwords.
- Rotate the password when a team member with access leaves.
- Remove any temporary files containing the old hash.

---

## 12. Checklist

Copy this into your notes when doing the change:

```
[ ] Have OpenShift access (university account, edit role) for the project
[ ] Repo cloned, `npm install` done, correct Node version
[ ] Logged in with `oc login`; confirmed project + server
[ ] Generated hash (60 chars, starts with $2b$); verified it matches
[ ] (Optional) Backed up the old hash securely
--- STAGING ---
[ ] Patched staging Secret
[ ] Confirmed stored value is 60 chars
[ ] Restarted staging deployment; rollout succeeded
[ ] Logged in with the new password; old password rejected
--- PRODUCTION ---
[ ] Checked that `latest` image hasn't changed unexpectedly
[ ] Patched production Secret
[ ] Confirmed stored value is 60 chars
[ ] Restarted production deployment; rollout succeeded
[ ] Logged in with the new password; old password rejected
[ ] Deleted temporary files / cleared shell history if needed
[ ] Stored new password in the password manager and informed the relevant people
```
