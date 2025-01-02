```markdown
# Developer Notes: Freenet Gateway on Vega

## Gateway Status
The gateway is operational on Vega but has some issues when disconnecting and attempting to reconnect.

## Systemd Service
A `systemd` service has been configured to manage the gateway.

## Updating the Gateway
To update the gateway, follow these steps:

1. Navigate to the Freenet core directory:
   ```bash
   cd /home/freenet/freenet/freenet-core
   ```
2. Pull the latest changes or switch branches:
   ```bash
   git pull
   ```
3. Build the core crate in release mode:
   ```bash
   cd crates/core && cargo build --release
   ```
4. Restart the systemd service:
   ```bash
   sudo systemctl restart freenet-gateway.service
   ```

## Viewing Logs
To check the logs for the gateway service:
```bash
sudo journalctl -u freenet-gateway.service -f
```