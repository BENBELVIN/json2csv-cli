# json2csv-cli

A simple Node.js command-line tool to convert JSON files into CSV.

## Features

- Uses `commander` for parsing CLI arguments
- Uses `json2csv` for JSON-to-CSV conversion
- Reads input from a JSON file and writes to a CSV file
- Default output file is `output.csv`
- Handles invalid input and file errors gracefully

## Installation

### Install globally from local folder

From the project root:

```bash
npm install -g .
```

Then run:

```bash
json2csv-cli --input ./example.json --output ./result.csv
```

### Run from repo (no global install, recommended)

```bash
npm install
npm run convert -- --input ./example.json --output ./result.csv
```

This avoids any PATH/global npm setup.

## Usage

```bash
json2csv-cli --input <input.json> [--output output.csv]
```

### Options

- `-i, --input <path>`: Path to input JSON file (required)
- `-o, --output <path>`: Path to output CSV file (optional, default: `output.csv`)
- `-h, --help`: Show help

## Example

Input file (`example.json`):

```json
[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com"
  },
  {
    "id": 2,
    "name": "Bob",
    "email": "bob@example.com"
  }
]
```

Run:

```bash
json2csv-cli --input ./example.json
```

Output (`output.csv`):

```csv
"id","name","email"
1,"Alice","alice@example.com"
2,"Bob","bob@example.com"
```
# json2csv-cli
