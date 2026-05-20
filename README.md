# Network-Project
### File Compression Client-Server System (Socket Programming - C#)

## Overview
This project is a Client-Server application built using **C# Socket Programming**.  
It demonstrates how to transfer files over a network, compress them on the server using **GZip**, and return the compressed file back to the client.

The system is designed to practice:
- Network communication using TCP sockets
- Multi-threaded server architecture
- File streaming and compression
- Windows Forms GUI development

---

## Features

### 🖥️ Server
- Multi-threaded server using `Socket` and `IPEndPoint`
- Handles multiple clients concurrently
- Receives files from clients
- Compresses files using `GZipStream`
- Sends back:
  - Compressed file size
  - Compressed file data

### 💻 Client (Windows Forms Application)
- User-friendly GUI interface
- Browse and select files
- Send files to server
- Receive compressed file from server
- Save compressed file locally
- Status updates and progress tracking
