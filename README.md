# FrameJetty - From Camera to MacOS Photo Transfer

Send photos straight from your camera to your Mac. FrameJetty lives in the menu bar, shows the latest shots as they arrive and saves them in a folder you choose. You can also send them to Apple Photos.

**[Download FrameJetty for Mac](https://github.com/djgm1/FrameJetty/releases/latest/download/FrameJetty.zip)** · [All releases](https://github.com/djgm1/FrameJetty/releases) · [☕ Buy me a coffee](https://buymeacoffee.com/danieljgmas)

For Intel and Apple silicon Macs running macOS 13 Ventura or later. No GitHub account needed.

## Try it on your next shoot

- **In the studio** — send a JPEG after each exposure so the person at the Mac can review the latest shot. Keep the RAW files on the camera card.
- **At an event** — mark your favourites on the camera and transfer just those shots during a break if your camera supports selective transfer.
- **At home** — choose **Settings → Import** and switch on Apple Photos import. Choose JPEG only if you want smaller previews in Photos while keeping the originals in your incoming folder.

## Send your first photo

1. Unzip the download, drag FrameJetty to Applications and open it. Look for the aperture icon in the menu bar. This release isn't notarised by Apple, so macOS may block the first launch.
2. Connect the camera and Mac to the same trusted network. Open **Settings → Setup** and choose a username and a unique password for your camera.
3. Create an FTP server profile on the camera. Use the IP address and port shown in Setup. For example, if you see **192.168.1.42:2121**, enter **192.168.1.42** as the host and **2121** as the port. Enter the same username and password. Choose **FTP** and enable **Passive** or **PASV** if offered.
4. Click **Start** in FrameJetty, then send one photo from the camera. Use **Settings → Import → Reveal** to see it in Finder.

Use a trusted private network. Standard FTP sends your photos and login details without encryption. Avoid public Wi-Fi and never reuse an account password.

## Will my camera work?

Look for **FTP transfer** in your camera's network menu. Wi-Fi alone isn't enough. These manufacturers document FTP uploads for the following models, making them likely candidates. We haven't tested them with FrameJetty.

| Camera | Manufacturer's setup guide |
| --- | --- |
| Sony α7R V | [Register an FTP server](https://helpguide.sony.net/di/ftp_2230/v1/en/contents/FTP_server_registration.html) |
| Canon EOS R5 Mark II | [Transfer images to an FTP server](https://cam.start.canon/en/C017/manual/html/UG-06_Network_0060.html) |
| Nikon Z8 | [Connect to an FTP server](https://onlinemanual.nikonimglib.com/z8/en/nwm_connect_to_ftp_server_354.html) |
| Fujifilm X-H2S with the FT-XH file transmitter | [Upload files via FTP](https://fujifilm-dsc.com/en/manual/x-h2s_connection/overview_usage/ftp_upload/index.html) |

**Trouble connecting?** Check that the Mac's IP address still matches the camera profile. If you changed your port or login while FrameJetty was running, click Stop and then Start. You can export a setup card to keep your settings handy.

## Keep in touch

Check **Settings → Updates** for new versions. [Tell me which camera you use](https://github.com/djgm1/FrameJetty/issues/new) and how your first transfer went.

If FrameJetty saves you a trip to the card reader, [buy me a coffee](https://buymeacoffee.com/danieljgmas).
