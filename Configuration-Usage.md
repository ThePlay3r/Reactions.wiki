# Configuration Usage
###### Here you can find examples of formating stuff in configuration.
<details>
 <summary> Navigation</summary>

**|** [`Reaction`](#reaction) <br>
**|** [`Words`](#words)
</details>

----
### Reaction:
```yaml
reactions
 <reaction>: # You can only change build-in reactions, creating new ones won't do anything.
  enabled: true # Should the plugin use this reaction?
  win-amount: 100 # Amount of money that will be added to winner's Vault balance.
  # Available placeholders in broadcasts:
  #  Start:
  #   %word - Word that should be copied/hide/deciphered. (Only for WORD_ reactions)
  #   %a - First number of equation. (Only in MATH_ reactions)
  #   %b - Second number of equation. (Only in MATH_reactions)
  #  End:
  #   %name - Name of player, who won the reaction.
  #   %prize - Amount of money, the player got.
  #   %answer - Answer for the reaction.
  broadcast: # Broadcast types.
   chat: # Broadcasts that will be send to all players in chat.
    enabled: true # Should we broadcast information in-chat?
    start: # These messages will be displayed on reaction start.
     - "§a§lREACTIONS"
     - "§fReaction just started! Type §e%word §fin chat!"
    end: # These message will be displayed, if player won the reaction.
     - "§a§lREACTIONS"
     - "§e%name §fwon the reaction and got §e%prize$§f!"
     - "§cThe answer was: %answer"
    no-winner: # These messages will be displayed, when time is up and noone won.
     - "§a§lREACTIONS"
     - "§eNoone §fwon."
     - "§cThe answer was: %answer"
   title:
    enabled: false # Should we use broadcast information on screen?
    start:
     <PLJRApi Title>: ...
    end:
     <PLJRApi Title>: ...
    no-winner:
     <PLJRApi Title>: ...
   actionbar:
    enabled: false # Should we use broadcast information in actionbar?
    start:
     <PLJRApi Actionbar>: ...
    end:
     <PLJRApi Actionbar>: ...
    no-winner:
     <PLJRApi Actionbar>: ...
```

----
### Words:
```yaml
words: # List of words, on start of every "WORD_" reaction, one will be randomly selected and used.
 - "word1"
 - "word2"
```   
