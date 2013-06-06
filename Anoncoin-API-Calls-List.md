# Anoncoin API Calls List
Most of the API Calls in Anoncoin are the same as they are in Bitcoin ([Seen here.](https://en.bitcoin.it/w/index.php?title=Original_Bitcoin_client/API_calls_list&action=view)), with the addition of the following:<br /><br />
`getnetworkhashps [blocks]`<br />

* Returns the estimated network hashes per second based on the last 120 blocks.
* Pass in [blocks] to override # of blocks, -1 specifies since last difficulty change.
<br /><br /><br />
Except that the following are missing:<br /><br />
* addnode<br />
* createrawtransaction<br />
* decoderawtransaction<br />
* getaddednodeinfo<br />
* getrawtransaction<br />
* importprivkey (missing rescan option)<br />
* listaddressgroupings<br />
* listunspent<br />
* listlockunspent<br />
* lockunspent<br />
* walletlock<br />
* walletpassphrase<br />
* walletpassphrasechange