# Sentinel Threat Hunter

Academic EDR prototype developed as part of my Computer Science final project.

The project was created to study malware behavior detection in a controlled environment, using concepts related to Windows Internals, user mode monitoring, kernel mode components and basic threat detection techniques.

## Overview

Sentinel Threat Hunter is a proof-of-concept project focused on detecting behaviors observed during the analysis of malware samples used in an academic research context.

The project was designed to support the analysis and detection of two malware samples studied during the final project:

* a .NET trojan;
* a ransomware sample developed in C/C++.

The main goal was not to build a production-ready EDR, but to understand how defensive components can monitor system behavior and identify suspicious activity.

# Goals

The project was developed with the following goals:

* study malware behavior in a controlled environment;
* understand basic EDR concepts;
* monitor process creation and file system activity;
* experiment with user mode and kernel mode components;
* use YARA rules as part of the detection process;
* document observed behaviors and detection logic;
* connect malware analysis with defensive engineering concepts.

## Main Components

The project includes different components used to explore detection and monitoring techniques:

* kernel mode driver studies;
* user mode monitoring components;
* YARA-based detection logic;
* process creation monitoring;
* file and folder activity observation;
* DLL-based experiments used for learning Windows internals and monitoring concepts.

## Academic Context

This repository is related to my Computer Science final project, which focused on malware analysis and the development of an academic EDR prototype.

The analyzed samples were obtained from a public malware research repository and were used only in an isolated and controlled environment for academic purposes.

## Technologies and Tools
* C
* Windows API
* Windows Driver Development
* YARA
* Visual Studio
* x64dbg
* Ghidra
* Windows Internals concepts

## Related Studies

This project is connected to other study repositories focused on:

* Windows driver development;
* malware analysis;
* Windows Internals;
* defensive security research;
* malware behavior detection.
