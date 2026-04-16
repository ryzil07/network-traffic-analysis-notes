# Network Traffic Analysis Notes

## Activity
Performed network traffic analysis using Wireshark by capturing and inspecting live packets during normal browsing activity.

## Analysis
- Filtered DNS traffic to observe domain resolution behavior  
- Analyzed TLS traffic to understand encrypted communication patterns  
- Investigated TCP behavior including duplicate ACKs and retransmissions  
- Reviewed traffic flow and packet distribution using I/O Graph  

## Observations
- Majority of traffic was encrypted (TLS)  
- DNS queries mapped domains to corresponding IP addresses (e.g., docs.google.com → 142.250.76.78)  
- Observed periodic traffic spikes during active browsing  
- Noted TCP retransmissions indicating minor network delays  

## Notes
- Traffic observed was consistent with normal user activity  
- No obvious malicious indicators identified  
- Will continue analyzing traffic patterns and investigate external IPs in future sessions  
