ike=aes256gcm16-sha384-prfsha384-ecp384\
esp=aes256gcm16-ecp384,aes256-sha256

ike=aes256gcm16-sha2_256-prfsha256-ecp256\
esp=aes256gcm16-sha2_256-ecp256

    - PowerShell edit VPN Connection Settings: 
Set-VpnConnectionIPsecConfiguration -Name " VPN" \
    -AuthenticationTransformConstants GCMAES256 \
    -CipherTransformConstants GCMAES256 \
    -DHGroup ECP256 \
    -IntegrityCheckMethod SHA256 \
    -PfsGroup ECP256 \
    -EncryptionMethod GCMAES256
