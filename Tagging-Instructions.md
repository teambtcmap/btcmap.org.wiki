## Noobs

Simply fill out the form and we will add the location into OpenStreetMaps for you!

```
Field: Merchant Name
Field: Address
Field: Google Maps URL
Radio: onchain | lightning | ightning contactless/nfc
Field: Notes | Please enter as much detail as possible.
```

You'll be editing like a Super Shadowy Coder in no time.


## Shadowy Super Coders

Once you have an OpenStreetMap account, you can use the [OSM iD web app](https://learnosm.org/en/beginner/id-editor/#the-id-editor) to edit the maps directly on [OpenStreetMap.org](https://www.openstreetmap.org/edit).

Please use the following guidance when editing locations:

### Required tags

`currency:XBT=yes` - This denotes the Bitcoin *currency* is generally accepted.

### Optional tags

`payment:onchain:yes` - This denotes that onchain *payments* are accepted.

`payment:lightning=yes `- This denotes that Lightning *payments* are accepted.

`payment:lightning_contactless=yes` - This denotes that NFC Lightning *payments* are accepted.

`survey:date=yyyy-mm-dd` - This helps mappers know how current the data is. You should verify all data if using this.

### Legacy tags

`payment:bitcoin=yes` - This is a very popular legacy tag implying both `currency:XBT=yes` and `payment:onchain=yes`.
`currency:BTC=yes` - This is a less popular tag, although has some use.

We still search for these tags for display in the apps, but we won't be specific on the payment types supported. You should consider removing them and updating with the current tagging rules.

### Points, not Ways

Please tag points not ways. If ways already exist, consider adding a point.