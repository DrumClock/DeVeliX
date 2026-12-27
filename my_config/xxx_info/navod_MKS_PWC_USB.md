# Vypnutí Raspberry + MKS PWC, deska přes USB

Vyplněno pro **RUMBA (ATmega2560)**. Na této desce bod 1 přeskoč.

---

## 1. Zjisti desku a pin

V konfiguraci tiskárny (Mainsail, soubory `.cfg`) najdi:

```ini
[mcu]
serial: /dev/serial/by-id/usb-Arduino__www.arduino.cc__Arduino_Mega_2560_5563231353835110D111-if00

[output_pin PS_ON]
pin: PL4
```

| Hodnota | Kde ji vzít |
|---|---|
| `DESKA` | `serial` v sekci `[mcu]` |
| `PIN` | `pin` v sekci `[output_pin PS_ON]` |

Ber hlavní `[mcu]`, ne desku na hlavě (např. `[mcu EBB_usb]`).

Pin piš bez znaků `^` a `!`. Ber skutečný název (`PL4`), ne alias (`ar45`).

---

## 2. Vytvoř skript

Přes SSH, tiskárna je studená a netiskne.

**2.1** Zadej heslo:

```bash
sudo -v
```

**2.2** Vlož celý blok najednou. U jiné desky změň jen hodnoty nahoře, kolem `=` nesmí být mezery:

```bash
sudo tee /usr/lib/systemd/system-shutdown/pwc-off >/dev/null <<'EOF'
#!/bin/sh
DESKA=/dev/serial/by-id/usb-Arduino__www.arduino.cc__Arduino_Mega_2560_5563231353835110D111-if00
PIN=PL4

[ "$1" = "poweroff" ] || exit 0
sync
(for i in $(seq 40); do echo "set_digital_out pin=$PIN value=0"; sleep 1; done) | timeout 40 /home/pi/klippy-env/bin/python /home/pi/klipper/klippy/console.py -b 250000 $DESKA
EOF
sudo chmod +x /usr/lib/systemd/system-shutdown/pwc-off
```

**2.3** Vyzkoušej. Raspberry se vypne a PWC do minuty odpojí proud:

```bash
sudo poweroff
```

---

## 3. Uprav makro

Až když zkouška 2.3 funguje. V souboru `M80_M81_power_supply.cfg` najdi `[gcode_macro _POWER_SUPPLY_OFF]`.

Původní řádek:

```ini
    SET_PIN PIN=PS_ON VALUE=0
```

nahraď tímto:

```ini
    {action_call_remote_method("shutdown_machine")}
```

Ulož, dej **Firmware Restart** a vyzkoušej `M81`.

---

## Poznámky

- **Proud zůstal zapnutý:** počkej, až zelená LED na Raspberry přestane blikat, vytáhni zástrčku a zkontroluj hodnoty ve skriptu.
- **Pin nehádej.** Špatný může sepnout něco jiného, třeba topení.
- **S horkým hotendem vypínej přes `M81`.** Shutdown v Mainsailu nečeká na vychladnutí.
- **Po nové instalaci systému** zopakuj jen bod 2.
