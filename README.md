# Itergen Systems APT Repository

Official GPG-signed APT repository for Itergen Systems Debian and Ubuntu packages (`amd64` and `arm64`).

## Usage

```sh
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://itergen-systems.github.io/apt/itergen-systems.gpg | sudo tee /usr/share/keyrings/itergen-systems.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/itergen-systems.gpg] https://itergen-systems.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/itergen-systems.list >/dev/null
sudo apt update && sudo apt install rightstamp
```

## Available Packages

- **rightstamp** — Lightweight, IDE-agnostic CLI for managing git-backed copyright headers ([repository](https://github.com/itergen-systems/Rightstamp))

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
