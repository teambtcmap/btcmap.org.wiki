# Noobs

We'll have a form on our website soon. In the meantime hit us up on the [BTC Map Discord](https://discord.gg/wPqva83uzq).

You'll be editing like a Shadowy Supertagger in no time!


# Shadowy Supertaggers

Once you have an OpenStreetMap account, you can use the [OSM iD web app](https://learnosm.org/en/beginner/id-editor/#the-id-editor) to edit the maps directly on [OpenStreetMap.org](https://www.openstreetmap.org/edit).

Please use the following guidance when editing locations:

## Points, not Ways

Please tag _points_ and not _ways_. If ways already exist, consider adding a point in addition.

## Required tags

`currency:XBT=yes` - This denotes the Bitcoin *currency* is generally accepted.

## Optional tags

`payment:onchain=yes` - This denotes that onchain *payments* are accepted.

`payment:lightning=yes` - This denotes that Lightning *payments* are accepted.

`payment:lightning_contactless=yes` - This denotes that NFC Lightning *payments* are accepted.

`survey:date=yyyy-mm-dd` - This helps mappers know how current the data is. You should verify all data if using this.

## Legacy tags

`payment:bitcoin=yes` - This is a very popular legacy tag implying both `currency:XBT=yes` and `payment:onchain=yes`. You should remove the `payment:bitcoin=yes` tag when adding the `currency:XBT=yes` tag.

`currency:BTC=yes` - This is a less popular tag, although you should remove it when adding the `currency:XBT=yes` tag.

We still search for these tags for general display in the apps, but we won't be specific on the payment types supported. You should consider removing them and updating with the current tagging rules.

Here is the [full list](https://data.btcmap.org/legacy-nodes.html) of the legacy places and you are welcome to verify them. Clicking on any place in that list will open an OSM editor. If the place still exists, just remove `payment:bitcoin=yes` and add `currency:XBT=yes`, if the place doesn't exist, you can remove it from OSM. In a case when a place still exists but no longer accepts bitcoins, you can just strip the `payment:bitcoin=yes` tag.