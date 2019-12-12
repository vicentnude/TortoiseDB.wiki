# TortoiseDB Protocol
## 1 TortoiseDB Specification

DB := DataBase

Commands with size fixed in 8 bytes (4 chars).

### 1.1 Client Commands Semantics:

* STRT used to load a DB storage in the server. If not exist the DB this is to create.

* SETT when a sett message is sent the client wants to save a key value in the DB. In case that the key already exist in the DB, this function returns an error and the user can update (UPDT) the function if he wants to.

* GETT the gett function returns the value from a key provided by the client.

* DELT delete the key, value using the key provided by the client.

* UPDT update the value using the key provided by the client.

* EXST checks if the key exist.

* DECR the decr function substract one to the value from a key provided by the client. **

* INCR the incr function adds one to the value from a key provided by the client. **

* INCRBY increments a value got from a given key by a number provided by the client. **

* SADD appends the value to a list given by the key, if the key doesn't exist it creates a new list and adds the value. Returns error if the element is not a list and if the value already exists.

* SREM removes the value from the list given by the key. Trows errors if the value does not exist, the element is not a list or if the key does not exist.

* SAVE saves the database to disk.

* EXIT closes the connection between the client and the server. End the client application.

Example of usage of each message:
    
-- STRT 

### 1.2 Server Commands Semantics:

* STRS when a user send STRT to establish connection, the server sends back an acknowledge message.

* ACKN when a user calls SETT, UPDT and DELT to create, update or delete an entry in / from the DB, the server sends back an acknowledge message with the basic info of the entry (key and a message).

* RETN when a user calls GETT to obtain the value of a specific key from the DB, the server sends back a return message with the key and the value of the entry.

* EXSA when a user calls EXST to check, if the key exists in the DB, the server sends back an acknowledge message exists or not exists. "0" is not exists and "1" is exists.

* ERRO when an error occurs during the execution the server sends string error to the user informing it. The execution doesn’t stop.

String with a fixed size (255 characters). In java each entry takes 510 bytes.

### 1.3 Command Syntax

The commands consist of a command code followed by an argument field.  Command codes are four alphabetic characters.  Upper and lower case alphabetic characters have to be treated identically. Thus, any of the following may represent the strt command:

STRT	Strt	strt	StRt	sTrT	STrt	stRT

Command codes and the argument fields are separated by one space.

The argument field consists of a "variable length character string" ending with the character sequence <CRLF>.  The receiver will not perform any action until this sequence is received.

STRT &lt;SP&gt; &lt;string&gt;<br>
STRS <br>
SETT &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;string&gt;<br>
GETT &lt;SP&gt; &lt;key&gt;<br>
RETN &lt;SP&gt; &lt;string&gt;<br>
DELT &lt;SP&gt; &lt;key&gt;<br>
UPDT &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;string&gt;<br>
ACKN &lt;SP&gt; &lt;string&gt;<br>
EXST &lt;SP&gt; &lt;key&gt;<br>
EXSA &lt;SP&gt; &lt;bool&gt;<br>
DECR &lt;SP&gt; &lt;key&gt;<br>
INCR &lt;SP&gt; &lt;key&gt;<br>
INCRBY &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;int&gt;<br>
SADD &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;string&gt;<br>
SETT &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;string&gt;<br>
SREM &lt;SP&gt; &lt;key&gt; &lt;SP&gt; &lt;string&gt;<br>
SAVE <br>
ERRO &lt;SP&gt; &lt;snum&gt;&lt;string&gt;<br>
EXIT <br>

The syntax of the above argument fields (using BNF notation where applicable) is given below.

&lt;snum&gt; ::= &lt;num&gt; | &lt;num&gt; &lt;snum&gt;<br>
&lt;num&gt; ::= any one of the code ASCII from 48 to 57<br>
&lt;bool&gt; ::= “0” (ASCII code 48) | “1” (ASCII code 49)<br>
&lt;key&gt; ::= &lt;k&gt; | &lt;k&gt; &lt;key&gt;<br>
&lt;k&gt; ::= any one of the 128 ASCII characters, but not any &lt;special&gt; or &lt;SP&gt;<br>
&lt;string&gt; ::= &lt;char&gt; | &lt;char&gt; &lt;string&gt;<br>
&lt;char&gt; ::= any one of the 128 ASCII characters, but not any &lt;special&gt;<br>
&lt;special&gt; ::= """ (ASCII code 34) and the control characters (ASCII codes 0 through 31 inclusive and 127)<br>
&lt;SP&gt; ::= the space character (ASCII code 32)<br>


### 1.4 Error Command

Client Errors:<br>
ERRO '401' - "Malformed command"<br>
ERRO '402' - "Unexpected command"<br>
ERRO '410' - "Undefined error"

Server Errors: <br>
ERRO '501' - "Malformed command"<br>
ERRO '502' - "Unexpected command"<br>
ERRO '503' - "Malformed Key" <br>
ERRO '510' - "Undefined error"