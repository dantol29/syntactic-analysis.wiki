
# 🐫 OCaml Project Setup with Multipass, Docker, and X11 (macOS)

This guide explains how to run the OCaml project in a lightweight Ubuntu VM (via **Multipass**) on macOS, using **Docker** for builds and **XQuartz** to display graphical windows (SDL / X11).

---

## 📦 Prerequisites

### macOS
1. **Install XQuartz**
   - Download from [https://www.xquartz.org](https://www.xquartz.org)
   - Open **XQuartz → Preferences → Security**
     - ✅ Enable **Allow connections from network clients**
   - Quit and restart XQuartz after enabling.

2. **Install Multipass**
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

You’re now in an Ubuntu 22.04 VM.

---

## 🧰 Step 2 — Install build tools and Docker inside the VM
Run these commands **inside the VM**:

```bash
sudo apt update
sudo apt install -y build-essential make git opam m4 pkg-config
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg]   https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
docker run hello-world
```

---

## 📁 Step 3 — Transfer your repository
On macOS (outside the VM):
```bash
multipass transfer -r ./syntactic-analysis ocaml-cloud:/home/ubuntu/
```

Inside the VM:
```bash
cd ~/syntactic-analysis
```

---

## 🪟 Step 4 — Enable X11 (window forwarding to macOS)
1. On macOS, allow the VM to connect to XQuartz:
   ```bash
   VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
   xhost + $VM_IP
   ```

2. Inside the VM:
   ```bash
   sudo apt update && sudo apt install -y x11-apps
   HOST_IP=$(ip route | awk '/default/ {print $3}')
   export DISPLAY=${HOST_IP}:0
   xeyes   # test — eyes window should appear on your Mac
   ```

---

## 🧱 Step 5 — Build & Run via Docker
Inside the VM:
```bash
make docker-build

docker run --rm -it   --network host   -e DISPLAY=$DISPLAY   -e SDL_VIDEODRIVER=x11   -v "$(pwd)/grammar:/app/grammar:ro"   syntactic-analysis /app/grammar/main.grm
```

The SDL window should appear on your Mac 🎉

---

## ⚙️ Troubleshooting

- **No window / X11 error**
  - Ensure XQuartz is running and “Allow network clients” is checked.
  - Run on macOS:
    ```bash
    xhost + $(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
    ```
  - In VM:
    ```bash
    HOST_IP=$(ip route | awk '/default/{print $3}')
    export DISPLAY=${HOST_IP}:0
    xeyes
    ```

- **Docker "No video device"**
  - Add:
    ```bash
    -e LIBGL_ALWAYS_SOFTWARE=1
    ```

---

## 🧭 Useful commands
| Action | Command |
|---------|----------|
| Enter VM | `multipass shell ocaml-cloud` |
| List VMs | `multipass list` |
| Stop VM | `multipass stop ocaml-cloud` |
| Start VM | `multipass start ocaml-cloud` |
| Delete VM | `multipass delete ocaml-cloud && multipass purge` |
| Get VM IP | `multipass info ocaml-cloud` |

---

## ✅ Summary

```bash
# macOS
open -a XQuartz
VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}'); xhost + $VM_IP

# VM
sudo apt install -y build-essential make git opam m4 pkg-config x11-apps
HOST_IP=$(ip route | awk '/default/ {print $3}'); export DISPLAY=${HOST_IP}:0
xeyes

# Docker
cd ~/syntactic-analysis
make docker-build
docker run --rm -it --network host   -e DISPLAY=$DISPLAY -e SDL_VIDEODRIVER=x11   -v "$(pwd)/grammar:/app/grammar:ro"   syntactic-analysis /app/grammar/main.grm
```
