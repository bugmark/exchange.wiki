### Internal terms for market objects

TBD - we're working on this in a google doc - the key thing is to use financial industry terms wherever appropriate for internal systems and APIs, and map those to different sets of terms used in UIs that are specific to markets that we are running (i.e. our internal terms for bid/ask/contract will be different from the UI terms used in feature poker, for example).

### Blockchain

This is my advice on using the word blockchain - if you want to be clear.  It's an *opinion*, as the terms are evolving, but I think it's fair advice at the time of this writing:

A) Blockchain (DO NOT USE) - A philosophy of science of ambiguous nature.  Don't say: "Governments will be changed by blockchain."  Instead, say: "Governments will be changed by blockchain technology.", or: "Governments will increase the transparency, security, and functionality of voting systems using blockchain technology."

B) Blockchain (DO NOT USE) - A specific, but undeclared, blockchain that the author had in mind when he used the term.  Don't say: "Blockchain made it possible to eliminate the central bank of Foo, stabilizing the economy."  Instead say: "Bitcoin made it possible..." or "Ethereum made it possible..."

C) The Blockchain (DO NOT USE) - A stand-in, often used as a proper noun, meaning: Any blockchain, All blockchains, or blockchain technology.  Don't say: "The blockchain is the new database — get ready to rewrite everything."  Instead say: "Blockchains are the new databases..." or "Blockchain tech is the new db tech...". 

C) _**Blockchain**_ (n.) - (1) A decentralized database with consensus on write - usually constructed as an event stream of "blocks".  Other functionality may be included.  Examples: bitcoin, ethereum, dash. (2) The database utilized by a particular blockchain.  Typically this refers to the all blocks that have achieved consensus, but if you are discussing problems that occur during consensus, you might be talking about a "chain" of "blocks" that have not all achieved consensus.  People refer to data that is stored in a block as "on-chain", and to code that is executed in blocks that have achieved consensus as being executed "on-chain".

D) _**Blockchain Technology**_ (n.) - Tech that is necessary implement a Blockchain, as in 3.  Blockchain Technology normally includes a consensus mechanism (i.e. PoW, PoS), a persistence layer (usually an event stream tied to the consensus mechanism), and a wire protocol.  I wouldn't normally include underlying tech in this kind of definition, but maybe you could.

E) _**Blockchain-based**_ (a.) - I'll get back to this.  I use this to describe something that requires a blockchain to work.  I don't use this to describer things that require only the cryptography, networking, or cs tech primitives underlying a blockchain.  A whole lot of applied math and computer science are required to build some blockchain-based systems.  There are also a number of problems in applied math and cs that blockchain-based systems solve, often in new and unique ways.  The underlying tech is not a blockchain, and is not blockchain-based.  

Never use A or B.  If you must use A or B, you should declare your new definition immediately, as in:

“We are paying close attention to distributed ledger technology, or blockchain, recognizing this may represent the most significant development in many years in payments, clearing and settlement,” Ms. Brainard said.

But recognize that in making your own definition, you may be muddying the waters further, and your definition will probably never be consistent with academic literature or colloquial usage.  Stick to the basics and your writing will be clear today, and into the future.
