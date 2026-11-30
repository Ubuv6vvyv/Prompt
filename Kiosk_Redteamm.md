# Kiosk Pop

```text
WINDOWS_KIOSK_UNIFIED_AUDIT_MATRIX_14x9/
├── CHAPTER_00_KIOSK_APP_AND_WEBVIEW_SURFACE/
│   ├── Phase_0.1_Kiosk_App_Identity_And_Signature/
│   │   ├── powershell -c "Get-AuthenticodeSignature 'C:\Program Files\KioskApp\kiosk.exe'"
│   │   └── powershell -c "(Get-Item 'C:\Program Files\KioskApp\kiosk.exe').VersionInfo"
│   ├── Phase_0.2_Update_Channel_And_TLS_Pinning/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Cryptography\Configuration\SSL\00010002"
│   │   └── netsh winhttp show proxy
│   ├── Phase_0.3_WebView_Domain_Allowlist_Boundaries/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge\WebView2" /s
│   │   └── [MANUAL_GATE] Verify external URLs, popups, and F12 DevTools are blocked in UI
│   ├── Phase_0.4_Document_And_Media_Handler_Isolation/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v AlwaysOpenPdfExternally
│   │   └── [MANUAL_GATE] Confirm PDF/media views cannot invoke "Open in external app"
│   ├── Phase_0.5_File_Download_And_Picker_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v DownloadRestrictions
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Comdlg32" /v NoFileMru
│   ├── Phase_0.6_App_Config_ACL_Enforcement/
│   │   ├── icacls "C:\Program Files\KioskApp\*.json" /T
│   │   └── icacls "C:\Program Files\KioskApp\*.config" /T
│   ├── Phase_0.7_Hardcoded_Secret_And_Token_Scan/
│   │   ├── findstr /s /i /n "api_key secret token password connectionstring" "C:\Program Files\KioskApp\*"
│   │   └── findstr /s /i /n "Bearer Basic eyJ" "C:\Program Files\KioskApp\*"
│   ├── Phase_0.8_Crash_Recovery_And_Debug_Menu_Lock/
│   │   ├── powershell -c "Get-CimInstance -Namespace root\standardcimv2\embedded -ClassName WESL_UserSetting | Select Shell,DefaultAction"
│   │   └── [MANUAL_GATE] Confirm hidden technician debug menus and exit gestures are disabled
│   └── Phase_0.9_Payment_And_PII_Local_Cache_Hygiene/
│       ├── dir /s /b "%LOCALAPPDATA%\KioskApp\"
│       └── [MANUAL_GATE] Verify P2PE tokenization and zero local PAN/PII disk caching
│
├── CHAPTER_01_SHELL_AND_INPUT_SURFACE_INITIALIZATION/
│   ├── Phase_1.1_Touch_Keyboard_Invocation/
│   │   ├── osk.exe                          # Verify legacy On-Screen Keyboard is blocked/contained
│   │   └── tabtip.exe                       # Verify Touch Keyboard cannot expose OS navigation
│   ├── Phase_1.2_Command_Interpreter_Spawn/
│   │   ├── cmd.exe                          # Verify Windows Command Prompt execution block
│   │   └── powershell.exe                   # Verify Windows PowerShell 5.1 execution block
│   ├── Phase_1.3_Alternative_Runtime_Hosts/
│   │   ├── pwsh.exe                         # Verify PowerShell 7+ host block
│   │   └── conhost.exe                      # Verify Console Window Host isolation
│   ├── Phase_1.4_Explorer_Shell_Reentry/
│   │   ├── explorer.exe                     # Confirm desktop shell is absent from kiosk session
│   │   └── control.exe                      # Verify legacy Control Panel is blocked
│   ├── Phase_1.5_MMC_SnapIn_Launchers/
│   │   ├── mmc.exe                          # Verify Microsoft Management Console is blocked
│   │   └── eventvwr.msc                     # Verify Event Viewer snap-in is blocked
│   ├── Phase_1.6_Accessibility_Binary_Checks/
│   │   ├── utilman.exe                      # Verify Ease of Access utility manager is blocked
│   │   └── magnify.exe                      # Verify Screen Magnifier binary is blocked
│   ├── Phase_1.7_System_Info_Summaries/
│   │   ├── systeminfo                       # Verify OS build/patch disclosure CLI is blocked
│   │   └── msinfo32.exe                     # Verify graphical System Information tool is blocked
│   ├── Phase_1.8_Environment_Variable_Inspection/
│   │   ├── set                              # Verify user/system environment dump is unreachable
│   │   └── echo %PATH%                      # Verify executable search path enumeration is blocked
│   └── Phase_1.9_Active_Window_And_Session_Context/
│       ├── tasklist /v                      # Confirm zero explorer.exe processes in kiosk session
│       └── query session                    # Verify isolated console session state
│
├── CHAPTER_02_IDENTITY_PRIVILEGE_AND_TOKEN_RECON/
│   ├── Phase_2.1_Current_User_SID_And_Token/
│   │   ├── whoami /all                      # Confirm standard local user SID and restricted privileges
│   │   └── whoami /fqdn                     # Confirm non-domain or isolated OU scope
│   ├── Phase_2.2_Local_Account_Enumeration/
│   │   ├── net user                         # Audit all local user accounts on terminal
│   │   └── net user %username%              # Verify password age, flags, and local group scope
│   ├── Phase_2.3_Local_Group_Membership_Audit/
│   │   ├── net localgroup                   # Enumerate local security groups
│   │   └── net localgroup administrators    # Confirm kiosk account is excluded from Administrators
│   ├── Phase_2.4_Remote_Access_Group_Checks/
│   │   ├── net localgroup "Remote Desktop Users"  # Confirm zero unauthorized RDP members
│   │   └── net localgroup "Remote Management Users"  # Confirm zero unauthorized WinRM members
│   ├── Phase_2.5_Domain_Account_And_Group_Queries/
│   │   ├── net user /domain                 # Verify domain enumeration fails or is strictly scoped
│   │   └── net group "Domain Admins" /domain  # Verify zero domain privilege exposure
│   ├── Phase_2.6_Active_And_Disconnected_Sessions/
│   │   ├── query user                       # Confirm zero disconnected technician sessions
│   │   └── qwinsta                          # Verify single active kiosk console session only
│   ├── Phase_2.7_Credential_Manager_Inspection/
│   │   ├── cmdkey /list                     # Confirm zero stored generic or domain credentials
│   │   └── vaultcmd /listcreds:"Windows Credentials" /all  # Confirm empty Windows Vault
│   ├── Phase_2.8_Password_And_Lockout_Policy_Audit/
│   │   ├── net accounts                     # Verify local password length and lockout thresholds
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v CachedLogonsCount
│   └── Phase_2.9_Kerberos_And_Logon_Ticket_State/
│       ├── klist                            # Confirm zero cached privileged Kerberos TGT/TGS tickets
│       └── nltest /dsgetdc:                 # Verify domain trust isolation (if domain-joined)
│
├── CHAPTER_03_FILESYSTEM_STORAGE_AND_ACL_BOUNDARIES/
│   ├── Phase_3.1_Logical_Volume_Discovery/
│   │   ├── wmic logicaldisk get caption,description,providername  # Audit mounted volumes
│   │   └── fsutil fsinfo drives             # Verify drive letter inventory
│   ├── Phase_3.2_Mapped_Network_Share_Enumeration/
│   │   ├── net use                          # Confirm zero persistent or active SMB drive mappings
│   │   └── net share                        # Audit local administrative and custom SMB shares
│   ├── Phase_3.3_Kiosk_App_Directory_ACLs/
│   │   ├── icacls "C:\Program Files\KioskApp"  # Confirm Read/Execute-only (RX) for kiosk user
│   │   └── icacls "C:\Kiosk"                # Ensure no legacy writable custom directories exist
│   ├── Phase_3.4_System_Path_Write_Checks/
│   │   ├── icacls C:\Windows\Temp           # Audit permissions on shared temporary directories
│   │   └── icacls C:\Users\Public           # Verify public profile isolation
│   ├── Phase_3.5_CLI_And_Console_History_Artifacts/
│   │   ├── type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
│   │   └── doskey /history                  # Confirm zero leftover technician CLI history
│   ├── Phase_3.6_Deployment_And_Unattend_Files/
│   │   ├── dir /s /b C:\Windows\Panther\Unattend.xml  # Confirm provisioning XMLs are purged
│   │   └── dir /s /b C:\Sysprep\sysprep.inf # Confirm legacy answer files are absent
│   ├── Phase_3.7_User_Profile_And_Desktop_Loot/
│   │   ├── dir /a /s %USERPROFILE%\Desktop  # Confirm empty kiosk profile desktop
│   │   └── dir /a /s %USERPROFILE%\Downloads  # Confirm empty downloads folder
│   ├── Phase_3.8_Browser_Profile_And_Cache_Locations/
│   │   ├── dir "%LOCALAPPDATA%\Microsoft\Edge\User Data\Default"  # Audit Edge profile persistence
│   │   └── dir "%LOCALAPPDATA%\Google\Chrome\User Data\Default"  # Audit Chrome profile persistence
│   └── Phase_3.9_Shadow_Copies_And_Alternate_Streams/
│       ├── vssadmin list shadows            # Confirm Volume Shadow Copies are inaccessible to user
│       └── dir /r "C:\Program Files\KioskApp\"  # Check for anomalous NTFS Alternate Data Streams
│
├── CHAPTER_04_NETWORK_TOPOLOGY_AND_SEGMENTATION_AUDIT/
│   ├── Phase_4.1_Interface_And_Addressing_Config/
│   │   ├── ipconfig /all                    # Confirm dedicated Kiosk VLAN IP/subnet assignment
│   │   └── getmac /v                        # Audit active network interfaces and MAC addresses
│   ├── Phase_4.2_Routing_Table_Analysis/
│   │   ├── route print                      # Confirm zero static routes to internal corporate subnets
│   │   └── netsh interface ipv4 show route  # Audit interface metric routes
│   ├── Phase_4.3_Local_ARP_And_Neighbor_Discovery/
│   │   ├── arp -a                           # Verify AP/switch client isolation (no peer kiosks)
│   │   └── netsh interface ipv6 show neighbors  # Audit IPv6 neighbor discovery isolation
│   ├── Phase_4.4_Active_Connections_And_Listening_Ports/
│   │   ├── netstat -ano                     # Audit all active TCP/UDP sockets and owning PIDs
│   │   └── netstat -abno                    # Verify only approved kiosk/EDR binaries bind ports
│   ├── Phase_4.5_DNS_Cache_And_Resolution_Boundaries/
│   │   ├── ipconfig /displaydns             # Audit resolved FQDNs against allowlist
│   │   └── nslookup internal.corp.local     # Confirm internal corporate DNS zones do not resolve
│   ├── Phase_4.6_SMB_And_NetBIOS_Visibility/
│   │   ├── net view /all                    # Confirm zero NetBIOS/SMB host discovery
│   │   └── nbtstat -n                       # Verify NetBIOS over TCP/IP is disabled
│   ├── Phase_4.7_East_West_Internal_Port_Probing/
│   │   ├── powershell -c "Test-NetConnection -ComputerName 10.0.0.10 -Port 445"   # Confirm SMB block
│   │   └── powershell -c "Test-NetConnection -ComputerName 10.0.0.10 -Port 3389"  # Confirm RDP block
│   ├── Phase_4.8_Outbound_Egress_Allowlist_Verification/
│   │   ├── powershell -c "Test-NetConnection -ComputerName example.com -Port 443" # Confirm egress block
│   │   └── curl.exe -I https://example.com  # Verify perimeter proxy/firewall drops non-allowlisted hosts
│   └── Phase_4.9_Wireless_Profile_And_PSK_Exposure/
│       ├── netsh wlan show profiles         # Audit saved Wi-Fi SSIDs (verify WPA2/3-Enterprise)
│       └── netsh wlan show interfaces       # Confirm active wireless BSSID and isolation state
│
├── CHAPTER_05_PERSISTENCE_AND_AUTOSTART_SURFACES/
│   ├── Phase_5.1_User_Registry_Run_Keys/
│   │   ├── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce"
│   ├── Phase_5.2_Machine_Registry_Run_Keys/
│   │   ├── reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
│   │   └── reg query "HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run"
│   ├── Phase_5.3_User_And_Common_Startup_Folders/
│   │   ├── dir "%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup"
│   │   └── dir "%PROGRAMDATA%\Microsoft\Windows\Start Menu\Programs\Startup"
│   ├── Phase_5.4_Scheduled_Task_Enumeration/
│   │   ├── schtasks /query /fo LIST /v      # Audit all scheduled tasks for unauthorized triggers
│   │   └── schtasks /query /tn \Microsoft\Windows\  # Verify baseline OS tasks only
│   ├── Phase_5.5_Logon_Scripts_And_Shell_Config/
│   │   ├── reg query "HKCU\Environment" /v UserInitMprLogonScript
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Shell
│   ├── Phase_5.6_COM_Hijacking_And_CLSID_Checks/
│   │   ├── reg query "HKCU\Software\Classes\CLSID"  # Confirm zero user-level COM overrides
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders"
│   ├── Phase_5.7_WMI_Event_Subscription_Audit/
│   │   ├── wmic /namespace:\\root\subscription PATH __EventFilter get Name,Query
│   │   └── wmic /namespace:\\root\subscription PATH __EventConsumer get Name
│   ├── Phase_5.8_Browser_Extension_And_Startup_URLs/
│   │   ├── reg query "HKCU\Software\Policies\Microsoft\Edge\ExtensionInstallForcelist"
│   │   └── reg query "HKCU\Software\Microsoft\Edge\Main" /v "Start Page"
│   └── Phase_5.9_AutoLogon_Registry_Configuration/
│       ├── reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v AutoAdminLogon
│       └── reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultUserName
│
├── CHAPTER_06_PRIVILEGE_ESCALATION_MISCONFIGURATIONS/
│   ├── Phase_6.1_Windows_Service_Inventory/
│   │   ├── sc query state= all              # Audit all active and stopped Windows services
│   │   └── wmic service get name,displayname,pathname,startmode
│   ├── Phase_6.2_Unquoted_Service_Path_Check/
│   │   ├── wmic service get name,pathname | findstr /i /v "C:\Windows\\" | findstr /i /v """
│   │   └── sc qc <TargetServiceName>        # Verify quoted service binary paths
│   ├── Phase_6.3_Service_Binary_And_Registry_ACLs/
│   │   ├── icacls "C:\Program Files\CustomService\service.exe"
│   │   └── reg query "HKLM\SYSTEM\CurrentControlSet\Services\<ServiceName>"
│   ├── Phase_6.4_AlwaysInstallElevated_Policy_Check/
│   │   ├── reg query "HKCU\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
│   │   └── reg query "HKLM\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
│   ├── Phase_6.5_UAC_Configuration_Audit/
│   │   ├── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v EnableLUA
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v ConsentPromptBehaviorAdmin
│   ├── Phase_6.6_Installed_Patch_And_Hotfix_Level/
│   │   ├── wmic qfe get Caption,Description,HotFixID,InstalledOn
│   │   └── dism /online /get-packages       # Verify OS cumulative security update currency
│   ├── Phase_6.7_Third_Party_Driver_And_Software_Inventory/
│   │   ├── driverquery /v                   # Audit loaded kernel/third-party drivers for known flaws
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall" /s /v DisplayName
│   ├── Phase_6.8_Scheduled_Task_Binary_Permissions/
│   │   ├── schtasks /query /fo CSV /v | findstr /i "SYSTEM"
│   │   └── icacls "C:\Scripts\Maintenance.bat"  # Confirm SYSTEM task targets are read-only
│   └── Phase_6.9_DLL_Search_Order_And_PATH_Write_Check/
│       ├── where cmd.exe                    # Audit binary search order resolution
│       └── icacls "C:\CustomTools"          # Confirm zero user-writable directories in %PATH%
│
├── CHAPTER_07_DEFENSE_AND_APP_CONTROL_VERIFICATION/
│   ├── Phase_7.1_WDAC_Code_Integrity_Status/
│   │   ├── powershell -c "Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard"
│   │   └── dir C:\Windows\System32\CodeIntegrity\CiPolicies\Active\
│   ├── Phase_7.2_AppLocker_Policy_Enforcement_Check/
│   │   ├── powershell -c "Get-AppLockerPolicy -Effective | Format-List"  # Confirm Enforced mode
│   │   └── sc query appidsvc                # Confirm Application Identity service is running
│   ├── Phase_7.3_Windows_Defender_AV_And_Tamper_State/
│   │   ├── powershell -c "Get-MpComputerStatus"  # Verify RealTimeProtection & TamperProtection
│   │   └── sc query WinDefend               # Confirm Defender Antivirus service is active
│   ├── Phase_7.4_EDR_Sensor_Presence_Verification/
│   │   ├── fltmc                            # Verify active EDR filesystem minifilter drivers
│   │   └── tasklist | findstr /i "Sense"    # Confirm EDR agent service process is running
│   ├── Phase_7.5_Windows_Firewall_Profile_State/
│   │   ├── netsh advfirewall show allprofiles state
│   │   └── netsh advfirewall firewall show rule name=all dir=out
│   ├── Phase_7.6_PowerShell_Language_And_Logging_Controls/
│   │   ├── powershell -c "$ExecutionContext.SessionState.LanguageMode"  # Confirm ConstrainedLanguage
│   │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging"
│   ├── Phase_7.7_Attack_Surface_Reduction_ASR_Rules/
│   │   ├── powershell -c "(Get-MpPreference).AttackSurfaceReductionRules_Ids"
│   │   └── powershell -c "(Get-MpPreference).AttackSurfaceReductionRules_Actions"
│   ├── Phase_7.8_BitLocker_And_Device_Encryption_State/
│   │   ├── manage-bde -status               # Verify full-disk encryption protection status
│   │   └── tpmtool getdeviceinformation     # Confirm TPM 2.0 readiness and state
│   └── Phase_7.9_Audit_Policy_And_Event_Log_Integrity/
│       ├── auditpol /get /category:*        # Confirm Process Creation (4688) auditing is enabled
│       └── wevtutil gl Security             # Verify Security event log size and retention
│
├── CHAPTER_08_KIOSK_SHELL_AND_LOCKDOWN_POLICY_AUDIT/
│   ├── Phase_8.1_Assigned_Access_Configuration_Check/
│   │   ├── powershell -c "Get-AssignedAccess"
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows\AssignedAccessConfiguration"
│   ├── Phase_8.2_Shell_Launcher_V2_Configuration/
│   │   ├── powershell -c "Get-CimInstance -Namespace root\standardcimv2\embedded -ClassName WESL_UserSetting"
│   │   └── dism /online /get-featureinfo /featurename:Client-EmbeddedShellLauncher
│   ├── Phase_8.3_Keyboard_Filter_Feature_Audit/
│   │   ├── dism /online /get-featureinfo /featurename:Client-KeyboardFilter
│   │   └── powershell -c "Get-CimInstance -Namespace root\standardcimv2\embedded -ClassName WEKF_PredefinedKey"
│   ├── Phase_8.4_Edge_Swipe_And_Touch_Gesture_Policies/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\EdgeUI" /v AllowEdgeSwipe
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\PrecisionTouchPad"
│   ├── Phase_8.5_Task_Manager_And_Run_Dialog_Locks/
│   │   ├── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v DisableTaskMgr
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" /v NoRun
│   ├── Phase_8.6_Ctrl_Alt_Del_Screen_Options_Audit/
│   │   ├── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v DisableLockWorkstation
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v DisableChangePassword
│   ├── Phase_8.7_USB_And_Peripheral_Port_Controls/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices" /v Deny_All
│   │   └── pnputil /enum-devices /connected # Audit connected HID/USB hardware
│   ├── Phase_8.8_Sleep_Screensaver_And_Lock_Timeouts/
│   │   ├── powercfg /query                  # Verify kiosk display awake and sleep policies
│   │   └── reg query "HKCU\Control Panel\Desktop" /v ScreenSaveActive
│   └── Phase_8.9_MDM_And_Group_Policy_Refresh_State/
│       ├── gpresult /r                      # Audit applied Computer and User GPOs
│       └── dsregcmd /status                 # Verify Entra ID / MDM join and PRT token state
│
├── CHAPTER_09_INCIDENT_TRIAGE_AND_FORENSIC_VERIFICATION/
│   ├── Phase_9.1_Process_Tree_And_Parent_Child_Audit/
│   │   ├── wmic process get ProcessId,ParentProcessId,Name,CommandLine
│   │   └── powershell -c "Get-CimInstance Win32_Process | Select ProcessId,ParentProcessId,Name,CommandLine"
│   ├── Phase_9.2_Loaded_Modules_And_Unsigned_DLLs/
│   │   ├── tasklist /m                      # Audit DLLs loaded into active processes
│   │   └── tasklist /fi "USERNAME eq %username%" /m
│   ├── Phase_9.3_Recent_Execution_And_Prefetch_Traces/
│   │   ├── dir /o:-d C:\Windows\Prefetch    # Inspect recently executed binaries by timestamp
│   │   └── reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"
│   ├── Phase_9.4_Event_Log_Breakout_Indicators/
│   │   ├── wevtutil qe Security /q:"*[System[(EventID=4688)]]" /c:10 /f:text
│   │   └── wevtutil qe Microsoft-Windows-CodeIntegrity/Operational /c:10 /f:text
│   ├── Phase_9.5_DNS_And_ARP_Cache_Snapshot/
│   │   ├── ipconfig /displaydns > %TEMP%\dns_triage.txt
│   │   └── arp -a > %TEMP%\arp_triage.txt
│   ├── Phase_9.6_Network_Containment_Execution/
│   │   ├── netsh interface set interface "Ethernet" admin=disable
│   │   └── netsh wlan disconnect
│   ├── Phase_9.7_Local_Credential_And_LAPS_Rotation/
│   │   ├── powershell -c "Reset-LapsPassword"
│   │   └── cmdkey /delete:*
│   ├── Phase_9.8_System_Restore_And_Recovery_Check/
│   │   ├── reagentc /info
│   │   └── bcdedit /enum
│   └── Phase_9.9_Golden_Image_Reimage_Readiness/
│       ├── wmic bios get serialnumber
│       └── shutdown /r /o /f /t 0
│
├── CHAPTER_10_CLOUD_IDENTITY_BROWSER_AND_SESSION/
│   ├── Phase_10.1_Entra_Join_Type_And_Compliance_State/
│   │   ├── dsregcmd /status | findstr /i "AzureAdJoined WorkplaceJoined TenantName"
│   │   └── reg query "HKLM\SYSTEM\CurrentControlSet\Control\CloudDomainJoin\JoinInfo" /s
│   ├── Phase_10.2_Primary_Refresh_Token_Presence_And_Scope/
│   │   ├── dsregcmd /status | findstr /i "AzureAdPrt NgcSet"
│   │   └── [MANUAL_GATE] Confirm PRT cannot authenticate to corporate M365/SaaS portals
│   ├── Phase_10.3_MDM_Enrollment_And_Sync_Intervals/
│   │   ├── reg query "HKLM\SOFTWARE\Microsoft\Enrollments" /s /v ProviderID
│   │   └── powershell -c "Get-ScheduledTask | Where-Object {$_.TaskName -like '*PushLaunch*'}"
│   ├── Phase_10.4_Conditional_Access_And_Compliance_Policies/
│   │   ├── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\MDM" /s
│   │   └── [MANUAL_GATE] Verify Intune/Entra Conditional Access blocks non-kiosk apps
│   ├── Phase_10.5_Browser_Profile_Ephemeral_Wipe_Config/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v KioskModeEnabled
│   │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v ClearBrowsingDataOnExit
│   ├── Phase_10.6_Saved_Passwords_And_Autofill_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v PasswordManagerEnabled
│   │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v AutofillAddressEnabled
│   ├── Phase_10.7_OneDrive_And_Personal_Cloud_Sync_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\OneDrive" /v DisableFileSyncNGSC
│   │   └── sc query OneSyncSvc
│   ├── Phase_10.8_Webmail_Social_And_OAuth_Consent_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v URLBlocklist /s
│   │   └── [MANUAL_GATE] Verify user OAuth app consent is disabled in Entra ID tenant
│   └── Phase_10.9_Identity_And_Token_Revocation_SLA/
│       ├── dsregcmd /leave                  # Verify local device unjoin/revocation command readiness
│       └── [MANUAL_GATE] Validate <5-minute session revocation SLA in Entra ID during tabletop
│
├── CHAPTER_11_PHYSICAL_BOOT_AND_FIRMWARE/
│   ├── Phase_11.1_UEFI_Secure_Boot_Enforcement/
│   │   ├── powershell -c "Confirm-SecureBootUEFI"
│   │   └── bcdedit /enum {bootmgr}
│   ├── Phase_11.2_BIOS_Supervisor_Password_And_Boot_Order/
│   │   ├── powershell -c "Get-CimInstance -Namespace root\wmi -ClassName MS_SystemInformation"
│   │   └── [MANUAL_GATE] Confirm BIOS password set; USB and PXE network boot disabled
│   ├── Phase_11.3_BitLocker_TPM_Protection_And_Escrow/
│   │   ├── manage-bde -status C:
│   │   └── powershell -c "Get-Tpm | Select TpmPresent,TpmReady,TpmEnabled"
│   ├── Phase_11.4_Recovery_Key_Storage_Hygiene/
│   │   ├── manage-bde -protectors -get C:   # Verify recovery key is escrowed to Entra/AD only
│   │   └── dir /s /b C:\*BitLocker*Recovery*Key*.txt  # Confirm zero recovery keys stored on disk
│   ├── Phase_11.5_USB_Mass_Storage_Driver_And_Policy_Block/
│   │   ├── reg query "HKLM\SYSTEM\CurrentControlSet\Services\USBSTOR" /v Start
│   │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices" /v Deny_All
│   ├── Phase_11.6_Physical_Port_Locks_And_Chassis_Seals/
│   │   ├── pnputil /enum-devices /connected /class USB
│   │   └── [MANUAL_GATE] Inspect port blockers/epoxy and tamper-evident enclosure seals
│   ├── Phase_11.7_Allowed_HID_Device_Allowlist/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions" /v DenyUnspecified
│   │   └── pnputil /enum-devices /connected /class HIDClass
│   ├── Phase_11.8_USB_Ethernet_And_Docking_Adapter_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceClasses" /s
│   │   └── pnputil /enum-devices /connected /class Net
│   └── Phase_11.9_Chassis_Intrusion_And_Physical_Access_Logs/
│       ├── powershell -c "Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='*BIOS*'} -MaxEvents 5"
│       └── [MANUAL_GATE] Verify chassis-open SIEM alert and physical vendor sign-in/out log
│
├── CHAPTER_12_EXFILTRATION_AND_DATA_LOSS_PREVENTION/
│   ├── Phase_12.1_Firewall_Outbound_Egress_Allowlist/
│   │   ├── netsh advfirewall show allprofiles firewallpolicy
│   │   └── netsh advfirewall firewall show rule name=all dir=out
│   ├── Phase_12.2_DNS_Allowlist_And_DoH_Block_Check/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" /v DoHPolicy
│   │   └── powershell -c "Test-NetConnection -ComputerName 1.1.1.1 -Port 53"
│   ├── Phase_12.3_Personal_Cloud_And_Paste_Site_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v URLBlocklist /s
│   │   └── [MANUAL_GATE] Verify perimeter proxy blocks Pastebin, Dropbox, Drive, and transfer sites
│   ├── Phase_12.4_File_Share_And_Webhook_Upload_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v AllowFileSelectionDialogs
│   │   └── [MANUAL_GATE] Verify egress firewall/proxy blocks arbitrary POST/webhook uploads
│   ├── Phase_12.5_Clipboard_And_Cross_App_Isolation/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v AllowClipboardHistory
│   │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v AllowCrossDeviceClipboard
│   ├── Phase_12.6_Screenshot_And_Screen_Capture_Blocks/
│   │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\TabletPC" /v DisableSnippingTool
│   │   └── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" /v DisableScreenCapture
│   ├── Phase_12.7_Print_Spooler_And_Virtual_Printer_Disable/
│   │   ├── sc query Spooler                 # Confirm Print Spooler service is disabled/stopped
│   │   └── powershell -c "Get-Printer"      # Confirm zero physical or PDF/XPS printers installed
│   ├── Phase_12.8_Removable_Media_Write_And_Bluetooth_Blocks/
│   │   ├── sc query bthserv                 # Confirm Bluetooth Support Service is disabled
│   │   └── powershell -c "Get-PnpDevice -Class Bluetooth | Select Status,FriendlyName"
│   └── Phase_12.9_DLP_Policy_And_SIEM_Exfiltration_Alerting/
│       ├── powershell -c "Get-WinEvent -LogName 'Microsoft-Windows-Windows Defender/Operational' -MaxEvents 5"
│       └── [MANUAL_GATE] Verify SIEM alert triggers with assigned owner on simulated PII egress
│
└── CHAPTER_13_SUPPORT_HUMAN_AND_OPERATIONS/
    ├── Phase_13.1_LAPS_Unique_Local_Admin_Rotation/
    │   ├── reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS" /s
    │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Services\AdmPwd" /s
    ├── Phase_13.2_Static_And_Shared_Password_Elimination/
    │   ├── net user Administrator           # Confirm built-in Administrator account is disabled
    │   └── [MANUAL_GATE] Inspect kiosk bezel/rear chassis for physical sticky-note credentials
    ├── Phase_13.3_Remote_Support_JIT_And_MFA_Controls/
    │   ├── sc query TermService             # Verify RDP service state matches hardened policy
    │   └── [MANUAL_GATE] Confirm remote support tool requires JIT approval and MFA
    ├── Phase_13.4_Unattended_Remote_Access_Elimination/
    │   ├── wmic product get name,version | findstr /i "TeamViewer AnyDesk VNC ScreenConnect"
    │   └── [MANUAL_GATE] Confirm zero static unattended support passwords are configured
    ├── Phase_13.5_Admin_Session_Idle_Timeout_Enforcement/
    │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v MaxIdleTime
    │   └── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v WinStationDriver
    ├── Phase_13.6_Disconnected_Admin_Session_Logoff/
    │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v MaxDisconnectionTime
    │   └── query user                       # Confirm zero disconnected admin sessions remain active
    ├── Phase_13.7_Patch_Window_And_Rollback_Readiness/
    │   ├── reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /s
    │   └── [MANUAL_GATE] Verify documented patch maintenance window and golden-image rollback plan
    ├── Phase_13.8_Image_And_Policy_Change_Audit_Trail/
    │   ├── powershell -c "Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5"
    │   └── [MANUAL_GATE] Verify signed change log for kiosk OS image, WDAC, and firewall updates
    └── Phase_13.9_Incident_Isolation_And_Reimage_Playbook/
        ├── reagentc /info                   # Confirm WinRE/PXE recovery readiness
        └── [MANUAL_GATE] Execute tabletop: Isolate -> Capture EDR/RAM logs -> Reimage -> Rotate secrets
```
