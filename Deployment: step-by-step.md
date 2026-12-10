      Resource group and virtual networks
      Azure Firewall and Firewall Policy
      Virtual network peering
      Network Security Groups
      Route tables and UDRs
      Virtual machine deployment
      Firewall rules and access configuration
      Connectivity and security testing

## 1. VIRTUAL NETWORKS CONFIGS
HUB VNET

      Basics
      Setting	        Value
      Resource group	  RG-Azure-Network-Lab
      Name	              VNET-HUB
      Region	        East US

IP addresses
- Address space: 10.0.0.0/16
  
            Subnet	                 Address range
            SN-MGMT	                 10.0.1.0/24
            AzureFirewallSubnet	     10.0.2.0/26

Important:
- The firewall subnet name must be exactly AzureFirewallSubnet.
- Do not attach an NSG to AzureFirewallSubnet.
- Do not put ordinary VMs in this subnet.
4. Select Review + create.
5. Select Create.

      APPLICATION VNET
        Setting	                        Value
      Resource group	                  RG-Azure-Network-Lab
      Name	                              VNET-APP
      Region	                        East US
      Address space	                  10.1.0.0/16
      Subnet name	                        SN-APP
      Subnet range	                  10.1.1.0/24

 DATABASE VNET
 
      Setting	                        Value
      Resource group	                  RG-Azure-Network-Lab
      Name	                              VNET-DB
      Region	                        East Us
      Address space	                  10.2.0.0/16
      Subnet name	                        SN-DATA
      Subnet range	                  10.2.1.0/24

## 2. AZURE FIREWALL

      A. Create the Firewall Policy
Search for Firewall policies.
Select Create.
Configure:

      Setting	                        Value
      Resource group	                  RG-Azure-Network-Lab
      Name	                              FW-POLICY-HUB
      Region	                        East US

Tier	Basic if available, otherwise Standard

Select Review + create.
Select Create.
 
      B. Deploy the firewall

Search for Firewalls.
Select Create.
Configure:

      Setting	                        Value
      Resource group	                  RG-Azure-Network-Lab
      Name	                              AZFW-HUB
      Region	                        East US
      Firewall SKU	                  Match your policy tier
      Firewall management	            Use a Firewall Policy
      Firewall Policy	                  FW-POLICY-HUB
      Virtual network	                  Use existing
      Virtual network	                  VNET-HUB
      Subnet	                        AzureFirewallSubnet
      Public IP(Create new)               PIP-AZFW-HUB

 Review the configuration.
 Select Create.

       C. Record the firewall private IP
Open AZFW-HUB---
Under its overview or configuration, record:
- Private IP address.
- Public IP address.
  
-----You will need this private IP when configuring route tables.



## 3. CONFIGURE VNET PEERING 

      A. Peer VNET-HUB with VNET-APP
Open VNET-HUB.
Select Peerings under Settings.
Select Add.
Configure:

      Setting	                          Value
      Peering name	                    HUB-TO-APP
      Remote virtual network	              VNET-APP
      Allow virtual network access	        Enabled
      Allow forwarded traffic	              Enabled
      Allow gateway transit	              Disabled

---->Under the remote peering settings, configure:

      Setting	                        Value
      Remote peering name	            APP-TO-HUB
      Allow virtual network access	      Enabled
      Allow forwarded traffic	            Enabled
      Use remote gateways	            Disabled

Select Add.

      B. Peer VNET-HUB with VNET-DB
Repeat the same procedure.

      Setting	                        Value
      Hub peering	                        HUB-TO-DB
      Remote peering	                  DB-TO-HUB
      Remote VNet	                        VNET-DB
      Allow virtual network access	      Enabled
      Allow forwarded traffic	            Enabled
      Gateway transit	                  Disabled

-----Ensure the peering status is Connected in both directions.


## 4 . CREATE NETWORK SECURITY GROUPS
      A. NSG for management
      
Create NSG-MGMT.
Search Network security groups.
Select Create.
Select your resource group and region.
Enter NSG-MGMT.
Create it.

Add an inbound rule:

      Field	                              Value
      Source	                        IP Addresses
      Source IP	                        Your current public IPv4 /32
      Source port	                        *
      Destination	                        Any
      Destination port	                  22
      Protocol	                        TCP
      Action	                        Allow
      Priority	                        100
      Name	                              Allow-SSH-MyIP

----Attach this NSG to SN-MGMT.
This allows SSH to your jumpbox only from your current public IP.

      B. NSG for application

Create NSG-APP.

Add this inbound rule:

      Field	                              Value
      Source	                        IP Addresses
      Source IP	                        10.0.1.0/24
      Destination	                        Any
      Destination port	                  22
      Protocol	                        TCP
      Action	                        Allow
      Priority	                        100
      Name	                              Allow-SSH-From-MGMT

----Associate it with SN-APP.

      C. NSG for database
      
Create NSG-DB.

Add two inbound rules:

Rule 1: SSH from management

      Field	                              Value
      Source	                        10.0.1.0/24
      Destination port	                  22
      Protocol	                        TCP
      Action	                        Allow
      Priority	                        100

Rule 2: Database access from application

      Field	                              Value
      Source	                        10.1.1.0/24
      Destination port	                  3306
      Protocol	                        TCP
      Action	                        Allow
      Priority	                        110

