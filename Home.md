# Hive Democracy
## User Stories & Implementation Notes
The following user stories should be considered for an ideal implementation of liquid democracy for use in Hive 
Commons Community Governance. 
#### Ability to delegate your vote
This is the core property of delegative democratic voting and is a must have. It is important to note that in this minimal case delegates must volunteer and commit to casting a direct vote, and a user will only be able to delegate their vote to a delegate not another regular voter. 

#### Ability to also delegate any votes that have been delegated to you
This would allow voters to delegate their vote to any other voter. Generally this is preferable as it allows users to form delegate chains where they trust another user to pick a delegate (or at least pick another user who will pick a delegate). This creates a strong chain of trust that flows through voters to the correct decision, and should be considered the ideal form of truly liquid democracy. However, these chains introduce significant complexity which generally boils down to?

	- What depth can chains go before it becomes computationally infeasible to tabulate votes?
	- How do we prevent infinite delegation loops?

As we experiment with our designs we will be attempting to get as close to the ideal form of liquid democracy, while working within the constraint of limited and expensive computation. We are exploring state-channels and/or computation courts as a way to get closer to this ideal.

#### Ability to conditionally delegate your vote based on the type of issue
Another component of an ideal liquid democracy is the ability to conditionally delegate certain types of issues to different delegates based on your trust in their specific domain expertise or value structure. You may trust someone to make decisions on your behave about your financial well being but not your military. Or in the case of Hive Commons, you may trust your say in dispute resolution with oil companies with your friend who is deeply passionate about the environment. 

We are exploring ways that this could be feasible on chain, as well as what it might look like as a client side application. 

#### Ability to change your delegate or vote directly anytime before the votes are officially tallied
A critical property of liquid democracy is the ability for voters to constantly monitor the position of their trusted delegate and the current standing of the vote and decide to step in and override their delegates decision. This is a significant check against any powerful delegate from defecting from the public interest for private gain and helps facilitate discussion and compromises around an issue. 

#### Ability to display the users current position based on their, or their delegates current vote
A user could choose to override or change their delegates because the have strong feelings about an issue, however, to reinforce the trust between voters and their delegate chain all voters should be able to see their delegates current position on an issue. 

#### Ability to display the current tally of votes for an issue
This may help facilitate productive discussions by allowing strong chains of trust form dynamically to represent various sides of an issue and then form coalitions in order to reach an agreement on an issue. Its also important to note that if voter has the ability to see their delegates votes, it would be difficult to avoid voters having visibility of the current tally. 

#### Ability to tally the votes either within a smart contract, or return them to a smart contract in a secure and trusted way
Systems like [CarbonVote](http://carbonvote.com) make it easy to read the results of a vote off-chain, but to get those same results on the chain (or back on the chain) in a trustless fashion may be challenging. 

Currently our implementation tallies all votes on chain, however, in our attempt to support more complex delegation arrangements and minimize computational cost we may need to move the tallying of votes into state-channels and/or offload computation using [Oraclize’s](http://www.oraclize.it) TLSNotary function, or a computation court like [iex.ec](http://iex.ec) or [Golem](https://golem.network) when they start to come online.  

Regardless of the tactic used, it is important that we are able to return a secure and trusted result back to the blockchain. 

#### Ability to vote for multiple different issues simultaneously
There maybe several issues which are presented for discussion and voting simultaneously, it is important that participation in one vote doesn’t preclude participation in a separate vote even if their voting and discussion periods overlap. 

#### Ability to store vote tokens in a secure cold wallet during voting
To reduce security risk, and maintain voter trust, it is important that votes can be cast from whatever wallet the user is comfortable with. In addition allowing multiple levels of delegation would enable users to not just have their wallets 

#### Ability to transfer tokens even during a voting period 
Since votes are tabulated all at once based on the amount of tokens in a given wallet, there is no issue with double spending tokens. 

