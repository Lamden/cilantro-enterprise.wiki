Step by step guide for users and current committee members (masternodes and delegates) for how to vote people in and out.

 ## How to Become a Node
1. Approve the stake amount to the election contract of the node type you want to become.

To do this, send only *one* transaction to the network that has the appropriate set of parameters.
* If you want to be a delegate, send the first transaction only.
* If you want to be a masternode, send the second transaction only.

| Contract Name | Function Name | Amount  | To                 | Stamps  |
|---------------|---------------|---------|--------------------|---------|
| currency      | approve       | 50_000  | elect_delegates    | 100_000 |
| currency      | approve       | 100_000 | elect_masternodes  | 100_000 |
|               |               |         |                    |         |

2. Register yourself with that election contract.
**This will withdraw your stake. Make sure that you are certain before continuing.**

To do this, simply call the `register` function on the appropriate election contract.
* If you approved `elect_delegates`, send the first transaction only.
* If you approved `elect_masternodes`, send the second transaction only.

| Contract Name     | Function Name | Stamps  |
|-------------------|---------------|---------|
| elect_delegates   | register      | 100_000 |
| elect_masternodes | register      | 100_000 |
|                   |               |         |
