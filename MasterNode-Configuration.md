Linux daemon

* [Install It](https://github.com/volcoin/volcoin/wiki/Build-Linux-Daemon) , sync and follow this commands
* ./volcoind masternode genkey (Copy the response)
* ./volcoind getaccountaddress MN (To create a new address for the MasterNode)
* Transfer 35.000 VOL to the address created on previous step and, and wait for 20 confirmations
* ./volcoind masternode outputs
* Stop the wallet with ./volcoind stop
* Edit the config with nano ~/.VolCoin/VolCoin.conf and add your parameters like this example
* Open the port on your router/firewall
* Start the wallet with ./volcoind
* Start the masternode with ./volcoind masternode start
* Check if you are on the masternode list ./volcoind masternode list pubkey

