# Data Flow and Message Formats

## Overview

```mermaid
sequenceDiagram
    participant H as Host (USART2)
    participant F as Firmware
    participant R as RTC
    participant M as Modem (USART1)
    participant S as SMS / HTTPS server
    H->>F: data frame
    F->>F: set gUart_Data_Received_Flag
    Note over F: Wait until gsmStatus.signal_ok
    F->>R: read time
    F->>F: build message (time, number, fields)
    F->>M: Send_SMS()
    M->>S: SMS
    H->>F: sync frame (gUart_DataSync_Received_Flag)
    Note over F: every HTTP_FWD_INTERVAL ticks, if HTTP configured
    F->>M: f_GSM_HTTP_DATA_FRWD()
    M->>S: HTTPS request
```

## UART2 frame types (inferred from flags)

| Flag | Meaning |
|---|---|
| `gUart_Data_Received_Flag` | A data frame to be sent by SMS |
| `gUart_DataSync_Received_Flag` | A data frame to be forwarded by HTTPS |
| `gUart_RTC_Received_Flag` | A request to set the RTC time |

*(Document the exact frame syntax for each type in this table once confirmed against `custom_lib`.)*

## SMS message format

`UART_Save_Received_Data()` builds the SMS text in this order:

1. Time `HH:MM:SS`, newline
2. Date `DD-MM-YY`, newline
3. The stored number at index 4 of the EEPROM configuration, newline
4. The data payload, where **every comma becomes a newline**
5. A final newline and a NUL terminator

Example, for payload `TEMP=35,ALARM=1`:

```
14:32:05
29-12-26
<stored number>
TEMP=35
ALARM=1
```

The message is only built when `signal_ok` is set. Until then the frame stays pending.

## HTTPS forwarding

`f_HttpsDataFwd()` forwards data only when **all** of these hold:

- a sync frame is pending
- `gHttpFrwdCountr >= HTTP_FWD_INTERVAL`
- the HTTP context is configured (`http_config == 1`)

On failure the firmware pulses the fault LED, sends `AT+QHTTPSTOP` to close the session, and keeps the pending flag so the next interval retries. On success the pending flag is cleared. The interval counter is reset either way.

## Phone numbers and SMS configuration

- A falling edge on the modem's ring-indicator pin sets `gNew_msg`.
- `Handle_New_SMS()` waits 300 ms, looks for the `CMTI` new-message notification, then reads the unread messages.
- If the parser flags a new number (`gNew_number_location`), the numbers are written to EEPROM and re-read into `gGSM_numbers`.

## EEPROM contents

| Data | Access |
|---|---|
| Phone number table (`gGSM_numbers`) | `EEPROM_ReadGSMConfig`, `EEPROM_WriteGSMConfig` |

*(Add the table layout: record size, number of entries, validity marker.)*

## RTC

The PCF8523 holds the time. It is read before each SMS and can be set by a UART request. After a successful set the firmware prints a confirmation on USART2.
