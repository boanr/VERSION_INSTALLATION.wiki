[WINDOS 11 ](https://www.microsoft.com/software-download/windows11)：
掛載 ISO 後假設是 D 槽=>DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /Source:D:\sources\sxs /LimitAccess



WINDOS VERSION SEARCH :=WINVER

# 查看記憶體
Get-Process |
Sort-Object WorkingSet -Descending |
Select-Object -First 20 Name,
@{N="Memory(MB)";E={:Round($_.WorkingSet64/1MB,0)}}



# 關閉防火牆# 
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
``
# Windows 搜尋索引服務# 
Stop-Service WSearch

# Memory Compression# 
Windows 10 會壓縮記憶體來省空間，但壓縮本身也吃 CPU 和記憶體。在小機器上關掉反而比較順。
## # 停用
 Disable-MMAgent -mc

## # 啟用
 Enable-MMAgent -mc

# Superfetch (SysMain)
Superfetch 會預載常用程式到記憶體裡。記憶體不夠的機器上這個功能只會幫倒忙。
## # 停用
Stop-Service -Force -Name "SysMain"; Set-Service -Name "SysMain" -StartupType Disabled

## # 啟用
Stop-Service -Force -Name "SysMain"

# Windows Network Data Usage Monitor
追蹤網路流量用的服務，關掉可以省一點記憶體。
# 停用
Set-ItemProperty -Path "HKLM:\SYSTEM\ControlSet001\Services\Ndu\" -Name Start -Value 4

# 啟用
Set-ItemProperty -Path "HKLM:\SYSTEM\ControlSet001\Services\Ndu\" -Name Start -Value 2




# Windows Defender# 
即時防護在背景持續掃描，記憶體和 CPU 都吃不少。如果是封閉環境可以考慮關掉。
## # 停用
reg add “HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender” /v “DisableAntiSpyware” /d 1 /t REG_DWORD /f


Set-MpPreference -DisableIntrusionPreventionSystem $true -DisableIOAVProtection $true -DisableRealtimeMonitoring $true -DisableScriptScanning $true -EnableControlledFolderAccess Disabled -EnableNetworkProtection AuditMode -Force -MAPSReporting Disabled -SubmitSamplesConsent NeverSend

# OneDrive
不需要雲端同步的話，把 OneDrive 從檔案總管隱藏掉：
## # 停用
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v OneDrive /f
C:\Windows\SysWOW64\OneDriveSetup.exe /uninstall

## # 啟用
Set-ItemProperty -Path $regkey1, $regkey2 -Name System.IsPinnedToNameSpaceTree -Value 1


