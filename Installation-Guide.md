## AIOStreams (Recommended)

[AIOStreams](https://github.com/Viren070/AIOStreams) is a self-hosted Stremio addon aggregator. It's the recommended method of installation because its authentication system is robust, adding another layer of security on top of Lanio. In addition, you only need to manage TLS certificate and domain configuration for AIOStreams, since AIOStreams can use a custom addon with plain HTTP, so Lanio can stay on plain HTTP on your local network.

> [!TIP]
> [AIOStreams Deployment Guide](https://docs.aiostreams.viren070.me/getting-started/deployment)

First, set up and start Lanio on your server with your media (See [Deployment Guide](Deployment-Guide)).

Then, in your local AIOStreams instance, add this as a custom Addon:

1. Go to your AIOStreams configuration page
1. Go to **Addons**, **Marketplace**, and at the bottom click **Custom**'s Configure button
1. Configure with Lanio's Base URL
   ```
   http://<your-server-ip>:8078/manifest.json
   ```
1. Personally, I like to set Pin Position to Top and turn on Result Passthrough
1. Click Install
1. Save your configuration

As long as your local AIOStreams instance can reach Lanio with its Base URL, `PUBLIC_URL` is not needed in this setup.

### Installation in public AIOStreams (E.g. [Elfhosted](https://aiostreams.elfhosted.com))

> [!WARNING]
> Lanio currently has no method of authentication. If you go this route, your media will be accessible on the public internet!

Note that this is only possible if you have a static public IP address. I have not tested this, but it's theoretically possible. Please let me know if I'm wrong on any of this.

**AIOStreams** does not have the same requirement for `https` as Stremio does. Therefore, you can port-forward on your router to your Lanio instance and it will be available via your Public IP.

1. Note your public IP address (https://whatismyipaddress.com/)
    - Set your `PUBLIC_URL` variable to this with your port (E.g. `http://123.123.123.123:8078`)
    - Set your `BASE_URL` variable to your Lanio's local IP (E.g. `http://192.168.1.10:8078`)
2. Edit router settings with port forwarding to your Lanio server with `8078` (or your configured port)
3. Follow **AIOStreams** installation steps above with your `PUBLIC_URL`

## Tailscale Funnel

> [!WARNING]
> Lanio currently has no method of authentication. If you go this route, your media will be accessible on the public internet!

[Tailscale](https://tailscale.com/) is mainly a self-hosted VPN service. However, it has one killer feature that we will leverage here: [Funneling](https://tailscale.com/docs/features/tailscale-funnel). A Funnel reverse proxies to your tailscale node running on the server with a `ts.net` subdomain, handling all of the TLS certificate setup for you. This is exactly what we need for direct Stremio installation, and useful if you're on a CG-NAT with a nonunique public IP address (like me)

1. Create a Tailscale account if you don't have one already
1. Log in to your Tailscale admin panel. In the DNS section, choose a randomly-generated domain name.
1. Scrolling down the same page, enable HTTPS certificates.
1. In the [Access controls file](https://login.tailscale.com/admin/acls/file), add the following, after other rules. It should still be inside the top-level brackets (i.e. it should be surrounded by one level of brackets).
   ```
     "nodeAttrs": [
       {
         "target": ["autogroup:member"],
         "attr":   ["funnel"],
       },
     ],
   ```
1. In addition to the compose and env files, also download the `ts-serve.json` file.
   ```bash
   curl -O https://raw.githubusercontent.com/Legume0704/lanio/refs/heads/main/examples/ts-serve.json
   ```
1. Uncomment tailscale configuration in the compose file.
1. Edit all 3 files accordingly with your newly generated tailscale domain
   - Example: `PUBLIC_URL=https://lanio.your-ts-domain.ts.net`
   - Worth noting to also define a `BASE_URL` that is NOT your tailscale domain, to be used for video stream URLs. Funneling is bandwidth and rate limited (in my experience it's ~5mbps)
1. Get a [Tailscale auth key](https://login.tailscale.com/admin/settings/keys) and put it in your .env file
1. Compose up
   ```bash
   docker compose up -d
   ```
1. Navigate to your tailscale domain `https://lanio.your-ts-domain.ts.net`
    - Note it may take some time for configuration to propogate, typically around 10 minutes. Be patient with this.

## A combinitation of the two

This is what I personally do. Instead of Funneling directly to Lanio, I funnel to my local AIOStreams instance with a Lanio Addon configured there, along with all my other Addons.

Feel free to use the tailscale configuration in the compose file, change `TS_HOSTNAME` to what you prefer (what will show up in Tailscale and your Tailscale domain), and change `ts-config.json` to route to your AIOStreams instance instead.