========================================================================
ARES SDR PRO  —  by N2MDX Unlimited
Version 2.12.0  (December 2026)
========================================================================

ARES SDR Pro is the all-in-one edition of ARES SDR: ONE program that runs
BOTH OpenHPSDR Protocol 1 and Protocol 2 radios, with the WDSP 2.2.0 DSP
engine built in. It is maintained separately from the classic P1 and P2
builds.

RADIOS (one program, both protocols)
  - Protocol 1: Hermes Lite 2, Brick, and other Hermes/Metis-class radios.
  - Protocol 2: ANAN-7000DLE / 8000DLE / G2 / G2-1K, Brick 2, Brick 3.
  - DISCOVER RADIOS finds radios on both protocols and auto-detects the
    protocol per radio (like Thetis/deskHPSDR). CONNECT SELECTED accepts
    either. The Radio Model list holds both protocols in one dropdown.

WDSP ENGINE (Warren Pratt / NR0V, WDSP 2.2.0)
  - Front-panel WDSP button (under SPLIT / PS) routes receive audio through
    WDSP and opens the WDSP RX window. The in-house ARES DSP is untouched
    and switching is instant.
  - WDSP RX window: 24 bandwidth presets (500 Hz - 20 kHz), live WIDTH and
    SHIFT sliders, NR OFF / NR1 / NR2, ANF, SNB, SQL, the full NR2 (EMNR)
    settings (gain method, NPE method, position, artifact elimination,
    trained thresh / T2), and AGC speed + gain.
  - Your ARES MNF manual notches mirror into WDSP automatically while WDSP
    is on.
  - All WDSP window settings, and the PureSignal page tick boxes, are saved
    on exit and restored next launch.
  - Requires an x64 wdsp.dll and libfftw3-3.dll in the program folder -
    BOTH ARE BUNDLED in this package. Use WDSP SELF-TEST on the DSP page to
    confirm the engine loads.
  - NR3 / NR4 / NNR and the NB1 / NB2 noise blankers require a newer
    (deskHPSDR) wdsp.dll and are not available with the bundled build.

ALSO IN THIS VERSION
  - New red / blue "PRO - PROTOCOL 1 & 2" splash screen.
  - The spectrum red centre line now draws BEHIND the VFO flag cards and
    call signs instead of cutting through them.
  - Owner's Manual updated with the Protocol 1 & 2 and WDSP chapters
    (see ARES-SDR-Pro-Owners-Manual-v2.12.0.pdf).

BUILD
  - Run SETUP.bat on Windows (it builds x64 - required for the native WDSP
    DLL), then RUN.bat. See CHANGELOG.txt for the full version history and
    WDSP-README.txt for WDSP setup notes.

------------------------------------------------------------------------
Older ARES-SDR history (classic builds) follows below.
------------------------------------------------------------------------

ARES-SDR v0.7.43 — MAXIMIZE + PROPORTIONAL RESPONSIVE LAYOUT
- Restored the standard Windows title-bar maximize button and resizable window frame.
- Added proportional scaling for the complete main interface from the 1600 x 1000 design canvas.
- Controls, nested panels, custom meters, spectrum areas, labels and fonts scale together using one uniform scale factor; aspect ratio is preserved and unused space is letterboxed rather than stretching the UI.
- Maximizing fills the available Windows desktop work area (on a 1920 x 1080 display, the maximized window uses the screen area available to normal Windows applications).
- Restoring the window returns to the normal layout size. Existing RX/TX EQ settings persistence and all skin/art folders are retained.
- The included EXE is not rebuilt; run BUILD.ps1 on Windows to compile the updated source.

BUILD FIX: TX control group and bandwidth numeric controls are now MainForm fields shared between BuildUi and BuildIntegratedSpectrumPage; fixes CS0103 scope errors reported in v0.7.40 first package.

ARES-SDR v0.7.40 — COMPACT TRANSMIT CONTROL PANEL
- Added a compact carbon-fiber N2MDX TRANSMIT box immediately left of the Noise Reduction box.
- Added six compact toggle buttons: RX EQ, TX EQ, VOX, DEXP, COMP and MIC.
- Added TX bandwidth LOW and HIGH numeric up/down controls.
- Bandwidth controls synchronize with the existing TX cutoff selections and spectrum filter markers.
- TX feature buttons currently provide local UI selection only; they are not yet wired to Thetis CAT/DSP commands.

