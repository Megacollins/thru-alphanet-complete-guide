# Thru Alphanet: Zero to Deployed — The Complete Guide

Go from a blank machine (even Windows) to a funded on-chain account, a deployed smart contract written in C, your own token, and an on-chain domain — on **Thru**, the language-agnostic Layer-1 by Unto Labs.

Every command below was run on a real machine, in this exact order, and the mistakes I hit along the way are documented so you don't repeat them.

> Based on [mztacat's original guide](https://github.com/mztacat/Getting-started-with-Thru-Create-onchain-account) — full credit for the original walkthrough. This version adds Windows/WSL2 setup, the missing intermediate steps, and troubleshooting from an actual run.

**What you'll need:**

- Windows 10/11, macOS, or Linux (Windows users: WSL2, covered in Part 0)
- ~3 GB free disk space (the RISC-V toolchain is ~1.1 GB)
- ~1 hour, mostly waiting on downloads

**What it costs:** nothing. Alphanet is Thru's testnet — tokens come from a free faucet and have no monetary value.

---

## Part 0 — Windows only: install WSL2

Thru's tooling needs a Linux environment. On Windows, that's WSL2. Open **PowerShell** and run:

```powershell
wsl --install -d Ubuntu-24.04
```

When it finishes, a Ubuntu window opens and asks you to create a Unix user.

> **⚠️ Gotcha #1:** it will ask for a username, then a **password — and nothing appears on screen while you type the password.** Not even asterisks. That's normal Linux behavior; it *is* registering your keystrokes. Type it, press Enter, retype to confirm.
>
> Remember this password — you'll need it for every `sudo` command below.

You're in the right place when your prompt looks like `you@MACHINE:~$`. **Everything from here on runs in the Ubuntu terminal, not PowerShell.**

> **⚠️ Gotcha #2: coming back later.** If you close the terminal and return, do **not** run `wsl --install` again (you'll get `ERROR_ALREADY_EXISTS`), and don't type `sudo apt ...` into PowerShell (you'll get `The token '&&' is not a valid statement separator` or `sudo: command not found`). Just open PowerShell and run:
>
> ```powershell
> wsl
> ```
>
> The prompt changes to `you@MACHINE:~$` — now you're back in Ubuntu, where all the Linux commands work.

Mac/Linux users: skip straight to Part 1 in your normal terminal.

---

## Part 1 — System dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nodejs npm curl tar jq openssl make build-essential
```

---

## Part 2 — Node.js (via NVM) and the Thru CLI

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/HEAD/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm alias default node
nvm use node
```

Then install the CLI — one npm package does everything on Thru:

```bash
npm install -g thru
thru --version
```

If `thru --version` prints a version number, you're set.

---

## Part 3 — Create your account and get funded

Three commands. This is the part that makes Thru's onboarding genuinely pleasant — no forms, no Discord faucet begging.

```bash
thru --json account create default
```

This generates a keypair named `default`, creates the account on-chain, and prints your **public key** (starts with `ta...`). Copy it somewhere — you'll use it in Parts 5 and 6.

Now pull 10,000 free testnet tokens from the faucet (10,000 is the max per transaction; run it again if you ever need more):

```bash
thru --json faucet withdraw default 10000
```

And check your balance:

```bash
thru --json getbalance default
```

> **⚠️ Gotcha #3:** the original guide shows `getbalance "YOUR_PUBLIC_KEY"` — if you paste that literally you'll get `Invalid input 'YOUR_PUBLIC_KEY': not a valid public key`. The fix is easy: the command accepts the key **name** too, so just use `default` as shown above.

You now have a funded on-chain account. If that's all you wanted, you can stop here — Parts 4–6 are the fun stuff.

---

## Part 4 — Write and deploy a smart contract in C

Thru programs compile to RISC-V, not EVM bytecode — that's how it supports ordinary languages like C.

Install the toolchain and C SDK (this is the ~1.1 GB download — give it a few minutes):

```bash
thru dev toolchain install
thru dev sdk install c
```

Scaffold a project, build it, and deploy:

```bash
mkdir -p ~/thru-projects
thru dev init c my-first-thru-program --path ~/thru-projects
cd ~/thru-projects/my-first-thru-program
make -j
thru uploader upload default build/thruvm/bin/my_first_thru_program_c.bin
```

A successful upload ends with `Status: success` and `Upload completed successfully`, plus a **Meta Account** address — that's your program, live on-chain.

> **Note:** the uploader is resumable. If it's interrupted or you run it twice, it detects the existing upload, verifies the hash, and finalizes without re-sending — you may see `Total Transactions: 0`, which is fine.

> **If `make -j` fails** with missing-library errors: `sudo apt install -y libc6 libstdc++6 zlib1g libgcc-s1` and retry.

---

## Part 5 — Mint your own token

This is where the original guide gets compressed and people get lost, so here's the **full** flow. Run it in one terminal session — later commands use variables set by earlier ones.

First set your public key (from Part 3 — or run `thru --json keys list` to see it again):

```bash
YOUR_PUBKEY="PASTE_YOUR_ta..._KEY_HERE"
```

> **⚠️ Don't run that line as-is** — replace everything between the quotes with your actual `ta...` address from Part 3 first. If you forget, the next command fails with `Address must be ta... address (46 chars) ... got 25 characters` and `MINT` ends up `null`. Confirm before continuing: `echo $YOUR_PUBKEY` should print your real address.

**1. Create the mint** (the token itself — swap `CAT` for your own ticker):

```bash
MINT_SEED=$(openssl rand -hex 32)

thru --json token initialize-mint \
  $YOUR_PUBKEY \
  CAT \
  $MINT_SEED \
  --decimals 6 \
  | tee /tmp/mint.json

MINT=$(jq -r '.token_initialize_mint.mint_account' /tmp/mint.json)
echo "MINT=$MINT"
```

**2. Create a token account** (on Thru, like Solana, tokens live in a separate account from your wallet):

```bash
ACCT_SEED=$(openssl rand -hex 32)

thru --json token initialize-account \
  $MINT \
  $YOUR_PUBKEY \
  $ACCT_SEED \
  | tee /tmp/acct.json

TOKEN_ACCT=$(jq -r '.token_initialize_account.token_account' /tmp/acct.json)
echo "TOKEN_ACCT=$TOKEN_ACCT"
```

**3. Mint the supply.** The amount is in base units: with 6 decimals, `1000000000` = 1,000 whole tokens:

```bash
thru --json token mint-to \
  $MINT \
  $TOKEN_ACCT \
  $YOUR_PUBKEY \
  1000000000
```

**4. Verify:**

```bash
thru --json getaccountinfo $TOKEN_ACCT
```

---

## Part 6 — Register an on-chain domain

Thru has a built-in name service with DNS-like records. You'll create a **root** (like owning a TLD), register a **subdomain** under it, and attach records.

**1. Create a unique root** (the suffix keeps the name from colliding with someone else's):

```bash
ROOT_NAME="myroot$(date +%s | tail -c 5)"
echo "ROOT_NAME=$ROOT_NAME"

thru --json nameservice init-root $ROOT_NAME | tee /tmp/root.json
ROOT_REGISTRAR=$(jq -r '.nameservice_init_root.registrar_account' /tmp/root.json)
```

**2. Register a subdomain** (swap `alice` for anything you like):

```bash
thru --json nameservice register-subdomain alice $ROOT_REGISTRAR | tee /tmp/subdomain.json
DOMAIN_ACCT=$(jq -r '.nameservice_register_subdomain.domain_account' /tmp/subdomain.json)
```

**3. Attach records** — key/value pairs, like DNS records. Point one at your account, add a URL, whatever you want:

```bash
thru --json nameservice append-record $DOMAIN_ACCT thru.pubkey "$YOUR_PUBKEY"
thru --json nameservice append-record $DOMAIN_ACCT url "https://yoursite.xyz"
```

**4. Resolve it** — the payoff:

```bash
thru --json nameservice list-records $DOMAIN_ACCT
```

Your full domain reads as `alice.<your root name>`, owned by your key, resolvable on-chain. You can register more subdomains under your root anytime with the same `register-subdomain` command.

---

## Part 7 — Back up before you close the terminal

Two kinds of data matter:

- **Your private key** — the only thing that can't be regenerated. It's stored **in plaintext** at `~/.thru/cli/config.yaml`. Fine for testnet; treat it like a password anyway.
- **Your addresses** (mint, token account, domain) — recoverable but painful to dig up. The `/tmp/*.json` files above **vanish on reboot**, so save them now.

One command collects everything (Windows/WSL users: this writes to your Windows user folder, which survives even if you reinstall WSL):

```bash
WINUSER=$(cmd.exe /c echo %USERNAME% 2>/dev/null | tr -d '\r')

{ echo "== PRIVATE KEY CONFIG =="; cat ~/.thru/cli/config.yaml
  echo; echo "== ADDRESSES =="
  echo "MINT=$MINT"
  echo "TOKEN_ACCT=$TOKEN_ACCT"
  echo "ROOT_REGISTRAR=$ROOT_REGISTRAR"
  echo "DOMAIN_ACCT=$DOMAIN_ACCT"
} > /mnt/c/Users/$WINUSER/thru-alphanet-backup.txt
```

(Mac/Linux: change the output path to `~/thru-alphanet-backup.txt`.)

> **⚠️ Gotcha #4:** don't write this file to your Desktop or Documents. On many Windows machines those folders are redirected into OneDrive — the path `/mnt/c/Users/<you>/Desktop` may not even exist (you'll get `No such file or directory`), and if it does, you'd be syncing a private key to the cloud. The user folder root used above is local and always exists.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Password prompt in WSL shows nothing while typing | Normal. Keep typing, press Enter. |
| `The token '&&' is not a valid statement separator` / `sudo: command not found` | You're in PowerShell, not Ubuntu. Run `wsl` first, then retry the command inside Ubuntu. |
| `wsl --install` says `ERROR_ALREADY_EXISTS` | WSL is already installed. Just run `wsl` to enter it. |
| `Invalid input 'YOUR_PUBLIC_KEY': not a valid public key` | You pasted the placeholder. Use `default` (the key name) or your real `ta...` key. |
| `make -j` fails with missing libraries | `sudo apt install -y libc6 libstdc++6 zlib1g libgcc-s1` |
| `Address must be ta... address (46 chars) ... got 25 characters` / `MINT=null` | You left the `PASTE_YOUR_ta..._KEY_HERE` placeholder in `YOUR_PUBKEY`. Set it to your real `ta...` address and re-run from the `initialize-mint` step. |
| Upload fails with insufficient balance | `thru --json faucet withdraw default 10000` and retry. |
| Upload says `Total Transactions: 0` | Not an error — it resumed a previous upload and finalized it. |
| Variables like `$MINT` are empty | You opened a new terminal. Re-extract them: `MINT=$(jq -r '.token_initialize_mint.mint_account' /tmp/mint.json)` — or re-run the step if `/tmp` was cleared by a reboot. |
| `thru: command not found` in a new terminal | Run `source ~/.bashrc` (NVM needs to load first). |

---

## What you end up with

- ✅ A funded Thru Alphanet account (10,000 testnet tokens)
- ✅ A C program compiled to RISC-V and deployed on-chain
- ✅ Your own fungible token with minted supply
- ✅ An on-chain domain with resolvable records

Not bad for an hour and zero dollars.

*Original guide by [@mztacat](https://github.com/mztacat). Thru is built by Unto Labs; Alphanet is a testnet — nothing here has monetary value, and mainnet details may differ.*
