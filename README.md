# wordforge

`wordforge` combines the three tools into one workflow:

1. `crwl` renders a URL and extracts words.
2. `lapip` selects the most frequent words.
3. `crack` creates two-word password combinations.

## Before you start

- Only crawl websites and generate password lists for systems and data you own
  or are explicitly authorized to test.
- Each run leaves `words.txt`, `top.txt`, and the final list in the current
  directory. They can contain personal details from the crawled page. Keep them
  out of Git and delete all three when finished.

## Requirements

- Go 1.22 or newer when building from source
- `crwl`, `lapip`, and `crack` installed and available on `PATH` (does automatically install if not present)
- Chromium or Google Chrome for `crwl`

## Install

Linux and macOS:

```sh
curl -fsSL https://get.eshayat.com/wordforge/scripts/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://get.eshayat.com/wordforge/scripts/install.ps1 | iex
```

The binary is installed to `~/.local/bin/wordforge` on Linux and macOS, or
`$HOME\.local\bin\wordforge.exe` on Windows.

The installer asks whether `crwl`, `lapip`, and `crack` should be installed too.
Answer `n` to skip them; they can also be built locally and placed on `PATH`.

## Usage

Build the three tools and place `crwl`, `lapip`, and `crack` on your `PATH`,
then run:

```sh
go build -o wordforge .
./wordforge -u example.com -t 20 -o passwords.txt
```

The final file contains one generated password per line. The intermediate
`words.txt` and `top.txt` files are written to the current working directory.

The intermediate files are intentionally kept so the extracted and selected
wordlists can be inspected or reused.

## Flags

```text
-u URL       target URL (required)
-t N         number of words passed to crack (default 10)
-o FILE      final output file (default passwords.txt)
```

## Build From Source

```sh
git clone https://get.eshayat.com/wordforge.git
cd wordforge
go build -o wordforge .
```

## Uninstall

Linux and macOS:

```sh
curl -fsSL https://get.eshayat.com/wordforge/scripts/uninstall.sh | sh
```

Windows PowerShell:

```powershell
irm https://get.eshayat.com/wordforge/scripts/uninstall.ps1 | iex
```
