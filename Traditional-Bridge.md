![Harmony Core Logo](images/logo.png)

# Traditional Bridge

Traditional Bridge is a mechanism that allows traditional Synergy code (external subroutines and functions) to be incorporated into and exposed as part of a Harmony Core Web Service. The traditional Synergy code can execute either on the same system as the Harmony Core service, or on another networked Windows, UNIX, Linux or OpenVMS system.

The protocol used to interact between Jarmony Core and Traditional Synergy code is known as the [Dynamic Call Protocol](Dynamic-Call-Protocol).

## The Big Picture

At a high level, this is how a Harmony Core Traditional Bridge environment works:

* A traditional Synergy subroutine or function that implements some useful piece of functionality either already exists, or is created. For example, here is a simple routine that adds two numbers together. As you can see the routine has two input parameters to allow two numeric values to be provided, and a third output parameter to allow the sum of the two numbers to be returned.

    ```
    subroutine AddTwoNumbers
        required in  number1, n
        required in  number2, n
        required out result,  n
    proc
        result = number1 + number2
        xreturn
    endsubroutine
    ```

* To expose the routine you start by adding a custom endpoint to some controller class in your RESTful web service. For the routine we just looked at you might add an endpoint that is accessed via a URL something like this:

  ```
  https://my.server.com/functions/AddTwoNumbers/1/2
  ```

* When a client accesses the endpoint, code runs in the web service that utilizes functionality provided by Harmony Core to:
  * Generate a request message that identifies the function to be called and includes the data provided (1 and 2 in this case).
  * Instantiate a copy of a traditional Synergy program that is able to call the underlying function.
  * Send the message to the program and wait for a response message.
  * Extract data (if any) from the response message, or deal with exceptions.

* Code in the web service endpoint then returns an appropriate response to the client application.

## Local and Remote Traditional Bridge

Traditional Bridge can be implemented in two ways, depending on where you wish to execute the traditional Synergy code.

**Local Traditional Bridge**

When implemented locally the traditional Synergy code is built to run on Windows, on the same Windows server that hosts the Harmony Core web services. The Harmony Core service launches the Traditional Bridge host program in a local process.

![Local Traditional Bridge](images/TraditionalBridgeLocal.png)

**Remote Traditional Bridge**

A remote implementation occurs when the traditional Synergy code is executed on a remote system. That system can be any system with traditional Synergy support, including Windows, Unix, Linux and OpenVMS. The Harmony Core service makes an SSH connection to the remote system and logs in the same way a user in a terminal emulator would, then sends a command to launch the Traditional Bridge host program in a process on that remote system.

![Remote Traditional Bridge](images/TraditionalBridgeRemote.png)

## Communicating with the Traditional Synergy Process

Regardless of whether a Traditional Bridge process is started locally or remotely, communication with the process occurs the same way. Messages (instructions to execute a subroutine or function) are sent to the traditional Synergy process via its standard input channel (stdin) and the process responds by sending appropriately formatted messages via its standard output channel (stdout).

This is exactly the same mechanism as you use when you use a terminal emulator to log in to a remote system. You type commands to the process (stdin), and the response is displayed on the screen (stdout).

## The Messaging Protocol

The format of the messages sent to and received from the traditional Synergy process defined by a protocol called [JSON-RPC 2.0](https://www.jsonrpc.org/specification). You don't need to know this protocol (we provide code to deal with it) but if you are interested you can find more information on the [Dynamic Call Protocol](Dynamic-Call-Protocol) page.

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
As you can see, the values to be added (1 and 2 in this case) are passed via the first two parameters. The response message from the Traditional Bridge call looks like this:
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
As already mentioned, when you're implementing a Traditional Bridge environment you won't be dealing with JSON data at a low level like this. Harmony Core Traditional Bridge provides a library of routines that take care of the actual sending and receiving of messages, and serialization and deserialization of data and parameters to and from JSON.

## Traditional Bridge Example

### Method to be Exposed

### Method Dispatcher Class

### Master Dispatcher Class

### Service Class

### Controller Class

## Special Processing

## BeforeCall and AfterCall Methods on the .NET Side

## BeforeCall and AfterCall Methods on the Traditional Side


