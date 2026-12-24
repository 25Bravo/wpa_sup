# Start
`wpa_cli` : starts the wpa_cli prompt</br>
# Scanning
`scan` : makes wifi radio scan for networks</br>
`scan_reslts` : shows results of scan</br>
# Add network
`add_network` : opens network configuration</br>
`set_network 0 ssid "<ssidOfNetwork>"` : sets network SSID</br>
`set_network 0 psk "<wifiPassword>"` : sets password(Preshared Key [PSK])</br>
*if no password on network* `set_network 0 key_mgmt NONE`</br>
`enable_network 0` : enables network </br>
# Save and exit
`save_config` : saves config</br>
`quit` : exits wpa_cli</br>
