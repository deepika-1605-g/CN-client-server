# 🌐 DNS Client-Server using Python

A simple DNS (Domain Name System) Client-Server program implemented using Python TCP Sockets.

## 📖 Description
DNS is like the phonebook of the Internet. Humans remember domain names like `google.com`, but computers understand only IP addresses like `142.250.182.46`.

In this project, the Client sends a domain name to the Server, the Server resolves it into its IP address and sends the result back to the Client.

## ⚙️ How It Works
1. Server starts and listens on `127.0.0.1 : 5000`
2. Client connects to the Server
3. User enters a domain name, e.g. `google.com`
4. Server resolves it using `gethostbyname_ex()`
5. Server sends the IP Address back to the Client

## 🚀 How To Run
Step 1: Run the Server
python ex-1.py

Step 2: Run the Client (in a new terminal)
python ex-2.py

Step 3: Enter domain
Enter domain name: google.com

## 🛠️ Tech Used
- Python
- Socket Programming (TCP)

## 📂 Files
- ex-1.py - DNS Server code (TCP, Port 5000)
- ex-2.py - DNS Client code (TCP, Port 5000)
