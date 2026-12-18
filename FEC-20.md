# FEC-20 rules (draft)

**Status: draft for review.** This text completes the rules for `fec-20` tokens that the README describes. Points marked **Open** are not decided yet. Test vectors that every reader must pass will be added before this text is final.

## 1. Operations

An FEC-20 operation is the data of one `OP_RETURN` output. The data is well-formed UTF-8 JSON holding one object, in which:

- every key and every value is a string;
- no key appears twice;
- `"p"` is exactly `"fec-20"`.

JSON white space is allowed around the object and between its parts, and keys may come in any order. Anything else is not an FEC-20 operation.

- **Open:** how the data is read from the script: every push joined, or one push in its shortest form with nothing else.
- **Open:** whether JSON escapes (a backslash in a string) are allowed.

## 2. Versions

The key `"v"` is optional.

- An operation without `"v"` is a version 1 operation.
- `"v":"2"` marks a version 2 operation.
- A key that a reader does not know makes the operation void. A new key arrives only with a new version of this text and its test vectors, so an older reader shows nothing rather than a wrong balance.

## 3. Size

- **Version 1:** the data is at most 80 bytes. An operation with more data is void.
- **Version 2:** **Open.**

The limit applies to operations in blocks. How much data a node relays is its own policy and does not decide whether an operation is valid.

## 4. Sender

The sender is the address of the coin that the transaction's first input spends. A `mint` or `transfer` whose transaction has no such address is void.

- **Open:** whether a `deploy` whose transaction has no sender address (for example a coinbase) is valid.

## 5. Order

Operations apply in chain order: block height, then the transaction's position in its block, then the output index. Only an operation in a block counts. When a block is replaced, its operations are undone. How many confirmations a reader waits for before it shows a balance is the reader's choice.

- **Open:** what happens when one transaction holds more than one FEC-20 operation: none counts, or each counts in output order.
- **Open:** whether operations before a given block height count.

## 6. Tickers

`"tick"` is 1 to 8 bytes of printable ASCII with no space. Tickers are compared without regard to case, so `FEXT` and `fext` are the same ticker. A token is shown with its ticker in the case of its `deploy`. `FEC` is reserved in any case, and a `deploy` of it is void.

- **Open:** whether a token is identified by its ticker alone, or by the block and position of its `deploy`, with the ticker as its display name.

## 7. Numbers

`"max"`, `"lim"`, `"amt"` and `"dec"` are strings of decimal digits with no sign, no leading zero and no white space. `"max"`, `"lim"` and `"amt"` are above zero.

`"dec"` is optional, from 0 to 18. Without it, a token has no decimals and every amount is a whole number. With `"dec"` above 0, an amount may have one point followed by at most that many digits.

- **Open:** the largest number allowed: 2^64 - 1, or 20 digits.
- **Open:** how an amount below 1 is written.

## 8. `deploy`

Keys: `"tick"`, `"max"`, `"lim"`, and optionally `"dec"`. `"lim"` is not above `"max"`. A `deploy` of a ticker that already exists, in any case, is void, so the first in chain order counts.

- **Open:** whether `"lim"` may be left out, and then equals `"max"`.

```
{"p":"fec-20","op":"deploy","tick":"FEXT","max":"60221400","lim":"3461"}
```

## 9. `mint`

Keys: `"tick"`, `"amt"`. `"amt"` is not above the token's `"lim"`. A `mint` credits the sender. A `mint` that would take the total minted past `"max"` mints nothing. A `mint` of exactly what is left counts.

- **Open:** whether a version 2 `mint` may name another receiving output.

```
{"p":"fec-20","op":"mint","tick":"FEXT","amt":"3461"}
```

## 10. `transfer`

Keys: `"tick"`, `"amt"`, and optionally a key that names the receiving output by its index. An `"amt"` above the sender's balance moves nothing. Without that key, the receiver is the first output, by index, that is not an `OP_RETURN` output. Wallets that place change at an unpredictable position should always name the receiving output.

- **Open:** the name of the key that names the receiving output.
- **Open:** what happens when the receiving output pays no ordinary single address (for example bare multisig or pay-to-public-key).

```
{"p":"fec-20","op":"transfer","tick":"FEXT","amt":"500"}
```

## 11. Everything else

- An `"op"` other than `deploy`, `mint` and `transfer` has no effect.
- A `"p"` other than `"fec-20"` is not an FEC-20 operation.
- The coin value of the `OP_RETURN` output plays no part.
- **Open:** a transaction whose first input is signed without covering the outputs (signature hash types `NONE` and `SINGLE`). Proposed: such an operation is void.

## 12. Examples

The README's three examples are valid version 1 operations of 72, 53 and 56 bytes, and they keep their meaning. The `transfer` pays the first output that is not an `OP_RETURN` output.

## Still to do

- Test vectors: a list of operations and the balances they give, which every reader must pass.
- The open points above.
- `fec-721` and `fec-m`, which this text does not cover.
