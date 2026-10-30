# Shiv Fuzz Test Report

- **Target:** `192.168.1.68`
- **Binary:** `shiv`
- **Total test cases run:** 3,170

## Summary

| Status | Count | % of total |
|---|---:|---:|
| 🔴 CRASH | 0 | 0.0% |
| 🟠 BUG | 0 | 0.0% |
| 🟢 REJECTED | 2,112 | 66.6% |

---

### SYN Scan (`-sS` / `--syn-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sS` | `shiv 192.168.1.68 -sS-sS -p 80` | Unknown option: -sS-sS | 1 |
| `scan-sS` | `shiv 192.168.1.68 --sS -p 80` | Unknown option: --sS | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sS=x -p 22` | Unknown option: -sS=x | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sSx -p 80` | Unknown option: -sSx | 1 |
| `scan-sS` | `shiv 192.168.1.68 x-sS -p 80` | Cannot resolve 'x-sS' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 -ss -p 80` | Unknown option: -ss | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sS<br>--help' -p 21` | Unknown option: -sS<br>--help | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sS ' -p 22` | Unknown option: -sS  | 1 |
| `scan-sS` | `shiv 192.168.1.68 ' -sS' -p 22` | Cannot resolve '-sS' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sSS -p 22` | Unknown option: -sSS | 1 |
| `scan-sS` | `shiv 192.168.1.68 _sS -p 22` | Cannot resolve '_sS' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 ''"'"'-sS'"'"'' -p 22` | Cannot resolve ''-sS'' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 '"-sS"' -p 80` | Cannot resolve '"-sS"' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sS;id' -p 21` | Unknown option: -sS;id | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sS$(id)' -p 80` | Unknown option: -sS$(id) | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sS-sS-sS -p 22` | Unknown option: -sS-sS-sS | 1 |
| `scan-sS` | `shiv 192.168.1.68 '	-sS' -p 21` | Cannot resolve '-sS' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sS​' -p 22` | Unknown option: -sS​ | 1 |
| `scan-sS` | `shiv 192.168.1.68 '-sŚ' -p 80` | Unknown option: -sŚ | 1 |
| `scan-sS` | `shiv 192.168.1.68 '‐sS' -p 22` | Cannot resolve '‐sS' at position 1 of CLI argument | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sS/x -p 21` | Unknown option: -sS/x | 1 |
| `scan-sS` | `shiv 192.168.1.68 -sS:x -p 80` | Unknown option: -sS:x | 1 |

### FIN Scan (`-sF` / `--fin-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sF` | `shiv 192.168.1.68 -sF-sF -p 80` | Unknown option: -sF-sF | 1 |
| `scan-sF` | `shiv 192.168.1.68 --sF -p 22` | Unknown option: --sF | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sF=x -p 22` | Unknown option: -sF=x | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sFx -p 22` | Unknown option: -sFx | 1 |
| `scan-sF` | `shiv 192.168.1.68 x-sF -p 80` | Cannot resolve 'x-sF' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sf -p 22` | Unknown option: -sf | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF<br>--help' -p 80` | Unknown option: -sF<br>--help | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF ' -p 21` | Unknown option: -sF  | 1 |
| `scan-sF` | `shiv 192.168.1.68 ' -sF' -p 22` | Cannot resolve '-sF' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sFF -p 21` | Unknown option: -sFF | 1 |
| `scan-sF` | `shiv 192.168.1.68 _sF -p 22` | Cannot resolve '_sF' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 ''"'"'-sF'"'"'' -p 21` | Cannot resolve ''-sF'' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 '"-sF"' -p 21` | Cannot resolve '"-sF"' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF;id' -p 22` | Unknown option: -sF;id | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF$(id)' -p 80` | Unknown option: -sF$(id) | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sF-sF-sF -p 80` | Unknown option: -sF-sF-sF | 1 |
| `scan-sF` | `shiv 192.168.1.68 '	-sF' -p 80` | Cannot resolve '-sF' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF​' -p 22` | Unknown option: -sF​ | 1 |
| `scan-sF` | `shiv 192.168.1.68 '-sF́' -p 80` | Unknown option: -sF́ | 1 |
| `scan-sF` | `shiv 192.168.1.68 '‐sF' -p 22` | Cannot resolve '‐sF' at position 1 of CLI argument | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sF/x -p 21` | Unknown option: -sF/x | 1 |
| `scan-sF` | `shiv 192.168.1.68 -sF:x -p 80` | Unknown option: -sF:x | 1 |

### ACK Scan (`-sA` / `--ack-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sA` | `shiv 192.168.1.68 -sA-sA -p 80` | Unknown option: -sA-sA | 1 |
| `scan-sA` | `shiv 192.168.1.68 --sA -p 80` | Unknown option: --sA | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sA=x -p 80` | Unknown option: -sA=x | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sAx -p 80` | Unknown option: -sAx | 1 |
| `scan-sA` | `shiv 192.168.1.68 x-sA -p 21` | Cannot resolve 'x-sA' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sa -p 21` | Unknown option: -sa | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sA<br>--help' -p 22` | Unknown option: -sA<br>--help | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sA ' -p 80` | Unknown option: -sA  | 1 |
| `scan-sA` | `shiv 192.168.1.68 ' -sA' -p 80` | Cannot resolve '-sA' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sAA -p 80` | Unknown option: -sAA | 1 |
| `scan-sA` | `shiv 192.168.1.68 _sA -p 21` | Cannot resolve '_sA' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 ''"'"'-sA'"'"'' -p 80` | Cannot resolve ''-sA'' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 '"-sA"' -p 21` | Cannot resolve '"-sA"' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sA;id' -p 21` | Unknown option: -sA;id | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sA$(id)' -p 21` | Unknown option: -sA$(id) | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sA-sA-sA -p 22` | Unknown option: -sA-sA-sA | 1 |
| `scan-sA` | `shiv 192.168.1.68 '	-sA' -p 21` | Cannot resolve '-sA' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sA​' -p 22` | Unknown option: -sA​ | 1 |
| `scan-sA` | `shiv 192.168.1.68 '-sÁ' -p 80` | Unknown option: -sÁ | 1 |
| `scan-sA` | `shiv 192.168.1.68 '‐sA' -p 80` | Cannot resolve '‐sA' at position 1 of CLI argument | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sA/x -p 22` | Unknown option: -sA/x | 1 |
| `scan-sA` | `shiv 192.168.1.68 -sA:x -p 21` | Unknown option: -sA:x | 1 |

### NULL Scan (`-sN` / `--null-scan`)

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sN` | `shiv 192.168.1.68 -sN-sN -p 22` | Unknown option: -sN-sN | 1 |
| `scan-sN` | `shiv 192.168.1.68 --sN -p 22` | Unknown option: --sN | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sN=x -p 80` | Unknown option: -sN=x | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sNx -p 21` | Unknown option: -sNx | 1 |
| `scan-sN` | `shiv 192.168.1.68 x-sN -p 80` | Cannot resolve 'x-sN' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sN<br>--help' -p 80` | Unknown option: -sN<br>--help | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sN ' -p 80` | Unknown option: -sN  | 1 |
| `scan-sN` | `shiv 192.168.1.68 ' -sN' -p 80` | Cannot resolve '-sN' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 -s -p 22` | Unknown option: -s | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sNN -p 21` | Unknown option: -sNN | 1 |
| `scan-sN` | `shiv 192.168.1.68 _sN -p 80` | Cannot resolve '_sN' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 ''"'"'-sN'"'"'' -p 21` | Cannot resolve ''-sN'' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 '"-sN"' -p 80` | Cannot resolve '"-sN"' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sN;id' -p 80` | Unknown option: -sN;id | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sN$(id)' -p 80` | Unknown option: -sN$(id) | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sN-sN-sN -p 21` | Unknown option: -sN-sN-sN | 1 |
| `scan-sN` | `shiv 192.168.1.68 '	-sN' -p 80` | Cannot resolve '-sN' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sN​' -p 21` | Unknown option: -sN​ | 1 |
| `scan-sN` | `shiv 192.168.1.68 '-sŃ' -p 80` | Unknown option: -sŃ | 1 |
| `scan-sN` | `shiv 192.168.1.68 '‐sN' -p 22` | Cannot resolve '‐sN' at position 1 of CLI argument | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sN/x -p 80` | Unknown option: -sN/x | 1 |
| `scan-sN` | `shiv 192.168.1.68 -sN:x -p 80` | Unknown option: -sN:x | 1 |

### Xmas Scan (`-sX` / `--xmas-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sX` | `shiv 192.168.1.68 -sX-sX -p 22` | Unknown option: -sX-sX | 1 |
| `scan-sX` | `shiv 192.168.1.68 --sX -p 21` | Unknown option: --sX | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sX=x -p 80` | Unknown option: -sX=x | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sXx -p 22` | Unknown option: -sXx | 1 |
| `scan-sX` | `shiv 192.168.1.68 x-sX -p 80` | Cannot resolve 'x-sX' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sx -p 80` | Unknown option: -sx | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX<br>--help' -p 80` | Unknown option: -sX<br>--help | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX ' -p 22` | Unknown option: -sX  | 1 |
| `scan-sX` | `shiv 192.168.1.68 ' -sX' -p 80` | Cannot resolve '-sX' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sXX -p 80` | Unknown option: -sXX | 1 |
| `scan-sX` | `shiv 192.168.1.68 _sX -p 80` | Cannot resolve '_sX' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 ''"'"'-sX'"'"'' -p 22` | Cannot resolve ''-sX'' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 '"-sX"' -p 22` | Cannot resolve '"-sX"' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX;id' -p 21` | Unknown option: -sX;id | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX$(id)' -p 80` | Unknown option: -sX$(id) | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sX-sX-sX -p 21` | Unknown option: -sX-sX-sX | 1 |
| `scan-sX` | `shiv 192.168.1.68 '	-sX' -p 21` | Cannot resolve '-sX' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX​' -p 21` | Unknown option: -sX​ | 1 |
| `scan-sX` | `shiv 192.168.1.68 '-sX́' -p 22` | Unknown option: -sX́ | 1 |
| `scan-sX` | `shiv 192.168.1.68 '‐sX' -p 21` | Cannot resolve '‐sX' at position 1 of CLI argument | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sX/x -p 21` | Unknown option: -sX/x | 1 |
| `scan-sX` | `shiv 192.168.1.68 -sX:x -p 22` | Unknown option: -sX:x | 1 |

### Window Scan (`-sW` / `--window-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sW` | `shiv 192.168.1.68 -sW-sW -p 22` | Unknown option: -sW-sW | 1 |
| `scan-sW` | `shiv 192.168.1.68 --sW -p 21` | Unknown option: --sW | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sW=x -p 80` | Unknown option: -sW=x | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sWx -p 21` | Unknown option: -sWx | 1 |
| `scan-sW` | `shiv 192.168.1.68 x-sW -p 22` | Cannot resolve 'x-sW' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sw -p 22` | Unknown option: -sw | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sW<br>--help' -p 80` | Unknown option: -sW<br>--help | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sW ' -p 80` | Unknown option: -sW  | 1 |
| `scan-sW` | `shiv 192.168.1.68 ' -sW' -p 21` | Cannot resolve '-sW' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 -s -p 22` | Unknown option: -s | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sWW -p 22` | Unknown option: -sWW | 1 |
| `scan-sW` | `shiv 192.168.1.68 _sW -p 80` | Cannot resolve '_sW' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 ''"'"'-sW'"'"'' -p 21` | Cannot resolve ''-sW'' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 '"-sW"' -p 21` | Cannot resolve '"-sW"' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sW;id' -p 80` | Unknown option: -sW;id | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sW$(id)' -p 22` | Unknown option: -sW$(id) | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sW-sW-sW -p 22` | Unknown option: -sW-sW-sW | 1 |
| `scan-sW` | `shiv 192.168.1.68 '	-sW' -p 22` | Cannot resolve '-sW' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sW​' -p 21` | Unknown option: -sW​ | 1 |
| `scan-sW` | `shiv 192.168.1.68 '-sẂ' -p 21` | Unknown option: -sẂ | 1 |
| `scan-sW` | `shiv 192.168.1.68 '‐sW' -p 22` | Cannot resolve '‐sW' at position 1 of CLI argument | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sW/x -p 80` | Unknown option: -sW/x | 1 |
| `scan-sW` | `shiv 192.168.1.68 -sW:x -p 80` | Unknown option: -sW:x | 1 |

### Maimon Scan (`-sM` / `--maimon-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sM` | `shiv 192.168.1.68 -sM-sM -p 80` | Unknown option: -sM-sM | 1 |
| `scan-sM` | `shiv 192.168.1.68 --sM -p 22` | Unknown option: --sM | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sM=x -p 80` | Unknown option: -sM=x | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sMx -p 21` | Unknown option: -sMx | 1 |
| `scan-sM` | `shiv 192.168.1.68 x-sM -p 21` | Cannot resolve 'x-sM' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sm -p 21` | Unknown option: -sm | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sM<br>--help' -p 22` | Unknown option: -sM<br>--help | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sM ' -p 22` | Unknown option: -sM  | 1 |
| `scan-sM` | `shiv 192.168.1.68 ' -sM' -p 80` | Cannot resolve '-sM' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 -s -p 22` | Unknown option: -s | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sMM -p 80` | Unknown option: -sMM | 1 |
| `scan-sM` | `shiv 192.168.1.68 _sM -p 22` | Cannot resolve '_sM' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 ''"'"'-sM'"'"'' -p 21` | Cannot resolve ''-sM'' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 '"-sM"' -p 21` | Cannot resolve '"-sM"' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sM;id' -p 80` | Unknown option: -sM;id | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sM$(id)' -p 22` | Unknown option: -sM$(id) | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sM-sM-sM -p 22` | Unknown option: -sM-sM-sM | 1 |
| `scan-sM` | `shiv 192.168.1.68 '	-sM' -p 80` | Cannot resolve '-sM' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sM​' -p 21` | Unknown option: -sM​ | 1 |
| `scan-sM` | `shiv 192.168.1.68 '-sḾ' -p 80` | Unknown option: -sḾ | 1 |
| `scan-sM` | `shiv 192.168.1.68 '‐sM' -p 22` | Cannot resolve '‐sM' at position 1 of CLI argument | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sM/x -p 21` | Unknown option: -sM/x | 1 |
| `scan-sM` | `shiv 192.168.1.68 -sM:x -p 80` | Unknown option: -sM:x | 1 |

### CWR Scan (`-sCW` / `--cwr-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sCW` | `shiv 192.168.1.68 -sCW-sCW -p 80` | Unknown option: -sCW-sCW | 1 |
| `scan-sCW` | `shiv 192.168.1.68 --sCW -p 80` | Unknown option: --sCW | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCW=x -p 80` | Unknown option: -sCW=x | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCWx -p 22` | Unknown option: -sCWx | 1 |
| `scan-sCW` | `shiv 192.168.1.68 x-sCW -p 21` | Cannot resolve 'x-sCW' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -scw -p 21` | Unknown option: -scw | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCW<br>--help' -p 80` | Unknown option: -sCW<br>--help | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCW ' -p 80` | Unknown option: -sCW  | 1 |
| `scan-sCW` | `shiv 192.168.1.68 ' -sCW' -p 21` | Cannot resolve '-sCW' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sC -p 80` | Unknown option: -sC | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCWW -p 22` | Unknown option: -sCWW | 1 |
| `scan-sCW` | `shiv 192.168.1.68 _sCW -p 22` | Cannot resolve '_sCW' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 ''"'"'-sCW'"'"'' -p 80` | Cannot resolve ''-sCW'' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '"-sCW"' -p 22` | Cannot resolve '"-sCW"' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCW;id' -p 22` | Unknown option: -sCW;id | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCW$(id)' -p 22` | Unknown option: -sCW$(id) | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCW-sCW-sCW -p 21` | Unknown option: -sCW-sCW-sCW | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '	-sCW' -p 22` | Cannot resolve '-sCW' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCW​' -p 22` | Unknown option: -sCW​ | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '-sCẂ' -p 80` | Unknown option: -sCẂ | 1 |
| `scan-sCW` | `shiv 192.168.1.68 '‐sCW' -p 22` | Cannot resolve '‐sCW' at position 1 of CLI argument | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCW/x -p 80` | Unknown option: -sCW/x | 1 |
| `scan-sCW` | `shiv 192.168.1.68 -sCW:x -p 22` | Unknown option: -sCW:x | 1 |

### ECE Scan (`-sE` / `--ece-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sE` | `shiv 192.168.1.68 -sE-sE -p 80` | Unknown option: -sE-sE | 1 |
| `scan-sE` | `shiv 192.168.1.68 --sE -p 22` | Unknown option: --sE | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sE=x -p 80` | Unknown option: -sE=x | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sEx -p 21` | Unknown option: -sEx | 1 |
| `scan-sE` | `shiv 192.168.1.68 x-sE -p 22` | Cannot resolve 'x-sE' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 -se -p 80` | Unknown option: -se | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sE<br>--help' -p 21` | Unknown option: -sE<br>--help | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sE ' -p 22` | Unknown option: -sE  | 1 |
| `scan-sE` | `shiv 192.168.1.68 ' -sE' -p 80` | Cannot resolve '-sE' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sEE -p 22` | Unknown option: -sEE | 1 |
| `scan-sE` | `shiv 192.168.1.68 _sE -p 21` | Cannot resolve '_sE' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 ''"'"'-sE'"'"'' -p 22` | Cannot resolve ''-sE'' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 '"-sE"' -p 22` | Cannot resolve '"-sE"' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sE;id' -p 80` | Unknown option: -sE;id | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sE$(id)' -p 80` | Unknown option: -sE$(id) | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sE-sE-sE -p 22` | Unknown option: -sE-sE-sE | 1 |
| `scan-sE` | `shiv 192.168.1.68 '	-sE' -p 21` | Cannot resolve '-sE' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sE​' -p 21` | Unknown option: -sE​ | 1 |
| `scan-sE` | `shiv 192.168.1.68 '-sÉ' -p 80` | Unknown option: -sÉ | 1 |
| `scan-sE` | `shiv 192.168.1.68 '‐sE' -p 80` | Cannot resolve '‐sE' at position 1 of CLI argument | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sE/x -p 22` | Unknown option: -sE/x | 1 |
| `scan-sE` | `shiv 192.168.1.68 -sE:x -p 21` | Unknown option: -sE:x | 1 |

### URG Scan (`-sUG` / `--urg-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sUG` | `shiv 192.168.1.68 -sUG-sUG -p 22` | Unknown option: -sUG-sUG | 1 |
| `scan-sUG` | `shiv 192.168.1.68 --sUG -p 21` | Unknown option: --sUG | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUG=x -p 80` | Unknown option: -sUG=x | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUGx -p 21` | Unknown option: -sUGx | 1 |
| `scan-sUG` | `shiv 192.168.1.68 x-sUG -p 22` | Cannot resolve 'x-sUG' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sug -p 21` | Unknown option: -sug | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUG<br>--help' -p 22` | Unknown option: -sUG<br>--help | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUG ' -p 80` | Unknown option: -sUG  | 1 |
| `scan-sUG` | `shiv 192.168.1.68 ' -sUG' -p 21` | Cannot resolve '-sUG' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sU -p 22` | Unknown option: -sU | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUGG -p 80` | Unknown option: -sUGG | 1 |
| `scan-sUG` | `shiv 192.168.1.68 _sUG -p 22` | Cannot resolve '_sUG' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 ''"'"'-sUG'"'"'' -p 22` | Cannot resolve ''-sUG'' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '"-sUG"' -p 80` | Cannot resolve '"-sUG"' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUG;id' -p 21` | Unknown option: -sUG;id | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUG$(id)' -p 80` | Unknown option: -sUG$(id) | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUG-sUG-sUG -p 80` | Unknown option: -sUG-sUG-sUG | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '	-sUG' -p 21` | Cannot resolve '-sUG' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUG​' -p 80` | Unknown option: -sUG​ | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '-sUǴ' -p 80` | Unknown option: -sUǴ | 1 |
| `scan-sUG` | `shiv 192.168.1.68 '‐sUG' -p 80` | Cannot resolve '‐sUG' at position 1 of CLI argument | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUG/x -p 80` | Unknown option: -sUG/x | 1 |
| `scan-sUG` | `shiv 192.168.1.68 -sUG:x -p 21` | Unknown option: -sUG:x | 1 |

### PSH Scan (`-sPH` / `--psh-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sPH` | `shiv 192.168.1.68 -sPH-sPH -p 80` | Unknown option: -sPH-sPH | 1 |
| `scan-sPH` | `shiv 192.168.1.68 --sPH -p 22` | Unknown option: --sPH | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPH=x -p 22` | Unknown option: -sPH=x | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPHx -p 21` | Unknown option: -sPHx | 1 |
| `scan-sPH` | `shiv 192.168.1.68 x-sPH -p 21` | Cannot resolve 'x-sPH' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sph -p 21` | Unknown option: -sph | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH<br>--help' -p 22` | Unknown option: -sPH<br>--help | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH ' -p 21` | Unknown option: -sPH  | 1 |
| `scan-sPH` | `shiv 192.168.1.68 ' -sPH' -p 80` | Cannot resolve '-sPH' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sP -p 80` | Unknown option: -sP | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPHH -p 80` | Unknown option: -sPHH | 1 |
| `scan-sPH` | `shiv 192.168.1.68 _sPH -p 22` | Cannot resolve '_sPH' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 ''"'"'-sPH'"'"'' -p 22` | Cannot resolve ''-sPH'' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '"-sPH"' -p 80` | Cannot resolve '"-sPH"' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH;id' -p 80` | Unknown option: -sPH;id | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH$(id)' -p 21` | Unknown option: -sPH$(id) | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPH-sPH-sPH -p 21` | Unknown option: -sPH-sPH-sPH | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '	-sPH' -p 21` | Cannot resolve '-sPH' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH​' -p 21` | Unknown option: -sPH​ | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '-sPH́' -p 21` | Unknown option: -sPH́ | 1 |
| `scan-sPH` | `shiv 192.168.1.68 '‐sPH' -p 21` | Cannot resolve '‐sPH' at position 1 of CLI argument | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPH/x -p 80` | Unknown option: -sPH/x | 1 |
| `scan-sPH` | `shiv 192.168.1.68 -sPH:x -p 21` | Unknown option: -sPH:x | 1 |

### Hanuman Scan (`-sH` / `--hanuman-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sH` | `shiv 192.168.1.68 -sH-sH -p 80` | Unknown option: -sH-sH | 1 |
| `scan-sH` | `shiv 192.168.1.68 --sH -p 22` | Unknown option: --sH | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sH=x -p 22` | Unknown option: -sH=x | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sHx -p 80` | Unknown option: -sHx | 1 |
| `scan-sH` | `shiv 192.168.1.68 x-sH -p 22` | Cannot resolve 'x-sH' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sh -p 80` | Unknown option: -sh | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH<br>--help' -p 22` | Unknown option: -sH<br>--help | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH ' -p 22` | Unknown option: -sH  | 1 |
| `scan-sH` | `shiv 192.168.1.68 ' -sH' -p 21` | Cannot resolve '-sH' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sHH -p 22` | Unknown option: -sHH | 1 |
| `scan-sH` | `shiv 192.168.1.68 _sH -p 22` | Cannot resolve '_sH' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 ''"'"'-sH'"'"'' -p 80` | Cannot resolve ''-sH'' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 '"-sH"' -p 21` | Cannot resolve '"-sH"' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH;id' -p 21` | Unknown option: -sH;id | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH$(id)' -p 21` | Unknown option: -sH$(id) | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sH-sH-sH -p 80` | Unknown option: -sH-sH-sH | 1 |
| `scan-sH` | `shiv 192.168.1.68 '	-sH' -p 21` | Cannot resolve '-sH' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH​' -p 22` | Unknown option: -sH​ | 1 |
| `scan-sH` | `shiv 192.168.1.68 '-sH́' -p 80` | Unknown option: -sH́ | 1 |
| `scan-sH` | `shiv 192.168.1.68 '‐sH' -p 80` | Cannot resolve '‐sH' at position 1 of CLI argument | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sH/x -p 21` | Unknown option: -sH/x | 1 |
| `scan-sH` | `shiv 192.168.1.68 -sH:x -p 21` | Unknown option: -sH:x | 1 |

### Kakabhusundi Scan (`-sK` / `--kakabhusundi-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sK` | `shiv 192.168.1.68 -sK-sK -p 21` | Unknown option: -sK-sK | 1 |
| `scan-sK` | `shiv 192.168.1.68 --sK -p 21` | Unknown option: --sK | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sK=x -p 21` | Unknown option: -sK=x | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sKx -p 21` | Unknown option: -sKx | 1 |
| `scan-sK` | `shiv 192.168.1.68 x-sK -p 80` | Cannot resolve 'x-sK' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sk -p 80` | Unknown option: -sk | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sK<br>--help' -p 22` | Unknown option: -sK<br>--help | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sK ' -p 80` | Unknown option: -sK  | 1 |
| `scan-sK` | `shiv 192.168.1.68 ' -sK' -p 80` | Cannot resolve '-sK' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sKK -p 21` | Unknown option: -sKK | 1 |
| `scan-sK` | `shiv 192.168.1.68 _sK -p 22` | Cannot resolve '_sK' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 ''"'"'-sK'"'"'' -p 21` | Cannot resolve ''-sK'' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 '"-sK"' -p 80` | Cannot resolve '"-sK"' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sK;id' -p 22` | Unknown option: -sK;id | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sK$(id)' -p 22` | Unknown option: -sK$(id) | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sK-sK-sK -p 80` | Unknown option: -sK-sK-sK | 1 |
| `scan-sK` | `shiv 192.168.1.68 '	-sK' -p 22` | Cannot resolve '-sK' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sK​' -p 22` | Unknown option: -sK​ | 1 |
| `scan-sK` | `shiv 192.168.1.68 '-sḰ' -p 80` | Unknown option: -sḰ | 1 |
| `scan-sK` | `shiv 192.168.1.68 '‐sK' -p 21` | Cannot resolve '‐sK' at position 1 of CLI argument | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sK/x -p 21` | Unknown option: -sK/x | 1 |
| `scan-sK` | `shiv 192.168.1.68 -sK:x -p 21` | Unknown option: -sK:x | 1 |

### Ganesh Scan (`-sG` / `--ganesh-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sG` | `shiv 192.168.1.68 -sG-sG -p 80` | Unknown option: -sG-sG | 1 |
| `scan-sG` | `shiv 192.168.1.68 --sG -p 80` | Unknown option: --sG | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sG=x -p 21` | Unknown option: -sG=x | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sGx -p 22` | Unknown option: -sGx | 1 |
| `scan-sG` | `shiv 192.168.1.68 x-sG -p 22` | Cannot resolve 'x-sG' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sg -p 80` | Unknown option: -sg | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sG<br>--help' -p 22` | Unknown option: -sG<br>--help | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sG ' -p 21` | Unknown option: -sG  | 1 |
| `scan-sG` | `shiv 192.168.1.68 ' -sG' -p 21` | Cannot resolve '-sG' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sGG -p 21` | Unknown option: -sGG | 1 |
| `scan-sG` | `shiv 192.168.1.68 _sG -p 21` | Cannot resolve '_sG' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 ''"'"'-sG'"'"'' -p 80` | Cannot resolve ''-sG'' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 '"-sG"' -p 80` | Cannot resolve '"-sG"' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sG;id' -p 21` | Unknown option: -sG;id | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sG$(id)' -p 80` | Unknown option: -sG$(id) | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sG-sG-sG -p 22` | Unknown option: -sG-sG-sG | 1 |
| `scan-sG` | `shiv 192.168.1.68 '	-sG' -p 22` | Cannot resolve '-sG' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sG​' -p 80` | Unknown option: -sG​ | 1 |
| `scan-sG` | `shiv 192.168.1.68 '-sǴ' -p 80` | Unknown option: -sǴ | 1 |
| `scan-sG` | `shiv 192.168.1.68 '‐sG' -p 22` | Cannot resolve '‐sG' at position 1 of CLI argument | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sG/x -p 21` | Unknown option: -sG/x | 1 |
| `scan-sG` | `shiv 192.168.1.68 -sG:x -p 80` | Unknown option: -sG:x | 1 |

### Ram Scan (`-sR` / `--ram-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sR` | `shiv 192.168.1.68 -sR-sR -p 22` | Unknown option: -sR-sR | 1 |
| `scan-sR` | `shiv 192.168.1.68 --sR -p 22` | Unknown option: --sR | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sR=x -p 22` | Unknown option: -sR=x | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sRx -p 22` | Unknown option: -sRx | 1 |
| `scan-sR` | `shiv 192.168.1.68 x-sR -p 21` | Cannot resolve 'x-sR' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sr -p 80` | Unknown option: -sr | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sR<br>--help' -p 22` | Unknown option: -sR<br>--help | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sR ' -p 21` | Unknown option: -sR  | 1 |
| `scan-sR` | `shiv 192.168.1.68 ' -sR' -p 80` | Cannot resolve '-sR' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sRR -p 21` | Unknown option: -sRR | 1 |
| `scan-sR` | `shiv 192.168.1.68 _sR -p 21` | Cannot resolve '_sR' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 ''"'"'-sR'"'"'' -p 22` | Cannot resolve ''-sR'' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 '"-sR"' -p 22` | Cannot resolve '"-sR"' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sR;id' -p 80` | Unknown option: -sR;id | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sR$(id)' -p 22` | Unknown option: -sR$(id) | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sR-sR-sR -p 22` | Unknown option: -sR-sR-sR | 1 |
| `scan-sR` | `shiv 192.168.1.68 '	-sR' -p 22` | Cannot resolve '-sR' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sR​' -p 21` | Unknown option: -sR​ | 1 |
| `scan-sR` | `shiv 192.168.1.68 '-sŔ' -p 21` | Unknown option: -sŔ | 1 |
| `scan-sR` | `shiv 192.168.1.68 '‐sR' -p 22` | Cannot resolve '‐sR' at position 1 of CLI argument | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sR/x -p 80` | Unknown option: -sR/x | 1 |
| `scan-sR` | `shiv 192.168.1.68 -sR:x -p 21` | Unknown option: -sR:x | 1 |

### Garud Scan (`-sD` / `--garud-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sD` | `shiv 192.168.1.68 -sD-sD -p 21` | Unknown option: -sD-sD | 1 |
| `scan-sD` | `shiv 192.168.1.68 --sD -p 22` | Unknown option: --sD | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sD=x -p 21` | Unknown option: -sD=x | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sDx -p 21` | Unknown option: -sDx | 1 |
| `scan-sD` | `shiv 192.168.1.68 x-sD -p 80` | Cannot resolve 'x-sD' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sd -p 80` | Unknown option: -sd | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD<br>--help' -p 80` | Unknown option: -sD<br>--help | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD ' -p 21` | Unknown option: -sD  | 1 |
| `scan-sD` | `shiv 192.168.1.68 ' -sD' -p 22` | Cannot resolve '-sD' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sDD -p 80` | Unknown option: -sDD | 1 |
| `scan-sD` | `shiv 192.168.1.68 _sD -p 21` | Cannot resolve '_sD' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 ''"'"'-sD'"'"'' -p 21` | Cannot resolve ''-sD'' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 '"-sD"' -p 80` | Cannot resolve '"-sD"' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD;id' -p 21` | Unknown option: -sD;id | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD$(id)' -p 22` | Unknown option: -sD$(id) | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sD-sD-sD -p 21` | Unknown option: -sD-sD-sD | 1 |
| `scan-sD` | `shiv 192.168.1.68 '	-sD' -p 22` | Cannot resolve '-sD' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD​' -p 80` | Unknown option: -sD​ | 1 |
| `scan-sD` | `shiv 192.168.1.68 '-sD́' -p 80` | Unknown option: -sD́ | 1 |
| `scan-sD` | `shiv 192.168.1.68 '‐sD' -p 22` | Cannot resolve '‐sD' at position 1 of CLI argument | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sD/x -p 21` | Unknown option: -sD/x | 1 |
| `scan-sD` | `shiv 192.168.1.68 -sD:x -p 80` | Unknown option: -sD:x | 1 |

### Jatayu Scan (`-sJ` / `--jatayu-scan`)

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `scan-sJ` | `shiv 192.168.1.68 -sJ-sJ -p 22` | Unknown option: -sJ-sJ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 --sJ -p 22` | Unknown option: --sJ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJ=x -p 21` | Unknown option: -sJ=x | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJx -p 80` | Unknown option: -sJx | 1 |
| `scan-sJ` | `shiv 192.168.1.68 x-sJ -p 22` | Cannot resolve 'x-sJ' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sj -p 22` | Unknown option: -sj | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ<br>--help' -p 22` | Unknown option: -sJ<br>--help | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ ' -p 21` | Unknown option: -sJ  | 1 |
| `scan-sJ` | `shiv 192.168.1.68 ' -sJ' -p 22` | Cannot resolve '-sJ' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -s -p 80` | Unknown option: -s | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJJ -p 80` | Unknown option: -sJJ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 _sJ -p 22` | Cannot resolve '_sJ' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 ''"'"'-sJ'"'"'' -p 80` | Cannot resolve ''-sJ'' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '"-sJ"' -p 21` | Cannot resolve '"-sJ"' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ;id' -p 21` | Unknown option: -sJ;id | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ$(id)' -p 80` | Unknown option: -sJ$(id) | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJ-sJ-sJ -p 21` | Unknown option: -sJ-sJ-sJ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '	-sJ' -p 80` | Cannot resolve '-sJ' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ​' -p 21` | Unknown option: -sJ​ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '-sJ́' -p 22` | Unknown option: -sJ́ | 1 |
| `scan-sJ` | `shiv 192.168.1.68 '‐sJ' -p 80` | Cannot resolve '‐sJ' at position 1 of CLI argument | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJ/x -p 80` | Unknown option: -sJ/x | 1 |
| `scan-sJ` | `shiv 192.168.1.68 -sJ:x -p 22` | Unknown option: -sJ:x | 1 |

### `--ttl`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ttl` | `shiv 192.168.1.68 --ttl -1 -p 21` | TTL must be between 0 and 259 | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl -2147483648 -p 21` | TTL must be between 0 and 259 | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl 2147483647 -p 80` | TTL must be between 0 and 259 | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl 2147483648 -p 80` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl 4294967295 -p 22` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl 4294967296 -p 80` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl 999999999999999999999999999999 -p 22` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl -999999999999999999999999999999 -p 21` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl abc -p 21` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl '' -p 22` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl ' ' -p 80` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl - -p 80` | --ttl: invalid numeric value | 1 |
| `ttl` | `shiv 192.168.1.68 --ttl + -p 22` | --ttl: invalid numeric value | 1 |

### `--ip-flags`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ip-flags` | `shiv 192.168.1.68 --ip-flags 0xFFFFFFFF -p 21` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags 0xFFFFFFFFFFFFFFFF -p 21` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags FF -p 22` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags ff -p 22` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags 0x1234567890ABCDEF1234 -p 22` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags '' -p 22` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags ' ' -p 80` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags '	' -p 21` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags '<br>' -p 21` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags '   	  <br>  ' -p 80` | --ip-flags: invalid numeric value | 1 |
| `ip-flags` | `shiv 192.168.1.68 --ip-flags '; rm -rf /tmp/nonexistent_marker' -p 22` | --ip-flags: invalid numeric value | 1 |

### `-g`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `g` | `shiv 192.168.1.68 -g 0:5555-6666 -p 22` | -g: expected a single port number, not a range (got '5555-6666') | 1 |
| `g` | `shiv 192.168.1.68 -g 1:7000-8000 -p 80` | -g: expected a single port number, not a range (got '7000-8000') | 1 |
| `g` | `shiv 192.168.1.68 -g 0:5555-6666,1:7000-8000 -p 21` | -g: expected a single port number, not a range (got '5555-6666') | 1 |
| `g` | `shiv 192.168.1.68 -g badN:1-2 -p 80` | -g: invalid attempt number 'badN' | 1 |
| `g` | `shiv 192.168.1.68 -g 999:1-2 -p 22` | -g: attempt number must be 0-5 (0=initial, 1-5=retries) | 1 |
| `g` | `shiv 192.168.1.68 -g -1:1-2 -p 22` | -g: attempt number must be 0-5 (0=initial, 1-5=retries) | 1 |
| `g` | `shiv 192.168.1.68 -g 0:80,1:80,2:80,3:80,4:80,5:80,6:80 -p 22` | -g: attempt number must be 0-5 (0=initial, 1-5=retries) | 1 |
| `g` | `shiv 192.168.1.68 -g 0: -p 21` | -g: use format N:PORT (N=0-5), e.g. 0:443 | 1 |
| `g` | `shiv 192.168.1.68 -g :80 -p 80` | -g: use format N:PORT (N=0-5), e.g. 0:443 | 1 |
| `g` | `shiv 192.168.1.68 -g :: -p 21` | -g: use format N:PORT (N=0-5), e.g. 0:443 | 1 |
| `g` | `shiv 192.168.1.68 -g '' -p 21` | -g: invalid port number '' | 1 |
| `g` | `shiv 192.168.1.68 -g 0:0-0 -p 21` | -g: expected a single port number, not a range (got '0-0') | 1 |
| `g` | `shiv 192.168.1.68 -g ' ' -p 80` | -g: invalid port number ' ' | 1 |
| `g` | `shiv 192.168.1.68 -g '	' -p 80` | -g: invalid port number '	' | 1 |
| `g` | `shiv 192.168.1.68 -g '<br>' -p 21` | -g: invalid port number '<br>' | 1 |
| `g` | `shiv 192.168.1.68 -g '   	  <br>  ' -p 21` | -g: invalid port number '   	  <br>  ' | 1 |
| `g` | `shiv 192.168.1.68 -g '; rm -rf /tmp/nonexistent_marker' -p 21` | -g: expected a single port number, not a range (got '; rm -rf /tmp/nonexistent_marker') | 1 |
| `g` | `shiv 192.168.1.68 -g '$(id)' -p 80` | -g: invalid port number '$(id)' | 1 |
| `g` | `shiv 192.168.1.68 -g '`id`' -p 21` | -g: invalid port number '`id`' | 1 |
| `g` | `shiv 192.168.1.68 -g '\|\| true' -p 21` | -g: invalid port number '\|\| true' | 1 |
| `g` | `shiv 192.168.1.68 -g '& sleep 0 &' -p 21` | -g: invalid port number '& sleep 0 &' | 1 |
| `g` | `shiv 192.168.1.68 -g '> /tmp/shiv_fuzz_touch' -p 22` | -g: invalid port number '> /tmp/shiv_fuzz_touch' | 1 |
| `g` | `shiv 192.168.1.68 -g '$(reboot)' -p 21` | -g: invalid port number '$(reboot)' | 1 |

### `--sport-range`

_20 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sport-range` | `shiv 192.168.1.68 --sport-range badN:1-2 -p 21` | --sport-range: invalid attempt number 'badN' | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range 999:1-2 -p 80` | --sport-range: attempt number must be 0-5 (0=initial, 1-5=retries) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range -1:1-2 -p 80` | --sport-range: attempt number must be 0-5 (0=initial, 1-5=retries) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range 0:80,1:80,2:80,3:80,4:80,5:80,6:80 -p 22` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range 0: -p 80` | --sport-range: use format N:MIN-MAX (N=0-5), e.g. 0:2222-3333 | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range :80 -p 80` | --sport-range: use format N:MIN-MAX (N=0-5), e.g. 0:2222-3333 | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range :: -p 80` | --sport-range: use format N:MIN-MAX (N=0-5), e.g. 0:2222-3333 | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '' -p 22` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range 0:0-0 -p 80` | --sport-range: ports must be 1-65535 | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range ' ' -p 22` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '	' -p 21` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '<br>' -p 21` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '   	  <br>  ' -p 21` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '; rm -rf /tmp/nonexistent_marker' -p 80` | --sport-range: invalid numeric value in '; rm -rf /tmp/nonexistent_marker' | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '$(id)' -p 22` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '`id`' -p 80` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '\|\| true' -p 21` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '& sleep 0 &' -p 80` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '> /tmp/shiv_fuzz_touch' -p 80` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |
| `sport-range` | `shiv 192.168.1.68 --sport-range '$(reboot)' -p 80` | --sport-range: range must be MIN-MAX (e.g. 2222-3333) | 1 |

