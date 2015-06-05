Welcome to the mpudp wiki!

Features this protocol provides:
* Basic service discovery
* Resistant to killing interfaces
* New interfaces discovery and connection establishment
* Per-connection sliding windows

Proposed roadmap:
* [Setup 1 - just bare bones](setup-1)
* [Setup 2 - good enough](setup-2)
* [Setup 3 - interface discovery & monitor thread hopping](setup-3)
* [Setup 4 - service discovery](setup-4)
* [Setup 5 - dynamic sliding window](setup-5)

Possible exception sources:
 * server side
  - server is dead
  - client is dead
 * client side
  - server is dead
  - client is dead

(investigate sources of timeouts)

Monitor thread interfaces (watchdogs):
 - [to user](user_watchdog)
 - [to workers](worker_watchdog)
 - [to os](link_watchdog)