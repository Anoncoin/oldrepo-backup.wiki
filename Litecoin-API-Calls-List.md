# Litecoin API Calls List
The API Calls in Litecoin are the same as they are in Bitcoin ([Seen here.](https://en.bitcoin.it/w/index.php?title=Original_Bitcoin_client/API_calls_list&action=view)), with the addition of the following:<br /><br />
`getnetworkhashps [blocks]`<br />

* Returns the estimated network hashes per second based on the last 120 blocks.
* Pass in [blocks] to override # of blocks, -1 specifies since last difficulty change.
