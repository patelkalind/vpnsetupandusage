<p align="center">
<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/223f4838-a178-44cc-948c-5e0af92b9bf1"/>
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

- Step 1 – Create a Windows Virtual Machine (set it up to another country)
- Step 2 – Download Proton VPN (free, NOT paid)
- Step 3 – Observe the IP addresses from the host computer, VM, and VPN
- Step 4 – Display webpage examples of franchises from each country (seen in Part 2)


<h2>Actions and Observations</h2>

**Create a Virtual Machine**

Before we begin, go to https://whatismyipaddress.com/ FROM WITHIN YOUR OWN MACHINE and take note of this in a text file (for safety reasons, the IP address is censored)


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/a3469b82-f677-4f3b-83c9-5c3424b1f570" />


 
Even though the IP address is censored, the location is still visible, and it shows that the host computer's IP is based in New York, United States.


After finding the IP address of the host computer, the next step is to create a Virtual Machine and Resource Group


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/e15aec89-fca7-4d82-8d5b-1e5df1f21a3e" />


 

Create a Windows 10 Virtual Machine in another geographic location (in this case, the geographic location will be India)


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/29ee659a-225f-46a4-8564-3cff368e47ce" />


 
As shown above, it’s set to India, and the VM is named “VPN-VM”



Next, assign the VM to Windows 10


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/99aaf093-8616-4f3e-bb56-c60431311980" />


 
Create a Username and Password for the VM.  In this case, the username is labuser, but you may choose a different name


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/e13a79dd-4a76-4c29-876d-6ef819746311" />



 
Click “Review and Create” once everything is finalized


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/292f278e-df6c-4f5a-8c2a-d13d79e184b7" />


 
The deployment of the VM is now in progress


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/55c22c3e-636c-4d09-acc8-b41d1a187c08" />


 
The deployment of the VM is now complete


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/6f50a84f-ed35-4a36-bb6b-d90412c2de4c" />


 
Once the deployment of the VM set to India is finished, it’s now time to log into the VM with Remote Desktop

*Virtual Machine (India)*

Browse to https://whatismyipaddress.com/ and take note of this in a text file


<img width="975" height="523" alt="image" src="https://github.com/user-attachments/assets/86fa922a-3abe-4b77-b7b6-a18a65650ccb" />


 
As you can see above, the IP address (censored for safety reasons) is based in Pune, Maharashtra, India.

Now it’s time to return to the host computer and sign up for ProtonVPN and test the VPN connection

On your actual computer, sign up for the free version of Proton VPN. I strongly recommend downloading only the free version, as signing up for a paid version will create unnecessary charges if you don’t plan to use it long-term after this demonstration. The link to download it is below: 

https://account.protonvpn.com/signup?plan=free&language=en  


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/3238f8aa-55e1-4ab6-b8b0-d08e0d4ba23e" />


 
Once you have created your account with Proton VPN, return to the VM to set it up

Back within your VM, download the *Proton VPN* client


<img width="975" height="523" alt="image" src="https://github.com/user-attachments/assets/b4ffb506-2035-4be7-a37d-ef914d769526" />


 
Within ProtonVPN's website, click Downloads and download it based on your device


<img width="975" height="523" alt="image" src="https://github.com/user-attachments/assets/162884f8-3834-472e-ae6f-9ca93559cbec" />



 
Due to the virtual machine being a Windows 10 OS, make sure to download Proton VPN for Windows


<img width="975" height="523" alt="image" src="https://github.com/user-attachments/assets/c0862123-14b1-473f-87af-6a9aa859db59" />


 
After downloading ProtonVPN to your PC, click Open File and Install


<img width="873" height="714" alt="image" src="https://github.com/user-attachments/assets/54670a36-6590-4046-ab87-859e51a49f16" />


 

Log in to the VPN (https://account.protonvpn.com/login) and choose a VPN server in another country (such as Japan for example)


<img width="974" height="633" alt="image" src="https://github.com/user-attachments/assets/77ebb75e-d8e1-4500-9cad-85400bf79d94" />


 
After logging in, click Connect to start the VPN


<img width="974" height="633" alt="image" src="https://github.com/user-attachments/assets/729361a4-bf4f-4583-a784-ad722c32d015" />


 
The VPN will randomly choose a country when you click Connect. In this case, the VPN chose the Netherlands as its IP address.

After this, browse to https://whatismyipaddress.com/  and take note of this in a text file


<img width="975" height="523" alt="image" src="https://github.com/user-attachments/assets/ebabeec7-30de-4aad-85f0-cf4db50c7ad3" />



 
As you can see, the IP address (censored like the previous IP addresses) is assigned to the Netherlands within a VM that was assigned to India in Microsoft Azure. 

The next steps are to observe and note the differences between each website based on its IP address from the host computer, virtual machine, and VPN. Examples of these websites will be shown on a separate page, as the scope of the screenshots is too large to include here. However, these are the examples of the franchises which will be shown on the separate page:


•	*Domino’s*
•	*Pizza Hut*
•	*Disney*
•	*Subway*
•	*Taco Bell*


As for all virtual machine activities that were shown in previous labs, be sure to clean up the files in Azure to avoid charges


Delete the resource group you created in Step 2


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/1807b0e6-dea9-4d57-b904-2289b3d96ad3" />
 


Ensure the resources/Resource Group have been deleted
 


<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/063222f4-f3be-4133-aa31-f5b9f1c13efa" />








<br />
