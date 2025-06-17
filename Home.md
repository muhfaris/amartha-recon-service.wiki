# Reconciliation Service Documentation

## 1. Overview

The Amartha Reconciliation Service is a Go-based application designed to automate the process of comparing financial transactions recorded in an internal system against statements received from various banks. Its primary purpose is to identify discrepancies, such as matched transactions, missing entries in either the system or bank records, and transactions where amounts differ despite matching other criteria (e.g., time). This helps ensure financial accuracy and identify potential issues in transaction processing. The service is configurable to support multiple banks with varying CSV formats and provides a REST API for initiating the reconciliation process and retrieving detailed reports.

## 2. Core Concepts

This section outlines the fundamental concepts and mechanisms employed by the reconciliation service.

### 2.1. Reconciliation Process Flow

The reconciliation process generally follows these steps:

1.  **Data Ingestion:** The service receives transaction data from two main sources:
    *   **System Transactions:** A CSV file representing the internal system's record of transactions.
    *   **Bank Transactions:** One or more CSV files, each corresponding to a statement from a specific bank.
2.  **Configuration Loading:** Bank-specific configurations (CSV headers, date formats, field mappings) are loaded from `config/config.yaml`.
3.  **Data Normalization:** Bank transaction data, which can vary in format, is transformed into a standardized internal structure (`SystemTransaction`). This involves mapping bank-specific column names to common field names (e.g., `trxID`, `amount`, `transactionTime`). Date and time values are also parsed and standardized.
4.  **Date Filtering:** Both system and bank transactions are filtered to include only those that fall within a user-specified `start_date` and `end_date`.
5.  **Sorting:** Transactions from both sources are sorted by transaction time to facilitate efficient comparison.
6.  **Comparison and Matching:** The core reconciliation logic compares the filtered and sorted system transactions against the bank transactions. (See "Matching Logic" below for details).
7.  **Reporting:** The service generates a detailed report summarizing the reconciliation results, including:
    *   Total transactions processed.
    *   Counts of system and bank transactions.
    *   Number of matched and unmatched transactions.
    *   Lists of transactions missing from bank statements or the system log.
    *   Total discrepancy amount for transactions where times match but amounts differ.

### 2.2. Matching Logic

The service employs the following logic to categorize transactions during comparison:

*   **Exact Match:** A system transaction and a bank transaction are considered an "exact match" if both their `Amount` and `TransactionTime` are identical.
*   **Discrepancy:** If a system transaction and a bank transaction have the same `TransactionTime` but different `Amount` values, they are flagged as a "discrepancy." The absolute difference between the amounts is calculated and contributes to a running total of discrepancy value.
*   **Unmatched:**
    *   If a system transaction cannot find an exact match or a discrepancy in the bank transactions, it is reported as "system missing in bank."
    *   Conversely, any bank transactions remaining after the comparison process that were not matched or flagged as discrepancies are reported as "bank missing in system." These are typically categorized by the bank name.

The comparison algorithm iterates through one set of transactions (typically the list with more transactions, as determined by the service) and attempts to find corresponding entries in the other set. Matched or discrepant transactions in the secondary set are effectively "removed" from consideration to prevent re-matching.

### 2.3. Transaction Normalization

A key feature of the service is its ability to handle transaction data from different banks, each potentially using a unique CSV format. This is achieved through:

*   **Configuration-Driven Mapping:** The `config/config.yaml` file allows defining how columns from a specific bank's CSV map to the internal standardized fields (`trxID`, `amount`, `transactionTime`, `type`).
*   **Date Format Handling:** The configuration also specifies the expected date format for each bank. The service includes logic to infer common date layouts if the primary configured format doesn't parse correctly.
*   **Standardized Structure:** All incoming transaction data, once parsed and mapped, is converted into a common `libcsv.SystemTransaction` struct. This allows the core reconciliation logic to operate on a consistent data model, irrespective of the original data source's format.

## 3. Configuration

The reconciliation service relies on a central configuration file, `config/config.yaml`, to define operational parameters, especially how to process CSV files from different banks.

### 3.1. `config.yaml` Structure

