<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)

<h2>Post-Install Configuration Objectives</h2>

- Configure Roles
- Configure Departments and Teams
- Require registration to create tickets
- Configure Agents (help desk workers) and Users (customers)
- Configure SLAs
- Configure Help Topics

<h2>Configuration Steps</h2>

<h3>1. Agent Panel vs Admin Panel</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="osTicket Admin Panel"/>
</p>
<!-- SCREENSHOT TO ADD: the osTicket Admin Panel -->
<p>
I logged in at <code>http://localhost/osTicket/scp/login.php</code>. osTicket has two views: the <b>Agent Panel</b>, where help desk staff work tickets, and the <b>Admin Panel</b>, where the system is configured. Most of the setup below happens in the Admin Panel.
</p>
<br />

<h3>2. Roles, Departments and Teams</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Roles, departments and teams"/>
</p>
<!-- SCREENSHOT TO ADD: the Departments list showing SysAdmins -->
<p>
Under Admin Panel → Agents, I created a <b>Supreme Admin</b> role to group permissions, a <b>SysAdmins</b> department to control which agents can see which tickets, and an <b>Online Banking</b> team that pulls agents from different departments together.
</p>
<br />

<h3>3. Require registration to create tickets</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="User settings"/>
</p>
<!-- SCREENSHOT TO ADD: Admin Panel > Settings > User Settings -->
<p>
In Admin Panel → Settings → User Settings, I unchecked the option that lets unregistered users create tickets, so users must register and log in first.
</p>
<br />

<h3>4. Agents and Users</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Agents and users"/>
</p>
<!-- SCREENSHOT TO ADD: the Agents list showing Jane and John -->
<p>
I added two agents (the help desk workers): <b>Jane</b> in SysAdmins and <b>John</b> in Support. From the Agent Panel I also added two users (the customers who submit tickets): <b>Karen</b> and <b>Ken</b>.
</p>
<br />

<h3>5. Service Level Agreements (SLAs)</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="SLA plans"/>
</p>
<!-- SCREENSHOT TO ADD: Admin Panel > Manage > SLA showing Sev-A, Sev-B, Sev-C -->
<p>
SLAs set how quickly a ticket must be handled. Under Admin Panel → Manage → SLA, I created:
</p>

- <b>Sev-A</b>: 1-hour grace period, 24/7
- <b>Sev-B</b>: 4-hour grace period, 24/7
- <b>Sev-C</b>: 8-hour grace period, business hours

<br />

<h3>6. Help Topics</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Help topics"/>
</p>
<!-- SCREENSHOT TO ADD: Admin Panel > Manage > Help Topics list -->
<p>
Help Topics are the categories users pick from when they open a ticket. Under Admin Panel → Manage → Help Topics, I added Business Critical Outage, Personal Computer Issues, Equipment Request, Password Reset and Other.
</p>
<br />
