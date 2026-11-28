2/10/2026
Day 1:
Firstly setup the project on macOS. Then implemented the stack class functions , then wrote a test main to verify stack is working or not. Faced problems while pushing,popping but eventually figured it out and couldnt understand a way to compile because there was a linker failed fixed it by compiling it with older SDK of mac.
Made Timelineclass in which i initiliazed the constructor and then made record in which it was simple first make a new timelinenode and initilaize it with snapshot being passed then initliaze new nodes pre and next to nullptr if there was only one node it becomes head and tail and if not then tails next becomes new node and that new nodes prev becomes the tail and that new node becomes tha tail
3/10/2026
Day 2:
made writeheader function in which i had to write for stepcount and index offset . Made read sourceline function which basically checks whether a line is blank or not and stores it in a string and which can be used later on the string wont contain any blank spaces or anything it will contain useful lines. Made read forst word it will ignore the spaces in the starting then counter will increase and counter will start from when we find first word we read the first word in a string and return it.in read second word we do the same first ignore spaces before first word then ignore the first word and then ignore spaces after first word store it in a string and return it.
4/10/2026
Day 3:
started today by making validate program function which sees if the function is valid or not used readsourceline , firstword and second word in this function too now moving too write resolverecord
9/10/2026
Day 4:
Wrote writeresolverecord which writes the one line of code in file of [offset(8B)][string_size(4B)][string]. wrote readresolverecord which reads the file.
10/10/2026
Day 5:
Wrote resolveprogram function which opens the source file and reads it and then writes in resolve.bin it first checks whether line are valids or not.
12/10/2026
Day 6:
Wrote tokenize line function which reads three words KEYWORD , IDENTIFIER , PARAM. wrote build snapshot function which creates new snapshot. wrote write tdbg i made small helpers that save the data piece by piece writeString saves a string by writing its length and then its letters writeVariable saves a variables name and value writeFrame saves one functions frame, and writeSnapshot saves a full snapshot writeTdbg then calls them for every step and notes where each snapshot.wrote execute program made helper functions parseInteger checks whether a word like 10 is a number or a variable name findVar searches a functions parameters and local variables for a name operandValue uses those two to turn an operand into a number whether it was typed as a number or is stored in a variable writeThrough handles the by-eference part.

Phase 1:
11/11/2026
Day 1:
Made queue class and wrote all the functions in the class. Wrote sendAll function which calls send() in loop until all n bytes are sent and returns false if connection fails.
14/11/2026
Day 2:
Wrote senderror and made a helper function for checksum returns false if sending fails.
15/11/2026
Day 3:
wrote createlisten socket which creates a TCP socket which binds it to the given port and starts listening prints an error and exits if anything fails. wrote connectToServer creates a TCP socket and connects it to the given IP and port returns the socket or -1 if the connection fails.
23/11/2026
Day 4:
wrote connectToServerWithWakeup tries to connect to the server if it is down starts it with startServer and retries every 100 ms up to 50 times returns the socket or -1 wrote startServer that builds the command "./server <port> &" and runs it with system() so the server starts in the background returns true if the command was launched.wrote relayOneClient with a helper function relayStream which helps connects to the server relays the client's upload to it and the servers reply back using relayStream which holds back the last 4 checksum bytes verifies them and withholds the trailer if the check fails sends the client an error for a bad upload or a server that will not start.
26/11/2026
Day 5:
wrote acceptLoop which repeatedly accepts clients records their IP port and arrival time and puts them in the queue under queueMutex if 8 are already waiting it sends "server busy, try again later" and closes that client never waits for the server.wrote dispatcherLoop repeatedly takes one client at a time out of the queue under queueMutex if the queue is empty it sleeps 50 ms and checks again if a client waited more than 30 seconds it closes that socket with no reply otherwise it calls relayOneClient and takes the next client only after that one is finished stops when Ctrl+C sets flag.
28/11/2026
Day 6:
wrote recvAll which keeps calling recv until exactly n bytes are stored in the buffer adding what each call returns to a running total returns false if the connection closes or fails before n bytes arrive true once all n have arrived. wrote sendAll which keeps calling send until all n bytes have gone out adding what each call accepted to a running total and continuing from the first unsent byte returns false as soon as send fails or returns 0 true when everything has been sent.