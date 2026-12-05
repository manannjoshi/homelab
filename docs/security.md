# Security decisions

## No port forwarding

Opening ports on a home router exposes services directly to the internet, where they get scanned and attacked constantly. I chose not to do that

- Remote access to my own services goes through **Tailscale**, so only my own authenticated devices can reach them.
- The Minecraft server is shared through **playit.gg**, so I do not open a Minecraft port on my router.