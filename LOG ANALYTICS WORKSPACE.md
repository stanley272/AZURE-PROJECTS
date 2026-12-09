You should also configure diagnostic logging.
1. Search for Log Analytics workspaces.
2. Create a workspace named LAW-NETWORK-LAB.
3. Open AZFW-HUB.
4. Select Diagnostic settings.
5. Select Add diagnostic setting.
6. Name it AZFW-DIAGNOSTICS.
7. Select the available firewall network rule and application rule log categories.
8. Select Send to Log Analytics workspace.
9. Choose LAW-NETWORK-LAB.
10. Save.


KQL query:

    AZFWNetworkRule
    | where TimeGenerated > ago(1h)
    | project TimeGenerated,
              SourceIp,
              DestinationIp,
              DestinationPort,
              Protocol,
              Action
    | order by TimeGenerated desc
