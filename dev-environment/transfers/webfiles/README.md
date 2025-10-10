
# Mosgarage Auto-Config Package 🚀

This package provides a **unified auto-configuration system** for your Ubuntu/Fedora/Linux environment, optimized for Intel GPUs, stability, containers, and developer workflows.

---

## 📂 Contents

- `install.sh` → Master script that installs dependencies, optimizes GPU, and configures containers.
- `cleanup.sh` → Removes duplicate files, cleans cache, and reclaims space.
- `gpu-optimize.sh` → Intel GPU + Mesa + VAAPI optimizations, Wayland/X11 crash fix.
- `docker-config.sh` → Configures Docker + GPU passthrough for containers.
- `monitor.sh` → Lightweight monitoring script to check system health & GPU status.

---

## ⚡ Features

- Intel GPU crash fix (for VSCode Insider, Wayland/X11 desktop).
- Automatic duplicate file cleanup (safe mode included).
- Optimized Docker runtime for containers with GPU acceleration.
- System stability tuning (swappiness, I/O, memory cache cleanup).
- Container-ready hooks for DevOps and scaling.
- Future-proof modular scripts — add/remove components easily.

---

## 🔧 Installation

1. Extract the package:
   ```bash
   unzip mosgarage-autoconfig_final.zip
   cd mosgarage-autoconfig
   ```

2. Run the master installer:
   ```bash
   chmod +x install.sh
   ./install.sh
   ```

3. (Optional) Run cleanup separately:
   ```bash
   ./cleanup.sh
   ```

4. (Optional) Monitor GPU/system health:
   ```bash
   ./monitor.sh
   ```

---

## 🐳 Docker & Containers

- GPU passthrough is enabled via `--gpus all` (NVIDIA) or Intel i915 mapping.
- Works with:
  - Docker CLI
  - Docker Compose
  - Kubernetes (with minor adjustments)

Example:
```bash
docker run --rm -it --device /dev/dri:/dev/dri myimage
```

---

## 🛡️ Safety Notes

- Scripts are modular → you can comment out sections you don’t need.
- All cleanup operations **ask for confirmation** before deleting files.
- System tunings are reversible (backup configs stored in `/etc/mosgarage-backup`).

---

## 👨‍💻 Maintainer

**Mosgarage**  
Charity/Education Oriented | Future-Ready Development Environments  
GitHub: [https://github.com/mosgarage](https://github.com/mosgarage)

---

Enjoy your optimized, crash-free, future-ready development environment! 🎉
