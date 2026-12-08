# GoTune Player

A free music player for Windows: bit-perfect playback, native DSD, synced lyrics, a tag and file manager,
and a now-playing screen with animated backgrounds and seek bar effects that move to the music.

[한국어 안내는 아래에 있습니다.](#한국어)

<a href="https://apps.microsoft.com/detail/9mv76s6m771x?mode=direct"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft"/></a>

![Music focus mode with the Fireworks seek bar](assets/focus-fireworks.png)

## Features

- **Sound**: WASAPI exclusive mode. *Pass Through* sends your files to the DAC bit-perfect, at each song's
  own sample rate. *Hi-Res (Upscale)* optionally upsamples by whole multiples (×2, ×4 or the highest your
  device takes) with a choice of three filters, or converts to
  DSD64/DSD128. DSD files (DSF, DFF) go out as they are (DoP). Equalizer, reverb and limiter.
- **One library** for the music on your PC and in network folders on a NAS or server (WebDAV, FTP, SFTP, Samba).
  FLAC, MP3, M4A, OGG, WAV, WMA, DSF and DFF.
- **Lyrics**: synced lyrics, and GoTune can time plain lyrics to a song by itself, entirely on your PC.
- **Tags and files**: edit tags, covers and lyrics and look them up on MusicBrainz, iTunes, Deezer and LRCLIB;
  rename files from their tags, find duplicates, merge folders, with undo.
- **Something to look at**: a now-playing screen tinted by the cover, music focus mode and a screen saver with
  animated backgrounds (Aurora, Nebula, Warp, Street lights and more), and 15 seek bar effects (Fireworks,
  Flame, Tesla coil, Shooting stars…). Each can be toned down or turned off.
- Mini player, an always-on-top HUD for lyrics, global hotkeys, playing on from the tray.
- English, 한국어, 日本語, 简体中文, 繁體中文.

![The 15 seek bar effects](assets/seekbar-effects.png)

## Download

- **Microsoft Store (recommended)**: [GoTune Player](https://apps.microsoft.com/detail/9mv76s6m771x).
  Installs and updates through the Store.
- **Installer**: **GoTunePlayer-win-Setup.exe** from the [latest release](https://github.com/Mr-gossida/GoTunePlayer-releases/releases/latest).
  It installs without administrator rights and updates itself. If the .NET 10 Desktop Runtime is missing,
  the installer downloads it (Windows may ask for administrator rights then). The installer isn't code-signed
  yet, so Windows may show "Windows protected your PC": choose **More info → Run anyway**.

Windows 10 or 11, 64-bit.

## Free to use, not open source

GoTune Player is free for personal and work use under its [license (EULA.txt)](EULA.txt). This repository
holds the installers only; the source code isn't published. Please share a link to this page rather than the
installer file.

## Privacy

GoTune Player collects no personal data and has no usage statistics or ads. What it sends when looking up
tags, covers and lyrics, and what it keeps on your PC, is in the [privacy policy (PRIVACY.md)](PRIVACY.md).

## Open-source components

The open-source components in GoTune Player and their licenses are listed in
[licenses/THIRD-PARTY-NOTICES.txt](licenses/THIRD-PARTY-NOTICES.txt) (also under Settings › About in the app).
The source of TagLibSharp (GNU LGPL 2.1) is in [licenses/source](licenses/source).

## Feedback

Bugs and ideas are welcome in [Issues](https://github.com/Mr-gossida/GoTunePlayer-releases/issues).

---

## 한국어

Windows용 음악 플레이어 GoTune Player의 공식 배포 저장소입니다.

- 내 PC의 음악 폴더와 네트워크 폴더(WebDAV · FTP · SFTP · Samba)의 곡을 한 목록에서 재생
- 단독 모드(WASAPI Exclusive)와 비트 퍼펙트 출력, DSD 그대로 출력(DoP)과 DSD 변환
- 태그 · 커버 · 가사 편집, 온라인에서 태그 · 커버 · 가사 찾기
- 노래를 듣고 싱크 가사 만들기 (PC 안에서 처리)
- 파일 이름 정리, 중복 곡 찾기, 폴더 합치기
- 미니 플레이어, HUD, 음악 집중 모드, 화면 보호기

### 내려받기

- **Microsoft Store (추천)**: [GoTune Player](https://apps.microsoft.com/detail/9mv76s6m771x)에서 설치하면 업데이트도 Store가 해 줍니다.
- **설치 파일**: [최신 버전](https://github.com/Mr-gossida/GoTunePlayer-releases/releases/latest)에서 **GoTunePlayer-win-Setup.exe** 를 내려받아 실행하세요.
  - Windows 10 · 11 (64비트)에서 쓸 수 있습니다.
  - 설치 마법사에서 설치 위치와 바로 가기, Windows 시작 시 자동 실행을 고를 수 있습니다.
  - 관리자 권한 없이 설치됩니다. .NET 10 Desktop Runtime이 없으면 설치 마법사가 내려받아 함께 설치합니다.
    이때 Windows가 관리자 권한을 물을 수 있습니다.
  - 아직 코드 서명이 되어 있지 않아 "Windows의 PC 보호" 창이 뜰 수 있습니다. **추가 정보 → 실행**을 눌러 진행하세요.
  - 새 버전은 앱이 알아서 받아 다음 시작 때 적용합니다. 설정 › 정보 › 업데이트에서 직접 확인할 수도 있습니다.
  - 제거는 Windows 설정 › 앱 › 설치된 앱에서 GoTune Player를 고르고 **제거**를 누르세요.
    설정과 라이브러리 정보를 함께 지울지 고를 수 있습니다.

### 사용 조건

- GoTune Player는 무료로 개인·업무 용도에 쓸 수 있습니다. 사용 조건은 [사용권 계약(EULA.txt)](EULA.txt)을 확인하세요.
- 이 저장소에는 설치 파일만 제공하며, GoTune Player의 소스 코드는 공개하지 않습니다.
- 다른 사람에게 알릴 때는 설치 파일 대신 이 페이지 주소를 공유해 주세요.

### 개인정보

GoTune Player는 개인정보를 수집하지 않으며, 사용 통계나 광고가 없습니다. 태그 · 커버 · 가사를 찾을 때 외부에 보내는
정보와 PC에 저장되는 정보는 [개인정보 처리방침(PRIVACY.md)](PRIVACY.md)에 있습니다.

### 오픈소스 라이선스

GoTune Player에는 오픈소스 구성 요소가 들어 있습니다. 목록과 라이선스는 [licenses/THIRD-PARTY-NOTICES.txt](licenses/THIRD-PARTY-NOTICES.txt)에 있으며, 앱의 설정 › 정보에서도 볼 수 있습니다.

TagLibSharp(GNU LGPL 2.1)의 소스 코드는 [licenses/source](licenses/source)에 있습니다.

### 문의

문제나 제안은 [Issues](https://github.com/Mr-gossida/GoTunePlayer-releases/issues)에 남겨 주세요.