The primary section relevant to transaction processing is `banks`. Below is an illustrative structure:

```yaml
banks:
  # Configuration for Bank 'A' (e.g., bca)
  bca:
    date_format: "2006-01-02" # Expected date format in this bank's CSV
    headers: ["unique_identifier", "amount", "date"] # List of expected header names in the CSV
    mapping: # Maps bank CSV headers to internal system transaction fields
      unique_identifier: "trxID"
      amount: "amount"
      date: "transactionTime"
      # 'type' can also be mapped if present in the bank CSV

  # Configuration for Bank 'B' (e.g., bni)
  bni:
    date_format: "DD-MM-YYYY" # Example of a different date format
    headers: ["transaction_id", "value", "transaction_date", "transaction_type"]
    mapping:
      transaction_id: "trxID"
      value: "amount"
      transaction_date: "transactionTime"
      transaction_type: "type" # Mapping the transaction type (e.g., DEBIT/CREDIT)

# Other configurations like server port, logging level, etc. may also be present.
```

**Key Fields for each Bank Configuration:**

*   **`date_format`**: (String) Specifies the layout Go should use to parse date/time strings from this bank's CSV. If left empty or if parsing fails, the system might attempt to infer the format from a list of common layouts. Refer to Go's `time.Parse` documentation for layout string syntax.
*   **`headers`**: (Array of Strings) Lists the exact header names expected in the CSV file from this bank. This helps in validating the CSV structure.
*   **`mapping`**: (Object) Defines how columns in the bank's CSV map to the standardized fields used internally by the service. The internal fields are:
    *   `trxID`: Unique transaction identifier.
    *   `amount`: The monetary value of the transaction.
    *   `transactionTime`: The date and time of the transaction.
    *   `type`: The type of transaction (e.g., "DEBIT", "CREDIT"). This mapping is optional if the bank CSV doesn't provide this information directly.

### 3.2. Adding Support for a New Bank

To add support for a new bank:

1.  **Gather CSV Details:** Obtain a sample CSV from the new bank. Identify the columns that correspond to transaction ID, amount, date/time, and (if available) transaction type. Note the exact header names and the date/time format used.
2.  **Create a New Entry in `config.yaml`:**
    *   Under the `banks` section, add a new key for the bank (e.g., `newbank`). This key will also be used in the CSV filename prefix.
    *   Define `date_format`, `headers`, and `mapping` sub-sections as described above, tailored to the new bank's CSV structure.
3.  **Refer to `README.md`:** The project's `README.md` file contains examples of bank configurations. Use these as a template.

### 3.3. CSV Filename Conventions

When providing bank transaction files to the API:

*   The filename for each bank's CSV **must** be prefixed with the bank's key as defined in `config.yaml`, followed by an underscore.
    *   Example: If a bank is configured under the key `bca` in `config.yaml`, its CSV files should be named like `bca_statement_april.csv`, `bca_2023_q1.csv`, etc.
*   This convention allows the service to automatically associate the uploaded CSV file with the correct bank configuration for parsing.

The system transaction CSV file does not require a specific prefix.

## 4. API Usage

The service exposes a REST API endpoint to initiate the reconciliation process and retrieve results.

### 4.1. Endpoint: `POST /v1/reconsiliation`

*   **Method:** `POST`
*   **Content-Type:** `multipart/form-data`
*   **Description:** Submits system and bank transaction CSV files along with date parameters to perform reconciliation.

### 4.2. Request Parameters

The request must be sent as `multipart/form-data` and include the following parts:

*   **`system_transaction_file`**:
    *   Type: File
    *   Description: The CSV file containing transactions from the internal system.
*   **`banks_transaction_file`**:
    *   Type: File
    *   Description: One or more CSV files representing bank statements. Each file should correspond to a bank configured in `config.yaml` and follow the filename convention (e.g., `bca_statement.csv`). Multiple files for different banks can be provided by using the same form field name (`banks_transaction_file`) for each.
*   **`start_date`**:
    *   Type: String
    *   Description: The start date for the reconciliation period (inclusive). Format: `YYYY-MM-DD`.
