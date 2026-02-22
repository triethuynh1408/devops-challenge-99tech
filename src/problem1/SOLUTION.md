# Problem 1 Solution: HTTP Requests for TSLA Sell Orders

## Objective
Submit HTTP GET requests to `https://example.com/api/:order_id` for all TSLA sell orders from `transaction-log.txt`, writing responses to `output.txt`.

## Solution

### The Complete Command

```bash
jq -r 'select(.symbol == "TSLA" and .side == "sell") | .order_id' ./transaction-log.txt | xargs -I {} curl -s "https://example.com/api/{}" >> ./output.txt
```

## How It Works

The command is a pipeline with 4 stages:

### 1. Filter TSLA Sell Orders with jq
```bash
jq -r 'select(.symbol == "TSLA" and .side == "sell") | .order_id' ./transaction-log.txt
```

- **`jq`**: JSON query processor reads the NDJSON file (one JSON object per line)
- **`select(.symbol == "TSLA" and .side == "sell")`**: Filters to keep only objects where:
  - Symbol is "TSLA"
  - Side is "sell"
- **`.order_id`**: Extracts just the order ID field
- **`-r`**: Raw output flag removes JSON quotes so values are plain text

**Output example:**
```
12346
12362
```

### 2. Pass Order IDs to curl with xargs
```bash
| xargs -I {} curl -s "https://example.com/api/{}"
```

- **`xargs`**: Converts standard input (one order ID per line) into command arguments
- **`-I {}`**: Defines `{}` as the placeholder for each order ID
- Executes curl for each order ID

### 3. Make HTTP GET Request
```bash
curl -s "https://example.com/api/{}"
```

- **`curl`**: CLI tool for HTTP requests
- **`-s`**: Silent mode (no progress meter)
- Constructs URL: `https://example.com/api/12346`, `https://example.com/api/12362`, etc.
- Default method is GET

### 4. Write Responses to File
```bash
>> ./output.txt
```

- **`>>`**: Append mode (creates file if missing, appends if exists)
- Collects all responses in `output.txt`

## Expected Output

`output.txt` will contain the HTTP responses for order IDs 12346 and 12362:
```
{"order_id": "12346", "symbol": "TSLA", "quantity": 50, "price": 890.15, "side": "sell", "timestamp": "2025-02-18T09:16:10Z"}
{"order_id": "12362", "symbol": "TSLA", "quantity": 60, "price": 885.10, "side": "sell", "timestamp": "2025-02-18T09:28:50Z"}
```

## Breakdown by Input File

**Orders matching the filter (TSLA + sell):**
- Order 12346: 50 shares @ $890.15
- Order 12362: 60 shares @ $885.10

## Key Technical Notes

1. **Single Command**: Uses shell piping (`|`) to chain operations
2. **No Intermediate Files**: All data flows through pipes in memory
3. **Streaming**: Processes one order at a time (memory efficient)
4. **Cross-Platform**: Works on bash/zsh with standard Unix tools (jq, curl, xargs)

## Alternative (If You Want Pretty-Printed JSON)

If the API returns compact JSON and you want formatted output:

```bash
jq -r 'select(.symbol == "TSLA" and .side == "sell") | .order_id' ./transaction-log.txt | xargs -I {} curl -s "https://example.com/api/{}" | jq . >> ./output.txt
```

This pipes the response through `jq .` for pretty-printing before saving.
