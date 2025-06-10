After learning how to fully utilise all of these on a simple Arduino model and on a more capable PLC we decided to go for our initial plan of monitoring the wattage that is quite cheap and easy to implement.  
Given that we could not access the electrical panel a professor helped out and gave us the following task requirements:

1. **Arduino/Measurement & Communication**

   Send the measured current values via Modbus RTU/RS485 to Ignition SCADA. The code we used for this would then be used to make a new code that is unavailable to us, which he used to make a new setup. We will try to acquire the full setup that he eventually used.

2. **Ignition SCADA Interface — Display & Processing**

   - **Receive currents for each channel** (e.g., Switch 1, Switch 2, Switch 3) via Modbus.  
   - **Convert Amps to Watts:**  
     Formula:  
     ```
     Watts = Amps × 220V
     ```  
   - **For each switch, display both Amps and Watts output.**  
   - **Aggregate Values:**  
     - Total Amps = sum of all measured currents.  
     - Total Watts = sum of all calculated watts.  
   - **Live Monitoring:**  
     - Show live, real-time value of power used (Total Watts) on a digital display.  
     - Display live graph of Total Watts over time that stores all of the values that have ever been processed inside of Ignition.

3. **Energy Consumption Tracking (Daily)**

   **kWh Consumed Today:**  
   - Accumulate total energy used since midnight (00:00) for the current day.  
   - Formula: Integrate (sum) the watts over time, convert to kWh.  
   - Display the current day’s kWh (resets every 24 h).

   **Database Storage:**  
   - Store the following data, per day:  
     - All current readings per channel.  
     - All calculated wattages.  
     - Total kWh consumed for the day.  
   - Enable querying historic daily data for further analysis.

---

As per our documentation so far we created a [new Arduino project](https://github.com/banica/metering/blob/main/ArduinoModbus485_FinalProject_RealWorldUse.ino) that used this code to send information through Modbus. We knew that the setup involved 3 switches so we made an array of 3 values in mA that would then be converted to A inside of Ignition. One of the values increments up until it reaches 1800 mA and then drops back to 1600, repeating this cycle so we could see the graph moving (in the attached picture you can see the wattage rising and falling repetitively, per the nature of our code):

```cpp
// download library: https://github.com/smarmengol/Modbus-Master-Slave-for-Arduino/releases/tag/Release1

#include <ModbusRtu.h>

// Assign the Arduino pin connected to RE-DE on the RS-485 transceiver
#define TXEN 4

// Data array for Modbus network sharing (now 8 registers)
// We'll have register 0 increment by 1 each loop.
uint16_t au16data[3] = {0, 0, 0};

/**
 *  Modbus object declaration
 *  u8id       : node‐ID (0 = master, 1..247 = slave)
 *  port       : serial port
 *  u8txenpin  : 0 for RS-232/USB-FTDI, or any pin >1 for RS-485
 */
Modbus slave(1, Serial, TXEN); // This is slave @1 on RS-485

void setup() {
  Serial.begin(9600);  // Baud rate 9600
  slave.start();
  au16data[0] = 1250; // mA
  au16data[1] = 1400;
  au16data[2] = 1600;
}

void loop() {
  // Poll the Modbus network, sharing all registers
  if (au16data[0] < 1800)
    au16data[0]++;
  else
    au16data[0] -= 200;

  slave.poll(au16data, 3);
  delay(500);
}

````

This is the wiring layout we used to establish the Modbus connection:
![485_Arduino_Wiring](https://github.com/banica/metering/blob/main/images/Modbus_Max485_wiring.png)

---

After fully establishing how exactly we can transmit the data through Ignition, we made an OPC UA connection to the Arduino inside of the Ignition Gateway, checked that the values were being read (inside of the **Config > OPC > OPC Quick Client**), as seen in the picture below:
![OPCQuickClient](https://github.com/banica/metering/blob/main/images/OPC_Quick_Client.jpg)

---

We started learning how to create an SQL database; we chose to use MySQL. For the best possible outcome we decided to follow the related courses inside of the [Inductive University](https://inductiveuniversity.com/courses/ignition/databases-in-ignition/8.1)

Now, after creating a fully working database, we had everything we needed to put it all together into our project, which came out looking like this, all inside of the Ignition Designer:

![FinalUI](https://github.com/banica/metering/blob/main/images/Final_Project_UI_Designer.jpg)

---

For more details and inspecting, this is where you can [download our project](https://1drv.ms/u/c/782F670E281C8E08/EVZ-P7fqvdFIoFeuCgVRPxoBC6lUiX6gxy8QFT7uZWsqbg?e=Sf5owe) and try this for yourself (it is inside of a VM for better reproducibility and all of the passwords and users are assigned as "admin").

We also wanted to include [this tutorial](https://youtu.be/EzHFfa5Ez9o) that will help you set up our VM on your own hardware.