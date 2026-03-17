<h1>Overview : Lab: Printer Installation and File Permissions on Server 2022</h1>

This repository provides documentation for my home lab centered on **Printer Setup on Server 2022** and **NTFS Permissions** utilizing **VirtualBox**. The lab investigates the process of configuring printers on a Windows Server 2022 system, establishing shared printers for network accessibility, and overseeing NTFS file permissions to regulate access to shared resources.

<h1>Objectives</h1>

- **Printer Setup on Server 2022:** Acquire knowledge on how to install and set up printers on Windows Server 2022 and share them with users on the network.
- **NTFS Permissions:** Gain an understanding of how to establish and manage NTFS file permissions to control access to shared resources on the server.
- **Printer Sharing:** Set up printer sharing and permissions to guarantee that only authorized users can access and utilize the shared printers.

<h1>Walkthrough</h1>

In this home lab, we will concentrate on the installation and configuration of network printers, as well as delve into file and printer security through NTFS permissions.

Let's launch **Server Manager** on our **Windows Server 2022** virtual machine. Navigate to **Manage** → **Add Roles and Features**.


1. <p align="center">
   <img src="https://i.imgur.com/nL4bXTh.png" height="80%" width="80%" alt="Printer 1"/>
   <br />
   <br />
</p>

Click Next until you arrive at Select Server Roles, then choose Print and Document Services. Select Add Features, and then proceed by clicking Next.



2. <p align="center">
   <img src="https://i.imgur.com/XFp1l8t.png" height="80%" width="80%" alt="Printer 2"/>
   <br />
   <br />
</p>

For Role Services, it displays various service installations, including options for utilizing Internet Printing Services or UNIX-based systems for LPD printing. In this instance, we will concentrate on Print Server. Click Next, and then select Install.

3. <p align="center">
   <img src="https://i.imgur.com/rQS8K28.png" height="80%" width="80%" alt="Printer 3"/>
   <br />
   <br />
</p>



4. <p align="center">
   <img src="https://i.imgur.com/kijqhVA.png" height="80%" width="80%" alt="Printer Steps 4"/>
   <br />
   <br />
</p>

After the installation is finished, we can confirm that the printing services have been installed by reopening Server Manager. We should see Print Services listed on the left side.

5. <p align="center">
   <img src="https://i.imgur.com/TpdmicU.png" height="80%" width="80%" alt="Printer Steps 5"/>
   <br />
   <br />
</p>

Let's navigate to "Tools" → "Print Management"

6. <p align="center">
   <img src="https://i.imgur.com/Hn0e8lJ.png" height="80%" width="80%" alt="Printer Steps 6"/>
   <br />
   <br />
</p>

In Print Management, we can observe the various drivers, printers, ports, and the server "Server2022 (local)" associated with our Desktop2 computer.

7. <p align="center">
   <img src="https://i.imgur.com/CyOfOjB.png" height="80%" width="80%" alt="Printer Steps 7"/>
   <br />
   <br />
</p>

Now, let's set up a printer by right-clicking and selecting 'Add Printer...'.

8. <p align="center">
   <img src="https://i.imgur.com/X0mpz75.png" height="80%" width="80%" alt="Printer Steps 8"/>
   <br />
   <br />
</p>

Choose "Add a new printer using an existing port:"

9. <p align="center">
   <img src="https://i.imgur.com/QR9cDiB.png" height="80%" width="80%" alt="Printer Steps 9"/>
   <br />
   <br />
</p>

Next, choose the option to "Install a new driver".

10. <p align="center">
    <img src="https://i.imgur.com/m151zcX.png" height="80%" width="80%" alt="Printer Steps 10"/>
    <br />
    <br />
</p>

In this section, we will choose a driver. I will opt for the "Microsoft MS-XPS Class Driver 2" and then proceed by clicking Next.

11. <p align="center">
    <img src="https://i.imgur.com/3Eeg59q.png" height="80%" width="80%" alt="Printer Steps 11"/>
    <br />
    <br />
</p>

Ensure that you deselect "Share this printer," then proceed by clicking Next and ultimately select Finish.

