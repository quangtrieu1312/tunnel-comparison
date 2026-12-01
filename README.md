# Raw measurement output

| File | Used by |
|---|---|
| `iperf3/direct_tcp_t1..t5.json` | Table 2(a); baseline for Table 3(a) "% of direct" |
| `iperf3/direct_udp_1000..8000.json` | Table 2(b), one file per offered Mbit/s |
| `iperf3/fwd_tcp_t1..t5.json` | Table 3(a), Mode A |
| `iperf3/sshw_tcp_t1..t5.json` | Table 3(a), Mode B |
| `iperf3/wireguard_tcp_t1..t5.json` | Table 3(a), Mode C |
| `iperf3/sshw_udp_t1..t5.json` | Table 3(b), Mode B |
| `iperf3/wireguard_udp_t1..t5.json` | Table 3(b), Mode C |
| `pcap/fwd_setup.pcap` | Section 4.4, Mode A |
| `pcap/sshw_setup.pcap` | Section 4.4, Mode B |
| `pcap/wg_setup.pcap` | Section 4.4, Mode C |

Mode A = SSH port forward, Mode B = SSH VPN (`ssh -w`), Mode C = WireGuard.
Mode A carries no UDP, so Table 3(b) reports it as n/a and there is no file.
