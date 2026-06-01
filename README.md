# TCP-frame-analysis
                                              
1. Introduction:
Transmission Control Protocol (TCP) is one of the most important protocols used in computer networks. It provides reliable, connection-oriented communication between devices. TCP Frame Analysis involves examining TCP packets (frames) to understand how data is transmitted, acknowledged, and managed across a network. Tools such as Wireshark are commonly used for this analysis.
2. Concept of TCP Frame Analysis
TCP Frame Analysis is the process of capturing and examining TCP packets exchanged between a sender and receiver.
Purpose:
•	Monitor network communication. 
•	Troubleshoot network problems. 
•	Analyze packet loss and retransmissions. 
•	Study TCP connection establishment and termination. 
•	Measure network performance.

3. TCP Header Structure
A TCP frame contains a header and data payload.
Field	Size	Function
Source Port	16 bits	Sender application port
Destination Port	16 bits	Receiver application port
Sequence Number	32 bits	Tracks transmitted bytes
Acknowledgment Number	32 bits	Confirms received data
Header Length	4 bits	Size of TCP header
Flags	6 bits	SYN, ACK, FIN, RST, PSH, URG
Window Size	16 bits	Flow control
Checksum	16 bits	Error detection
Urgent Pointer	16 bits	Indicates urgent data
Data	Variable	Actual information

                                   
4. TCP Three-Way Handshake
TCP establishes a connection using a three-step process.
Step 1: SYN
Client sends a SYN packet to initiate communication.
Step 2: SYN-ACK
Server responds with SYN-ACK packet.
Step 3: ACK
Client sends ACK packet to confirm connection.           
                       
This process ensures both devices are ready for communication.
5. Wireshark-Based TCP Frame Analysis
Procedure:
1.	Open Wireshark. 
2.	Select the network interface. 
3.	Start packet capture. 
4.	Generate network traffic (open a website). 
5.	Apply filter:
tcp
6.	Observe: 
o	Source IP 
o	Destination IP 
o	Sequence Number 
o	Acknowledgment Number 
o	TCP Flags 
o	Window Size
                                  

6. Working Principle:
1.	Connection establishment using Three-Way Handshake. 
2.	Data transmission through TCP segments. 
3.	Receiver sends acknowledgments. 
4.	Lost packets are retransmitted. 
5.	Flow control is maintained using Window Size. 
6.	Connection is terminated using FIN packets.
                                                       
7. Components and Parameters
Components:
•	Sender 
•	Receiver 
•	TCP Protocol 
•	Network Interface 
•	Packet Analyzer (Wireshark) 
Important Parameters
Parameter	Description
Source Port	Sender port number
Destination Port	Receiver port number
Sequence Number	Packet ordering
ACK Number	Acknowledgment tracking
Window Size	Flow control
RTT	Round Trip Time
Throughput	Data transfer rate
Retransmission Count	Lost packet recovery

8. Real-World Scenario
Scenario: Accessing a Website
1.	User enters a website URL. 
2.	Browser initiates TCP connection. 
3.	Three-Way Handshake occurs. 
4.	Web server sends webpage data. 
5.	Browser acknowledges received packets. 
6.	Connection closes after data transfer. 
TCP Frame Analysis helps network engineers identify:
•	Slow loading websites 
•	Packet losses 
•	Network congestion 
•	Connection failures
9. Advantages
•	Reliable communication. 
•	Error detection and recovery. 
•	Ordered data delivery. 
•	Flow control support. 
•	Congestion control mechanisms. 
•	Easy troubleshooting using packet analyzers. 

10. Disadvantages
•	Higher overhead due to acknowledgments. 
•	More complex than UDP. 
•	Increased latency. 
•	Additional header information consumes bandwidth. 
•	Not suitable for some real-time applications. 

11. Applications
•	Network Troubleshooting 
•	Cybersecurity Monitoring 
•	Performance Analysis 
•	Server Monitoring 
•	Protocol Learning 
•	Data Communication Research 
•	Congestion Control Analysis 
•	Quality of Service (QoS) Evaluation 

                    QUESTION BANK – TCP Frame Analysis
PART A – Fill in the Blanks
1.	TCP stands for __________ Protocol.
Answer: Transmission Control 
2.	TCP is a __________ oriented protocol.
Answer: Connection 
3.	The TCP Three-Way Handshake begins with a __________ packet.
Answer: SYN 
4.	TCP ensures __________ data delivery.
Answer: Reliable
5.	The __________ number identifies the order of transmitted data.
Answer: Sequence

PART B – Match the Following
Column A	Column B
1. SYN	a. Error Detection
2. ACK	b. Connection Termination
3. FIN	c. Connection Request
4. Checksum	d. Acknowledgment
5. Wireshark	e. Packet Analyzer
PART D – Multiple Choice Questions
1. Which protocol provides reliable communication?
a) UDP
b) IP
c) TCP
d) ARP
Answer: c) TCP

2. What is the first step in TCP connection establishment?
a) ACK
b) SYN
c) FIN
d) RST
Answer: b) SYN

3. Which tool is commonly used for TCP Frame Analysis?
a) MATLAB
b) TinkerCAD
c) Wireshark
d) LTSpice
Answer: c) Wireshark

4. Which TCP flag acknowledges received data?
a) SYN
b) FIN
c) ACK
d) PSH
Answer: c) ACK

5. Which field detects transmission errors?
a) Sequence Number
b) Window Size
c) Checksum
d) Port Number
Answer: c) Checksum

6. TCP is a ______ protocol.
a) Connectionless
b) Broadcast
c) Connection-oriented
d) Multicast
Answer: c) Connection-oriented

7. Which TCP flag is used to terminate a connection?
a) ACK
b) FIN
c) SYN
d) URG
Answer: b) FIN

8. What does RTT stand for?
a) Real Time Transfer
b) Round Trip Time
c) Routing Transfer Time
d) Random Transfer Time
Answer: b) Round Trip Time

9. Which header field controls data flow?
a) Checksum
b) ACK Number
c) Window Size
d) Port Number
Answer: c) Window Size

10. TCP uses __________ for reliable communication.
a) Retransmission
b) Broadcasting
c) Flooding
d) Multicasting
Answer: a) Retransmission

PART E – Short Answer Questions
1.	Define TCP Frame Analysis. 
2.	What is the purpose of TCP? 
3.	Explain the TCP Three-Way Handshake. 
4.	What is the role of Sequence Number? 
5.	What is Acknowledgment Number? 
6.	Explain Window Size. 
7.	What is packet retransmission? 
8.	How does TCP ensure reliability? 
9.	What information can be analyzed using Wireshark? 
10.	List the components involved in TCP communication. 

PART F – Long Answer Questions
1.	Explain TCP Frame Analysis with a neat diagram. 
2.	Describe the TCP Header Structure and its fields. 
3.	Explain the TCP Three-Way Handshake with packet flow. 
4.	Discuss the working principle of TCP communication. 
5.	Explain Wireshark-based TCP Frame Analysis. 
6.	Describe the components and parameters of TCP. 
7.	Discuss the advantages and disadvantages of TCP. 
8.	Explain real-world applications of TCP Frame Analysis. 
9.	Compare TCP and UDP. 
10 Explain the complete TCP communication process from connection setup to termination. 
Viva Questions
1.	What is TCP? 
2.	Why is TCP called reliable? 
3.	What is the difference between TCP and UDP? 
4.	What are SYN and ACK packets? 
5.	Why are sequence numbers required?


