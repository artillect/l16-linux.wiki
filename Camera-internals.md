How the L16's cameras work, as far as this port has worked them out, and how the Linux code talks to them. It's written for anyone reverse engineering the L16 further, or writing their own camera software. Knobs for users are on [[Tinkering]].

Everything here was learned by tracing the stock LightOS camera (its I2C traffic, the ASICs' debug logs and the stock libraries) and then trying it on Linux. Where something is a guess, it says so.

## The hardware

The L16 has 16 camera modules behind three **camera ASICs** made by Light (stock calls the subsystem "CCB"). The ASICs run the sensors, exposure, focus and the mirrors themselves. The phone's SoC (an APQ8096) only sends them commands and receives images.

| Modules | Focal length | Notes |
|---|---|---|
| A1-A5 | 28 mm | A2 is monochrome |
| B1-B5 | 70 mm | moving mirrors |
| C1-C6 | 150 mm | moving mirrors; C6 is monochrome |

| ASIC | Its modules | CSI-2 link to the SoC |
|---|---|---|
| ASIC1 | A1 A5 B2 B4 B5 C5 | CSIPHY0 (also the only one that carries the preview) |
| ASIC2 | A2 A3 A4 B1 B3 C2 | CSIPHY1 |
| ASIC3 | C1 C3 C4 C6 | CSIPHY2 |

```mermaid
flowchart LR
    subgraph SoC["APQ8096"]
        I2C["I2C (blsp2 i2c5)"]
        IRQ["GPIO 123 (interrupt)"]
        PHY0["CSIPHY0 → CSID0"]
        PHY1["CSIPHY1 → CSID1"]
        PHY2["CSIPHY2 → CSID2"]
        ISPIF["ISPIF"]
        V0["VFE0 RDI0 → /dev/video0<br/>preview"]
        V1["VFE0 RDI1 → /dev/video1<br/>ASIC1 photos"]
        V2["VFE0 RDI2 → /dev/video2<br/>ASIC2 photos"]
        V3["VFE1 RDI0 → /dev/video3<br/>ASIC3 photos"]
    end
    ASIC1["ASIC1 (I2C 0x08)<br/>A1 A5 B2 B4 B5 C5"]
    ASIC2["ASIC2<br/>A2 A3 A4 B1 B3 C2"]
    ASIC3["ASIC3<br/>C1 C3 C4 C6"]
    I2C <-->|commands, message queue| ASIC1
    ASIC1 -->|queue not empty| IRQ
    ASIC1 <-->|relays commands| ASIC2
    ASIC1 <-->|relays commands| ASIC3
    ASIC1 -->|"4 lanes: VC0 preview, VC1 photos"| PHY0
    ASIC2 -->|"4 lanes: VC1 photos"| PHY1
    ASIC3 -->|"4 lanes: VC1 photos"| PHY2
    PHY0 --> ISPIF
    PHY1 --> ISPIF
    PHY2 --> ISPIF
    ISPIF --> V0
    ISPIF --> V1
    ISPIF --> V2
    ISPIF --> V3
```

Other facts:

- **Control:** only ASIC1 is on the SoC's I2C bus, at 7-bit address `0x08` (stock's code writes it as the 8-bit `0x10`). It relays commands to ASIC2 and ASIC3; how is not known.
- **Power and boot:** the boot straps (GPIOs 23 and 79) stay low. The enables (GPIOs 130, 13, 128) are raised in that order. The ASICs boot from their own flash; nothing is uploaded at boot.
- **GPIO 40:** ASIC3 only receives frames from its modules if GPIO 40 has **no pull**, as stock sets it. Mainline's default pull-down silently cut ASIC3 off.
- **Debug UARTs:** each ASIC has a debug UART (ttyMSM1-3 at 460800 baud) that logs every command it gets and names its own errors. Read it before guessing.
- **Unused lines:** the ASICs also sit on SPI, but stock only uses that to flash their firmware; nothing goes over it while the camera runs.

## The Linux side

```mermaid
flowchart TB
    App["l16-camera<br/>(or Snapshot, Megapixels)"]
    Gst["GStreamer libcamerasrc"]
    Lc["libcamera: simple pipeline + software ISP"]
    Drv["light-ccb kernel driver"]
    Camss["CAMSS (qcom camera interface)"]
    Tools["l16-shoot · l16-lri-assemble"]
    LRI[".lri file → chiaro / Lumen"]
    App --> Gst --> Lc
    Lc -->|"/dev/video0"| Camss
    App -->|"V4L2 controls, capture ioctls<br/>(/dev/v4l-subdevN)"| Drv
    App -->|"v4l2-ctl streams on /dev/video1-3"| Camss
    Drv -->|I2C| ASICs["ASICs"]
    ASICs -->|CSI-2| Camss
    App --> Tools --> LRI
```

