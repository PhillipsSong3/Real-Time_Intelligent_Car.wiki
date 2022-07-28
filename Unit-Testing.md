The unit test can be divided into two parts, the driver part of the cart via the I2C protocol and the remote control part via socket communication. The main test code is located in the “test” file.

## test of motor
Open the terminal in Raspberry PI. Then run the motortest.cpp. The specific code to operate the file has already been shown on the home page. This test file tests all of the car's motions including forward, backward, left turn, right turn and stop. We find the car can do all the correct actions, which means that the motor part of the code including the motor code and PCA9685 drive code test are successful.


## test of socket communication

Open the client project in the QT creator design software and run test_socket.cpp in the Raspberry Pi terminal.
After clicking connect button the interface shows that the connection was successful, which turns from "OFF" to "ON" and the Raspberry Pi's terminal outputs that each step of the socket communication was successfully connected.

<img width="254" alt="截屏2022-07-28 19 45 58" src="https://user-images.githubusercontent.com/98277076/181614491-7865f66b-b0d6-4bec-892d-f6e8c447cf46.png">

![IMG_8356](https://user-images.githubusercontent.com/98277076/181615202-ab2e9830-d96c-488d-b69a-6a54f9debfa0.PNG)

