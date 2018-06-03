Bankraft2 only _technically_ includes one command, the `/bank` command. This command has a few sub-commands, however, that allow you to use the plugin. Here they are:
* `/bank help [sub-command name]`
  * Displays help for all commands, or if a sub-command is specified as an argument, more information about that specific sub-command.
  * Permission: `bankraft2.use`
* `/bank create <account name>`
  * Creates a bank account with the name `<account name>` for the specified user. This command will fail if the user either has an account by that name already or has the maximum number of accounts permitted.
  * Permission: `bankraft2.use`
* `/bank delete <account name>`
  * Deletes the specified bank account for the executor with the name `<account name>`. This command will fail if the user does not have an account by that name. The balance of the bank account will be moved to the user's pocket money if the account can be successfully deleted.
  * Permission: `bankraft2.use`
* `/bank deposit <account name> <amount>`
  * Deposits the specified $`<amount>` into the specified bank account with the name `<account name>` for the executing user. This command will fail if the user does not have an account by that name, the amount floating point number was invalid, or if the user does not have enough money in their pocket to deposit.
  * Permission: `bankraft2.use`
* `/bank withdraw <account name> <amount>`
  * Removes the specified $`<amount>` from the account with the executor's account `<account name>`. This command will fail if the user does not have an account by that name, if the amount is an invalid floating point number, or if the specified account does not have enough money.