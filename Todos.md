## June 30 - July 13, 2018
Current Progress:
**After reducing MAC clock frequency from 100MHz to 80MHz**, sequential node admission is done, and the issue "head also needs to have a piggyback address" is solved.
However, it's not 100% clear that the transmission sequence is correct.

Todos:

1. Check the FPGA register "ACks received" and "count piggyback"

2. Implement "received packet address tracking" on AP

2.1 prepend timestamp to RX SDU (in compilation)
- Done!
2.2 need to make changes to "802.11 Receive RX ICP for QChain"
- read timestamp (Done!)
- read source address (Done!)

->>>> Find an issue that piggybacked transmission sometimes may not be triggered

->>>> Two possible root causes:

(1) ACK is not successfully overheard

->>>> Based on the register "count piggyback", all the ACKs are successfully overheard.

(2) ACK is overheard, but piggybacking function is not triggered

->>>> Guess: (i) Empty FPGA FIFO? (note: tried increasing size of H2T TX Data FIFO, but still not resolved)

**(ii) Logic error in piggybacking function?**

**->>>> Modify the logic in "802.11 Request Scheduler": root cause is the signal "DIFS after ACK done"**

**->>>> In "Reset to next Chain.gcdl, somehow the missing piggyback issue is resolved by sensing CCA idle for 32us instead of DIFS (34us)"->>>> But WHY???**


> **->>>> Find an issue that the 3rd node have the wrong piggyback address**

3. Let the node join when queue length is >= Queue threshold  
- Finish and verify queue-threshold-based permission to contend (Done!)

4. Node departure  

4.1 If queue is empty and there is no node admission in the current interval, then drop out of the Chain   
Dropping means (i) clear piggyback address and (ii) clear Chain order table

4.2 For the rest of the nodes in Chain, update Chain table and piggyback address accordingly



## June 13, 2018
Current progress:
Sequential node admission is done, except the head also needs to have a piggyback address

Todos:

1. Let the Head have a piggyback address  

2. Let the node join when queue length is > Queue threshold  

3. Node departure  

3.1 If queue is empty and there is no node admission in the current interval, then drop out of the Chain   
Dropping means (i) clear piggyback address and (ii) clear Chain order table

3.2 For the rest of the nodes in Chain, update Chain table and piggyback address accordingly

