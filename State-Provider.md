Encapsulates the entire game state, including avatars, their code, and the world.
    
### **Used by:** [Turn Manager](turn-manager)

### **Found in file:** `game_state.py`

## **Interface:**
- **get_state_for:** 
    - return a personalized view of the world for a specific avatar
    - it applies a [fog_of_war](fog-of-war) to return that specific view
- **add_avatar:** add a new avatar associated with a worker to the game
- **remove avatar: ** remove a specific avatar 
- **update_environment:** 
    - update the effects attached to the avatars
    - update the world map(i.e. score, pickups, score locations, etc.)
        - see full details in the [World Map](world-map) wiki
- **is_complete:**
    - check a completion via a callback registered at initialization
    - this is how the [Turn Manager](turn-manager) knows to "end" a game

**Note: do not confuse with [Game State](game-state)**