# Communication Protocol

## Handshake

1. Link parameter negotiation (`service_id=1`, `command_id=1`)
2. Challenge-response authentication (`service_id=1`, `command_id=19`)
3. Bonding parameters negotiation (`service_id=1`, `command_id=15`)
4. (Optional) Bonding, if not already bonded (`service_id=1`, `command_id=14`)

## Next steps

Remaining communication is encrypted.