By kerrilija in Discord [2/19/24, 6:45 PM](https://discord.com/channels/906917846754418770/1209176775201005578/1209194044303999016)

## About

For some time now, I want to bring enhancements to our rewards system that was designed by @AlgoRhythMatic . 

I'd love to hear your opinion/suggestions. Feel free to discuss about technicalities in detail. 

It would consist of these two things:

- Discord bot - ASA Stats Rewards bot
- a web application - ASA Stats Rewards site

They would interoperate with each other. In terms of rewards, GitHub would remain the same as it is now. Data from the [Ongoing contributions spreadsheet](https://docs.google.com/spreadsheets/d/1UJ9ZyvV0fdcXAfpUNOsRa1aCmJko-QhF-BU4Wcu6Xog/edit?gid=238932857#gid=238932857) which contains the rewards will be inserted into a SQL database. Website would completely replace the spreadsheet. Rewards suggestion posted with the Discord bot would appear automatically on the site.

Goals/problems solved with all of this are the following:

- Making documents such as ASA Stats Rewards model easy to find, easy to read
- Make it easier for people to understand our Rewards system, stimulate them to contribute
- Automatization of rewards cycle assessment
- Make ASASTATS tokenomics more transparent, easier to track, and control dilution

 
## Tech stack

Regarding the tech stack, let me quote Discord developers site:

- Discord does not maintain official SDKs. The following table is an inexhaustive list of third-party libraries that have valid rate limit implementations, are recently maintained, and have large communities of active bots.

I have to make a bit more research but it will probably be Python (with Flask/Django) or JavaScript (probably Node.js). Those are among the most popular, best supported & the most maintained. 

Both, the Rewards site and the Discord bot will be completely open-source, available on ASA Stats GitHub as two separate repositories. The idea is to craft the documentation and functional concept at the beginning, then get into the technical details. I first started thinking about what would the Discord bot do.


## 🤖 Discord bot🤖 

Command syntax: /command subcommand {value}

- Command - /rewards
- Subcommand - Multiple subcommands are possible. Will vary based on the function we want to call/use.
- Value is optional, depending on subcommand requirements


### Features

- `/rewards` - the main command that triggers ASA Stats Rewards bot and shows available functions (subcommands)

Users have the following subcommands available:

- `/rewards cycle current` 
  Displays all contributors in the current cycle along with their total “damo” in the cycle. Also displays the total damo in this cycle (so far).

- `/rewards cycle end`
  Returns a date at which the current cycle ends

- `/rewards cycle head`
  Displays 5 latest contributions

- `/rewards hot`
  Returns the most important community task at this moment + its predicted rewards in damo

- `/rewards suggest {rwdtype} {rwdlvl} {user}`
  Creates a suggestion. Arguments rwdtype, rwdlvl and user are mandatory

- `/rewards describe all`
  Displays all reward types, their levels and rewards

- `/rewards describe {rwdtype}` 
  Displays a description of what this reward type implies + rewards per level=time spent (x damo per level) 
  

## Website
