# Cold/Hot Wallet Setup

## QT Wallet Setup

Synchronized your local wallet.

Go to VolCoin Nodes section and select VolCoin Nodes tab

Click on Create... button

In the Alias field, write any name for your VolCoin Node.

In the Address field, VPS IP address : port P2P (default 53310) click OK.

Click Copy address button and Send to the address 35000 VOL exactly, and wait for 20 confirmations

Click button “Get Config” and copy the contents.

Create or Edit a file named VolCoin.conf inside this folder

Windows: C:\Users\<YOUR_USER>\Appdata\Roaming\VolCoin

Mac: ~/Library/Application Support/VolCoin

Linux: ~/.VolCoin

Replace the rpcuser, rpcpass and port field.

Open the port on your router/firewall

Unlock and Restart the wallet

Press button Start to start your VolCoin MasterNode

## VPS Setup
Get a VPS from a provider like [DigitalOcean](https://m.do.co/c/aba49f6533a5) (with this link you get 10$ free)

Recommended VPS size at least 1gb RAM

It must be Ubuntu 16.04 (Xenial)

Log into your VPS and [install](https://github.com/volcoin/volcoin/wiki/Build-Linux-Daemon) the VolCoin daemon following this [guide](https://github.com/volcoin/volcoin/wiki/Build-Linux-Daemon)

Wait for Synchronize it

Stop the wallet with ./volcoind stop

Edit the config with nano ~/.VolCoin/VolCoin.conf with the same config than your local wallet

Open the port on your router/firewall

Start the wallet with ./volcoind

Start the Masternode with ./volcoind masternode start ,  you will get masternode started remotely response

Check if you are on the QT Wallet Masternode list