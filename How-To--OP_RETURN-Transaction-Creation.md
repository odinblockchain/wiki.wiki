# Creating an OP_Return transaction on the ODIN Blockchain

Guide presented to you by Danny ("Pelsjager").

For this guide, we will be recording the words “Goodbye World” into the Blockchain. By burning coins, you can record any message up to 80 bytes into the blockchain. As long as a single wallet is actively running, the message will be accessible.

There are several steps, and the blockchain works with hex codes. Therefore, some hex translation tools are required:

* https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html
  * For translating your message to Hex
* https://coderstoolbox.net/number/
  * For translating the number of characters in your message to Hex
* Command Execution Tool _(i.e. cmd.exe on Windows)_
  * This is required to run the `odin-cli`

_These resources will be linked again when they are required._

### » Important!

Make sure the address you’re sending from has a **limited amount of ODIN**. The entire amount will be burned, so be careful about that! Using an address holding 100 ODIN will _burn the entire stack_.

---


## The Command Line
To start, generate a new address by going to the console and typing: `getnewaddress`. For this example, we are burning _4.99 Ø_.

1. Send 5 Ø to your newly generated address;
2. After receiving confirmation, type `gettransaction txid`. The `txid` is the transaction ID of the 5 Ø you just sent;
3. Record the Transaction ID and the VOUT;
4. Create the first part of the final command line in a text editor:
```
odin-tx -create in=transactionid:vout outscript=4.99:"OP_RETURN 0x
```
_(reduce the outscript to the amount of ODIN you were going to burn minus 0.01)_


## The Message
Now that the Blockchain end has been handled, we're moving on to the message:

1. Type out your message and count the number of characters it has, including the spaces.
> The message should be less than 80 bytes. For small messages, this really doesn’t matter much. Larger messages may receive an error. Our message for this exercise will be "Goodbye World". The character count is 13.

