## Deployment

Set on the host machine.

- `PI_IP_ADDRESS` - Used for applying configuration to a particular running Raspberry Pi (required)
- `SSH_PUBLIC_KEY_PATH` - Used for password-less login to the Raspberry Pi (defaults to `~/.ssh/id_rsa.pub`)
- `WIFI_ACCESS_POINT` - The access point to connect to via WiFi
- `WIFI_PASSWORD` - The Password to use when connecting to WiFi

## Configuration

Set on the Raspberry Pi.

- `DASHING_URL` - The default webpage to load for [Dashing](https://shopify.github.io/dashing)
- `GEOMETRY` - A string with two comma-separated integers (e.g. `1824,984`) that defines the size of the connected display