*   **`end_date`**:
    *   Type: String
    *   Description: The end date for the reconciliation period (inclusive). Format: `YYYY-MM-DD`.

### 4.3. Example Request

The `README.md` and the HTTP client file `devel/rest/03_recon.http` provide detailed examples of how to structure the API request. Below is a conceptual representation:

```http
POST /v1/reconsiliation
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryYOUR_BOUNDARY

------WebKitFormBoundaryYOUR_BOUNDARY
Content-Disposition: form-data; name="system_transaction_file"; filename="system_transactions.csv"
Content-Type: text/csv

< ./path/to/your/system_transactions.csv

------WebKitFormBoundaryYOUR_BOUNDARY
Content-Disposition: form-data; name="banks_transaction_file"; filename="bca_2023_05.csv"
Content-Type: text/csv

< ./path/to/your/bca_2023_05.csv

------WebKitFormBoundaryYOUR_BOUNDARY
Content-Disposition: form-data; name="banks_transaction_file"; filename="bni_2023_05.csv"
Content-Type: text/csv

< ./path/to/your/bni_2023_05.csv

------WebKitFormBoundaryYOUR_BOUNDARY
Content-Disposition: form-data; name="start_date"

2023-05-01
------WebKitFormBoundaryYOUR_BOUNDARY
Content-Disposition: form-data; name="end_date"

2023-05-31
------WebKitFormBoundaryYOUR_BOUNDARY--
```

*(Note: Replace `YOUR_BOUNDARY` with an actual multipart boundary string and update file paths accordingly.)*

### 4.4. Example Response

The service returns a JSON response containing a detailed summary of the reconciliation. The `README.md` provides an example of the response structure. Key fields in the `data` object of the response include:

*   `total_transactions_processed`: Total number of transactions considered from both system and banks.
*   `total_system_transactions`: Count of system transactions within the date range.
*   `total_bank_transactions`: Total count of bank transactions (sum from all provided bank files) within the date range.
*   `total_match_transaction`: Number of transactions that matched exactly.
*   `total_unmatch_transaction`: Number of transactions that were unmatched.
*   `system_missing_in_bank`: An array of system transactions that had no corresponding entry in the bank statements. Each object includes `id`, `amount`, `transaction_time`, and `type`.
*   `bank_missing_in_system`: An object where keys are bank names (e.g., "bca", "bni"). Each value is an array of transactions from that bank which were not found in the system log. Each object includes `id`, `amount`, `transaction_time`, and `type`.
*   `total_discrepancy_transactions`: The sum of absolute differences in amounts for transactions where times matched but amounts differed.

The response also includes a `metadata` object with information like request latency.

## 5. Key Data Structures

This section highlights some of the important Go data structures used within the service.

### 5.1. `libcsv.SystemTransaction`

*   **Path:** `shared/csv/system_csv.go`
*   **Purpose:** This is the cornerstone struct representing a single, normalized transaction record. Data from both system CSVs and various bank CSVs (after parsing and mapping) are converted into this structure for consistent processing by the reconciliation logic.
*   **Key Fields:**
    *   `TrxID` (string): The unique identifier for the transaction.
    *   `Amount` (float64): The monetary value of the transaction.
    *   `Type` (string): The type of transaction (e.g., "DEBIT", "CREDIT").
    *   `TransactionTime` (time.Time): The date and time the transaction occurred.
    *   `BankName` (string, optional): If the transaction originated from a bank CSV, this field stores the bank's identifier (e.g., "bca").

### 5.2. `libcsv.BankCSV`

*   **Path:** `shared/csv/bank_csv.go`
*   **Purpose:** Manages the parsing and data handling for a specific bank's CSV file. It holds the bank's configuration (like date format, header mappings) and the list of transactions parsed from its CSV (as `[]SystemTransaction`).
*   **Key Fields/Methods:**
    *   `BankName` (string): Identifier for the bank (e.g., "bca").
    *   `headersBank2Sys` (map[string]string): Stores the mapping from bank CSV headers to system transaction fields.
    *   `SystemTransactions` ([]SystemTransaction): Slice holding all transactions parsed from this bank's CSV, normalized.
    *   `ParseBankStatements(io.Reader)`: Method to read and parse the bank's CSV file.

