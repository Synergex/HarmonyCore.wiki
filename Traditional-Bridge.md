![Harmony Core Logo](images/logo.png)

# Traditional Bridge
Traditional Bridge is a mechanism that allows Traditional Synergy code (external subroutines and functions) to be incorporated into and exposed as part of a Harmony Core RESTful Web Service.

## The Big Picture


## Local and Remote Traditional Bridge
Traditional bridge can be implemented in two ways, depending on where you wish to execute the Traditional Synergy code.

**Local Traditional Bridge**
A local Traditional Bridge implementation occurs when the Traditional Synergy code is built to run on Windows, and further on the same Windows server that hosts the Harmony Core web services. The Harmony Core service launches the Traditional Bridge host program in a local process.

**Remote Traditional Bridge**
A remote Traditional Bridge implementation occurs when the Traditional Synergy code is executed on a remote system. That system can be any system with Traditional Synergy support, including Windows, Unix, Linux and OpenVMS. The Harmony Core service makes an SSH connection to the remote system, logs in to that system (the same way a user would) and launches the Traditional Bridge host program in a process on that remote system.

## Communicating with the Traditional Synergy Process
Regardless of whether a Traditional Bridge process is started locally or remotely, communication with the process occurs the same way. Messages, each of which is an instruction to execute a subroutine or function, are sent to the Traditional Synergy process via its standard input channel (stdin), and the process responds by sending appropriately formatted messages via its standard output channel (stdout).

This is exactly the same mechanism as you use when you use a terminal emulator to log in to a remote system. You type commands to the process (stdin), and the response is displayed on the screen (stdout).

## The Messaging Protocol
Messages sent to and received from the Traditional Synergy process are formatted using a special syntax that is defined by a protocol called [JSON-RPC 2.0](https://www.jsonrpc.org/specification) and you can find more information about that on the [Dynamic Call Protocol](Dynamic-Call-Protocol) page.
