# Ingar v1

Polls the CS200 Remote Alarm dry contact via GPIO and posts to Slack on state
changes. Heartbeats Healthchecks.io so a dead Pi also pages.

See `CLAUDE.md` for project context.

## Files

- `monitor.py`     -- service loop
- `ingar.service`  -- systemd unit
- `.env.example`   -- copy to `~/.config/ingar/ingar.env`

## Testing mode

Set `INGAR_TESTING=1` and every Slack message gets a `[TESTING] ` prefix.
Leave this on through the breadboard phase and the first real-freezer test.
Flip to `0` only after you've confirmed end-to-end behavior on real hardware.

## Hardware-free test (laptop or Pi, no wiring)

```
STUB_GPIO=1 INGAR_TESTING=1 SLACK_WEBHOOK_URL=... python3 monitor.py
# in another shell:
echo 1 > /tmp/ingar_stub_state   # simulate alarm  -> Slack fires after debounce
echo 0 > /tmp/ingar_stub_state   # back to normal  -> recovery message
```


## Deploy on the Pi

```bash
ssh ingar
cd ~/ingar && git pull
sudo cp ingar.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now ingar
journalctl -u ingar -f
```
