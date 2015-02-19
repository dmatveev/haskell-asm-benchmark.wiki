# Results

*Dmitry Matveev*

Configuration: ThinkPad x230i (i3-3110, 4GB RAM), Debian 8 amd64, ghc 7.6.3

Branch    | Time  | Time (after Alexander's changes)
----------|-------|----------------------------------
unroll    | 0.34s | 0.33s
master    | 0.37s | 0.36s
mtl       | 0.39s | 0.38s
cps       | 0.39s | 0.36s
contstuff | 0.42s | 0.38s
nomonad   |       | 0.24s