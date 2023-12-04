# Tupper IoT 🌐📊

## Overview

Tupper IoT is an innovative project designed to measure and monitor the percentage of volume for various products. 📏 The primary goal is to capture real-time data and publish it to an MQTT broker, enabling seamless integration with other IoT systems and applications.

## Features

- **Percentage Volume Measurement**: Accurately measures the percentage of volume for different products.
- **MQTT Integration**: Publishes data to an MQTT broker for easy accessibility.
- **Real-time Monitoring**: Provides up-to-the-minute insights into product volumes.
- **Versatile Applications**: Suitable for a wide range of industries and use cases.

## Getting Started

Follow these simple steps to connect your Tupper IoT device to the MQTT broker:

### Step 1: Obtain Tupper IoT Device

Acquire a Tupper IoT device, ensuring it is properly configured and connected to the network.

### Step 2: Configure MQTT Settings

Access the Tupper IoT device settings and configure the following MQTT parameters:

- **Broker Address**: Provided by developer
- **Port**: Provided by developer
- **Username and Password**: If required for authentication, provide the appropriate credentials.

### Step 3: Connect to MQTT Broker

Establish a connection between the Tupper IoT device and the MQTT broker using the configured settings.

## Topic Structure

For MQTT communication in Tupper IoT, topics serve as channels for devices to exchange information. The topics can be structured based on the unique identifier or name of each Tupper IoT device. A suggested format is:

#### Topic Format:

tupperiot/device/{unique_identifier}/measurement


Replace `{unique_identifier}` with the actual unique identifier of the Tupper IoT device.

### Example Topics:

- For Tupper with serial number "123456":
  - Topic for publishing data: `tupperiot/device/123456/measurement`

## Subscription

To subscribe to the data published by a specific Tupper IoT device or multiple devices, use the following subscription format, incorporating a wildcard for the unique identifier:

#### Subscription Format:

tupperiot/device/+/measurement


### Example Subscription:

- Subscribe to all Tupper IoT devices' measurements: `tupperiot/device/+/measurement`

This subscription will capture data from all Tupper IoT devices under the `tupperiot/device/` topic hierarchy.

Feel free to adapt these topic structures and subscription formats based on your specific requirements and naming conventions.


### Step 4: Example Payload

Once connected, the Tupper IoT device will publish data in the following JSON format:

```json
{
  "product": "Product_Name",
  "percentage_volume": 45.6,
  "timestamp": "2023-12-03T12:34:56Z"
}
