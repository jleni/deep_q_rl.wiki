# Breakout (deep\_q\_rl vs deepmind)
I stopped running deep\_q\_rl as the differences were already clear.

Nevertheless, I will keep running Deepmind to completion so there is a full run available for benchmarking purposes.

Deepmind (LUA) - In Progress
---
``` ./run_gpu ```

||SHAs|changes|
|---|---|---|
|dqn|?|+logging<br> cloned from: https://github.com/soumith/deepmind-atari|

[[images/breakout/deepmind-Nature-a.png]]
[[images/breakout/deepmind-Nature-b.png]]
[[images/breakout/deepmind-Nature-c.png]]
<br>

Deep\_q\_rl | verified SHAs - _Stopped_
---
``` ./run_nature.py ```

| |SHAs|changes||
|---|---|---|---|
|deep_q_rl|**_f6e701bd69_**5e82c13ac7bfd8a2db35a439f1535f|clean|Aug24|
|lasagne  |**_47deb46c3f_**14ccae2e022c3e44ac94e3135e9bc2|clean| |
|theano   |**_ccbe857087_**bdb69a6c420a833f11b273577008bb|clean| |
|ale      |**_46662abfe9_**89601eed6acd83362924742f04f95f|clean| |

[[images/breakout/f6e701bd69/Nature.png]]

Deep\_q\_rl | verified SHAs - _Stopped_
---
``` ./run_nature.py ```

| |SHAs|changes||
|---|---|---|---|
|deep_q_rl|**_f62b0b92a2_**29a1fba19e5c5816c48de265d2cd33|clean|Aug19|
|lasagne  |**_47deb46c3f_**14ccae2e022c3e44ac94e3135e9bc2|clean||
|theano   |**_ccbe857087_**bdb69a6c420a833f11b273577008bb|clean||
|ale      |**_46662abfe9_**89601eed6acd83362924742f04f95f|clean||

[[images/breakout/f62b0b92a2/Nature.png]]

[[PKL epoch 25 |pkl/breakout/f62b0b92a2/network_file_25.pkl]]<br>
[[PKL epoch 40 |pkl/breakout/f62b0b92a2/network_file_40.pkl]]<br>
[[PKL epoch 156 |pkl/breakout/f62b0b92a2/network_file_156.pkl]]<br>

--------

OLD
----

Deep\_q\_rl - _Cancelled_
---
``` ./run_nature.py ```

| |SHAs|changes|
|---|---|---|
|deep\_q\_rl|**_b56bfb2523_**20302f498a5b88ad95b55ad1b73e53|clean|
|others|installed with pip - dep_script.sh|clean|


[[images/breakout-deepqrl-Nature-clean1.png]]

Deep\_q\_rl  + logging - Finished
---
``` ./run_nature.py ```

||SHAs|changes|
|---|---|---|
|deep_q_rl|**_f62b0b92a2_**29a1fba19e5c5816c48de265d2cd33|logging|
|lasagne  |? pip - Aug 06|clean|
|theano   |? conda v0.7 - Aug 06|clean|
|ale      |? latest|clean|

[[images/breakout-deepqrl-Nature-2a.png]]
[[images/breakout-deepqrl-Nature-2b.png]]
[[images/breakout-deepqrl-Nature-2c.png]]