### 5.3. `libcsv.SystemCSV`

*   **Path:** `shared/csv/system_csv.go`
*   **Purpose:** Handles the parsing of the system's own transaction CSV file.
*   **Key Fields/Methods:**
    *   `SystemTransactions` ([]SystemTransaction): Slice holding all transactions parsed from the system CSV.
    *   `ParseSystemTransactions(io.Reader)`: Method to read and parse the system transaction CSV file.

### 5.4. `domain.Reconsiliation`

*   **Path:** `internal/core/domain/reconsiliation.go`
*   **Purpose:** Represents the input payload for a reconciliation request. It bundles together the system transactions, bank transactions, and the date range for the reconciliation.
*   **Key Fields:**
    *   `ID` (string): An identifier for the reconciliation task.
    *   `StartDate` (time.Time): The start date for filtering transactions.
    *   `EndDate` (time.Time): The end date for filtering transactions.
    *   `SystemTransaction` (*libcsv.SystemCSV): Pointer to the parsed system transactions.
    *   `BanksTransactions` ([]*libcsv.BankCSV): Slice of pointers to parsed bank transactions from various bank files.

### 5.5. `domain.ResponseReconsiliation`

*   **Path:** `internal/core/domain/reconsiliation.go`
*   **Purpose:** Defines the structure of the JSON response returned by the reconciliation API. It provides a comprehensive summary of the reconciliation results.
*   **Key Fields:** (Refer to the "API Usage > Example Response" section for a detailed list, e.g., `TotalTransactionsProcessed`, `TotalMatchTransaction`, `SystemMissingInBank`, `BankMissingInSystem`, `TotalDiscrepancyTransactions`).

### 5.6. `domain.ReponseUnMatchDetail`

*   **Path:** `internal/core/domain/reconsiliation.go`
*   **Purpose:** A sub-structure used within `domain.ResponseReconsiliation` to detail individual unmatched transactions.
*   **Key Fields:**
    *   `ID` (string): Transaction ID.
    *   `Amount` (float64): Transaction amount.
    *   `TransactionTime` (time.Time): Transaction time.
    *   `Type` (string): Transaction type.

## 6. Algorithm Details

This section delves deeper into the specific algorithms and logic used by the `ReconsiliationSvc` to perform the transaction reconciliation.

### 6.1. `ReconsiliationSvc.Reconsiliation` Method

*   **Path:** `internal/core/service/reconsiliationsvc.go`
*   **Purpose:** This is the main entry point for the reconciliation logic. It orchestrates the steps from data filtering to calling the core comparison function.

**Steps:**

1.  **Input:** Takes a `context.Context` and a `domain.Reconsiliation` payload. The payload contains:
    *   Parsed system transactions (`payload.SystemTransaction`).
    *   A slice of parsed bank transactions from potentially multiple banks (`payload.BanksTransactions`).
    *   `payload.StartDate` and `payload.EndDate` for filtering.
2.  **Date Filtering (System Transactions):**
    *   It filters the `payload.SystemTransaction.SystemTransactions` list using a helper function `dateRangeFilter`. This function retains only transactions where `TransactionTime` is within or equal to `payload.StartDate` and `payload.EndDate`.
    *   If no system transactions are found within the date range, an error is returned.
3.  **Aggregation and Date Filtering (Bank Transactions):**
    *   It first aggregates all transactions from all provided `payload.BanksTransactions` into a single slice (`allBankTrx`).
    *   This combined slice of bank transactions is then filtered using the same `dateRangeFilter` based on `payload.StartDate` and `payload.EndDate`.
4.  **Determine Primary and Secondary Source for `getSummary`:**
    *   The method then decides which set of transactions (filtered system transactions or filtered bank transactions) will be the primary list (`a`) and which will be the secondary list (`b`) for the `getSummary` method.
    *   The method determines the primary list (`a`) for iteration in `getSummary`. If the filtered system transactions list (`systemTrxFilter`) is longer than the filtered bank transactions list (`bankTrxFilter`), system transactions become the primary list. Otherwise, bank transactions are chosen as primary.
