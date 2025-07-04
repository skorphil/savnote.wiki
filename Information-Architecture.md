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

* Savings Journal (notepad / notebook)
Notebook as something more simple, than journal. Also more clear communication. SavNote - savings notebook
* Record (entry / snapshot)
* Institution (custodian / storage)
* Asset (bad term) maybe position or fund
* Earning asset
* Liability (debt)
* Quote


