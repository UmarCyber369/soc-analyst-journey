# SOC-L1-ALERT TRIAGE - False-Positive-Analysis

## Scenario
While monitoring Dashboard of SIEM in TryHackMe lab. the SIEM generated a critical alert due to high data transfer activity (approximately 5.5GB).

## Objective
My goal was to checked whether this activity normal or suspicious and understand why SIEM has generated this alert.

## Tools Used
- SIEM dashboard
- Window event logs
- Virustotal

## Investigation
1. First, i looked for source IP.
2. Next i checked IP is internal or external
3. Checked IP reputation using virus total
4. Analyze What type and amount of data transferred.
5. Verfied that activity is because of ongoing lab usage.

## Finding
This investigation showed that the data transferred was related with ongoing zoom meeting session.
No any malicious activity is detected.

## MITRE ATT&CK Mapping.
N/A - False Positive.

## Conclusion
- This alert was confirmed as a false positive.
- No esclation to L2 was required.
  
## Screeshots
![SIEM Alert](screenshot/siem_alert.png.png)
![VirusTotal IP Check](screenshot/virustotal_ip.png.png)