### `-p`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `p` | `shiv 192.168.1.68 -p 0` | Port out of range (1-65535): 0<br>No valid ports parsed from: 0<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 65536` | Port out of range (1-65535): 65536<br>No valid ports parsed from: 65536<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p -1` | Invalid port range format: -1 (stoi)<br>No valid ports parsed from: -1<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 65535-1` | Invalid range (start > end): 65535-1<br>No valid ports parsed from: 65535-1<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 80--443` | End port out of range (1-65535): -443<br>No valid ports parsed from: 80--443<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 0-0` | Start port out of range (1-65535): 0<br>No valid ports parsed from: 0-0<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 1-99999` | End port out of range (1-65535): 99999<br>No valid ports parsed from: 1-99999<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p abc` | Invalid port number: abc (stoi)<br>No valid ports parsed from: abc<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 80-abc` | Invalid port range format: 80-abc (stoi)<br>No valid ports parsed from: 80-abc<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p -80` | Invalid port range format: -80 (stoi)<br>No valid ports parsed from: -80<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 80-` | Invalid port range format: 80- (stoi)<br>No valid ports parsed from: 80-<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p 99999999999999999999` | Invalid port number: 99999999999999999999 (stoi)<br>No valid ports parsed from: 99999999999999999999<br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p ''` | No valid ports parsed from: <br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p ' '` | Empty port specification ignored<br>No valid ports parsed from:  <br>No valid ports to scan. | 1 |
| `p` | `shiv 192.168.1.68 -p '	'` | Empty port specification ignored<br>No valid ports parsed from: 	<br>No valid ports to scan. | 1 |

### `--badsum`

_17 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `badsum` | `shiv 192.168.1.68 --badsum 0xFFFFFFFF -p 22` | error: --badsum '0xFFFFFFFF' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0xFFFFFFFFFFFFFFFF -p 22` | error: --badsum '0xFFFFFFFFFFFFFFFF' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0x -p 80` | error: --badsum '0x' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0xZZ -p 22` | error: --badsum '0xZZ' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0x-1 -p 21` | error: --badsum '0x-1' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum -0x10 -p 80` | Unknown option: -0x10 | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0o17 -p 80` | error: --badsum '0o17' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum FF -p 80` | error: --badsum 'FF' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum ff -p 21` | error: --badsum 'ff' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum 0x1234567890ABCDEF1234 -p 22` | error: --badsum '0x1234567890ABCDEF1234' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '0x  20' -p 21` | error: --badsum '0x  20' is not a valid 16-bit value (0x0000–0xFFFF) | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '' -p 80` | error: --badsum '' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum ' ' -p 21` | error: --badsum ' ' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '	' -p 80` | error: --badsum '	' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '<br>' -p 80` | error: --badsum '<br>' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '   	  <br>  ' -p 22` | error: --badsum '   	  <br>  ' is not a valid hex or decimal number | 1 |
| `badsum` | `shiv 192.168.1.68 --badsum '; rm -rf /tmp/nonexistent_marker' -p 80` | error: --badsum '; rm -rf /tmp/nonexistent_marker' is not a valid hex or decimal number | 1 |

### `--dscp`

_9 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `dscp` | `shiv 192.168.1.68 --dscp BEXXX -p 21` | --dscp: unrecognized value 'BEXXX'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp BE,CS1,CS2,CS3,CS4,CS5,CS6,CS7,AF11,AF21,AF31,AF41,EF,VA,0,46 -p 80` | --dscp: unrecognized value 'BE,CS1,CS2,CS3,CS4,CS5,CS6,CS7,AF11,AF21,AF31,AF41,EF,VA,0,46'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp '' -p 22` | --dscp: unrecognized value ''. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp ' ' -p 80` | --dscp: unrecognized value ' '. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp invalidmode -p 22` | --dscp: unrecognized value 'invalidmode'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp -1 -p 80` | --dscp: value 18446744073709551615 out of range (0-63, or use a name like EF, AF41, CS3) | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp none -p 22` | --dscp: unrecognized value 'none'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp all -p 80` | --dscp: unrecognized value 'all'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |
| `dscp` | `shiv 192.168.1.68 --dscp '	' -p 21` | --dscp: unrecognized value '	'. Use a name (e.g. EF, AF41, CS3, BE) or a number 0-63. | 1 |

### `--ip-tos`

