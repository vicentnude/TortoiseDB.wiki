# Protocol TortoiseDB

DB := DataBase

Commands with size fixed in 8 bytes (4 chars). The commands allowed by the client side is:

-- STRT used to start the communication with the server it requires. The user needs to provide a valid username and password. The administrator user can add new users. 

-- SETT when a sett message is sent the client wants to save a key value in the DB. In case that the key already exist in the DB, this function returns an error and the user can user the update (UPDT) function if he wants to. Otherwise the value stored.

-- GETT the gett function returns the value from a key provided by the client.

-- DELT delete the key, value using the key provided by the client.

-- UPDT update the value using the key provided by the client.

-- EXST checks if the key exist. Nothing more and nothing less.

-- EXIT closes the connection between the client and the server. End the client application.

Example of usage of each message:
    
-- STRT 

### Commands used by the server:

-- ERRO when an error occurs during the execution the server sends string error to the user informing it. The execution doesn’t stop.

-- ACKN when a user calls SETT, UPDT and DELT to create, update or delete an entry in / from the DB, the server sends back an acknowledge message with the basic info of the entry (key and a message).

-- RETN when a user calls GETT to obtain the value of a specific key from the DB, the server sends back a return message with the key and the value of the entry.

-- 

String with a fixed size (255 characters). In java each entry takes 510 bytes.
