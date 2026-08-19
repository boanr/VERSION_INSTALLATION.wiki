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

 sysdm.cpl-> 進階 -> 效能設定 -> 進階 -> 虛擬記憶體，將其改為「系統管理大小」或手動設為 16GB 以上。


【安裝軟體時閃退】
結束背景程序：打開工作管理員，強制關閉所有帶有 setup.exe、msiexec.exe 或 ISSetupPrereq.exe 的背景行程。

重設安裝服務：按 Win + R 鍵輸入 cmd，依序執行 msiexec /unregister 與 msiexec /regserver，完成後重新開機。

清除暫存快取：刪除 C:\Program Files\Common Files\InstallShield\Professional\RunTime 內的衝突殘留檔案。

清理干净系统和您系统账户下的 Temp 目录

 sysdm.cpl-> 進階 -> 效能設定 -> 資料執行防止 -> 為所有windos程式與服務...，選擇安裝程序。

2.檢查 windos installer 是否正常啟動
services.msc>>windos Installer是否正式啟動

3.gpedit.msc>>系統管理範本>>>windos 元件>>>>>windos  Installer>>禁止使用者安裝 設定未配置

4.optionalfeatures>>把 .net 3.5 4.8打開

5.sfc /scannow

Dism /Online /Cleanup-Image /ScanHealth

Dism /Online /Cleanup-Image /RestoreHealth

如果按 Install 就立刻閃退 優先

setup.exe /v"/L*v C:\temp\install.log" /debuglog"C:\temp\setup.log"

這是分開
setup.exe /debuglog"C:\temp\setup.log"

setup.exe /v"/L*v C:\temp\install.log" 

產生客戶的完整 Log

msiexec /i "MacroFlow 4.1.msi" /L*v C:\temp\client.log




C:\Users\HOYETEK03\AppData\Local\Downloaded Installations

C:\Users\HOYETE~1\AppData\Local\Temp

C:\Users\HOYETEK03\AppData\Roaming

C:\Users\HOYETEK03\AppData\Roaming\Microsoft\Windows\Network Shortcuts

C:\Users\HOYETEK03\AppData\Roaming\Microsoft\Windows\Printer Shortcuts

C:\Users\HOYETEK03\AppData\Roaming\Microsoft\Windows\Recent

C:\Users\HOYETEK03\AppData\Roaming\Microsoft\Windows\SendTo

C:\Users\HOYETEK03\AppData\Roaming\Microsoft\Windows\Templates

C:\ProgramData

C:\Users\HOYETEK03\AppData\Local


