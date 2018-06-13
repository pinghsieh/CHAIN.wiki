## June 13
Current progress:
Sequential node admission is done, except the head also needs to have a piggyback address

Todos:

1. Let the Head have a piggyback address  

2. Let the node join when queue length is > Queue threshold  

3. Node departure  

3.1 If queue is empty and there is no node admission in the current interval, then drop out of the Chain   
Dropping means (i) clear piggyback address and (ii) clear Chain order table

3.2 For the rest of the nodes in Chain, update Chain table and piggyback address accordingly

