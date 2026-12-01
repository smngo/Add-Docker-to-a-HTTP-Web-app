# LowCloud: Dockerizing a Flask HTTP Web App

This project deploys the LowCloud **client** and **server** Flask web applications in separate Docker containers. The client uploads files to, and downloads files from, the server over HTTP.

| Component | Source file | Container name | Port |
|-----------|-------------|----------------|------|
| Server    | `server.py` | `lowcloud-server` | 5001 |
| Client    | `client.py` | `lowcloud-client` | 5000 |

## Project layout

```
lowcloudserver/
  server.py
  requirements.txt
  server.dockerfile
  templates/
lowcloudclient/
  client.py
  requirements.txt
  client.dockerfile
  templates/
```

## 1. Run locally first

I first confirmed both apps worked outside Docker, so any later problem would be a Docker issue.

For each app (in its own VS Code window and terminal):

```
python -m venv .venv
.venv\Scripts\pip.exe install -r requirements.txt
```

Server:

```
.venv\Scripts\python.exe -m flask --app server.py run --port 5001
```

Client:

```
.venv\Scripts\python.exe -m flask --app client.py run --port 5000
```

Notes from setup:
- If Windows blocks port 5000 ("access permissions" socket error), run the client on another port such as 8080.
- The server's `/files` (POST) and `/list` (GET) routes are what the client calls. Testing `http://localhost:5001/list` should return `[]` when no files are uploaded.
- In the client page, the URL field takes the host only (for example `localhost`) and the port goes in the port field.

## 2. Install Docker

Installed Docker Desktop, started it, waited for "Engine running," and reopened VS Code so the terminal could find the `docker` command. Verified with:

```
docker --version
docker ps
```

## 3. Dockerfiles

Each app has its own dockerfile in its own folder. Both start from a fresh Ubuntu image, install Python, create a virtual environment, install the requirements, and launch Flask.

**server.dockerfile**

```dockerfile
# syntax=docker/dockerfile:1
FROM ubuntu:latest
WORKDIR /app
RUN apt update && apt install -y python3-full python3-pip
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5001
CMD ["python", "-m", "flask", "--app", "server.py", "run", "--host=0.0.0.0", "--port", "5001"]
```

**client.dockerfile**

```dockerfile
# syntax=docker/dockerfile:1
FROM ubuntu:latest
WORKDIR /app
RUN apt update && apt install -y python3-full python3-pip
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "-m", "flask", "--app", "client.py", "run", "--host=0.0.0.0", "--port", "5000"]
```

Key points:
- `--host=0.0.0.0` is required. Flask's default (127.0.0.1) is only reachable from inside the container.
- A virtual environment avoids pip conflicts with Ubuntu's system packages.
- `requirements.txt` must be saved as UTF-8. A UTF-16 file (common when created with `pip freeze >` in PowerShell) makes `pip install` fail during the build.

## 4. Build and run

Run each pair from its own folder. The trailing `.` in the build command is required.

Server:

```
docker build -f server.dockerfile -t lowcloud-server .
docker run -d --name lowcloud-server -p 5001:5001 lowcloud-server
```

Client:

```
docker build -f client.dockerfile -t lowcloud-client .
docker run -d --name lowcloud-client -p 5000:5000 lowcloud-client
```

Each `docker run` publishes only the one port its container uses.

## 5. Results

### Server in the browser

Browsing to `http://localhost:5001` shows the LowCloud server welcome page.

![LowCloud server in the browser at localhost:5001](screenshots/Server_Running.jpg)

### Server container logs

The Docker Desktop Logs tab shows Flask serving `server.py` on all addresses, port 5001.

![lowcloud-server container logs](screenshots/Server_Docker_Running.jpg)

### Client container logs

The Logs tab shows Flask serving `client.py` on all addresses, port 5000.

![lowcloud-client container logs](screenshots/Client_Server_Running.jpg)

The "development server" warning in both logs is expected. Flask's built-in server is fine for this exercise.

## Troubleshooting notes

| Problem | Cause and fix |
|---------|---------------|
| `docker` not recognized | Docker Desktop not installed or not running, or the terminal was opened before install. Start Docker Desktop and open a new terminal. |
| `docker build` requires 1 argument | The trailing `.` was missing. |
| Build fails at `pip install` | Check `requirements.txt` encoding (must be UTF-8) and remove Windows-only packages. |
| 404 on `/files` or `/list` | Something other than the server was answering on port 5001, such as an old container or the client app. Remove stale containers with `docker rm -f <name>` and check `docker ps -a`. |
| `host.docker.internal` fails | It only resolves from inside a container. When the client runs locally, use `localhost`. When the client runs in Docker, use `host.docker.internal` with port 5001. |
| Socket permission error on port 5000 | Windows reserved the port. Use a different host port, for example `-p 8080:5000`. |
