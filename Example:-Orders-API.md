## Submit Order
Note: `run` will be renamed to `launch` in version 0.6
### Deploy Only
Install/launch on targets.
#### POST /orders
```yaml
version: 0.5
source:
  # zip: 
  paths:
    - package

deploy:
  # How to install the package(s)
  install:
    commands:
      - go build package/count_to_three.go
  # How to launch the application(s)
  run:
    commands:
      - ./count_to_three
    autoRestart: true
   
  # Which target devices should receive the package
  target:
    ids:
    tags:
      - turtlebot
      - dev

# Whether the device should send all standard output (true) or just status info
debug: true
```

### Build and Deploy
Build and then install/launch on targets.
#### POST /orders
```yaml
version: 0.5

source:
  # zip: 
  paths:
    - package

# Deployment stages
build:
  # How to build the package(s)
  commands:
    - go build -v package/count_to_three.go
  # What files or directories should be extracted
  artifacts:
    - count_to_three
  # Which host device should perform the build
  host: my-laptop

deploy:
  # How to install the package(s)
  install:
      commands:
        - chmod +x count_to_three
  # How to launch the application(s)
  run:
    commands:
      - ./count_to_three
    autoRestart: true
  # Which target devices should receive the package
  target:
    ids:
    tags:
      - turtlebot
      - dev

# Whether the device should send all standard output (true) or just status info
debug: true
```

#### GET /orders
```json
{
    "total": 1,
    "items": [
        {
            "id": "0b796aac-30f7-47b5-ad13-0bfe8367be5c",
            "debug": true,
            "createdAt": 1550760204347,
            "build": {
                "commands": [
                    "go build -v package/count_to_three.go"
                ],
                "artifacts": [
                    "count_to_three"
                ],
                "host": "my-laptop"
            },
            "deploy": {
                "install": {
                    "commands": [
                        "chmod +x count_to_three"
                    ]
                },
                "run": {
                    "commands": [
                        "./count_to_three"
                    ],
                    "autoRestart": false
                },
                "target": {
                    "ids": [
                        "my-laptop"
                    ],
                    "tags": null
                },
                "match": {
                    "ids": [
                        "my-laptop"
                    ],
                    "tags": null,
                    "list": [
                        "my-laptop"
                    ]
                }
            }
        }
    ]
}
```

#### GET /orders/0b796aac-30f7-47b5-ad13-0bfe8367be5c
```json
{
    "id": "0b796aac-30f7-47b5-ad13-0bfe8367be5c",
    "debug": true,
    "createdAt": 1550760204347,
    "build": {
        "commands": [
            "go build -v package/count_to_three.go"
        ],
        "artifacts": [
            "count_to_three"
        ],
        "host": "my-laptop"
    },
    "deploy": {
        "install": {
            "commands": [
                "chmod +x count_to_three"
            ]
        },
        "run": {
            "commands": [
                "./count_to_three"
            ],
            "autoRestart": false
        },
        "target": {
            "ids": [
                "my-laptop"
            ],
            "tags": null
        },
        "match": {
            "ids": [
                "my-laptop"
            ],
            "tags": null,
            "list": [
                "my-laptop"
            ]
        }
    }
}
```