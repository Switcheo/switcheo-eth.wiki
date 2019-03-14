# createSwap
```
function createSwap(
    address _maker, // address of the swap maker
    address _taker, // address of the swap receiver
    address _token, // address of the asset to be transferred
    uint256 _amount, // amount of tokens to be transferred
    bytes32 _hashedSecret, // hash of the secret key: sha256(sha256(secret))
    uint256 _expiryTime, // unix time in seconds specifying when this swap can be cancelled
    address _feeAsset, // address of the fee asset
    uint256 _feeAmount, // amount of fee asset to be charged as fees
    uint8 _v, // v portion of the maker's signature
    bytes32 _r, // r portion of the maker's signature
    bytes32 _s // s portion of the maker's signature
)
```
Only invokable by the contract's specified coordinator. 

If this function is successfully invoked, then the specified amount and fee amount will be subtracted from the maker's balance and locked in the contract. A reference to this swap will be created and the key to this reference will be the hashedSecret.

# executeSwap
```
function executeSwap (
    bytes32 _hashedSecret, // the hashedSecret used to create the swap
    bytes _preimage // the preimage of the hashedSecret, where sha256(sha256(preimage)) == hashedSecret
)
```
Invokable by any address.

If this function is successfully invoked, then the previously locked amount from the swap maker will be transferred to the previously specified swap taker. The fee amount will also be transferred to the contract's specified operator. The swap will be cleared so that it cannot be re-executed.
This function is invokable even if the previously specified expiryTime has passed.

Example preimage and hashedSecret:
```
preimage: hello-world
hashedSecret: 0f37dac11d1b8118ea0b44303400faa5e3b876da9d758058b5ff7dc2e5da8230
```

# cancelSwap
```
function cancelSwap (
    bytes32 _hashedSecret, // the hashedSecret used to create the swap
    uint256 _cancelFeeAmount // the amount to charge as fees for cancellation
)
```
Invokable by any address.

If this function is successfully invoked, then the previously locked amount and (fee amount - cancel fee amount) from the swap maker will be unlocked and become spendable by the swap maker. The cancel fee amount will be transferred to the contract's specified operator. The swap will be marked as cancelled and can no longer be executed. This function can only be invoked after the previously specified expiryTime has passed.


