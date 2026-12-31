# Hue logs: 0.6.62 / 0.6.67 / 0.6.72 (vivo V2408A, Snapdragon 8 Elite, Adreno 830, Android 17)

Same phone, same game (Hue, Steam appid 383270), same settings, three Machlator builds.

| file | version | package | fps | GPU busy | NSTimer (UpdatePlayer) |
|---|---|---|---|---|---|
| machlator_0.6.62_hue_20261230_204244.log | 0.6.62 | com.K1rAQu.Machlator | 105.9 - 114.0 | 12-32 % | ti=0.0010 |
| machlator_0.6.67_hue_20261231_133704.log | 0.6.67 (my build, +AOT/callback diagnostics) | com.K1rAQu.Machlator.mine | 115.4 - 120.8 | 85-89 % | ti=0.0010 |
| machlator_0.6.72_hue_20261231_133506.log | 0.6.72 | com.K1rAQu.Machlator | 59.9 | - | ti=0.0167 |
| machlator_0.6.72_hue_20261231_133942.log | 0.6.72 | com.K1rAQu.Machlator | 60.0 / 58.4 | 27 % | ti=0.0167 |

The 0.6.72 runs are the current pre-release from the store. 0.6.62 is the older store build.
On 0.6.72 Hue's own NSTimer is scheduled at 16.667 ms (ti=0.0167) instead of 1 ms (ti=0.0010),
so the game begins at most 60 frames per second while the GPU is only 27 % busy
(4.4-4.7 ms per frame); display timing is 120 Hz and the game is told 144 Hz.

See K1rAQu/Machlator issue #298.
