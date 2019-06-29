The CPSwarm Deployment Tool is a lightweight software update and monitoring system for resource-constrained IoT devices. It aims to provide secure, practical, and easy to use utilities for over-the-air (OTA) provisioning of software on small computers (e.g. Raspberry Pi or other device with ARM/x86 architecture). The project is under active development and not ready for production.

![CPSwarm Deployment Tool - Conceptual Diagram](https://raw.githubusercontent.com/wiki/cpswarm/deployment-tool/figures/deployment-tool-concept.svg)

## Contents
1. [Components](#components)
2. [Terminology](#terminology)
3. [API](#api)
4. [Example](#example)

## Components
The Deployment Tool consists of two components: 
* **Deployment Manager**: a centralized web service exposing APIs for various deployment-related operations.
* **Deployment Agent**: a web service running on individual devices, performing deployment-related commands received from the Deployment Manager.

## Terminology
### Target
Target is a device that hosts a running instance of the Deployment Agent. Each Target has a unique ID and a set of tags (e.g. device type, group) which identify the device. The ID is set as part of Deployment Agent configuration. The tags can be configured similarly to the ID or remotely via the Deployment Manager API.

### Order
Order is a set of instructions and configurations for an intended deployment process. This process includes typical deployment steps such as assembly, transfer, installation, testing, and activation. In addition, the Order provides information about target devices and logging requirements.

## API
The RESTful API is documented using the OpenAPI specification and is available on [Swagger Hub](https://app.swaggerhub.com/apis-docs/farshidtz8/deployment-tool).

Web clients can receive live events over WebSockets from the [Events API](https://github.com/cpswarm/deployment-tool/wiki/Events).

## Example
Usage examples are available [here](Examples).