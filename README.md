# auwalonectl

`auwalonectl` is a small command-line tool for auditing shipment data. It reads a
shipment CSV file, validates every row, computes delivery-performance metrics,
and writes both a human-readable text report and a machine-readable JSON report.

## What it does

1. **Parse** – reads a shipment CSV file into structured records.
2. **Validate** – checks each row against the expected schema and value rules.
   Invalid rows are excluded from the statistics and collected in an error report.
3. **Aggregate** – calculates on-time performance, average delivery time, and
   delivery performance by region.
4. **Report** – writes `report.txt` and `report.json` to the working directory.

## Input format

The CSV must contain a header row followed by exactly **8 columns** per record:

| Column | Field | Description |
| --- | --- | --- |
| 0 | `Shipment_ID` | Shipment identifier, format `SHP` followed by 5 digits (e.g. `SHP00001`) |
| 1 | `Origin_Region` | Must be one of `East`, `West`, `South`, `Central`, `North` |
| 2 | `Destination_Region` | Must be one of `East`, `West`, `South`, `Central`, `North` |
| 3 | `Shipment_Date` | Date in `YYYY-MM-DD` format |
| 4 | `Expected_Delivery_Date` | Date in `YYYY-MM-DD` format |
| 5 | `Actual_Delivery_Date` | Date in `YYYY-MM-DD` format; may be empty when the shipment is not delivered |
| 6 | `Shipment_Status` | One of `Delivered`, `In Transit`, `Delayed`, `Cancelled` |
| 7 | `Carrier` | One of `UPS`, `FedEx`, `DHL` |

### Example

```csv
Shipment_ID,Origin_Region,Destination_Region,Shipment_Date,Expected_Delivery_Date,Actual_Delivery_Date,Shipment_Status,Carrier
SHP00001,East,Central,2026-04-02,2026-04-09,2026-04-08,Delivered,UPS
SHP00002,Central,West,2026-05-13,2026-05-19,2026-05-19,Delivered,UPS
SHP00003,North,South,2026-02-08,2026-02-15,,In Transit,FedEx
```

## Validation rules

A row is considered valid only if all of the following hold:

- **Shipment ID** is 8 characters long, starts with `SHP`, and the remaining
  5 characters are digits.
- **Origin Region** and **Destination Region** are valid regions.
- **Shipment Date** and **Expected Delivery Date** parse as `YYYY-MM-DD`.
- **Actual Delivery Date** parses as `YYYY-MM-DD`, or is empty when the status
  is not `Delivered`.
- **Shipment Status** is a valid status.
- **Carrier** is a valid carrier.

Rows with one or more errors are excluded from the delivery statistics and
listed in the validation error report.

## Output

Both reports are written to the current working directory.

### `report.txt`

A formatted text report containing:

- Metadata (generation timestamp, input file)
- Summary (total rows, valid shipments, invalid rows, validation rate)
- On-time performance (on-time/late shipments, on-time rate, average delivery days)
- Delivery performance by region
- Data quality counts (invalid IDs, regions, dates, statuses, carriers)
- Per-row validation error details

### `report.json`

The same report structure as JSON, suitable for downstream tooling.

## Usage

The input file is currently configured in `main.go`:

```go
file := "shipmenttest.csv"
```

Place your CSV in that location (or update the path), then build and run:

```bash
go build -o auwalonectl .
./auwalonectl
```

Running the tool produces `report.txt` and `report.json` in the current
directory.

## Project structure

```
auwalonectl/
├── main.go                     # Entry point: parse → validate → aggregate → report
└── internal/
    ├── model/
    │   └── model.go            # Data types and valid-value sets
    ├── parser/
    │   └── parser.go           # CSV parsing
    ├── validator/
    │   └── validator.go        # Row validation and cleaning
    ├── aggregate/
    │   └── aggregate.go        # Performance metrics and data-quality counts
    └── report/
        └── report.go           # Text and JSON report generation
```

## Testing

Run the test suite from the module root:

```bash
go test ./...
```

## Requirements

- Go 1.21 or later
- [`github.com/google/go-cmp`](https://github.com/google/go-cmp) for the parser
  tests
