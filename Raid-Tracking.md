# Raid Tracking

aaaaaaaahhhhhhhhhhhhhh it's not done oh no pls don't look

> ### Contents
> 1. [Summary]()
> 1. [Progression]()    
> 1. [Instances]()    
> 3.1. [Full Clear instances]()    
> 1. [Chests]()    
> 1. [Weekly CM's]()    
> 1. [Troubleshooting]()    

## Summary

Raid Tracking is a combination of Progression, Chest, and Weekly CM tracking, with additional Instance clarification for what you can open.    

### API Requirement

For Progression and Instance tracking, you will need to give Blish HUD an [API key](https://account.arena.net/applications) with the **account**, **characters**, and **progression** permissions enabled.    
- `account` is forced upon creating any API key, but is also necessary to know which account you're on if you, for example, raid on multiple accounts.    
- `characters` is a permission enforced by Blish HUD.    
- `progression` is required to access the [`/v2/account/raids`](https://api.guildwars2.com/v2/account/raids?access_token=) endpoint. Simply add your API key to the end of the link to see your information.

### Restrictions

- Only Progression and Instance tracking adapts to your API key; Chests and Weekly CM's do not.    
- The [achievement](https://wiki.guildwars2.com/wiki/Terror_Toppler%27s_Treasure) for Weekly CM's is not properly tracked in the API. No automatic solution can be provided for the time being.    
- Chest and Weekly CM tracking only work by manual interaction. You must interact with a chest (with an invisible marker on top of it), and Weekly CM markers in order for tracking to occur.    
    - Because of the manual requirement for Chest and Weekly CM tracking, progress will not change if you swap accounts.    
- Weekly CM tracking only works as it does through the use of it's 6 subcategories. These subcategories enforce 0-5 CM's from displaying to you, and is a big part of how tracking resets; avoid interacting with these subcategories unless you know what you're doing.    





