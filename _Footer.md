The purpose of this system is to connect the perception subsystem to the UR3 subsystem. By subscribing to the coordinates and letters of each block detected by the perception node the letter sort can take a random and unordered set of letters and unscramble them to spell the longest word possible. The integration node will then organise the characters into an array each with its own position which is the goal pose. This array will then be published to for the UR3 nodes to subscribe to.

Additionally, there is the GUI. This GUI removes much of the automation and allows instead for direct user input to run each step one-by-one. The GUI also features it's own E-Stop which ends the operation of the UR3 if it is already in motion.


| Element | Description |
|--------|-------------|
| `PoseSubsriber.cpp` | Node to subscribe to initial block poses |
| `PosePublisher.cpp` | Node to publish goal block poses |
| `LetterSort.cpp` | Letter sorting program that subscribes to perception node, sorts given letters into longest word possible and publishes to UR3 node |
| `python3 src/main.py` | Launch file which runs the system-wide GUI |

