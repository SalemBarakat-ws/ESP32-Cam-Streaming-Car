# ESP32-CAM Remote-Controlled Car

## Project Overview

This project is a compact remote-controlled car built around the
**ESP32-CAM AI Thinker** development board. It combines a wireless
control system with an onboard camera, allowing the vehicle to be
operated through a web interface while its surroundings are viewed
through a live camera stream.

The ESP32-CAM acts as the main controller. After powering on, it
initializes the camera, connects to the configured Wi-Fi network, and
starts an HTTP camera server. The board then provides a local IP address
that can be entered into a web browser to access the project's
interface.

The project demonstrates how an inexpensive microcontroller with
built-in Wi-Fi and camera support can be used as the foundation for a
small robotics platform. It brings together embedded systems, wireless
communication, camera streaming, motor control, and practical hardware
construction.

## How the System Works

The project can be understood as three connected subsystems:

1.  **Vision subsystem:** The ESP32-CAM captures images using its
    onboard camera and makes the camera stream available through the web
    server.
2.  **Wireless and control subsystem:** The ESP32-CAM connects to a
    Wi-Fi network. A user on the same network accesses the board through
    its local IP address and uses the web interface.
3.  **Drive subsystem:** The ESP32-CAM's motor-control GPIO pins provide
    logic signals to the motor-driving circuit, which controls the car's
    movement.

### Operating Sequence

1.  Power is supplied to the ESP32-CAM and the vehicle's motor circuit.
2.  The ESP32-CAM initializes its camera using the AI Thinker camera pin
    configuration.
3.  The board connects to the Wi-Fi network using the credentials
    configured in the sketch.
4.  The camera web server starts.
5.  The local IP address is displayed in the Serial Monitor.
6.  The user opens that IP address in a browser connected to the same
    network.
7.  The browser interface provides access to the camera stream and the
    control functions implemented by the project.

## Hardware Overview

### Main Controller: ESP32-CAM (AI Thinker)

The ESP32-CAM is the central electronic component. It combines a
microcontroller, Wi-Fi connectivity, and a camera interface on one
compact board. In this project, it is responsible for:

-   Initializing and operating the camera.
-   Connecting the car to the wireless network.
-   Hosting the web server used to access the project.
-   Providing GPIO signals for the motor-control circuit.
-   Controlling the onboard flash LED through its assigned GPIO.

The sketch uses the **AI Thinker ESP32-CAM** camera pin configuration. A
compatible board selection and an appropriate upload method are required
when programming the module.

### Camera

The onboard camera provides the visual feedback needed to monitor the
car remotely. The sketch configures the camera to capture JPEG images
and selects image settings according to whether PSRAM is available. This
allows the camera configuration to account for the memory resources of
the board.

### Motor-Driving Circuit

The ESP32-CAM does not directly provide the current required to drive DC
motors. The motor-driving circuit acts as the interface between the
controller's low-current GPIO signals and the motors' power supply. It
receives control signals from the ESP32-CAM and switches the motor power
accordingly.

Use a suitable motor driver or H-bridge circuit for the motors installed
on the vehicle. The exact driver model and wiring should match the
physical build.

### DC Motors and Chassis

The DC motors provide the mechanical movement of the car. They are
mounted to the chassis and connected to the motor-driving circuit. The
chassis supports the electronics and mechanical components, keeping the
vehicle assembled as one mobile platform.

### Power Supply

The ESP32-CAM and motors require a stable power arrangement. Motors can
draw substantially more current than the controller, particularly during
startup or when the wheels are obstructed. The motor supply must be
suitable for the motors and driver, and the ESP32-CAM must receive the
voltage and current required by its board.

Do not connect a motor directly to an ESP32 GPIO pin. Check the power
and grounding arrangement before operating the vehicle.

## GPIO Assignments

The main sketch defines the following motor-control and LED pins:

  Function                          ESP32-CAM GPIO
  ------------------------------- ----------------
  Left motor backward (`gpLb`)              GPIO 2
  Left motor forward (`gpLf`)              GPIO 14
  Right motor backward (`gpRb`)            GPIO 15
  Right motor forward (`gpRf`)             GPIO 13
  Flash LED (`gpLed`)                       GPIO 4

The camera is configured with the AI Thinker ESP32-CAM pin mapping in
the main sketch. These assignments should be checked against the actual
board and wiring before use. Some ESP32-CAM pins have boot-strapping or
onboard peripheral functions, so changing the wiring may affect startup
or camera operation.

## Software and Project Files

The project is organized into three main source files:

