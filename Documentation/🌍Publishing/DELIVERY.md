# HARDWARE.BareMetal delivery

HARDWARE.BareMetal is one manifest file. It is served as it sits in the tree.

- **Repository:** https://github.com/LikeDotAudio/APK.softapp.HARDWARE.BareMetal (private), a
  submodule of the APK.audio monorepo at `PODS/POD.THIN/Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`.
- **Build:** none.
- **Images:** `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies the whole
  `PODS/POD.THIN/Softapps` tree to `/srv/www/Softapps` and links it as `/srv/www/APK:Softapps`.
  That image (web-static) is the only one that carries Softapps. Since PLAN-3421.01 the
  Storage-Portal image built by `PODS/POD.database/DATABASE.server.SQL/Docker/Dockerfile` keeps an
  empty `Softapps/` placeholder and its `nginx.conf` proxies `/APK:Softapps/` and `/Softapps/` to
  web-static. The Bare Metal window it points at is part of the OS tree, which web-static also
  carries (`PODS/POD.THIN/OS` to `/srv/www/OS`) and WEB.OsApi copies to list its modules.
- **Where it lands:** `/APK:Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal/display.json` on
  web-static, and the same path on the Storage-Portal at :8080 through the proxy. The launcher lists
  it at `/repo/PODS/POD.THIN/Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`. No container, port,
  volume or config file of its own.
- **After an edit:** run `up-stack.sh WEB.Frontend-Assets`
  (`PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh`). Rebuilding `DATABASE.server.SQL` is no
  longer needed for Softapps, since that image proxies them. Then commit in this repository and bump
  the submodule pointer in APK.audio.
