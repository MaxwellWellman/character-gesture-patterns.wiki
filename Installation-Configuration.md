# Installation

- In RPG Maker VX Ace, open Script Editor and create two new slots above `Main` and below `Materials`.
- Copy the code from **[CGP-Config.rb](<https://github.com/MaxwellWellman/character-gesture-patterns/blob/master/README.md> "")** and **[CGP-Main.rb](<https://github.com/MaxwellWellman/character-gesture-patterns/blob/master/README.md> "")** into the two separate slots. Order of Config in relation to Main doesn't matter.
- The Ambient Changes should now apply to the characters in your game.

# Configuration

To customize the script's behavior, modify values in CGP_Config module like this:

```ruby
# CGP_Config.rb
module CGP_Config

    PREFERENCES = {
        :auto_jump => true,
    }

    COMPLEXIONS = {
        :cicero => {
            :can_jump? => true,
            :move_speed => 5
        }
    }

end
```

You can download the **[Example Project](<https://github.com/MaxwellWellman/character-gesture-patterns/releases> "")** for a real example of all features being used.