- **light-ccb** (kernel, `drivers/media/i2c/light-ccb.c`, in [kernel/patches](https://github.com/artillect/l16-linux/tree/main/kernel/patches)):
  - Powers and boots the ASICs, and powers them off again after 60 s idle.
  - Starts and stops the preview with the video stream.
  - Reads the ASICs' message queue every 50 ms.
  - Exposes exposure, focus, zoom, flash and metering as V4L2 controls.
  - Takes photos through ioctls (`LIGHT_CCB_IOC_CAPTURE`, `LIGHT_CCB_IOC_TRANSFER`). Raw message ioctls are there for experiments.
- **CAMSS** (patched):
  - Carries two virtual channels over ASIC1's link at once: the preview on VC0 and photos on VC1, with data type 0x30.
  - Sends each to its own RDI.
  - Lets the photo paths join a pipeline that's already streaming.
  - The module options are in [light-lfc-camss.conf](https://github.com/artillect/l16-linux/blob/main/pmaports/device/testing/device-light-lfc/light-lfc-camss.conf).
- **libcamera** (patched, in [pmaports/temp/libcamera](https://github.com/artillect/l16-linux/tree/main/pmaports/temp/libcamera)): the simple pipeline's software ISP debayers the preview. The patches add manual white balance, and stop `libcamerasrc` dropping controls set while streaming.
- **The camera app** ([l16-camera](https://github.com/artillect/l16-linux/tree/main/l16-camera)):
  - Shows the preview and sets the driver's controls.
  - Keeps the three photo streams running for its whole life. Stopping an idle RDI times out in CAMSS and leaves it unusable until a reboot.
  - Puts each photo's records together into an LRI file.

## Messages

- **Commands:** the host writes `[u16 transaction id, big-endian][u16 command, little-endian][body]`.
  - The top 3 bits of the transaction id are a kind stock uses: 1 autofocus, 2 mirrors, 3 commands, 4 capture, 5 settings. The rest is a counter.
  - Commands with bit 15 set (`0x8xxx`, `0x9000`) are answered with a reply.
- **Reading the queue:** write `00 00` and read 8 bytes `{u16 type, u16 length, 4 bytes}`. If the length is over 4, write `01 00` and read the rest. The interrupt line (GPIO 123) is active while the queue has something.
- **Keep reading it:** if nobody reads the queue while previewing, it backs up until ASIC1 stops answering.
- **Pacing:** messages sent back to back get dropped, so the driver spaces them 15 ms apart.

Message types:

| Type | What |
|---|---|
| 1 | reply: the transaction id and a status (1 = done; for autofocus 1 focused, 2 failed) |
| 2 | queue empty |
| 3 | event; `04 xx` every 10 s is the temperature, xx °C |
| 7 | auto exposure: u64 exposure ns, f32 (the digital "boost", probably), f32 gain (ISO/100). The last byte's bit 0 = the flash would fire |
| 8 | photo descriptor: records held for a photo |

Commands:

| Command | Body | What |
|---|---|---|
| `0x0201` | u32 Unix time, ... | set the time (at open) |
| `0x8000` | `01 00 00 02` / `01 00 00 00` | open / close |
| `0x002e` | use case, crop | crop for a use case (3 preview, 5 capture) |
| `0x0033` | use case, ... | a use case's exposure settings (some fields unknown) |
| `0x9000` | `03 00` / `05 00` | use case: 3 preview, 5 capture |
| `0x8002` | module mask (3 bytes), `11 00 00` on / `10 00 00` off; for photos 3 bytes per module | stream on/off (preview), capture start/stop |
| `0x005c` | f32 zoom factor | 1.0 = 28 mm, up to 5.36 (150 mm). The ASICs meter and focus for it |
| `0x8059` | `00` | move the mirrors for the zoom (after `0x005c` with a mirror transaction id) |
| `0x0060` | AE mode, `00`, regions, `00 3c`, count, regions | AE mode (Android's: 1 on, 2 auto flash, 3 flash always), and metering regions `{u16 x, y, w, h, weight}` |
| `0x0067` | f32 gain, f32 gain, u64 ns, u64 ns | exposure; zeros are the ASIC's choice (see below) |
| `0x0062` | u16 | EV compensation: 2^EV in 8.8 fixed point, in thirds (`0x80` -1 EV, `0x100` 0, `0x200` +1) |
| `0x0061` | `01` / `00` / `02` | AE lock / unlock / precapture metering |
| `0x006a` | `01 01` / `00 01` | stacked capture on / off |
| `0x0065` | `01` / `00` | tripod mode (stock switches it by itself) |
| `0x0066` | u16, u16 | pre-flash currents, before focusing or a photo with flash |
| `0x8058` | `01`, reason, u16 x, y, w, h, weight | autofocus on a window in the module's 4160x3120 pixels (stock's centre: 1958,1482, 200x200) |
| `0x8006` | 16 bytes | the photo's id, stored in its LRI |
| `0x8010` | `05 00`, count | burst: frames per module |
| `0x8015` | `01`, `0x50` + ASIC index, `00 00` | send the next photo record over that ASIC's link |

## Exposure

`0x0067` is `{f32 gain, f32 gain, u64 exposure ns, u64 ns}`, with gain = ISO/100. A zero leaves that part to the ASICs:

| Mode | Gain | Exposure | `0x006a` |
|---|---|---|---|
| auto | 0 | 0, 0 | `01 01` |
| ISO priority | set | 0, max 15 s | `00 01` |
| shutter priority | 0 | set, set | `00 01` |
| manual | set | set, set | `00 01`, and `0x0060` mode 1 |

The sensors' **analog gain stops at 7.75 (ISO 775)**. Above that, stock has the phone's ISP apply the rest as digital gain, up to 4.13x at ISO 3200. It records the real ISO only in the LRI's view preferences (`image_gain`), because every module's own gain reads 7.75. The reference module (A1, or B4 from 70 mm on) always runs one stop under the others.

## The preview

The preview comes from one module at a time, binned 2:1 to 2080x1560 RAW10 on ASIC1's link: A1 below 70 mm, and B4 from 70 mm up to 150 mm, cropped. Stock never previews on the C modules.

Starting it:

1. Open (`0x8000`), and set the capture and preview use cases' crop and exposure (`0x002e`, `0x0033`).
2. Use case 3 (`0x9000`), then stream on (`0x8002`).
3. Exposure (`0x0062`, `0x0067`, `0x006a`, `0x0060`) and the zoom (`0x005c`).

Zooming as stock does:

- Send `0x005c` continuously while zooming.
- When the zoom settles, move the mirrors (`0x005c` + `0x8059`).
- To change the previewing module, send use case 3 again and stream on the new one. Nothing is stopped.
- The zoom factor must match the previewing module, or the ASIC skips auto exposure.

## Photos

```mermaid
sequenceDiagram
    participant App as l16-camera
    participant Drv as light-ccb
    participant ASIC as ASICs
    participant CAMSS as CAMSS /dev/video1-3
    App->>Drv: LIGHT_CCB_IOC_CAPTURE (modules, flags)
    Drv->>ASIC: 0x0061 02 (precapture, unless quick)
    Drv->>ASIC: 0x8002 preview off, 0x002e + 0x9000 use case 5
    Drv->>ASIC: 0x8006 id, 0x8010 burst, 0x8002 capture start
    ASIC-->>Drv: type 8 descriptors (records per ASIC)
    Drv->>ASIC: 0x8002 stop, 0x9000 use case 3, preview on, 0x0061 00
    Drv-->>App: records held by each ASIC
    Note over App: the preview is back (about 0.35 s)
    loop each record
        App->>Drv: LIGHT_CCB_IOC_TRANSFER (ASIC n)
        Drv->>ASIC: 0x8015
        ASIC-->>CAMSS: one record over VC1, data type 0x30
    end
    App->>App: records → LRI (l16-lri-assemble)
```

- **What gets captured:** a photo takes every module for its zoom range (28 mm: A1-A5 + B1-B5; 70 mm and 150 mm: B1-B5 + C1-C6). The ASICs hold the frames while the preview carries on, and several photos fit, so the next one can be taken before the last has been transferred.
- **Records:** each record is 16,228,352 bytes. CAMSS receives it as a 1408x9219 RAW10 frame. Each frame holds one module's full 4160x3120 image as a little-endian 10-bit bitstream, not MIPI-packed. The last record of each ASIC holds its LRI header.
- **LRI files:** the records are already LRI blocks (a `LELR` header, then images and a `LightHeader` protobuf), so an LRI is those blocks back to back. Stock adds the camera's factory calibration and the view preferences, and so does `l16-lri-assemble`, from `/var/lib/l16/lri-device-blocks.bin` cut from one of the camera's own stock LRIs. Those blocks identify the camera, so they stay on the device.
- **Stacking:** in auto the ASICs stack several exposures per module (4) when they judge the scene dark, and always when the photo is taken without the precapture metering. `0x006a 00 01` turns stacking off.
- **Colour:** each module's Bayer order differs (the LRI's `sensor_bayer_red_override`). The factory calibration holds each module's red/green and blue/green response under standard illuminants, which is where the camera app's white balance presets come from. The ASICs don't white-balance anything.

## Careful

- **Never run stock's `fw_update.sh`, or `prog_app_p2` in its program or calibration modes.** They reflash the ASICs. Stock runs `fw_update.sh` at every boot, and it reflashes them if they don't answer within 3 seconds.
- **Don't drive the boot straps (GPIOs 23, 79) high.**
- **Don't read CAMSS registers through `/dev/mem` while its clocks are off.** It hangs the SoC.
- **Autofocus on B2 or B5 alone** makes ASIC1 stop answering until it's reset. Focus through A1, B4 or C5, as stock does.

## Finding out more

- **Trace the stock camera's commands:** on Android (rooted with Magisk), turn on the kernel's I2C trace events for the camera bus (adapter 11) and do one thing at a time in the stock app:
  ```sh
  su -c 'T=/sys/kernel/debug/tracing; echo "adapter_nr==11" > $T/events/i2c/i2c_write/filter; echo 1 > $T/events/i2c/i2c_write/enable; echo 1 > $T/tracing_on'
  ```
- **Read the ASICs' logs:** with the debug UARTs you can see what the ASICs think of each command.
- **Log the Linux side:** on Linux, `light_ccb.debug=1` logs every message the driver sends and every auto exposure push (see [[Tinkering]]).
