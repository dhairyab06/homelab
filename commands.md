## Commands

### NVIDIA Driver

```bash
sudo dnf install almalinux-release-nvidia-driver -y
sudo dnf install nvidia-open-kmod nvidia-driver nvidia-driver-cuda -y
```

```bash
nvidia-smi
```

---

### Docker Engine & Compose

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo [https://download.docker.com/linux/centos/docker-ce.repo](https://download.docker.com/linux/centos/docker-ce.repo)
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo systemctl enable --now docker
```

```bash
docker compose version
```

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

### Dockhand Deployment

```bash
mkdir -p ~/dockhand && cd ~/dockhand
cat << 'EOF' > docker-compose.yml
services:
  dockhand:
    image: fnsys/dockhand:latest
    container_name: dockhand
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - dockhand_data:/app/data

volumes:
  dockhand_data:
EOF
docker compose up -d
```

---

### NVIDIA Container Toolkit

```bash
curl -s -L [https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo](https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo) | \
  sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

---

### Firewall Rules

```bash
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --permanent --add-port=8096/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=61208/tcp
sudo firewall-cmd --reload
```

---

### FileBrowser Quantum Config

```bash
mkdir -p /home/dhruv/homelab/filebrowser-quantum
sudo tee /home/dhruv/homelab/filebrowser-quantum/config.yaml > /dev/null << 'EOF'
server:
  cacheDir: /home/filebrowser/data/tmp
  sources:
    - path: /srv/Downloads
      name: Downloads
      config:
        defaultEnabled: true
    - path: /srv/Pictures
      name: Pictures
      config:
        defaultEnabled: true
    - path: /srv/Videos
      name: Videos
      config:
        defaultEnabled: true
    - path: /srv/qbittorrent
      name: qBittorrent
      config:
        defaultEnabled: true
    - path: /srv/homelab
      name: Homelab
      config:
        defaultEnabled: true
EOF
```
