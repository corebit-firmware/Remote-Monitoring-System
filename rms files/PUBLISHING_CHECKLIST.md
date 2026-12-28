# Publishing Checklist

You've confirmed you can publish this code. These are the usual last checks.

## Secrets and personal data

- [ ] APN name and credentials
- [ ] Server URL, API keys, tokens and certificates
- [ ] Real phone numbers, device IDs, serial numbers and SIM details (use placeholders)
- [ ] Any company or customer names in comments or strings

## Repository hygiene

- [ ] No `.hex`, `.bin`, `.elf` or IDE workspace files committed
- [ ] If the code lived in a private repo before, check the git history for old secrets and start fresh if needed
- [ ] `config_private.h` is ignored and `config_private.example.h` is committed

## Add

- [ ] `LICENSE` file
- [ ] Exact MCU, modem model and toolchain versions in the README
- [ ] Photos or a diagram of your own hardware
- [ ] Measured results
- [ ] A short "limitations" note
