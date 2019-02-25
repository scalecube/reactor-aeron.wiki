Welcome to the reactor-aeron wiki!

2/2019

benchmarks c5.xlarge (local - loop-back) (zero customizations for OS)

| latency (microsecs) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 1x1024  | 27 | 13 | 13 |
| 1x2048  | 28 | 15 | 13 |
| 32x32  | 80 | 35 | 15 |
| 128x16 | 240 | 120 | 25 |

| throughput (per second) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 1024 bytes | 1M | 1.2M | 1.2M |
| 2048 bytes | 890K | 620K | 650K |

