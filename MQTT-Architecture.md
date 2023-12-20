

# Overview

![archTupper](https://github.com/diegoavellanedat17/tupper-iot/assets/48260188/3dc9f901-a155-4b2a-907c-57e84092be62)

This documentation provides an overview of the Tupper IoT Project. The project involves a simulated environment with multiple 'tuppers' (containers), each uniquely identified by an ID. For simulation purposes, we are using three tuppers with the following IDs: 123456, 234567, 345678.

# MQTT Topics
Each tupper communicates via MQTT, a lightweight messaging protocol for small sensors and mobile devices. For each tupper, there are two main# 

## 1. Status Topic
Topic Format: tupperiot/device/[TUPPER_ID]/status
Payload: ON or OFF
Retain Flag: Yes
Last Will: The payload is set to OFF
This topic is used to indicate whether a particular tupper is active (ON) or inactive (OFF). The message is a retained message, meaning the most recent status will be immediately available to any client that subscribes to the topic.

Example:
For the tupper with ID 234567, the topic would be tupperiot/device/234567/status.

## 2. Measurement Topic
Topic Format: tupperiot/device/[TUPPER_ID]/measurement
Payload: Measurement data (e.g., temperature, fill level)
Retain Flag: Yes
The measurement topic is used to publish the current measurement data from the tupper. These messages are also retained. It's important to note that measurements should be considered valid only when the tupper's status is ON. If the tupper's status is OFF, the measurement data should be disregarded as it might not reflect the current state.

Example:
For the tupper with ID 345678, the topic would be tupperiot/device/345678/measurement.

# Subscribing to Topics
To receive updates from the tuppers, clients need to subscribe to the relevant MQTT topics. Here’s how to subscribe:

# Subscribing to Status Topic
To subscribe to the status topic of a specific tupper, you need to know its ID. Use the following topic format for subscription:


`tupperiot/device/[TUPPER_ID]/status`

Replace [TUPPER_ID] with the actual ID of the tupper.

Subscribing to Measurement Topic
Similarly, to subscribe to the measurement data of a tupper, use:

`tupperiot/device/[TUPPER_ID]/measurement`
Again, replace [TUPPER_ID] with the specific ID of the tupper.

## Best Practices
Always check the status of a tupper before considering its measurement data.
If a tupper's status is OFF, ignore its measurement data until the status changes to ON.
Ensure your client handles retain messages correctly to get the most recent status and measurement data upon subscription.

# Conclusion
The Tupper IoT Project demonstrates a practical implementation of MQTT for device management and data acquisition. By following the outlined topic structure and subscription guidelines, you can effectively monitor and analyze the data from each tupper.
