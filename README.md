# DyadBench

## Running in inspection mode

Inspection mode runs the frontend and backend without video processing. The
Docker images are prebuilt, so there is nothing to build. You need
[Docker](https://docs.docker.com/get-docker/) with Docker Compose.

1. Clone the repository:

   ```sh
   git clone https://github.com/Dyadbench/Dyadbench_Prod.git
   cd Dyadbench_Prod
   ```

2. Copy the environment file:

   ```sh
   cp .env.dist .env
   ```

3. Set the variables in `.env`:

   | Variable | Description |
   | --- | --- |
   | `DYADBENCH_VERSION` | Version of the images to run |
   | `OUTPUT_DIR` | **Required.** Absolute path to the folder where your data is stored |
   | `FRONTEND_PORT` | Port for the web interface |
   | `BACKEND_PORT` | Port for the backend |
   | `NEXT_PUBLIC_BACKEND_URL` | Backend URL as reached from your browser, e.g. `http://localhost:<BACKEND_PORT>` |

4. Download the images and start DyadBench:

   ```sh
   docker compose -f docker-compose-inspection.yml up -d
   ```

   Open `http://localhost:<FRONTEND_PORT>` in your browser. The first page load
   can take a few seconds.

To stop it:

```sh
docker compose -f docker-compose-inspection.yml down
```

## Updating

Set `DYADBENCH_VERSION` in `.env` to the new version, then run the command from
step 4 again.