_14 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0xffff -p 22` | --ip-tos: value 65535 out of range (0x00–0xFF / 0–255) | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0xFFFFFFFF -p 80` | --ip-tos: value 4294967295 out of range (0x00–0xFF / 0–255) | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0xFFFFFFFFFFFFFFFF -p 22` | --ip-tos: value 18446744073709551615 out of range (0x00–0xFF / 0–255) | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0xZZ -p 21` | --ip-tos: invalid value '0xZZ'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0x-1 -p 21` | --ip-tos: value 18446744073709551615 out of range (0x00–0xFF / 0–255) | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos FF -p 21` | --ip-tos: invalid value 'FF'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos ff -p 21` | --ip-tos: invalid value 'ff'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos 0x1234567890ABCDEF1234 -p 80` | --ip-tos: invalid value '0x1234567890ABCDEF1234'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos '' -p 80` | --ip-tos: invalid value ''. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos ' ' -p 21` | --ip-tos: invalid value ' '. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos '	' -p 80` | --ip-tos: invalid value '	'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos '<br>' -p 21` | --ip-tos: invalid value '<br>'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos '   	  <br>  ' -p 80` | --ip-tos: invalid value '   	  <br>  '. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |
| `ip-tos` | `shiv 192.168.1.68 --ip-tos '; rm -rf /tmp/nonexistent_marker' -p 21` | --ip-tos: invalid value '; rm -rf /tmp/nonexistent_marker'. Use hex (e.g. 0xB8) or decimal (e.g. 184). | 1 |

### `--ip-id`

_17 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ip-id` | `shiv 192.168.1.68 --ip-id constant -p 21` | --ip-id: unrecognized mode 'constant'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id RANDOM -p 22` | --ip-id: unrecognized mode 'RANDOM'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id SEQUENTIAL -p 21` | --ip-id: unrecognized mode 'SEQUENTIAL'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id ZERO -p 80` | --ip-id: unrecognized mode 'ZERO'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id CONSTANT -p 22` | --ip-id: unrecognized mode 'CONSTANT'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id IPROFILE -p 21` | --ip-id: unrecognized mode 'IPROFILE'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id TIME -p 22` | --ip-id: unrecognized mode 'TIME'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id randomXXX -p 80` | --ip-id: unrecognized mode 'randomXXX'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id random,sequential,zero,constant,iprofile,time -p 80` | --ip-id: unrecognized mode 'random,sequential,zero,constant,iprofile,time'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id '' -p 22` | --ip-id: unrecognized mode ''. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id ' ' -p 22` | --ip-id: unrecognized mode ' '. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id invalidmode -p 22` | --ip-id: unrecognized mode 'invalidmode'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id -1 -p 22` | --ip-id: value 18446744073709551615 out of range (0–65535) | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id none -p 22` | --ip-id: unrecognized mode 'none'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id all -p 80` | --ip-id: unrecognized mode 'all'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id '	' -p 21` | --ip-id: unrecognized mode '	'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `ip-id` | `shiv 192.168.1.68 --ip-id '<br>' -p 21` | --ip-id: unrecognized mode '<br>'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |

### `--fixed-ip-id`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id 0xFFFFFFFF -p 21` | [deprecated] --fixed-ip-id; use --ip-id 0xFFFFFFFF instead<br>--ip-id: value 4294967295 out of range (0–65535) | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id 0xFFFFFFFFFFFFFFFF -p 22` | [deprecated] --fixed-ip-id; use --ip-id 0xFFFFFFFFFFFFFFFF instead<br>--ip-id: value 18446744073709551615 out of range (0–65535) | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id 0xZZ -p 22` | [deprecated] --fixed-ip-id; use --ip-id 0xZZ instead<br>--ip-id: unrecognized mode '0xZZ'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id 0x-1 -p 80` | [deprecated] --fixed-ip-id; use --ip-id 0x-1 instead<br>--ip-id: value 18446744073709551615 out of range (0–65535) | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id FF -p 80` | [deprecated] --fixed-ip-id; use --ip-id FF instead<br>--ip-id: unrecognized mode 'FF'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id ff -p 80` | [deprecated] --fixed-ip-id; use --ip-id ff instead<br>--ip-id: unrecognized mode 'ff'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id 0x1234567890ABCDEF1234 -p 80` | [deprecated] --fixed-ip-id; use --ip-id 0x1234567890ABCDEF1234 instead<br>--ip-id: unrecognized mode '0x1234567890ABCDEF1234'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id '' -p 22` | [deprecated] --fixed-ip-id; use --ip-id  instead<br>--ip-id: unrecognized mode ''. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id ' ' -p 22` | [deprecated] --fixed-ip-id; use --ip-id   instead<br>--ip-id: unrecognized mode ' '. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id '	' -p 80` | [deprecated] --fixed-ip-id; use --ip-id 	 instead<br>--ip-id: unrecognized mode '	'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id '<br>' -p 80` | [deprecated] --fixed-ip-id; use --ip-id <br> instead<br>--ip-id: unrecognized mode '<br>'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id '   	  <br>  ' -p 22` | [deprecated] --fixed-ip-id; use --ip-id    	  <br>   instead<br>--ip-id: unrecognized mode '   	  <br>  '. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |
| `fixed-ip-id` | `shiv 192.168.1.68 --fixed-ip-id '; rm -rf /tmp/nonexistent_marker' -p 22` | [deprecated] --fixed-ip-id; use --ip-id ; rm -rf /tmp/nonexistent_marker instead<br>--ip-id: unrecognized mode '; rm -rf /tmp/nonexistent_marker'. Use: random, sequential, zero, iprofile, time, or a 0–65535 number. | 1 |

### `--ip-rsa`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsa--ip-rsa -p 21` | Unknown option: --ip-rsa--ip-rsa | 1 |
| `ip-rsa` | `shiv 192.168.1.68 ---ip-rsa -p 21` | Unknown option: ---ip-rsa | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsa=x -p 21` | Unknown option: --ip-rsa=x | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsax -p 80` | Unknown option: --ip-rsax | 1 |
| `ip-rsa` | `shiv 192.168.1.68 x--ip-rsa -p 80` | Cannot resolve 'x--ip-rsa' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --IP-RSA -p 22` | Unknown option: --IP-RSA | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsa<br>--help' -p 22` | Unknown option: --ip-rsa<br>--help | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsa ' -p 22` | Unknown option: --ip-rsa  | 1 |
| `ip-rsa` | `shiv 192.168.1.68 ' --ip-rsa' -p 21` | Cannot resolve '--ip-rsa' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rs -p 80` | Unknown option: --ip-rs | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsaa -p 22` | Unknown option: --ip-rsaa | 1 |
| `ip-rsa` | `shiv 192.168.1.68 __ip_rsa -p 80` | Cannot resolve '__ip_rsa' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 ''"'"'--ip-rsa'"'"'' -p 21` | Cannot resolve ''--ip-rsa'' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '"--ip-rsa"' -p 80` | Cannot resolve '"--ip-rsa"' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsa;id' -p 22` | Unknown option: --ip-rsa;id | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsa$(id)' -p 22` | Unknown option: --ip-rsa$(id) | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsa--ip-rsa--ip-rsa -p 21` | Unknown option: --ip-rsa--ip-rsa--ip-rsa | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '	--ip-rsa' -p 22` | Cannot resolve '--ip-rsa' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsa​' -p 21` | Unknown option: --ip-rsa​ | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '--ip-rsá' -p 21` | Unknown option: --ip-rsá | 1 |
| `ip-rsa` | `shiv 192.168.1.68 '‐‐ip‐rsa' -p 21` | Cannot resolve '‐‐ip‐rsa' at position 1 of CLI argument | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsa/x -p 80` | Unknown option: --ip-rsa/x | 1 |
| `ip-rsa` | `shiv 192.168.1.68 --ip-rsa:x -p 80` | Unknown option: --ip-rsa:x | 1 |

### `--ip-security`

_10 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ip-security` | `shiv 192.168.1.68 --ip-security -0x10 -p 80` | Unknown option: -0x10 | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security FF -p 22` | Invalid --ip-security classification: FF | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security ff -p 22` | Invalid --ip-security classification: ff | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security 0x1234567890ABCDEF1234 -p 80` | Invalid --ip-security classification: 0x1234567890ABCDEF1234 | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security '' -p 80` | Invalid --ip-security classification:  | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security ' ' -p 21` | Invalid --ip-security classification:   | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security '	' -p 21` | Invalid --ip-security classification: 	 | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security '<br>' -p 80` | Invalid --ip-security classification:  | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security '   	  <br>  ' -p 22` | Invalid --ip-security classification:    	  <br>   | 1 |
| `ip-security` | `shiv 192.168.1.68 --ip-security '; rm -rf /tmp/nonexistent_marker' -p 80` | Invalid --ip-security classification: ; rm -rf /tmp/nonexistent_marker | 1 |

### `--hop`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `hop` | `shiv 192.168.1.68 --hop alert:0 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `hop` | `shiv 192.168.1.68 --hop alert:1 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `hop` | `shiv 192.168.1.68 --hop jumbo:1500 -p 21` | --hop jumbo: value must be >= 65536 (jumbograms only apply above 65535 bytes, RFC 2675) | 1 |
| `hop` | `shiv 192.168.1.68 --hop pad:8 -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `hop` | `shiv 192.168.1.68 --hop unknown:99 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `hop` | `shiv 192.168.1.68 --hop ALERT:0 -p 22` | --hop: unrecognized option 'ALERT' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop ALERT:1 -p 22` | --hop: unrecognized option 'ALERT' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop JUMBO:1500 -p 80` | --hop: unrecognized option 'JUMBO' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop PAD:8 -p 21` | --hop: unrecognized option 'PAD' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop UNKNOWN:99 -p 22` | --hop: unrecognized option 'UNKNOWN' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop alert:0XXX -p 80` | --hop alert: value must be 0 or 1 (got '0XXX') | 1 |
| `hop` | `shiv 192.168.1.68 --hop alert:0,alert:1,jumbo:1500,pad:8,unknown:99 -p 22` | --hop alert: value must be 0 or 1 (got '0,alert:1,jumbo:1500,pad:8,unknown:99') | 1 |
| `hop` | `shiv 192.168.1.68 --hop '' -p 22` | --hop: unrecognized option '' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop ' ' -p 80` | --hop: unrecognized option ' ' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop invalidmode -p 22` | --hop: unrecognized option 'invalidmode' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop 0 -p 80` | --hop: unrecognized option '0' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop -1 -p 80` | --hop: unrecognized option '-1' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop none -p 80` | --hop: unrecognized option 'none' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop all -p 22` | --hop: unrecognized option 'all' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop '	' -p 22` | --hop: unrecognized option '	' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop '<br>' -p 21` | --hop: unrecognized option '<br>' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop '   	  <br>  ' -p 21` | --hop: unrecognized option '   	  <br>  ' (expected alert\|jumbo\|pad\|unknown) | 1 |
| `hop` | `shiv 192.168.1.68 --hop '; rm -rf /tmp/nonexistent_marker' -p 22` | --hop: unrecognized option '; rm -rf /tmp/nonexistent_marker' (expected alert\|jumbo\|pad\|unknown) | 1 |

### `--dest`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `dest` | `shiv 192.168.1.68 --dest home -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest home:2001:db8::1 -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest tunnel:5 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest pad:8 -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest malformed -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest unknown:99 -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `dest` | `shiv 192.168.1.68 --dest HOME -p 80` | --dest: unrecognized option 'HOME' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest HOME:2001:DB8::1 -p 21` | --dest: unrecognized option 'HOME' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest TUNNEL:5 -p 21` | --dest: unrecognized option 'TUNNEL' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest PAD:8 -p 22` | --dest: unrecognized option 'PAD' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest MALFORMED -p 22` | --dest: unrecognized option 'MALFORMED' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest UNKNOWN:99 -p 21` | --dest: unrecognized option 'UNKNOWN' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest homeXXX -p 80` | --dest: unrecognized option 'homeXXX' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest home,home:2001:db8::1,tunnel:5,pad:8,malformed,unknown:99 -p 22` | --dest: unrecognized option 'home,home' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest '' -p 21` | --dest: unrecognized option '' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest ' ' -p 22` | --dest: unrecognized option ' ' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest invalidmode -p 21` | --dest: unrecognized option 'invalidmode' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest 0 -p 22` | --dest: unrecognized option '0' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest -1 -p 22` | --dest: unrecognized option '-1' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest none -p 21` | --dest: unrecognized option 'none' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest all -p 80` | --dest: unrecognized option 'all' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest '	' -p 21` | --dest: unrecognized option '	' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |
| `dest` | `shiv 192.168.1.68 --dest '<br>' -p 80` | --dest: unrecognized option '<br>' (expected home\|tunnel\|pad\|malformed\|unknown) | 1 |

### `--route`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `route` | `shiv 192.168.1.68 --route 0:4 -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `route` | `shiv 192.168.1.68 --route 2 -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `route` | `shiv 192.168.1.68 --route srh:3 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `route` | `shiv 192.168.1.68 --route 99 -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `route` | `shiv 192.168.1.68 --route SRH:3 -p 21` | --route: unrecognized spec 'SRH:3' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route 0:4XXX -p 21` | --route 0: use 0:N with N = 0-16 segments (e.g. --route 0:3) | 1 |
| `route` | `shiv 192.168.1.68 --route 0:4,2,srh:3,99 -p 80` | --route 0: use 0:N with N = 0-16 segments (e.g. --route 0:3) | 1 |
| `route` | `shiv 192.168.1.68 --route '' -p 22` | --route: unrecognized spec '' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route ' ' -p 80` | --route: unrecognized spec ' ' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route invalidmode -p 80` | --route: unrecognized spec 'invalidmode' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route 0 -p 22` | --route 0: use 0:N with N = 0-16 segments (e.g. --route 0:3) | 1 |
| `route` | `shiv 192.168.1.68 --route -1 -p 80` | --route: unrecognized spec '-1' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route none -p 21` | --route: unrecognized spec 'none' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route all -p 21` | --route: unrecognized spec 'all' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '	' -p 21` | --route: unrecognized spec '	' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '<br>' -p 21` | --route: unrecognized spec '<br>' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '   	  <br>  ' -p 80` | --route: unrecognized spec '   	  <br>  ' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '; rm -rf /tmp/nonexistent_marker' -p 21` | --route: unrecognized spec '; rm -rf /tmp/nonexistent_marker' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '$(id)' -p 80` | --route: unrecognized spec '$(id)' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '`id`' -p 80` | --route: unrecognized spec '`id`' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '\|\| true' -p 21` | --route: unrecognized spec '\|\| true' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |
| `route` | `shiv 192.168.1.68 --route '& sleep 0 &' -p 22` | --route: unrecognized spec '& sleep 0 &' (expected 0:N, 2, srh:N, or a bare 0-255 routing type) | 1 |

### `--ah`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ah` | `shiv 192.168.1.68 --ah yes -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `ah` | `shiv 192.168.1.68 --ah badspi -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `ah` | `shiv 192.168.1.68 --ah noicv -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `ah` | `shiv 192.168.1.68 --ah badlen -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `ah` | `shiv 192.168.1.68 --ah seq0 -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `ah` | `shiv 192.168.1.68 --ah YES -p 21` | --ah: unrecognized mode 'YES' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah BADSPI -p 21` | --ah: unrecognized mode 'BADSPI' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah NOICV -p 80` | --ah: unrecognized mode 'NOICV' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah BADLEN -p 22` | --ah: unrecognized mode 'BADLEN' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah SEQ0 -p 80` | --ah: unrecognized mode 'SEQ0' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah yesXXX -p 21` | --ah: unrecognized mode 'yesXXX' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah yes,badspi,noicv,badlen,seq0 -p 22` | --ah: unrecognized mode 'yes,badspi,noicv,badlen,seq0' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah '' -p 80` | --ah: unrecognized mode '' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah ' ' -p 80` | --ah: unrecognized mode ' ' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah invalidmode -p 22` | --ah: unrecognized mode 'invalidmode' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah 0 -p 22` | --ah: unrecognized mode '0' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah -1 -p 80` | --ah: unrecognized mode '-1' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah none -p 22` | --ah: unrecognized mode 'none' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah all -p 22` | --ah: unrecognized mode 'all' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah '	' -p 21` | --ah: unrecognized mode '	' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah '<br>' -p 22` | --ah: unrecognized mode '<br>' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah '   	  <br>  ' -p 22` | --ah: unrecognized mode '   	  <br>  ' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |
| `ah` | `shiv 192.168.1.68 --ah '; rm -rf /tmp/nonexistent_marker' -p 21` | --ah: unrecognized mode '; rm -rf /tmp/nonexistent_marker' (expected yes\|badspi\|noicv\|badlen\|seq0) | 1 |

### `--esp`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `esp` | `shiv 192.168.1.68 --esp yes -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `esp` | `shiv 192.168.1.68 --esp badpad -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `esp` | `shiv 192.168.1.68 --esp badspi -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `esp` | `shiv 192.168.1.68 --esp noiv -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `esp` | `shiv 192.168.1.68 --esp bad -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `esp` | `shiv 192.168.1.68 --esp YES -p 80` | --esp: unrecognized mode 'YES' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp BADPAD -p 22` | --esp: unrecognized mode 'BADPAD' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp BADSPI -p 21` | --esp: unrecognized mode 'BADSPI' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp NOIV -p 80` | --esp: unrecognized mode 'NOIV' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp BAD -p 21` | --esp: unrecognized mode 'BAD' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp yesXXX -p 21` | --esp: unrecognized mode 'yesXXX' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp yes,badpad,badspi,noiv,bad -p 21` | --esp: unrecognized mode 'yes,badpad,badspi,noiv,bad' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp '' -p 80` | --esp: unrecognized mode '' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp ' ' -p 21` | --esp: unrecognized mode ' ' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp invalidmode -p 21` | --esp: unrecognized mode 'invalidmode' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp 0 -p 80` | --esp: unrecognized mode '0' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp -1 -p 21` | --esp: unrecognized mode '-1' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp none -p 22` | --esp: unrecognized mode 'none' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp all -p 80` | --esp: unrecognized mode 'all' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp '	' -p 80` | --esp: unrecognized mode '	' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp '<br>' -p 22` | --esp: unrecognized mode '<br>' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp '   	  <br>  ' -p 21` | --esp: unrecognized mode '   	  <br>  ' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |
| `esp` | `shiv 192.168.1.68 --esp '; rm -rf /tmp/nonexistent_marker' -p 21` | --esp: unrecognized mode '; rm -rf /tmp/nonexistent_marker' (expected yes\|badpad\|badspi\|noiv\|bad) | 1 |

### `--flow`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `flow` | `shiv 192.168.1.68 --flow 0 -p 80` | --flow only applies to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `flow` | `shiv 192.168.1.68 --flow 1048575 -p 22` | --flow only applies to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `flow` | `shiv 192.168.1.68 --flow 1048576 -p 80` | --flow: value must be 0-1048575, or 'rand'/'inc' | 1 |
| `flow` | `shiv 192.168.1.68 --flow -1 -p 22` | --flow: value must be 0-1048575, or 'rand'/'inc' | 1 |
| `flow` | `shiv 192.168.1.68 --flow rand -p 22` | --flow only applies to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `flow` | `shiv 192.168.1.68 --flow inc -p 22` | --flow only applies to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `flow` | `shiv 192.168.1.68 --flow RAND -p 21` | --flow: unrecognized value 'RAND' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow INC -p 22` | --flow: unrecognized value 'INC' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow 0XXX -p 80` | --flow: value must be 0-1048575, or 'rand'/'inc' | 1 |
| `flow` | `shiv 192.168.1.68 --flow 0,1048575,1048576,-1,rand,inc -p 21` | --flow: value must be 0-1048575, or 'rand'/'inc' | 1 |
| `flow` | `shiv 192.168.1.68 --flow '' -p 22` | --flow: unrecognized value '' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow ' ' -p 22` | --flow: unrecognized value ' ' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow invalidmode -p 22` | --flow: unrecognized value 'invalidmode' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow none -p 80` | --flow: unrecognized value 'none' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow all -p 22` | --flow: unrecognized value 'all' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '	' -p 80` | --flow: unrecognized value '	' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '<br>' -p 22` | --flow: unrecognized value '<br>' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '   	  <br>  ' -p 21` | --flow: unrecognized value '   	  <br>  ' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '; rm -rf /tmp/nonexistent_marker' -p 80` | --flow: unrecognized value '; rm -rf /tmp/nonexistent_marker' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '$(id)' -p 80` | --flow: unrecognized value '$(id)' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '`id`' -p 80` | --flow: unrecognized value '`id`' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '\|\| true' -p 22` | --flow: unrecognized value '\|\| true' (expected 0-1048575, 'rand', or 'inc') | 1 |
| `flow` | `shiv 192.168.1.68 --flow '& sleep 0 &' -p 21` | --flow: unrecognized value '& sleep 0 &' (expected 0-1048575, 'rand', or 'inc') | 1 |

### `--chain`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `chain` | `shiv 192.168.1.68 --chain rand -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain reverse -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain custom:AH,ESP,HBH -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain dup:hop -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain dup:ah:3 -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain unknown:99 -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `chain` | `shiv 192.168.1.68 --chain RAND -p 21` | --chain: unrecognized option 'RAND' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain REVERSE -p 22` | --chain: unrecognized option 'REVERSE' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain CUSTOM:AH,ESP,HBH -p 80` | --chain: unrecognized option 'CUSTOM' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain DUP:HOP -p 22` | --chain: unrecognized option 'DUP' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain DUP:AH:3 -p 22` | --chain: unrecognized option 'DUP' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain UNKNOWN:99 -p 80` | --chain: unrecognized option 'UNKNOWN' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain randXXX -p 80` | --chain: unrecognized option 'randXXX' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain rand,reverse,custom:AH,ESP,HBH,dup:hop,dup:ah:3,unknown:99 -p 80` | --chain: unrecognized option 'rand,reverse,custom' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain '' -p 21` | --chain: unrecognized option '' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain ' ' -p 80` | --chain: unrecognized option ' ' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain invalidmode -p 22` | --chain: unrecognized option 'invalidmode' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain 0 -p 22` | --chain: unrecognized option '0' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain -1 -p 21` | --chain: unrecognized option '-1' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain none -p 80` | --chain: unrecognized option 'none' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain all -p 80` | --chain: unrecognized option 'all' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain '	' -p 80` | --chain: unrecognized option '	' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |
| `chain` | `shiv 192.168.1.68 --chain '<br>' -p 22` | --chain: unrecognized option '<br>' (expected rand\|reverse\|custom\|dup\|unknown\|split) | 1 |

### `--stop`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `stop` | `shiv 192.168.1.68 --stop first -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `stop` | `shiv 192.168.1.68 --stop hop -p 21` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `stop` | `shiv 192.168.1.68 --stop dest:2 -p 22` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `stop` | `shiv 192.168.1.68 --stop route -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `stop` | `shiv 192.168.1.68 --stop all -p 80` | --hop/--dest/--route/--ah/--esp/--chain/--stop only apply to IPv6 targets; no IPv6 address is in the target list. | 1 |
| `stop` | `shiv 192.168.1.68 --stop FIRST -p 21` | --stop: unrecognized position 'FIRST' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop HOP -p 22` | --stop: unrecognized position 'HOP' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop DEST:2 -p 22` | --stop: unrecognized position 'DEST' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop ROUTE -p 21` | --stop: unrecognized position 'ROUTE' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop ALL -p 22` | --stop: unrecognized position 'ALL' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop firstXXX -p 22` | --stop: unrecognized position 'firstXXX' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop first,hop,dest:2,route,all -p 80` | --stop: unrecognized position 'first,hop,dest' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '' -p 80` | --stop: unrecognized position '' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop ' ' -p 80` | --stop: unrecognized position ' ' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop invalidmode -p 21` | --stop: unrecognized position 'invalidmode' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop 0 -p 80` | --stop: unrecognized position '0' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop -1 -p 22` | --stop: unrecognized position '-1' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop none -p 21` | --stop: unrecognized position 'none' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '	' -p 22` | --stop: unrecognized position '	' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '<br>' -p 22` | --stop: unrecognized position '<br>' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '   	  <br>  ' -p 80` | --stop: unrecognized position '   	  <br>  ' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '; rm -rf /tmp/nonexistent_marker' -p 80` | --stop: unrecognized position '; rm -rf /tmp/nonexistent_marker' (expected first\|hop\|dest\|route\|all) | 1 |
| `stop` | `shiv 192.168.1.68 --stop '$(id)' -p 21` | --stop: unrecognized position '$(id)' (expected first\|hop\|dest\|route\|all) | 1 |

### `--src-mac`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `src-mac` | `shiv 192.168.1.68 --src-mac aa-bb-cc-dd-ee-ff -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac aabb.ccdd.eeff -p 80` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac aa:bb:cc:dd:ee -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac zz:zz:zz:zz:zz:zz -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac aa:bb:cc:dd:ee:100 -p 21` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac 'aa;bb;cc;dd;ee;ff' -p 80` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac 'aa bb cc dd ee ff' -p 21` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac ::1 -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac 192.168.1.1 -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac '' -p 21` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac ' ' -p 21` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac '	' -p 80` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac '<br>' -p 22` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac '   	  <br>  ' -p 80` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `src-mac` | `shiv 192.168.1.68 --src-mac '; rm -rf /tmp/nonexistent_marker' -p 80` | Invalid --src-mac format, expected aa:bb:cc:dd:ee:ff | 1 |

### `--dst-mac`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `dst-mac` | `shiv 192.168.1.68 --dst-mac aa-bb-cc-dd-ee-ff -p 22` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac aabb.ccdd.eeff -p 80` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac aa:bb:cc:dd:ee -p 22` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac zz:zz:zz:zz:zz:zz -p 22` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac aa:bb:cc:dd:ee:100 -p 21` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac 'aa;bb;cc;dd;ee;ff' -p 80` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac 'aa bb cc dd ee ff' -p 22` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac ::1 -p 21` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac 192.168.1.1 -p 22` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac '' -p 80` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac ' ' -p 21` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac '	' -p 80` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac '<br>' -p 21` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac '   	  <br>  ' -p 21` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |
| `dst-mac` | `shiv 192.168.1.68 --dst-mac '; rm -rf /tmp/nonexistent_marker' -p 80` | Invalid --dst-mac format, expected aa:bb:cc:dd:ee:ff | 1 |

