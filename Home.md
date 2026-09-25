Welcome to the Lanio wiki!

Here you can find guides to set up Lanio and install it in Stremio.

## Requirements

These are the requirements for self-hosting this Addon:

1. The Movie Database (TMDB) API Key ([get one free](https://www.themoviedb.org/settings/api))
    - Used for looking up media for its IMDB ID and metadata
1. A server running Docker
    - Although you could compile and run Lanio without Docker, these guides will focus solely on a Docker setup.
1. If adding to Stremio, `https` route to the app with a valid TLS certificate
    - This is unfortunately a hard requirement for Stremio, not this addon.
    - These guides will provide options in order to meet this requirement.
    - Note: this is not a requirement for **Nuvio** (and maybe other stremio addon capable apps)

It must be noted that to install an Addon directly to Stremio, it MUST be `https` with a TLS certificate. However, Stremio does not care if the video streams themselves are plain `http`, which is how this addon works over the LAN. Throughout these guides, you will see options for Base and Public URLs. 

- **Base URL** refers to the URL as reachable over the LAN (e.g. http://192.168.1.10:8078).
- **Public URL** is the `https` full domained URL of Lanio.
    - Though this doesn't need to be `https` if installing in AIOStreams

## Setup Options

Here are options (though not the only options) for deployment:

1. (Nuvio) Simply deploy alongside your media and set up with private IP address only
1. Deploy alongside a local instance of **AIOStreams** (Recommended)
1. Deploy with port forwarding and install in a public instance of **AIOStreams**
1. Deploy with **Tailscale Funnel** (Handles TLS Certificates for you)
   - Example files contain commented out tailscale configuration for your convenience if you choose this route.
1. Route with a reverse proxy that serves a TLS Certificate for your domain
   - This is an advanced setup that will not be covered in these guides. I assume you know what you're doing if you go this route.

### [Deployment Guide](Deployment-Guide)

### [Installation Guide](Installation-Guide)

### [File Structure](File-Structure)

### [Troubleshooting](Troubleshooting)