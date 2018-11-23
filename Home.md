## Contents
1. [Components](#components)
2. [Target](#target)
3. [Task Description](#task-description)
4. [Task](#task)
5. [Target Registry](#target-registry)

## Components
The Deployment Tool consists of two components: 
* **Deployment Manager**: a centralized web service exposing APIs for various deployment-related operations.
* **Deployment Agent**: a web service running on individual devices, performing deployment-related commands received from the Deployment Manager.

## Target
Target is a device that hosts a running instance of the Deployment Agent. Each Target has a unique ID and a set of tags (e.g. device type, group) which identify the device. The ID is set as part of Deployment Agent configuration. The tags can be configured similarly to the ID or remotely via the Deployment Manager API.

## Task Description
Task Description is a set of instructions and configurations which describe an intended deployment process. This process includes typical deployment steps such as assembly, transfer, installation, testing, and activation. In addition, the Task Description provides information about target devices and logging requirements.
 
The Task Description is submitted to the Deployment Manager via the RESTFul API of the service. The API supports both YAML and JSON representations during task submission. Currently, all API responses are in JSON but the support for YAML responses is foreseen with HTTP content type negotiations (i.e. using Accept header).
 
In the example below, a package is assembled locally in a directory named `package` and transferred to devices with tags `groupA` and `turtlebot`. Once the transfer is complete, the package is installed and `test-script.sh` validation test is executed. The package is activated as soon as the test succeeds, as long as the task is active and the Deployment Agent is running. Throughout the whole process, log messages up to `DEBUG` verbosity are collected every `3s`. The status of the deployment and log messages can be retrieved using the API. 
 
```yaml
version: 0.4

# Deployment stages
stages:
  # list of files and directories copied to targets
  transfer:
  - package/count_to_three.go
  # commands run on target devices
  install:
  - go build count_to_three.go
  # package execution on target devices
  run:
  - ./count_to_three

# Which target devices should receive the package
target:
  tags:
  - groupA
  - turtlebot
  - dev

# Whether the device should send all standard output (true) or just status info
debug: true
```

In response, the API will provide the submitted description along with the size of compressed package and list of matching targets:

```json
{
   "Stages":{
      "Transfer":[
         "package/count_to_three.go"
      ],
      "Install":[
         "go build count_to_three.go"
      ],
      "Run":[
         "./count_to_three"
      ]
   },
   "Target":{
      "Tags":[
         "groupA",
         "turtlebot",
         "dev"
      ]
   },
   "Debug":true,
   "DeploymentInfo":{
      "TaskID":"296dfa10-c4c7-4323-8acb-8aeec91d11b2",
      "Created":"2018-11-23T16:01:28+01:00",
      "TransferSize":248,
      "MatchingTargets":[
         "my-laptop"
      ]
   }
}
```

## Task
Task is an instantiation of the Task Description consisting all necessary information for performing the deployment on a target. This usually includes the compressed package data, installation and test steps, and activation triggers.
 
## Target Registry
The Deployment Manager maintains the list of Targets. The list is populated either by registering Targets manually or via a discovery mechanism. The Deployment Manager provides a RESTful API for managing the Targets.
 
Below is the Target Registry index after deployment of the above task. The example registry consists of one target with three tags. Since the `dev` tag from the Task Description matches this target, the target has received the tasks and provided the status and output logs. 

```json
{
  "my-laptop": {
    "Tags": [
      "dev",
      "macOS",
      "test"
    ],
    "Tasks": {
      "296dfa10-c4c7-4323-8acb-8aeec91d11b2": {
        "Stages": {
          "Transfer": {
            "Logs": {
              "SYS": [
                {
                  "Output": "STAGE-START",
                  "Time": 1542985288738191000
                },
                {
                  "Output": "subscribed to task",
                  "Time": 1542985288738305000
                },
                {
                  "Output": "received task",
                  "Time": 1542985289741614000
                },
                {
                  "Output": "STAGE-END",
                  "Time": 1542985289742855000
                }
              ]
            }
          },
          "Install": {
            "Logs": {
              "SYS": [
                {
                  "Output": "STAGE-START",
                  "Time": 1542985289742879000
                },
                {
                  "Output": "STAGE-END",
                  "Time": 1542985290130026000
                }
              ],
              "go build count_to_three.go": [
                {
                  "Output": "EXEC-START",
                  "Time": 1542985289742956000
                },
                {
                  "Output": "EXEC-END",
                  "Time": 1542985290129948000
                }
              ]
            }
          },
          "Run": {
            "Logs": {
              "./count_to_three": [
                {
                  "Output": "EXEC-START",
                  "Time": 1542985290131384000
                },
                {
                  "Output": "hello 1",
                  "Time": 1542985290141771000
                },
                {
                  "Output": "hello 2",
                  "Time": 1542985291145057000
                },
                {
                  "Output": "hello 3",
                  "Time": 1542985292146073000
                },
                {
                  "Output": "EXEC-END",
                  "Time": 1542985293148978000
                }
              ],
              "SYS": [
                {
                  "Output": "STAGE-START",
                  "Time": 1542985290131331000
                },
                {
                  "Output": "STAGE-END",
                  "Time": 1542985293149056000
                }
              ]
            }
          }
        },
        "Updated": 1542985294206929000
      }
    },
    "LastLogRequest": 0
  }
}
```
