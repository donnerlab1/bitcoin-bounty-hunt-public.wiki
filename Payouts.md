# Payouts

## Beginner wallets 
DISCLAIMER: Theses wallets are not vetted by us, but are considered beginner friendly. With these wallets you are able to immediatly receive your funds.

- blue wallet ([app store](https://apps.apple.com/us/app/bluewallet-bitcoin-wallet/id1376878040), [google play](https://play.google.com/store/apps/details?id=io.bluewallet.bluewallet&hl=en))
- wallet of satoshi ([app store](https://apps.apple.com/us/app/wallet-of-satoshi/id1438599608), [google play](https://play.google.com/store/apps/details?id=com.livingroomofsatoshi.wallet&hl=en))
- bottle pay ([website](https://about.bottle.li/), [google play](https://chrome.google.com/webstore/detail/bottle-pay/jadhemmpfahnnnlekbggdpmhmlmoldje?hl=en))

## Services to spend sats on

- [satoshis place](https://satoshis.place/)
  - buy pixels for sats (starting with 1 sat)
- [pollo feed](https://pollofeed.com/)
  - feed chicken with your sats (1k sats)
- [bitcoin venezuela](https://www.bitcoinvenezuela.com/)
  - help out venezuela ([direct donation link](https://checkout.opennode.co/p/86259402-aaf7-4685-8188-941827fd2fdf)
- [bitrefill](https://www.bitrefill.com/buy)
  - buy gift cards and phone refills with sats
  - cheapest option is [reddit gold / silver](https://www.bitrefill.com/buy/reddit-gold/?hl=en)
- [cryptocloaks](https://thecryptocloak.com/shop/)
  - buy 3d printed bitcoin tools
- [bc.game](https://bc.game/home)
  - gambling site
- [yalls.org](https://yalls.org/)
  - read and write articles, with lightning micropayments




## Common Errors
 - unable to find a path to destination
    - this can have plenty of causes:
      - You're trying to pay a node with no inbound liquidity (see recommended wallets)
      - You're trying to pay out too much (try a smaller amount first, as routing fees need to paid with your balance).
      - Your node is not fully synced to the network, this should normally not longer than 10 minutes. You can check your the status in the "Debug Lnd" menu with the "getinfo" command. The relating fields are "synced_to_chain" and "synced_to_graph" both should read "true"

 