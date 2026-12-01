# Protocol versions

Version 3 correlates a `CMD_MODBUS_ONE_SHOT` request with its direct reply.
The client sets a fresh nonzero 64-bit `request_id` for each exchange,
including the next poll or retry. All copies of one exchange sent through
different sinks use the same ID. The WMB echoes it on normal RTU replies,
Modbus exceptions and one-shot NACKs. The client matches the ID, version,
command and source before accepting a reply. This field carries no promise
of exactly-once execution. It never appears on RS485.

Other commands and unsolicited reports omit the ID. WMB continues to emit
periodic and sniffer traffic in the legacy format. Versions 1 and 2 retain
their original encodings and cannot distinguish otherwise identical late
one-shot replies. Select an older version explicitly for older firmware.

Version 2 adds `CMD_NETWORK_RESET` (command ID 8). Command IDs 1–7 and
their payloads retain the version-1 layout. CRC-16/DDS-110 still covers the
serialized message and is appended most-significant byte first.

`CMD_NETWORK_RESET` requires message version 2 or later and an `EmptyFrame` command
payload. The device replies with the existing ACK/NACK answer format. An ACK
means the request was accepted, not that erasure or commissioning has finished.
Only after transmitting the ACK does the device stop its radio, issue the
standard radio factory-reset request, and restart the host. A lost ACK must not
be interpreted as proof that no reset occurred.

The reset clears **all radio settings**, including network keys, address,
channel, role, node address and access locks. It retains host application
settings, including Modbus ports, periodic jobs, application role and antenna
selection. A compatible radio application rearms Open Join after factory reset.
The device leaves its previous network; its commissioned node address may change.
Further commands require a working commissioning proxy and the new address.

Version-2 firmware continues to accept version-1 commands 1–7 and uses the
request version for their direct replies. Version 1 must not use command 8.
On v1/v2 builds, unsolicited telemetry uses the configured protocol version.
V3 builds continue to publish this traffic as v2.
Older firmware may require version 1 explicitly; version selection is not
automatically negotiated.
