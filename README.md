# DarkPulse Volatility

A Bash forensic-analysis tool for memory dumps and hard-drive images. Volatility walks an evidence file through a fixed analysis pipeline — Binwalk, Foremost and Bulk Extractor — and, when the evidence contains network data, continues into a full Volatility 2.6 memory-forensics pass (profile detection plus process, connection, registry-hive and registry-key plugins). All results are collected into a results folder and zipped when the analysis completes.

## Features

- **Root enforced** — the script checks for root privileges and exits if they are missing.
- **Automatic tool setup** — on first run it downloads the Volatility 2.6 standalone binary and installs `bulk-extractor`, `binwalk` and `foremost` via `apt`.
- **Firmware/file analysis** — runs Binwalk over the evidence file to identify embedded files and file-system signatures.
- **File carving** — runs Foremost to carve recoverable files out of the image into its own output folder.
- **Feature extraction** — runs Bulk Extractor to pull artifacts such as network captures, addresses and other searchable features.
- **Memory forensics** — if a `packets.pcap` is produced, the Volatility stage detects the image profile with `imageinfo` and runs the `pstree`, `connscan`, `pslist`, `hivelist` and `printkey` plugins, saving each plugin's output to a separate file.
- **Packaged results** — all outputs land in `Volatility_Results_Folder` and are compressed into `AnalysisFolder.zip` at the end.

## Requirements

- A Debian-based Linux system (developed on Kali Linux)
- Root privileges — enforced by the script
- `bash`, `wget`, `unzip`, `zip`, `apt-get`
- Internet access on first run (to download Volatility 2.6 standalone)
- Installed automatically when missing: `bulk-extractor`, `binwalk`, `foremost`

## Installation

```bash
git clone https://github.com/Evenchen21/DarkPulse-Volatility.git
cd DarkPulse-Volatility
chmod +x DarkPulse_Volatility.sh
```

## Usage

```bash
sudo ./DarkPulse_Volatility.sh
```

When prompted, enter the full path to the evidence file:

```
[!] Please Enter the Full path to your memory (.mem) / HardDrive file:
/path/to/evidence.mem
```

The tool analyzes the file, saves every tool's output into `Volatility_Results_Folder`, and finishes by creating `AnalysisFolder.zip`.

## How It Works

After the root check, the script asks for the evidence path and derives the file name from it. If the results workspace does not exist yet, it downloads Volatility 2.6 (Linux 64-bit standalone) from the Volatility Foundation and installs the three supporting tools. The analysis stage then runs Binwalk, Foremost and Bulk Extractor over the evidence, each writing to its own named output. If Bulk Extractor produced a `packets.pcap`, the Volatility stage runs: `imageinfo` identifies the memory profile, and the process-tree, connection-scan, process-list, hive-list and print-key plugins are executed against the image with their outputs saved individually. Finally, the results folder is zipped for reporting or archiving.

## ⚠️ Legal & Ethical Use

This tool is intended **only** for authorized security testing, research and education, on systems and networks you own or have explicit written permission to test. Unauthorized use against systems you do not own may be illegal.

**כל הזכויות שמורות ל DarkPulse**
