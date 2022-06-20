# Command usage

- [help](#help)  
- [create](#create)  
- [setsheet](#setsheet)  
- [ranges](#ranges)  
- [addranges](#addranges)  
- [setranges](#setranges) 
- [channel](#channel)  

**NOTE:** Replace everything between and including the `<` and `>`s with the argument content. e.g. `#rolly create <message>` would be used like `#rolly create hello yes this is a message`.  
Arguments in angle brackets are `<mandatory>`, whereas arguments in square brackets are `[optional]`.

### `help`
Usage: `#rolly help`

Shows the commands that Rolly will respond to.

### `create`
Usage: `#rolly create <message>`

Creates a new roll call message and assigns some reacts to it. By default Rolly will say `Roll call!`. If you want to make Rolly say something else, everything following the `create` will be included as the message.

### `setsheet`
Usage: `#rolly setsheet <sheet_id>`

Sets the Google Sheets sheet ID that Rolly will update when reacts come in.  
Get this from the sheets URL like below:
![](https://i.imgur.com/uK3wfCo.png)

### `ranges`
Usage: `#rolly ranges`

Shows the current areas of the sheet that Rolly can modify.

### `addranges`
Usage: `#rolly addranges <range> <another range> <more ranges...>`

Adds one or more areas of the sheet that Rolly will be able to modify. The ranges should be given in [A1 notation](https://developers.google.com/sheets/api/guides/concepts#a1_notation), so something like `D6`, `A3:F16`, or `Sheet3!W18:Z22` would work. Each range you add must be separated by a space.

### `setranges`
Usage: `#rolly setranges <range> <another range> <more ranges...>`

Much like [addranges](#addranges), but replaces all of the current ranges with the ones given in the command.

### `channel`
Usage: `#rolly channel [channel]`

Shows or sets the channel that Rolly will create roll call messages in. To get the current channel setting, just run the command without any further parameters. To set the channel, run `channel` followed by a channel mention (e.g. `#general`) or `none` to use the channel the [create](#create) message is sent in.