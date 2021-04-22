## Flowtuple 3

For more details on the flowtuple3 format, see https://github.com/CAIDA/corsaro3/wiki/Flowtuple-Formats

Module: `pyavro_stardust.flowtuple3`

Reader Class: `AvroFlowtuple3Reader`

Record Class: `AvroFlowtuple3`

### Attributes

Numeric Attribute Enum Type: `Flowtuple3AttributeNum`

String Attribute Enum Type: `Flowtuple3AttributeStr`

| Attribute ID | Dict Key | Type | Notes |
| ------------ | -------- | ---- | ----- |
| ATTR_FT3_TIMESTAMP | `timestamp` | Numeric | Timestamp of the interval this flowtuple was observed in |
| ATTR_FT3_SRC_IP | `src_ip` | Numeric | Source IP address, as a 32 bit integer |
| ATTR_FT3_DST_IP | `dst_ip` | Numeric | Destination IP address, as a 32 bit integer |
| ATTR_FT3_SRC_PORT | `src_port` | Numeric | Source port for TCP/UDP flowtuples, ICMP Type for ICMP flowtuples |
| ATTR_FT3_DST_PORT | `dst_port` | Numeric | Destination port for TCP/UDP flowtuples, ICMP Code for ICMP flowtuples |
| ATTR_FT3_PROTOCOL | `protocol` | Numeric | Transport protocol |
| ATTR_FT3_TTL | `ttl` | Numeric | IP TTL |
| ATTR_FT3_TCP_FLAGS | `tcpflags` | Numeric | Only applies to TCP flows; the 8 bits of TCP flags as an integer (ignores NS flags) |
| ATTR_FT3_IP_LEN | `ip_len` | Numeric | Length of the packet, starting from the IP header |
| ATTR_FT3_SYN_LEN | `tcp_synlen` | Numeric | Size of the TCP header; only applies to TCP SYN flows |
| ATTR_FT3_SYNWIN_LEN | `tcp_synwinlen` | Numeric | Announced receive window; only applies to TCP SYN flows |
| ATTR_FT3_PKT_COUNT | `packets` | Numeric | Number of packets observed matching this flowtuple |
| ATTR_FT3_ISSPOOFED | `is_spoofed` | Numeric | Set to 1 if source address was inferred to be spoofed, 0 otherwise |
| ATTR_FT3_ISMASSCAN | `is_masscan` | Numeric | Set to 1 if the packet was likely created by the masscan tool, 0 otherwise |
| ATTR_FT3_ASN | `asn` | Numeric | ASN that the source IP address corresponded to, according to `prefix2asn` data |
| ATTR_FT3_MAXMIND_CONTINENT | `maxmind_continent` | String | Geo-location of the source IP address, according to Maxmind (continent level) |
| ATTR_FT3_MAXMIND_COUNTRY | `maxmind_country` | String | Geo-location of the source IP address, according to Maxmind (country level) |
| ATTR_FT3_NETACQ_CONTINENT | `netacq_continent` | String | Geo-location of the source IP address, according to Netacuity (continent level) |
| ATTR_FT3_NETACQ_COUNTRY | `netacq_country` | String | Geo-location of the source IP address, according to Netacuity (country level) |


## Flowtuple 4

## RSDOS
