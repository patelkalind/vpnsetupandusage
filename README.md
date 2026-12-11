<p align="center">
<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/223f4838-a178-44cc-948c-5e0af92b9bf1" />
/>
</p>

<h1>VPN Setup and Usage</h1>
In this tutorial, we install a VPN using an Azure Virtual Machine and observe the IP addresses from the virtual machine, host computer, and VPN. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure
- Remote Desktop
- Virtual Private Network

<h2>Operating Systems Used </h2>

- Windows 10

<h2>High-Level Steps</h2>

- Step 1 – Create Windows Virtual Machine (set it up to another country)
- Step 2 – Download Proton VPN (free, NOT paid)
- Step 3 – Observe the IP addresses from host computer, VM, and VPN
- Step 4 – Display webpage examples of franchises from each country (seen in Part 2)


<h2>Actions and Observations</h2>
Create a Virtual Machine
Before we begin, go to https://whatismyipaddress.com/ FROM WITHIN YOUR OWN MACHINE and take note of this in a text file (for safety reasons, the IP address is censored)
 
Even though the IP address is censored, the location is still visible and it shows that the IP from the host computer is based in New York of the United States.

After finding the IP address of the host computer, the next step is to Create a Virtual Machine and Resource Group
 

Create a Windows 10 Virtual Machine in another geographic location (in this case, the geographic location will be India)
 
As shown above, it’s set to India as well as the VM being named “VPN-VM”

Next, assign the VM to Windows 10
 
Create a Username and Password for the VM.  In this case, the username is labuser, but you may choose a different name
 
Click “Review and Create” once everything is finalized
 
The deployment of the VM is now in progress
 
The deployment of the VM is now complete
 
Once the deployment of the VM set to India is finished, it’s now time to log into the VM with Remote Desktop
Virtual Machine (India)
Browse to https://whatismyipaddress.com/ and take note of this in a text file
 
As you can see above, the IP address (which is censored for safety reasons) is based in Pune, Maharastra, India.
Now it’s time to return to the host computer and sign up for ProtonVPN and test the VPN connection
On your actual computer, sign up for the free version of Proton VPN. I highly emphasize to download the free version only as signing up for a paid version will create unnecessary charges if you don’t plan on using it long term after this demonstration. The link to download it is below: 
https://account.protonvpn.com/signup?plan=free&language=en  
 
Once you have created your account with Proton VPN, return to the VM to set it up

Back within your VM, download the Proton VPN client
 
Within ProtonVPN's website, click Downloads and download it based on your device
 
Due to the virtual machine being a Windows 10 OS, make sure to download Proton VPN for Windows
 
After downloading ProtonVPN in your PC, click Open File and Install
 

Login to the VPN (https://account.protonvpn.com/login) and choose a VPN server in yet another country (such as Japan)
 
After logging in, click Connect to start the VPN
 
The VPN will randomly generate which country it will choose once you click connect. In this case, the VPN chose The Netherlands as its IP address.

After this, browse to https://whatismyipaddress.com/  and take note of this in a text file
 
As you can see, the IP address (which is censored like previous IP addresses) is designated to Netherlands within a VM that was assigned to India in Microsoft Azure. 

The next steps are to observe and note the differences of each website based on their respective IP addresses from the host computer, virtual machine, and the VPN. Examples of these websites will be shown in a separate page entirely as the scope of the screenshots are large enough to warrant it. However, these are the examples of the franchises which will be shown in the separate page:
•	Domino’s Pizza
•	Pizza Hut
•	Disney
•	Subway
•	Taco Bell
As for all virtual machine activities that were shown in previous labs, be sure to clean up the files in Azure to avoid charges
Delete the resource group you created in Step 2
 

Ensure the resources/Resource Group has been deleted
 












<br />