### `--ether-type`

_9 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ether-type` | `shiv 192.168.1.68 --ether-type FF -p 80` | --ether-type: invalid numeric value 'FF' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type ff -p 80` | --ether-type: invalid numeric value 'ff' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type 0x1234567890ABCDEF1234 -p 22` | --ether-type: invalid numeric value '0x1234567890ABCDEF1234' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type '' -p 80` | --ether-type: invalid numeric value '' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type ' ' -p 22` | --ether-type: invalid numeric value ' ' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type '	' -p 22` | --ether-type: invalid numeric value '	' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type '<br>' -p 21` | --ether-type: invalid numeric value '<br>' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type '   	  <br>  ' -p 80` | --ether-type: invalid numeric value '   	  <br>  ' | 1 |
| `ether-type` | `shiv 192.168.1.68 --ether-type '; rm -rf /tmp/nonexistent_marker' -p 22` | --ether-type: invalid numeric value '; rm -rf /tmp/nonexistent_marker' | 1 |

### `--vlan`

_14 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `vlan` | `shiv 192.168.1.68 --vlan -1 -p 22` | Invalid value for --vlan: -1 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 65536 -p 22` | Invalid value for --vlan: 65536 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan -2147483648 -p 21` | Invalid value for --vlan: -2147483648 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 2147483647 -p 22` | Invalid value for --vlan: 2147483647 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 2147483648 -p 22` | Invalid value for --vlan: 2147483648 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 4294967295 -p 22` | Invalid value for --vlan: 4294967295 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 4294967296 -p 22` | Invalid value for --vlan: 4294967296 (value exceeds uint16_t maximum) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan 999999999999999999999999999999 -p 22` | Invalid value for --vlan: 999999999999999999999999999999 (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan -999999999999999999999999999999 -p 22` | Invalid value for --vlan: -999999999999999999999999999999 (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan abc -p 80` | Invalid value for --vlan: abc (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan '' -p 21` | Invalid value for --vlan:  (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan ' ' -p 22` | Invalid value for --vlan:   (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan - -p 22` | Invalid value for --vlan: - (stoul) | 1 |
| `vlan` | `shiv 192.168.1.68 --vlan + -p 22` | Invalid value for --vlan: + (stoul) | 1 |

### `--vlan-stack`

_21 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack 0:5555-6666 -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack 1:7000-8000 -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack badN:1-2 -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack 999:1-2 -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack -1:1-2 -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack 0: -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack :80 -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack :: -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '' -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack 0:0-0 -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack ' ' -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '	' -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '<br>' -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '   	  <br>  ' -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '; rm -rf /tmp/nonexistent_marker' -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '$(id)' -p 22` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '`id`' -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '\|\| true' -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '& sleep 0 &' -p 80` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '> /tmp/shiv_fuzz_touch' -p 21` | --vlan-stack requires format ID1,ID2 | 1 |
| `vlan-stack` | `shiv 192.168.1.68 --vlan-stack '$(reboot)' -p 21` | --vlan-stack requires format ID1,ID2 | 1 |

### `--ether-dst-multicast`

_19 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast IPV4-ALL -p 22` | Unknown multicast type: IPV4-ALL | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast STP -p 80` | Unknown multicast type: STP | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast LLDP -p 22` | Unknown multicast type: LLDP | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast ALL-NODES -p 22` | Unknown multicast type: ALL-NODES | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast ipv4-allXXX -p 21` | Unknown multicast type: ipv4-allXXX | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast ipv4-all,stp,lldp,all-nodes -p 22` | Unknown multicast type: ipv4-all,stp,lldp,all-nodes | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '' -p 22` | Unknown multicast type:  | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast ' ' -p 80` | Unknown multicast type:   | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast invalidmode -p 21` | Unknown multicast type: invalidmode | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast 0 -p 22` | Unknown multicast type: 0 | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast -1 -p 22` | Unknown multicast type: -1 | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast none -p 21` | Unknown multicast type: none | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast all -p 80` | Unknown multicast type: all | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '	' -p 21` | Unknown multicast type: 	 | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '<br>' -p 21` | Unknown multicast type:  | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '   	  <br>  ' -p 21` | Unknown multicast type:    	  <br>   | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '; rm -rf /tmp/nonexistent_marker' -p 21` | Unknown multicast type: ; rm -rf /tmp/nonexistent_marker | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '$(id)' -p 22` | Unknown multicast type: $(id) | 1 |
| `ether-dst-multicast` | `shiv 192.168.1.68 --ether-dst-multicast '`id`' -p 21` | Unknown multicast type: `id` | 1 |

### `--ether-padding`

_16 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ether-padding` | `shiv 192.168.1.68 --ether-padding -1 -p 80` | Invalid value for --ether-padding: -1 (value exceeds uint16_t maximum) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding 99999 -p 22` | Invalid value for --ether-padding: 99999 (value exceeds uint16_t maximum) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding RANDOM -p 80` | Invalid value for --ether-padding: RANDOM (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '' -p 22` | Invalid value for --ether-padding:  (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding ' ' -p 80` | Invalid value for --ether-padding:   (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding invalidmode -p 21` | Invalid value for --ether-padding: invalidmode (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding none -p 80` | Invalid value for --ether-padding: none (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding all -p 21` | Invalid value for --ether-padding: all (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '	' -p 22` | Invalid value for --ether-padding: 	 (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '<br>' -p 21` | Invalid value for --ether-padding: <br> (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '   	  <br>  ' -p 21` | Invalid value for --ether-padding:    	  <br>   (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '; rm -rf /tmp/nonexistent_marker' -p 22` | Invalid value for --ether-padding: ; rm -rf /tmp/nonexistent_marker (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '$(id)' -p 80` | Invalid value for --ether-padding: $(id) (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '`id`' -p 22` | Invalid value for --ether-padding: `id` (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '\|\| true' -p 21` | Invalid value for --ether-padding: \|\| true (stoul) | 1 |
| `ether-padding` | `shiv 192.168.1.68 --ether-padding '& sleep 0 &' -p 80` | Invalid value for --ether-padding: & sleep 0 & (stoul) | 1 |

### `-f`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `f` | `shiv 192.168.1.68 -f 0 -p 21` | -f: size 0 is out of range.<br>    Standard range : 8-65528, multiple of 8 (RFC 791)<br>    Experimental   : 2, 4, 6 (intentionally malformed, for evasion testing) | 1 |
| `f` | `shiv 192.168.1.68 -f -1 -p 22` | -f: invalid fragment size '-1' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 1001 -p 21` | -f: size 1001 is not a multiple of 2.<br>    Standard range : 8-65528, multiple of 8 (RFC 791)<br>    Experimental   : 2, 4, 6 (intentionally malformed, for evasion testing) | 1 |
| `f` | `shiv 192.168.1.68 -f -2147483648 -p 22` | -f: invalid fragment size '-2147483648' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 2147483647 -p 80` | -f: size 2147483647 is out of range.<br>    Standard range : 8-65528, multiple of 8 (RFC 791)<br>    Experimental   : 2, 4, 6 (intentionally malformed, for evasion testing) | 1 |
| `f` | `shiv 192.168.1.68 -f 2147483648 -p 80` | -f: invalid fragment size '2147483648' (value out of integer range) | 1 |
| `f` | `shiv 192.168.1.68 -f 4294967295 -p 80` | -f: invalid fragment size '4294967295' (value out of integer range) | 1 |
| `f` | `shiv 192.168.1.68 -f 4294967296 -p 22` | -f: invalid fragment size '4294967296' (value out of integer range) | 1 |
| `f` | `shiv 192.168.1.68 -f 999999999999999999999999999999 -p 80` | -f: invalid fragment size '999999999999999999999999999999' (value out of integer range) | 1 |
| `f` | `shiv 192.168.1.68 -f -999999999999999999999999999999 -p 22` | -f: invalid fragment size '-999999999999999999999999999999' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 1e10 -p 21` | -f: invalid fragment size '1e10' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 0x10 -p 80` | -f: invalid fragment size '0x10' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f +80 -p 21` | -f: invalid fragment size '+80' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 80.0 -p 21` | -f: invalid fragment size '80.0' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 80,000 -p 80` | -f: invalid fragment size '80,000' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f ' 80 ' -p 21` | -f: invalid fragment size ' 80 ' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f '80	' -p 21` | -f: invalid fragment size '80	' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f abc -p 22` | -f: invalid fragment size 'abc' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f '' -p 80` | -f: no size specified.<br>    Usage: -f <size>  (default: 8)<br>    Standard range : 8-65528, multiple of 8 (RFC 791)<br>    Experimental   : 2, 4, 6 (intentionally malformed, for evasion testing) | 1 |
| `f` | `shiv 192.168.1.68 -f ' ' -p 21` | -f: invalid fragment size ' ' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f - -p 80` | -f: invalid fragment size '-' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f + -p 21` | -f: invalid fragment size '+' (must be a number) | 1 |
| `f` | `shiv 192.168.1.68 -f 0x -p 22` | -f: invalid fragment size '0x' (must be a number) | 1 |

### `--frag`

_19 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `frag` | `shiv 192.168.1.68 --frag ofo,zof -p 21` | --frag: 'zof' and 'ofo' cannot be used together.<br>        zof sends the zero-offset fragment last;<br>        ofo shuffles all fragments randomly, which destroys that guarantee.<br>        Use one or the other. | 1 |
| `frag` | `shiv 192.168.1.68 --frag OFO -p 21` | --frag: unknown token 'OFO'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag ZOF -p 21` | --frag: unknown token 'ZOF'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag LAP -p 21` | --frag: unknown token 'LAP'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag OFO,ZOF -p 22` | --frag: unknown token 'OFO'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag LAP,OFO -p 80` | --frag: unknown token 'LAP'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag ofoXXX -p 21` | --frag: unknown token 'ofoXXX'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag ofo,zof,lap,ofo,zof,lap,ofo -p 80` | --frag: duplicate token 'ofo' | 1 |
| `frag` | `shiv 192.168.1.68 --frag '' -p 80` | --frag: no option specified. Available: ofo, lap, zof<br>        Example: --frag ofo  or  --frag lap  or  --frag zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag ' ' -p 22` | --frag: unknown token ' '. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag invalidmode -p 21` | --frag: unknown token 'invalidmode'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag 0 -p 21` | --frag: unknown token '0'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag -1 -p 80` | --frag: unknown token '-1'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag none -p 21` | --frag: unknown token 'none'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag all -p 21` | --frag: unknown token 'all'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag '	' -p 80` | --frag: unknown token '	'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag '<br>' -p 22` | --frag: unknown token '<br>'. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag '   	  <br>  ' -p 80` | --frag: unknown token '   	  <br>  '. Available: ofo, lap, zof | 1 |
| `frag` | `shiv 192.168.1.68 --frag '; rm -rf /tmp/nonexistent_marker' -p 22` | --frag: unknown token '; rm -rf /tmp/nonexistent_marker'. Available: ofo, lap, zof | 1 |

### `--mtu`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `mtu` | `shiv 192.168.1.68 --mtu 0 -p 22` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu -1 -p 80` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu -2147483648 -p 22` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 2147483647 -p 21` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 2147483648 -p 21` | --mtu: invalid value '2147483648' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 4294967295 -p 21` | --mtu: invalid value '4294967295' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 4294967296 -p 22` | --mtu: invalid value '4294967296' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 999999999999999999999999999999 -p 80` | --mtu: invalid value '999999999999999999999999999999' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu -999999999999999999999999999999 -p 22` | --mtu: invalid value '-999999999999999999999999999999' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 1e10 -p 21` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 0x10 -p 80` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 010 -p 80` | --mtu: value must be between 22 and 65535 | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu abc -p 22` | --mtu: invalid value 'abc' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu '' -p 80` | --mtu: invalid value '' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu ' ' -p 21` | --mtu: invalid value ' ' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu - -p 80` | --mtu: invalid value '-' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu + -p 22` | --mtu: invalid value '+' | 1 |
| `mtu` | `shiv 192.168.1.68 --mtu 0x -p 80` | --mtu: value must be between 22 and 65535 | 1 |

### `--packet-length`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `packet-length` | `shiv 192.168.1.68 --packet-length 0 -p 22` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length -1 -p 80` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length -2147483648 -p 21` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 2147483647 -p 80` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 2147483648 -p 21` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 4294967295 -p 21` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 4294967296 -p 22` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 999999999999999999999999999999 -p 21` | --packet-length: invalid number '999999999999999999999999999999' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length -999999999999999999999999999999 -p 22` | --packet-length: invalid number '-999999999999999999999999999999' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 1e10 -p 80` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 0x10 -p 80` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 010 -p 21` | --packet-length: length must be 40–65535 | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length abc -p 21` | --packet-length: invalid number 'abc' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length '' -p 22` | --packet-length: invalid number '' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length ' ' -p 21` | --packet-length: invalid number ' ' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length - -p 22` | --packet-length: invalid number '-' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length + -p 22` | --packet-length: invalid number '+' | 1 |
| `packet-length` | `shiv 192.168.1.68 --packet-length 0x -p 22` | --packet-length: length must be 40–65535 | 1 |

### `--data-length`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `data-length` | `shiv 192.168.1.68 --data-length 65535 -p 21` | Data length too large (max 1000) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length -1 -p 22` | Invalid value for --data-length: -1 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 65536 -p 22` | Invalid value for --data-length: 65536 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length -2147483648 -p 22` | Invalid value for --data-length: -2147483648 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 2147483647 -p 80` | Invalid value for --data-length: 2147483647 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 2147483648 -p 80` | Invalid value for --data-length: 2147483648 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 4294967295 -p 22` | Invalid value for --data-length: 4294967295 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 4294967296 -p 21` | Invalid value for --data-length: 4294967296 (value exceeds uint16_t maximum) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length 999999999999999999999999999999 -p 80` | Invalid value for --data-length: 999999999999999999999999999999 (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length -999999999999999999999999999999 -p 80` | Invalid value for --data-length: -999999999999999999999999999999 (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length abc -p 21` | Invalid value for --data-length: abc (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length '' -p 21` | Invalid value for --data-length:  (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length ' ' -p 22` | Invalid value for --data-length:   (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length - -p 80` | Invalid value for --data-length: - (stoul) | 1 |
| `data-length` | `shiv 192.168.1.68 --data-length + -p 22` | Invalid value for --data-length: + (stoul) | 1 |

### `-sn`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sn` | `shiv 192.168.1.68 -sn-sn` | Unknown option: -sn-sn | 1 |
| `sn` | `shiv 192.168.1.68 --sn` | Unknown option: --sn | 1 |
| `sn` | `shiv 192.168.1.68 -sn=x` | Unknown option: -sn=x | 1 |
| `sn` | `shiv 192.168.1.68 -snx` | Unknown option: -snx | 1 |
| `sn` | `shiv 192.168.1.68 x-sn` | Cannot resolve 'x-sn' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 -SN` | Unknown option: -SN | 1 |
| `sn` | `shiv 192.168.1.68 '-sn<br>--help'` | Unknown option: -sn<br>--help | 1 |
| `sn` | `shiv 192.168.1.68 '-sn '` | Unknown option: -sn  | 1 |
| `sn` | `shiv 192.168.1.68 ' -sn'` | Cannot resolve '-sn' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 -s` | Unknown option: -s | 1 |
| `sn` | `shiv 192.168.1.68 -snn` | Unknown option: -snn | 1 |
| `sn` | `shiv 192.168.1.68 _sn` | Cannot resolve '_sn' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 ''"'"'-sn'"'"''` | Cannot resolve ''-sn'' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 '"-sn"'` | Cannot resolve '"-sn"' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 '-sn;id'` | Unknown option: -sn;id | 1 |
| `sn` | `shiv 192.168.1.68 '-sn$(id)'` | Unknown option: -sn$(id) | 1 |
| `sn` | `shiv 192.168.1.68 -sn-sn-sn` | Unknown option: -sn-sn-sn | 1 |
| `sn` | `shiv 192.168.1.68 '	-sn'` | Cannot resolve '-sn' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 '-sn​'` | Unknown option: -sn​ | 1 |
| `sn` | `shiv 192.168.1.68 '-sń'` | Unknown option: -sń | 1 |
| `sn` | `shiv 192.168.1.68 '‐sn'` | Cannot resolve '‐sn' at position 1 of CLI argument | 1 |
| `sn` | `shiv 192.168.1.68 -sn/x` | Unknown option: -sn/x | 1 |
| `sn` | `shiv 192.168.1.68 -sn:x` | Unknown option: -sn:x | 1 |

### `-sn6`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sn6` | `shiv 192.168.1.68 -sn6-sn6` | Unknown option: -sn6-sn6 | 1 |
| `sn6` | `shiv 192.168.1.68 --sn6` | Unknown option: --sn6 | 1 |
| `sn6` | `shiv 192.168.1.68 -sn6=x` | Unknown option: -sn6=x | 1 |
| `sn6` | `shiv 192.168.1.68 -sn6x` | Unknown option: -sn6x | 1 |
| `sn6` | `shiv 192.168.1.68 x-sn6` | Cannot resolve 'x-sn6' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 -SN6` | Unknown option: -SN6 | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6<br>--help'` | Unknown option: -sn6<br>--help | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6 '` | Unknown option: -sn6  | 1 |
| `sn6` | `shiv 192.168.1.68 ' -sn6'` | Cannot resolve '-sn6' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 -sn66` | Unknown option: -sn66 | 1 |
| `sn6` | `shiv 192.168.1.68 _sn6` | Cannot resolve '_sn6' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 ''"'"'-sn6'"'"''` | Cannot resolve ''-sn6'' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 '"-sn6"'` | Cannot resolve '"-sn6"' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6;id'` | Unknown option: -sn6;id | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6$(id)'` | Unknown option: -sn6$(id) | 1 |
| `sn6` | `shiv 192.168.1.68 -sn6-sn6-sn6` | Unknown option: -sn6-sn6-sn6 | 1 |
| `sn6` | `shiv 192.168.1.68 '	-sn6'` | Cannot resolve '-sn6' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6​'` | Unknown option: -sn6​ | 1 |
| `sn6` | `shiv 192.168.1.68 '-sn6́'` | Unknown option: -sn6́ | 1 |
| `sn6` | `shiv 192.168.1.68 '‐sn6'` | Cannot resolve '‐sn6' at position 1 of CLI argument | 1 |
| `sn6` | `shiv 192.168.1.68 -sn6/x` | Unknown option: -sn6/x | 1 |
| `sn6` | `shiv 192.168.1.68 -sn6:x` | Unknown option: -sn6:x | 1 |

### `-Pn`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `Pn` | `shiv 192.168.1.68 -Pn-Pn` | Unknown option: -Pn-Pn | 1 |
| `Pn` | `shiv 192.168.1.68 --Pn` | Unknown option: --Pn | 1 |
| `Pn` | `shiv 192.168.1.68 -Pn=x` | Unknown option: -Pn=x | 1 |
| `Pn` | `shiv 192.168.1.68 -Pnx` | Unknown option: -Pnx | 1 |
| `Pn` | `shiv 192.168.1.68 x-Pn` | Cannot resolve 'x-Pn' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 -pn` | Unknown option: -pn | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pn<br>--help'` | Unknown option: -Pn<br>--help | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pn '` | Unknown option: -Pn  | 1 |
| `Pn` | `shiv 192.168.1.68 ' -Pn'` | Cannot resolve '-Pn' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 -P` | Unknown option: -P | 1 |
| `Pn` | `shiv 192.168.1.68 -Pnn` | Unknown option: -Pnn | 1 |
| `Pn` | `shiv 192.168.1.68 _Pn` | Cannot resolve '_Pn' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 ''"'"'-Pn'"'"''` | Cannot resolve ''-Pn'' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 '"-Pn"'` | Cannot resolve '"-Pn"' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pn;id'` | Unknown option: -Pn;id | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pn$(id)'` | Unknown option: -Pn$(id) | 1 |
| `Pn` | `shiv 192.168.1.68 -Pn-Pn-Pn` | Unknown option: -Pn-Pn-Pn | 1 |
| `Pn` | `shiv 192.168.1.68 '	-Pn'` | Cannot resolve '-Pn' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pn​'` | Unknown option: -Pn​ | 1 |
| `Pn` | `shiv 192.168.1.68 '-Pń'` | Unknown option: -Pń | 1 |
| `Pn` | `shiv 192.168.1.68 '‐Pn'` | Cannot resolve '‐Pn' at position 1 of CLI argument | 1 |
| `Pn` | `shiv 192.168.1.68 -Pn/x` | Unknown option: -Pn/x | 1 |
| `Pn` | `shiv 192.168.1.68 -Pn:x` | Unknown option: -Pn:x | 1 |

### `-iL`

_21 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `iL` | `shiv 192.168.1.68 -iL /tmp/does_not_exist_shiv_fuzz.txt -p 80` | Failed to open IP file: /tmp/does_not_exist_shiv_fuzz.txt | 1 |
| `iL` | `shiv 192.168.1.68 -iL /etc/passwd -p 22` | IPv6 CIDR ranges are not supported at /etc/passwd:1 -> root:x:0:0:root:/root:/bin/bash (specify individual IPv6 addresses instead) | 1 |
| `iL` | `shiv 192.168.1.68 -iL /dev/null -p 80` | Error: '/dev/null' is not a regular file (-iL requires a plain text file of targets, not a device, pipe, or socket). | 1 |
| `iL` | `shiv 192.168.1.68 -iL /dev/zero -p 21` | Error: '/dev/zero' is not a regular file (-iL requires a plain text file of targets, not a device, pipe, or socket). | 1 |
| `iL` | `shiv 192.168.1.68 -iL con -p 22` | Failed to open IP file: con | 1 |
| `iL` | `shiv 192.168.1.68 -iL nul -p 21` | Failed to open IP file: nul | 1 |
| `iL` | `shiv 192.168.1.68 -iL prn -p 80` | Failed to open IP file: prn | 1 |
| `iL` | `shiv 192.168.1.68 -iL aux -p 21` | Failed to open IP file: aux | 1 |
| `iL` | `shiv 192.168.1.68 -iL - -p 21` | Failed to open IP file: - | 1 |
| `iL` | `shiv 192.168.1.68 -iL -- -p 80` | Failed to open IP file: -- | 1 |
| `iL` | `shiv 192.168.1.68 -iL '\|cat /etc/passwd' -p 21` | Failed to open IP file: \|cat /etc/passwd | 1 |
| `iL` | `shiv 192.168.1.68 -iL ';id' -p 80` | Failed to open IP file: ;id | 1 |
| `iL` | `shiv 192.168.1.68 -iL ../../../../etc/passwd -p 21` | IPv6 CIDR ranges are not supported at ../../../../etc/passwd:1 -> root:x:0:0:root:/root:/bin/bash (specify individual IPv6 addresses instead) | 1 |
| `iL` | `shiv 192.168.1.68 -iL '..\\..\\..\\windows\\system32' -p 21` | Failed to open IP file: ..\\..\\..\\windows\\system32 | 1 |
| `iL` | `shiv 192.168.1.68 -iL /dev/urandom -p 80` | Error: '/dev/urandom' is not a regular file (-iL requires a plain text file of targets, not a device, pipe, or socket). | 1 |
| `iL` | `shiv 192.168.1.68 -iL '\\\\?\\C:\\' -p 22` | Failed to open IP file: \\\\?\\C:\\ | 1 |
| `iL` | `shiv 192.168.1.68 -iL ' ' -p 22` | Failed to open IP file:   | 1 |
| `iL` | `shiv 192.168.1.68 -iL '	' -p 22` | Failed to open IP file: 	 | 1 |
| `iL` | `shiv 192.168.1.68 -iL '<br>' -p 21` | Failed to open IP file:  | 1 |
| `iL` | `shiv 192.168.1.68 -iL '   	  <br>  ' -p 80` | Failed to open IP file:    	  <br>   | 1 |
| `iL` | `shiv 192.168.1.68 -iL '; rm -rf /tmp/nonexistent_marker' -p 80` | Failed to open IP file: ; rm -rf /tmp/nonexistent_marker | 1 |

### `-4`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `v4` | `shiv 192.168.1.68 -4 -p 21` | Error: -4/-6 only apply to DNS domain-name resolution — not to literal IPs or CIDR ranges. | 1 |
| `v4` | `shiv 192.168.1.68 -4-4 -p 22` | Unknown option: -4-4 | 1 |
| `v4` | `shiv 192.168.1.68 --4 -p 80` | Unknown option: --4 | 1 |
| `v4` | `shiv 192.168.1.68 -4=x -p 22` | Unknown option: -4=x | 1 |
| `v4` | `shiv 192.168.1.68 -4x -p 21` | Unknown option: -4x | 1 |
| `v4` | `shiv 192.168.1.68 x-4 -p 21` | Cannot resolve 'x-4' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 '-4<br>--help' -p 21` | Unknown option: -4<br>--help | 1 |
| `v4` | `shiv 192.168.1.68 '-4 ' -p 21` | Unknown option: -4  | 1 |
| `v4` | `shiv 192.168.1.68 ' -4' -p 21` | Cannot resolve '-4' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 -44 -p 22` | Unknown option: -44 | 1 |
| `v4` | `shiv 192.168.1.68 _4 -p 22` | Cannot resolve '_4' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 ''"'"'-4'"'"'' -p 21` | Cannot resolve ''-4'' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 '"-4"' -p 80` | Cannot resolve '"-4"' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 '-4;id' -p 22` | Unknown option: -4;id | 1 |
| `v4` | `shiv 192.168.1.68 '-4$(id)' -p 21` | Unknown option: -4$(id) | 1 |
| `v4` | `shiv 192.168.1.68 -4-4-4 -p 22` | Unknown option: -4-4-4 | 1 |
| `v4` | `shiv 192.168.1.68 '	-4' -p 80` | Cannot resolve '-4' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 '-4​' -p 21` | Unknown option: -4​ | 1 |
| `v4` | `shiv 192.168.1.68 '-4́' -p 22` | Unknown option: -4́ | 1 |
| `v4` | `shiv 192.168.1.68 '‐4' -p 21` | Cannot resolve '‐4' at position 1 of CLI argument | 1 |
| `v4` | `shiv 192.168.1.68 -4/x -p 22` | Unknown option: -4/x | 1 |
| `v4` | `shiv 192.168.1.68 -4:x -p 80` | Unknown option: -4:x | 1 |

### `-6`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `v6` | `shiv 192.168.1.68 -6 -p 21` | Error: -4/-6 only apply to DNS domain-name resolution — not to literal IPs or CIDR ranges. | 1 |
| `v6` | `shiv 192.168.1.68 -6-6 -p 22` | Unknown option: -6-6 | 1 |
| `v6` | `shiv 192.168.1.68 --6 -p 21` | Unknown option: --6 | 1 |
| `v6` | `shiv 192.168.1.68 -6=x -p 80` | Unknown option: -6=x | 1 |
| `v6` | `shiv 192.168.1.68 -6x -p 22` | Unknown option: -6x | 1 |
| `v6` | `shiv 192.168.1.68 x-6 -p 22` | Cannot resolve 'x-6' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 '-6<br>--help' -p 80` | Unknown option: -6<br>--help | 1 |
| `v6` | `shiv 192.168.1.68 '-6 ' -p 80` | Unknown option: -6  | 1 |
| `v6` | `shiv 192.168.1.68 ' -6' -p 22` | Cannot resolve '-6' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 -66 -p 80` | Unknown option: -66 | 1 |
| `v6` | `shiv 192.168.1.68 _6 -p 22` | Cannot resolve '_6' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 ''"'"'-6'"'"'' -p 22` | Cannot resolve ''-6'' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 '"-6"' -p 21` | Cannot resolve '"-6"' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 '-6;id' -p 22` | Unknown option: -6;id | 1 |
| `v6` | `shiv 192.168.1.68 '-6$(id)' -p 21` | Unknown option: -6$(id) | 1 |
| `v6` | `shiv 192.168.1.68 -6-6-6 -p 21` | Unknown option: -6-6-6 | 1 |
| `v6` | `shiv 192.168.1.68 '	-6' -p 80` | Cannot resolve '-6' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 '-6​' -p 80` | Unknown option: -6​ | 1 |
| `v6` | `shiv 192.168.1.68 '-6́' -p 80` | Unknown option: -6́ | 1 |
| `v6` | `shiv 192.168.1.68 '‐6' -p 21` | Cannot resolve '‐6' at position 1 of CLI argument | 1 |
| `v6` | `shiv 192.168.1.68 -6/x -p 22` | Unknown option: -6/x | 1 |
| `v6` | `shiv 192.168.1.68 -6:x -p 22` | Unknown option: -6:x | 1 |

### `--exclude-ports`

_1 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `exclude-ports` | `shiv 192.168.1.68 --exclude-ports 1-65535` | No valid ports to scan after exclusion. | 1 |

### `--dns-servers`

_24 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 192.168.1.1 -p 80` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 0.0.0.0 -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 255.255.255.255 -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 127.0.0.1 -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 999.999.999.999 -p 80` | --dns-servers: '999.999.999.999' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 1.2.3.4.5 -p 80` | --dns-servers: '1.2.3.4.5' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 1.2.3 -p 21` | --dns-servers: '1.2.3' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers -1.2.3.4 -p 80` | --dns-servers: '-1.2.3.4' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 010.0.0.1 -p 21` | --dns-servers: '010.0.0.1' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 192.168.1.1/33 -p 21` | --dns-servers: '192.168.1.1/33' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 192.168.1.1/-1 -p 80` | --dns-servers: '192.168.1.1/-1' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers ::1 -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers ::ffff:192.168.1.1 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 2001:db8::1 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 2001:db8::1/129 -p 80` | --dns-servers: '2001:db8::1/129' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers localhost -p 22` | --dns-servers: 'localhost' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers 0x7f000001 -p 80` | --dns-servers: '0x7f000001' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '192.168.1.1;id' -p 21` | --dns-servers: '192.168.1.1;id' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '192.168.1.1<br>--help' -p 80` | --dns-servers: '192.168.1.1<br>--help' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '192.168.1.1 ' -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '' -p 80` | --dns-servers requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers ' ' -p 22` | --dns-servers requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '	' -p 22` | --dns-servers requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers` | `shiv 192.168.1.68 --dns-servers '<br>' -p 22` | --dns-servers requires 1 to 10 comma-separated server IPs (got 0) | 1 |

### `--dns-servers-tls`

_24 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 192.168.1.1 -p 80` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 0.0.0.0 -p 80` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 255.255.255.255 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 127.0.0.1 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 999.999.999.999 -p 21` | --dns-servers-tls: '999.999.999.999' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 1.2.3.4.5 -p 21` | --dns-servers-tls: '1.2.3.4.5' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 1.2.3 -p 80` | --dns-servers-tls: '1.2.3' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls -1.2.3.4 -p 22` | --dns-servers-tls: '-1.2.3.4' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 010.0.0.1 -p 80` | --dns-servers-tls: '010.0.0.1' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 192.168.1.1/33 -p 21` | --dns-servers-tls: '192.168.1.1/33' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 192.168.1.1/-1 -p 22` | --dns-servers-tls: '192.168.1.1/-1' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls ::1 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls ::ffff:192.168.1.1 -p 21` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 2001:db8::1 -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 2001:db8::1/129 -p 21` | --dns-servers-tls: '2001:db8::1/129' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls localhost -p 22` | --dns-servers-tls: 'localhost' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls 0x7f000001 -p 21` | --dns-servers-tls: '0x7f000001' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '192.168.1.1;id' -p 80` | --dns-servers-tls: '192.168.1.1;id' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '192.168.1.1<br>--help' -p 80` | --dns-servers-tls: '192.168.1.1<br>--help' is not a valid IPv4 or IPv6 address | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '192.168.1.1 ' -p 22` | IP is in resoluted form , it bypass resolvers , can't comproise scan, Exiting... | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '' -p 80` | --dns-servers-tls requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls ' ' -p 80` | --dns-servers-tls requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '	' -p 22` | --dns-servers-tls requires 1 to 10 comma-separated server IPs (got 0) | 1 |
| `dns-servers-tls` | `shiv 192.168.1.68 --dns-servers-tls '<br>' -p 22` | --dns-servers-tls requires 1 to 10 comma-separated server IPs (got 0) | 1 |

### `-sV`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sV` | `shiv 192.168.1.68 -sV-sV -p 80` | Unknown option: -sV-sV | 1 |
| `sV` | `shiv 192.168.1.68 --sV -p 21` | Unknown option: --sV | 1 |
| `sV` | `shiv 192.168.1.68 -sV=x -p 21` | Unknown option: -sV=x | 1 |
| `sV` | `shiv 192.168.1.68 -sVx -p 80` | Unknown option: -sVx | 1 |
| `sV` | `shiv 192.168.1.68 x-sV -p 80` | Cannot resolve 'x-sV' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 -sv -p 22` | Unknown option: -sv | 1 |
| `sV` | `shiv 192.168.1.68 '-sV<br>--help' -p 21` | Unknown option: -sV<br>--help | 1 |
| `sV` | `shiv 192.168.1.68 '-sV ' -p 22` | Unknown option: -sV  | 1 |
| `sV` | `shiv 192.168.1.68 ' -sV' -p 22` | Cannot resolve '-sV' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 -s -p 21` | Unknown option: -s | 1 |
| `sV` | `shiv 192.168.1.68 -sVV -p 22` | Unknown option: -sVV | 1 |
| `sV` | `shiv 192.168.1.68 _sV -p 21` | Cannot resolve '_sV' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 ''"'"'-sV'"'"'' -p 21` | Cannot resolve ''-sV'' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 '"-sV"' -p 22` | Cannot resolve '"-sV"' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 '-sV;id' -p 21` | Unknown option: -sV;id | 1 |
| `sV` | `shiv 192.168.1.68 '-sV$(id)' -p 22` | Unknown option: -sV$(id) | 1 |
| `sV` | `shiv 192.168.1.68 -sV-sV-sV -p 21` | Unknown option: -sV-sV-sV | 1 |
| `sV` | `shiv 192.168.1.68 '	-sV' -p 22` | Cannot resolve '-sV' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 '-sV​' -p 21` | Unknown option: -sV​ | 1 |
| `sV` | `shiv 192.168.1.68 '-sV́' -p 80` | Unknown option: -sV́ | 1 |
| `sV` | `shiv 192.168.1.68 '‐sV' -p 22` | Cannot resolve '‐sV' at position 1 of CLI argument | 1 |
| `sV` | `shiv 192.168.1.68 -sV/x -p 80` | Unknown option: -sV/x | 1 |
| `sV` | `shiv 192.168.1.68 -sV:x -p 21` | Unknown option: -sV:x | 1 |

### `--sv-timeout`

_10 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout 2147483648 -p 22` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout 4294967295 -p 22` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout 4294967296 -p 80` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout 999999999999999999999999999999 -p 22` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout -999999999999999999999999999999 -p 21` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout abc -p 80` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout '' -p 80` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout ' ' -p 80` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout - -p 22` | --sv-timeout: invalid numeric value | 1 |
| `sv-timeout` | `shiv 192.168.1.68 --sv-timeout + -p 80` | --sv-timeout: invalid numeric value | 1 |

### `--intensity`

_10 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `intensity` | `shiv 192.168.1.68 --intensity 2147483648 -p 22` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity 4294967295 -p 22` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity 4294967296 -p 22` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity 999999999999999999999999999999 -p 21` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity -999999999999999999999999999999 -p 80` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity abc -p 80` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity '' -p 80` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity ' ' -p 80` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity - -p 21` | --intensity: invalid numeric value | 1 |
| `intensity` | `shiv 192.168.1.68 --intensity + -p 80` | --intensity: invalid numeric value | 1 |

### `--udp`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `udp` | `shiv 192.168.1.68 --udp--udp -p 21` | Unknown option: --udp--udp | 1 |
| `udp` | `shiv 192.168.1.68 ---udp -p 21` | Unknown option: ---udp | 1 |
| `udp` | `shiv 192.168.1.68 --udp=x -p 80` | Unknown option: --udp=x | 1 |
| `udp` | `shiv 192.168.1.68 --udpx -p 21` | Unknown option: --udpx | 1 |
| `udp` | `shiv 192.168.1.68 x--udp -p 80` | Cannot resolve 'x--udp' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 --UDP -p 21` | Unknown option: --UDP | 1 |
| `udp` | `shiv 192.168.1.68 '--udp<br>--help' -p 21` | Unknown option: --udp<br>--help | 1 |
| `udp` | `shiv 192.168.1.68 '--udp ' -p 21` | Unknown option: --udp  | 1 |
| `udp` | `shiv 192.168.1.68 ' --udp' -p 22` | Cannot resolve '--udp' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 --ud -p 80` | Unknown option: --ud | 1 |
| `udp` | `shiv 192.168.1.68 --udpp -p 22` | Unknown option: --udpp | 1 |
| `udp` | `shiv 192.168.1.68 __udp -p 22` | Cannot resolve '__udp' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 ''"'"'--udp'"'"'' -p 80` | Cannot resolve ''--udp'' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 '"--udp"' -p 22` | Cannot resolve '"--udp"' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 '--udp;id' -p 21` | Unknown option: --udp;id | 1 |
| `udp` | `shiv 192.168.1.68 '--udp$(id)' -p 80` | Unknown option: --udp$(id) | 1 |
| `udp` | `shiv 192.168.1.68 --udp--udp--udp -p 80` | Unknown option: --udp--udp--udp | 1 |
| `udp` | `shiv 192.168.1.68 '	--udp' -p 21` | Cannot resolve '--udp' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 '--udp​' -p 22` | Unknown option: --udp​ | 1 |
| `udp` | `shiv 192.168.1.68 '--udṕ' -p 21` | Unknown option: --udṕ | 1 |
| `udp` | `shiv 192.168.1.68 '‐‐udp' -p 22` | Cannot resolve '‐‐udp' at position 1 of CLI argument | 1 |
| `udp` | `shiv 192.168.1.68 --udp/x -p 80` | Unknown option: --udp/x | 1 |
| `udp` | `shiv 192.168.1.68 --udp:x -p 22` | Unknown option: --udp:x | 1 |

### `--force-raw`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `force-raw` | `shiv 192.168.1.68 --force-raw--force-raw -p 22` | Unknown option: --force-raw--force-raw | 1 |
| `force-raw` | `shiv 192.168.1.68 ---force-raw -p 21` | Unknown option: ---force-raw | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-raw=x -p 22` | Unknown option: --force-raw=x | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-rawx -p 21` | Unknown option: --force-rawx | 1 |
| `force-raw` | `shiv 192.168.1.68 x--force-raw -p 21` | Cannot resolve 'x--force-raw' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 --FORCE-RAW -p 80` | Unknown option: --FORCE-RAW | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raw<br>--help' -p 80` | Unknown option: --force-raw<br>--help | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raw ' -p 21` | Unknown option: --force-raw  | 1 |
| `force-raw` | `shiv 192.168.1.68 ' --force-raw' -p 22` | Cannot resolve '--force-raw' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-ra -p 22` | Unknown option: --force-ra | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-raww -p 21` | Unknown option: --force-raww | 1 |
| `force-raw` | `shiv 192.168.1.68 __force_raw -p 21` | Cannot resolve '__force_raw' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 ''"'"'--force-raw'"'"'' -p 80` | Cannot resolve ''--force-raw'' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 '"--force-raw"' -p 22` | Cannot resolve '"--force-raw"' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raw;id' -p 22` | Unknown option: --force-raw;id | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raw$(id)' -p 21` | Unknown option: --force-raw$(id) | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-raw--force-raw--force-raw -p 80` | Unknown option: --force-raw--force-raw--force-raw | 1 |
| `force-raw` | `shiv 192.168.1.68 '	--force-raw' -p 80` | Cannot resolve '--force-raw' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raw​' -p 21` | Unknown option: --force-raw​ | 1 |
| `force-raw` | `shiv 192.168.1.68 '--force-raẃ' -p 80` | Unknown option: --force-raẃ | 1 |
| `force-raw` | `shiv 192.168.1.68 '‐‐force‐raw' -p 80` | Cannot resolve '‐‐force‐raw' at position 1 of CLI argument | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-raw/x -p 21` | Unknown option: --force-raw/x | 1 |
| `force-raw` | `shiv 192.168.1.68 --force-raw:x -p 22` | Unknown option: --force-raw:x | 1 |

### `--force-http`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `force-http` | `shiv 192.168.1.68 --force-http--force-http -p 21` | Unknown option: --force-http--force-http | 1 |
| `force-http` | `shiv 192.168.1.68 ---force-http -p 80` | Unknown option: ---force-http | 1 |
| `force-http` | `shiv 192.168.1.68 --force-http=x -p 22` | Unknown option: --force-http=x | 1 |
| `force-http` | `shiv 192.168.1.68 --force-httpx -p 21` | Unknown option: --force-httpx | 1 |
| `force-http` | `shiv 192.168.1.68 x--force-http -p 80` | Cannot resolve 'x--force-http' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 --FORCE-HTTP -p 80` | Unknown option: --FORCE-HTTP | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-http<br>--help' -p 22` | Unknown option: --force-http<br>--help | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-http ' -p 21` | Unknown option: --force-http  | 1 |
| `force-http` | `shiv 192.168.1.68 ' --force-http' -p 80` | Cannot resolve '--force-http' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 --force-htt -p 80` | Unknown option: --force-htt | 1 |
| `force-http` | `shiv 192.168.1.68 --force-httpp -p 22` | Unknown option: --force-httpp | 1 |
| `force-http` | `shiv 192.168.1.68 __force_http -p 21` | Cannot resolve '__force_http' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 ''"'"'--force-http'"'"'' -p 22` | Cannot resolve ''--force-http'' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 '"--force-http"' -p 21` | Cannot resolve '"--force-http"' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-http;id' -p 80` | Unknown option: --force-http;id | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-http$(id)' -p 21` | Unknown option: --force-http$(id) | 1 |
| `force-http` | `shiv 192.168.1.68 --force-http--force-http--force-http -p 80` | Unknown option: --force-http--force-http--force-http | 1 |
| `force-http` | `shiv 192.168.1.68 '	--force-http' -p 80` | Cannot resolve '--force-http' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-http​' -p 21` | Unknown option: --force-http​ | 1 |
| `force-http` | `shiv 192.168.1.68 '--force-httṕ' -p 21` | Unknown option: --force-httṕ | 1 |
| `force-http` | `shiv 192.168.1.68 '‐‐force‐http' -p 22` | Cannot resolve '‐‐force‐http' at position 1 of CLI argument | 1 |
| `force-http` | `shiv 192.168.1.68 --force-http/x -p 21` | Unknown option: --force-http/x | 1 |
| `force-http` | `shiv 192.168.1.68 --force-http:x -p 21` | Unknown option: --force-http:x | 1 |

### `--force-https`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `force-https` | `shiv 192.168.1.68 --force-https--force-https -p 80` | Unknown option: --force-https--force-https | 1 |
| `force-https` | `shiv 192.168.1.68 ---force-https -p 22` | Unknown option: ---force-https | 1 |
| `force-https` | `shiv 192.168.1.68 --force-https=x -p 22` | Unknown option: --force-https=x | 1 |
| `force-https` | `shiv 192.168.1.68 --force-httpsx -p 21` | Unknown option: --force-httpsx | 1 |
| `force-https` | `shiv 192.168.1.68 x--force-https -p 80` | Cannot resolve 'x--force-https' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 --FORCE-HTTPS -p 80` | Unknown option: --FORCE-HTTPS | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-https<br>--help' -p 80` | Unknown option: --force-https<br>--help | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-https ' -p 80` | Unknown option: --force-https  | 1 |
| `force-https` | `shiv 192.168.1.68 ' --force-https' -p 21` | Cannot resolve '--force-https' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 --force-httpss -p 22` | Unknown option: --force-httpss | 1 |
| `force-https` | `shiv 192.168.1.68 __force_https -p 22` | Cannot resolve '__force_https' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 ''"'"'--force-https'"'"'' -p 80` | Cannot resolve ''--force-https'' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 '"--force-https"' -p 22` | Cannot resolve '"--force-https"' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-https;id' -p 21` | Unknown option: --force-https;id | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-https$(id)' -p 22` | Unknown option: --force-https$(id) | 1 |
| `force-https` | `shiv 192.168.1.68 --force-https--force-https--force-https -p 21` | Unknown option: --force-https--force-https--force-https | 1 |
| `force-https` | `shiv 192.168.1.68 '	--force-https' -p 22` | Cannot resolve '--force-https' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-https​' -p 80` | Unknown option: --force-https​ | 1 |
| `force-https` | `shiv 192.168.1.68 '--force-httpś' -p 21` | Unknown option: --force-httpś | 1 |
| `force-https` | `shiv 192.168.1.68 '‐‐force‐https' -p 80` | Cannot resolve '‐‐force‐https' at position 1 of CLI argument | 1 |
| `force-https` | `shiv 192.168.1.68 --force-https/x -p 80` | Unknown option: --force-https/x | 1 |
| `force-https` | `shiv 192.168.1.68 --force-https:x -p 80` | Unknown option: --force-https:x | 1 |

### `--tls-verify`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `tls-verify` | `shiv 192.168.1.68 --tls-verify--tls-verify -p 80` | Unknown option: --tls-verify--tls-verify | 1 |
| `tls-verify` | `shiv 192.168.1.68 ---tls-verify -p 22` | Unknown option: ---tls-verify | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verify=x -p 22` | Unknown option: --tls-verify=x | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verifyx -p 22` | Unknown option: --tls-verifyx | 1 |
| `tls-verify` | `shiv 192.168.1.68 x--tls-verify -p 21` | Cannot resolve 'x--tls-verify' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 --TLS-VERIFY -p 22` | Unknown option: --TLS-VERIFY | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verify<br>--help' -p 21` | Unknown option: --tls-verify<br>--help | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verify ' -p 80` | Unknown option: --tls-verify  | 1 |
| `tls-verify` | `shiv 192.168.1.68 ' --tls-verify' -p 22` | Cannot resolve '--tls-verify' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verif -p 22` | Unknown option: --tls-verif | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verifyy -p 21` | Unknown option: --tls-verifyy | 1 |
| `tls-verify` | `shiv 192.168.1.68 __tls_verify -p 21` | Cannot resolve '__tls_verify' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 ''"'"'--tls-verify'"'"'' -p 21` | Cannot resolve ''--tls-verify'' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 '"--tls-verify"' -p 21` | Cannot resolve '"--tls-verify"' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verify;id' -p 22` | Unknown option: --tls-verify;id | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verify$(id)' -p 22` | Unknown option: --tls-verify$(id) | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verify--tls-verify--tls-verify -p 80` | Unknown option: --tls-verify--tls-verify--tls-verify | 1 |
| `tls-verify` | `shiv 192.168.1.68 '	--tls-verify' -p 80` | Cannot resolve '--tls-verify' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verify​' -p 21` | Unknown option: --tls-verify​ | 1 |
| `tls-verify` | `shiv 192.168.1.68 '--tls-verifý' -p 22` | Unknown option: --tls-verifý | 1 |
| `tls-verify` | `shiv 192.168.1.68 '‐‐tls‐verify' -p 80` | Cannot resolve '‐‐tls‐verify' at position 1 of CLI argument | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verify/x -p 80` | Unknown option: --tls-verify/x | 1 |
| `tls-verify` | `shiv 192.168.1.68 --tls-verify:x -p 80` | Unknown option: --tls-verify:x | 1 |

### `--verbose`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `verbose` | `shiv 192.168.1.68 --verbose--verbose -p 21` | Unknown option: --verbose--verbose | 1 |
| `verbose` | `shiv 192.168.1.68 ---verbose -p 21` | Unknown option: ---verbose | 1 |
| `verbose` | `shiv 192.168.1.68 --verbose=x -p 22` | Unknown option: --verbose=x | 1 |
| `verbose` | `shiv 192.168.1.68 --verbosex -p 21` | Unknown option: --verbosex | 1 |
| `verbose` | `shiv 192.168.1.68 x--verbose -p 22` | Cannot resolve 'x--verbose' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 --VERBOSE -p 22` | Unknown option: --VERBOSE | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbose<br>--help' -p 21` | Unknown option: --verbose<br>--help | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbose ' -p 80` | Unknown option: --verbose  | 1 |
| `verbose` | `shiv 192.168.1.68 ' --verbose' -p 21` | Cannot resolve '--verbose' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 --verbos -p 21` | Unknown option: --verbos | 1 |
| `verbose` | `shiv 192.168.1.68 --verbosee -p 22` | Unknown option: --verbosee | 1 |
| `verbose` | `shiv 192.168.1.68 __verbose -p 80` | Cannot resolve '__verbose' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 ''"'"'--verbose'"'"'' -p 21` | Cannot resolve ''--verbose'' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 '"--verbose"' -p 22` | Cannot resolve '"--verbose"' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbose;id' -p 21` | Unknown option: --verbose;id | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbose$(id)' -p 22` | Unknown option: --verbose$(id) | 1 |
| `verbose` | `shiv 192.168.1.68 --verbose--verbose--verbose -p 80` | Unknown option: --verbose--verbose--verbose | 1 |
| `verbose` | `shiv 192.168.1.68 '	--verbose' -p 80` | Cannot resolve '--verbose' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbose​' -p 80` | Unknown option: --verbose​ | 1 |
| `verbose` | `shiv 192.168.1.68 '--verbosé' -p 21` | Unknown option: --verbosé | 1 |
| `verbose` | `shiv 192.168.1.68 '‐‐verbose' -p 22` | Cannot resolve '‐‐verbose' at position 1 of CLI argument | 1 |
| `verbose` | `shiv 192.168.1.68 --verbose/x -p 80` | Unknown option: --verbose/x | 1 |
| `verbose` | `shiv 192.168.1.68 --verbose:x -p 22` | Unknown option: --verbose:x | 1 |

### `--ws`

_16 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `ws` | `shiv 192.168.1.68 --ws 1000 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws -1 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 1001 -p 22` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws -2147483648 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 2147483647 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 2147483648 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 4294967295 -p 22` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 4294967296 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 999999999999999999999999999999 -p 80` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws -999999999999999999999999999999 -p 22` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws 1e10 -p 22` | Window scale must be between 0.5 and 30.0 | 1 |
| `ws` | `shiv 192.168.1.68 --ws abc -p 21` | --ws: invalid numeric value | 1 |
| `ws` | `shiv 192.168.1.68 --ws '' -p 21` | --ws: invalid numeric value | 1 |
| `ws` | `shiv 192.168.1.68 --ws ' ' -p 21` | --ws: invalid numeric value | 1 |
| `ws` | `shiv 192.168.1.68 --ws - -p 80` | --ws: invalid numeric value | 1 |
| `ws` | `shiv 192.168.1.68 --ws + -p 22` | --ws: invalid numeric value | 1 |

### `--mss`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `mss` | `shiv 192.168.1.68 --mss -1 -p 80` | Invalid value for --mss: -1 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss -2147483648 -p 80` | Invalid value for --mss: -2147483648 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss 2147483647 -p 80` | Invalid value for --mss: 2147483647 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss 2147483648 -p 22` | Invalid value for --mss: 2147483648 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss 4294967295 -p 80` | Invalid value for --mss: 4294967295 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss 4294967296 -p 22` | Invalid value for --mss: 4294967296 (value exceeds uint16_t maximum) | 1 |
| `mss` | `shiv 192.168.1.68 --mss 999999999999999999999999999999 -p 80` | Invalid value for --mss: 999999999999999999999999999999 (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss -999999999999999999999999999999 -p 22` | Invalid value for --mss: -999999999999999999999999999999 (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss abc -p 22` | Invalid value for --mss: abc (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss '' -p 22` | Invalid value for --mss:  (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss ' ' -p 80` | Invalid value for --mss:   (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss - -p 80` | Invalid value for --mss: - (stoul) | 1 |
| `mss` | `shiv 192.168.1.68 --mss + -p 22` | Invalid value for --mss: + (stoul) | 1 |

### `--t`

_7 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `t` | `shiv 192.168.1.68 --t 999999999999999999999999999999 -p 80` | Invalid value for --t: 999999999999999999999999999999 (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t -999999999999999999999999999999 -p 80` | Invalid value for --t: -999999999999999999999999999999 (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t abc -p 80` | Invalid value for --t: abc (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t '' -p 21` | Invalid value for --t:  (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t ' ' -p 80` | Invalid value for --t:   (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t - -p 80` | Invalid value for --t: - (stoul) | 1 |
| `t` | `shiv 192.168.1.68 --t + -p 21` | Invalid value for --t: + (stoul) | 1 |

### `--tsecr`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `tsecr` | `shiv 192.168.1.68 --tsecr 0x -p 22` | Invalid TSecr value: 0x (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr 0xZZ -p 22` | Invalid TSecr value: 0xZZ (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr FF -p 22` | Invalid TSecr value: FF (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr ff -p 21` | Invalid TSecr value: ff (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr 0x1234567890ABCDEF1234 -p 80` | Invalid TSecr value: 0x1234567890ABCDEF1234 (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr '' -p 21` | Invalid TSecr value:  (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr ' ' -p 80` | Invalid TSecr value:   (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr '	' -p 22` | Invalid TSecr value: 	 (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr '<br>' -p 22` | Invalid TSecr value: <br> (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr '   	  <br>  ' -p 80` | Invalid TSecr value:    	  <br>   (stoul) | 1 |
| `tsecr` | `shiv 192.168.1.68 --tsecr '; rm -rf /tmp/nonexistent_marker' -p 21` | Invalid TSecr value: ; rm -rf /tmp/nonexistent_marker (stoul) | 1 |

### `--nops`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `nops` | `shiv 192.168.1.68 --nops 1000 -p 21` | NOPs count must be between 0 and 300 | 1 |
| `nops` | `shiv 192.168.1.68 --nops -1 -p 22` | NOPs count must be between 0 and 300 | 1 |
| `nops` | `shiv 192.168.1.68 --nops 1001 -p 22` | NOPs count must be between 0 and 300 | 1 |
| `nops` | `shiv 192.168.1.68 --nops -2147483648 -p 21` | NOPs count must be between 0 and 300 | 1 |
| `nops` | `shiv 192.168.1.68 --nops 2147483647 -p 80` | NOPs count must be between 0 and 300 | 1 |
| `nops` | `shiv 192.168.1.68 --nops 2147483648 -p 21` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops 4294967295 -p 22` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops 4294967296 -p 80` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops 999999999999999999999999999999 -p 21` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops -999999999999999999999999999999 -p 22` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops abc -p 22` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops '' -p 22` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops ' ' -p 21` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops - -p 21` | --nops: invalid numeric value | 1 |
| `nops` | `shiv 192.168.1.68 --nops + -p 21` | --nops: invalid numeric value | 1 |

### `--sack`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sack` | `shiv 192.168.1.68 --sack ON -p 80` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack OFF -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack onXXX -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack on,off -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack ' ' -p 80` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack invalidmode -p 80` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack -1 -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack none -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack all -p 22` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '	' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '<br>' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '   	  <br>  ' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '; rm -rf /tmp/nonexistent_marker' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '$(id)' -p 80` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '`id`' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '\|\| true' -p 21` | Invalid SACK value. Use 'on' or 'off' | 1 |
| `sack` | `shiv 192.168.1.68 --sack '& sleep 0 &' -p 80` | Invalid SACK value. Use 'on' or 'off' | 1 |

### `--tcp-mtcp`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcp--tcp-mtcp -p 80` | Unknown option: --tcp-mtcp--tcp-mtcp | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 ---tcp-mtcp -p 22` | Unknown option: ---tcp-mtcp | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcp=x -p 80` | Unknown option: --tcp-mtcp=x | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcpx -p 80` | Unknown option: --tcp-mtcpx | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 x--tcp-mtcp -p 22` | Cannot resolve 'x--tcp-mtcp' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --TCP-MTCP -p 80` | Unknown option: --TCP-MTCP | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcp<br>--help' -p 22` | Unknown option: --tcp-mtcp<br>--help | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcp ' -p 80` | Unknown option: --tcp-mtcp  | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 ' --tcp-mtcp' -p 80` | Cannot resolve '--tcp-mtcp' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtc -p 22` | Unknown option: --tcp-mtc | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcpp -p 22` | Unknown option: --tcp-mtcpp | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 __tcp_mtcp -p 21` | Cannot resolve '__tcp_mtcp' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 ''"'"'--tcp-mtcp'"'"'' -p 22` | Cannot resolve ''--tcp-mtcp'' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '"--tcp-mtcp"' -p 22` | Cannot resolve '"--tcp-mtcp"' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcp;id' -p 21` | Unknown option: --tcp-mtcp;id | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcp$(id)' -p 80` | Unknown option: --tcp-mtcp$(id) | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcp--tcp-mtcp--tcp-mtcp -p 22` | Unknown option: --tcp-mtcp--tcp-mtcp--tcp-mtcp | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '	--tcp-mtcp' -p 80` | Cannot resolve '--tcp-mtcp' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcp​' -p 21` | Unknown option: --tcp-mtcp​ | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '--tcp-mtcṕ' -p 80` | Unknown option: --tcp-mtcṕ | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 '‐‐tcp‐mtcp' -p 21` | Cannot resolve '‐‐tcp‐mtcp' at position 1 of CLI argument | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcp/x -p 80` | Unknown option: --tcp-mtcp/x | 1 |
| `tcp-mtcp` | `shiv 192.168.1.68 --tcp-mtcp:x -p 80` | Unknown option: --tcp-mtcp:x | 1 |

### `--tcp-ao`

_17 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao badN:1-2 -p 22` | Invalid --tcp-ao value: badN:1-2 | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao -1:1-2 -p 21` | Unknown option: -1:1-2 | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao 0: -p 22` | Invalid --tcp-ao value: 0: | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao :80 -p 80` | Invalid --tcp-ao value: :80 | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao :: -p 21` | Invalid --tcp-ao value: :: | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '' -p 80` | Invalid --tcp-ao value:  | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao ' ' -p 22` | Invalid --tcp-ao value:   | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '	' -p 80` | Invalid --tcp-ao value: 	 | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '<br>' -p 80` | Invalid --tcp-ao value:  | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '   	  <br>  ' -p 80` | Invalid --tcp-ao value:    	  <br>   | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '; rm -rf /tmp/nonexistent_marker' -p 21` | Invalid --tcp-ao value: ; rm -rf /tmp/nonexistent_marker | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '$(id)' -p 80` | Invalid --tcp-ao value: $(id) | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '`id`' -p 22` | Invalid --tcp-ao value: `id` | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '\|\| true' -p 21` | Invalid --tcp-ao value: \|\| true | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '& sleep 0 &' -p 80` | Invalid --tcp-ao value: & sleep 0 & | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '> /tmp/shiv_fuzz_touch' -p 80` | Invalid --tcp-ao value: > /tmp/shiv_fuzz_touch | 1 |
| `tcp-ao` | `shiv 192.168.1.68 --tcp-ao '$(reboot)' -p 80` | Invalid --tcp-ao value: $(reboot) | 1 |

### `--win-size`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `win-size` | `shiv 192.168.1.68 --win-size -1 -p 80` | Invalid value for --win-size: -1 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size -2147483648 -p 21` | Invalid value for --win-size: -2147483648 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size 2147483647 -p 80` | Invalid value for --win-size: 2147483647 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size 2147483648 -p 80` | Invalid value for --win-size: 2147483648 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size 4294967295 -p 21` | Invalid value for --win-size: 4294967295 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size 4294967296 -p 80` | Invalid value for --win-size: 4294967296 (value exceeds uint16_t maximum) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size 999999999999999999999999999999 -p 80` | Invalid value for --win-size: 999999999999999999999999999999 (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size -999999999999999999999999999999 -p 22` | Invalid value for --win-size: -999999999999999999999999999999 (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size abc -p 22` | Invalid value for --win-size: abc (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size '' -p 22` | Invalid value for --win-size:  (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size ' ' -p 80` | Invalid value for --win-size:   (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size - -p 21` | Invalid value for --win-size: - (stoul) | 1 |
| `win-size` | `shiv 192.168.1.68 --win-size + -p 21` | Invalid value for --win-size: + (stoul) | 1 |

### `--seq-num`

_10 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `seq-num` | `shiv 192.168.1.68 --seq-num -1 -p 21` | Sequence number must be between 0 and 4294967295 | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num -2147483648 -p 80` | Sequence number must be between 0 and 4294967295 | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num 4294967296 -p 22` | Sequence number must be between 0 and 4294967295 | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num 999999999999999999999999999999 -p 80` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num -999999999999999999999999999999 -p 22` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num abc -p 21` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num '' -p 21` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num ' ' -p 22` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num - -p 21` | --seq-num: invalid numeric value | 1 |
| `seq-num` | `shiv 192.168.1.68 --seq-num + -p 21` | --seq-num: invalid numeric value | 1 |

### `--inj-tfo-cookie` / `--inject-tfo-cookie`

_4 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `inj-tfo-cookie` | `shiv 192.168.1.68 --inj-tfo-cookie len:-1 -p 21` | TFO random length must be 1-253 bytes | 1 |
| `inj-tfo-cookie` | `shiv 192.168.1.68 --inj-tfo-cookie len:0 -p 22` | TFO random length must be 1-253 bytes | 1 |
| `inj-tfo-cookie` | `shiv 192.168.1.68 --inject-tfo-cookie len:-1 -p 21` | TFO random length must be 1-253 bytes | 1 |
| `inj-tfo-cookie` | `shiv 192.168.1.68 --inject-tfo-cookie len:0 -p 80` | TFO random length must be 1-253 bytes | 1 |

### `--split`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `split` | `shiv 192.168.1.68 --split--split -p 80` | Unknown option: --split--split | 1 |
| `split` | `shiv 192.168.1.68 ---split -p 80` | Unknown option: ---split | 1 |
| `split` | `shiv 192.168.1.68 --split=x -p 22` | Unknown option: --split=x | 1 |
| `split` | `shiv 192.168.1.68 --splitx -p 22` | Unknown option: --splitx | 1 |
| `split` | `shiv 192.168.1.68 x--split -p 80` | Cannot resolve 'x--split' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 --SPLIT -p 80` | Unknown option: --SPLIT | 1 |
| `split` | `shiv 192.168.1.68 '--split<br>--help' -p 21` | Unknown option: --split<br>--help | 1 |
| `split` | `shiv 192.168.1.68 '--split ' -p 22` | Unknown option: --split  | 1 |
| `split` | `shiv 192.168.1.68 ' --split' -p 22` | Cannot resolve '--split' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 --spli -p 80` | Unknown option: --spli | 1 |
| `split` | `shiv 192.168.1.68 --splitt -p 80` | Unknown option: --splitt | 1 |
| `split` | `shiv 192.168.1.68 __split -p 80` | Cannot resolve '__split' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 ''"'"'--split'"'"'' -p 22` | Cannot resolve ''--split'' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 '"--split"' -p 22` | Cannot resolve '"--split"' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 '--split;id' -p 80` | Unknown option: --split;id | 1 |
| `split` | `shiv 192.168.1.68 '--split$(id)' -p 80` | Unknown option: --split$(id) | 1 |
| `split` | `shiv 192.168.1.68 --split--split--split -p 21` | Unknown option: --split--split--split | 1 |
| `split` | `shiv 192.168.1.68 '	--split' -p 80` | Cannot resolve '--split' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 '--split​' -p 80` | Unknown option: --split​ | 1 |
| `split` | `shiv 192.168.1.68 '--split́' -p 22` | Unknown option: --split́ | 1 |
| `split` | `shiv 192.168.1.68 '‐‐split' -p 21` | Cannot resolve '‐‐split' at position 1 of CLI argument | 1 |
| `split` | `shiv 192.168.1.68 --split/x -p 80` | Unknown option: --split/x | 1 |
| `split` | `shiv 192.168.1.68 --split:x -p 22` | Unknown option: --split:x | 1 |

### `--rate`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rate` | `shiv 192.168.1.68 --rate 0:5555-6666 -p 80` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate 1:7000-8000 -p 22` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate 0:5555-6666,1:7000-8000 -p 22` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate badN:1-2 -p 80` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate 999:1-2 -p 80` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate -1:1-2 -p 22` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate 0:80,1:80,2:80,3:80,4:80,5:80,6:80 -p 80` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate 0: -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate :80 -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate :: -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate 0:0-0 -p 22` | --rate: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate` | `shiv 192.168.1.68 --rate ' ' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '	' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '<br>' -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '   	  <br>  ' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '; rm -rf /tmp/nonexistent_marker' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '$(id)' -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '`id`' -p 21` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '\|\| true' -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '& sleep 0 &' -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '> /tmp/shiv_fuzz_touch' -p 80` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |
| `rate` | `shiv 192.168.1.68 --rate '$(reboot)' -p 22` | --rate: use format TIME:MIN-MAX e.g. 500ms:300-500 | 1 |

### `--jitter`

_10 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `jitter` | `shiv 192.168.1.68 --jitter 0ms -p 80` | --jitter: time must be > 0 | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter -5ms -p 80` | Unknown option: -5ms | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter ms -p 22` | --jitter: missing numeric value before unit | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter 5 -p 21` | --jitter: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter 5MS -p 80` | --jitter: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter -1s -p 22` | Unknown option: -1s | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter '∞ms' -p 21` | --jitter: invalid numeric value '∞ms' | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter ' ' -p 80` | --jitter: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter '	' -p 21` | --jitter: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `jitter` | `shiv 192.168.1.68 --jitter '<br>' -p 80` | --jitter: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--batch-delay`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `batch-delay` | `shiv 192.168.1.68 --batch-delay 0ms -p 80` | --batch-delay: time must be > 0 | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay -5ms -p 21` | Unknown option: -5ms | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay ms -p 22` | --batch-delay: missing numeric value before unit | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay 5 -p 80` | --batch-delay: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay 5MS -p 80` | --batch-delay: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay -1s -p 80` | Unknown option: -1s | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay 10ms-5ms -p 21` | --batch-delay: min must be less than max | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay '∞ms' -p 80` | --batch-delay: invalid numeric value '∞ms' | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay ' ' -p 80` | --batch-delay: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay '	' -p 22` | --batch-delay: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay` | `shiv 192.168.1.68 --batch-delay '<br>' -p 22` | --batch-delay: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--bandwidth`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 0:5555-6666 -p 21` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 1:7000-8000 -p 22` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 0:5555-6666,1:7000-8000 -p 80` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth badN:1-2 -p 21` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 999:1-2 -p 80` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth -1:1-2 -p 21` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 0:80,1:80,2:80,3:80,4:80,5:80,6:80 -p 80` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 0: -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth :80 -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth :: -p 22` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '' -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth 0:0-0 -p 80` | --bandwidth: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth ' ' -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '	' -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '<br>' -p 22` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '   	  <br>  ' -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '; rm -rf /tmp/nonexistent_marker' -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '$(id)' -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '`id`' -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '\|\| true' -p 80` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '& sleep 0 &' -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '> /tmp/shiv_fuzz_touch' -p 21` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |
| `bandwidth` | `shiv 192.168.1.68 --bandwidth '$(reboot)' -p 22` | --bandwidth: use format TIME:BYTES e.g. 1s:500000 or 1s:2MB | 1 |

### `--rate-dyn-window`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window 0ms -p 22` | --rate-dyn-window: time must be > 0 | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window -5ms -p 22` | --rate-dyn-window: time must be > 0 | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window ms -p 21` | --rate-dyn-window: missing numeric value before unit | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window 5 -p 21` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window 5MS -p 22` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window -1s -p 21` | --rate-dyn-window: time must be > 0 | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window '∞ms' -p 22` | --rate-dyn-window: invalid numeric value '∞ms' | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window '' -p 22` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window ' ' -p 21` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window '	' -p 21` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `rate-dyn-window` | `shiv 192.168.1.68 --rate-dyn-window '<br>' -p 22` | --rate-dyn-window: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--rate-dyn-min`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 0 -p 21` | --rate-dyn-min: must be between 1 and 4294967295 | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 1000 -p 21` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min -1 -p 21` | --rate-dyn-min: must be a non-negative number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 1001 -p 22` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min -2147483648 -p 21` | --rate-dyn-min: must be a non-negative number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 2147483647 -p 80` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 2147483648 -p 22` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 4294967295 -p 21` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 4294967296 -p 21` | --rate-dyn-min: must be between 1 and 4294967295 | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 999999999999999999999999999999 -p 21` | --rate-dyn-min: invalid number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min -999999999999999999999999999999 -p 22` | --rate-dyn-min: must be a non-negative number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 0x10 -p 21` | --rate-dyn-min: must be between 1 and 4294967295 | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min abc -p 80` | --rate-dyn-min: invalid number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min '' -p 22` | --rate-dyn-min: invalid number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min ' ' -p 80` | --rate-dyn-min: invalid number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min - -p 80` | --rate-dyn-min: must be a non-negative number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min + -p 80` | --rate-dyn-min: invalid number | 1 |
| `rate-dyn-min` | `shiv 192.168.1.68 --rate-dyn-min 0x -p 22` | --rate-dyn-min: must be between 1 and 4294967295 | 1 |

### `--rate-dyn-max`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 0 -p 21` | --rate-dyn-max: must be between 1 and 4294967295 | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max -1 -p 21` | --rate-dyn-max: must be a non-negative number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max -2147483648 -p 80` | --rate-dyn-max: must be a non-negative number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 4294967296 -p 21` | --rate-dyn-max: must be between 1 and 4294967295 | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 999999999999999999999999999999 -p 80` | --rate-dyn-max: invalid number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max -999999999999999999999999999999 -p 21` | --rate-dyn-max: must be a non-negative number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 1e10 -p 22` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 0x10 -p 22` | --rate-dyn-max: must be between 1 and 4294967295 | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 010 -p 21` | --rate-dyn-min must be <= --rate-dyn-max | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max abc -p 21` | --rate-dyn-max: invalid number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max '' -p 22` | --rate-dyn-max: invalid number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max ' ' -p 80` | --rate-dyn-max: invalid number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max - -p 21` | --rate-dyn-max: must be a non-negative number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max + -p 22` | --rate-dyn-max: invalid number | 1 |
| `rate-dyn-max` | `shiv 192.168.1.68 --rate-dyn-max 0x -p 21` | --rate-dyn-max: must be between 1 and 4294967295 | 1 |

### `--batch-delay-dyn-min`

_19 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 0ms -p 80` | --batch-delay-dyn-min: time must be > 0 | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min -5ms -p 80` | --batch-delay-dyn-min: time must be > 0 | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5s -p 21` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5m -p 22` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5000000000ms -p 80` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min ms -p 80` | --batch-delay-dyn-min: missing numeric value before unit | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5 -p 80` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5xs -p 21` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5MS -p 80` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 1m30s -p 80` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min -1s -p 22` | --batch-delay-dyn-min: time must be > 0 | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 9999999s -p 80` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5us -p 80` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min 5ns -p 21` | --batch-delay-dyn-min must be <= --batch-delay-dyn-max | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min '∞ms' -p 21` | --batch-delay-dyn-min: invalid numeric value '∞ms' | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min '' -p 21` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min ' ' -p 80` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min '	' -p 21` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-min` | `shiv 192.168.1.68 --batch-delay-dyn-min '<br>' -p 80` | --batch-delay-dyn-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--batch-delay-dyn-max`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max 0ms -p 80` | --batch-delay-dyn-max: time must be > 0 | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max -5ms -p 22` | --batch-delay-dyn-max: time must be > 0 | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max ms -p 21` | --batch-delay-dyn-max: missing numeric value before unit | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max 5 -p 22` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max 5MS -p 21` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max -1s -p 21` | --batch-delay-dyn-max: time must be > 0 | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max '∞ms' -p 21` | --batch-delay-dyn-max: invalid numeric value '∞ms' | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max '' -p 80` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max ' ' -p 21` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max '	' -p 21` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `batch-delay-dyn-max` | `shiv 192.168.1.68 --batch-delay-dyn-max '<br>' -p 21` | --batch-delay-dyn-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--buf-peak`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `buf-peak` | `shiv 192.168.1.68 --buf-peak 0.0 -p 80` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak -1.0 -p 21` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak 0 -p 21` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak -1 -p 21` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak 0.00000001 -p 80` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak 1e400 -p 21` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak -1e400 -p 21` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak nan -p 22` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak inf -p 80` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak -inf -p 80` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak '٫5' -p 21` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak '  0.5  ' -p 80` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak +0.5 -p 21` | --buf-peak: must be a finite number between 1.0 and 20.0 | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak abc -p 21` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak '' -p 80` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak ' ' -p 22` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak '	' -p 80` | --buf-peak: invalid number | 1 |
| `buf-peak` | `shiv 192.168.1.68 --buf-peak '<br>' -p 21` | --buf-peak: invalid number | 1 |

### `--batch-settle`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `batch-settle` | `shiv 192.168.1.68 --batch-settle -1 -p 21` | --batch-settle: must be a non-negative number | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle -2147483648 -p 80` | --batch-settle: must be a non-negative number | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle 2147483647 -p 80` | --batch-settle: must be <= 5000000 (us) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle 2147483648 -p 21` | --batch-settle: must be <= 5000000 (us) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle 4294967295 -p 22` | --batch-settle: must be <= 5000000 (us) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle 4294967296 -p 22` | --batch-settle: must be <= 5000000 (us) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle 999999999999999999999999999999 -p 22` | --batch-settle: invalid number (microseconds) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle -999999999999999999999999999999 -p 80` | --batch-settle: must be a non-negative number | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle abc -p 21` | --batch-settle: invalid number (microseconds) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle '' -p 80` | --batch-settle: invalid number (microseconds) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle ' ' -p 22` | --batch-settle: invalid number (microseconds) | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle - -p 21` | --batch-settle: must be a non-negative number | 1 |
| `batch-settle` | `shiv 192.168.1.68 --batch-settle + -p 22` | --batch-settle: invalid number (microseconds) | 1 |

### `--sqpoll-threshold`

_9 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold -1 -p 22` | --sqpoll-threshold: must be a non-negative number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold -2147483648 -p 21` | --sqpoll-threshold: must be a non-negative number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold 999999999999999999999999999999 -p 80` | --sqpoll-threshold: invalid number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold -999999999999999999999999999999 -p 22` | --sqpoll-threshold: must be a non-negative number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold abc -p 80` | --sqpoll-threshold: invalid number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold '' -p 22` | --sqpoll-threshold: invalid number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold ' ' -p 80` | --sqpoll-threshold: invalid number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold - -p 22` | --sqpoll-threshold: must be a non-negative number | 1 |
| `sqpoll-threshold` | `shiv 192.168.1.68 --sqpoll-threshold + -p 80` | --sqpoll-threshold: invalid number | 1 |

### `--sqpoll`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `sqpoll` | `shiv 192.168.1.68 --sqpoll--sqpoll -p 22` | Unknown option: --sqpoll--sqpoll | 1 |
| `sqpoll` | `shiv 192.168.1.68 ---sqpoll -p 21` | Unknown option: ---sqpoll | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpoll=x -p 21` | Unknown option: --sqpoll=x | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpollx -p 22` | Unknown option: --sqpollx | 1 |
| `sqpoll` | `shiv 192.168.1.68 x--sqpoll -p 21` | Cannot resolve 'x--sqpoll' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 --SQPOLL -p 80` | Unknown option: --SQPOLL | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpoll<br>--help' -p 21` | Unknown option: --sqpoll<br>--help | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpoll ' -p 80` | Unknown option: --sqpoll  | 1 |
| `sqpoll` | `shiv 192.168.1.68 ' --sqpoll' -p 22` | Cannot resolve '--sqpoll' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpol -p 22` | Unknown option: --sqpol | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpolll -p 80` | Unknown option: --sqpolll | 1 |
| `sqpoll` | `shiv 192.168.1.68 __sqpoll -p 21` | Cannot resolve '__sqpoll' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 ''"'"'--sqpoll'"'"'' -p 21` | Cannot resolve ''--sqpoll'' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 '"--sqpoll"' -p 22` | Cannot resolve '"--sqpoll"' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpoll;id' -p 21` | Unknown option: --sqpoll;id | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpoll$(id)' -p 80` | Unknown option: --sqpoll$(id) | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpoll--sqpoll--sqpoll -p 22` | Unknown option: --sqpoll--sqpoll--sqpoll | 1 |
| `sqpoll` | `shiv 192.168.1.68 '	--sqpoll' -p 21` | Cannot resolve '--sqpoll' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpoll​' -p 21` | Unknown option: --sqpoll​ | 1 |
| `sqpoll` | `shiv 192.168.1.68 '--sqpolĺ' -p 21` | Unknown option: --sqpolĺ | 1 |
| `sqpoll` | `shiv 192.168.1.68 '‐‐sqpoll' -p 22` | Cannot resolve '‐‐sqpoll' at position 1 of CLI argument | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpoll/x -p 21` | Unknown option: --sqpoll/x | 1 |
| `sqpoll` | `shiv 192.168.1.68 --sqpoll:x -p 21` | Unknown option: --sqpoll:x | 1 |

### `--rcv-uring`

_14 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring 3 -p 80` | Invalid receive uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring 0 -p 22` | Invalid receive uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring -1 -p 80` | Invalid receive uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring 8192 -p 22` | Invalid receive uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '' -p 22` | Invalid value for --rcv-uring:  (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring ' ' -p 80` | Invalid value for --rcv-uring:   (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring invalidmode -p 22` | Invalid value for --rcv-uring: invalidmode (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring none -p 80` | Invalid value for --rcv-uring: none (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring all -p 22` | Invalid value for --rcv-uring: all (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '	' -p 21` | Invalid value for --rcv-uring: 	 (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '<br>' -p 22` | Invalid value for --rcv-uring: <br> (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '   	  <br>  ' -p 21` | Invalid value for --rcv-uring:    	  <br>   (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '; rm -rf /tmp/nonexistent_marker' -p 21` | Invalid value for --rcv-uring: ; rm -rf /tmp/nonexistent_marker (stoul) | 1 |
| `rcv-uring` | `shiv 192.168.1.68 --rcv-uring '$(id)' -p 80` | Invalid value for --rcv-uring: $(id) (stoul) | 1 |

### `--send-uring`

_14 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `send-uring` | `shiv 192.168.1.68 --send-uring 3 -p 80` | Invalid send uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring 0 -p 22` | Invalid send uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring -1 -p 80` | Invalid send uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring 8192 -p 21` | Invalid send uring depth. Allowed values: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '' -p 80` | Invalid value for --send-uring:  (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring ' ' -p 80` | Invalid value for --send-uring:   (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring invalidmode -p 22` | Invalid value for --send-uring: invalidmode (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring none -p 80` | Invalid value for --send-uring: none (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring all -p 22` | Invalid value for --send-uring: all (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '	' -p 80` | Invalid value for --send-uring: 	 (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '<br>' -p 22` | Invalid value for --send-uring: <br> (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '   	  <br>  ' -p 22` | Invalid value for --send-uring:    	  <br>   (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '; rm -rf /tmp/nonexistent_marker' -p 80` | Invalid value for --send-uring: ; rm -rf /tmp/nonexistent_marker (stoul) | 1 |
| `send-uring` | `shiv 192.168.1.68 --send-uring '$(id)' -p 22` | Invalid value for --send-uring: $(id) (stoul) | 1 |

### `--rcvbuf`

_19 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 1g -p 22` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 0 -p 80` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf -1 -p 22` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 999999999999g -p 80` | Invalid receive buffer size: 999999999999 (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf abc -p 21` | Invalid receive buffer size: abc (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 1G -p 22` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 999999999999G -p 21` | Invalid receive buffer size: 999999999999 (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf ABC -p 21` | Invalid receive buffer size: ABC (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 128kXXX -p 80` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf 128k,2m,1g,0,-1,999999999999g,128K,abc -p 22` | Receive buffer size must be between 1KB and 100MB | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf '' -p 80` | Invalid receive buffer size:  (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf ' ' -p 21` | Invalid receive buffer size:   (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf invalidmode -p 21` | Invalid receive buffer size: invalidmode (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf none -p 80` | Invalid receive buffer size: none (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf all -p 21` | Invalid receive buffer size: all (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf '	' -p 21` | Invalid receive buffer size: 	 (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf '<br>' -p 80` | Invalid receive buffer size: <br> (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf '   	  <br>  ' -p 21` | Invalid receive buffer size:    	  <br>   (use format: 128k, 2m, 1g, or plain bytes) | 1 |
| `rcvbuf` | `shiv 192.168.1.68 --rcvbuf '; rm -rf /tmp/nonexistent_marker' -p 21` | Invalid receive buffer size: ; rm -rf /tmp/nonexistent_marker (use format: 128k, 2m, 1g, or plain bytes) | 1 |

### `-b`

_24 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `b` | `shiv 192.168.1.68 -b 0 -p 80` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 1000 -p 80` | Batch size (-b 1000) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b -1 -p 80` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 1001 -p 80` | Batch size (-b 1001) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b -2147483648 -p 80` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 2147483647 -p 22` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 2147483648 -p 21` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 4294967295 -p 80` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 4294967296 -p 22` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 999999999999999999999999999999 -p 21` | Invalid batch size: 999999999999999999999999999999 (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b -999999999999999999999999999999 -p 22` | Invalid batch size: -999999999999999999999999999999 (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b 0x10 -p 21` | Batch size must be between 1 and 65535 | 1 |
| `b` | `shiv 192.168.1.68 -b 010 -p 21` | Batch size (-b 10) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b +80 -p 22` | Batch size (-b 80) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b 80.0 -p 80` | Batch size (-b 80) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b 80,000 -p 21` | Batch size (-b 80) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b ' 80 ' -p 80` | Batch size (-b 80) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b '80	' -p 21` | Batch size (-b 80) must be equal to or less than the number of ports scanned (1) | 1 |
| `b` | `shiv 192.168.1.68 -b abc -p 21` | Invalid batch size: abc (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b '' -p 22` | Invalid batch size:  (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b ' ' -p 21` | Invalid batch size:   (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b - -p 22` | Invalid batch size: - (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b + -p 80` | Invalid batch size: + (stoul) | 1 |
| `b` | `shiv 192.168.1.68 -b 0x -p 22` | Batch size must be between 1 and 65535 | 1 |

### `--set-rtt`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `set-rtt` | `shiv 192.168.1.68 --set-rtt 0ms -p 80` | --set-rtt: value must be between 1ms and 10000ms | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt -5ms -p 21` | --set-rtt: value must be between 1ms and 10000ms | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt 5000000000ms -p 22` | --set-rtt: value must be between 1ms and 10000ms | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt ms -p 22` | --set-rtt: invalid numeric value 'ms' | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt -1s -p 22` | --set-rtt: value must be between 1ms and 10000ms | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt 9999999s -p 22` | --set-rtt: value must be between 1ms and 10000ms | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt '∞ms' -p 80` | --set-rtt: invalid numeric value '∞ms' | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt '' -p 22` | --set-rtt: invalid numeric value '' | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt ' ' -p 21` | --set-rtt: invalid numeric value ' ' | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt '	' -p 21` | --set-rtt: invalid numeric value '	' | 1 |
| `set-rtt` | `shiv 192.168.1.68 --set-rtt '<br>' -p 80` | --set-rtt: invalid numeric value '<br>' | 1 |

### `--port-timeout`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 700ms-5ms -p 22` | --port-timeout: min must be >= 1 and min <= max | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 0ms-0ms -p 80` | --port-timeout: min must be >= 1 and min <= max | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout -5ms-10ms -p 80` | --port-timeout: min must be >= 1 and min <= max | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5ms- -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout -700ms -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout abc-def -p 21` | --port-timeout: invalid numeric value 'abc' | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5ms:700ms -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5ms -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 0ms -p 80` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout -5ms -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5s -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5m -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5000000000ms -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout ms -p 80` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5 -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5xs -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout '5 ms' -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5MS -p 80` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 5.5ms -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 1m30s -p 21` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout -1s -p 80` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |
| `port-timeout` | `shiv 192.168.1.68 --port-timeout 9999999s -p 22` | --port-timeout: use format min-max e.g. 5ms-700ms or 5-700 | 1 |

### `--retry-delay-min`

_19 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 0ms -p 22` | --retry-delay-min: time must be > 0 | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min -5ms -p 80` | --retry-delay-min: time must be > 0 | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5s -p 21` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5m -p 80` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5000000000ms -p 22` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min ms -p 21` | --retry-delay-min: missing numeric value before unit | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5 -p 21` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5xs -p 22` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5MS -p 21` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 1m30s -p 80` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min -1s -p 21` | --retry-delay-min: time must be > 0 | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 9999999s -p 22` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5us -p 80` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min 5ns -p 21` | --retry-delay-min must be <= --retry-delay-max | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min '∞ms' -p 22` | --retry-delay-min: invalid numeric value '∞ms' | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min '' -p 21` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min ' ' -p 22` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min '	' -p 22` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-min` | `shiv 192.168.1.68 --retry-delay-min '<br>' -p 21` | --retry-delay-min: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--retry-delay-max`

_11 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max 0ms -p 22` | --retry-delay-max: time must be > 0 | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max -5ms -p 21` | --retry-delay-max: time must be > 0 | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max ms -p 22` | --retry-delay-max: missing numeric value before unit | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max 5 -p 80` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max 5MS -p 22` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max -1s -p 22` | --retry-delay-max: time must be > 0 | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max '∞ms' -p 80` | --retry-delay-max: invalid numeric value '∞ms' | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max '' -p 22` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max ' ' -p 80` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max '	' -p 80` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |
| `retry-delay-max` | `shiv 192.168.1.68 --retry-delay-max '<br>' -p 80` | --retry-delay-max: unknown time unit (use ms, s, or m) e.g. 500ms, 2s, 1m | 1 |

### `--retry-delay-floor-div`

_15 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 0 -p 21` | --retry-delay-floor-div: must be >= 1 | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div -1 -p 80` | --retry-delay-floor-div: must be >= 1 | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div -2147483648 -p 21` | --retry-delay-floor-div: must be >= 1 | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 2147483648 -p 80` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 4294967295 -p 80` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 4294967296 -p 21` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 999999999999999999999999999999 -p 22` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div -999999999999999999999999999999 -p 21` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 0x10 -p 22` | --retry-delay-floor-div: must be >= 1 | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div abc -p 21` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div '' -p 22` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div ' ' -p 80` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div - -p 22` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div + -p 22` | --retry-delay-floor-div: invalid number | 1 |
| `retry-delay-floor-div` | `shiv 192.168.1.68 --retry-delay-floor-div 0x -p 21` | --retry-delay-floor-div: must be >= 1 | 1 |

### `--cong-curve`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `cong-curve` | `shiv 192.168.1.68 --cong-curve 0.0 -p 80` | --cong-curve: must be > 0 | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve -1.0 -p 21` | --cong-curve: must be > 0 | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve 0 -p 22` | --cong-curve: must be > 0 | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve -1 -p 80` | --cong-curve: must be > 0 | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve 1e400 -p 21` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve -1e400 -p 22` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve -inf -p 80` | --cong-curve: must be > 0 | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve '٫5' -p 21` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve abc -p 21` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve '' -p 80` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve ' ' -p 21` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve '	' -p 22` | --cong-curve: invalid number | 1 |
| `cong-curve` | `shiv 192.168.1.68 --cong-curve '<br>' -p 80` | --cong-curve: invalid number | 1 |

### `--cong-alpha-up`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 0.0 -p 21` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up -1.0 -p 22` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 2.0 -p 22` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 0 -p 80` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up -1 -p 21` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 1e400 -p 80` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up -1e400 -p 80` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 3.14159265358979 -p 80` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up nan -p 80` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up inf -p 22` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up -inf -p 80` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up '٫5' -p 80` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up 0x1p3 -p 21` | --cong-alpha-up: must be a finite number in (0,1] | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up abc -p 80` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up '' -p 21` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up ' ' -p 21` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up '	' -p 22` | --cong-alpha-up: invalid number | 1 |
| `cong-alpha-up` | `shiv 192.168.1.68 --cong-alpha-up '<br>' -p 22` | --cong-alpha-up: invalid number | 1 |

### `--cong-alpha-down`

_18 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 0.0 -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down -1.0 -p 80` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 2.0 -p 80` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 0 -p 80` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down -1 -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 1e400 -p 22` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down -1e400 -p 80` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 3.14159265358979 -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down nan -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down inf -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down -inf -p 21` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down '٫5' -p 80` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down 0x1p3 -p 22` | --cong-alpha-down: must be a finite number in (0,1] | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down abc -p 80` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down '' -p 22` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down ' ' -p 21` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down '	' -p 22` | --cong-alpha-down: invalid number | 1 |
| `cong-alpha-down` | `shiv 192.168.1.68 --cong-alpha-down '<br>' -p 21` | --cong-alpha-down: invalid number | 1 |

### `--rto-mult`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 0 -p 80` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 1000 -p 80` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult -1 -p 22` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 1001 -p 21` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult -2147483648 -p 80` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 2147483647 -p 21` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 2147483648 -p 80` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 4294967295 -p 21` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 4294967296 -p 21` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 999999999999999999999999999999 -p 22` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult -999999999999999999999999999999 -p 22` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 0x10 -p 80` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult +80 -p 21` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 80.0 -p 22` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 80,000 -p 21` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult ' 80 ' -p 80` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult '80	' -p 22` | --rto-mult: must be between 1 and 64 | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult abc -p 22` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult '' -p 22` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult ' ' -p 80` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult - -p 21` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult + -p 80` | --rto-mult: invalid number | 1 |
| `rto-mult` | `shiv 192.168.1.68 --rto-mult 0x -p 21` | --rto-mult: must be between 1 and 64 | 1 |

### `--rto-pad1`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 -1 -p 21` | --rto-pad1: must be between 0 and 10000 (ms) | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 -2147483648 -p 80` | --rto-pad1: must be between 0 and 10000 (ms) | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 2147483647 -p 22` | --rto-pad1: must be between 0 and 10000 (ms) | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 2147483648 -p 22` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 4294967295 -p 80` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 4294967296 -p 80` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 999999999999999999999999999999 -p 80` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 -999999999999999999999999999999 -p 22` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 abc -p 21` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 '' -p 80` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 ' ' -p 80` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 - -p 22` | --rto-pad1: invalid number | 1 |
| `rto-pad1` | `shiv 192.168.1.68 --rto-pad1 + -p 21` | --rto-pad1: invalid number | 1 |

### `--rto-pad2`

_13 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 -1 -p 80` | --rto-pad2: must be between 0 and 10000 (ms) | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 -2147483648 -p 22` | --rto-pad2: must be between 0 and 10000 (ms) | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 2147483647 -p 22` | --rto-pad2: must be between 0 and 10000 (ms) | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 2147483648 -p 21` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 4294967295 -p 80` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 4294967296 -p 80` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 999999999999999999999999999999 -p 22` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 -999999999999999999999999999999 -p 22` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 abc -p 80` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 '' -p 21` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 ' ' -p 21` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 - -p 21` | --rto-pad2: invalid number | 1 |
| `rto-pad2` | `shiv 192.168.1.68 --rto-pad2 + -p 80` | --rto-pad2: invalid number | 1 |

### `--retry-sport`

_17 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 0 -p 22` | --retry-sport: port must be 1-65535 | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport -1 -p 21` | Invalid value for --retry-sport: -1 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 65536 -p 22` | Invalid value for --retry-sport: 65536 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport -2147483648 -p 22` | Invalid value for --retry-sport: -2147483648 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 2147483647 -p 21` | Invalid value for --retry-sport: 2147483647 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 2147483648 -p 21` | Invalid value for --retry-sport: 2147483648 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 4294967295 -p 22` | Invalid value for --retry-sport: 4294967295 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 4294967296 -p 80` | Invalid value for --retry-sport: 4294967296 (value exceeds uint16_t maximum) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 999999999999999999999999999999 -p 21` | Invalid value for --retry-sport: 999999999999999999999999999999 (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport -999999999999999999999999999999 -p 21` | Invalid value for --retry-sport: -999999999999999999999999999999 (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 0x10 -p 80` | --retry-sport: port must be 1-65535 | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport abc -p 21` | Invalid value for --retry-sport: abc (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport '' -p 80` | Invalid value for --retry-sport:  (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport ' ' -p 80` | Invalid value for --retry-sport:   (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport - -p 22` | Invalid value for --retry-sport: - (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport + -p 22` | Invalid value for --retry-sport: + (stoul) | 1 |
| `retry-sport` | `shiv 192.168.1.68 --retry-sport 0x -p 21` | --retry-sport: port must be 1-65535 | 1 |

### `-G`

_22 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `G` | `shiv 192.168.1.68 -G-G -p 22` | Unknown option: -G-G | 1 |
| `G` | `shiv 192.168.1.68 --G -p 22` | Unknown option: --G | 1 |
| `G` | `shiv 192.168.1.68 -G=x -p 21` | Unknown option: -G=x | 1 |
| `G` | `shiv 192.168.1.68 -Gx -p 22` | Unknown option: -Gx | 1 |
| `G` | `shiv 192.168.1.68 x-G -p 80` | Cannot resolve 'x-G' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 -g -p 22` | -g: expected a single port number, not a range (got '-p') | 1 |
| `G` | `shiv 192.168.1.68 '-G<br>--help' -p 80` | Unknown option: -G<br>--help | 1 |
| `G` | `shiv 192.168.1.68 '-G ' -p 80` | Unknown option: -G  | 1 |
| `G` | `shiv 192.168.1.68 ' -G' -p 21` | Cannot resolve '-G' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 -GG -p 22` | Unknown option: -GG | 1 |
| `G` | `shiv 192.168.1.68 _G -p 80` | Cannot resolve '_G' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 ''"'"'-G'"'"'' -p 22` | Cannot resolve ''-G'' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 '"-G"' -p 80` | Cannot resolve '"-G"' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 '-G;id' -p 80` | Unknown option: -G;id | 1 |
| `G` | `shiv 192.168.1.68 '-G$(id)' -p 22` | Unknown option: -G$(id) | 1 |
| `G` | `shiv 192.168.1.68 -G-G-G -p 80` | Unknown option: -G-G-G | 1 |
| `G` | `shiv 192.168.1.68 '	-G' -p 80` | Cannot resolve '-G' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 '-G​' -p 21` | Unknown option: -G​ | 1 |
| `G` | `shiv 192.168.1.68 '-Ǵ' -p 80` | Unknown option: -Ǵ | 1 |
| `G` | `shiv 192.168.1.68 '‐G' -p 22` | Cannot resolve '‐G' at position 1 of CLI argument | 1 |
| `G` | `shiv 192.168.1.68 -G/x -p 80` | Unknown option: -G/x | 1 |
| `G` | `shiv 192.168.1.68 -G:x -p 22` | Unknown option: -G:x | 1 |

### `--interface`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `interface` | `shiv 192.168.1.68 --interface normal_value -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface ' ' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '	' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '<br>' -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '   	  <br>  ' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '; rm -rf /tmp/nonexistent_marker' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '$(id)' -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '`id`' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '\|\| true' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '& sleep 0 &' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '> /tmp/shiv_fuzz_touch' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '$(reboot)' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '\|touch /tmp/x' -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '<br>--help' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '<br>-sS' -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface %s%s%s%s -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface %n%n%n%n -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface %x%x%x%x -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '{0}{1}{2}' -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '${jndi:ldap://x}' -p 80` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface '{{7*7}}' -p 21` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |
| `interface` | `shiv 192.168.1.68 --interface ../../../../etc/passwd -p 22` | ioctl SIOCGIFADDR: No such device (interface does not exist or down) | 1 |

### `--grep`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `grep` | `shiv 192.168.1.68 --grep--grep -p 21` | Unknown option: --grep--grep | 1 |
| `grep` | `shiv 192.168.1.68 ---grep -p 21` | Unknown option: ---grep | 1 |
| `grep` | `shiv 192.168.1.68 --grep=x -p 22` | Unknown option: --grep=x | 1 |
| `grep` | `shiv 192.168.1.68 --grepx -p 21` | Unknown option: --grepx | 1 |
| `grep` | `shiv 192.168.1.68 x--grep -p 22` | Cannot resolve 'x--grep' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 --GREP -p 21` | Unknown option: --GREP | 1 |
| `grep` | `shiv 192.168.1.68 '--grep<br>--help' -p 22` | Unknown option: --grep<br>--help | 1 |
| `grep` | `shiv 192.168.1.68 '--grep ' -p 80` | Unknown option: --grep  | 1 |
| `grep` | `shiv 192.168.1.68 ' --grep' -p 22` | Cannot resolve '--grep' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 --gre -p 80` | Unknown option: --gre | 1 |
| `grep` | `shiv 192.168.1.68 --grepp -p 80` | Unknown option: --grepp | 1 |
| `grep` | `shiv 192.168.1.68 __grep -p 22` | Cannot resolve '__grep' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 ''"'"'--grep'"'"'' -p 22` | Cannot resolve ''--grep'' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 '"--grep"' -p 22` | Cannot resolve '"--grep"' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 '--grep;id' -p 80` | Unknown option: --grep;id | 1 |
| `grep` | `shiv 192.168.1.68 '--grep$(id)' -p 22` | Unknown option: --grep$(id) | 1 |
| `grep` | `shiv 192.168.1.68 --grep--grep--grep -p 22` | Unknown option: --grep--grep--grep | 1 |
| `grep` | `shiv 192.168.1.68 '	--grep' -p 21` | Cannot resolve '--grep' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 '--grep​' -p 22` | Unknown option: --grep​ | 1 |
| `grep` | `shiv 192.168.1.68 '--greṕ' -p 80` | Unknown option: --greṕ | 1 |
| `grep` | `shiv 192.168.1.68 '‐‐grep' -p 21` | Cannot resolve '‐‐grep' at position 1 of CLI argument | 1 |
| `grep` | `shiv 192.168.1.68 --grep/x -p 80` | Unknown option: --grep/x | 1 |
| `grep` | `shiv 192.168.1.68 --grep:x -p 21` | Unknown option: --grep:x | 1 |

### `--traceroute`

_24 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `traceroute` | `shiv 192.168.1.68 --traceroute -p 80` | Error: -Pn and -p are not valid together with --traceroute on its own.<br>  Use --traceroute alone to trace only, or add a scan flag (e.g. -sS) to run a scan and a traceroute together. | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroute--traceroute -p 80` | Unknown option: --traceroute--traceroute | 1 |
| `traceroute` | `shiv 192.168.1.68 ---traceroute -p 80` | Unknown option: ---traceroute | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroute=x -p 80` | Unknown option: --traceroute=x | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroutex -p 21` | Unknown option: --traceroutex | 1 |
| `traceroute` | `shiv 192.168.1.68 x--traceroute -p 21` | Cannot resolve 'x--traceroute' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 --TRACEROUTE -p 22` | Unknown option: --TRACEROUTE | 1 |
| `traceroute` | `shiv 192.168.1.68 '--traceroute<br>--help' -p 22` | Unknown option: --traceroute<br>--help | 1 |
| `traceroute` | `shiv 192.168.1.68 '--traceroute ' -p 80` | Unknown option: --traceroute  | 1 |
| `traceroute` | `shiv 192.168.1.68 ' --traceroute' -p 21` | Cannot resolve '--traceroute' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 --tracerout -p 80` | Unknown option: --tracerout | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroutee -p 21` | Unknown option: --traceroutee | 1 |
| `traceroute` | `shiv 192.168.1.68 __traceroute -p 21` | Cannot resolve '__traceroute' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 ''"'"'--traceroute'"'"'' -p 21` | Cannot resolve ''--traceroute'' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 '"--traceroute"' -p 22` | Cannot resolve '"--traceroute"' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 '--traceroute;id' -p 80` | Unknown option: --traceroute;id | 1 |
| `traceroute` | `shiv 192.168.1.68 '--traceroute$(id)' -p 21` | Unknown option: --traceroute$(id) | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroute--traceroute--traceroute -p 80` | Unknown option: --traceroute--traceroute--traceroute | 1 |
| `traceroute` | `shiv 192.168.1.68 '	--traceroute' -p 21` | Cannot resolve '--traceroute' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 '--traceroute​' -p 80` | Unknown option: --traceroute​ | 1 |
| `traceroute` | `shiv 192.168.1.68 '--tracerouté' -p 80` | Unknown option: --tracerouté | 1 |
| `traceroute` | `shiv 192.168.1.68 '‐‐traceroute' -p 80` | Cannot resolve '‐‐traceroute' at position 1 of CLI argument | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroute/x -p 21` | Unknown option: --traceroute/x | 1 |
| `traceroute` | `shiv 192.168.1.68 --traceroute:x -p 21` | Unknown option: --traceroute:x | 1 |

### `--enum`

_20 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `enum` | `shiv 192.168.1.68 --enum trail:abc123 -p 21` | API Lookup          : no subdomains found or API request failed | 1 |
| `enum` | `shiv 192.168.1.68 --enum shodan,trail:x,dns -p 22` | API Lookup          : no subdomains found or API request failed | 1 |
| `enum` | `shiv 192.168.1.68 --enum bogus -p 80` | --enum: unknown module 'bogus' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum SHODAN -p 21` | --enum: unknown module 'SHODAN' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum DNS -p 21` | --enum: unknown module 'DNS' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum TRAIL:ABC123 -p 80` | --enum: unknown module 'TRAIL:ABC123' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum SHODAN,DNS -p 22` | --enum: unknown module 'SHODAN' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum SHODAN,TRAIL:X,DNS -p 22` | --enum: unknown module 'SHODAN' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum BOGUS -p 80` | --enum: unknown module 'BOGUS' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum shodanXXX -p 22` | --enum: unknown module 'shodanXXX' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum shodan,dns,trail:abc123,shodan,dns,shodan,trail:x,dns,bogus -p 80` | --enum: unknown module 'bogus' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum '' -p 80` | --enum requires at least one of: shodan, dns, trail:<key> (e.g. --enum shodan,dns,trail:mykey) | 1 |
| `enum` | `shiv 192.168.1.68 --enum ' ' -p 21` | --enum requires at least one of: shodan, dns, trail:<key> (e.g. --enum shodan,dns,trail:mykey) | 1 |
| `enum` | `shiv 192.168.1.68 --enum invalidmode -p 21` | --enum: unknown module 'invalidmode' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum 0 -p 80` | --enum: unknown module '0' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum -1 -p 21` | --enum: unknown module '-1' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum none -p 21` | --enum: unknown module 'none' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum all -p 21` | --enum: unknown module 'all' (expected shodan, dns, or trail:<key>) | 1 |
| `enum` | `shiv 192.168.1.68 --enum '	' -p 21` | --enum requires at least one of: shodan, dns, trail:<key> (e.g. --enum shodan,dns,trail:mykey) | 1 |
| `enum` | `shiv 192.168.1.68 --enum '<br>' -p 21` | --enum requires at least one of: shodan, dns, trail:<key> (e.g. --enum shodan,dns,trail:mykey) | 1 |

### `--debug`

_17 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `debug` | `shiv 192.168.1.68 --debug tll -p 22` | Invalid --debug token 'tll'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug RECV -p 21` | Invalid --debug token 'RECV'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug SEND -p 21` | Invalid --debug token 'SEND'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug RTT -p 21` | Invalid --debug token 'RTT'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug WSN -p 22` | Invalid --debug token 'WSN'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug TLL -p 80` | Invalid --debug token 'TLL'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug DEMUX -p 21` | Invalid --debug token 'DEMUX'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug STRACK -p 22` | Invalid --debug token 'STRACK'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug RECV,SEND -p 22` | Invalid --debug token 'RECV'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug recvXXX -p 21` | Invalid --debug token 'recvXXX'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug recv,send,rtt,wsn,tll,demux,strack,recv,send -p 80` | Invalid --debug token 'tll'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug ' ' -p 21` | Invalid --debug token ' '. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug invalidmode -p 21` | Invalid --debug token 'invalidmode'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug 0 -p 22` | Invalid --debug token '0'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug -1 -p 22` | Invalid --debug token '-1'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug none -p 80` | Invalid --debug token 'none'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |
| `debug` | `shiv 192.168.1.68 --debug all -p 80` | Invalid --debug token 'all'. Valid: recv,rtt,wsn,ttl,demux,strack,send | 1 |

### `--help` / `-h`

_23 case(s)_

| Option | Command | Output | Exit |
|---|---|---|---:|
| `help` | `shiv 192.168.1.68 --help--help` | Unknown option: --help--help | 1 |
| `help` | `shiv 192.168.1.68 ---help` | Unknown option: ---help | 1 |
| `help` | `shiv 192.168.1.68 --help=x` | Unknown option: --help=x | 1 |
| `help` | `shiv 192.168.1.68 --helpx` | Unknown option: --helpx | 1 |
| `help` | `shiv 192.168.1.68 x--help` | Cannot resolve 'x--help' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 --HELP` | Unknown option: --HELP | 1 |
| `help` | `shiv 192.168.1.68 '--help<br>--help'` | Unknown option: --help<br>--help | 1 |
| `help` | `shiv 192.168.1.68 '--help '` | Unknown option: --help  | 1 |
| `help` | `shiv 192.168.1.68 ' --help'` | Cannot resolve '--help' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 --hel` | Unknown option: --hel | 1 |
| `help` | `shiv 192.168.1.68 --helpp` | Unknown option: --helpp | 1 |
| `help` | `shiv 192.168.1.68 __help` | Cannot resolve '__help' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 ''"'"'--help'"'"''` | Cannot resolve ''--help'' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 '"--help"'` | Cannot resolve '"--help"' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 '--help;id'` | Unknown option: --help;id | 1 |
| `help` | `shiv 192.168.1.68 '--help$(id)'` | Unknown option: --help$(id) | 1 |
| `help` | `shiv 192.168.1.68 --help--help--help` | Unknown option: --help--help--help | 1 |
| `help` | `shiv 192.168.1.68 '	--help'` | Cannot resolve '--help' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 '--help​'` | Unknown option: --help​ | 1 |
| `help` | `shiv 192.168.1.68 '--helṕ'` | Unknown option: --helṕ | 1 |
| `help` | `shiv 192.168.1.68 '‐‐help'` | Cannot resolve '‐‐help' at position 1 of CLI argument | 1 |
| `help` | `shiv 192.168.1.68 --help/x` | Unknown option: --help/x | 1 |
| `help` | `shiv 192.168.1.68 --help:x` | Unknown option: --help:x | 1 |

---

## Appendix — Payloads / Strings Used For Fuzzing

Every option above was tested with type-appropriate boundary values (min/max integers, malformed hex/MAC/IP/port forms, etc.) *plus* the shared payload pool below, applied to every option regardless of type:

**Nullish / whitespace:**
- `(empty string)`
- `(space)`
- `(tab)`
- `(newline)`
- `\x00`
- `\x00\x00\x00`
- `(spaces/tab/newline mix)`

**Shell metacharacters:**
- `; rm -rf /tmp/nonexistent_marker`
- `$(id)`
- `id`
- `|| true`
- `& sleep 0 &`
- `> /tmp/shiv_fuzz_touch`
- `$(reboot)`
- `|touch /tmp/x`
- `\n--help (newline arg smuggling)`
- `\r\n-sS (CRLF arg smuggling)`

**Format-string / template injection:**
- `%s%s%s%s`
- `%n%n%n%n`
- `%x%x%x%x`
- `{0}{1}{2}`
- `${jndi:ldap://x}`
- `{{7*7}}`

**Path traversal:**
- `../../../../etc/passwd`
- `..\\..\\..\\windows\\system32`
- `/dev/urandom`
- `/proc/self/mem`
- `\\\\?\\C:\\`

**SQL injection style:**
- `' OR '1'='1`
- `" OR "1"="1`
- `1;DROP TABLE x;--`

**Unicode / encoding edge cases:**
- `héllo`
- `日本語テスト`
- `🔥💀🚀`
- `zero-width space (U+200B)`
- `full-width digits (Ａａ０１)`
- `UTF-8 BOM (U+FEFF)`
- `right-to-left override (U+202E)`

**Long strings:**
- `256×'A'`
- `4096×'A'`
- `65536×'A'`
- `2000×'%'`
- `500×'-'`

**Control bytes:**
- `raw bytes 0x01–0x08, 0x0B–0x0C, 0x0E–0x1F glued together`

**Misc keywords:**
- `<script>alert(1)</script>`
- `NaN`
- `Infinity`
- `-Infinity`
- `true`
- `false`
- `null`
- `None`

**Boolean/no-arg flag mutations** (applied to every scan-mode and other flag-only option): doubled token, extra dash, `=x` glued on, garbage prefix/suffix, case-flipped, newline/CRLF injection, leading/trailing whitespace, truncated, duplicated last char, dash→underscore, single/double-quoted, `;id` / `$(id)` glued on, tripled, leading tab, zero-width space appended, combining accent appended, Unicode dash lookalike, slash/colon-glued garbage.
