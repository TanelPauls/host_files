This project hosts big files online.

Nginx serves files from the `files/` directory. Cloudflared exposes it publicly via a Cloudflare tunnel.

## Start

```bash
docker compose up -d
```

## Add files

Drop files into `files/` and add links to `files/index.html`.

## Copy files to this VM

```bash
rsync -avz --progress ./my-file.apk user@vm-host:/opt/host_files_online/files/
```

Or a whole folder:

```bash
rsync -avz --progress ./build-output/ user@vm-host:/opt/host_files_online/files/
```

Replace `user@vm-host` with the actual SSH user and hostname/IP of this machine.
