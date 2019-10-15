# TortoiseDB Protocol
## 1 TortoiseDB Specification

DB := DataBase

Commands with size fixed in 8 bytes (4 chars).

### 1.1 Client Commands Semantics:

* STRT used to start the communication with the server it requires. The user needs to provide a valid username and password. The administrator user can add new users. 

* SETT when a sett message is sent the client wants to save a key value in the DB. In case that the key already exist in the DB, this function returns an error and the user can user the update (UPDT) function if he wants to. Otherwise the value stored.

* GETT the gett function returns the value from a key provided by the client.

* DELT delete the key, value using the key provided by the client.

* UPDT update the value using the key provided by the client.

* EXST checks if the key exist.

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
DELT &lt;SP&gt; &lt;snum&gt;<br>
UPDT &lt;SP&gt; &lt;snum&gt; &lt;SP&gt; &lt;string&gt;<br>
ACKN &lt;SP&gt; &lt;snum&gt;<br>
EXST &lt;SP&gt; &lt;snum&gt;<br>
EXSA &lt;SP&gt; &lt;bool&gt;<br>
ERRO &lt;SP&gt; &lt;enum&gt;<br>
EXIT <br>

The syntax of the above argument fields (using BNF notation where applicable) is given below.

&lt;snum&gt; ::= &lt;num&gt; | &lt;num&gt; &lt;snum&gt;<br>
&lt;enum&gt; ::= &lt;num&gt; &lt;num&gt; &lt;num&gt;<br>
&lt;num&gt; ::= any one of the code ASCII from 48 to 57<br>
&lt;bool&gt; ::= “0” (ASCII code 48) | “1” (ASCII code 49)<br>
&lt;key&gt; ::= &lt;char&gt; | &lt;char&gt; &lt;string&gt;<br>
&lt;string&gt; ::= &lt;char&gt; | &lt;char&gt; &lt;string&gt;<br>
&lt;char&gt; ::= any one of the 128 ASCII characters, but not any &lt;special&gt; or &lt;SP&gt;<br>
&lt;special&gt; ::= """ (ASCII code 34) and the control characters (ASCII codes 0 through 31 inclusive and 127)<br>
&lt;SP&gt; ::= the space character (ASCII code 32)<br>


### 1.4 Error Command

Client Errors:  
ERRO '401' - "Malformed command"  
ERRO '402' - "Unexpected command"   
ERRO '410' - "Undefined error"  

Server Errors:  
ERRO '501' - "Malformed command"  
ERRO '502' - "Unexpected command"  
ERRO '510' - "Undefined error"  