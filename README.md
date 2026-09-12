
# FORTINET-LOGIN

Login to a Fortinet Authentication portal with this bash script.

## Prerequisites

- `bash`
- `curl`

## Install

```sh
git clone https://github.com/cdhananjay/fortinet-login
cd fortinet-login
chmod +x fortinet-login
```

## Usage

```sh
./fortinet-login
```

or

```sh
bash fortinet-login
```

The script checks connectivity against `http://connectivitycheck.gstatic.com/generate_204`. If already logged in, it exits immediately; otherwise it prompts for your username and password and authenticates.

## Optional: install on your PATH

```sh
mkdir -p ~/.local/bin
cp fortinet-login ~/.local/bin/
```

You can then run `fortinet-login` from anywhere (ensure `~/.local/bin` is in your `PATH`). 

## Uninstall

Remove the copy installed on your PATH (if you ran the optional install):

```sh
rm ~/.local/bin/fortinet-login
```

Then delete the project directory (run this from its parent):

```sh
rm -rf fortinet-login
```

The script is self-contained and writes no config files, so no other cleanup is needed. 