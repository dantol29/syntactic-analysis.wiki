# 🐫 OCaml Project Setup with Multipass, Docker, and X11 (macOS)

This guide shows how to run the OCaml project in a lightweight Ubuntu VM (via **Multipass**) on macOS, using **Docker** for builds and **XQuartz** to display SDL/X11 windows.

---

## 📦 Prerequisites (on macOS)

1) **Install XQuartz**
   - Download from <https://www.xquartz.org>
   - Open **XQuartz → Preferences → Security** and enable:
     - ✅ **Allow connections from network clients**
   - Quit and restart XQuartz after enabling.

2) **Install Multipass**
   ```bash
   brew install --cask multipass
   ```
   Verify:
   ```bash
   multipass version
   ```

---

## 🚀 Step 1 — Launch Ubuntu VM
```bash
multipass launch 22.04 -n ocaml-cloud --disk 10G --memory 2G --cpus 2
multipass list
multipass shell ocaml-cloud
```
You are now inside an Ubuntu 22.04 VM as user `ubuntu`.

---

## 🧰 Step 2 — Install build tools inside the VM (needed for `make`)
Run the following **inside the VM**:
```bash
sudo apt update
sudo apt install -y build-essential make git opam m4 pkg-config x11-apps
```
- `make` is required to run `make docker-build`.
- `x11-apps` gives you `xeyes` to test X11 forwarding later.

---

## 🐋 Step 3 — Install Docker inside the VM
Still inside the VM:
```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
docker run hello-world
```

---

## 📁 Step 4 — Transfer your repository
From **macOS** (outside the VM), in the folder that contains your repo:
```bash
multipass transfer -r ./syntactic-analysis ocaml-cloud:/home/ubuntu/
```
Back **inside the VM**:
```bash
cd ~/syntactic-analysis
```

---

## 🪟 Step 5 — Enable X11 (window appears on your Mac)

1) On **macOS**, allow the VM to connect to XQuartz:
   ```bash
   VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
   xhost + $VM_IP
   ```

2) In the **VM**, set `DISPLAY` to your Mac (the VM's default gateway):
   ```bash
   HOST_IP=$(ip route | awk '/default/ {print $3}')
   export DISPLAY=${HOST_IP}:0
   xeyes   # test — an eyes window should pop up on your Mac
   ```

---

## 🧱 Step 6 — Build & Run via Docker (inside the VM)
```bash
make docker-build

docker run --rm -it \
  --network host \
  -e DISPLAY=$DISPLAY \
  -e SDL_VIDEODRIVER=x11 \
  -v "$(pwd)/grammar:/app/grammar:ro" \
  syntactic-analysis /app/grammar/main.grm
```
A window should appear on your Mac 🎉

---

## 🧠 Step 7 — Make X11 persistent (no need to retype `$DISPLAY`)
After verifying that XQuartz + X11 works (you saw the `xeyes` window once), run this **once inside the VM**:

```bash
echo '
# X11 forwarding for Multipass + Mac
HOST_IP=$(ip route | awk "/default/ {print \$3}")
export DISPLAY=${HOST_IP}:0' >> ~/.bashrc && source ~/.bashrc
```

Then test:
```bash
echo $DISPLAY
xeyes
```

From now on, every time you `multipass shell ocaml-cloud`, the VM will automatically set the correct `DISPLAY` variable 🎉

---

## ⚙️ Troubleshooting

- **No window / X11 errors**
  - Ensure XQuartz is running and “Allow network clients” is enabled.
  - On macOS:
    ```bash
    xhost + $(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
    ```
  - In VM:
    ```bash
    HOST_IP=$(ip route | awk '/default/ {print $3}')
    export DISPLAY=${HOST_IP}:0
    xeyes
    ```

- **Docker "No available video device"**
  - Make sure `--network host` is set and `DISPLAY` is exported as above.
  - Try software rendering if needed:
    ```bash
    -e LIBGL_ALWAYS_SOFTWARE=1
    ```

- **Clean start**
  ```bash
  multipass stop ocaml-cloud
  multipass delete ocaml-cloud
  multipass purge
  ```

---

## ✅ Quick Summary

```bash
# macOS
open -a XQuartz
VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}'); xhost + $VM_IP

# VM
sudo apt update
sudo apt install -y build-essential make git opam m4 pkg-config x11-apps

# Repo
multipass transfer -r ./syntactic-analysis ocaml-cloud:/home/ubuntu/   # (run on macOS)
cd ~/syntactic-analysis                                                # (in VM)

# X11
HOST_IP=$(ip route | awk '/default/ {print $3}'); export DISPLAY=${HOST_IP}:0
xeyes

# Make X11 persistent (once)
echo '
# X11 forwarding for Multipass + Mac
HOST_IP=$(ip route | awk "/default/ {print \$3}")
export DISPLAY=${HOST_IP}:0' >> ~/.bashrc && source ~/.bashrc

# Docker
# (install Docker as in Step 3 once)
make docker-build
docker run --rm -it --network host \
  -e DISPLAY=$DISPLAY -e SDL_VIDEODRIVER=x11 \
  -v "$(pwd)/grammar:/app/grammar:ro" \
  syntactic-analysis /app/grammar/main.grm
```

---