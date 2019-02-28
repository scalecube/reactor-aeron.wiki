Welcome to the reactor-aeron wiki!

2/2019

benchmarks c5.xlarge (local - loop-back; zero customizations for OS; N x M notation stands for: N - request numbers, M - msg size)

| latency (microsecs) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 32x32  | 80 | 35 | 15 |
| 128x16 | 240 | 120 | 25 |
| 1x1024  | 27 | 13 | 13 |
| 1x2048  | 28 | 15 | 13 |


| throughput (per second) | reactor-netty | reactor-aeron | pure-aeron |
|:---      | :---          | :---          | :---       |
| 64b | 1.4M | 5M | 13M |
| 128b | 1.4M | 5M | 7M |
| 256b | 1.4M | 4M | 4M |
| 512b | 1.4M | 2.3M | 2.5M |
| 1024b | 1M | 1.2M | 1.2M |
| 2048b | 890K | 620K | 650K |

Throughput:
https://plot.ly/~ronenhamias/15.embed

Latency:
https://plot.ly/~ronenhamias/17.embed