# Block CSV to JSON Utility

A command-line utility written in Go that converts blockchain block data from CSV format into structured JSON output. The project also includes validation logic, encoding utilities, unit tests, and a simple web viewer to inspect the generated data.

## Project Overview

This tool simulates a small blockchain data processing utility. It reads block data from a CSV file, validates the data, converts it into JSON, and provides a viewer to inspect the blocks.

The project demonstrates:

- Go CLI development
- CSV parsing
- JSON serialization
- Input validation
- Encoding utilities
- Unit testing
- Simple web viewer integration

## Features

- Convert CSV blockchain data to JSON
- Validation of block fields
- Command-line interface with flags
- Encoding helper utilities
- Unit tests for validation
- Browser-based viewer for generated JSON

## Project Structure

block-csv2json/  
│  
├── cmd/csv2json/main.go        # CLI entry point  
├── internal/validate           # validation functions  
├── internal/encode             # encoding helper functions  
├── testdata/blocks.csv         # sample blockchain data  
├── viewer/index.html           # viewer for JSON output  
├── README.md  
└── USED_AI.md  

## Running the Parser

Convert CSV data into JSON:

go run ./cmd/csv2json --file=testdata/blocks.csv > out.json

This reads the CSV file and outputs structured JSON.

## CLI Summary Command

Display block statistics:

go run ./cmd/csv2json --file=testdata/blocks.csv --summary

Example output:

Block count: 5  
Total transactions: 638  

## Running Tests

Run validation tests with:

go test ./...

## Running the Viewer

Start a local server:

python -m http.server 8000

Then open the viewer in your browser:

http://localhost:8000/viewer/

The viewer loads `out.json` and displays blockchain block information in a table.

## Example JSON Output

[
  {
    "block_number": 1001,
    "timestamp": 1700000000,
    "tx_count": 120,
    "tx_hex_sample": "0xabc123"
  }
]

## AI Assistance

AI tools were used to assist with understanding Go CLI development, validation logic, and unit testing. All prompts used during development are documented in `USED_AI.md`.
