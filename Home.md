Welcome to the Mantis wiki!

Here you can find the information you need to run and interact with Mantis.

Although the preferred way to run Mantis is via our web interface, we provide the option to run and interact with it locally on a desktop PC. 

Mantis is a server type application that requires two types of data. **Initialization** data and **runtime** data.

# Initialization data
A complete list of initialization data can be found [here](https://github.com/giorgk/Mantis/wiki/Initialization-Data).

The only application of Mantis at the moment is the on the Central Valley.
The input data are a few GBs, so they are not available under this repository.  


# Runtime data
Mantis does nothing until it receives an input message.

The input message has the KEYWORD VALUE format using spaces as separation character. 

The input message has to be one line. The end line character `\n` indicates the end of the message.

Details about the input message options can be found [here](https://github.com/giorgk/Mantis/wiki/Runtime-Data).

# Output data

For each input message the server replies with an output message which has the following format
```
STATUS Nwell Nyr v1 v2 ... vlast ENDMSG\n
```
where

* __STATUS__ 1 for success and 0 for failure. </br>
 If the status is 0 then a message will follow instead of the numbers. </br>
 If the status is 1 then the following info is listed:

 * __Number of wells__ `Nwell` in the selected regions [int]

 * __Number of years__  `Nyr` number of simulation years [int]

 * __BreakThrough Curve values__ [float]: Repeat this for `Nwell x Nyr`. The first `Nyr` values correspond to the BTC of the first well, the next `Nyr` values correspond to the second well and so on so forth.

 * __ENDofMSG\n__ is appended at the end of the message along with the endline character. 




