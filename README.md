# LogLens - find all your log problems fast

LogLens is a really simple program that tells you what's happening in your logs. It is intended primarily for undergraduate computing students and new technical interns who have basic experience with CSV files and a terminal.

LogLens:

- reads CSV log files without modifying them
- counts records at the INFO, WARN, or ERROR level
- runs locally on your computer
- does not transmit, upload, or store your input data outside your computer

## Requirements

Before using LogLens, make sure you have the following:

- Python 3.10 or newer
- the LogLens repository
- a CSV log file with these required column headers:
  - timestamp
  - level
  - message

No pip installation or third-party Python packages are required.

## Get started

1. Get the repository
   Download or clone the LogLens repository and open a terminal in the repository's root directory, where loglens.py is located.
2. Run LogLens
   To count records with the ERROR level, run:

   `python loglens.py --file data/sample_logs.csv --level ERROR`

   Expected output:

   `Records matching ERROR: 2`

   To count all records, omit the optional --level argument:

   `python loglens.py --file data/sample_logs.csv`

   Expected output:

   `Records matching ALL: 6`

## Input format

LogLens expects a CSV file with these column headers:
`timestamp,level,message`
The accepted log levels are :

- INFO
- WARN
- ERROR
  The --level argument is optional. When it is not included, LogLens counts all records.

## Questions

If you encounter a problem, describe what you were trying to do and what happened. Do not post private or sensitive log data publicly. If an example is needed, provide a sanitized, minimal example instead.

## Detailed instructions

For detailed instructions on obtaining the repository, running LogLens, and troubleshooting common problems, see [docs/INSTALL.md](docs/INSTALL.md).

## Reporting a problem

If you encounter a problem, describe what you were trying to do and what happened. Do not post private or sensitive log data publicly. If an example is needed, provide a sanitized, minimal example instead.
