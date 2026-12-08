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
- 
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

----Under the remote peering settings, configure:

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














  
