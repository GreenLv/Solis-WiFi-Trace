This repository releases a dataset of 80 WiFi bandwidth traces collected in November 2023 in Beijing, China.

## Measurement Methodology 

We used iPerf v3.1.3 to measure and record the WiFi link bandwidth. The client and server are located in Beijing and running Ubuntu 18.04. The server command is: ``iperf3 -s -p [SERVER_PORT] -D``, and the client command is: ``iperf3 -c [SERVER_IP] -p [SERVER_PORT] -i 1 -d 200``. The client runs Python scripts to perform each measurement (see ``scripts/``).

## Dataset Statistics

All traces (``traces/``) are collected in static indoor environments, including 4 locations: cafe, campus, office, and restaurant. Each trace lasts 200 seconds, with a granularity of 1 second. Detailed information is shown in the following table and figure (here, the bandwidth indicates the average value of each trace):

| Location   | WiFi Information       | Trace Count | Bandwidth Range (Mbps) | Avg. (Mbps) | Std. (Mbps) |
| ---------- | ---------------------- | ----------- | ---------------------- | ----------- | ----------- |
| cafe       | 5GHz WiFi 4 (802.11n)  | 20          | 7.448~7.867            | 7.812       | 0.099       |
| campus     | 5GHz WiFi 5 (802.11ac) | 20          | 36.709~73.165          | 63.750      | 9.754       |
| office     | 5GHz WiFi 5 (802.11ac) | 20          | 7.282~29.124           | 15.532      | 6.334       |
| restaurant | 5GHz WiFi 6 (802.11ax) | 20          | 9.362~9.807            | 9.567       | 0.133       |

<p align="left">
    <img src="trace_bw_cdf.png" width="40%">
</p>

## Dataset Format

File name format: ``wifi_[location]_[time].txt``

- ``[location]``: ["cafe", "campus", "office", "restr"]
- ``[time]``: start time of a trace (GMT+8); the format in Python is "%y%m%d-%H%M%S"

Trace data format (each line in a trace): ``[Timestamp (s)]\t[Bandwidth (Mbps)]``

## License

The source code, documentation, and research materials, including the traces in `traces/` and the accompanying `trace_bw_cdf.png`, are available under [MITNC-1.0](LICENSE) in this revision. Earlier MIT grants remain in effect: see the [original MIT revision](https://github.com/GreenLv/Solis-WiFi-Trace/tree/1f5ec3b61633cb5679f43ae90327ac48e829001c) and the [previous revision with MIT-licensed data](https://github.com/GreenLv/Solis-WiFi-Trace/tree/a14dd19ba7b78fcfe1f30f43227f77c872e10051). Third-party materials are not relicensed.
