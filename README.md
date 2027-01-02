# GoTune Player

**The music player you hear with your eyes.**

A free music player for Windows. Feel each song's mood in visuals: the screen takes on the album's mood,
the seek bar dances to the beat, and the lyrics flow with the song. Play the music files on your PC and NAS, your way.
No ads. No account. No personal data collected.

[한국어 안내는 아래에 있습니다.](#한국어)

<a href="https://apps.microsoft.com/detail/9mv76s6m771x?mode=direct"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft"/></a>

![The music player you hear with your eyes](assets/store-01-stage.png)

| | |
|---|---|
| ![The main window: cover, lyrics and library on one screen](assets/store-00-main.png) | ![Your music, your way: the library](assets/store-07-library.png) |
| ![Dazzling fireworks on every beat](assets/store-02-fireworks.png) | ![Lyrics that follow the song](assets/store-03-lyrics.png) |
| ![A screen tinted by the album's mood](assets/store-05-cover-color.png) | ![Manage tags with ease](assets/store-08-tags.png) |

## Features

- **Visual effects**: a screen tinted by each song's album cover; 17 backgrounds, including the four seasons of one
  town, a rainy night street and Aurora; 16 seek bar effects that dance to the beat, including Fireworks, Flame, Fireflies and Starlight;
  a music focus mode and a screen saver that fill the whole screen. The effects can follow the mood of each song,
  and each can be toned down or turned off.
- **K-pop concert**: a concert hall in the background, where singers, dancers and bands perform to the song playing,
  with lights, dances and a finale that change from song to song.
- **Lyrics that follow the song**: synced lyrics flow line by line, and light up word by word where the timing of
  the words is known. With plain lyrics, AI on this PC times them word by word; it listens on your PC, and the
  song is never sent anywhere. Keep the lyrics over other windows while you work (mini player and HUD player).
- **Your music, your way**: music from PC folders, NAS, cloud and shared folders in one list. Network songs play
  instantly after the first listen. Browse by song, artist, album, folder or playlist, with song details in columns in
  a wide window. GoTune shows where songs play from, be it one album, one artist or everything. Playlists saved as
  files by other players can be imported.
- **A play screen of your own**: a listening layout with needle level meters and the waveform of the whole song, or the
  list and the lyrics together beside a large cover.
- **Internet radio**: add a station's address, or import a playlist file that holds some, and listen to it from your
  playlists. No list of stations is included.
- **Listening history**: a calendar of album covers shows what you played on each day. It is kept on your PC,
  with a copy in your own OneDrive if you want one.
- **Listening without gaps**: gapless playback, volume leveling by song or album (ReplayGain), and a sleep timer.
- **Tidy, without deleting**: missing tags, covers and lyrics found online, filling empty fields only. Auto-fill
  finds all three, and one click on a result puts them in. File names are tidied up from their tags, and
  characters a file name can't hold become look-alikes (K/DA → K／DA). Duplicates are set aside, never deleted.
  Tidying files can be undone.
- **Untouched, or tuned to taste**: bit-perfect output straight from the source, or a 10- and 31-band equalizer
  to suit your ears.
- **Sound from other apps**: hear another app's music through GoTune's equalizer, or let only the visuals move to it
  (picking a single app needs Windows 11).
- **Lights**: Philips Hue lights that glow with the music and the background.
- A full backup of playlists, history and settings in one file, by hand or automatically.
- Hotkeys, playing on from the tray, start with Windows. English, 한국어, 日本語, 简体中文, 繁體中文, Español, Deutsch.

![Seek bar effects](assets/seekbar-effects.png)

### Advanced specs

- Output modes: Standard, Hi-Res (Upscale), Pass Through.
- *Pass Through*: bit-perfect output in WASAPI exclusive mode, at each song's own sample rate (with GoTune's
  volume at 100%).
- *Hi-Res (Upscale)*, optional: upsampling by whole multiples (×2, ×4 or the highest your device takes) with a
  choice of three filters.
- DSD (DSF, DFF): played as is over DoP when the DAC supports it. *DSD remastering* converts regular songs to
  DSD64/DSD128.
- 10- and 31-band equalizer with presets, reverb and limiter. Audio path view, maximum sample rate per device.
- Formats: FLAC, MP3, M4A, OGG, Opus, WAV, AIFF, WavPack, APE, WMA, DSF, DFF, and albums in one file with a CUE sheet.
- Network locations: NAS and Nextcloud (WebDAV), Windows shared folders, SFTP, FTP, FTPS.
- Internet radio: station addresses, and M3U, M3U8, PLS and XSPF files with them.
- Lookups: tags from MusicBrainz, iTunes and Deezer, lyrics from LRCLIB.
- Play screen that grows with big windows (QHD, 4K), effect levels from Maximum to Off.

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

**눈으로 듣는 감성 뮤직 플레이어, GoTune Player.**

곡의 분위기를 비주얼로 느껴보세요. PC와 NAS의 음악 파일을 자유롭게 재생하세요.
광고 없음. 계정 없음. 개인정보 수집 없음.

이 저장소는 GoTune Player의 공식 배포 저장소입니다.

- 앨범의 분위기로 물드는 화면, 한 마을의 봄·여름·가을·겨울, 비 오는 밤거리, 오로라 등 배경 17가지
- 가수와 댄서, 밴드가 곡에 맞춰 공연하는 K-POP 콘서트 배경. 조명과 안무, 피날레가 곡마다 다릅니다.
- 불꽃놀이, 반딧불, 별빛 등 비트에 따라 춤추는 재생바 효과 16가지
- 곡의 분위기에 맞춰 저절로 바뀌는 화면 효과
- 화면 가득 즐기는 음악 집중 모드와 화면 보호기
- 노래에 맞춰 한 줄씩 흐르는 싱크 가사. 일반 가사가 있으면 AI가 이 PC에서 단어까지 시간을 맞춰 드립니다.
  (노래와 가사는 외부로 보내지 않습니다.)
- 부르는 단어가 하나씩 밝아지는 단어 싱크 가사. 단어마다 부르는 시간은 LRCLIB에서 찾거나 이 PC에서 만듭니다.
- 바늘이 움직이는 레벨 미터와 곡 전체의 파형을 보며 듣는 감상 레이아웃, 목록과 가사를 한쪽에 모은 레이아웃
- PC 폴더, NAS, 클라우드, 공유 폴더의 음악을 한 목록에서 재생
- 방송 주소를 추가해 듣는 인터넷 라디오 (방송국 목록은 들어 있지 않습니다)
- 전체 곡, 아티스트, 앨범, 폴더, 재생목록으로 찾고, 넓은 창에서는 곡 정보를 열로 보기
- 다른 플레이어에서 파일로 저장한 재생목록 가져오기
- 날마다 들은 음악을 달력으로 보는 청취 기록. 기록은 이 PC에 저장되고, 원하면 내 OneDrive에 백업할 수 있습니다.
- 곡 사이 끊김 없이 재생, 음량 평준화, 예약 종료
- 빠진 태그, 커버, 가사를 자동 채우기로 한꺼번에 찾고, 결과를 한 번 눌러 넣기
- 태그에 맞춰 파일 이름 정리, 파일 이름에 쓸 수 없는 문자는 모양이 비슷한 문자로 바꾸기 (K/DA → K／DA)
- 중복 곡은 지우지 않고 따로 보관, 파일 정리는 되돌리기 가능
- 원본 소스 그대로 BitPerfect 출력, 10·31밴드 이퀄라이저
- 다른 앱의 음악을 GoTune의 이퀄라이저로 듣거나, 그 음악에 맞춰 화면만 움직이는 외부 소리 (앱 하나만 고르려면 Windows 11 필요)
- 음악과 배경에 맞춰 빛나는 Philips Hue 조명 연결
- 재생목록, 기록과 설정을 파일 하나로 저장하는 전체 백업과 자동 백업
- 미니 플레이어, HUD 플레이어, 단축키, 트레이에서 계속 재생
- FLAC, MP3, M4A, OGG, Opus, WAV, AIFF, WavPack, APE, WMA, DSF, DFF. 한 파일로 된 앨범은 CUE 시트가 있으면 곡으로 나눠 재생
- 한국어, English, 日本語, 简体中文, 繁體中文, Español, Deutsch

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
