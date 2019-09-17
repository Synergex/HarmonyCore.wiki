![Harmony Core Logo](images/logo.png)

# Traditional Bridge
Traditional Bridge is a mechanism that allows Traditional Synergy code (external subroutines and functions) to be incorporated into and exposed as part of a Harmony Core RESTful Web Service. That Traditional Synergy code can execute either on the same system as the Harmony Core service, or on some other (networked) system.

## The Big Picture
At a very high level, this is how a Harmony Core Traditional Bridge environment works:
* A Traditional Synergy subroutine or function that implements some useful piece of functionality either already exists, or is created.
* An endpoint is added to a RESTful web service. For example, imagine a subroutine that is implemented to add two numbers. It might have two in parameters to allow two numeric values to be provided, and a third out parameter to allow the sum of the two numbers to be returned. An endpoint URL for this subroutine might look something like this:
  ```
  https://my.server.com/functions/AddTwoNumbers/1/2
  ```
* When the endpoint is accessed by a client application, code runs in the web service.
* That code utilizes functionality provided by Harmony Core to:
  * Generate a message that identifies the function to be called and includes the data provided (1 and 2).
  * Instantiate a copy of a Traditional Synergy program that knows how to call the underlying function.
  * Send the message to the Traditional Synergy program and wait for a response.
  * Extract data from the response message (or deal with exceptions).
* Code in the web service endpoint then returns the response data to the client application.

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

Here's an example JSON-RPC message that invokes the AddTwoNumbers function described above:

```
{
    "jsonrpc": "2.0",
    "method": "AddTwoNumbers",
    "params": [
    {
        "PassedValue": "1",
        "DataType": 4,
        "ElementSize": 56,
        "DecimalPrecision": 28
    },
    {
        "PassedValue": "2",
        "DataType": 4,
        "ElementSize": 56,
        "DecimalPrecision": 28
    },
    {
        "PassedValue": "0",
        "DataType": 4,
        "ElementSize": 56,
        "DecimalPrecision": 28
    }],
    "id": 2
}
```
As you can see, the values to be added (1 and 2 in this case) are passed via the first two parameters. The response message from the Traditional Bridge call night look something like this:
```
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": [
    {
        "Position": 3,
        "Value":
        {
            "DataType": 4,
            "ElementSize": 56,
            "DecimalPrecision": 28,
            "PassedValue": 3.0
        }
    }
  ]
}
```
By the way, when you're writing your Traditional Bridge code you won't be dealing with JSON data at a low level like this. Harmony Core Traditional Bridge provides a library of routines that take care of the actual sending and receiving of messages, and serialization and deserialization to and from JSON.