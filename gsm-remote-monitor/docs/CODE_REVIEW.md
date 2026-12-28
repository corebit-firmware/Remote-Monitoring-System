# Code Review and Roadmap

Findings from reviewing `main.c`. The library modules were not part of this review.

## Reliability

| # | Issue | Suggested fix |
|---|---|---|
| 1 | If `Send_SMS()` fails, the data is already cleared (`gFinalDataBuff` wiped and the flag reset before sending), so the alert is lost | Clear the data only after a successful send, or queue messages with a retry count |
| 2 | The "give up" branches (module and network) do nothing, and the retry counters are never reset, so the device stays stuck until power-cycled | Add escalation: full MCU reset, a slow periodic retry, or a long back-off timer |
| 3 | `retry_count` and `gsm_reset_count` are shared between the modem/SIM phase and the network phase | Use separate counters per phase |
| 4 | `Error_Handler()` disables interrupts and loops forever | Enable the independent watchdog (IWDG) and reset on error |
| 5 | No watchdog anywhere in the main loop | Enable IWDG and refresh once per pass |
| 6 | `gNew_msg` is cleared after handling, so a second SMS that arrives during the 300 ms wait or the read can be lost | Count notifications, or always read all unread messages |
| 7 | The `CMTI` check happens after a fixed 300 ms delay and depends on the RX copy buffer being up to date | Parse modem lines in the receive path and signal events |
| 8 | HTTP failure retries every interval with no back-off or failure counter | Add exponential back-off and reset the modem after N failures |

## Correctness and safety

| # | Issue | Suggested fix |
|---|---|---|
| 9 | `UART_Save_Received_Data()` checks the buffer after each write, but the final `'\n'` and `'\0'` writes are unchecked, and `Format_DateTime()` has no checks | Check space before every write, or use `snprintf` with a length |
| 10 | `gSMSindex` is `uint8_t`, which wraps if `MAX_UART_DATA_LEN` exceeds 255 | Use `uint16_t` or `size_t` |
| 11 | The buffer-overflow early return leaves the message without a newline or terminator context | Truncate cleanly and always terminate |
| 12 | The "RTC Time Set Successfully" text is sent at boot whether or not the RTC init worked, and `sizeof(msg)` sends the trailing NUL | Print only on success and use `strlen` |
| 13 | `gChckSignlStngthCountr` is `uint8_t` and wraps at 256 | Use a wider type or compare with a threshold before wrap |
| 14 | The EXTI callback tests only the pin number, not the port | Use a port-specific pin name from `main.h`, and check there is only one EXTI line 7 |

## Architecture

| # | Issue | Suggested fix |
|---|---|---|
| 15 | Long blocking delays (15 s boot, 15 s reset, 3 s blink loops, 2 s and 3 s waits) freeze every other task | Convert the supervisor to a non-blocking state machine driven by a millisecond tick |
| 16 | Status LEDs are shared: PB8 means "configuring", "SMS in progress" and "network check", and PB8 is set during network registration but not cleared on that path | Give each state one LED or blink pattern and clear it on every exit |
| 17 | PB4 serves as both "SIM missing" and "HTTP fault" | Separate or use distinct blink codes |
| 18 | Empty `if` bodies (`GPIO_ReadPin` in `f_activateGsmService`, `Send_SMS` result, `GSM_HTTP_config` failure, `CREG` failure) | Handle each result or remove the code |
| 19 | SPI1 is initialised but unused in this file | Remove it or document its use |
| 20 | The magic number `120` has no unit | Define `HTTP_FWD_INTERVAL_SECONDS` and derive ticks from the timer period |
| 21 | Misspelled names (`f_GSM_retry_confiuration`, `f_checkSignal_strngth`) and empty function comment headers | Rename and add Doxygen comments |

## Testing roadmap

1. Move the message formatter and the supervisor decision logic into hardware-independent files.
2. Unit-test them on a PC (Unity/Ceedling): date/time formatting, comma-to-newline conversion, buffer limits, retry counter escalation.
3. Build a small modem simulator (Python on a USB-serial adapter) that answers AT commands and injects failures such as no SIM, no network, and HTTP timeout.
4. Run the tests in GitHub Actions.

## Documentation roadmap

- Document the library modules (`GSM_Module`, `custom_lib`, `RTC`) with the same structure.
- Add timing diagrams and measured results.
- Record a short demo video: data in, SMS received, server log.
