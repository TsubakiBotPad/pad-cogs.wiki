## Autoeventpings (AEP)
Warning: Some of the names especially for 0-stamina dungeons that Gungho uses might not be what you guess they are!! Please use `^eventsna` to see what the Tsubaki internal name of a dungeon is prior to setting up your pings, or use a short search string such as `Unma` and err on the side of false positives!

Tl;Dr:

1. Use `^autoeventping add` to create a "key" with no other information. For example, `^autoeventping add diamonddra`
2. Use `^autoeventping set` with your key to set up the search string. For example, `^autoeventping set searchstr diamonddra Revenge of the king diamond dragons`
3. Use `^autoeventping set` with your key to set the rest of the params as needed. If you type `^autoeventping set` with no other text, you can see all available params. Note that you can only set one parameter at a time.
4. '''All auto event pings start out as disabled. You will have to enable your key after you're done configuring it!'''

Long:

To set up auto event pings, you must be a mod in a server; you can if you want set up a personal server with just you and Tsubaki, or with just you, some friends, and Tsubaki. To add a new `autoeventping`, run `^autoeventping add` (you can also type `^aep`, it's aliased). The first argument you give is a `key`, which is the name of your autoeventping, and is how you will refer to it in the future whenever you need to add or update any information. If you want, you can just run `^autoeventping add keyname` with no other information now, and add the rest of the parameters later, otherwise you can do a "quick add" where you set the server (na/jp/kr), search string (must be in quotes), and red/blue/green roles for it to ping.

Once you've set up your key, you can now use `^autoeventping set keyname` to configure your ping the rest of the way. There's a bunch of options, but you don't have to set them all! It's flexible in case you want to split out the channels for red/blue/green pings to be different, and you can choose to set only one (or two) of the three roles in case you're in a personal server. The requried parameters are:

* `channel` or at least one of red/blue/green channel
* `roles` or at least one of red/blue/green role
* `searchstr`
* `server` (na/jp/kr)
* then remember to enable it once you're done configuring it!

The other parameters you might care about are:

* `regex` - if you want your `searchstr` to be a regex lookup instead of regular lookup
* `offset` - if you want it to ping you before the dungeon starts instead of exactly when it starts

## AutoEventDms (AED)
Warning: Some of the names especially for 0-stamina dungeons that Gungho uses might not be what you guess they are!! Please use `^eventsna` to see what the Tsubaki internal name of a dungeon is prior to setting up your pings, or use a short search string such as `Unma` and err on the side of false positives!

You can also get DMs from Tsubaki when events are starting. This command is a bit simpler: just run for example `^autoeventdm add na ekmd Blue`. Because there are so many fewer options there are no keys for AEDs.

If you want to edit your AEDs, run `^aed list` and then you'll get a numbered list of ongoing AEDs. Then you can edit or remove based on the number. You'll be prompted for confirmation if you try to delete. You can also delete all of your AEDs at once with `^aed purge`.

You can also set an offset for DMs; however, this feature (just the offset part) is donor/patron-only due to some server load concerns. If you are unable to donate and want the offset functionality you can still make a personal server with you and Tsubaki and set up an Autoeventping. If you want to donate, you can do so [at our Patreon](https://www.patreon.com/tsubaki_bot)!