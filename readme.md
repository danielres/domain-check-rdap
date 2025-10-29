
# Dan's check-domain


You’re hunting for a great domain, fabulous!

So you open a few “domain availability” sites and type your perfect name into a big shiny search box… 

But **hold on**: those sites can log your queries, and names sometimes get registered right after you search them.

`check-domain` keeps your brainstorming private by talking directly to RDAP (the registry protocol). No registrar search boxes, no trackers. If RDAP returns 404, the name is AVAILABLE. Simple.

---

## Why use this instead of online tools?

* Privacy first: no accounts, cookies, or marketing pixels, only HTTPS requests to RDAP.
* Lower front-running risk: your ideas do not pass through registrar funnels while you are still deciding.
* Source of truth: RDAP is the canonical registry data. 404 means “not registered.”
* Batch-friendly: feed multiple names, bare names auto-expand across many TLDs.

---

## Features

* Accepts full domains (`foo.net`) or bare names (`foo`).
* Bare names expand across a configurable TLD list (for example `com,net,org,io,dev,app,ai,...`).
* Multiple inputs in one run: `check-domain foo bar baz.net`.
* Clear statuses: `AVAILABLE`, `TAKEN`, or `UNKNOWN (HTTP …)`.
* `--quiet` mode for scripting.

---

## Requirements

* `curl`
* Bash 4 or newer (for lowercase expansion `${var,,}`).
  macOS ships with Bash 3.2 by default. Install a newer Bash (for example `brew install bash`) or replace the lowercase line with `tr`.

---

## Installation

Pick one option:

### Option A: Project-local (no PATH changes)

Keep the script in your current directory and run it as `./domain-check`.

```bash
curl -fsSL "https://raw.githubusercontent.com/danielres/domain-check-rdap/refs/heads/main/src/domain-check" -o domain-check
chmod +x domain-check

# usage:
./domain-check example.com
```

### Option B: User-wide in `~/bin` (common per-account location)

```bash
mkdir -p "$HOME/bin"
curl -fsSL "https://raw.githubusercontent.com/danielres/domain-check-rdap/refs/heads/main/src/domain-check" -o "$HOME/bin/domain-check"
chmod +x "$HOME/bin/domain-check"

# Ensure ~/bin is on your PATH (pick your shell):
# bash:
echo 'export PATH="$HOME/bin:$PATH"' >> "$HOME/.bashrc"
# zsh:
echo 'export PATH="$HOME/bin:$PATH"' >> "$HOME/.zshrc"

# open a new shell, then:
domain-check example.com
```

### Option C: System-wide in `/usr/local/bin` (needs sudo)

```bash
sudo curl -fsSL "https://raw.githubusercontent.com/danielres/domain-check-rdap/refs/heads/main/src/domain-check" -o /usr/local/bin/domain-check
sudo chmod +x /usr/local/bin/domain-check

# usage:
domain-check example.com
```

### Option D: Clone the repo (track updates or contribute)

```bash
git clone https://github.com/danielres/domain-check-rdap.git
cd domain-check-rdap/src
chmod +x domain-check

# optional symlink into a directory on your PATH
mkdir -p "$HOME/bin"
ln -sf "$(pwd)/domain-check" "$HOME/bin/domain-check"
```

---

## Usage

### Check a single full domain

```bash
domain-check example.net
# => example.net => AVAILABLE | TAKEN | UNKNOWN (HTTP …)
```

### Check a bare name across default TLDs

```bash
domain-check example
```

### Check multiple names or domains at once

```bash
domain-check applepie example.org mango
# applepie and mango expand over TLDs, example.org is checked as-is
```

### Custom TLD set

```bash
domain-check mybrand --tlds com,net,org,dev,app,ai
```

### Quiet mode (just results)

```bash
domain-check startup --quiet
```

---

## How it works

* Uses RDAP (the official registry protocol): `https://rdap.org/domain/<domain>`.
* Interprets HTTP status:

  * `404` -> AVAILABLE (unregistered)
  * `200` -> TAKEN (registered)
  * anything else -> `UNKNOWN (HTTP …)` for transparency
* Inputs without a dot are expanded across your TLD list and checked one by one.

---

## Notes and limitations

* Premium or reserved names: RDAP may show them as TAKEN (200) though purchasable at special pricing. Confirm at a registrar when ready.
* ccTLD quirks: some country TLDs have partial RDAP or WHOIS coverage. You will see `UNKNOWN` when ambiguous.
* Race conditions: availability can change at any moment. Register immediately once you decide.
* No pricing: this tool focuses on availability truth, not price comparison.

---

## Tips

* Filter for wins:

  ```bash
  domain-check mybrand yourbrand herobrand | grep 'AVAILABLE'
  ```
* Keep your TLD list short while brainstorming for speed, expand later.
* For extra privacy, use a private shell session or disable shell history.

---

## Uninstall

```bash
# If installed locally:
rm -f ./domain-check

# If installed user-wide:
rm -f "$HOME/bin/domain-check"

# If installed system-wide:
sudo rm -f /usr/local/bin/domain-check
```

---

## License

MIT. Use at your own risk.
