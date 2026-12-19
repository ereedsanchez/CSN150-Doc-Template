# Cybersecurity: CSN150

## Project: ESP32-CAM Setup, Wi-Fi Scanner, and Wi-Fi Access Point

## Purpose

The purpose of this project is to set up the ESP32-CAM using the Arduino IDE, scan nearby Wi-Fi networks, and create a Wi-Fi Access Point with a working camera webpage.

## Equipment

- ESP32-CAM AI Thinker
- USB Micro USB data cable
- Computer running Windows 11
- Phone or laptop to connect to the ESP32 Wi-Fi network

## Software and Tools

- Arduino IDE
- ESP32 board package by Espressif Systems
- GitHub

## Links to Documentation and Tools

- [ESP32-CAM Access Point Tutorial](https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/)
- [ESP32-CAM Camera Tutorial](https://lastminuteengineers.com/getting-started-with-esp32-cam/)
- [Professor's GitHub Template](https://github.com/ereedsanchez/CSN150-Doc-Template)
- [My GitHub Repository](https://github.com/elhadjimodoudiagne-ship-it/CSN150-Doc-Template)

## AI Tools Used

- ChatGPT for help with understanding the code and troubleshooting errors.

## Steps I Followed

### Part 1: ESP32 Setup and Wi-Fi Scanner

1. Created a GitHub account and forked the professor's repository.
2. Installed Arduino IDE on my Windows laptop.
3. Connected the ESP32-CAM to my laptop using the USB adapter.
4. Selected COM8 as the communication port.
5. Installed ESP32 board support in Arduino IDE.
6. Selected AI Thinker ESP32-CAM as the board.
7. Created and uploaded the Blink sketch.
8. Successfully made the ESP32-CAM LED blink.
9. Uploaded the WiFiScan sketch.
10. Opened the Serial Monitor at 115200 baud and scanned nearby Wi-Fi networks.

### Part 2: ESP32-CAM Wi-Fi Access Point

1. Opened my ESP32-CAM CameraWebServer project.
2. Modified the Wi-Fi code to use Access Point mode.
3. Created a custom Wi-Fi network name and password.
4. Used `WiFi.softAP()` to make the ESP32 create its own Wi-Fi network.
5. Uploaded the modified code to the ESP32-CAM.
6. Opened the Serial Monitor and confirmed that the Access Point started successfully.
7. Confirmed that the ESP32 IP address was `192.168.4.1`.
8. Connected my laptop to the ESP32-CAM Wi-Fi network.
9. Opened `http://192.168.4.1` in the browser.
10. Successfully opened the ESP32-CAM camera webpage.

## Problems and Solutions

**Problem 1: Camera initialization error**

The Serial Monitor displayed:

`Camera probe failed with error 0x105 (ESP_ERR_NOT_FOUND)`

**Solution:** I checked the ESP32-CAM board selection and camera configuration. I used the CameraWebServer project with the correct AI Thinker camera configuration. The camera webpage eventually worked.

**Problem 2: ESP32 Wi-Fi connection code**

Initially, the project used `WiFi.begin()` to connect to an existing Wi-Fi network.

**Solution:** For the Access Point project, I changed the code to `WiFi.softAP()` so the ESP32 could create its own Wi-Fi network.

**Problem 3: Incorrect IP address displayed**

The Serial Monitor displayed `0.0.0.0` in the camera connection message.

**Solution:** I changed `WiFi.localIP()` to `WiFi.softAPIP()` to display the correct Access Point IP address.

## Final Report

I successfully completed the ESP32-CAM setup and Wi-Fi projects. I learned how to install the ESP32 board package, upload sketches, scan nearby wireless networks, and create a Wi-Fi Access Point.

I also learned how to connect a laptop to the ESP32's Wi-Fi network and access the camera webpage using its IP address, `192.168.4.1`.

This project helped me improve my understanding of wireless networking, ESP32 programming, and troubleshooting.


