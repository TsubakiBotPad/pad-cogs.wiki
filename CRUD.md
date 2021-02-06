NOTE: The CRUD cog is only functional if you are running an instance of the official pipeline.

The CRUD cog is a cog used to write to the SQL and JSON files that are exported with the Tsubaki pipeline.  Right now, it supports making edits to some fields of monsters and all fields of series.  

# Series
The CRUD cog allows for full operations on the series table.  While `timestamp` and `series_id` can't be changed or directly set, the other four fields can:

`name_en`, `name_ja`, `name_ko`, and `series_type`

### Search
To search for a series, you simply write `[p]crud series search <query>`.  The bot will then show you all series that have the query string as a substring of the English or Japanese name.  This is very helpful to find a series' series_id

### Add
The command to add a new series is `[p]crud series add <values>`.  The values field is written in key value pairs.  For example, if you wanted to add a series called "Test Series" with a series_type of "normal", you'd write `[p]crud series add name_en "Test Series" series_type "normal"`  The quotes can be omitted for any single-word value.

### Edit
The syntax to edit a series is similar to `add` with the added field of the series_id. 
 
`[p]crud series edit <series_id> <values>`

### Delete
This command can only be run by an owner, but the syntax is `[p]crud series delete <series_id>`

# Monsters
Only two commands are supported to edit monsters: one to change a monster's English name override, and one to change its series.

### Series
To change a monster's series, first find the series id via `[p]crud series search` and then run `[p]crud editmonsseries <monster_id> <series_id>`

### Name Override
To change a monster's English name override for translation purposes, the command is `[p]crud editmonsname <monster_id> <translation>`.  The translation shouldn't be surrounded by quotes, even if there are spaces in it.  Once a monster gets an official English language translation, you can remove the custom translation via `[p]crud editmonsname <monster_id> none`.

# Setup Commands
There are four owner-only setup commands for this cog.  

## File Settings
In order to use the CRUD cog, you must set these two commands first.

`[p]crud setconfig <path/to/config>` is used to point to the SQL config file so that this cog can edit the MySQL database.

`[p]crud pipline_base <path/to/pipeline>` is used to point to the base of the pipeline directory so that the series JSON can be directly edited.

## CRUD Channel Settings
`[p]crud setchan <channel>` and `[p]crud rmchan` are used to set and remove the CRUD channel.  If set, CRUD commands from non-owners will only be valid in that channel.