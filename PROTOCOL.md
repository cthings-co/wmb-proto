# Protocol versions

Version 3 correlates a `CMD_MODBUS_ONE_SHOT` request with its direct reply.
The client sets a fresh nonzero 64-bit `request_id` for each exchange,
including the next poll or retry. All copies of one exchange sent through
different sinks use the same ID. The WMB echoes it on normal RTU replies,
Modbus exceptions and one-shot NACKs. The client matches the ID, command
and source for a v3 reply. This field carries no promise
of exactly-once execution. It never appears on RS485.

Other commands and unsolicited reports omit the ID. A v3 device publishes
periodic readings and sniffer captures with version **3**, even after a
legacy request. The payload layout is unchanged. Listeners that filter on
the version byte must accept v3 to receive these reports.

Versions 1 and 2 retain their original encodings and cannot distinguish
otherwise identical late one-shot replies. When accepting a legacy reply
from an older device, match the source, command and expected Modbus reply
and keep at most one matching request in flight.

Version 2 adds `CMD_NETWORK_RESET` (command ID 8). Command IDs 1–7 and
their payloads retain the version-1 layout. CRC-16/DDS-110 still covers the
serialized message and is appended most-significant byte first.

`CMD_NETWORK_RESET` requires Open Join firmware, message version 2 or later
and an `EmptyFrame` command payload. Address the request directly to the
WMB. Open Join ignores group and broadcast reset requests. Standard 4.5
firmware returns a NACK for this command. The device uses the existing
ACK/NACK answer format. An ACK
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
V3 devices answer valid v1 and v2 requests in the request version. They
interpret versions above 3 using v3 rules and respond with version 3.
An unsupported command in a valid request receives a NACK identifying
that command. If the CRC, decoding or header check fails, the request
version is unknown. A generic NACK then uses the device's configured
version, command 0 and no request ID. Devices ignore incoming answers.
