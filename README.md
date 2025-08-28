# Smart-Cooling-system-for-Electronic-Devices

A mini-project for **Electronics Thermal Management (21MEO113JA)** at  
**SRM Institute of Science and Technology, Kattankulathur**.

This project demonstrates an **Arduino-based cooling system** that automatically adjusts the speed of a **DC fan** based on real-time temperature readings using the **DS18B20 sensor**. The temperature and fan speed are displayed on an **OLED screen**.

---

## 🚀 Features
- Automatic fan speed control using **PWM**.
- Real-time **temperature monitoring**.
- **OLED display** for temperature and fan speed visualization.
- Protects electronic devices from overheating.

---

## 🛠️ Components
- Arduino Uno (ATmega328P)
- DS18B20 Temperature Sensor
- 12V DC Cooling Fan
- MOSFET IRF540
- 9V Battery
- 0.96-inch OLED Display (I2C)
- Breadboard, jumper wires, 4.7kΩ resistor

Detailed BOM in [hardware/Components_List.md](hardware/Components_List.md)

---

## 📋 Algorithm
1. Initialize temperature sensor and OLED display.
2. Continuously read temperature.
3. Map temperature to fan speed:
   - <25°C → Fan OFF  
   - 25–35°C → Fan speed increases gradually  
   - >35°C → Fan at 100%  
4. Display temperature & fan speed on OLED.

---

## 💻 Code
Full Arduino code: [software/Arduino_Code.ino](software/Arduino_Code.ino)

---

## ▶️ Running the Project
1. Assemble the circuit as per the diagram.
2. Install required Arduino libraries (see [software/Libraries.txt](software/Libraries.txt)).
3. Upload code to Arduino Uno.
4. Open Serial Monitor to debug.
5. Observe automatic fan control on temperature change.

---

## 📊 Results
- Real-time temperature & fan speed displayed on OLED.
- Fan speed dynamically controlled with changing temperature.
- Effective demonstration of **thermal management**.

---

## 📚 Future Scope
- Multiple temperature sensors for detailed profiling.
- Integration with multiple fans.
- Smart cooling + heating system with feedback control.

---

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
