# Use cases
## Highest
### 1. Set up of chat
#### Workflow
1. User creates a chat and invites all members to it.
1. User adds FundsSplitter bot to the chat.
1. *Since bot cannot get all members of the chat at once,* each user must send `/join` command to the bot to be initialized. Another option is to add expense to the bot. In this case member will be added to the group on the bot-side automatically.
1. ~~`/join [@member]` command allows to add another user to the bot registry.~~ _- couldn't be implemented due to Telegram API only return mention with username in such messages. But it doesn't return a user id and other information._


### 2. Adding expense
#### Workflow
1. User sends `/pay [amount] [description]` command to the bot.
1. Bot saves received transaction. **IMPORTANT NOTE: Added payment will be split only between chat members, that has sent `/join` or `/pay` commands.**
1. Bot answers with message, that contains entered information along with splitting members.

### 3. Computing debts resolving transactions 
#### Workflow
1. User sends `/debts` command to the bot.
1. Bot answers in following format:
```
user from --> user to: amount.
```

## Hight
### 1. Settling up
#### Workflow
1. User sends `/settle-up @username amount]` command to the bot.
1. Bot saves received settling transaction.
1. Bot answers with entered information.

### 2. Edit expense
#### Workflow
*TBD:*

### 3. Delete expense
#### Workflow
*TBD:*


