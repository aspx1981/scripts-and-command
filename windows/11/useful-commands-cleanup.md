# Windows Update Cleanup:
net stop wuauserv\
net stop bits\
mdir /s /q C:\Windows\SoftwareDistribution\
net start wuauserv\
net start bits\

# WinSxS Cleanup :
Dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase

# System Volume Information Cleanup :
vssadmin delete shadows /for=C: /all
