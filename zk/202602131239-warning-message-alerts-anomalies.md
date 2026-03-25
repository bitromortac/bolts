# Warning Message Alerts Non-Fatal Anomalies

The `warning` message (Type 1) is used for less severe issues where recovery
might be possible. It allows for logging and potential retry without
immediately breaking the channel.

## Format
- `channel_id`: `channel_id`
- `u16`: `len`
- `len*byte`: `data`

## Usage
The channel is referred to by `channel_id`. If `channel_id` is 0, it refers to
all channels with the peer. Receiving nodes SHOULD log the message and MAY
attempt a `shutdown` if permitted.

Tags: #protocol #message #error-handling #logging

## References
- Defined in: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)

## Backlinks
- [17 Error Message Reports Fatal Failures](202602131240-17-error-message-reports-fatal-failures.md)
