# 📡 Real-Time Metrics Aggregator & Load Distributor (C++)

## 📌 Overview
This project implements a **real-time distributed system** that collects and aggregates system performance metrics from multiple client agents.  
Each agent continuously monitors **CPU and memory usage** of its host machine and sends the data to a centralized **Aggregator Server** using **TCP socket communication**.

The project demonstrates key **Operating System and Computer Networks concepts** using **C++**.

---

## 🎯 Objectives
- Monitor CPU and memory usage in real time
- Collect metrics from multiple distributed agents
- Aggregate and display system performance centrally
- Demonstrate socket programming and multithreading
- Apply OS-level concepts using `/proc` filesystem

---

## 🧠 Core Concepts Used
- Socket Programming (TCP/IP)
- Multithreading
- Inter-Process Communication (IPC)
- Linux `/proc` filesystem
- Client–Server Architecture
- Real-Time Data Streaming
- Memory & CPU Monitoring

---

## 🛠️ Tech Stack
- **Language:** C++
- **OS:** Linux
- **Networking:** POSIX Sockets
- **Concurrency:** std::thread
- **Build Tool:** Makefile

---
## 📂 Project Structure
├── agent.cpp # Client agent that sends system metrics
├── aggregator.cpp # Central server that receives and displays metrics
├── common.h # Shared configuration and data structures
├── Makefile # Build automation
└── README.md

## 📂 Project Structure
