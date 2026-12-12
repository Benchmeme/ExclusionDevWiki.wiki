# An explanation of where certain data is stored and why it is stored there


## A player's stats
Deaths » <br>
Variable: `{stats::season1::deaths::%player's uuid%}` <br>
Function: to retrieve it (returns an integer) `getPlayersDeathStats(player)` <br>
Function in code: <br>
```
command /deaths [<player>]:
    trigger:
        set {_player} to arg-1 ? player
        set {_deaths} to getPlayersDeathStats({_player})
        send "&e&lSTATS &7→ <#F54148>%{_player}% &fhas died <#F54148>%{_deaths}% &ftimes"
```


Kills » <br>
Variable: `{stats::season1::kills::%player's uuid%` <br>
Function: (returns an integer) `getPlayersKillsStats(player)` <br>
Function in code: <br>
```
command /kills [<player>]:
    trigger:
        set {_player} to arg-1 ? player
        set {_kills} to getPlayersKillsStats({_player})
        send "&e&lSTATS &7→ <#F54148>%{_player}% &fhas killed <#F54148>%{_deaths}% &fPeople"
```