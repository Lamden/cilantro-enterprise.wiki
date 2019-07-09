Commands:

Bytes are serialized with base 16 hex strings.

* `join`
  * `{"join": [32 byte verifying key, 4 byte IP address, unsigned short int of port]}`
  * Nodes receiving this RPC request will ping the IP address provided for proof that they are the owner of the verifying key provided.
  * A successful join is published to the entire quorum so that there is data redundancy.
* `leave`
  * `{"leave": [32 bytes verifying key, 4 byte IP address, unsigned short int of port]]}`
  * Nodes receiving this RPC request will check to see if they have matching verifying key and IP address mappings in their address book. If so, they will ping the provided node and expect a confirmation that they are leaving the quorum.
  * A successful leave is published to the entire quorum so that there is data redundancy.
* `ping`
  * Nodes receiving a ping respond with their VK + the network identifier (pepper) signed. Nodes that get this response verify that the signed message is valid.
* `prove`
  * `{"prove": [32 byte verifying key, encrypted nonce of 32 bytes]}`
  * A node receiving this message responses with the unencrypted nonce to prove ownership of the verifying key.
