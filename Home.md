Welcome to the osu-apy wiki!

## Table of Contents

<ul type="none">
	<li>1. <a href="#1">Overview</a></li
	<li>2. <a href="#2">Classless Methods</a></li>
	<li>3. <a href="#3">Appendix</li>
	<li><ul type="none">
		<li>3.1. <a href="#3.1">Definitions</a></li>
		<li>3.2. <a href="#3.2">IDs</a></li>
	</ul></li>
	<li>4. <a href="#4">osu-api Wiki</a></li>
</ul>

## <a name="1"></a> 1. Overview

osu-apy is a Python wrapper for the [osu-api](https://github.com/peppy/osu-api/). osu-apy provides methods which allow for interaction with osu-api without the need to create your own calls. You provide the parameters, and osu-apy returns the JSON responses given by osu-api.

osu-apy was written and tested using Python 2.7.8.

## <a name="3"></a> 3. Appendix

This section contains definitions of commonly used terms as well as brief explanations of each of the different types of IDs used in both osu-api and osu-apy.

### <a name="3.1"></a> 3.1. Definitions

`API key` - An alpha-numeric string given to developers to authenticate their identities when using the API. NEVER give this to anyone. When using this code or the API directly, avoid putting your API Key directly in your code.  
`Beatmap set` - A collection of all the difficulties for a particular song.  
`Beatmap` - A single difficulty within a Beatmap Set.  
`MSGQL time format` - YYYY-MM-DD hh:mm:ss

### <a name="3.2"></a> 3.2. IDs

`Beatmap set ID` - A number from an https://osu.ppy.sh/s/ URL. Corresponds to a collection of difficulties for a given song.  
`Beatmap ID` - A 6 digit number from an https://osu.ppy.sh/b/ URL. Corresponds to a single difficulty for a given song.  
`User ID` - A number from an or someone's username from an https://osu.ppy.sh/u/ URL. Corresponds to a user's profile.  
`Multiplayer ID` - A number from an https://osu.ppy.sh/mp/ URL. Corresponds to a multiplayer match history.

### <a name="4"></a> 4. osu-api Wiki

The osu-api is owned by [Peppy](https://github.com/peppy/) and is documented [here](https://github.com/peppy/osu-api/wiki).