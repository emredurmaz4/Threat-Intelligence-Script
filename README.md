# ```Threat-Intelligence-Script```


A collection of Bash/Shell scripts designed to automate the collection, querying, and analysis of Threat Intelligence indicators (IP addresses and file hashes) directly from the command line.

## Overview

Security analysts and incident responders frequently need to check suspicious Indicators of Compromise (IoCs) against threat intelligence feeds. **Threat-Intelligence-Script** streamlines this workflow using lightweight shell utilities.

## Repository Structure

* **`collector.sh`**: Gathers and aggregates threat intelligence data and IoC feeds from configured sources.
* **`ip_searcher.sh`**: Queries and checks target IP addresses against collected threat feeds or reputation databases.
* **`hash_searcher.sh`**: Searches and verifies file hashes (e.g., MD5, SHA-1, SHA-256) to identify known malicious artifacts.

## Prerequisites

* A Linux/Unix-based environment (or macOS / WSL)
* Bash shell (`/bin/bash`)
* Standard command-line networking and text-processing utilities (`curl`, `grep`, `awk`, `sed`)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com
   cd Threat-Intelligence-Script
   ```

2. Grant execution permissions to the scripts:
   ```bash
   chmod +x collector.sh ip_searcher.sh hash_searcher.sh
   ```

## Usage

1. **Collect threat intelligence feeds:**
   ```bash
   ./collector.sh
   ```

2. **Search for an IP address:**
   ```bash
   ./ip_searcher.sh <TARGET_IP>
   ```

3. **Search for a file hash:**
   ```bash
   ./hash_searcher.sh <FILE_HASH>
   ```

## Disclaimer

This tool is intended for educational purposes, authorized security research, and defensive threat analysis only.

## License

This project is open-source and available under the [MIT License](LICENSE).
