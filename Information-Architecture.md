```mermaid
erDiagram
    direction LR

    USER {
        uuid   id PK
    }
    USER_SETTINGS {
        uuid    id PK
        uuid    userId FK
        enum[]  counterCurrencies
    }
    NOTEBOOK {
        uuid   id PK
        uuid   userId FK
        string name
        string baseCurrency
    }
    ENTRY {
        uuid     id PK
        uuid     notebookId FK
        bool     isDraft
        datetime asOfDate
        datetime createdAt
    }
    RATE {
        uuid    id PK
        uuid    entryId FK
        string  baseCurrency
        string  counterCurrency
        string  value            "high-precision decimal string — never float"
    }
    PLACE {
        uuid   id PK
        uuid   notebookId FK
        string name
    }
    ITEM {
        uuid   id PK
        uuid   placeId FK
        string name
        string currency          "currency code, e.g. btc | usd"
        enum   type              "earningAsset | nonEarningAsset | liability"
    }
    ITEM_SNAPSHOT {
        uuid    id PK
        uuid    entryId FK
        uuid    itemId FK
        string  value            "high-precision decimal string — never float"
    }
    ENCRYPTION_SETTINGS {
        uuid   id PK
        uuid   notebookId FK
        string algorithm
        string keyReference
        bool   isEnabled
    }

    USER ||--o{ NOTEBOOK            : "owns"
    USER ||--o| USER_SETTINGS       : "has"

    NOTEBOOK ||--o{ ENTRY               : "owns"
    NOTEBOOK ||--o{ PLACE               : "owns"
    NOTEBOOK ||--o| ENCRYPTION_SETTINGS : "secured by"

    ENTRY ||--o{ RATE          : "captures FX rates"
    ENTRY ||--o{ ITEM_SNAPSHOT : "captures"

    PLACE ||--o{ ITEM          : "groups"
    ITEM  ||--o{ ITEM_SNAPSHOT : "measured by"
```

### Notebook
Database, where savings snapshots are stored. 

Rationale for naming: Notebook feels more simple, than journal. `Notebook` feels more persistent and organised than `notepad`. `note*` provides more clear communication and differentiation of the app idea: SavNote - savings notebook.

Alternatives: journal, notepad

### Entry
Snapshot of a balances for a given date.

Alternatives: record, snapshot

### Place
The institution or physical spot, where money(or assets) are kept.

Examples: "Bank of America", "MetaMask crypto wallet", "Robinhood trading platform", "Pocket", "Safe behind the painting"

Alternatives: custodian, institution, loaction, storage

### Item
Actual account or fictional category with monetary value. Can be `non-earning` in case of cash or holding on a debit card, `earning` in case of deposit account or holding in stocks or `liability`. Accounts are inside `Locations`.

Examples: "VISA card", "Loan in the bank", "Broker account", "Cash under the pillow", "Owing to neighbor"

Alternatives: balance, entry, asset/liability, account


