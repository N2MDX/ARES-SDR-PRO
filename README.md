========================================================================
ARES SDR PRO  —  by N2MDX Unlimited
Version 2.13.43  (December 2026)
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
    (see ARES-SDR-Pro-Owners-Manual-v2.13.43.pdf).

BUILD
  - Run SETUP.bat on Windows (it builds x64 - required for the native WDSP
    DLL), then RUN.bat. See CHANGELOG.txt for the full version history and
    WDSP-README.txt for WDSP setup notes.
