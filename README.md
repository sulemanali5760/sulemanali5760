# Suleman Ali

M.Sc. student in Electrical Engineering and Information Technology at Otto von Guericke University Magdeburg, Germany.

I build reusable automation software, and I commission the machines it runs on. Frameworks and standard blocks on the PLC, and tools on the PC that read, test and connect it. Before my Master's I spent a year commissioning automation systems for packaging, food and manufacturing plants: adapting PLC programs, integrating HMI/SCADA over PROFINET and OPC UA, and getting stopped lines running again.

How I build: the projects below have automated tests, a README that states their limits, and numbers traced to a measurement, a calculation or a standard. The Python tests run in CI; the TwinCAT unit tests run on a local TwinCAT runtime, because GitHub cannot run TwinCAT.

*Kurz auf Deutsch:* Ich entwickle wiederverwendbare Automatisierungssoftware (SPS-Frameworks und Standardbausteine, Testwerkzeuge, OPC-UA- und Verwaltungsschalen-Anbindung) und nehme die Anlagen in Betrieb, auf denen sie läuft. Die Projekte unten haben automatische Tests (Python in der CI, TwinCAT auf einer lokalen Laufzeit), benennen ihre Grenzen und belegen ihre Zahlen.

- **PLC:** Siemens S7-1200 / S7-1500 (TIA Portal), Beckhoff TwinCAT 3, IEC 61131-3 (LAD, FBD, ST/SCL)
- **Integration:** OPC UA (information models, security), Asset Administration Shell (IDTA submodels, Eclipse BaSyx), PROFINET, MQTT, Beckhoff ADS
- **Software:** Python, ROS 2, Git, CI with GitHub Actions
- **Electrical:** EPLAN Electric P8, drives and VFDs, cabinet testing

## Libraries and tools

Things made to be reused on the next machine.

| Project | What it does |
|---|---|
| [aidconnect](https://github.com/sulemanali5760/aidconnect) | `pip install aidconnect`. Python library: connects to an OPC UA asset from its Asset Administration Shell alone. Endpoint, security and datapoints come from the Asset Interfaces Description; includes a gateway that publishes live values on the AAS REST API and maps them into submodels (IDTA 02027) |
| [opcua-doctor](https://github.com/sulemanali5760/opcua-doctor) | `pip install opcua-doctor`. Command-line tool: finds out why an OPC UA connection fails (address, endpoints, certificates, trust, login) and says what to do about it |
| [handover-check](https://github.com/sulemanali5760/amr-station-handshake) | `pip install handover-check`. Conformance tester for the AMR/AGV load handover at a PLC conveyor station: plays the vehicle side over OPC UA and checks the station against ten written rules, a step VDA 5050 leaves out. Comes with the station side as a TwinCAT function block |
| [twincat3-pickplace-framework](https://github.com/sulemanali5760/twincat3-pickplace-framework) | Machine framework in TwinCAT 3 Structured Text, released as `NodeTree.library`: node tree, mode handling, step manager, with a pick-and-place unit as example |
| [opcua-tagmap](https://github.com/sulemanali5760/opcua-tagmap) | `pip install opcua-tagmap`. Command-line tool: browses an OPC UA server, secured ones included, and generates Telegraf configs, tag inventories and test-case stubs |
| [opc-ua-test-automation-pipeline](https://github.com/sulemanali5760/opc-ua-test-automation-pipeline) | `pip install opcua-test-pipeline`. Reads live PLC data over OPC UA or ADS, checks it against a written test case and generates a pass/fail report |

## Plants and systems

Complete applications, commissioned in simulation.

| Project | What it does |
|---|---|
| [iiot-maintenance-agent](https://github.com/sulemanali5760/iiot-maintenance-agent) | Condition monitoring on the machine PC: reads an OPC UA server or MQTT broker, tags chosen in a local web interface, readings in SQLite, checked against limits and trends; an alarm writes a maintenance notification that cites the matching manual sections. [Live dashboard](https://sulemanali5760.github.io/iiot-maintenance-agent/), updated by a scheduled job from a public OPC UA test server (simulated robot values) |
| [heating-plant-aas](https://github.com/sulemanali5760/heating-plant-aas) | A commissioned S7-1500 heating plant as an Industrie 4.0 component: Python model checked sample by sample against the PLCSIM trace, controller robustness analysis (stability margins, valve actuator, sensor noise), secured OPC UA server with a typed model, Asset Administration Shell from official IDTA templates, AAS REST API |
| [twincat3-hrl-rbg-library](https://github.com/sulemanali5760/twincat3-hrl-rbg-library) | TwinCAT 3 control library for a pallet high-bay warehouse: stacker crane on simulated or NC axes (Tc2_MC2), JSON plant configuration, MFR telegram interface over TCP, teach-in, diagnostics, safety interface, TwinCAT HMI; 59 TcUnit tests on the soft-PLC |
| [amr-station-handshake](https://github.com/sulemanali5760/amr-station-handshake) | A mobile robot hands a load to a PLC-controlled conveyor station: ROS 2 action on the robot side, OPC UA signal handshake with per-phase timeouts on the PLC side |

## Contact

[LinkedIn](https://www.linkedin.com/in/suleman-ali-5760) · [Portfolio](https://sulemanali.store)

Open to working student positions in PLC programming and industrial automation in Germany. Willing to relocate.

Offen für Werkstudentenstellen in SPS-Programmierung und Automatisierungstechnik, deutschlandweit und umzugsbereit.
