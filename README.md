
# fortinet-login

Login to a Fortinet Authentication portal with this bash script.

## Prerequisites

- `bash`
- `curl`

## Install on Windows & macOS

- **Switch to Linux:** Start your Linux journey at [labex.io/linuxjourney](https://labex.io/linuxjourney), then follow the Linux instructions below.
- **Stay where you are:** Use WSL on Windows (macOS already ships with `bash` and `curl`, so the Linux steps may work as-is).
- **Use a cross-platform alternative:** Try [c2-07/fortinet-auto-login](https://github.com/c2-07/fortinet-auto-login), which also supports session keepalive and Cloudflare WARP WireGuard connectivity.

## Install on Linux

Run this single command (Bash / Zsh):

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/cdhananjay/fortinet-login/master/install)
```

If you use `fish` or plain `sh`:

```sh
curl -fsSL https://raw.githubusercontent.com/cdhananjay/fortinet-login/master/install -o /tmp/fortinet-install && bash /tmp/fortinet-install; rm -f /tmp/fortinet-install
```

Or, if you prefer to inspect it locally first:

```sh
git clone https://github.com/cdhananjay/fortinet-login
cd fortinet-login
./install
```

The installer prompts for the command name you want to use along with your Fortinet portal username and password, then installs the generated script to `~/.local/bin/<command-name>` with owner-only permissions (`700`).

## Usage

![Usage](usage.gif)

```sh
<command-name>
```

The script checks connectivity against `http://connectivitycheck.gstatic.com/generate_204`. If already logged in, it exits immediately; otherwise it authenticates using the saved credentials.

If `~/.local/bin` is not yet in your `PATH`, the installer will warn you and print the line to add to your shell config (e.g. `~/.bashrc` or `~/.zshrc`).


## Uninstall

Remove the installed command:

```sh
rm ~/.local/bin/<command-name>
```

The script is self-contained and writes no config files, so no other cleanup is needed. 
