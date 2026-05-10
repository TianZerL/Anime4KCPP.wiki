# Install
Take MPC-BE as example:
1. Click `View -> Options` in main menu item.
2. Open `External Filters` section.
3. Click `Add Filter...` then `Broswe...` to find `ac_filter_ds.dll`.
4. Check `Perfer` option to active filter.
5. By default, the DSFilter uses CPU processing for best compatibility. Double-click the filter to open its settings interface and modify it to `OpenCL` or `CUDA` to enable GPU acceleration.

<img width="742" height="611" alt="image" src="https://github.com/user-attachments/assets/a6d83691-09c8-4d1d-9ae8-9bf2fee6bef8" />
<img width="591" height="587" alt="image" src="https://github.com/user-attachments/assets/69a73516-303d-4c82-9e44-24adbd975505" />

# Uninstall
1. Click `Remove` to remove from player.
2. Delete dll file from disk.
3. open `regedit.exe` and go to `HKEY_CURRENT_USER\Software`, delete `Anime4KCPP` section if you do not want to keep the configuration.

# Support Color Format
- I420
- IYUV
- YV12
- NV12
- P010
- P016
- YV16
- P210
- P216
- YV24
- NV24
