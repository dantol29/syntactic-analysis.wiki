OCaml project on macOS with Multipass (Ubuntu VM), Docker, and X11 (XQuartz)
Prerequisites (macOS)
Install XQuartz
Download and install from https://www.xquartz.org.
Open XQuartz → Preferences → Security and check:
Allow connections from network clients
Quit and re-open XQuartz.
Install Multipass
If you have Homebrew:
brew install --cask multipass
Verify:
multipass version
1) Launch an Ubuntu VM (Multipass)
multipass launch 22.04 -n ocaml-cloud --disk 10G --memory 2G --cpus 2
multipass list             # confirm it’s “Running”
To enter the VM:
multipass shell ocaml-cloud
You’ll be the ubuntu user inside Ubuntu 22.04.
2) Install Docker inside the VM
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
docker run hello-world      # should print “Hello from Docker!”
3) Bring your repository into the VM
In a macOS terminal (outside the VM), from the folder that contains your repo:
multipass transfer -r ./syntactic-analysis ocaml-cloud:/home/ubuntu/
Back inside the VM:
cd ~/syntactic-analysis
4) Enable X11 (window shows on your Mac)
On macOS, allow the VM’s IP to connect to XQuartz:
VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
xhost + $VM_IP
(Re-run this whenever you restart the VM or your Mac if necessary.)
In the VM, set DISPLAY to your Mac (the VM’s default gateway):
sudo apt update && sudo apt install -y x11-apps
HOST_IP=$(ip route | awk '/default/ {print $3}')
export DISPLAY=${HOST_IP}:0
xeyes     # Test: a little “eyes” window should open on your Mac
If you see the eyes: X11 is working.
5) Build and run the project in Docker (with window)
From inside the VM in the repo:
make docker-build

docker run --rm -it \
  --network host \
  -e DISPLAY=$DISPLAY \
  -e SDL_VIDEODRIVER=x11 \
  -v "$(pwd)/grammar:/app/grammar:ro" \
  syntactic-analysis /app/grammar/main.grm
A window should appear on your Mac. 🎉
Optional: handy aliases (macOS)
Add to ~/.zshrc (or ~/.bashrc):
alias ocamlmp='multipass shell ocaml-cloud'
alias vmip='multipass info ocaml-cloud | awk "/IPv4/{print \$2}"'
Then you can do:
xhost + $(vmip)    # allow VM to use your XQuartz
ocamlmp            # jump into the VM
Troubleshooting
No window appears / xeyes fails
Ensure XQuartz is running and “Allow connections from network clients” is checked.
Run on macOS:
xhost + $(multipass info ocaml-cloud | awk '/IPv4/{print $2}')
In the VM:
HOST_IP=$(ip route | awk '/default/{print $3}')
export DISPLAY=${HOST_IP}:0
xeyes
If macOS firewall is strict, allow incoming connections for XQuartz.
Docker complains about video device
Make sure you passed --network host and set DISPLAY as above.
Try software rendering:
docker run --rm -it --network host \
  -e DISPLAY=$DISPLAY \
  -e SDL_VIDEODRIVER=x11 \
  -e LIBGL_ALWAYS_SOFTWARE=1 \
  -v "$(pwd)/grammar:/app/grammar:ro" \
  syntactic-analysis /app/grammar/main.grm
Need to stop/start/remove the VM
multipass stop ocaml-cloud
multipass start ocaml-cloud
multipass delete ocaml-cloud && multipass purge   # removes it
Summary (cheat sheet)
# macOS
brew install --cask multipass
open -a XQuartz
# XQuartz → Preferences → Security → “Allow connections from network clients”
VM_IP=$(multipass info ocaml-cloud | awk '/IPv4/{print $2}'); xhost + $VM_IP

# VM
multipass launch 22.04 -n ocaml-cloud --disk 10G --memory 2G --cpus 2
multipass shell ocaml-cloud
sudo apt update && sudo apt install -y x11-apps
HOST_IP=$(ip route | awk '/default/{print $3}'); export DISPLAY=${HOST_IP}:0
xeyes

# Docker in VM
# (install Docker once, then:)
cd ~/syntactic-analysis
make docker-build
docker run --rm -it --network host \
  -e DISPLAY=$DISPLAY -e SDL_VIDEODRIVER=x11 \
  -v "$(pwd)/grammar:/app/grammar:ro" \
  syntactic-analysis /app/grammar/main.grm
