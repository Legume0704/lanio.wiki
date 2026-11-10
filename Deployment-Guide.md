### Docker

It's highly recommended to run Lanio as a docker container. Example compose and env files can be found in [the examples folder](https://github.com/Legume0704/lanio/tree/main/examples). This assumes you already have docker installed.

1. Download the compose.yaml and .env.sample files (the ts-serve.json file is only needed for Tailscale configuration):

   ```bash
   curl -O https://raw.githubusercontent.com/Legume0704/lanio/refs/heads/main/examples/compose.yaml
   curl -o .env https://raw.githubusercontent.com/Legume0704/lanio/refs/heads/main/examples/.env.example
   ```

2. Edit the files to your liking. `TMDB_API_KEY` is the only required environment variable to get running.

3. Run the following command:

   ```bash
   docker compose up -d
   ```

4. Access the addon at http://localhost:8078

### Environment Variables

| Variable            | Required | Default | Description                                                                                                                                      |
| ------------------- | -------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `TMDB_API_KEY`      | Yes      | -       | TMDB API key ([get one free](https://www.themoviedb.org/settings/api))                                                                           |
| `PORT`              | No       | `8078`  | Port to listen on                                                                                                                                |
| `BASE_URL`          | No       | -       | Base URL used in video stream URLs (e.g. `http://192.168.1.10:8078`). Required if Stremio/AIOStreams can't reach `localhost`                     |
| `PUBLIC_URL`        | No       | -       | URL advertised for the manifest install link (home page and startup logs). Must be HTTPS if installing the addon directly in Stremio (see below) |
| `PASSWORD`          | No       | -       | Password used for basic authentication. Strongly recommended if Lanio is accessible on the public internet!                                      |
| `POSTER_URL`        | No       | TMDB    | URL used for posters in catalogs, example: https://btttr.cc/poster/imdb/poster-default/{imdb_id}.jpg                                             |
| `SCAN_CRON`         | No       | -       | Schedule to rescan the library in cron format, example for 3AM every day: `0 3 * * *`                                                            |
| `UNMATCHED_CATALOG` | No       | `false` | Add a separate catalog for video files with no TMDB match, such as sports recordings. See [Unmatched files](File-Structure#unmatched-files).    |

If neither `BASE_URL` nor `PUBLIC_URL` is set, stream URLs will use `http://localhost:{PORT}`.

`UNMATCHED_CATALOG` is opt-in. When it is unset or `false`, the catalog and its routes are not advertised, and Lanio shows only matched movies and series as before.
