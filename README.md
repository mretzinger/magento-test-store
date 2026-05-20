# Magento AI Starter — Hyvä

A starter for building on [Magento® Open Source](https://www.magento-opensource.com/)
with the [Hyvä](https://www.hyva.io/) frontend, pre-wired for
[GitHub Codespaces](https://github.com/features/codespaces),
[GitHub Actions](https://github.com/features/actions), and
[Claude Code](https://claude.com/claude-code).

> **Starter kit, not a production store.** This is a learning and
> prototyping baseline. Going to production needs hosting, SSL,
> payments, performance tuning, and a security review. You can grow
> this into a real store — just not on day one.

---

## Quickstart

Click **Code → Codespaces → Create codespace on main**. Wait for the
devcontainer to build, then continue in the Codespace terminal.

![Create a codespace from the repo's Code menu](https://magento2-ai-starter.graycore.io/assets/00-create-codespace.webp)

### 1. Get your Hyvä access

We do this before launching Claude so your credentials never pass
through an AI prompt — they go straight from Hyvä's dashboard into
your Codespace shell.

#### a. Create a free Hyvä account

[Sign up at hyva.io →](https://www.hyva.io/customer/account/create/) —
the default theme is free, you just need an account.

![Hyvä signup](https://magento2-ai-starter.graycore.io/assets/01-hyva-signup.webp)

#### b. Paste your composer credentials into the terminal

Hyvä's account dashboard shows you two `composer config` commands.
Paste both **directly into the terminal**, then run `composer install`:

```bash
composer config --auth http-basic.hyva-themes.repo.packagist.com YOUR_USER YOUR_TOKEN
composer config repositories.private-packagist composer https://hyva-themes.repo.packagist.com/YOUR_HASH/
composer install
```

![Composer commands from Hyvä dashboard](https://magento2-ai-starter.graycore.io/assets/02-hyva-composer-commands.webp)

### 2. Launch Claude

```bash
claude
```

This launches [Claude Code](https://claude.com/claude-code) inside the
Codespace — your terminal coding partner for the rest of this guide.

The first launch will print a one-time login link. Open it in your
browser, sign in to your Anthropic account, then paste the verification
code Claude shows you back into the terminal.

> **Prefer not to log in every time?** Add an
> [`ANTHROPIC_API_KEY`](https://console.anthropic.com/settings/keys)
> Codespaces secret (same place you'll add `COMPOSER_AUTH` below — see
> [Persist your Hyvä credentials across Codespaces](#persist-your-hyvä-credentials-across-codespaces)).
> Claude picks it up from the environment automatically.

Everything below happens by typing requests at the `claude` prompt.

### 3. Install Magento

Ask Claude:

> Install Magento.

Claude runs `.devcontainer/magento2-devcontainer/bin/setup-install.sh`,
which brings up MySQL / Redis / Elasticsearch and runs
`bin/magento setup:install`. ~5 minutes the first time.

> **Prefer the manual command?**
>
> ```bash
> .devcontainer/magento2-devcontainer/bin/setup-install.sh | bash
> ```

### 4. See the storefront

When the install finishes, Codespaces forwards the store port. Click
the **Open in Browser** toast, or use the **PORTS** tab.

![Codespaces port-forward toast](https://magento2-ai-starter.graycore.io/assets/03-port-forward.webp)

### 5. Switch to the Hyvä theme

Ask Claude:

> Switch the storefront theme to Hyvä.

Claude flips the theme to `Hyva/default` and clears caches. Refresh
your storefront — you're now on Hyvä.

![Storefront rendered with Hyvä](https://magento2-ai-starter.graycore.io/assets/04-hyva-storefront.webp)

> **Prefer the manual commands?**
>
> ```bash
> bin/magento config:set --lock-config design/theme/theme_id Hyva/default
> bin/magento cache:clean
> ```
>
> `--lock-config` writes the change to `app/etc/config.php` (instead of
> the `core_config_data` database table) so the theme choice lives in
> code and gets committed alongside your store.

### 6. Save a checkpoint

Before you ask Claude to change anything else, save a snapshot of where
things are right now. Think of it like saving in a video game: you can
come back to this exact state later, and you'll be able to see exactly
what Claude changed next.

At the `claude` prompt, just ask:

> Save a checkpoint of what we have so far.

Claude will gather everything you've done, pick a sensible label, and
write it down. That's it — you're safe to experiment.

> **Prefer to do it yourself?** The two terminal commands Claude runs
> under the hood are:
>
> ```bash
> git add -A
> git commit -m "chore: install Magento + switch to Hyvä"
> ```
>
> The `chore:` / `feat:` / `fix:` labels are
> [Conventional Commits](https://www.conventionalcommits.org/). This
> starter ships with
> [release-please](https://github.com/googleapis/release-please), which
> reads those labels and proposes a versioned release whenever you push.
> `chore:` and `docs:` are no-ops; `feat:` triggers a minor bump; `fix:`
> a patch bump.

### 7. Make a change with Claude

Still at the `claude` prompt, ask:

> Put an animating duck on the homepage.

Claude will pick the right Hyvä template, drop in the markup + a small
CSS keyframe animation, and clear caches. Refresh the storefront — your
duck is waddling.

Happy with it? Ask Claude to save and share:

> Save this and push it to GitHub.

Claude commits the change with a label that describes what just
happened, then uploads it so your team — and the automation in this
repo — can see it.

> **Prefer the manual version?**
>
> ```bash
> git add -A
> git commit -m "feat: add animating duck to homepage"
> git push
> ```

### 8. Visit the admin panel

The storefront is the customer-facing side. The **admin panel** is
where you manage products, content, and store settings.

Append `/admin` to the same forwarded URL and sign in with the
devcontainer's default credentials:

| Field    | Value                          |
| -------- | ------------------------------ |
| URL      | `<your-codespace-url>/admin`   |
| Username | `admin`                        |
| Password | `admin123`                     |

> **These are dev defaults, not production credentials.** They're set
> by `setup-install.sh` so you can get into the admin without ceremony.
> Before pointing this at a real domain, rotate the password and
> randomise the admin URL.

### 9. Watch outbound email with Mailpit

Magento sends transactional email — order confirmations, password
resets, invoices, customer signups. In this starter, those messages
are caught by [Mailpit](https://mailpit.axllent.org/) (running inside
the devcontainer) instead of going to a real inbox. You can develop
and tweak transactional emails without spamming anyone.

Codespaces forwards Mailpit's web UI on port `8025`. Open the
**PORTS** tab, find the `8025` row, and click the globe icon to open
the inbox.

![Mailpit inbox in the Codespace](https://magento2-ai-starter.graycore.io/assets/06-mailpit.webp)

Try it from the admin panel:

- Create a new customer (System → Permissions → All Users, or via the
  storefront signup), or
- Click "Forgot your password?" on the admin login.

The message lands in Mailpit within a second or two — you'll see the
HTML body, headers, and source, exactly as Magento sent it.

---

## Configure once

### Persist your Hyvä credentials across Codespaces

Skip step 1b on every new Codespace by storing your auth as a secret:

1. Repo → **Settings** → **Secrets and variables** → **Codespaces**
2. Add a secret named `COMPOSER_AUTH` containing the JSON that Hyvä's
   dashboard generates, e.g.:
   ```json
   {
     "http-basic": {
       "hyva-themes.repo.packagist.com": { "username": "YOUR_USER", "password": "YOUR_TOKEN" }
     }
   }
   ```
3. New Codespaces expose it as the `$COMPOSER_AUTH` environment
   variable, which composer reads natively — no extra setup.

![Adding a Codespaces secret](https://magento2-ai-starter.graycore.io/assets/05-codespaces-secret.webp)

---

## What's in here

- **[Magento Open Source](https://www.magento-opensource.com/)** (latest GA) —
  installed at the repo root via `composer create-project` against the
  [Mage-OS mirror](https://mirror.mage-os.org/).
- **[Hyvä default theme](https://www.hyva.io/)** —
  [`hyva-themes/magento2-default-theme`](https://hyva-themes.repo.packagist.com/).
- **[Devcontainer](https://github.com/graycoreio/magento2-devcontainer)** —
  VS Code / [Codespaces](https://github.com/features/codespaces) config.
- **[Pre-fabricated CI](https://github.com/graycoreio/github-actions-magento2/blob/main/docs/workflows/check-store.md)** —
  `.github/workflows/check-store.yml` runs unit tests, coding standard,
  and a smoke test on every push and pull request.
- **[release-please](https://github.com/googleapis/release-please)** —
  cuts versioned releases from your conventional-commit history.
- **[Dependabot](https://docs.github.com/en/code-security/dependabot)** —
  keeps [composer](https://getcomposer.org/) and
  [GitHub Actions](https://github.com/features/actions) dependencies fresh.

---

Magento® is a registered trademark of Adobe Inc. This project is not
affiliated with or endorsed by Adobe.
