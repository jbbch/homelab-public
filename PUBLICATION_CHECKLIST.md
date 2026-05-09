# Publication Checklist

Run this before making the repository public.

## Must not be present

- [ ] Real domain names.
- [ ] Real public IPs.
- [ ] Real LAN IPs, if you consider them private.
- [ ] Real Tailscale IPs or device names.
- [ ] Passwords, tokens, API keys, cookies, sessions.
- [ ] Private keys, certificates, SSH keys.
- [ ] Real `.env` files.
- [ ] Machine-specific disk serials/by-id names, if you consider them private.
- [ ] Personal names, emails, usernames, or account identifiers.
- [ ] App-generated IDs that could tie the repo to a live account or bot.

## Suggested checks

```bash
# Secret-ish terms
rg -n --hidden --glob '!.git/**' -i 'password|passwd|token|secret|apikey|api[_-]?key|private[_-]?key|client[_-]?secret|cookie|session|bearer|ssh-rsa|BEGIN (RSA|OPENSSH|PRIVATE)' .

# Real environment indicators; update patterns for your environment before publishing
rg -n --hidden --glob '!.git/**' '192\.168\.|10\.0\.0\.|100\.[0-9]+\.[0-9]+\.[0-9]+|your-real-domain\.com|your-name|your-username' .

# If installed
gitleaks detect --source . --redact
```

## Git history

If this repo was derived from a private operational repo, do **not** publish the original git history. Create a fresh repository or an orphan branch containing only reviewed files.

Safe pattern:

```bash
mkdir homelab-public
cp -R reviewed-files/* homelab-public/
cd homelab-public
git init
git add .
git commit -m 'Initial public homelab blueprint'
```
