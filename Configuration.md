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