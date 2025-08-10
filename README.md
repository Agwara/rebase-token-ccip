# Cross-chain Rebase Token

1. A protocol that allows users to deposit into a vault and in return, receive rebase token
   tokens that represents the underlying balance
2. Rebase token -> balaceOf function is dynamic to show the changing balance with time.
   - Balance increases linearly with time.
   - mint tokens to users anytime they perform an action (minting, burning, transfering, or...bridging)
3. Interest rate.
   - Set interest rate for each user based on some global interest rate of the protocol at the time
     the user deposits into the vault
   - This interest rate can only decrease to incentivise/reward early adopters.
   - Increase toke adoption.
