# Assignment 3: Academic Report

- **Report title:** Report on Discussions from the "IoT in Action" Webinar
- **Talk:** IoT in Action: Connecting Technology to Real-World Solutions (Industrial Talk 3.0, 16 December 2026)
- **Speaker:** Mr. Eric Low, Director and Founder of AeroGreen Asia Sdn. Bhd.

Our group (Group 6) wrote a three-page academic report about this industrial talk as part of SECP1513. The report covers the main ideas of the talk, how IoT works, a real-world case study, and what we learned from it.

## Report Sections
1. Introduction
2. Understanding of the industry talk
3. IoT concepts
4. Real-world application and AeroPod
5. Future of IoT
6. Learning outcomes
7. Student reflections
8. Citations

## My Contribution
I wrote the section on the real-world case study, AeroPod (Section 1.4 in the final report), and my personal reflection in Section 1.7. I explained the problem that AeroPod solves, how its sensors, controller and actuators work, how the data moves through the system, and the engineering challenges of making an IoT product reliable.

### Real-World Case Study: AeroPod

The fourth part of the session presented AeroPod, a compact indoor growing system developed by Mr. Eric Low's team at AeroGreen Asia. It started with a real-world problem: how can we grow fresh food closer to where people live? Three issues were highlighted, which are food security, meaning reliable access to fresh and nutritious food, urbanisation, as growing cities increase the demand for food, and limited farming space, because traditional farming requires suitable land. To address these issues, AeroPod combines hydroponics, IoT and AI. Its objectives are to grow food in limited spaces, monitor and optimise growing conditions, and simplify farming through automation.

Inside the AeroPod, the components work in three groups. The sensors act as the input by measuring pH, electrical conductivity (EC), water temperature, air temperature and humidity. The ESP32 controller reads these sensors, communicates through Wi-Fi and controls the devices. The actuators act as the output, including water pumps, ventilation and cooling fans, and LED lighting.

The system architecture shows how hardware, networks and software work together. Data from the AeroPod is sent over Wi-Fi and the Internet to a backend server, which handles the APIs and application logic. Sensor readings and device settings are stored in a PostgreSQL database. Users can monitor and control the system through a mobile app, and control commands flow back from the server to the device.

The collected data is then turned into insights by comparing trends and identifying issues, together with observing crop growth and plant health. When IoT meets AI, the process becomes a continuous loop. IoT collects current and historical growing data, AI interprets the conditions and recommends adjustments, safety checks validate these recommendations against operating limits, and automation applies only the approved settings. The outcome is then monitored again.

Finally, the speaker explained that building a prototype is one thing, but making it reliable is another. The main engineering challenges are sensor calibration because readings can drift, connectivity because networks can fail, security because devices can be compromised, reliability because components can fail, and cost because resources are limited. Therefore, the system must be calibrated, tested, protected with authentication and designed to recover from failures, while balancing cost and performance.

## The Report

![Report page 2](report-page-2.png)

![Report page 3](report-page-3.png)

[Download the full report (PDF)](report.pdf)

## Reflection

**What I gained:**
Industrial Talk 3.0 showed me how what I study can be applied to a real product. As a Computer Networks and Security student, I was especially interested in the AeroPod architecture and its challenges, because an IoT system depends on a stable network and must be protected from attacks. Writing my section also helped me understand how sensors, networks, servers and apps work together as one system.

**Suggested improvements:**
Our group could divide the report sections earlier and agree on one writing style from the start, so the final report reads more smoothly. The talk could also include a short live demo of the AeroPod and more time to discuss how IoT devices are secured, since security is a major challenge in real products.

**Other thoughts:**
To be successful in the next four years, I plan to strengthen my programming and networking skills, work towards certifications such as CCNA and CompTIA Security+, and build small IoT projects to gain practical experience. I also want to improve my teamwork and communication skills, since a system like AeroPod needs people from different areas to work together.