ARES-SDR v0.7.39 — HPSDR-INSPIRED SPECTRUM WORKSPACE

- Expanded the integrated RX1 spectrum/waterfall surface from 334 px to 390 px high.
- Moved the status/zoom strip and the complete six-control gain/LED panel down to use the available lower workspace.
- Enlarged the containing workspace to 620 px while keeping its bottom inside the 810 px RADIO tab.
- Preserved the right-side tuning controls, receiver controls, meter styles, and all existing artwork/skin folders.
- The classic analog S-meter remains available through the existing meter-style selector.

BUILD: Run BUILD.ps1 on Windows to compile updated source. The EXE in this archive is the original v0.7.38 binary and is not rebuilt.

ARES-SDR — THETIS EDITION v0.7.43

MIC GAIN CONTROL: The MIC GAIN slider and its 20-segment LED bar are displayed beside/below RF POWER in the live spectrum gain strip. Set Thetis Setup > Transmit > Mic Gain Min Gain to -40 dB and Max Gain to +10 dB. The slider maps bottom/center/top to -40/-15/+10 dB and ZZMG000/035/070. CAT updates are sent while dragging (coalesced to avoid flooding the serial link).

BUILD: Run BUILD.ps1 on Windows to compile the updated ARES.cs and ARESHost.cs into fresh executables. The executable currently included in this archive is the original supplied v0.7.35 binary and has not been rebuilt here.

ARES-SDR — THETIS EDITION v0.7.33

POWER METER UPDATE: This build replaces the non-live CAT ZZRM5 reading with Thetis TCI TX_SENSORS streaming. Run SETUP.bat once to rebuild the updated application, then use RUN.bat. The TCI sensor stream supplies live RMS RF watts, peak RF watts and SWR; the power needle follows RMS output during SSB speech and returns to zero when Thetis reports receive. The power scale is set to 0–5 W for the 5 W Hermes-Lite setup. In Thetis, enable the TCI server and use a TCI version that supports TX_SENSORS (Thetis v2.10.3.13 or newer).

ARES-SDR — THETIS EDITION v0.7.20
RX2 FLOATING WINDOW UPDATE

ARES-SDR v0.6.85 — SPECTRUM CONTROL ROW FIT FIX

ARES-SDR v0.6.80 — FIXED 1600x1000 GUI / LIVE METER SHIFT RIGHT / ARES HELMET ICON

Fixed 1600x1000 client workspace. The window is fixed-size with the maximize button disabled. The live radio meter section remains separate and has been shifted right to clear the RX2 VFO panel. ARES helmet icon is applied to the window and embedded into the executable when built.

ARES-SDR v0.6.78 — COMPACT TOP ROW / ALIGNED LIVE METERS

Layout refinement based on the v0.6.75 Windows screenshot:
- Kept LIVE RADIO METERS as a separate section at the top-right.
- Aligned the live meter section directly above the right-side tuning/band/mode/filter control column.
- Tightened the RADIO CONTROLS header height and width.
- Reduced the RX1 and RX2 VFO window height and width while preserving their frequency displays, ON/OFF toggles, READ/SET actions, mode labels and signal bars.
- Moved the spectrum/waterfall workspace upward and aligned its right edge with the left edge of the right-side control column.
- Preserved receiver, CAT/TCI, meter, spectrum, waterfall, and tuning logic.

Build status: source/layout checks and ZIP integrity only. Compile and test on Windows before operating the radio.

ARES-SDR v0.6.75 — CLEAN DUAL-VFO FRONT PANEL

The redundant top-level VFO and mode editors have been removed. RX1/VFO A and RX2/VFO B panels remain the primary receiver controls. The dedicated MODE SELECT panel remains available; CAT frequency/mode state, band presets, and existing radio functions are retained.

ARES-SDR v0.6.72 — COMPACT BAND / MODE / FILTER LAYOUT

Radio-page layout-only update: band buttons are arranged in two columns; mode buttons are arranged in three columns beside the band box; filter controls sit below both. Existing control logic is retained.

ARES-SDR — THETIS EDITION v0.6.61

