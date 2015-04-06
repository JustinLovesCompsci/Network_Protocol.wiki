Welcome to the Network_Protocol wiki!

Clarification about sliding_window_receive

seqno_last_packet_read refers to the seqno of the last packet that is output to STD_OUT by rel_output(..).
last_packet_received refers to the packet pointer of the last packet that is received from sender and placed into the sliding_window_receive buffer (not yet output to STD_OUT)
seqno_next_packet_expected refers to the seqno of the packet that is expected to arrive from sender and be placed in to the sliding_window_receive buffer. This seqno can be used to check if receiver has already received the packet and drop if necessary.

Clarification about sliding_window_send

seqno_last_packet_acked refers to the seqno of the last packet that has been acked by receiver.
last_packet_sent refers to the packet node pointer of the last sent packet from sender to receiver.
seqno_last_packet_sent refers to the seqno of the last sent packet from sender to receiver.