# LogLens - find all your log problems fast

LogLens is a really simple program that tells you what's happening in your logs. It is intended primarily for undergraduate computing students and new technical interns who have basic experience with CSV files and a terminal.

LogLens:

- reads CSV log files without modifying them
- counts records at the INFO, WARN, or ERROR level
- runs locally on your computer
- does not transmit, upload, or store your input data outside your computer

## Requirements and things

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

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
