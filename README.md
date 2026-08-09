<h1>Log Analysis Lab</h1>

<h2>Description</h2>
This is a small project that I did to really push myself and learn what logs can really show. The main attraction is finding a password spray attack through my event viewer without actually using the event viewer and going through Azure. I had to learn some popular eventid's so I could filter out things I did not need as well as learn a bit of Kusto Query Language or KQL.
<img width="1902" height="829" alt="image" src="https://github.com/user-attachments/assets/58e73086-4913-4b96-9f3e-e81d2fef3a3b" />
<img width="1884" height="940" alt="image" src="https://github.com/user-attachments/assets/dcf430b3-ec34-47a8-afc7-bd9561f7a2cb" />





<h2>Languages and Utilities Used</h2>

- <b> Windows Server 2022
- <b> Claude AI
- <b> Windows Azure/Entra

<h2>Environments Used </h2>

- <b>Windows

<h2>Basic Lab Steps I Took:</h2>

<p align="left">
  
- <b> First I had to ensure that I had a student account via Microsoft which allowed me to get access to Entra entirely for a certain amount of time.
  - Next sign into Azure and start off with Azure Arc. Hit the onboard button and fill out the necessary requirements.
  - An active directory domain service will be needed for this so ensure you have one and paste the queries given within powershell.
  - Once setup, head over to the Log Analytic Workspace, or LAW within Azure and create a new resource and connect it to your virtual machine/ adds.
  - Now we head over to the data collection rules which we also create and connect the necessary things needed to our LAW and our virtual machine.
  - Now we head over to our LAW and enter the logs and in my case I wanted failed log-in attempts. So the eventid I would need is 4625. So i input this query to find any of those events within 24 hours. 
  - Event
| where EventLog == "Security"
| where EventID == 4625
| order by TimeGenerated desc 
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
