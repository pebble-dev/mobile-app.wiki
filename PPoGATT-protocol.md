# Overview
The PPoGATT protocol is a layer outside the pebble protocol, used to encapsulate pebble protocol data as atomic chunks that fit within the maximum size of the Bluetooth LE General Attribute (GATT) buffer.

## Connection versions
There are two versions of the PPoGATT protocol (0 or 1), where version 1 supports ACK coalescing and negotiation of ACK coalescing windows.

### ACK coalescing
ACK coalescing in PPoGATT is the process of skipping ACKs for a specified number of packets, in order to increase the throughput. On connection, maximum RX and TX (from the watch's perspective) skip counts are negotiated between the phone and watch (AKA window negotiation).

# Packets
Packets can be one of 4 types:

 - Reset
   - Used to reset the PPoGATT state machine of the target device back to a known initial state. This is the first packet that's sent and, ideally, should never be sent again but can be if needed.
   - This packet also contains the PPoGATT connection version, which is used to decide whether to negotiate windows for ACK coalescing.
 - Reset ACK
   - Acknowledges a reset request, but also contains information about that device's maximum ACK coalescing windows.
 - Data
   - Contains Pebble Protocol data, can be multiple packets or a chunk of a single large packet.
 - Data ACK
   - Used to acknowledge a data packet, contains the data packet's sequence. When ACK coalescing is active, it also acknowledges all sequence values before it.

### Sequence values
Every packet contains a sequence value, from 0 to 31 then wrapping around again.

In data/reset packets it is used to indicate the order of those packets and identify them, and in both ACK packets it is used to indicate which data/reset to acknowledge.

# Negotiation
 - When the watch connects, an initial reset packet is sent to the phone.
 - The phone handles this and replies with maximum ACK windows for RX and TX if required via a reset ACK.
 - The watch sends an extra reset ACK in reply with the maximum ACK windows it has decided based on what the phone suggested.

[![](https://mermaid.ink/img/pako:eNpdjz1Pw0AMhv-K5bkdWDOAmo8JiYGyQK7DKec0J-V86M5pQEn-O5fQCtTJtvQ8fu0JG28IM2x7PzadDgJvuWIlh_qVGrIXMhAokpxgv3-EfCo8MzViPcOFQlyrjfDwtKxSvkLzO8UZivpIfHXhUDzDaKUDp79Sw8aP8bQKxba1vGXd40xnL1ZLOuK_VW7WR12x2ea_6Bc_Q3WXvCHVr4I7dBSctia9PCkGUCgdOVKYpdZQq4deFCpeEjp8mpRdGSs-YNbqPtIO9SD--M0NZhIGukGl1eeg3ZVafgARsnV0)](https://mermaid.live/edit#pako:eNpdjz1Pw0AMhv-K5bkdWDOAmo8JiYGyQK7DKec0J-V86M5pQEn-O5fQCtTJtvQ8fu0JG28IM2x7PzadDgJvuWIlh_qVGrIXMhAokpxgv3-EfCo8MzViPcOFQlyrjfDwtKxSvkLzO8UZivpIfHXhUDzDaKUDp79Sw8aP8bQKxba1vGXd40xnL1ZLOuK_VW7WR12x2ea_6Bc_Q3WXvCHVr4I7dBSctia9PCkGUCgdOVKYpdZQq4deFCpeEjp8mpRdGSs-YNbqPtIO9SD--M0NZhIGukGl1eeg3ZVafgARsnV0)

# State machine
A rough state machine of our implementation:
[![](https://mermaid.ink/img/pako:eNp1VMFqwzAM_RVh2GW0lx19GHTrNsagjDTQwbKDiZXGrLGL47SU0n-f7cSJ02aHgCU9v_ck2zmTXHEklNSGGVwKttWsmh8eMpkZLjTmRigJ6ZOL796lMG6xYcK8Kr1hJi8TrNFQcCkolIajS4J2WQddo-Qesnj-oOCitgY2nqTyuCm2bofzkX4F6k-W_zp5T7z3gSutlBHF6W2RphTaNbgAjsKUcGC7BiPtseKgkniVBHMUBwxCXRhpdSyOf6OFwYir1XTJ4HeYQte_-77vf2A-f4QVbq1X5ibumxhCX07CTP3Cp9JSI-N1a9ifYEwCZ6_Q89_Mui3fpD04PrgWF2em-XroVMVvsVYc4hJabz13bQS_w8HaPTA6gInNEfqq3-EWtPkhju1fmw5Wx7uvREem_plzfyNG9H22n_JowFezHXF4D2FW_Y3o7yQfXl0Msq4oLEWdKyntc0ZOZqRCXTHB7bO31gEyYkqsMCPULjkWrNmZjGTyYqHNntuGX7gwShNasF2NM8Iao9YnmRNqdIMB1P09OtTlD7tki6U)](https://mermaid.live/edit#pako:eNp1VMFqwzAM_RVh2GW0lx19GHTrNsagjDTQwbKDiZXGrLGL47SU0n-f7cSJ02aHgCU9v_ck2zmTXHEklNSGGVwKttWsmh8eMpkZLjTmRigJ6ZOL796lMG6xYcK8Kr1hJi8TrNFQcCkolIajS4J2WQddo-Qesnj-oOCitgY2nqTyuCm2bofzkX4F6k-W_zp5T7z3gSutlBHF6W2RphTaNbgAjsKUcGC7BiPtseKgkniVBHMUBwxCXRhpdSyOf6OFwYir1XTJ4HeYQte_-77vf2A-f4QVbq1X5ibumxhCX07CTP3Cp9JSI-N1a9ifYEwCZ6_Q89_Mui3fpD04PrgWF2em-XroVMVvsVYc4hJabz13bQS_w8HaPTA6gInNEfqq3-EWtPkhju1fmw5Wx7uvREem_plzfyNG9H22n_JowFezHXF4D2FW_Y3o7yQfXl0Msq4oLEWdKyntc0ZOZqRCXTHB7bO31gEyYkqsMCPULjkWrNmZjGTyYqHNntuGX7gwShNasF2NM8Iao9YnmRNqdIMB1P09OtTlD7tki6U)

# NACK indication
If the received sequence is invalid (not the next sequence), both watch and phone are expected to re-send the ACK of the last correctly received packet to request a soft restart from that point.

If this is not possible, a reset should be sent.