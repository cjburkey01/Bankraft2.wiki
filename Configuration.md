The configuration file for Bankraft2 is pretty long, but most of the options are for messages that will be displayed to users. These will be ignored here because they should be self explanatory.

* `bank`
  * `accountLimit`
    * The maximum number of accounts a user may have. This number cannot be larger than 45 or the gui will error.
    * Default: `3`
* `interest`
  * `requireOnline`
    * Whether a player must be online to receive interest payments.
    * Default: `true`
  * `interestInterval`
    * How often (in seconds) interest should be applied to all accounts.
    * Default: `600` (5 minutes)
  * `interestAmount`
    * What the percent interest is, the formula is `accountBalance(1.0 + interestAmount)`
    * Default: `0.05` (5%)
* `gui`
  * `accountIcon`
    * What icon should represent accounts in the account list view.
    * Default: `CHEST`
  * `balanceIcon`
    * The icon that represents account balances in the account list view and the specific account view
    * Default: `GOLD_INGOT`
  * `actionIcon`
    * The icon that represents withdrawals and deposits in the bank guis.
    * Default: `EMERALD`
  * `backIcon`
    * The icon that represents the exit or back buttons
    * Default: `BARRIER`
  * `updateRate`
    * How often guis should be refreshed in seconds (to update balances and such)
    * Default: `5`

Default configuration file:
```
bank:
  accountLimit: 3

interest:
  requireOnline: true
  interestInterval: 600
  interestAmount: 0.05

gui:
  accountIcon: CHEST
  balanceIcon: GOLD_INGOT
  actionIcon: EMERALD
  backIcon: BARRIER
  updateRate: 5

language:
  usagePrefix: '&cUsage: &e'
  accountPrefix: '&aBank accounts:'
  noAccs: '&cYou have no bank accounts, use &e/bank create&c to create one'
  cmdNotFound: '&cThat sub-command does not exist'
  ingameOnly: '&cOnly in-game players may use that sub command'
  consoleOnly: '&cOnly the server may use that sub command'
  noPermission: '&cYou do not have permission to use &bBankraft&a2'
  error: '&cAn internal error occurred, please contact an admin or moderator'
  reloaded: '&aSuccessfully reloaded &bBankraft&a2'
  exists: '&cYou already have an account by that name'
  tooManyAccounts: '&cYou already have the maximum number of accounts'
  created: '&aBank account created'
  accountNotFound: '&cYou do not have an account by that name'
  invalidNumber: '&cPlease enter a valid decimal number'
  deposit: '&aDeposite successful'
  withdraw: '&aWithdraw successful'
  notEnoughInAccount: '&cYou do not have enough money in that account'
  notEnoughInPocket: '&cYou do not have enough money in your pocket balance'
  balance: '&aBalance: &e'
  pocketBalance: '&aPocket Balance: &e'
  timeSinceLastDeposit: '&aTime since last deposit: &e'
  timeSinceLastWithdrawal: '&aTime since last withdrawal: &e'
  timeSinceCreation: '&aTime since creation: &e'
  account: '&aAccount: &e'
  accountDeleted: '&aAccount deleted'
  guiOpen: '&aBank GUI opened'
  guiAccountListName: 'Bank Accounts'
  guiAccountActionName: 'Account Actions'
  guiDeposit: '&aDeposit&e'
  guiWithdraw: '&aWithdraw&e'
  guiBack: '&cBack'
  guiDepositTitle: 'Deposit'
  guiWithdrawTitle: 'Withdraw'
  guiTotalBankBalance: '&aTotal Balance: &e'
  guiClose: '&cClose'
  interestApplied: '&aInterest applied to your bank accounts:'
  interestBalanceDisplay: '&a{} &b| &e{} &b-> &e{}'
```