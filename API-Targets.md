#### GET /targets
```json
{
    "total": 1,
    "items": [
        {
            "id": "my-laptop",
            "tags": [
                "dev",
                "macOS",
                "amd64",
                "farshid"
            ],
            "updatedAt": 1550835141247,
            "logRequestAt": 1550767086546
        }
    ]
}
```

#### GET /targets/my-laptop
```json
{
    "id": "my-laptop",
    "tags": [
        "dev",
        "macOS",
        "amd64",
        "farshid"
    ],
    "updatedAt": 1550835320138,
    "logRequestAt": 1550767086546
}
```