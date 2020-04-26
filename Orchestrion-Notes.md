Notes about the actual furniture orchestrion and related music.

* The orchestrion always overrides and disables BGM
* Orchestrion music seems to be positional always
  * This works indoors (where there are the furniture objects), but is basically unusable outside
  * There is some kind of position data in the structure, but setting it didn't really help much
    * Unsure if constantly updating it to match the player position could 'fake' non-positional sound
* Forcing the orchestrion system to load BGM tracks (or vice-versa) somewhat works, but was breaking exclusivity in weird ways (ie, sometimes both would play on top of each other)
* The current/new song id is a function parameter and written to the struct, but seems entirely unused.  Instead the actual track path must be redirected