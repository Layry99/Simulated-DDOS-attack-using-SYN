# Simulated-DDOS-attack-using-SYN

Disclaimer:

This project is intended for educational and research purposes only.

Do NOT use this on networks or systems you do not own or have permission to test.

The author is not responsible for any misuse of this code.

Project description

What we are trying right now is a DDoS attack, where the goal is to overwhelm the server until it crashes or becomes unresponsive. The type of DDoS attack we are using is a SYN flood attack, where we send a large number of SYN packets to the server. Each SYN packet causes the server to allocate memory for a new half-open TCP connection and wait for the final ACK that never arrives.

If we send enough SYN packets, the server will eventually run out of available connection slots, preventing it from handling legitimate traffic. As a result, the server becomes slow and unresponsive. This attack occurs at Layer 4 of the OSI model, specifically at the TCP layer.

In this project, I set up two VMs, one running Ubuntu which is used as the victim, and another running Kali Linux which is used as the attacker.

In Ubuntu

1. Enter this command to update and install the apache :

    sudo apt update

    sudo apt install apache2 -y

   <img width="638" height="382" alt="image" src="https://github.com/user-attachments/assets/92fb009f-d9e1-4d3e-83de-c3c3e22ed1e0" />


2. Enter this command to see the Ubuntu's IP address, take note this IP address as this will be used in Kali Linux to attach the victim :
   
   ip a

   <img width="651" height="287" alt="image" src="https://github.com/user-attachments/assets/1cd99901-9f31-4d7e-8d1a-80753afee6a6" />


In Kali Linux

1. Enter this command to update and SYN flood using hping3 :

    sudo apt update

    sudo apt install hping3 -y

    <img width="693" height="292" alt="image" src="https://github.com/user-attachments/assets/385f1435-c159-4407-a97f-ae430258125b" />

2. Enter this command to iniate the SYN flood :

     sudo hping3 -S --flood -V -p 80 <Victim's IP address>

     <img width="653" height="157" alt="image" src="https://github.com/user-attachments/assets/d1c47acd-3190-43cb-934f-18f5ed9cdbd5" />


3. Enter this command to see the network performance. You will notice that the time taken becomes increasingly longer.

    ping <Victim's IP address">

    Before the SYN flocd

     <img width="533" height="221" alt="image" src="https://github.com/user-attachments/assets/6eebfc09-a664-4ba5-af8c-91465454e0e9" />

    During the SYN flood

     <img width="633" height="266" alt="image" src="https://github.com/user-attachments/assets/b05cbe1c-caeb-4a48-a793-7a13c9a082bb" />


     With enough SYN flood traffic, it will utilize Ubuntu's resources and make it unstable, thus affecting the website.



Learning experience.

In a real scenario, servers are usually equipped with a firewall that can block basic SYN flood attacks. However, modern DDoS attacks have evolved, and many attackers now use HTTP GET requests to carry out the attack. This is because HTTP GET requests are legitimate and commonly used in normal web traffic, making it harder to distinguish malicious requests from real ones.

An HTTP GET flood attack typically occurs at Layer 7 of the OSI model, which is the application layer.

To counter this, many companies invest in Cloudflare or similar DDoS protection services. Cloudflare acts as a reverse proxy between users and the origin server. It inspects incoming traffic to determine whether it is legitimate or malicious by using methods like CAPTCHA challenges, rate limiting, and behavior analysis.

If the traffic is legitimate, Cloudflare forwards it to the real server.

If the traffic is malicious, Cloudflare filters and discards it using its own network infrastructure.

Cloudflare has the capacity to absorb over 300 Tbps of traffic, making large-scale DDoS attacks nearly impossible to succeed, as this would require hundreds of millions of devices working together in a botnet.


