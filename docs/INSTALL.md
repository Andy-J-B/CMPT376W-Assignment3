# How to install LogLens and use it

This guide explains how to obtain the LogLens files, prepare your environment, and run LogLens on a CSV log file. LogLens is intended primarily for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal.

## Things you need

- Python 3.10 or newer, plus pip.
- LogLens repository
- A CSV file containing logs from your computer or a work system.

## Getting the program

Obtain the LogLens repository from GitHub.

After downloading or cloning the repository, open a terminal and navigate to the repository root, where loglens.py is located.

Your commands should be run from this directory.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. LogLens expects a CSV file with these exact column headers : `timestamp,level,message`

Running it is easy:

`python loglens.py --file data/sample_logs.csv`

This counts all records in the sample file.

Expected output:

`Records matching ALL: 6`

## Count a specific log level

The optional --level argument lets you count records with a specific log level.

The accepted levels are:

- INFO
- WARN
- ERROR

For example:

`python loglens.py --file data/sample_logs.csv --level INFO`

Expected output:

`Records matching INFO: 2`

## Troubleshooting

### File not found

If LogLens reports that a file cannot be found:

1. Make sure you are running the command from the repository root.
2. Make sure loglens.py is in the current directory.
3. Check that the CSV path in the --file argument is correct.
4. Check that the filename and directory names are spelled correctly.

For example, the sample file is located at:

`data/sample_logs.csv`

## Problems and fixes

If you still cannot resolve a problem, describe:

- the command you ran
- what you expected to happen
- what actually happened
- any relevant error message

Do not post your original log file publicly if it contains private or sensitive information. If an example is needed, provide a sanitized, minimal example that does not contain private or sensitive log data.
