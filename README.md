# LG V35 ThinQ (judyp) LineageOS 24.0

**English** | [한국어](#한국어-안내)

This is an **unofficial LineageOS 24.0 (Android 17)** build for the LG V35 ThinQ (judyp, Snapdragon 845). Only the **Korean LM-V350N (SKT)** was tested. Other V35 models, including the LM-V350AWM, were not tested. LineageOS does not support this build.

The first public build is `24.0-20261212`. Its Android security patch level is **2026-12-01**. This is a vanilla `userdebug` build signed with public AOSP test-keys. There is no root access by default (`ro.debuggable=0`).

**Google apps are not included.** If you want them, you can install MindTheGapps 17 arm64 from recovery after installing the ROM.

## Downloads

Get the files for `24.0-20261212` from [Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases). Before installing, compare the SHA-256 of each downloaded file with its entry in `SHA256SUMS.txt`. If a value differs, stop.

- `lineage-24.0-20261212-UNOFFICIAL-judyp.zip` is the ROM (about 1.05 GB).
- `boot.img` contains LineageOS Recovery. The release also includes `dtbo.img` and `vbmeta.img`.
- The source zip and the full kernel source are listed under [Sources](#sources).

## Before you install

- **Back up your data somewhere other than the phone.** Switching from official LineageOS or another ROM requires a data wipe. Official LineageOS and this build use different signing keys.
- You need an unlocked bootloader and the firmware specified in the [official LineageOS installation guide for judyp](https://wiki.lineageos.org/devices/judyp/install/). Follow that guide for both steps. The test phone was already prepared, so neither step was tested again.
- The V35 uses A/B slots. If you want Google apps, reboot to recovery after installing the ROM so they go on the new slot.
- **Use this build at your own risk.** The test-keys are public. Anyone can sign a zip that this recovery will accept. Only install files you trust.

## First install

The test phone was running official LineageOS 22.2 for judyp. These steps start in LineageOS Recovery. Connect the phone to a PC with `adb`.

1. Choose **Apply update → Apply from ADB**. Run this command on the PC.

   ```
   adb sideload lineage-24.0-20261212-UNOFFICIAL-judyp.zip
   ```

2. If the signing keys differ, recovery shows a signature warning. This is expected when coming from official LineageOS. If you verified the ROM and trust its source, choose **Yes** to continue.
3. Choose **Advanced → Reboot to recovery**. The phone now runs the LineageOS 24.0 recovery from the new slot.
4. Choose **Factory reset → Format data / factory reset**. This erases your data. Recovery formats `/data` and `/metadata`.
5. **Optional Google apps** — Choose **Apply update → Apply from ADB** and run `adb sideload <zip>` on the PC, replacing `<zip>` with the filename of the MindTheGapps 17 arm64 package. Recovery warns that the package is not signed with its keys; choose **Yes** if you trust the file.
6. Choose **Reboot system now**. On the test phone, the first boot on empty data took about 68 seconds. The setup wizard worked, and Android set up file-based encryption and metadata encryption. With MindTheGapps installed, Google sign-in worked.

## Updating

Open **Settings → System → Updater**. The app reads the [judyp OTA list](https://raw.githubusercontent.com/sonseh/lg-v35-judyp-lineage/main/ota/judyp.json). **Recent changes** is set to open this repository's [Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases).

- **Local update (tested)** — Download and verify the ROM zip, then choose **Install local update** in Updater and select the zip. It installed in the background. After rebooting into the new build, both data and Google apps were still there.
- **Network update (not yet tested)** — This is the first public build. Downloading an update from the list in Updater has not been tested yet.
- **Recovery** — Sideloading the ROM again **removes Google apps**. To put them back, repeat the optional Google apps step above before booting Android. Updating from inside Android keeps them.

## What works and what was not tested

Tested on the LM-V350N on 2026-12-12.

| Status | Feature | Result |
| --- | --- | --- |
| Works | System | Boot, SELinux enforcing, file-based and metadata encryption, A/B slot switching. |
| Works | Display and touch | 1440 × 2880 at 60 Hz, Native, sRGB and P3 color modes, brightness and touch. |
| Works | Wireless | Wi-Fi including 5 GHz. The hotspot starts, Bluetooth switches on and off, and NFC turns on. |
| Works | SKT SIM | LTE data and sending SMS worked. An outgoing call connected over 3G (CSFB). |
| Works | Cameras | Rear main, rear wide and front cameras, plus rear video recording. |
| Works | Fingerprint | Enrollment and unlock. Set a screen lock PIN or pattern first. |
| Works | Sensors and power | 33 hardware sensors, vibration, charging and battery statistics. |
| Works | Media | Audio outputs were detected. Video playback worked, including SOOP live streams (checked on an earlier test build with the same kernel fix). Screen recording used the hardware H.264 encoder. |
| Works | USB on Windows | MTP file transfer and ADB. ADB stays connected in file transfer mode. |
| Works | Optional Google apps | With MindTheGapps 17, Google Play services runs as a privileged app from its EROFS APEX. The Play Store opens and sign-in works. |
| Not tested | Calls and messages | Incoming calls and MMS. |
| Not tested | Accessories and display | Bluetooth audio, headphone jack, NFC tags and wireless display. |
| Not tested | GPS | Outdoor position fix. |
| Known issues | VoLTE | Unsupported. The LineageOS tree has no IMS service app for this device. Calls use 3G (CSFB). |
| Known issues | GPS | The GNSS HAL starts and reports satellites, but the phone did not get a fix indoors. |
| Known issues | Network controls | Kernel 4.9 lacks the eBPF features Android 17 needs. With the compatibility code, per-app data usage, data limits and firewall rules may not work. |
| Known issues | Thermal control | There is no thermal HAL, as on official LineageOS 22.2 for judyp. LG's thermal-engine handles temperature control. |
| Known issues | App compatibility | Keystore attestation errors were seen. Apps that require hardware key attestation or Play Integrity may fail. |
| Known issues | SELinux | A few denials remain in the logs. No effect on functionality was seen. |

ADB is off by default after setup. To use it in Android, enable USB debugging in Developer options and choose **Allow** for each PC (`ro.adb.secure=1`).

## Kernel and Android changes

These are the main changes from upstream LineageOS 24.0.

- **LG SDM845 kernel 4.9.337** — Backported `MADV_WIPEONFORK` for Android 17 and the `F_SEAL_FUTURE_WRITE` memfd seal to fix SOOP crashes. Added EROFS and LZ4 v1.7.3 for the Google Play services APEX. Other changes cover the cpuset v2 mount flag, unknown SELinux extended permissions, module signing with BoringSSL/CMS and Clang build fixes.
- **Device support** — Adapted the Android 17 HALs and SELinux policy for kernel 4.9. Updated the device manifest to target level 7, added the AIDL touch HAL and gesture map, and updated fingerprint TEE access, the Gralloc2 mapper, GNSS 1.1 and QMI policy. `prng_seeder` waits for `/dev/hw_random`. APEX packages ship uncompressed.
- **Device fixes** — Fixed the rear camera's laser autofocus labels, detection of the end of the boot animation, A/B partition labels for `laf` and `oem`, and sensor registry access. Stopped LG's USB helper so Windows keeps ADB in file transfer mode. Updater now uses this repository's OTA list and release notes.
- **Shared Android code** — Adapted Connectivity, DnsResolver and netd to run without eBPF. Restored the session keyring in system/core and vold for file encryption on kernel 4.9. Smaller changes cover libhidl, zygote, build paths and build memory settings.

The temporary debugging changes in the commit history were reverted.

## Sources

- `sources-24.0-20261212-judyp.zip` contains the patches by project, a pinned manifest and the local manifest.
- `kernel-lge-sdm845-2b3880329-24.0-20261212.tar.xz` contains the full kernel source for this build.

To rebuild, use `repo init` with the LineageOS manifest on the `lineage-24.0` branch. Run `repo sync` using the pinned manifest and the local manifest from the zip. Apply each project's patches with `git am` in that project. Run `source build/envsetup.sh`, `lunch lineage_judyp-cp2a-userdebug` and `m bacon` in order.

## Bug reports

When reporting a problem in [this repository](https://github.com/sonseh/lg-v35-judyp-lineage), include your model, build tag, previous ROM, installation or update method and any GApps package you installed. Give the steps to reproduce it, what you expected and what happened. For a mobile network problem, include the carrier.

**Never post your IMEI, serial numbers or logs containing personal data.** Check any log excerpt before sharing it.

## Credits

Thanks to LineageOS and the LG SDM845 maintainers for the device trees, kernel and `hardware/lge`, to TheMuppets for the proprietary vendor files, and to the authors of the no-BPF patches credited in the patch headers. MindTheGapps provides the optional Google apps package. It is not included in the ROM.

## License

The full source for the GPL kernel is provided in the kernel archive under [Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases).

---

# 한국어 안내

[English](#lg-v35-thinq-judyp-lineageos-240) | **한국어**

LG V35 ThinQ(judyp, Snapdragon 845)용 **비공식 LineageOS 24.0(Android 17)** 빌드입니다. **국내 SKT용 LM-V350N**에서만 시험했습니다. LM-V350AWM을 비롯한 다른 V35 모델은 시험하지 않았습니다. LineageOS에서 이 빌드를 지원하지 않습니다.

첫 공개 빌드는 `24.0-20261212`입니다. Android 보안 패치 수준은 **2026-12-01**입니다. 공개된 AOSP test-keys로 서명한 바닐라 `userdebug` 빌드입니다. 기본 상태에서는 루트 권한을 쓸 수 없습니다(`ro.debuggable=0`).

**Google 앱은 들어 있지 않습니다.** 필요하시면 ROM을 설치한 뒤 리커버리에서 MindTheGapps 17 arm64를 따로 설치하세요.

## 다운로드

[Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases)에서 `24.0-20261212` 파일을 받으세요. 설치 전에 받은 파일의 SHA-256 값이 `SHA256SUMS.txt`에 적힌 값과 각각 일치하는지 확인하세요. 값이 다르면 설치하지 마세요.

- `lineage-24.0-20261212-UNOFFICIAL-judyp.zip`은 ROM입니다(약 1.05 GB).
- `boot.img`에는 LineageOS 리커버리가 들어 있습니다. `dtbo.img`와 `vbmeta.img`도 함께 제공합니다.
- 소스 zip과 커널 전체 소스는 아래 [소스](#소스) 항목을 참고하세요.

## 설치 전에 알아 둘 것

- **먼저 폰에 있는 파일을 다른 곳에 백업하세요.** 공식 LineageOS나 다른 ROM에서 넘어올 때는 데이터를 초기화해야 합니다. 공식 LineageOS와 이 빌드는 서명 키가 다릅니다.
- 부트로더 잠금이 풀려 있어야 합니다. 펌웨어도 [LineageOS 공식 judyp 설치 안내](https://wiki.lineageos.org/devices/judyp/install/)에 맞춰야 합니다. 잠금 해제와 펌웨어 준비는 이 안내를 따라 주세요. 시험한 폰은 이미 준비가 끝난 상태라 두 과정은 다시 시험하지 않았습니다.
- V35는 A/B 슬롯을 씁니다. Google 앱을 새 슬롯에 설치하려면 ROM 설치 후 리커버리로 다시 부팅해야 합니다.
- **사용에 따른 책임은 사용자에게 있습니다.** test-keys는 공개되어 있어 누구나 이 리커버리가 받아들이는 zip에 서명할 수 있습니다. 출처를 신뢰할 수 있는 파일만 설치하세요.

## 처음 설치

시험한 폰에는 judyp용 공식 LineageOS 22.2가 설치되어 있었습니다. 아래 순서는 LineageOS 리커버리에서 시작합니다. `adb`를 쓸 수 있는 PC에 폰을 연결하세요.

1. **Apply update → Apply from ADB**를 고릅니다. PC에서 다음 명령을 실행합니다.

   ```
   adb sideload lineage-24.0-20261212-UNOFFICIAL-judyp.zip
   ```

2. 서명 키가 다르면 리커버리에 서명 경고가 뜹니다. 공식 LineageOS에서 넘어올 때도 이 경고가 뜹니다. ROM의 해시를 확인했고 출처를 신뢰할 수 있다면 **Yes**를 눌러 계속합니다.
3. **Advanced → Reboot to recovery**를 누릅니다. 이제 새 슬롯의 LineageOS 24.0 리커버리가 열립니다.
4. **Factory reset → Format data / factory reset**을 고릅니다. 리커버리가 `/data`와 `/metadata`를 포맷합니다. 이때 데이터가 지워집니다.
5. **Google 앱 설치(선택)** — **Apply update → Apply from ADB**를 고르고 PC에서 `adb sideload <zip>`을 실행합니다. `<zip>` 자리에는 MindTheGapps 17 arm64 패키지의 파일명을 넣으세요. 리커버리의 키로 서명되지 않았다는 경고가 뜨면, 믿을 수 있는 파일일 때 **Yes**를 누르세요.
6. **Reboot system now**를 누릅니다. 시험한 폰에서는 빈 데이터로 첫 부팅하는 데 약 68초가 걸렸습니다. 초기 설정이 정상적으로 진행됐고 파일 기반 암호화와 메타데이터 암호화가 설정됐습니다. MindTheGapps를 설치한 상태에서 Google 로그인도 됐습니다.

## 업데이트

**설정 → 시스템 → 업데이트(Updater)**를 엽니다. 이 앱은 [judyp OTA 목록](https://raw.githubusercontent.com/sonseh/lg-v35-judyp-lineage/main/ota/judyp.json)을 읽습니다. **Recent changes**(변경 내역)는 이 저장소의 [Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases)를 열도록 설정되어 있습니다.

- **로컬 업데이트(확인함)** — ROM zip을 받아 해시를 확인하세요. Updater에서 **Install local update**를 누르고 받은 zip을 고릅니다. 시험했을 때는 백그라운드에서 설치가 진행됐습니다. 새 빌드로 재부팅한 뒤에도 데이터와 Google 앱이 그대로 남았습니다.
- **네트워크 업데이트(아직 시험하지 않음)** — 이번이 첫 공개 빌드입니다. Updater 목록에서 업데이트를 직접 내려받는 과정은 아직 시험하지 않았습니다.
- **리커버리** — 리커버리에서 ROM을 다시 sideload하면 **Google 앱이 지워집니다.** 계속 쓰시려면 Android로 부팅하기 전에 위의 Google 앱 설치 단계를 반복하세요. Android 안에서 업데이트하면 Google 앱이 유지됩니다.

## 확인한 것과 확인하지 못한 것

2026-12-12에 LM-V350N에서 시험했습니다.

| 상태 | 항목 | 결과 |
| --- | --- | --- |
| 동작 확인 | 시스템 | 부팅, SELinux enforcing, 파일 기반 암호화와 메타데이터 암호화, A/B 슬롯 전환을 확인했습니다. |
| 동작 확인 | 화면과 터치 | 1440 × 2880, 60 Hz에서 Native, sRGB, P3 색상 모드와 밝기 조절, 터치를 확인했습니다. |
| 동작 확인 | 무선 연결 | 5 GHz를 포함해 Wi-Fi가 됩니다. 핫스팟이 켜지고 블루투스를 켜고 끌 수 있습니다. NFC도 켜집니다. |
| 동작 확인 | SKT SIM | LTE 데이터와 SMS 발신이 됐습니다. 전화를 걸면 3G(CSFB)로 연결됐습니다. |
| 동작 확인 | 카메라 | 후면 기본·광각 카메라와 전면 카메라, 후면 동영상 녹화를 확인했습니다. |
| 동작 확인 | 지문 | 지문 등록과 잠금 해제가 됩니다. 먼저 화면 잠금 PIN이나 패턴을 설정하세요. |
| 동작 확인 | 센서와 전원 | 하드웨어 센서 33개, 진동, 충전, 배터리 사용 통계를 확인했습니다. |
| 동작 확인 | 미디어 | 오디오 출력 장치가 인식됐습니다. SOOP 생방송을 포함해 동영상이 재생됐습니다(같은 커널 수정이 들어간 이전 시험 빌드에서 확인). 화면 녹화에는 하드웨어 H.264 인코더가 쓰였습니다. |
| 동작 확인 | Windows USB 연결 | MTP 파일 전송과 ADB가 됩니다. 파일 전송 모드에서도 ADB 연결이 유지됩니다. |
| 동작 확인 | Google 앱(선택) | MindTheGapps 17을 설치하면 Google Play 서비스가 EROFS APEX에서 특권 앱으로 실행됩니다. Play 스토어가 열리고 로그인도 됩니다. |
| 시험하지 않음 | 전화와 메시지 | 전화 수신, MMS |
| 시험하지 않음 | 주변 기기와 화면 | 블루투스 오디오, 이어폰 단자, NFC 태그, 무선 화면 전송 |
| 시험하지 않음 | GPS | 실외에서 위치 잡기 |
| 알려진 문제 | VoLTE | 지원하지 않습니다. LineageOS 소스 트리에 이 기기용 IMS 서비스 앱이 없습니다. 통화는 3G(CSFB)를 씁니다. |
| 알려진 문제 | GPS | GNSS HAL이 실행되고 위성도 감지했지만 실내에서는 위치를 잡지 못했습니다. |
| 알려진 문제 | 네트워크 제어 | 커널 4.9에는 Android 17에 필요한 eBPF 기능이 없어 호환 코드를 씁니다. 앱별 데이터 사용량 표시와 사용량 제한, 방화벽 규칙이 제대로 동작하지 않을 수 있습니다. |
| 알려진 문제 | 발열 제어 | judyp용 공식 LineageOS 22.2와 마찬가지로 thermal HAL이 없습니다. LG의 thermal-engine이 발열을 관리합니다. |
| 알려진 문제 | 앱 호환성 | 키 저장소에서 인증 오류가 확인됐습니다. 하드웨어 키 인증이나 Play Integrity가 필요한 앱은 동작하지 않을 수 있습니다. |
| 알려진 문제 | SELinux | 로그에 접근 거부 기록이 조금 남습니다. 기능에 미치는 영향은 확인되지 않았습니다. |

초기 설정을 마치면 ADB는 기본으로 꺼져 있습니다. Android에서 쓰려면 개발자 옵션에서 USB 디버깅을 켜세요. 연결할 PC마다 **허용**을 눌러야 합니다(`ro.adb.secure=1`).

## 커널과 Android에서 바꾼 것

LineageOS 24.0 소스를 바탕으로 다음 부분을 수정했습니다.

- **LG SDM845 커널 4.9.337** — Android 17에 필요한 `MADV_WIPEONFORK`를 백포트했습니다. SOOP이 강제 종료되는 문제는 memfd의 `F_SEAL_FUTURE_WRITE`를 백포트해 고쳤습니다. Google Play 서비스 APEX를 위해 EROFS와 LZ4 v1.7.3을 적용했습니다. cpuset v2 마운트 옵션과 SELinux가 모르는 확장 권한 처리, BoringSSL/CMS 모듈 서명, Clang 빌드도 손봤습니다.
- **기기 지원** — Android 17 HAL과 SELinux 정책을 커널 4.9에 맞췄습니다. 기기 매니페스트의 대상 수준을 7로 올리고 AIDL 터치 HAL과 제스처 맵을 적용했습니다. 지문 인식용 TEE 접근 권한, Gralloc2 매퍼, GNSS 1.1 선언과 QMI 정책도 수정했습니다. `prng_seeder`가 `/dev/hw_random`을 기다리도록 했습니다. APEX는 압축하지 않고 넣었습니다.
- **기기별 수정** — 후면 카메라의 레이저 자동 초점 관련 라벨과 부팅 애니메이션 종료 감지 문제를 고쳤습니다. `laf`와 `oem`의 A/B 파티션 라벨과 센서 레지스트리 접근 권한도 수정했습니다. Windows에서 파일 전송 모드로 바꿔도 ADB가 끊기지 않도록 LG USB 도우미 실행을 중단했습니다. Updater는 이 저장소의 OTA 목록과 릴리스 설명을 씁니다.
- **Android 공통 코드** — eBPF 없이도 동작하도록 Connectivity, DnsResolver, netd를 수정했습니다. 커널 4.9에서 파일을 암호화할 수 있도록 system/core와 vold에 세션 키링 처리를 복원했습니다. libhidl, zygote, 빌드 경로와 빌드 메모리 설정도 일부 수정했습니다.

커밋 내역에 있는 임시 디버깅 변경 사항은 모두 되돌렸습니다.

## 소스

- `sources-24.0-20261212-judyp.zip`에는 프로젝트별 패치와 커밋을 고정한 매니페스트, 로컬 매니페스트가 들어 있습니다.
- `kernel-lge-sdm845-2b3880329-24.0-20261212.tar.xz`에는 이 빌드의 커널 전체 소스가 들어 있습니다.

다시 빌드하려면 LineageOS 매니페스트의 `lineage-24.0` 브랜치로 `repo init`을 실행합니다. zip에 든 고정 매니페스트와 로컬 매니페스트를 사용해 `repo sync`를 실행합니다. 각 프로젝트에서 `git am`으로 해당 패치를 적용합니다. 이어서 `source build/envsetup.sh`, `lunch lineage_judyp-cp2a-userdebug`, `m bacon`을 차례로 실행합니다.

## 버그 신고

[이 저장소](https://github.com/sonseh/lg-v35-judyp-lineage)에 문제를 알려 주실 때는 모델명, 빌드 태그, 이전 ROM, 설치 또는 업데이트 방법을 적어 주세요. GApps를 설치했다면 패키지 이름도 적어 주세요. 문제를 재현하는 순서와 기대한 결과, 실제로 일어난 일을 함께 알려 주세요. 이동통신 관련 문제라면 통신사도 적어 주세요.

**IMEI, 일련번호, 개인정보가 담긴 로그는 절대 올리지 마세요.** 로그를 일부만 올릴 때도 내용을 먼저 확인하세요.

## 도움을 주신 분들

기기 트리와 커널, `hardware/lge`를 관리하는 LineageOS와 LG SDM845 담당자분들께 감사드립니다. 제조사 독점 파일은 TheMuppets에서 제공했습니다. eBPF 없이 동작하도록 만든 패치의 작성자는 각 패치 헤더에 적혀 있습니다. 선택 사항인 Google 앱 패키지는 MindTheGapps에서 제공합니다. ROM에는 포함되어 있지 않습니다.

## 라이선스

GPL이 적용되는 커널의 전체 소스는 [Releases](https://github.com/sonseh/lg-v35-judyp-lineage/releases)의 커널 압축 파일로 제공합니다.
