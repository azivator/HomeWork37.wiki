```mermaid
flowchart LR

    Manager[Manager]
    User[User]
    External[External System]

    UC1((Manage dynamic rules))
    UC2((View rule statistics))
    UC3((Get recommendations via REST API))
    UC4((Get recommendations via Telegram))
    UC5((Clear application cache))
    UC6((Get application information))

    Manager --> UC1
    Manager --> UC2
    User --> UC3
    User --> UC4
    External --> UC5
    External --> UC6
```