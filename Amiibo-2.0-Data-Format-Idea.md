Cards should have a unique ID and other information.

* ID - unique
* Batch Trace - a batch number salted by ID and meta sign uses it for salt
* Unlock - an unlock index code salted by ID
* CRC - a total memory (including ID, excluding Sign) CRC
* Code - explained below ...
* Sign - a subselect of bits from a signature including CRC where bit select depends on ID

This provides a normal experience with some tracing of duplication. The code section can include new data to collect over a series which makes a new character not included in the original game. This allows unlocking new characters not in the game and without electronic internet download.

The second series of cards, for example, could be issued based on unlocking the first complete set `code` for continued pocket money improvement. Batch Trace feedback could punish the distribution of "the best" new characters.

As the part signature could be found to match a CRC, fakes can be made, but as the code itself on a complete set can contain a reduced signature of the set based on bit indexing from the Unlock set, code security of the next set is good, as only the next set will use this code.

Changing any data to make an untraced fake requires a full unlock set and the code is altered by the Batch Trace in blocks to kill this meta sign in the set collection.

As the Code is the largest part of the data, it can be salted by the Batch number and run through a high strength public key.

A twist would be to add a bit in the decrypt of the code which made minor and restricted code be immediately available for `bugfix` updates although set signing would not be guaranteed. This limits the code to less inconsequential if installed as a test for use and would need a sandbox check as a pseudo signature test. To be sure it should not prevent you from scanning a real one in.

Of course, the sandbox instruction set is smaller for larger patches and will be hacked by the design of open simulation architecture for hacks and possible greatness and authority sign for distro inclusion. Game getting lots of easy or hard complaints ... add a card to the deck. Who would want to find it? And copy squids benefit to the "fake-a-thon" on the distro massive.

A series ID is not required as the set unlock public key would be in the code section, with try all, and obtain a multi decrypt if the user enters the wrong known series number. A bit of a gaming thing unless "higher" is an included do nothing yet option too. It could be included in the data but it loses options on things.