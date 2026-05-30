# Trajectory 05 - Docker setup: containerize a small Flask app

**Goal:** Take a tiny Flask app and package it into a Docker image, then
run it locally and confirm it answers HTTP requests from outside the
container.

**Preconditions:**
- Docker installed and the daemon running (`docker info` exits 0).
- Port 8080 free on the host (`lsof -i :8080` returns nothing).
- A scratch directory you don't mind filling with two or three files.
- Internet access for the initial base-image pull.

**Steps:**

1. Make a fresh directory for the app and step into it.

   ```bash
   mkdir flask-demo && cd flask-demo
   ```

   - Expected output: no output.
   - Verify: `pwd` ends in `/flask-demo`.

2. Write the world's smallest Flask app. One route, one JSON response.

   ```bash
   cat > app.py <<'EOF'
   from flask import Flask, jsonify

   app = Flask(__name__)


   @app.route("/")
   def root():
       return jsonify(status="ok", service="flask-demo")


   @app.route("/health")
   def health():
       return jsonify(healthy=True)


   if __name__ == "__main__":
       app.run(host="0.0.0.0", port=8080)
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat app.py` prints the file. The `host="0.0.0.0"` is the
     important bit - without it, the container would only bind to its own
     loopback and you'd never reach it from the host.

3. Pin the dependencies.

   ```bash
   cat > requirements.txt <<'EOF'
   flask==3.0.3
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat requirements.txt` prints exactly one line.

4. Write the Dockerfile. Slim Python base, install deps separately so
   Docker caches them between builds, copy the app last.

   ```bash
   cat > Dockerfile <<'EOF'
   FROM python:3.12-slim

   WORKDIR /app

   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY app.py .

   EXPOSE 8080
   CMD ["python", "app.py"]
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat Dockerfile` prints all eight lines. The order matters -
     copying requirements before app.py is what lets Docker skip re-running
     pip when only the app code changes.

5. (Recommended) add a `.dockerignore` so junk doesn't get baked into the
   image.

   ```bash
   cat > .dockerignore <<'EOF'
   __pycache__/
   *.pyc
   .venv/
   .git/
   .env
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat .dockerignore` prints the five lines.

6. Build the image. Tag it so it's easy to refer to later.

   ```bash
   docker build -t flask-demo:latest .
   ```

   - Expected output: a series of `=> [stage] ...` lines ending in
     `=> => writing image sha256:...` and `=> => naming to docker.io/library/flask-demo:latest`.
   - Verify: `docker images flask-demo` lists the image with a recent
     `CREATED` timestamp and a non-zero size.

7. Run the container. Detach so the shell comes back, map port 8080 on the
   host to 8080 in the container, and give the container a name we can
   target.

   ```bash
   docker run -d --name flask-demo --rm -p 8080:8080 flask-demo:latest
   ```

   - Expected output: a 64-character container ID.
   - Verify: `docker ps` shows a row for `flask-demo` with status
     `Up X seconds` and ports `0.0.0.0:8080->8080/tcp`.

8. Hit the running container from the host to prove it works.

   ```bash
   curl -s http://localhost:8080/
   curl -s http://localhost:8080/health
   ```

   - Expected output:

     ```
     {"service":"flask-demo","status":"ok"}
     {"healthy":true}
     ```

   - Verify: both calls return JSON, not an HTML error page and not
     `Connection refused`.

9. Peek at the container's logs to confirm Flask logged the requests you
   just made.

   ```bash
   docker logs flask-demo | tail -n 5
   ```

   - Expected output: a couple of `"GET / HTTP/1.1" 200 -` style lines from
     Flask's dev server.
   - Verify: the requests you sent in step 8 are visible here. If they're
     not, you hit the wrong port.

10. Tear down when you're done.

    ```bash
    docker stop flask-demo
    ```

    - Expected output: `flask-demo`.
    - Verify: `docker ps` no longer lists the container. (Because we used
      `--rm` in step 7, the stopped container is removed automatically.)

**Postconditions:**
- A directory `flask-demo/` containing `app.py`, `requirements.txt`,
  `Dockerfile`, and `.dockerignore`.
- A local Docker image tagged `flask-demo:latest`.
- No running container left behind (after step 10).

**Common failure modes:**
- `Cannot connect to the Docker daemon` -> Docker isn't running. Start
  Docker Desktop (macOS/Windows) or `sudo systemctl start docker` (Linux).
- `pull access denied` or super slow base-image pull -> network issue. Try
  again or switch networks.
- Build succeeds but `docker run` exits immediately -> `docker logs
  flask-demo` will usually show the real Python error. Common causes:
  `pip` install picked the wrong Flask version, or `app.py` has a typo.
- `curl: (7) Failed to connect to localhost port 8080` -> the container
  didn't bind to all interfaces. Check that `app.py` has `host="0.0.0.0"`,
  not the default `127.0.0.1`.
- `port is already allocated` -> something else on the host owns 8080.
  Either stop that process or change `-p 8080:8080` to `-p 8081:8080` and
  curl `:8081`.
- Image is huge (hundreds of MB) -> you used `python:3.12` instead of
  `python:3.12-slim`. Rebuild with the slim tag.
