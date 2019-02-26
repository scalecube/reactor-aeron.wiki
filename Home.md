Welcome to the reactor-aeron wiki!

2/2019

benchmarks c5.xlarge (local - loop-back, zero customizations for OS)

| latency (microsecs) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 32 x 32  | 80 | 35 | 15 |
| 128 x 16 | 240 | 120 | 25 |
| 1 x 1024  | 27 | 13 | 13 |
| 1 x 2048  | 28 | 15 | 13 |


| throughput (per second) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 64 bytes | 1.4M | 5M | 13M |
| 128 bytes | 1.4M | 5M | 7M |
| 256 bytes | 1.4M | 4M | 4M |
| 512 bytes | 1.4M | 2.3M | 2.5M |
| 1024 bytes | 1M | 1.2M | 1.2M |
| 2048 bytes | 890K | 620K | 650K |