----Associate it with SN-DATA.



## 5. CONFIGURE ROUTE TABLES

      A. Create RT-APP
Search for Route tables.
Select Create.
Enter:

      Setting	                        Value
      Name	                              RT-APP
      Resource group	                  RG-Azure-Network-Lab
      Region	                        East US
      Propagate gateway routes	      No


Create the route table.
Open it.
Select Routes.
Select Add.

Configure:

      Field	                              Value
      Route name	                        DEFAULT-TO-FIREWALL
      Destination type	                  IP Addresses
      Destination	                        0.0.0.0/0
      Next hop type	                  Virtual appliance
      Next hop address	                  Actual firewall private IP

Select Add.

---Now open Subnets and select Associate.

- Virtual network: VNET-APP
- Subnet: SN-APP

  
      B. Create RT-DB
Repeat the same steps.

      Setting	                        Value
      Route table                        	RT-DB
      Route name	                        DEFAULT-TO-FIREWALL
      Destination                        	0.0.0.0/0
      Next hop type	                  Virtual appliance
      Next hop address	                  Actual firewall private IP
      Associated VNet	                  VNET-DB
      Associated subnet	                  SN-DATA


## 6. DEPLOY VIRTUAL MACHINES

---We need three VMs to demonstrate the network architecture:

      VM	        VNet	Subnet	Public IP
      VM-JUMPBOX	 VNET-HUB	SN-MGMT	Yes
      VM-APP01	 VNET-APP	SN-APP	No
      VM-DB01	 VNET-DB	SN-DATA	No

**The jumpbox will be your administrative entry point. The other two VMs will have private IP addresses only.

      A. Deploy VM-JUMPBOX
Search for Virtual machines.
Select Create → Azure virtual machine.

      Under Basics:
      Setting	                                    Value
      Resource group	                              RG-Azure-Network-Lab
      VM name	                                    VM-JUMPBOX
      Region	                                    East US
      Image	                                          Ubuntu Server LTS
      Size	                                          Smallest suitable burstable size
      Authentication	                              SSH public key
      Username	                                    azureadmin
      Generate or provide an SSH key pair.
Under Networking:
   
      Setting	                                    Value
      VNet	                                          VNET-HUB
      Subnet	                                    SN-MGMT
      Public IP	                                    Create new
      NSG	                                          Use NSG-MGMT

Review and create.
---->Record the VM's public and private IP addresses.
   
            B. Deploy VM-APP01
   
Repeat the VM creation process.

      Setting	                                    Value
      Resource group	                              RG-Azure-Network-Lab
      VM name	                                    VM-APP01
      Image	                                          Ubuntu Server LTS
      Authentication	                              SSH public key
      VNet	                                          VNET-APP
      Subnet	                                    SN-APP
      Public IP	                                    None
      NSG	                                          NSG-APP

Use the same SSH public key as your jumpbox, so you can administer the spoke VMs from the jumpbox. Keep your private key secure.


      C. Deploy VM-DB01
      
Repeat again.

      Setting	                                                Value
      Resource group	                                          RG-Azure-Network-Lab
      VM name	                                                VM-DB01
      Image	                                                      Ubuntu Server LTS
      Authentication	                                          SSH public key
      VNet	                                                      VNET-DB
      Subnet	                                                SN-DATA
      Public IP	                                                None
      NSG	                                                      NSG-DB

Record the private IP addresses of both spoke VMs.

----->Checkpoint 2
You should now have three VMs, with only the jumpbox exposed through a public IP.


## 6. CONFIGURE AZURE FIREWALL RULES
At this stage, your firewall exists and your route tables direct spoke traffic through it. However, traffic will not be allowed unless you configure appropriate rules.

Open:
Azure Portal → FW-POLICY-HUB → Settings → Rules → Network rules → Add a rule collection.

      A. Create the SSH management rule
      
      Setting	                      Value
      Collection name	                ALLOW-MGMT-SSH
      Priority	                      200
      Action	                      Allow
      

Add a rule:

      Field	                            Value
      Rule name	                      ALLOW-JUMPBOX-SSH
      Source	                      10.0.1.0/24
      Protocol	                      TCP
      Destination	                      10.1.1.0/24 and 10.2.1.0/24
      Destination ports                 22

This permits your jumpbox to connect to the application and database VMs.

      B. Create the application-to-database rule
      
Add another network rule collection.

      Setting	                              Value
      Collection name	                        ALLOW-APP-DB
      Priority	                              210
      Action	                              Allow

Add this rule:

      Field                                    	Value
      Rule name	                              ALLOW-MYSQL
      Source	                              10.1.1.0/24
      Protocol	                              TCP
      Destination	                              10.2.1.0/24
      Destination port	                        3306

This simulates a real application server accessing a database server.

      C. Create an outbound internet application rule
      
Navigate to:

--Firewall Policy → Rules → Application rules → Add a rule collection.

Configure:

      Setting	                        Value
      Collection name	                  ALLOW-APP-WEB
      Priority	                        200
      Action	                        Allow
      Rule name	                        ALLOW-MICROSOFT-WEB
      Source	                        10.1.1.0/24
      Protocol	                        HTTPS:443
      Destination type	                  FQDN
      Destination	                        www.microsoft.com














  
