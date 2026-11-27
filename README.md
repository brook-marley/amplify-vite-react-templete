## Discord Integration

I chose to integrate Discord into my IoT project to make it easier to monitor temperature and humidity without having to log in to AWS every time.

### How It Works

I started by creating a webhook in my Discord server called `IoTBrook`. I then created an AWS Lambda function called `SendTemperatureToDiscord`.

When the ESP32 reads temperature and humidity from the DHT11 sensor, the measurements are sent via MQTT to AWS IoT Core using the topic `sensors/temperature`.

I created an IoT rule called `StoreTemperatureData`. This rule stores the measurements in DynamoDB and also triggers the Lambda function, which sends the data to Discord through the webhook.

### Data Flow

```mermaid
graph TD
    A[DHT11 Sensor] --> B[ESP32]
    B -->|MQTT over TLS| C[AWS IoT Core]
    C --> D[IoT Rule]
    D --> E[DynamoDB]
    D --> F[AWS Lambda]
    F -->|Webhook| G[Discord]
    C --> H[Amplify IoT Rule]
    H --> I[Amplify Lambda]
    I --> J[Amplify Dashboard]
```


### Security

To secure the communication between the ESP32 and AWS, I use TLS encryption and certificates. I also stored the Discord webhook URL as an environment variable in AWS Lambda instead of including it directly in the source code. This keeps the webhook URL private and prevents it from being exposed on GitHub.

### Results

I tested the integration by starting my ESP32 and checking whether the measurements appeared in Discord. I was able to see the temperature, humidity and device ID directly in my Discord channel.

The integration works automatically and makes it easy to monitor sensor measurements without accessing the AWS console.

By integrating Discord, I also fulfil the assignment requirement of sending collected sensor data to an external API. <img width="1784" height="1348" alt="discord-screenshot" src="https://github.com/user-attachments/assets/b35d2d57-6512-4ef7-add2-e943e37e7735" /> <img width="2856" height="1488" alt="Amplify" src="https://github.com/user-attachments/assets/682e1551-f130-4f09-aecd-bc3a6821fc13" />


