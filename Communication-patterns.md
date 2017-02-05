# Communication patterns
In distributed software, there are 4 commons communication patterns. Because this framework work with messages, these patterns are needed.

## R (Request)
A task send a request and do not expect a response. This is the most basic message and provide no safety or validation.

**Example :** Send statistics to a logger. It not important if the message is loss. The sender do not require any response.

## RR/RA (Request-Response or Request-Acknowledge)
A task send a request and expect a response (or an acknowledge). This is a basic request/response without any check of validation. The requester may need a timeout if the message has a chance to be lost. If the response process crash, then the requester may wait for ever. RR and RA can be used for the same purpose. This communication pattern is equivalent to a blocking call. If you want to do some asynchronous work while waiting for the response, see RAR.

**Example :** Any notification, for instance, a new player has joined the match. Send a request (notify) to the server and wait for server response (acknowledge).

## RAR (Request-Acknowledge Response)
Any software with a basic error handling and validation will use RAR communication pattern. When a request is received, the request handler will immediately send an acknowledge. In this ACK you can put information on the request (error, expected time, etc..). The requester can also do some work while waiting for the response. Again, if communication is not reliable the response may never be received. For the most reliable communication pattern, see RARA.

**Example :** Any request that need validation or/and is long to execute. Let say, we have a task responsible to compute large aggregation. A request is send, the request is validated and an ACK is send back to the requester. With the ACK, the requested can go on and do more work. At some point, the requester will wait for the response.

## RARA (Request-Acknowledge Response-Acknowledge)
The RARA is a reliable upgrade to the RAR, it can be used over non-reliable links. Using the RARA, we can have retry routine. The requester send the request and wait for the acknowledge. If no acknowledge is received (or with error) retry can be done. On the response side, the request is process and then the response is send. The responser will wait for the acknowledge. If not received, it will retry sending the response.

**Example :** Any serious software than want reliable communication over network will need to use RARA. In most case, human use this communication pattern. "Hey John, can you tell me the name of the new guy" (REQ) "Sure, one sec" (REQ-ACK) "Its Frank" (RES) "Ok, thank" (RES-ACK).