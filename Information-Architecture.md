```mermaid
classDiagram
direction LR
Notebook "1" --> "*" Record : contains
Record "1" --> "1..*" Storage : contains
Record "1" --> "1..*" Quote : contains
Storage "1" --> "*" Position : contains
Position <|-- Earning : type of
Position <|-- Liability : type of
```

### Savings Notebook
(journal, notepad)
Is a database, where user's savings snapshots are stored. 
Rationale for naming: Notebook feels more simple, than journal. `Notebook` feels more persistent and organised than `notepad`. `note*` provides more clear communication and differentiation of the app idea: SavNote - savings notebook.


### Notebook Record 
(entry, snapshot)


### Finance Storage
(custodian, institution)

### Asset (bad term) maybe position or fund
### Earning asset
### Liability (debt)
### Quote


