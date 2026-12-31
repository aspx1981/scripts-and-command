# Windows Update Cleanup:
net stop wuauserv\
net stop bits\
mdir /s /q C:\Windows\SoftwareDistribution\
net start wuauserv\
net start bits\

# Cleanup WinSxS:
Dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase
