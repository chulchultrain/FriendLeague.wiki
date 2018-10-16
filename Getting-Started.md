# Download the Repo 
Clone the repo 

`git clone git@github.com:chulchultrain/FriendLeague.git`


# Edit the Config File

Within the config file league_conf.py, 
a certain api key string variable needs to be set.
Obtain a personal api key from developer.riotgames.com, and put the key within quotes in the place of None where the config file says api_key=None

# Specific Stats on a certain player example
from the top-level directory, 
`python -m entry.common_stats <summoner_name>`
it will print a few aggregate statistics for a player on their solo queue games.

