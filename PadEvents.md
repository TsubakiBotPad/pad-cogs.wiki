## Autoeventpings (AEP)

To set up auto event pings, you must be a mod in a server; you can if you want set up a personal server with just you and Tsubaki, or with just you, some friends, and Tsubaki. To add a new `autoeventping`, run `^autoeventping add`. The first argument you give is a `key`, which is the name of your autoeventping, and is how you will refer to it in the future whenever you need to add or update any information. If you want, you can just run `^autoeventping add keyname` with no other information now, and add the rest of the parameters later, otherwise you can do a "quick add" where you set the server (na/jp/kr), search string (must be in quotes), and red/blue/green roles for it to ping.

Once you've set up your key, you can now use `^autoeventping set keyname` to configure your ping the rest of the way. There's a bunch of options, but you don't have to set them all! It's flexible in case you want to split out the channels for red/blue/green pings to be different, and you can choose to set only one (or two) of the three roles in case you're in a personal server. The requried parameters are:

* `channel` or at least one of red/blue/green channel
* `roles` or at least one of red/blue/green role
* `searchstr`
* `server` (na/jp/kr)
* then remember to enable it once you're done configuring it!

The other parameters you might care about are:

* `regex` - if you want your `searchstr` to be a regex lookup instead of regular lookup
* `offset` - if you want it to ping you before the dungeon starts instead of exactly when it starts