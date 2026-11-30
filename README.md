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

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
