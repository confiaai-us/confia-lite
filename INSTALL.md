# Installing CONFIA Lite

CONFIA Lite runs entirely on your own Mac. Setup needs an internet connection; after that, nothing does.

**Allow 20–30 minutes.** Most of that is downloading a 5.4 GB language model.

---

## Before you start

**You need:**

- A Mac with Apple Silicon (M1 or later). Intel Macs are untested.
- macOS 14 or later.
- About 25 GB of free disk space.
- 16 GB of memory recommended. 8 GB works.

**You do not need to be an administrator.** A standard account works — the installer checks and adjusts what it asks of you.

The installer checks all of this before it changes anything, and stops with a clear message if something is wrong.

---

## 1. Install the two dependencies

CONFIA needs [Homebrew](https://brew.sh) and [Ollama](https://ollama.com). Both ask for your password.

If you already have them, skip to step 2.

**Homebrew** — paste this into Terminal (Spotlight ⌘-Space, type "Terminal"):

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Ollama** — download from [ollama.com](https://ollama.com) and open it once so it's running.

You'll also need Apple's Command Line Tools. If you don't have them, macOS will offer to install them the first time it needs them — accept.

---

## 2. Download and check CONFIA

Download the `.tar.gz` file and its `.sha256` from the [Releases page](../../releases).

In Terminal, go to where they landed and verify the download:

```
cd ~/Downloads
```
```
shasum -a 256 -c confia-lite-7.2.0-*.tar.gz.sha256
```

It should print `OK`. If it doesn't, the download is damaged — fetch it again rather than continuing.

---

## 3. Unpack and install

```
tar -xzf confia-lite-7.2.0-*.tar.gz
```
```
cd confia-lite-7.2.0
```
```
./install_lite.sh
```

The installer works through its steps and ticks each one off. It stops at the first failure and tells you what went wrong and what to do.

**Early on it will stop and ask you something.** macOS attaches a flag to every file downloaded from the internet, and that flag was copied onto everything you just unpacked. CONFIA isn't signed by Apple yet, so macOS can't verify it and won't load CONFIA's compiled parts while the flag is there.

The installer explains this, tells you exactly which folder it will clear, and waits for you to press Return. It touches only the files you just chose to install, changes no macOS setting, and leaves every other file on your Mac alone. If you'd rather not, Ctrl-C stops the install and nothing has been changed.

Apple signing is coming — it removes this step and the certificate warning below. It isn't in this preview.

**What it does:** checks your Mac · clears the download flag, with your say-so · installs four Homebrew packages · installs the bundled ffmpeg · downloads the language model (the long part) · builds its Python environment · installs the speech and search models from the archive · creates an HTTPS certificate · adds CONFIA Lite to your Dock.

**It's safe to run again.** If it stops partway — a dropped connection during the model download, say — run the same command and it picks up where it left off.

---

## 4. Start CONFIA

Click **CONFIA Lite** in your Dock. It opens `https://localhost:8000` when it's ready.

Accept the licence, then create your account. It's the only account on this installation and it's the administrator.

---

## 5. The certificate warning

Your browser will say **"Not Secure"** or warn that the connection isn't private.

**That's expected, and continuing is safe.** The certificate was created on your own Mac by the installer a few minutes ago, for CONFIA alone. Nothing leaves your machine either way.

To stop the warning, run the command the installer printed at the end. It looks like this, with your own path:

```
security add-trusted-cert -r trustRoot -k ~/Library/Keychains/login.keychain-db "/Users/YOURNAME/confia-lite-7.2.0/backend/certs/cert.pem"
```

Quit your browser completely and reopen it afterwards.

---

## Using CONFIA from your phone or tablet

CONFIA serves your own devices on your home wifi. On the same network, open:

```
https://YOUR-MAC-NAME.local:8000
```

Your Mac's name is in System Settings → General → About. Sign in with the same account.

You'll see the certificate warning there too. Continue through it.

---

## Stopping CONFIA

Three ways, all equivalent:

- **Quit CONFIA** in the menu under your name, top right of the app.
- **Quit** in the CONFIA Lite Dock icon's menu.
- In Terminal: `~/confia-lite-7.2.0/CONFIA_Lite.sh --stop`

Ollama keeps running afterwards — it's a separate program. Quit it from its menu bar icon, or add `--with-ollama` to the command above.

---

## Optional extras

Neither is installed by default, and CONFIA works fully without them. When you first try one, CONFIA shows you the exact command.

**Image generation** — about 77 MB of packages plus a 13.9 GB model. Expect a couple of minutes per image.

**The coding agent** — a 9 GB coding model. We tested smaller ones and they couldn't do the job, so this is the minimum that works.

**Seeing photos you attach** — the vision model, about 4.7 GB:

```
ollama pull llava:7b
```

After any of these, press **Check again** in CONFIA. No restart needed.

---

## If something goes wrong

**The installer stopped with an error.** It names what failed and what to do. Run it again after fixing that — it resumes.

**"Ollama is running, as someone else."** Another user account on this Mac is running Ollama. Log out of that account fully, then run the installer again.

**The model download stopped.** Run the installer again. It resumes from where it stopped.

**CONFIA won't start, or the page won't load.** Something else may be using ports 8000 or 8080. Stop it, or stop any other copy of CONFIA with the `--stop` command above.

**The page fails with `ERR_FAILED` and gives you no way to continue.** This happens when you've installed CONFIA before and trusted its certificate. Each install creates a new certificate, so your browser finds a trusted one that doesn't match what's being served, and refuses outright rather than warning you.

Run the certificate command the installer printed at the end — the one with your own path:

```
security add-trusted-cert -r trustRoot -k ~/Library/Keychains/login.keychain-db "/Users/YOURNAME/confia-lite-7.2.0/backend/certs/cert.pem"
```

Then **quit your browser completely** — Cmd+Q, not just closing the window — and reopen it. Browsers hold on to certificate decisions until they restart.

If you'd rather not deal with certificates at all, `http://localhost:8001` serves the same CONFIA without one. On your own machine talking to itself, nothing is lost by it.

**Anything else** — [open an issue](../../issues/new/choose). Please don't paste private content into a public issue; describe the problem instead.

The installer keeps a log at `~/Library/Logs/CONFIA-Lite/install.log`.

---

## Removing CONFIA

```
~/confia-lite-7.2.0/CONFIA_Lite.sh --stop
```
```
rm -rf ~/confia-lite-7.2.0 ~/Applications/"CONFIA Lite.app" ~/Library/Logs/CONFIA-Lite ~/.confia
```
```
rm -rf ~/.cache/confia_models ~/.cache/whisper
```

That removes CONFIA and everything in it, including your documents and conversations. **There is no undo.**

**If you trusted CONFIA's certificate**, remove it too — otherwise it stays in your keychain after CONFIA is gone. Open **Keychain Access**, search for **CONFIA**, and delete what it finds under the **login** keychain.

**Two things it deliberately leaves:**

`~/CONFIA-Workspace` — the folder the coding agent works in. That's your own code, not CONFIA's, so removing it is your call.

Homebrew, Ollama and the language model — separate programs. Remove those yourself if you want them gone.
