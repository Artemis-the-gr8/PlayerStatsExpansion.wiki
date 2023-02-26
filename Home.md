Welcome to the PlayerStatsExpansion wiki!

&nbsp;

## FAQ

<details>
  <summary>My placeholder just says "Processing..."</summary>
  
>**Solution:**  
>Request the same placeholder a second time shortly afterwards. 

>**Explanation:**  
>PlayerStats-placeholders are designed with the idea in mind that they might be requested very often (once a second, or even once a tick). To ensure that this doesn't cause lag for the server, the PlayerStatsExpansion will only collect the data from all player-files *once*, and dynamically update this stored data for online players. Depending on the server, this initial data collection/calculation might take some time. That is why the expansion doesn't wait for the results, but returns "Processing..." while it continues to calculate in the background. 

</details>

<details>
  <summary>My placeholder just shows "-"</summary>

>**Solution:**  
>This means you are trying to request a top-statistic that does not exist (for example top number 25 when you only have 20 players).

>**Explanation:**  
>If there are 15 players that have jumped on this server, the top-list for "jump" will be 15 lines long. If you request "top:16", you will see "-" until another player starts jumping, at which point that player will appear on number 16 instead of the dash.

</details>

<details>
  <summary>The number in my placeholder is 0 or "-" when it shouldn't be</summary>

>**Solution:**
>Try doing `/statreload` and `/papi reload`

>**Explanation:**
> The number not showing correctly can happen if the cache hasn't properly updated, for example if you change any of PlayerStats' settings without reloading the placeholders afterwards. 
</details>

<details>
  <summary>I get a NoClassDefFoundException in my console</summary>

>**Solution:**    
>Update [PlayerStats](https://www.spigotmc.org/resources/playerstats.102347/) to the latest version.

>**Explanation:**    
>The PlayerStatsExpansion gets its information from PlayerStats, but PlayerStats only comes with an API from version 1.7 onwards. So, if you try to use the expansion with an older version of PlayerStats, it tries to use methods that PlayerStats does not (yet) have - or, more specifically, it tries to use classes from PlayerStats that do not yet exist in this version. 
</details>