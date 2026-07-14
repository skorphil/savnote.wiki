```mermaid
erDiagram
    direction LR

    USER {}
    USER_SETTINGS {
        enum[] counterCurrencies
    }
    NOTEBOOK {
        uuid   id PK
        string name
        string baseCurrency
    }
    RECORD {
        uuid     id PK
        uuid     notebookId FK
        bool     isDraft
        datetime asOfDate
    }
    RATE {
        uuid    id PK
        uuid    recordId FK
        string  baseCurrency
        string  counterCurrency
        decimal value
    }
    LOCATION {
        uuid   id PK
        uuid   notebookId FK
        string name
        enum   category
    }
    ACCOUNT {
        uuid   id PK
        uuid   locationId FK
        string name
        string currency
        enum   type "earningAsset | nonEarningAsset | liability"
    }
    ACCOUNT_SNAPSHOT {
        uuid    id PK
        uuid    recordId FK
        uuid    accountId FK
        integer balanceMinorUnits
    }
    ENCRYPTION_SETTINGS {
        uuid   id PK
        uuid   notebookId FK
        string algorithm
        string keyReference
        bool   isEnabled
    }

    USER ||--o{ NOTEBOOK : "owns"
    USER ||--o{ USER_SETTINGS : "manages"

    NOTEBOOK ||--o{ RECORD              : "owns"
    NOTEBOOK ||--o{ LOCATION            : "owns"
    NOTEBOOK ||--o| ENCRYPTION_SETTINGS : "secured by"

    RECORD   ||--o{ QUOTE              : "captures FX rates"
    RECORD   ||--o{ ACCOUNT_SNAPSHOT   : "captures"

    LOCATION ||--o{ ACCOUNT            : "groups"
    ACCOUNT  ||--o{ ACCOUNT_SNAPSHOT   : "measured by"
```

### Notebook
Database, where savings snapshots are stored. 

Rationale for naming: Notebook feels more simple, than journal. `Notebook` feels more persistent and organised than `notepad`. `note*` provides more clear communication and differentiation of the app idea: SavNote - savings notebook.

Alternatives: journal, notepad

### Entry
Snapshot of a balances for a given date.

Alternatives: record, snapshot

### Place
The institution or physical spot, where `Accounts` are exist.

Examples: "Bank of America", "MetaMask crypto wallet", "Robinhood trading platform", "Pocket", "Safe behind the painting"

Alternatives: custodian, institution, loaction, storage

### Item
Actual account or fictional category with monetary value. Can be `non-earning` in case of cash or holding on a debit card, `earning` in case of deposit account or holding in stocks or `liability`. Accounts are inside `Locations`.

Examples: "VISA card", "Loan in the bank", "Broker account", "Cash under the pillow", "Owing to neighbor"

Alternatives: balance, entry, asset/liability, account


