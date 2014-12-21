Welcome to the osu!apy wiki!

## Table of Contents

<ul type="none">
	<li>1. <a href="#1">Overview</a></li
	<li>2. <a href="#2">osu!apy Methods</a></li>
	<li>3. <a href="#3">Appendix</li>
	<li><ul type="none">
		<li>3.1. <a href="#3.1">Definitions</a></li>
		<li>3.2. <a href="#3.2">IDs</a></li>
	</ul></li>
	<li>4. <a href="#4">osu!api Wiki</a></li>
</ul>

## <a name="1"></a> 1. Overview

osu!apy is a Python wrapper for the [osu!api](https://github.com/peppy/osu-api/). osu-apy provides methods which allow for interaction with [osu!api](https://github.com/peppy/osu-api/) without the need to create your own calls. You provide the parameters, and osu!apy returns the JSON responses given by [osu!api](https://github.com/peppy/osu-api/).

osu!apy was written and tested using Python 2.7.8.

## <a name"2"></a> 2. osu!apy Methods

osu!apy provides methods with the name scheme as [osu!api](https://github.com/peppy/osu-api/). Please see their [wiki](https://github.com/peppy/osu-api/wiki) for example responses.

    get_beatmaps(key, since, set_id, beatmap_id, user_id)

Returns a JSON payload containing information about a beatmap set or beatmap.

`key` - Your API key. **Required**  
`since` - A MYSQL-formatted date which is the cut off for the time period in which to return data.  
`set_id` - A beatmap set ID.  
`beatmap_id` - A beatmap ID.  
`user_id` - A user ID.

    get_match(key, multi_id)

Returns information about multiplayer match.

`key` - Your API key. **Required**  
`multi_id` - A multiplayer match ID.

    get_scores(key, beatmap_id, user_id, mode)

Returns information about the top 50 scores of a specified beatmap.

`key` - Your API key. **Required*  
`beatmap_id` - A beatmap ID. **Required**  
`user_id` - A user ID.  
`mode` - The game mode for which to get info. (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania, Default = 0)

    get_user(key, user_id, mode, type, event_days)

Returns a JSON payload containing information about a beatmap set or beatmap.
`key` - Your API key. **Required**  
`user_id` - A user ID. **Required**  
`mode` - The game mode for which to get info. (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania, Default = 0)  
`type` - Specifies rather the user_id specified is an ID or a username. (id = id, string = username, default = Autodetect)  
`event_days` - Maximum number of days between now and last event date. (1 - 31, default = 1)

    get_user_best(key, user_id, mode, limit, type)

Returns the top scores for the specified user.

`key` - Your API key. **Required**  
`user_id` - A user ID. **Required**  
`mode` - The game mode for which to get info. (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania, Default = 0)  
`limit` - # of results to return. (1 - 50, Default = 10)  
`type` - Specifies rather the user_id specified is an ID or a username. (id = id, string = username, default = Autodetect)

    get_user_recent(key, user_id, mode, type)

Returns the user's ten most recent plays.

`key` - Your API key. **Required**  
`user_id` - A user ID. **Required**  
`mode` - The game mode for which to get info. (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania, Default = 0)  
`type` - Specifies rather the user_id specified is an ID or a username. (id = id, string = username, default = Autodetect)

## <a name="3"></a> 3. Appendix

This section contains definitions of commonly used terms as well as brief explanations of each of the different types of IDs used in both osu!api and osu!apy.

### <a name="3.1"></a> 3.1. Definitions

`API key` - An alpha-numeric string given to developers to authenticate their identities when using the osu! API. NEVER give this to anyone. When using this code or the API directly, avoid putting your API Key directly in your code. You can request an API key for your osu! account [here](https://osu.ppy.sh/p/api).  
`Beatmap set` - A collection of all the difficulties for a particular song.  
`Beatmap` - A single difficulty within a Beatmap Set.  
`MSGQL time format` - YYYY-MM-DD hh:mm:ss

### <a name="3.2"></a> 3.2. IDs

`Beatmap set ID` - A number from an https://osu.ppy.sh/s/ URL. Corresponds to a collection of difficulties for a given song.  
`Beatmap ID` - A 6 digit number from an https://osu.ppy.sh/b/ URL. Corresponds to a single difficulty for a given song.  
`User ID` - A number from an or someone's username from an https://osu.ppy.sh/u/ URL. Corresponds to a user's profile.  
`Multiplayer ID` - A number from an https://osu.ppy.sh/mp/ URL. Corresponds to a multiplayer match history.

### <a name="4"></a> 4. osu!api Wiki

osu!api is owned by [Peppy](https://github.com/peppy/) and is documented [here](https://github.com/peppy/osu-api/wiki).