TUNE toggle fix: green TUNE OFF / red TUNE ON, with immediate visual state update and guarded CAT command transitions.

ARES-SDR v0.6.58
- Added a carbon-fiber RADIO GAIN & DRIVE panel directly below the LIVE TCI IQ WATERFALL status strip.
- AF GAIN uses Thetis CAT AG; AGC GAIN uses ZZAR; RX1 AF/VAC1 feed uses ZZAG; RX2 AF/VAC2 feed uses ZZLE; RF POWER uses ZZPC (0–100%).
- Slider values are sent to Thetis on mouse release or keyboard adjustment and are saved locally. Restored values are not automatically sent to the radio at startup.
- Added a separate momentary TUNE control using ZZTU1/ZZTU0. It releases on mouse-up, pointer leave, focus loss, app deactivation, disconnect and shutdown. TUNE is never activated automatically.
- RX1 AF and RX2 AF sliders control Thetis receiver audio gain routed to the respective VAC feeds; they do not change Windows VAC device-level gain.

- SPAN and FFT selections are saved on change and restored at startup. The saved FFT size is applied to the TCI IQ client on connection.
- 4D waterfall depth orientation is corrected (newest/front at bottom; history recedes upward) and translucent liquid surface fills improve the flowing look.

V0.6.49 COMPACT RADIO CONTROL BUTTONS

V0.6.49 SLIM RAISED RX WINDOWS + LED SIGNAL BARS

ARES-SDR — SDR RADIO CONTROL v0.6.54

Version 0.6.50: moved RADIO / NETWORK / AUDIO navigation below the full ARES logo and subtitle, preserving the bottom edge of the application workspace.

Changes:
- Moved RX1/VFO A and RX2/VFO B windows upward directly beneath the main radio controls.
- Reduced both windows to a slimmer 82-pixel strip with compact frequency readouts and smaller controls.
- Added segmented LED signal-bar graphics beneath both frequency displays.
- RX1 LED bar follows the live Thetis CAT ZZRM0 receive-signal reading.
- RX2 LED bar is a visual placeholder until a distinct RX2 signal-level CAT/TCI source is confirmed; it does not fabricate RX2 signal readings.
- Raised the live spectrum/waterfall workspace to use the recovered vertical space.

The ZIP includes the source and existing skins/meters. Run SETUP.bat on Windows to build using the included build script. Windows compilation and live Thetis testing were not performed in this environment.


v0.6.54 — Selectable 2D / 3D / 4D waterfall visualization
- Added 2D, 3D and 4D mode buttons above the integrated live TCI spectrum/waterfall.
- 2D retains the classic scrolling frequency-versus-time raster waterfall.
- 3D renders recent FFT history as a perspective amplitude surface over frequency and time.
- 4D uses the same live surface with a temporal intensity color layer to distinguish signal history.
- All modes use the same incoming RX1 TCI FFT data and preserve the spectrum trace, frequency scale, center marker and click-to-tune behavior.
- 2D is the default at startup; select another mode at any time while TCI data is running.

Build status: ZIP integrity and source-level checks only. Windows compilation and live Thetis/TCI testing have not been performed in this environment.


v0.6.54 — Draggable horizontal divider between panadapter and waterfall. Drag the cyan handle up/down to resize each display area.


v0.6.55 — Fixed 4D waterfall color-channel overflow by clamping every generated RGB channel to 0–255.
v0.6.54 — Power-on now reads VFO A/B and mode from CAT, then detects the active band from the returned VFO A frequency. Preferences now also retain connection selection, COM/baud or host/port, window size/location, waterfall dimension mode and draggable panadapter/waterfall split. 4D waterfall surface uses a stronger perspective tilt, denser mesh and smoother time-based color evolution.


VERSION 0.6.59 UPDATE
TUNE is now a latched toggle: click TUNE OFF to start carrier; click TUNE ON to stop carrier. It is not released by mouse-up, pointer leave, or window deactivation. Disconnect and application close still force a tune-off safety command.

The gain/drive strip exposes CAT-linked controls: Master AF (ZZAG), AGC threshold (ZZAR), RX1 AF (ZZLA), RX2 AF (ZZLE), and RF drive (ZZPC). Adjustments are sent when the slider is released or changed from the keyboard. Restored slider values are not sent until the user changes a control.


