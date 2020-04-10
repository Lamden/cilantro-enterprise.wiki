Step by step guide for users and current committee members (masternodes and delegates) for how to vote people in and out.

 ## How to Become a Node
### 1. Approve the stake amount to the election contract of the node type you want to become.

To do this, send only *one* transaction to the network that has the appropriate set of parameters.
* If you want to be a delegate, send the first transaction only.
* If you want to be a masternode, send the second transaction only.

| Contract Name | Function Name | Amount  | To                 | Stamps  |
|---------------|---------------|---------|--------------------|---------|
| currency      | approve       | 100_000 | elect_delegates    | 100_000 |
| currency      | approve       | 100_000 | elect_masternodes  | 100_000 |

***

### 2. Register yourself with that election contract.

**This will withdraw your stake. Make sure that you are certain before continuing.**

To do this, simply call the `register` function on the appropriate election contract.
* If you approved `elect_delegates`, send the first transaction only.
* If you approved `elect_masternodes`, send the second transaction only.

| Contract Name     | Function Name | Stamps  |
|-------------------|---------------|---------|
| elect_delegates   | register      | 100_000 |
| elect_masternodes | register      | 100_000 |

***

### 3. Get people to vote for you!

Now that you are successfully registered, you need people to vote for you. Announce your intentions to become a node in our community, and share your verifying key so that people can vote for you. If you want to vote for other people, you first have to approve a small amount of tau for the rate-limiting vote fee (20,000 stamps).

To do this, follow step 1 again, but put a smaller number of tau:

| Contract Name | Function Name | Amount  | To                 | Stamps  |
|---------------|---------------|---------|--------------------|---------|
| currency      | approve       | 10      | elect_delegates    | 100_000 |
| currency      | approve       | 10      | elect_masternodes  | 100_000 |

After that, simply vote for the person you want by sending a corresponding transaction:

| Contract Name     | Function Name  | address                   | Stamps  |
|-------------------|----------------|---------------------------|---------|
| elect_delegates   | vote_candidate | `VK in Hex String format` | 100_000 |
| elect_masternodes | vote_candidate | `VK in Hex String format` | 100_000 |