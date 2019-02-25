This page demonstrates the usage of Deployment Manager's API to perform a simple deployment on a target device. 

#### 1. List Targets
GET http://localhost:8080/targets
```json
{
  "total": 1,
  "items": [
    {
      "id": "my-laptop",
      "tags": [
        "dev",
        "macOS",
        "amd64"
      ],
      "updatedAt": 1551102080782
    }
  ],
  "page": 1,
  "perPage": 100
}
```
The above response consists of one target only. This means that there is only one target registered to the manager. We can address this device by it's name `my-laptop` or by one of the tags `dev` `macOS` `amd64`.

#### 2. Make a deployment order
We would like to deploy a Go file along with some configuration files, build it on the target itself, and then execute it.

The source files are:
* ./package/count_to_three.go
* ./package/config.json

Since these files are available on the same server that the manager is running, we can simply provide the path to the files relative to the manager's execution directory. If the files were located elsewhere, we had to compress them in Zip format and pass them as a Base64 encoded string.

The API supports both YAML and JSON formats. Here, we write and submit YAML:
POST http://localhost:8080/orders
```yaml	
source:
  paths: # we provide the path to the whole directory (for convenience)
    - package
  #zip: <base64-string>

deploy:
  install:
    commands: # build the file
      - go build package/count_to_three.go

  run:
    commands: # execute it
      - ./count_to_three

  target:
    ids:
    tags: # target the device using the dev tag
      - dev

# status info is sent all the time, but we need all the logs
debug: true
```	
The response is:
```json
{
   "id":"d0b734f2-b388-4a49-883b-e5753b597888",
   "debug":true,
   "createdAt":1551104013971,
   "build":null,
   "deploy":{
      "install":{
         "commands":[
            "go build package/count_to_three.go"
         ]
      },
      "run":{
         "commands":[
            "./count_to_three"
         ],
         "autoRestart":false
      },
      "target":{
         "ids":null,
         "tags":[
            "dev"
         ]
      },
      "match":{
         "ids":null,
         "tags":[
            "dev"
         ],
         "list":[
            "my-laptop"
         ]
      }
   }
}
```
We get the order ID and see that the order has matched our target: `my-laptop`
	
Following the successful submission, the manager compresses the source files, sends the to the target, and executes the deployment commands.

#### 3. See logs