VERSION 0.6.71 UPDATE
The RX VOLUME box is now located on the AUDIO tab, below RX capture and TX audio routing. Its existing control behavior is unchanged.


V0.6.73 TEST NOTES
- Connect ARES-SDR to Thetis using TCI before testing RX1/RX2 ON/OFF. RX1 ON/OFF mutes/unmutes RX1; RX2 ON/OFF enables/disables RX2.
- Click either RX frequency display, type MHz, and press Enter. Escape cancels.
- On the Audio tab, select the Windows playback device, click Start Audio, and confirm the RX2 signal bar follows playback on that endpoint.
- This package was source-checked and ZIP-checked but not compiled here. Compile on Windows and verify receive behavior before any transmit test.


v0.6.80 layout adjustment: shifted the separate Live Radio Meters group 20 px to the right while preserving its 385 px meter display and style selector. Right edge remains aligned at 1540 px.


v0.6.82: Detached the complete LIVE RADIO METERS group into its own movable Windows tool window. The floating meter panel is borderless with no Windows title bar. Drag it by its frame, caption area or non-interactive display area. It remains an owned window, so it follows the main ARES-SDR window when the main window is moved. Closing the meter window hides it rather than destroying it; use SHOW LIVE METERS on the RADIO controls strip to reopen it. Meter telemetry, display-style selection and live meter behavior remain connected to the same ComboMeter instance. The window is owned by ARES-SDR and closes with the main application.


v0.6.82: Removed the floating meter window title bar. Added drag handling to its non-interactive surface areas. The meter window remains owned by the main application (shown with Show(this)), so Windows moves it along with the main ARES-SDR window.


v0.6.85: Shifted the complete spectrum control palette 35 pixels left so the FFT dropdown fits inside the integrated spectrum panel at the fixed 1600 × 1000 GUI size. Button and dropdown dimensions, event handlers, and spectrum functionality are unchanged.


Version 0.7.20: RX2/VFO B spectrum and waterfall now open in a separate movable, resizable window. RX1 retains the full main spectrum area. Close (X) hides the RX2 window without stopping the receiver; use RX2 OFF inside the floating window to stop its TCI stream. The main RX2 button reopens the window while RX2 is active.


v0.7.41 DUAL 10-BAND EQUALIZER
- RX EQ and TX EQ buttons open the shared dual-section 10-band Equalizer Settings window.
- RX and TX each have independent enable, preamp, and 10 frequency-band sliders.
- Equalizer controls are currently front-panel UI controls; DSP/CAT integration with Thetis is not yet wired.

EQUALIZER SETTINGS PERSISTENCE (v0.7.42): RX and TX enable states, preamp levels, and all 10 band gains are saved automatically whenever changed and restored the next time the equalizer window opens. Closing the window also saves the current values. Settings are stored in the existing per-user ARESRemote.settings file.

 v0.7.44 ADAPTIVE DISPLAY: Updated responsive layout to scale horizontal and vertical control geometry independently from the 1600x1000 reference grid. This lets the complete control layout use the available client area on 1920x1080, 2560x1080 ultrawide, and smaller displays while font scaling follows the smaller axis to preserve readable proportions.

V0.7.45 RESPONSIVE WORKSPACE: uniform scaling maintains the original console proportions; additional ultrawide width expands the spectrum/waterfall while keeping the radio control dock at the right edge.

V0.7.46 FULL-WIDTH WORKSPACE FIX: the main tab control now fills the available client area; live meters are explicitly positioned at the top-right; the radio dock is right-aligned and spectrum/waterfall use the remaining center width.
\nV0.7.47 SPECTRUM WIDTH TEST: spectrum/waterfall and zoom strip resize to the RADIO page client width; live meter remains upper-right and radio controls remain right-aligned.\n\nV0.7.48: gain/drive panel is bottom-anchored within the spectrum workspace so all six LED bars remain visible when maximized.\n

