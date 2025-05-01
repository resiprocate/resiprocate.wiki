# Transport Class Layout

## Transport Classes
Bolded transport classes are complete implementations for use
* Transport
  * InternalTransport 
    * **UdpTransport**
      * **DtlsTransport**
    * TcpBaseTransport
      * **TcpTransport**
        * **WsTransport** (Also inherits from WsBaseTransport)
      * TlsBaseTransport
        * **TlsTransport**
        * **WssTransport** (Also inherits from WsBaseTransport)

## Transport Connection Classes
Bolded connection classes are complete implementations
* ConnectionBase
  * Connection
    * **TcpConnection**
      * **WsConnection** (Also inherits from WsConnectionBase)
    * **TlsConnection**
      * **WssConnection** (Also inherits from WsConnectionBase)
