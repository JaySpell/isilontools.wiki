Welcome to the isilontools wiki!

This is a work in progress, and I suck at programming.  I've gathered some of the code from various forums so can't take credit for some of the cooler parts (if it's cool I probably didn't do it..)

Purpose of this initial code is to provide a webpage for quota modifications by a support center / helpdesk.  Quotas get dumped to a set of json files on whatever schedule you would like (script to perform the dump is not included - just the methodology of dumping them).  The files will be queried for the quota and then selected by support center personnel to increase.  Right now we have it set to statically increase by 100GB - code can easily accept input and increase by whatever amount is necessary.