ARES-SDR v0.8.0 — Radio Setup Center
- Added RADIO SETUP root tab with dedicated Radio/Network, TCI/CAT, Hardware, Calibration, Antenna/SWR, ADC, Firmware, Transmit and IQ Stream sections.
- Added configurable radio models, IP/network fields, ports, band/pin matrices, calibration values, antenna routing, SWR protection, ADC/DDC mapping, sample rates, TX profiles and IQ options.
- Setup values are saved locally in ARESRemote.RadioSetup and restored at startup.
- SAVE RADIO SETUP is local-first; it does not silently write settings into Thetis or alter live RF hardware. Hardware-specific apply/readback integration remains a separate verified step.
- Existing RADIO operating page and supplied Skins/Knobs/Meters artwork are preserved.


v0.8.1 — C# compiler compatibility correction
- Replaced C# 7 pattern-matching declarations in radio setup persistence/default handling with explicit casts compatible with the existing legacy compiler invocation.
- No UI design or radio setup fields changed.


ARES-SDR v0.8.2 — Active OpenHPSDR Discovery
- Replaced the discovery placeholder with subnet-directed UDP discovery on each selected active Ethernet/Wi-Fi IPv4 interface.
- Sends the 63-byte OpenHPSDR Protocol 1 discovery request to UDP 1024 and parses valid EF FE status replies.
- Displays detected board family, IP address, MAC address, firmware byte and busy/available state; de-duplicates radios by MAC.
- Selecting a discovered radio fills the configured radio IP field. It does not claim to establish the full streaming/CAT session; connection bring-up remains a separate integration step.
- Uses a non-zero request padding byte to avoid a known Protocol 2 General_CC side effect reported by the protocol investigation reference.


ARES-SDR v0.8.3 — Hermes Lite Direct RX Stream (receive-only)
- Added a direct OpenHPSDR Protocol 1 UDP session from the selected local IPv4 interface to the discovered Hermes Lite at UDP 1024.
- START sends the documented 64-byte EF FE 04 01 start-stream command; STOP/form close sends EF FE 04 00.
- Receives and validates 1032-byte EP6 packets (EF FE 01 06), parses both 512-byte subframes and decodes one-DDC 24-bit big-endian I/Q samples into normalized float buffers.
- Displays live packet sequence, packet count, IQ sample count and receive rate in the RADIO SETUP page.
- This is receive-only bring-up. No EP2 control-frame scheduler, frequency writes, DSP demodulation, TX IQ, PTT or RF transmit path is enabled. Spectrum/waterfall binding is the next step after validating live packet reception on the actual Hermes Lite.

v0.8.4 DIRECT HERMES LITE SPECTRUM TEST
1. Stop Thetis and any other program currently using the Hermes Lite.
2. Run BUILD.ps1 (right-click PowerShell / Run with PowerShell, or use your normal build method).
3. Start ARES-SDR and open RADIO SETUP > RADIO / NETWORK.
4. Discover the Hermes Lite, select it, then click START RX STREAM (SAFE).
5. Return to the RADIO tab. The existing RX1 panadapter and waterfall should now show the direct Hermes Lite receive signal.
6. STOP RX STREAM before closing or switching back to another radio client.

The direct spectrum is receive-only. It uses a 4096-point complex FFT with Hann windowing and relative dBFS display. Frequency tuning/control is not yet implemented for the standalone Hermes Lite session, so the current center-frequency readout may still reflect the existing CAT/TCI frequency source. Do not transmit from this milestone.


ARES SDR CINEMATIC STARTUP (INTRO TEST)
Startup sequence: original ARES SDR loading screen, followed by a 20-second Scene 1 cinematic, then the live radio console.
The supplied soundtrack is trimmed to the first 20 seconds and bundled as ARES-SDR-Scene1-20sec.mp3.
Scene assets must remain beside ARES.exe. The original Skins, Meters, Knobs and radio interface assets are retained.
Note: this source package has not been compiled or runtime-tested on Windows in this environment. Run BUILD.ps1 on Windows, then RUN.bat.


v0.9.51 PERFORMANCE / DISPLAY NOTE
This maintenance update reuses waterfall drawing resources and opens the main console maximized.
Run BUILD.ps1 on Windows to rebuild ARES.exe and ARESHost.exe from the included source.
\n\nARES-SDR v0.9.53 DISPLAY STARTUP\nNo manual aspect ratio or border toggle is required. Windows chooses the active monitor work area; ARES maximizes and applies responsive layout. Startup runs splash -> Scene 1 -> main console.\n