2. Translate the character count to Hex. Use this tool: [Coderstoolbox](https://coderstoolbox.net/number/). In the "Decimal" field you enter your character amount, and you use the value returned in the field "Hex (16)". This is entered in the command line against the 0x (so do not use a space here). For this exercise, the value is D.

3. Translate your message to Hex using the following tool: [Rapidtables.com](https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html) converter. For this exercise, it translates to `476F6F6462796520576F726C64` Enter this in the command line against the D; again, don’t use a space. Make sure to finish the command line by ending the line with quotation marks `"`.


## Dissecting The Command
In the end, we will have a large command line to push through. It should look something like this:
```
odin-tx -create in=79572893884b4c718babb7d75104294b578f0eff8e2b4f34b1a2397687c4fd76:1 outscript=4.99:"OP_RETURN 0x0D476F6F6462796520576F726C64"
```

Where:
* `odin-tx -create in=`
  * Is the command line to be executed in cmd.exe

* `79572893884b4c718babb7d75104294b578f0eff8e2b4f34b1a2397687c4fd76:1`
  * Is your transactionID:vout

* `outscript=4.99:`
  * Is the amount to be burned. In this example we have sent 5 ODIN to a brand new address, and the remaining 0.01 ODIN will serve as a mining fee

* `"OP_RETURN`
  * Is the burn address

* `0x`
  * Always required as a prefix for the Hex message

* `0D`
  * The character size of the message, translated to Hex. Count the number of characters your message holds ("Goodbye World" is 13 characters; include the space!) and use the number converter to translate 13 to its Hex counterpart. Do not use a regular translator for this part!

* `476F6F6462796520576F726C64"`
  * Is the message we are recording, translated into Hex. Use this ASCII to Hex conversion tool: rapidtables.com

It is also suggested to remove the “Number delimiter”. By default, it will add spaces to your Hex code. We do not want those in our final input.

### » Important!

If you only get a single character in return _(as is the case with `0`)_ put a "0" in front. The `OP_RETURN` requires 2 hex values, which is one byte in size. Stating a single value returns half a byte of value, which can not be expressed.


## Creating, Signing and Sending the Transaction
Now, open up the two instances of cmd.exe or another OS command prompt and navigate to your ODIN Client folder.

It is recommended you temporarily set the default path for both cmd’s to point towards the folder. Type in:
```
cd /d C:\PATH\TO\ODIN 
```

On the first cmd window, open the odin daemon. Type the following:
```
odind -daemon
```

Set the second cmd.exe window to quick editor, allowing you to copy paste.
  * Right mouse button on the screen’s top bar > Properties > Enable quick edits.
  * Right mouse button now becomes paste, and enter becomes copy.

Now unlock the ODIN client. Type:
```
odin-cli passphrase YOUR_PASSWORD 600
````

_`600` is the time in seconds the wallet will remain open. In this example, that means it will be open for use for 10 minutes._

For the rest of this exercise, we will only be using the second cmd window. The first one can be ignored, but must remain active!

Now simply paste the line we created into the cmd window.

For our exercise, the following line is returned to us:
```
010000000176fdc4877639a2b1344f2b8eff0e8f574b290451d7b7ab8b714c4b88932857790100000000ffffffff01c022be1d000000000f6a0d476f6f6462796520576f726c6400000000
```

Copy this line, and type:
```
odin-cli signrawtransaction 010000000176fdc4877639a2b1344f2b8eff0e8f574b290451d7b7ab8b714c4b88932857790100000000ffffffff01c022be1d000000000f6a0d476f6f6462796520576f726c6400000000”
```

For this exercise, we receive the following message:
```
{ "hex": "010000000176fdc4877639a2b1344f2b8eff0e8f574b290451d7b7ab8b714c4b8893285779010000006a47304402200f848a103d06cb4f8a7bd571314fff2c1e52a5d130ac2b7f3ee5faf5325bc6e202200b23a0a7d5a1a6348d1edd49cdbb162545641f370a008c7e0a66403079d1d306012102f285704370a212d308afd673f589e1d7de75c1f070cdef4579fbb62d23043a6affffffff01c022be1d000000000f6a0d476f6f6462796520576f726c6400000000", "complete": true }
```

From this entire message, we only want the hex code. Copy and paste the message to a text editor, and remove the excess information and spaces. We are left with the following:

```
010000000176fdc4877639a2b1344f2b8eff0e8f574b290451d7b7ab8b714c4b8893285779010000006a47304402200f848a103d06cb4f8a7bd571314fff2c1e52a5d130ac2b7f3ee5faf5325bc6e202200b23a0a7d5a1a6348d1edd49cdbb162545641f370a008c7e0a66403079d1d306012102f285704370a212d308afd673f589e1d7de75c1f070cdef4579fbb62d23043a6affffffff01c022be1d000000000f6a0d476f6f6462796520576f726c6400000000
```

Now type in:
```
odin-cli sendrawtransaction 010000000176fdc4877639a2b1344f2b8eff0e8f574b290451d7b7ab8b714c4b8893285779010000006a47304402200f848a103d06cb4f8a7bd571314fff2c1e52a5d130ac2b7f3ee5faf5325bc6e202200b23a0a7d5a1a6348d1edd49cdbb162545641f370a008c7e0a66403079d1d306012102f285704370a212d308afd673f589e1d7de75c1f070cdef4579fbb62d23043a6affffffff01c022be1d000000000f6a0d476f6f6462796520576f726c6400000000
```

And finally, we are returned a transaction ID!
```
505c63a7192885ab8ee986a5248c12ab2d5face8595bcbb6a634b893c11ebaba
```

When going to the GUI console, typing:

```
gettransaction 505c63a7192885ab8ee986a5248c12ab2d5face8595bcbb6a634b893c11ebaba
```
will now return a Hex code at the end.


When using the Hex-to-ASCII translator tool, we can see our message.

Congratulations, you just wrote something into the blockchain!