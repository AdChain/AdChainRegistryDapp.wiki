Below is a list of the user flows according to the functionalities written for TCRs:

* [Applying a Listing](#applying-a-listing)
* [Challenging an Listing In Application](#challenging-a-listing-in-application)
* [Challenging a Listing In Registry](#challenging-a-listing-in-registry)
* [Committing a Vote](#committing-a-vote)
* [Revealing a Vote](#revealing-a-vote)
* [Refreshing Listing Status](#refreshing-listing-status)
* [Removing In Registry Listing](#removing-in-registry-listing)
* [Withdrawing Tokens from In Registry Listing](#withdrawing-tokens-from-in-registry-listing)
* [Depositing Tokens into In Registry Listing](#depositing-tokens-into-in-registry-listing)
* [Pre-Approve Token Transfer](#pre-approve-token-transfer)
* [Request Voting Rights](#request-voting-rights)
* [Withdraw Voting Rights](#withdraw-voting-rights)

### Applying a Listing
1. Enter _Domain Name_
2. Enter total tokens to stake with application (must be at or above **minDeposit**)
3. Sign TX1 – allows the registry contract to transfer tokens from your wallet
4. Sign TX2 – submits the tokens to apply the potential listing

### Challenging a Listing In Application
1. Choose which applicant to challenge and click _CHALLENGE_
2. The challenge will be done with the current **minDeposit** value
3. Sign TX1 – allows the registry contract to transfer tokens from your wallet
4. Sign TX2 – submits the tokens to challenge the application

### Challenging a Listing In Registry
1. Choose which In Registry listing to challenge and click _CHALLENGE_
2. The challenge will be done with the current **minDeposit** value
3. Sign TX1 – allows the registry contract to transfer tokens from your wallet
4. Sign TX2 – submits the tokens to challenge the application

### Committing a Vote
1. Choose which listing to commit votes for
2. Enter the number of votes to commit
3. Choose your _VOTE OPTION_ as either _SUPPORT_ or _OPPOSE_
4. Save the _CHALLENGE ID_ and _SECRET PHRASE (SALT)_, or simply download the commit JSON file
5. Sign TX1 – allows the registry's PLCR contract to transfer tokens from your wallet
6. Sign TX2 – requests voting rights from the registry's PLCR contract
7. Sign TX3 – submits vote commit to the registry's PLCR contract

### Revealing a Vote
1. Choose which listing to reveal votes for (you must have previously committed)
2. Enter the _CHALLENGE ID_, _VOTE OPTION_, and _SECRET PHRASE_, or upload your JSON commit file
3. Sign TX1 – submits vote reveal hash to the registry's PLCR contract

### Refreshing Listing Status
_When a domain is about to be either admitted or rejected, their domain's status needs to be refreshed. This means that a token holder must sign a TX to update the listing's status_
1. Click on the _REFRESH STATUS_ button when a domain's application stage ends
2. The domain will either be In Registry or Rejected
3. Sign TX1 – updates the listing's status in the registry's contract

### Removing In Registry Listing
_When you applied a listing and have it admitted in the registry, you are able to withdraw the listing from the registry and have your tokens returned. Only the listing applicant's wallet address is allowed to withdraw the listing_

### Withdrawing Tokens from In Registry Listing


### Depositing Tokens into In Registry Listing


### Pre-Approve Token Transfer


### Request Voting Rights


### Withdraw Voting Rights

