## Downloadable release binaries

Pre-built binaries can be downloaded from the [release page](https://github.com/ttytm/vzit/releases).

- [GNU/Linux](https://github.com/ttytm/vzit/releases/latest/download/vzit-linux-amd64)
- [Windows](https://github.com/ttytm/vzit/releases/latest/download/vzit-windows-amd64.exe)
- [macOS (arm64)](https://github.com/ttytm/vzit/releases/latest/download/vzit-macos-arm64)
- [macOS (amd64)](https://github.com/ttytm/vzit/releases/latest/download/vzit-macos-amd64)

> [!NOTE]
> Move or link the downloaded binary to an executable path for easy usage.
>
> ```sh
> # E.g., a direct download of `vzit` to `~/.local/bin/`
> curl -Lo ~/.local/bin/vzit https://github.com/ttytm/vzit/releases/latest/download/vzit-linux-amd64 && \
> chmod +x ~/.local/bin/vzit
> ```
>
> ```sh
> # Should work
> vzit --version
> ```
