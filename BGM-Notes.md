A mostly-unorganized dump of notes about the BGM system.

Priorities:
* /xlbgmset uses priority 3
* Zone music is usually played at priority 11
  * Some zones seem to use priority 10 everywhere
  * The assignment to priority 10 vs 11 seems to change randomly
* Local in-zone overrides are typically at priority 10
  * eg, GC music inside the command center
* GATE music in the gold saucer is at priority 4
* Mount music seems to be at priority 6
* Wedding music seemed to be at priority 0
* Battle music is at zone priority
* Some methods do check another value on the outer object that might correspond to a current max priority - needs investigation

Song IDs:
* Song id 0 is used to clear a priority level, but only when written to songId2
* Song id 1 seems to be a way to temporarily disable bgm during event transitions etc

Timers:
* When enabled, the timer seems to always count up from 0 to 6.0 seconds, at which point the song will be cleared if blockTimer is not set
  * Have never seen this used
  * Unsure if the timer end value can be changed

Misc:
* Furniture orchestrions disable and bypass bgm entirely