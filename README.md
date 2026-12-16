![FrameJetty — From camera to Mac, automatically.](assets/banner.png)

# FrameJetty - From Camera to MacOS Photo Transfer

Send photos straight from your camera to your Mac. FrameJetty lives in the menu bar, shows the latest shots as they arrive and saves them in a folder you choose. You can also send them to Apple Photos.

**[Download FrameJetty for Mac](https://github.com/djgm1/FrameJetty/releases/latest/download/FrameJetty.zip)** · [All releases](https://github.com/djgm1/FrameJetty/releases) · [☕ Buy me a coffee](https://buymeacoffee.com/danieljgmas)

For Intel and Apple silicon Macs running macOS 13 Ventura or later.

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

Look for **FTP transfer** in your camera’s network menu. Wi-Fi alone isn’t enough. Try sending one JPEG and check that it appears in your incoming folder.

### Camera index

These 41 cameras have manufacturer-documented FTP support. Select a model to open its documentation. The columns show **built-in** connections only. Some cameras can use additional accessories.

[Canon](#canon) · [Nikon](#nikon) · [Sony](#sony) · [Fujifilm](#fujifilm) · [Ricoh](#ricoh)

- 🟢 **Tested with FrameJetty** — a user has confirmed a successful photo transfer.
- 🟡 **Expected to work** — the manufacturer documents the same FTP setup as a tested camera. We’re waiting for a transfer report.
- ⚪ **Awaiting confirmation** — the manufacturer documents FTP support, but we need more evidence for this model.
- 🔴 **Known issues** — a reported compatibility problem affects transfers. See the linked issue for details.

A successful transfer confirms the setup used for that test. Other firmware versions and connection methods may behave differently.

[Report a successful transfer or a problem](https://github.com/djgm1/FrameJetty/issues/new?title=Camera%20report%20-%20&body=Camera%20model%20and%20firmware%3A%0AFrameJetty%20and%20macOS%20versions%3A%0AWi-Fi%20or%20Ethernet%20and%20any%20accessory%3A%0ADid%20a%20photo%20arrive%20in%20the%20incoming%20folder%3F%0AWhat%20worked%20or%20went%20wrong%3F%0A%0APlease%20omit%20passwords%2C%20network%20addresses%20and%20personal%20details.) to help keep the index up to date. Reports for unlisted cameras are welcome too.

#### Canon

| Camera | Wi-Fi FTP | Ethernet FTP | FrameJetty |
| --- | :---: | :---: | --- |
| [EOS R1](https://cam.start.canon/en/C018/manual/html/UG-06_Network_0060.html) | Yes | Yes | ⚪ Awaiting confirmation |
| [EOS R3](https://cam.start.canon/en/C010/manual/html/UG-06_Network_0070.html) | Yes | Yes | ⚪ Awaiting confirmation |
| [EOS R5](https://cam.start.canon/en/C003/manual/html/UG-06_Network_0070.html) | Yes | No | ⚪ Awaiting confirmation |
| [EOS R5 Mark II](https://cam.start.canon/en/C017/manual/html/UG-06_Network_0060.html) | Yes | No | ⚪ Awaiting confirmation |
| [EOS R6](https://cam.start.canon/en/C004/manual/html/UG-06_Network_0070.html) | Yes | No | ⚪ Awaiting confirmation |
| [EOS R6 Mark II](https://cam.start.canon/en/C012/manual/html/UG-07_Network_0070.html) | Yes | No | ⚪ Awaiting confirmation |
| [EOS R6 Mark III](https://cam.start.canon/en/C022/manual/html/UG-07_Network_0070.html) | Yes | No | ⚪ Awaiting confirmation |
| [EOS 5D Mark IV](https://my.canon/en/support/6200376100) | Yes | No | ⚪ Awaiting confirmation |
| [EOS-1D X](https://gdlp01.c-wss.com/gds/0/0300015640/02/EOS-1D_X_WiredLAN_Instruction_Manual_EN.pdf#page=15) | No | Yes | ⚪ Awaiting confirmation |
| [EOS-1D X Mark II](https://gdlp01.c-wss.com/gds/7/0300023257/02/EOS-1D_X_Mark_II_Wired-LAN_Instruction_Manual_EN.pdf#page=9) | No | Yes | ⚪ Awaiting confirmation |
| [EOS-1D X Mark III](https://cam.start.canon/en/C001/manual/html/UG-06_Network_0070.html) | Yes | Yes | ⚪ Awaiting confirmation |

For wired FTP, the [EOS R5 Mark II](https://cam.start.canon/en/C017/manual/html/UG-06_Network_0050.html) needs a BG-R20EP battery grip or CF-R20EP cooling fan.

#### Nikon

| Camera | Wi-Fi FTP | Ethernet FTP | FrameJetty |
| --- | :---: | :---: | --- |
| [Z9](https://onlinemanual.nikonimglib.com/z9/en/11_connecting_to_computers_or_ftp_servers_04.html) | Yes | Yes | ⚪ Awaiting confirmation |
| [Z8](https://onlinemanual.nikonimglib.com/z8/en/ftp_servers_connecting_via_wireless_lan_92.html) | Yes | No | ⚪ Awaiting confirmation |
| [Z6 III](https://onlinemanual.nikonimglib.com/z6III/en/ftp_servers_connecting_via_wireless_lan_95.html) | Yes | No | ⚪ Awaiting confirmation |
| [Z5 II](https://onlinemanual.nikonimglib.com/z5II/en/ftp_servers_connecting_via_wireless_lan_101.html) | Yes | No | ⚪ Awaiting confirmation |
| [Z50 II](https://onlinemanual.nikonimglib.com/z50II/en/25-04.html) | Yes | No | ⚪ Awaiting confirmation |
| [Zf](https://onlinemanual.nikonimglib.com/zf/en/ftp_servers_connecting_via_wireless_lan_94.html) | Yes | No | ⚪ Awaiting confirmation |
| [D6](https://onlinemanual.nikonimglib.com/d6/en/04_basic_photography_and_playback_04.html) | No | Yes | ⚪ Awaiting confirmation |
| [D5](https://download.nikonimglib.com/archive2/PZI4a00i06Cr028eki6292WAfu77/D5NWG_%28En%2901.pdf#page=12) | No | Yes | ⚪ Awaiting confirmation |

The [D6](https://onlinemanual.nikonimglib.com/d6/en/04_basic_photography_and_playback_04.html) needs a WT-6 transmitter for wireless FTP. Its Ethernet port works directly. The [Z8](https://onlinemanual.nikonimglib.com/z8/en/ftp_servers_connecting_via_ethernet_93.html) supports wired FTP with a USB-to-Ethernet adapter.

#### Sony

The α7R V is the reference camera for the yellow entries below. Their guides describe the same [FTP server settings](https://helpguide.sony.net/di/ftp_2230/v1/en/contents/FTP_server_registration.html) for the host, port, login and secure protocol. For FrameJetty, set **Secure Protocol** to **Off** on a trusted private network.

| Camera | Wi-Fi FTP | Ethernet FTP | FrameJetty |
| --- | :---: | :---: | --- |
| [α1](https://helpguide.sony.net/di/ftp_2040/v1/en/contents/TP1000426161.html) | Yes | Yes | 🟡 Expected to work |
| [α1 II](https://helpguide.sony.net/di/ftp_2440/v1/en/contents/FTP_server_connection.html) | Yes | Yes | 🟡 Expected to work |
| [α9](https://helpguide.sony.net/di/ftp/v1/en/contents/TP0002043780.html) | Yes | Yes | 🟡 Expected to work |
| [α9 II](https://helpguide.sony.net/di/ftp/v1/en/contents/TP0002043780.html) | Yes | Yes | 🟡 Expected to work |
| [α9 III](https://helpguide.sony.net/di/ftp_2380/v1/en/contents/FTP_server_connection.html) | Yes | Yes | 🟡 Expected to work |
| [α7 III](https://helpguide.sony.net/di/ftp/v1/en/contents/TP0002043780.html) | Yes | No | 🟡 Expected to work |
| [α7 IV](https://helpguide.sony.net/di/ftp_2110/v1/en/contents/TP1000657888.html) | Yes | No | 🟡 Expected to work |
| [α7 V](https://helpguide.sony.net/di/ftp_2540/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |
| [α7R III](https://helpguide.sony.net/di/ftp/v1/en/contents/TP0002043780.html) | Yes | No | 🟡 Expected to work |
| [α7R IV](https://helpguide.sony.net/di/ftp/v1/en/contents/TP0002043780.html) | Yes | No | 🟡 Expected to work |
| [α7R V](https://helpguide.sony.net/di/ftp_2230/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟢 Tested with FrameJetty |
| [α7R VI](https://www.sony.com/electronics/support/e-mount-body-ilce-7-series/ilce-7rm6/specifications) | Yes | No | ⚪ Awaiting confirmation |
| [α7S III](https://helpguide.sony.net/di/ftp_2410/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |
| [α7C II](https://helpguide.sony.net/di/ftp_2360/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |
| [α7CR](https://helpguide.sony.net/di/ftp_2370/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |
| [FX3](https://helpguide.sony.net/di/ftp_2210/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |
| [FX30](https://helpguide.sony.net/di/ftp_2220/v1/en/contents/FTP_server_connection.html) | Yes | No | 🟡 Expected to work |

#### Fujifilm

| Camera | Wi-Fi FTP | Ethernet FTP | FrameJetty |
| --- | :---: | :---: | --- |
| [GFX100 II](https://fujifilm-dsc.com/en/manual/gfx100ii/connections/ftp_upload/) | Yes | Yes | ⚪ Awaiting confirmation |
| [GFX100S II](https://fujifilm-dsc.com/en/manual/gfx100s-ii/connections/ftp_upload/) | Yes | No | ⚪ Awaiting confirmation |

**Additional accessory option** — The [X-H2S](https://fujifilm-dsc.com/en/manual/x-h2s_connection/overview_usage/ftp_upload/index.html) supports FTP with the FT-XH file transmitter. We’re awaiting a FrameJetty report for this setup too.

#### Ricoh

| Camera | Wi-Fi FTP | Ethernet FTP | FrameJetty |
| --- | :---: | :---: | --- |
| [G800SE](https://www.ricoh-imaging.co.jp/japan/dc/support/manual_pdf/g/G800_J.pdf#page=139) | Yes | No | ⚪ Awaiting confirmation |
| [G900SE](https://www.ricoh-imaging.co.jp/english/support/qa/g900/index.html) | Yes | No | ⚪ Awaiting confirmation |
| [G900SE II](https://www.ricoh-imaging.co.jp/english/support/qa/g900-2/) | Yes | No | ⚪ Awaiting confirmation |

### Connection tips

**Trouble connecting?** Check that the Mac's IP address still matches the camera profile. If you changed your port or login while FrameJetty was running, click Stop and then Start. You can export a setup card to keep your settings handy.

## Keep in touch

Check **Settings → Updates** for new versions. [Tell me which camera you use](https://github.com/djgm1/FrameJetty/issues/new) and how your first transfer went.

If FrameJetty saves you a trip to the card reader, [buy me a coffee](https://buymeacoffee.com/danieljgmas).
