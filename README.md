# Test maps for the fixes

Map sources (Valve 220 format) that reproduce bugs of the server library. They only need textures of `halflife.wad`.
There is one pull request per bug; each one names its map and the result before and after.

The maps start by themselves (`trigger_auto`). On a dedicated server without players set `mp_allowmonsters 1`, otherwise
the monsters of `script3`, `osp_*` and `t_*` are removed.
