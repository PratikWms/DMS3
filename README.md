# DMS (Frappe app)

Frappe app package name: **`dms`**. Install it on a [Frappe bench](https://github.com/frappe/bench) alongside the Frappe framework.

**Repository:** https://github.com/PratikWms/DMS3  

**Default branch:** `develop` (use this branch when cloning unless you standardize on `main` later).

---

## Prerequisites

Developers need a working Frappe environment before installing this app:

- **Bench** — follow [Frappe installation](https://frappeframework.com/docs/user/en/installation)
- **Python** — match the version required by your Frappe release (see `pyproject.toml`: `requires-python`)
- **MariaDB** (or Postgres, per your Frappe setup), **Redis**, **Node.js** / **yarn** as required by bench

This bench was built with **Frappe v17** (`17.0.0-dev`). Use a compatible Frappe branch when creating a new bench, or align your bench with this app’s Frappe version.

---

## Install on an existing bench

From your bench root (the directory that contains `apps/`, `sites/`, `env/`):

```bash
# HTTPS
bench get-app https://github.com/PratikWms/DMS3.git --branch develop

# Or SSH (if your GitHub SSH key is configured)
# bench get-app git@github.com:PratikWms/DMS3.git --branch develop

bench --site <your-site-name> install-app dms
```

Replace `<your-site-name>` with the site folder name under `sites/`.

---

## First-time publish (maintainers)

If this folder is the Git repo and GitHub already has an initial commit (e.g. LICENSE only), merge remote history once, then push:

```bash
cd apps/dms   # or path to this repo root

git remote add origin https://github.com/PratikWms/DMS3.git
git fetch origin
git merge origin/main --allow-unrelated-histories   # keep GitHub’s LICENSE if present
git push -u origin develop
```

To make **`main`** on GitHub match your code:

```bash
git push -u origin develop:main
```

(GitHub → Settings → General → default branch: set to `main` or `develop` as you prefer.)

**Authentication:** use [SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) or a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for HTTPS.

---

## Contributing

This app uses **pre-commit** for formatting and linting:

```bash
cd apps/dms
pip install pre-commit   # or install via your bench env
pre-commit install
```

Configured tools include **ruff**, **eslint**, **prettier**, and **pyupgrade**.

---

## License

MIT — see `license.txt` and the [repository LICENSE](https://github.com/PratikWms/DMS3/blob/main/LICENSE).
