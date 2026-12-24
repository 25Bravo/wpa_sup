# Start
`wpa_cli` : starts the wpa_cli prompt
# Scanning
`scan` : makes wifi radio scan for networks
`scan_reslts` : shows results of scan
# Add network
`add_network` : opens network configuration
`set_network 0 ssid "<ssidOfNetwork>"` : sets network SSID</br>
`set_network 0 psk "<wifiPassword>"` : sets password(Preshared Key [PSK])
*if no password on network* `set_network 0 key_mgmt NONE`
`enable_network 0` : enables network 
# Save and exit
`save_config` : saves config
`quit` : exits wpa_cli
