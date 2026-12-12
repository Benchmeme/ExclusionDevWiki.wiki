# An explanation of where certain data is stored and why it is stored there


## A player's stats
Deaths »
Variable `{stats::season1::deaths::%player's uuid%}`
Function to retrieve it (returns an integer) `getPlayersDeathStats(player)`
Function in code:
```
command /deaths [<player>]:
    trigger:
        set {_player} to arg-1 ? player
        set {_deaths} to getPlayersDeathStats({_player})
        send "&e&lSTATS &7→ <#F54148>%{_player}% &fhas died <#F54148>%{_deaths}% &ftimes"
```