``` text
ESP32-CAM-RC-Car/
├── ESP32-CAM-RC-Car.ino   # Main setup, camera configuration, Wi-Fi and GPIO setup
├── app_httpd.cpp          # HTTP server and camera web-server functionality
├── camera_index.h         # Embedded browser interface data
└── README.md              # Project documentation
```

### Main Arduino Sketch

The `.ino` file configures the camera, sets the motor and LED pins as
outputs, connects to Wi-Fi, starts the camera server, and prints the
board's IP address to the Serial Monitor.

### `app_httpd.cpp`

This file contains the HTTP server implementation used by the ESP32-CAM
to provide the camera service and handle web requests.

### `camera_index.h`

This file stores the web interface as embedded, compressed data. Keeping
the interface in the firmware allows the ESP32-CAM to serve the page
directly rather than depending on a separately hosted website.

## Setup and Operation

### Requirements

-   ESP32 board support installed in the Arduino IDE.
-   ESP32-CAM AI Thinker board.
-   A compatible USB-to-serial programmer or ESP32-CAM programming
    adapter.
-   The vehicle's motor driver, motors, chassis, and suitable power
    supply.
-   A Wi-Fi network accessible to both the ESP32-CAM and the device used
    to control it.

### Uploading the Project

1.  Install the ESP32 board package in the Arduino IDE.

2.  Place all three source files in the same Arduino project folder.

3.  Open the main `.ino` file.

4.  Select a compatible ESP32-CAM board configuration.

5.  Enter the Wi-Fi network details in the sketch:

    ``` cpp
    const char* ssid = "YOUR_WIFI_NAME";
    const char* password = "YOUR_WIFI_PASSWORD";
    ```

6.  Connect the ESP32-CAM using the appropriate programming adapter and
    upload the firmware.

7.  Open the Serial Monitor and wait for the board to connect.

8.  Copy the local IP address printed by the ESP32-CAM into a browser on
    a device connected to the same Wi-Fi network.

**Security note:** Do not commit real Wi-Fi passwords to a public GitHub
repository. Replace them with placeholders before publishing.

## Project Interpretation

This project illustrates the integration of a camera-equipped
microcontroller with a mobile robotic platform. Rather than treating the
camera, controller, and motors as separate components, the design
connects them into one system:

-   The camera provides visual information about the car's surroundings.
-   Wi-Fi provides the communication link between the car and the remote
    user.
-   The web server makes the camera and supported controls accessible
    through a browser.
-   The ESP32-CAM coordinates the electronic functions through its
    software and GPIO pins.
-   The motor driver translates the controller's signals into the
    electrical power needed by the motors.
-   The chassis and mechanical assembly turn the electronic system into
    a moving vehicle.

The key idea is to use the ESP32-CAM as both the camera interface and
the main control platform. This reduces the need for a separate camera
module and a separate wireless controller, making the design suitable
for a compact educational robotics project.

## Testing and Troubleshooting

-   **The board does not connect to Wi-Fi:** Check the network name and
    password, signal strength, and the Serial Monitor output.
-   **The web page does not open:** Confirm that the phone or computer
    is connected to the same network and that the IP address is correct.
-   **The camera does not initialize:** Check the selected board
    configuration, camera model, camera connections, and available PSRAM
    settings.
-   **The motors do not respond correctly:** Check the GPIO wiring,
    motor-driver connections, motor supply, and common ground.
-   **The ESP32-CAM resets when the motors run:** Check whether the
    power supply can provide enough current and whether motor noise or
    voltage drops are affecting the controller.

## Safety and Practical Notes

-   Never power DC motors directly from ESP32 GPIO pins.
-   Use a motor driver rated for the motors' voltage and current.
-   Provide a stable supply for the ESP32-CAM and an appropriate supply
    for the motors.
-   Check polarity and wiring before connecting the battery or adapter.
-   Keep loose wires away from wheels and moving parts.
-   Test the car with its wheels raised before running it on the ground.
-   Keep Wi-Fi credentials private and avoid exposing an unsecured
    control interface to the public internet.

## Project Contribution

The project includes the physical construction and assembly of the car,
installation of its electronic components, and integration of the
hardware into a working prototype. The software files provide the
camera, Wi-Fi, web-server, and GPIO functionality used by the assembled
system.

## Conclusion

The ESP32-CAM RC car is an example of a small connected robotics system.
It combines wireless communication, live visual monitoring, embedded web
functionality, and motorized movement in a single prototype. The project
provides a practical demonstration of how microcontrollers and
supporting electronic hardware can be integrated to create an
interactive remote-controlled vehicle.
