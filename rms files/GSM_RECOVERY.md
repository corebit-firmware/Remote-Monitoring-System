# Modem Supervision and Recovery

`f_GSM_retry_confiuration()` runs every main-loop pass. It uses the `gsmStatus` flags to decide what to do next.

## Status flags

| Flag | Meaning |
|---|---|
| `gsm_active` | Modem answers AT commands |
| `sim_ready` | SIM detected and unlocked |
| `network_registered` | Registered on home or roaming network |
| `sms_configured` | SMS sending configured |
| `incoming_config` | New-message indication configured |
| `http_config` | HTTP(S) context configured |
| `signal_ok` | Signal quality acceptable (set by the signal-check routine) |

## Decision flow

```mermaid
flowchart TD
    S([Each loop pass]) --> H{SMS configured,<br/>network OK,<br/>HTTP not configured?}
    H -->|yes| H1[GSM_HTTP_config<br/>wait 2 s on failure]
    H -->|no| A
    H1 --> A{Modem and SIM OK?}
    A -->|no| A1{retry_count < 3}
    A1 -->|yes| A2[Re-check modem and SIM]
    A1 -->|no| A3{reset_count < 2}
    A3 -->|yes| A4[Power-cycle modem, 15 s wait, clear retry_count]
    A3 -->|no| A5[Blink error LED 3 times:<br/>module error or SIM missing]
    A2 --> R([return])
    A4 --> R
    A5 --> R
    A -->|yes| N{Network registered?}
    N -->|no| N1{retry_count < 5}
    N1 -->|yes| N2[AT+CREG? accept 0,1 or 0,5<br/>wait 3 s]
    N1 -->|no| N3{reset_count < 5}
    N3 -->|yes| N4[Power-cycle modem]
    N3 -->|no| N5[Give up, no action]
    N2 --> R
    N4 --> R
    N5 --> R
    N -->|yes| C[Configure SMS sending and<br/>incoming SMS if missing]
    C --> Z{All flags OK?}
    Z -->|yes| Z1[Clear both counters]
```

## Modem reset

`f_reconfig_GSM()` pulls the modem reset/power pin low for 200 ms, releases it and waits 15 s for the module to reboot.

## LED indications

| LED | Pin | Meaning |
|---|---|---|
| Busy | PB8 | High while configuring the modem and while handling an SMS |
| GSM ready | PB7 | Set once modem and SIM checks pass at boot |
| Module error | PB3 | 3 blinks: modem does not respond after all retries |
| SIM / HTTP fault | PB4 | 3 blinks: SIM not ready; briefly high while aborting a failed HTTP session |

*(Pin assignments are taken from `main.c`. Verify them against the schematic.)*

## Known gaps

See [CODE_REVIEW.md](CODE_REVIEW.md): the retry and reset counters are shared between phases, the "give up" branch has no further recovery, and the busy LED can stay on after the network check.