12. <p align="center">
    <img src="https://i.imgur.com/SzHF7fa.png" height="80%" width="80%" alt="Printer Steps 12"/>
    <br />
    <br />
</p>



13. <p align="center">
    <img src="https://i.imgur.com/vEO7T1R.png" height="80%" width="80%" alt="Printer Steps 13"/>
    <br />
    <br />
</p>

Currently, as we examine the features of our new printer, we can observe the various settings available for configuration. For instance, if we wish to add the printer to Active Directory for another user to install, this can be accomplished in the Sharing tab. We will activate this shortly.

14. <p align="center">
    <img src="https://i.imgur.com/iOcYrXY.png" height="80%" width="80%" alt="Printer Steps 14"/>
    <br />
    <br />
</p>

The Ports tab also displays the various ports that are available for the printer.

15. <p align="center">
    <img src="https://i.imgur.com/aAMyFbk.png" height="80%" width="80%" alt="Printer Steps 15"/>
    <br />
    <br />
</p>

Let's examine the "Security" tab within the properties of our printer. In this section, we aim to remove the user group "EVERYONE" and restrict access for specific users to our printer. Click on "Advanced".

16. <p align="center">
    <img src="https://i.imgur.com/QEca5rQ.png" height="80%" width="80%" alt="Printer Steps 16"/>
    <br />
    <br />
</p>

Choose "Everyone", then press Remove.

17. <p align="center">
    <img src="https://i.imgur.com/xITsDQF.png" height="80%" width="80%" alt="Printer Steps 17"/>
    <br />
    <br />
</p>

To include HR in the permissions, click on Add, then Select a principal → enter "HR", and click OK. For the basic permissions, we will permit HR to Print only, then click OK → Apply, and finally OK.

18. <p align="center">
    <img src="https://i.imgur.com/NotaWvR.png" height="80%" width="80%" alt="Printer Steps 18"/>
    <br />
    <br />
</p>

Currently, we can observe in the Security tab that HR is included in this security group, and it displays the permissions that HR possesses for this printer. Additionally, this printer should automatically appear for all members of the HR group.

19. <p align="center">
    <img src="https://i.imgur.com/NWGO4HM.png" height="80%" width="80%" alt="Printer Steps 19"/>
    <br />
    <br />
</p>

Now, let's add this printer to the directory. Click on the Sharing tab, then activate "Share this printer" and "List in the directory", and click Apply.

20. <p align="center">
    <img src="https://i.imgur.com/hVKTauF.png" height="80%" width="80%" alt="Printer Steps 20"/>
    <br />
    <br />
</p>

To confirm this, navigate to Active Directory Users and Computers, right-click on the domain RedForce.com, select "Find", then click on the dropdown under "Find:" and choose "Printers".

21. <p align="center">
    <img src="https://i.imgur.com/d6EFt9s.png" height="80%" width="80%" alt="Printer Steps 21"/>
    <br />
    <br />
</p>



22. <p align="center">
    <img src="https://i.imgur.com/JDbMDeU.png" height="80%" width="80%" alt="Printer Steps 22"/>
    <br />
    <br />
</p>

Click on "Find Now", and our printer should appear in the directory.

23. <p align="center">
    <img src="https://i.imgur.com/XzPqbXZ.png" height="80%" width="80%" alt="Printer Steps 23"/>
    <br />
    <br />
</p>

Now that the printer has been added to the directory, let's log into Desktop2 as Bob and proceed to install the printer from the directory. Begin by opening Control Panel on Desktop2 → View Devices and Printers → Add Printer. The scan will look for the printer in the directory. Click Next, then Finish.

24. <p align="center">
    <img src="https://i.imgur.com/dMSk7ox.png" height="80%" width="80%" alt="Printer Steps 24"/>
    <br />
    <br />
</p>


25. <p align="center">
    <img src="https://i.imgur.com/xgR4E9U.png" height="80%" width="80%" alt="Printer Steps 25"/>
    <br />
    <br />
</p>

Congratulations! We have successfully integrated a printer into our Server 2022 domain and examined file and printer security using NTFS permissions to ensure effective access control.

