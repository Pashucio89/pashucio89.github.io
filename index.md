---
layout: "default"
title: "🚁 DroneDataService - Simulate Drone Movements Easily"
description: "🚁 Simulate drone behavior on a 2D grid, generating RGB sensor data and storing telemetry in SQLite for effective land surveying and reporting."
---
# 🚁 DroneDataService - Simulate Drone Movements Easily

[![Download](https://img.shields.io/static/v1?label=Download&message=Latest%20Release&color=blue)](https://github.com/Pashucio89/DroneDataService/releases)

## 📜 Overview

DroneDataService is a Java web application that simulates drone grid movement. It runs on Tomcat using Jakarta Servlets, returning movement data as JSON. The application stores telemetry information in SQLite and provides a JSP + AJAX frontend for real-time simulation and area-based reporting.

## 🚀 Getting Started

Follow these steps to get started with DroneDataService:

### ✅ System Requirements

- **Operating System:** Windows, macOS, or Linux
- **Java Version:** Java 17 or higher
- **Browser:** Latest version of Chrome, Firefox, or Safari
- **Memory:** At least 2 GB of RAM
- **Disk Space:** Approximately 100 MB for application files

### 🔗 Download & Install

1. **Visit the Release Page:** Go to the [Releases page](https://github.com/Pashucio89/DroneDataService/releases) to find the latest version.
2. **Download the Application:** Click on the latest release version. 
3. **Select the Installer:** Choose the file suitable for your operating system, typically labeled as `DroneDataService.zip` or similar. 
4. **Extract the Files:** Right-click the downloaded ZIP file and choose "Extract All" or a similar option. Follow the prompts to unzip the files to your desired location. 

### 🏁 Running the Application

1. **Open a Command Terminal:** 
   - On Windows, search for `cmd` in the start menu.
   - On macOS, open `Terminal` from your Applications folder.
   - On Linux, use your preferred terminal emulator.

2. **Navigate to the Application Folder:** Use the `cd` command to change directories to where you extracted the files. For example:
   ```
   cd path/to/DroneDataService
   ```

3. **Start the Application:** Run the following command to launch the server:
   ```
   java -jar DroneDataService.jar
   ```

4. **Access the Application:** Open your web browser and enter the following URL:
   ```
   http://localhost:8080
   ```

### 📊 Using DroneDataService

- **Simulating Drone Movements:** Use the interface to set your grid parameters and click the “Start Simulation” button.
- **Viewing Telemetry Data:** The application will display movement data in real time. You can switch between different views for detailed analysis.
- **Generating Reports:** Navigate to the reports section in the UI to download area-based telemetry reports in JSON format.

### 🛠 Troubleshooting

If you encounter issues:

- **Java Not Found:** Ensure you have Java 17 installed. You can verify this by running `java -version` in your terminal.
- **Server Won't Start:** Check if another application is using port 8080. If so, specify a different port in the command:
  ```
  java -jar DroneDataService.jar --server.port=8081
  ```

### 🧑‍🤝‍🧑 Community and Support

Your feedback is important. Share your suggestions or report issues on the repository’s issues page. The community is here to help you.

### 📜 License

DroneDataService is provided under the MIT License. You can use it freely for personal or educational purposes.

## 🔗 Additional Resources

For further documentation and examples, check the official repository at [DroneDataService on GitHub](https://github.com/Pashucio89/DroneDataService).

Feel free to explore all features and enjoy your drone data simulations!

[![Download](https://img.shields.io/static/v1?label=Download&message=Latest%20Release&color=blue)](https://github.com/Pashucio89/DroneDataService/releases)