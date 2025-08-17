graph TD
    Router["Router 192.168.1.254"]
    NAS["OMV NAS 192.168.1.25\nJellyfin:8696"]
    Proxmox["Proxmox 192.168.1.10:8006"]
    Router --> NAS
    Router --> Proxmox