5.  **Call `getSummary`:**
    *   It calls `s.getSummary(sourceFrom, sourceTo, listA, listB)`, where `sourceFrom` and `sourceTo` indicate whether the lists being passed are "system" or "bank" transactions.
6.  **Construct Response:**
    *   The `libcsv.BankReport` returned by `getSummary` is then transformed into the `domain.ResponseReconsiliation` structure.
    *   This involves mapping the counts (total, matched, unmatched) and formatting the lists of unmatched transactions (`SystemMissingInBank`, `BankMissingInSystem`) into `domain.ReponseUnMatchDetail` objects.
    *   For `BankMissingInSystem`, transactions are grouped by their `BankName`.

### 6.2. `ReconsiliationSvc.getSummary` Method

*   **Path:** `internal/core/service/reconsiliationsvc.go`
*   **Purpose:** This function contains the core comparison logic. It takes two slices of `libcsv.SystemTransaction` (let's call them `a` and `b`, where `a` is the primary list iterated over) and identifies matches, discrepancies, and unmatched transactions.

**Steps:**

1.  **Initialization:**
    *   A `libcsv.BankReport` is initialized to store the results. This report includes counters for matched, unmatched transactions, discrepancy amounts, and slices/maps to hold the actual unmatched transaction details.
    *   The `TotalSystemTransactions` and `TotalBankTransactions` fields in the report are set based on the lengths of the input slices `a` and `b` and the `from` and `to` source strings.
2.  **Iterate Through Primary List (`a`):**
    *   The method iterates through each `target` transaction in list `a`.
3.  **Attempt to Find Match in Secondary List (`b`):**
    *   For each `target`, it calls `s.getMatchTransaction(b, target)`.
        *   **`getMatchTransaction` Logic:** Iterates through list `b`. A match is found if a transaction `st` in `b` has `target.Amount == st.Amount` AND `target.TransactionTime.Equal(st.TransactionTime)`.
    *   **If Exact Match Found:**
        *   `report.TotalMatchTransaction` is incremented.
        *   The matched transaction from list `b` is **removed** from `b` (using `slices.DeleteFunc`) to prevent it from being matched again. The loop for the current `target` continues to the next transaction in `a`.
4.  **Attempt to Find Discrepancy (If No Exact Match):**
    *   If no exact match was found, it calls `s.isDiscrepancy(b, target)`.
        *   **`isDiscrepancy` Logic:** Iterates through list `b`. A discrepancy is found if a transaction `st` in `b` has `target.TransactionTime.Equal(st.TransactionTime)` BUT `target.Amount != st.Amount`.
    *   **If Discrepancy Found:**
        *   `report.TotalAmountDiscrepancyTransaction` is incremented by `math.Abs(target.Amount - bData.Amount)`.
        *   The discrepant transaction from list `b` is **removed** from `b`. The loop for the current `target` continues to the next transaction in `a`.
5.  **Handle Unmatched from Primary List (`a`):**
    *   If the `target` transaction from list `a` was neither an exact match nor a discrepancy, it's considered unmatched.
    *   `report.TotalUnmatchedTransaction` is incremented.
    *   The `target` transaction is added to either `report.UnmatchedTransactions.SystemMissingInBank` or `report.UnmatchedTransactions.BankMissingInSystem[target.BankName]` based on the `from` parameter (which indicates the source of list `a`).
6.  **Handle Remaining Unmatched in Secondary List (`b`):**
    *   After iterating through all transactions in list `a`, any transactions remaining in list `b` are also considered unmatched (as they didn't match any transaction in `a`).
    *   `report.TotalUnmatchedTransaction` is incremented by `len(b)`.
    *   These remaining transactions from `b` are added to `report.UnmatchedTransactions.SystemMissingInBank` or `report.UnmatchedTransactions.BankMissingInSystem` (grouped by `st.BankName`) based on the `to` parameter (which indicates the source of list `b`).
7.  **Return Report:** The populated `libcsv.BankReport` is returned.

### 6.3. Date Filtering (`dateRangeFilter`)

*   This is a higher-order function that returns another function suitable for filtering slices of `libcsv.SystemTransaction`.
*   The returned filter function takes a `libcsv.SystemTransaction` and returns `true` if `tx.TransactionTime` is greater than or equal to the start date (`sd`) AND less than or equal to the end date (`ed`). This ensures an inclusive date range.

### 6.4. Categorization of Unmatched Transactions

*   **System Missing In Bank:** These are transactions present in the system log but not found (either as a match or discrepancy) in any of the provided bank statements within the specified date range.
*   **Bank Missing In System:** These are transactions present in the bank statements but not found (either as a match or discrepancy) in the system log within the specified date range. These are further grouped by the `BankName` from which they originated.


## 7. Process Flow Diagram (Mermaid)

This diagram illustrates the high-level process flow of the reconciliation service, from API request to response, including the core logic within the `getSummary` method.

```mermaid
graph TD
    A[Start: Receive API Request POST /v1/reconsiliation] --> B{Payload: System CSV, Bank CSVs, StartDate, EndDate}
    B --> C[Parse System CSV into SystemTransactions]
    B --> D[Parse Bank CSVs into BankTransactions List]
    C --> E[Filter SystemTransactions by DateRange]
    D --> F[Aggregate all BankTransactions]
    F --> G[Filter Aggregated BankTransactions by DateRange]
    E --> H{Any System Txns in Range?}
    H -- No --> I[Return Error: No System Txns]
    H -- Yes --> J[Determine Primary and Secondary Lists]
    J -- System Longer --> K[Primary = SystemTxns, Secondary = BankTxns]
    J -- Bank Longer or Equal --> L[Primary = BankTxns, Secondary = SystemTxns]
    K --> M[Call getSummary with Primary and Secondary]
    L --> M
    M --> N[Initialize Report]
    N --> O{Loop: For each Txn A in Primary}
    O --> P[Attempt Exact Match for Txn A in Secondary]
    P -- Found --> Q[Increment Match Count, Remove Txn B from Secondary]
    P -- Not Found --> R[Attempt Discrepancy Match for Txn A in Secondary]
    R -- Found --> S[Add Discrepancy Amount, Remove Txn B from Secondary]
    R -- Not Found --> T[Mark Txn A as Unmatched - SystemMissingInBank]
    Q --> O
    S --> O
    T --> O
    O --> U{Any Txns left in Secondary?}
    U -- Yes --> V[Mark remaining Secondary Txns as Unmatched - BankMissingInSystem]
    U -- No --> W[Return Populated Report from getSummary]
    V --> W
    W --> X[Transform Report to API Response JSON]
    X --> Y[End: Return API Response]

    subgraph getSummary Logic
        direction LR
        M_Start[Start getSummary] --> M_Init[Initialize BankReport]
        M_Init --> M_Loop{For each target in List A}
        M_Loop --> M_Match{Exact Match in List B?}
        M_Match -- Yes --> M_IncMatch[Increment Match Count]
        M_IncMatch --> M_RemoveB1[Remove from List B]
        M_RemoveB1 --> M_Loop
        M_Match -- No --> M_Discrep{Discrepancy Match in List B?}
        M_Discrep -- Yes --> M_AddDiscrep[Add Discrepancy Amount]
        M_AddDiscrep --> M_RemoveB2[Remove from List B]
        M_RemoveB2 --> M_Loop
        M_Discrep -- No --> M_UnmatchedA[Mark target as Unmatched]
        M_UnmatchedA --> M_Loop
        M_Loop --> M_CheckB{Transactions Left in B?}
        M_CheckB -- Yes --> M_UnmatchedB[Mark B's Transactions as Unmatched]
        M_UnmatchedB --> M_End[End getSummary]
        M_CheckB -- No --> M_End
    end

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style Y fill:#f9f,stroke:#333,stroke-width:2px
    style M_Start fill:#ccf,stroke:#333,stroke-width:2px
    style M_End fill:#ccf,stroke:#333,stroke-width:2px

```
