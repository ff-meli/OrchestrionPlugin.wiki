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
  * The mount music id is always written to songId3, but if the user has mount music disabled, songId2 will be 0 (and it won't play)
* Wedding music seemed to be at priority 0
* Battle music is at zone priority
* Some methods do check another value on the outer object that might correspond to a current max priority - needs investigation
* Often in the cases of zone music overrides (beast tribes, festivals, etc), priorities 10 and 11 will be used, but priority 10 (for the override) will periodically reset songId2 to 0 for a short time.  This doesn't result in a music change for the user (but makes "Now Playing" a mess)

Song IDs:
* Song id 0 is used to clear a priority level, but only when written to songId2
* Song id 1 seems to be a way to temporarily disable bgm during event transitions etc

Timers:
* When enabled, the timer seems to always count up from 0 to 6.0 seconds, at which point the song will be cleared if blockTimer is not set
  * Have never seen this used
  * Unsure if the timer end value can be changed

Misc:
* Furniture orchestrions disable and bypass bgm entirely
* songId is not a set of flags, though its value is unclear
  * Sometimes it is just the actual song id
  * Sometimes it is a seemingly random value, that often differs by song
  * If it is 0, it seems like that priority block is not active, regardless of other songIds
* songId2 seems to be the actual song that is playing... mostly
  * It sometimes changes to 0 briefly before reverting, and this does not trigger an actual music change
* songId3 seems to also be the actual song id, but it doesn't control playback
  * eg, mount music disabled but on a mount, prio 6 will have songId and songId2 == 0, but songId3 will still be the mount music (and not play)