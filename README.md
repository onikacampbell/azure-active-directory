<p align="center">
  <img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Active Directory Deployed in Microsoft Azure</h1>

This project walks through deploying and configuring an on-premises Active Directory environment using virtual machines hosted in Microsoft Azure.

<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines)
- Windows Server 2022
- Windows 11
- Remote Desktop (RDP)
- Active Directory Domain Services (AD DS)
- PowerShell

<h2>Operating Systems Used</h2>

- Windows Server 2022
- Windows 11 Pro

<h2>Deployment Overview</h2>

- Create Azure Virtual Machines
- Install Active Directory Domain Services
- Promote the Server to a Domain Controller
- Join a Client Computer to the Domain
- Create Users and Organizational Units
- Verify Domain Connectivity

<h2>Deployment Steps</h2>

<h3>Step 1 - Create the Virtual Machines</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Azure Virtual Machines"/>
</p>

<p>
Create the Windows Server and Windows 11 virtual machines in Microsoft Azure.
</p>

<br />

<h3>Step 2 - Install Active Directory Domain Services</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Install Active Directory"/>
</p>

<p>
Install the Active Directory Domain Services role on the Windows Server virtual machine.
</p>

<br />

<h3>Step 3 - Promote the Server to a Domain Controller</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Domain Controller"/>
</p>

<p>
Promote the server to a domain controller and create a new Active Directory forest.
</p>

<br />

<h3>Step 4 - Join the Client Computer to the Domain</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Join Domain"/>
</p>

<p>
Join the Windows 11 client virtual machine to the Active Directory domain.
</p>

<br />

<h3>Step 5 - Create Users and Organizational Units</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Active Directory Users and Computers"/>
</p>

<p>
Create organizational units, user accounts, and administrative users using Active Directory Users and Computers.
</p>

<br />

<h3>Step 6 - Verify the Domain Configuration</h3>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Domain Verification"/>
</p>

<p>
Verify that the client computer is joined to the domain and that Active Directory is functioning correctly.
</p>

<br />

<h2>Final Result</h2>

<p>
<img src="YOUR-SCREENSHOT-HERE" width="80%" alt="Active Directory Environment"/>
</p>

<p>
The Active Directory environment has been successfully deployed in Microsoft Azure and is ready for user and computer management.
</p>
