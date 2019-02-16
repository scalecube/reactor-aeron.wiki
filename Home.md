Welcome to the reactor-aeron wiki!

2/2019

benchmarks c5.xlarge (local - loop-back)

throughput reactor-netty: 
-----------

```
1024 bytes : 1033123 msgs/sec, 1008.909 MB/sec, totals 90758946 messages 88631 MB payloads
2048 bytes : 898571.9 msgs/sec, 1755.025 MB/sec, totals 81847697 messages 159858 MB payloads
```

throughput reactor-aeron: 
-----------

```
1024 bytes : 1261170 msgs/sec, 1231.611 MB/sec, totals 228660708 messages 223301 MB payloads
2048 bytes : 631396.6 msgs/sec, 1233.196 MB/sec, totals 88939300 messages 173709 MB payloads
```

throughput pure-aeron:
-----------
```
1024 bytes : 1251978 msgs/sec, 1222.634 MB/sec, totals 66758731 messages 65194 MB payloads
2048 bytes : 653333.6 msgs/sec, 1276.042 MB/sec, totals 52524008 messages 102585 MB payloads
```