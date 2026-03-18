# Gollyo

Voice interface for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Control your Claude Code sessions from your phone using natural speech.

Gollyo runs a lightweight daemon on your machine that connects to Claude Code's CLI. Pair it with the Gollyo iOS app and you can start sessions, approve tool use, and have full voice conversations with Claude, all from your pocket.

## How it works

1. The **Gollyo daemon** runs on your Mac or Linux machine alongside Claude Code
2. It connects outbound to Gollyo's relay (no open ports, no tunnels)
3. The **iOS app** connects to the same relay and streams voice back and forth
4. Claude Code does the actual work. Gollyo just gives it a voice.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- macOS (Intel or Apple Silicon) or Linux (x86_64 or ARM64)
- The [Gollyo iOS app](https://apps.apple.com/app/gollyo/id6740647215)

## Install

```bash
curl -fsSL https://gollyo.com/install | bash
```

The installer will:
- Download the daemon binary for your platform
- Pair with your Gollyo iOS app using a setup code
- Install a system service (launchd on macOS, systemd on Linux)
- Start the daemon automatically

## Managing the daemon

```bash
gollyo status     # check if the daemon is running
gollyo logs       # view daemon logs
gollyo start      # start the daemon
gollyo stop       # stop the daemon
gollyo restart    # restart the daemon
```

## Importing sessions

Once installed, you can import any active Claude Code session into the iOS app:

```
/gollyo-import
```

Run this slash command inside Claude Code and give the session a name. It will appear in the Gollyo app immediately.

## Uninstall

```bash
curl -fsSL https://gollyo.com/install | bash -s -- uninstall
```

## Privacy and security

- The daemon connects outbound only. No ports are opened on your machine.
- Your code never leaves your machine. Only Claude Code's conversation messages pass through the relay.
- The relay does not store conversation data.
- All connections use TLS.

[Privacy Policy](https://gollyo.com/privacy) | [Terms of Service](https://gollyo.com/terms) | [Security](https://gollyo.com/security)

## Support

[support@gollyo.com](mailto:support@gollyo.com)
