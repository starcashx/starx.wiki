**VPS Masternode Setup Guide**


**Introduction**

This guide is for a single masternode, on a Ubuntu 16.04 64bit server (VPS) running headless and will be controlled from the wallet on your local computer (Control wallet). The wallet on the the VPS will be referred to as the Remote wallet.

First the basic requirements:

1. 3000STARX for MN Collateral

2. A main computer (Your everyday computer) – This will run the control wallet, which holds your MN Collateral and can be turned on and off without affecting the masternode.

3. Masternode Server (VPS – The computer that will be on 24/7)

4. A unique IP address for your VPS / Remote wallet


The basic reasoning for these requirements is that, you get to keep your STARX in your local wallet and host your masternode remotely, securely.


**Local Wallet Configuration**

1. Using the control wallet, enter the debug console (Tools >help - Debug console) and type the following command: `masternode genkey` (This is masternode’s privkey for later use.)


2. Then enter the following command: `getaccountaddress mn1` (name mn1 can be changed to any other name.)


3. Next, send 3000 STARX to the address you generated in step 2 (Be 100% sure that you entered the address correctly. You can verify this when you paste the address into the “Pay To:” field, the label will autopopulate with the name you chose”, also make sure this is exactly 3000 STARX. No less, no more.) – Be absolutely 100% sure that this is copied correctly. And then check it again. We cannot help you, if you send 3000 STARX to an incorrect address.


4. Enter the command into the console: `masternode outputs` (This gets the proof of transaction of sending MN Collateral. Transaction needs 1 confirmation to show that data.)


5. In **Masternodes** wallet tab, click **Create** and fill in the needed details: 
* Alias (this is the name of address you choose in step 2) 
* Address (vps IP:port) 
* PrivKey (result generated from step 1) 
* TxHash (result from step 4) 
* Ouput Index (this is the second result generated in step 4, its mostly 0 or 1)  
Example: txhash: cc5220e580d14409ddcdb6ee6457c476cd58436a5ebf74f9038325a1793b90da output , index: 0
* Reward Address - leave blank
* Reward % - leave blank


**VPS Remote wallet install**

Log in to your VPS console as root or sudo user and copy paste lines:

`cd ~ && sudo apt-get update && sudo apt-get install unzip nano libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev software-properties-common -y`

`sudo add-apt-repository ppa:bitcoin/bitcoin -y`

`sudo apt-get install libboost-all-dev -y`

`sudo apt-get update && sudo apt-get install libdb5.2-dev libdb5.2++-dev libminiupnpc-dev libevent-2.0-5 libevent-pthreads-2.0-5 libevent-dev -y && wget https://github.com/starcashx/starx/releases/download/2.0.0.1/Ubuntu16.04.zip && unzip Ubuntu16.04.zip`

`./StarCashXd`
(It should show configuration file error)

**Configuration file**

`nano ~/.Starcashx/Starcashx.conf`


Make the config look like this:

`rpcuser=long random username`

`rpcpassword=longer random password`

`rpcallowip=127.0.0.1`

`server=1`

`daemon=1`

`logtimestamps=1`

`maxconnections=256`

`masternode=1`

`masternodeprivkey=Result of Step 1 from Local Wallet Configuration`


Make sure to replace rpcuser and rpcpassword with your own.

to exit the editor press Ctrl+o, enter and Ctrl+x


**Start your masternode**

Now, you need to finally start these things in this order – Start the daemon client in the VPS. 

`cd ~ && ./StarCashXd` (Let it fully sync)

Check block height with: `./StarCashXd getinfo`

Once the blocks number is the same that you can see in the help-debug window-information of your synced local wallet, or on the block explorer, it means your vps wallet is synced.

In your local wallet,  go to Masternodes -> My Masternodes. Press Update.

If you did the procedure to setup your local wallet, you should see your masternode so UNLOCK wallet if it is locked and press **Start all** and then Update again.


You should see "Masternode is Running."


You don't need to keep you local open now. 


Your VPS "masternode status" command should show when it works fine.
    "status" : 9,
    "pubKeyMasternode" : "yourpubkey",
    "notCapableReason" : "Could not find suitable coins!"


DO NOT hit "Start" or "Start all" everytime when you open your local to check of working masternode. Press "Update", wait for list of all masternode to refresh and then press "Update" again.


If you get VPS masternode status: 
    "status" : 2,
    "pubKeyMasternode" : "yourpubkey",
    "notCapableReason" : "Could not find suitable coins!"


Check masternode 3000 STARX trasation if it has minimum 15 confirmations. 
or
Restart your local wallet , go to Masternodes -> My Masternodes. Press Update. Select masternode from list and press Start. Press Update again.
