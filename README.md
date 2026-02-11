# Structured Cabling Project: School Campus Network

![Network](https://img.shields.io/badge/Network-Infrastructure-blue.svg?style=for-the-badge)
![Standards](https://img.shields.io/badge/Standard-ISO11801-green.svg?style=for-the-badge)
![ISEC](https://img.shields.io/badge/ISEC-Engineering-red?style=for-the-badge)

**Course:** Structured Cabling (Cablagem Estruturada)  
**Institution:** ISEC - Instituto Superior de Engenharia de Coimbra  
**Year:** 2023/2024  
**Authors:** 
- Carlos Emanuel Silva
- [Fábio Oliveira](https://github.com/fabiooliv3ira)
- [Rafael Pereira](https://github.com/rafaelp3re1ra)
- Rúben Martins

## Project Overview

This project consists of the complete planning of a structured cabling infrastructure for a public high school (**Escola Secundária Dr. João de Araújo Correia**). The design ensures a high-performance, scalable, and redundant network to support over 900 users, including students, teachers, and administrative staff.

## Technical Specifications

The infrastructure was designed following the **ISO 11801** international standard, utilizing a **Hierarchical Star Topology**:

*   **Campus Backbone:** Interconnects the main buildings using **OM4 Fiber Optic** for high bandwidth and future-proofing.
*   **Building Backbone:** Connects floor distributors using **Cat6 UTP copper cabling**.
*   **Horizontal Cabling:** Distributes connectivity to classrooms and offices using **Cat6 UTP**, supporting Gigabit speeds.
*   **Redundancy:** Implementation of link aggregation and redundant paths between distributors to ensure high availability.

## Physical Infrastructure

The campus is divided into 6 distinct pavilions, each with specific requirements:
*   **Pavilions A, B, C, D:** General classrooms and specialized computer labs.
*   **Pavilion E (Administrative):** The core of the network, housing the **Campus Distributor (CD)**, servers, and administrative services.
*   **Pavilion G (Gym):** Sports facilities with dedicated access points.

## Active & Passive Equipment

The project includes a detailed Bill of Materials (BOM) with professional-grade hardware:
*   **Routing & Security:** Fortinet FortiGate 400E Firewall/Router.
*   **Switching:** D-Link Managed Core Switches (10G/25G) and Ubiquiti PoE Edge Switches for Floor Distribution.
*   **Wireless:** TP-Link EAP660 HD Access Points (Wi-Fi 6) powered via PoE.
*   **Communication:** Cisco IP Phone 7861 (VoIP) infrastructure.
*   **Protection:** APC Smart-UPS systems and dedicated air conditioning for technical rooms.

## Budgeting

A comprehensive budget was developed, covering all active equipment, passive components (cables, racks, jacks), and environmental controls (ventilation), totaling approximately **€99,028.00**.
