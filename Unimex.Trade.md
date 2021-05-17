# Unimex.Trade itself consists of three parts:

UniMexMargin - An isolated smart contract for all margin accounts, trades, funds, and price data. Everything related to margin trading happens here. All trading logic exists solely within transactions of that respective blockchain (i.e. ETH, BSC, POLYGON). This means that: 


* Unimex has no external moving parts. 
* Trading and lending does not rely on any centralised servers.
* Deposits and withdrawals cannot be influenced by any centralised entity.


A graphical exchange interface hosted on Unimex.Trade, which makes it much easier to interact with UniMexMargin. Created by the JavaScript artisans at Unimex Network, traders can use Unimex.Trade to interact with the UniMexMargin contract. This includes advanced features such as stop loss, take profit, and add commitment.

A back-end engine hosted on Unimex.Trade, which provides high-speed high-accuracy pricing data and updates on the status of your orders. Please note that this is for display purposes only, and is completely disconnected from trading logic.
