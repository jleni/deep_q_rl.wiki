# Breakout (deep\_q\_rl vs deepmind)
I stopped running deep\_q\_rl as the differences were already clear.

Nevertheless, I will keep running Deepmind to completion so there is a full run available for benchmarking purposes.

Deepmind (LUA) - _Running_
---
``` ./run_gpu ```

||SHAs|changes|
|---|---|---|
|dqn|?|+logging<br> cloned from: https://github.com/soumith/deepmind-atari|

[[images/breakout/deepmind-Nature-a.png]]
[[images/breakout/deepmind-Nature-b.png]]
[[images/breakout/deepmind-Nature-c.png]]
<br>

Deep\_q\_rl | verified SHAs - _Running_
---
``` ./run_nature.py ``` Aug24

| |SHAs|changes||
|---|---|---|---|
|deep_q_rl|**_f6e701bd69_**5e82c13ac7bfd8a2db35a439f1535f|clean|
|lasagne  |**_47deb46c3f_**14ccae2e022c3e44ac94e3135e9bc2|clean|
|theano   |**_ccbe857087_**bdb69a6c420a833f11b273577008bb|clean|
|ale      |**_46662abfe9_**89601eed6acd83362924742f04f95f|clean|

[[images/breakout/f6e701bd69/Nature.png]]

Deep\_q\_rl | verified SHAs - _Stopped_
---
``` ./run_nature.py ``` Aug19

| |SHAs|changes||
|---|---|---|---|
|deep_q_rl|**_f62b0b92a2_**29a1fba19e5c5816c48de265d2cd33|clean|
|lasagne  |**_47deb46c3f_**14ccae2e022c3e44ac94e3135e9bc2|clean|
|theano   |**_ccbe857087_**bdb69a6c420a833f11b273577008bb|clean|
|ale      |**_46662abfe9_**89601eed6acd83362924742f04f95f|clean|

[[images/breakout/f62b0b92a2/Nature.png]]

[[PKL epoch 25 |pkl/breakout/f62b0b92a2/network_file_25.pkl]]<br>
[[PKL epoch 40 |pkl/breakout/f62b0b92a2/network_file_40.pkl]]<br>
[[PKL epoch 156 |pkl/breakout/f62b0b92a2/network_file_156.pkl]]<br>
