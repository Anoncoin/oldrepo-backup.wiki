### Unorganized list of design considerations

It is likely that transaction size limits and block size limits will need to be increased.

A Zerocoin spend transaction must not reference an accumulator that is less than 10 blocks deep, to avoid problems that could potentially occur with blockchain forks.  ###XXX TODO: verify that this constraint is actually needed

Each node must keep a list of 256-bit (32 byte) serial numbers per modulus, and per denomination, both for Zerocoin spend transactions that have made it into blocks, and those that have not.  For the former set, the block hash (or just the block height?) in which it was spent should be stored alongside each serial number.

Because it must be a fast operation to verify that an incoming spend transaction's serial number is not in the list of spent serial numbers, we need to store this in some sort of hash table or binary search tree.  However, potentially untrusted parties can choose their own serial numbers, which could cause an unbalanced tree in a naive implementation -- this is a DoS risk.  An HMAC could be used to eliminate this risk and ensure that the tree is balanced.

Each node must keep track of the current balance of minted Zerocoins for each modulus and denomination. ###XXX TODO FINISH THIS

When a node receives a Zerocoin spend transaction, it must check all of these things (the order of this checking will be determined by efficiency concerns):

* Is this modulus disabled?  If so, the transaction is dropped.  This is an anti-DoS measure that would become important if the modulus generator was untrustworthy and retained the modulus factorization, using it to generate a flood of Zerocoin spend transactions for this modulus (probably the highest-valued denominations first).

* Is the signature of knowledge correct? If not, the transaction is dropped. This step is very computationally expensive.

* Is the Zerocoin denomination value greater than or equal to the value of the sum of all Anoncoin outputs? If not, the transaction is dropped.  Note, however, that we may need to drop transactions where the fee below a certain value, as an anti-DoS measure.

* Compare the serial number against the list of all serial numbers for this modulus and denomination.  If this serial number is unique, the transaction is accepted. If, however, the serial number is already in the list of spent serial numbers that made it into a block, the transaction is dropped; but if it's in the list of spent serial numbers for Zerocoin spend transactions that have NOT made it into a block, these transactions can exist alongside each other (only one can make it into a block; perhaps we should only use the one with the highest fee?).

Verifying a block:

* TODO

Transaction types:

* TODO 

Interface considerations:

* The interface must not hide from the user that Zerocoins are discrete coins.

* When the user attempts to mint Zerocoins, a popup should be displayed that explains how Zerocoins work, assuming the user understands how blockchain-based crypto-currencies (such as Anoncoin) work; the popup should explain how to stay anonymous and not leak information that could be used to link mints and spends; the popup should have a "do not show this message again" checkbox (should be possible to re-enable in Settings)

* Possible layout: a 2D grid with each row representing a different denomination (10 ANC, 1 ANC, 0.1 ANC, etc.).  Each column represents a different modulus.  Each cell contains the number of Zerocoins that the user has minted but not spent for that modulus and denomination (Tool-tip: "Your %d Zerocoins are mixed with %d other Zerocoins").  The bottom row is a total in ANC for each modulus, and the bottom-right cell is the grand total in ANC across all moduli.