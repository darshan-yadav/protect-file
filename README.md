# protect-file

Password-protect any file. The result is a single `.html` file that the recipient opens in any modern browser, enters the password, and gets the original file back. No software to install, no account, no internet connection.

**Use it in your browser:** https://darshan-yadav.github.io/protect-file/

The page encrypts on your device and uploads nothing. You can save it and use it offline.

## Command line

Download the binary for your system from [Releases](https://github.com/darshan-yadav/protect-file/releases/latest).

| System | File |
| :--- | :--- |
| Windows (64-bit) | `protect-file-windows-x86_64.exe` |
| macOS (Apple Silicon) | `protect-file-macos-arm64` |
| macOS (Intel) | `protect-file-macos-x86_64` |
| Linux (x86-64) | `protect-file-linux-x86_64` |
| Linux (ARM64) | `protect-file-linux-arm64` |

On macOS and Linux, make it executable and put it on your `PATH`:

```bash
chmod +x protect-file-macos-arm64 && sudo mv protect-file-macos-arm64 /usr/local/bin/protect-file
```

The binaries are not code-signed. On macOS, clear the download quarantine flag once:

```bash
xattr -d com.apple.quarantine /usr/local/bin/protect-file
```

On Windows, SmartScreen may ask you to confirm the first run ("More info", then "Run anyway").

Check your download against `SHA256SUMS.txt` in the release:

```bash
shasum -a 256 protect-file-macos-arm64
```

### Protect a file

```bash
protect-file lock report.pdf
```

You are asked for a password twice. It is never taken as a command-line argument, so it does not end up in shell history or the process list. The output is `report.pdf.html`.

| Option | What it does |
| :--- | :--- |
| `-g`, `--generate` | Create a strong random password and print it once |
| `--hide-name` | Keep the original filename encrypted. Output is `protected-file.html` |
| `--hint "TEXT"` | A note shown on the unlock screen. Anyone with the file can read it |
| `-o`, `--output PATH` | Where to write the `.html` file |
| `--password-stdin` | Read the password from standard input, for scripts |
| `-f`, `--force` | Overwrite an existing output file |

### Unlock without a browser

```bash
protect-file unlock report.pdf.html -o ~/Downloads
```

## How it works

- **Cipher:** AES-256-GCM. Any change to the file makes unlocking fail, and nothing is saved.
- **Key:** derived from the password with Argon2id (64 MiB of memory, 3 passes, RFC 9106), with a fresh random 16-byte salt and 12-byte nonce for every file.
- **The unlock page** is fully self-contained: no external scripts, fonts or network calls. A Content Security Policy in the page blocks all network access.
- **Files from the web page and from the CLI are the same format.** Either one opens the other's output.

## What it does not protect against

Read this before you rely on it.

- **Weak passwords.** Anyone who has the `.html` file can try passwords for as long as they like. There is no lockout and there cannot be one. Argon2id makes each guess expensive, but a short or common password will still fall. Use `--generate` or a long passphrase.
- **A modified file.** Someone who can alter the `.html` file before it reaches the recipient could replace the unlock page with one that captures the password. Only open protected files that came from someone you trust, through a channel you trust.
- **A compromised device.** Malware on the sender's or recipient's machine can read the password or the file.
- **Metadata.** The approximate file size, the optional note, and the filename (unless hidden) are readable without the password.
- **Lost passwords.** There is no recovery.

Files up to 50 MB work well everywhere. Larger files may not unlock on phones. 256 MB is the hard limit.

## When you need more

A password-only file has hard limits. None of them can be fixed inside the file, because the file has nothing to check in with.

| You want to | Why this tool cannot do it |
| :--- | :--- |
| Take a file back after sending it | The recipient holds a complete copy and the password |
| Make access expire | Nothing in the file can enforce a date |
| See who opened it, and when | It opens offline, so no record exists anywhere |
| Give different people different rights, such as view only or no forwarding | Anyone with the password gets the whole file |
| Lock out someone who is guessing passwords | Guessing happens on their machine, out of reach |

Controls like these need a policy server that the file contacts before it opens. The category is called enterprise digital rights management (EDRM). If your files need revocation, expiry or an audit trail, that is the kind of product to look for.

## Ask for a feature

Tell me what you need this to do. [Open a feature request](https://github.com/darshan-yadav/protect-file/issues/new?template=feature_request.md) and describe the situation you are in, even if you suspect it is beyond what an offline file can do. Requests like "can I revoke a file?" or "can I see who opened it?" are useful: I will say plainly what this design can and cannot do, and what would.

## License

MIT. See [LICENSE](LICENSE).
