Welcome to the nodejs_ble_data_retriever wiki!

This repository is made for the H2 project in University of Bologna in Cesena related to Pervasive Computing and Laboratorio Sistemi Software.

This part run on a Raspberry Pi 3 and it is focused on retrieving data from a ble sensor (in particular we have made [this](https://github.com/ste93/nodejs_ble_data_retriever))

It uses the noble and moment packages and it works mostly via callbacks: 
at first it starts checking if a ble module is available and if there is it begin the discovery of ble devices. From then it checks each device that enter and exit its network and if it was already connected it starts the connection, otherwise it prints a list of available devices on the screen and it waits for an user input (the name of the device it wants to connect) After the selection of the device the program automatically starts retrieving data.