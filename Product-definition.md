Hoiho is the *codename* for a __paid__ personal social graph and micropublishing (“posting”) service. Conceptually it is a __contact book on steroids__ crossed with a __replacement for annual holiday letters__. 


## User base

Its only anticipated user is [me](//github.com/axoplasm) and by implication “people like me.” I will not describe us *demographically*, but *behaviorally*. 

The itch we need to scratch is __maintaining our social networks without sacrificing our (or their) privacy__ for purposes of social manipulation (e.g. advertising, marketing or political rabble-rousing.)


## Proposed features

- I can provide some minimal personal data about myself (create a bio), such as:
    - name
    - contact info
    - birthday
    - some descriptive text (a bio)
    - an avatar photo
- I can collect a __list of people I know__, and see some of their personal data as they choose to share it
- I can __apply social contexts__ to each individual on that list. For example, any one individual might be familiar to me from one or more contexts such as:
    - work
    - school
    - family
    - friends
    - religious group
    - neighborhood
    - *ghosted* (this is a special context anticipating abuse control, more on this below)
- *(… these __contexts are pre-defined__; I don’t need to manually curate them)*
- People on my list know they have been added to my list.
- People on my list cannot see what context(s) I have applied to them.
- I can choose which personal data are visible to any context. (For example, only people in my *Family* context can see my birthday.)
- The people on my list have symmetrical abilities to me (I may apply the contexts of *Friends* and *Neighborhood* to Alice, but she may have applied the contexts of *School* and *Neighborhood* to me.)
- I can create __small messages__ that I share with some or all of my people list.
    - I can choose which contexts these small messages are published to. For example I can publish a message to my *Family* and *Religious group* contexts; someone on my list who is only in my *Friends* context cannot see that message.
    - No messages are public — only people on my list can see my messages
    - The messages can include media such as photos
    - I can delete my published messages manually
    - I can change the contexts to which they are published, after they are published
    - The messages can have an __expiration date__ after which date they delete themselves
- I can see __a list of messages__ created by people on my list.
    - I __never__ see messages by people who are not on my list
    - I can __filter__ that list by context (show only messages by people I know from school)
- I can support the service by __paying my own money__ for it (“if you’re not paying for it, you’re the product.”)


### Explicitly not in v.1

- Private messaging
- Replies to messages
- Message editing other than deletion
- Likes/dislikes or similar
- Demographic data other than birthdays
- Browsable social graph 
    - I cannot see who is on someone else’s list
    - I cannot see whose lists someone else is on
- Follower or friend count
- Groups
- User-defined contexts


## Proposed business model

### Pilot period

- The pilot user base will all be individuals invited personally by me to join
- Pilot users can invite `[number tk]` other individuals
- The pilot period is over when we judge that the user base generates `[number tk]` messages/day.


### Free users

- After the pilot period, anyone can sign up to the site
- Free users can:
   - provide personal data about themselves (create a bio)
   - invite other users
   - find other users to connect with `(mechanism TK)`
   - apply contexts to people on their lists


### Paid users

- Pilot users are automatically “grandfathered” as paid users, *gratis*
- Any free user can become a paid user `(and vice versa?)`
- The payment is explicitly and transparently described as “defraying operating costs.”
    - My goal is to become a __multi-thousandaire__ with this idea
- The payment fee is contingent on operating cost. __As the site grows, it will cost more to join.__
    - My naïve assumption is that this will prove an incentive to *get in early while it’s cheap*
    - We can show in realtime how quickly the cost to join is inflating
- Alternative payment models:
    - micropayment per post?
    - one-time signup fee (the old Pinboard model)?
    - nontargeted advertising? (yuck)
- Paid users can do everything free users can, and also:
    - Post messages


## Abuse control

*I freely admit that I have not thought deeply about abuse control. I am privileged not to have __needed__ to think about it!*

- Note that all messaging is symmetrical:
   - I cannot see messages by people who are not on my list
   - People who are not on my list cannot see my messages
   - For Alice to see Bob’s messages, both Alice and Bob must add each other to their lists
   - I know when someone has added me to their list
   - I cannot know what contexts someone has applied to me (including “ghost”)
- Note also that most users will need to pay a monthly fee to post
- My naïve expectation is that symmetrical messaging and paid service will help limit abuse naturally
- The “ghost” context allows me to add someone to my list, but with special properties:
   - They cannot see my messages
   - I can choose not to see their messages
   - They do not know they are ghosted
- I can mark messages as abusive
- I can report abusive individuals to an individual with the ability to censure or remove those individuals
- `important TODO` There is a clearly written Code of Conduct, and public policies for reporting and escalation


## Aims for data privacy

I am avoiding committing to any explicit privacy or data security policy. At a minimum I would expect:

- data is stored on servers in the United States
- users’ personal information is not publicly available
- there is no exposed social graph
- no user data is sold to third parties
- any on-site advertising uses some generic model that does not collect any personal data (if such a model even exists…)
- there is no expectation that messages are *entirely* private; as with any computer text it may be copy/pasted or captured in a screenshot
- deleted data including profiles are permanently deleted, perhaps with some short grace period for recovery
- encryption is not anticipated