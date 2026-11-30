# 🌐 Language / 语言选择
- [English](#English)
- [简体中文](#简体中文)
- [한국어](#한국어)

---

## English

> [!IMPORTANT]
> The maintainance of this project will be temporarily suspended from September 1, 2026, to mid-June 2027, owing to the author’s commitment to intensive preparation for the national college entrance examination.

# Mate-Engine-Linux-Port
This is an **unofficial** Linux port of shinyflvre's [MateEngine](https://github.com/shinyflvre/Mate-Engine) - A free Desktop Mate (the costy desktop pet software) alternative with a lightweight interface and custom VRM support.
Tested on Ubuntu 24.04 LTS and Fedora 43.

![](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/Screenshot.png)

### Installation
Simply grab a prebuilt one in [Releases](https://github.com/Marksonthegamer/Mate-Engine-Linux-Port/releases/) page and decompress it. Then, run the `install.sh` script in the output directory to install MateEngine. Finally, find Mate Engine from your application launcher and run or simply enter `mateengine` command in Terminal to launch MateEngine.

Note that if you use KDE and find there's black background in MateEngine, you also need to **disable "Allow applications to block compositing"** in `systemsettings`).

Arch users may simply use the following command to install:
```bash
yay -S mateengine
```

### Requirements
- A common GNU/Linux distro
- A common X11 desktop environment which supports compositing (such as KDE, Xfce, GNOME, etc.)
- At least 1 GiB of swap space (optional)
- `libpulse0` and `pipewire-pulse` (if you are using Pipewire as audio server)
- `libgtk-3-0t64 libglib2.0-0t64 libayatana-appindicator`
- `libx11-6 libxext6 libxrender1 libxdamage1 libxcursor1 libxrandr2 libxcomposite1`

On Ubuntu and other Debian-based Linux:
```bash
sudo apt install libpulse0 libgtk-3-0t64 libglib2.0-0t64 libayatana-appindicator3-1 libx11-6 libxext6 libxrender1 libxdamage1 libxcursor1 libxrandr2 libxcomposite1
```
On Fedora:
```bash
sudo dnf install pulseaudio-libs gtk3 glib2 libX11 libXext libXrender libXrandr libXdamage libXcursor libXcomposite libayatana-appindicator-gtk3
```
On Arch Linux:
```bash
sudo pacman -S libpulse gtk3 glib2 libx11 libxext libxrender libxrandr libxdamage libxcursor libxcomposite libayatana-appindicator
```

Note that if you use GNOME, you will need [AppIndicator and KStatusNotifierItem Support extension](https://extensions.gnome.org/extension/615/appindicator-support/) to show tray icon.

### How to build / compile

- First of all, for security reasons, you need to compile StandaloneFileBrowser plugin manually (just use `make` command under `Mate-Engine-Linux-Port/Plugins/Linux/StandaloneFileBrowser`, and copy `libStandaloneFileBrowser.so` to `Mate-Engine-Linux-Port/Assets/MATE ENGINE - Packages/StandaloneFileBrowser/Plugins/Linux/x86_64`)
- Then install Unity 6000.2.6f2 using Unity Hub. Make sure `Unity` executable can be located under `~/Unity/Hub/Editor/6000.2.6f2/Editor/`. After that, you have the following build options:

#### Option 1: Build with Unity Editor GUI (Safest)

Just open the project in Unity Hub, then launch it with Unity 6000.2.6f2. Build the player and set the executable name to "MateEngineX.x86_64".<br>
Yeah, it takes a bit to load everything, that’s expected.

#### Option 2: CLI Build (Not recommended)

Run `build.sh` script under project root in a terminal, then wait until command exits. This way of building is only used to debug & build quickly, and you may see some abnormal behaviours in builds.

### Ported Features & Highlights
- Model visuals, alarm, screensaver, Chibi mode (they always work, any external libraries are not required for them)
- Transparent background with cutoff
- Set window always on top
- Dancing (experimental, require `pulseaudio` or `pipewire-pulse` for audio program detection)
- AI Chat (require `llama-3.2-3b-instruct-q4_k_m.gguf`, case-sensitive, **must be placed under where ME executable is**)
- Mouse tracking (hand holding and eyes tracking)
- Discord RPC
- Custom VRM importing
- Simplified Chinese localization
- Event-based Messages
- Lower RAM usage than Windows version (Memory trimming enabled)

![](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/RAMComparition.png)

### Known Issues
- Window snapping and dock sitting don't work on XWayland Interface
- Mods do not load correctly (delayed fix)

### Removed
- Steam API (no workshop support)
- NAudio
- UniWindowController

This project lacks further testing and updates. Feel free to make PRs to contribute!

---

## 简体中文

> [!IMPORTANT]
> 由于本人备战高考需要，从2026年9月1日起，本项目将暂停维护直到2027年6月中旬。

# Mate-Engine-Linux-Port
这是一个非官方的[MateEngine](https://github.com/shinyflvre/Mate-Engine) Linux移植版 - 一个免费的Desktop Mate替代品（桌宠软件），具有轻量级界面和自定义VRM支持。
已在Ubuntu 24.04 LTS上测试。

![](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/Screenshot.png)

### 安装
在[Releases](https://github.com/Marksonthegamer/Mate-Engine-Linux-Port/releases/)页面获取预构建版本并解压。然后，运行输出目录中的`install.sh`以安装 MateEngine。最后，在应用程序启动器中找到 Mate Engine 并运行，或者直接在终端内运行命令`mateengine`来启动 MateEngine。

注意，如果你使用 KDE Plasma 桌面环境且遇到了黑色背景，你还需要在 KDE 系统设置中禁用“允许应用程序阻止显示特效合成”）。

Arch Linux 用户可以直接使用以下命令安装：
```bash
yay -S mateengine
```

### 系统要求
- 一个常见的 GNU/Linux 发行版
- 一个常见的 X11 桌面环境，支持显示特效合成（compositing） ，比如KDE，Xfce，GNOME等
- 至少 1 GiB 的交换空间（可选）
- `libpulse0` 和 `pipewire-pulse` (如果你在用 Pipewire 作为音频服务器)
- `libgtk-3-0t64 libglib2.0-0t64 libayatana-appindicator`
- `libx11-6 libxext6 libxrender1 libxdamage1 libxcursor1 libxrandr2 libxcomposite1`

以下命令适用于 Ubuntu 和别的基于 Debian 的 Linux:
```bash
sudo apt install libpulse0 libgtk-3-0t64 libglib2.0-0t64 libayatana-appindicator3-1 libx11-6 libxext6 libxrender1 libxdamage1 libxcursor1 libxrandr2 libxcomposite1
```
以下命令适用于 Fedora:
```bash
sudo dnf install pulseaudio-libs gtk3 glib2 libX11 libXext libXrender libXrandr libXdamage libXcursor libXcomposite libayatana-appindicator-gtk3
```
以下命令适用于 Arch Linux:
```bash
sudo pacman -S libpulse gtk3 glib2 libx11 libxext libxrender libxrandr libxdamage libxcursor libxcomposite libayatana-appindicator
```

如果你使用 GNOME 桌面环境，你还需要安装 [AppIndicator and KStatusNotifierItem Support extension](https://extensions.gnome.org/extension/615/appindicator-support/) 以显示托盘图标。

### 如何编译

- 首先，出于安全原因，你需要手动编译 StandaloneFileBrowser 插件（只需在 `Mate-Engine-Linux-Port/Plugins/Linux/StandaloneFileBrowser` 下使用 `make` 命令，然后将 `libStandaloneFileBrowser.so` 复制到 `Mate-Engine-Linux-Port/Assets/MATE ENGINE - Packages/StandaloneFileBrowser/Plugins/Linux/x86_64`）。
- 然后使用 Unity Hub 安装 Unity 6000.2.6f2 版本。确保 `Unity` 可执行文件位于 `~/Unity/Hub/Editor/6000.2.6f2/Editor/` 下。完成之后，你将拥有以下构建选项：

#### 选项 1：使用 Unity 编辑器 GUI 构建（最安全）

只需在 Unity Hub 中打开项目，然后使用 Unity 6000.2.6f2 版本启动它。构建 Player 并设置可执行文件名为“MateEngineX.x86_64”。<br>
是的，加载所有内容需要一点时间，这是正常的。

#### 选项 2：命令行构建（不推荐）

在项目根目录下的终端中运行 `build.sh` 脚本并等待直到命令退出。这种构建方式仅用于快速调试和构建，你可能会在构建中看到一些异常行为。

### 移植的功能与亮点
- 模型视觉效果、闹钟、屏保、Q版模式（它们不需要任何外部库，因此始终工作）
- 带 Cutoff 的透明背景
- 窗口置顶
- 跳舞（实验性，需要PulseAudio或Pipewire-Pulse用于音频程序检测）
- AI聊天（需要`llama-3.2-3b-instruct-q4_k_m.gguf`，文件名区分大小写，必须放在可执行文件目录）
- 鼠标跟踪（手持和眼睛跟踪）
- Discord RPC
- 自定义 VRM 模型导入
- 简体中文版汉化
- 基于事件的提示信息
- 与 Windows 版相比，使用更少内存（已启用内存削减）

![](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/RAMComparition.png)

### 已知问题
- 坐在窗口和程序坞上无法在 XWayland 协议上正常工作
- Mod 不会正常加载

### 已删除
- Steam API (无创意工坊支持)
- NAudio
- UniWindowController

该项目缺乏进一步的测试和更新。请随时通过Pull Requests来贡献！

---

## 한국어

> [!IMPORTANT]
> 원본 저장소의 개발자는 대학 입시 준비로 2026년 9월 1일부터 2027년 6월 중순까지 프로젝트 유지보수를 일시 중단합니다.

# Mate-Engine-Linux-Port

shinyflvre의 [MateEngine](https://github.com/shinyflvre/Mate-Engine)을 Linux로 옮긴 **비공식 포트**입니다. 가벼운 인터페이스와 사용자 지정 VRM 모델을 지원하는 무료 Desktop Mate 대안입니다. Ubuntu 24.04 LTS와 Fedora 43에서 테스트되었습니다.

![MateEngine Linux 실행 화면](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/Screenshot.png)

### 설치

1. [원본 저장소의 Releases](https://github.com/Marksonthegamer/Mate-Engine-Linux-Port/releases/)에서 미리 빌드된 버전을 내려받아 압축을 풉니다.
2. 압축을 푼 폴더에서 `install.sh`를 실행합니다.
3. 앱 메뉴에서 Mate Engine을 실행하거나 터미널에 `mateengine`을 입력합니다.

KDE에서 배경이 검게 보이면 시스템 설정의 컴포지터 항목에서 **앱이 합성을 차단할 수 있도록 허용**(`Allow applications to block compositing`)을 끄세요.

Arch Linux에서는 AUR 헬퍼인 `yay`로 설치할 수 있습니다.

```bash
yay -S mateengine
```

### 시스템 요구 사항

- GNU/Linux 배포판
- 화면 합성(compositing)을 지원하는 X11 데스크톱 환경(예: KDE, Xfce, GNOME)
- 스왑 공간 1 GiB 이상(선택 사항)
- PulseAudio 라이브러리 및 PipeWire를 오디오 서버로 사용하는 경우 `pipewire-pulse`
- GTK 3, GLib, Ayatana AppIndicator, X11 라이브러리

**Ubuntu 및 Debian 계열**

```bash
sudo apt install libpulse0 libgtk-3-0t64 libglib2.0-0t64 libayatana-appindicator3-1 libx11-6 libxext6 libxrender1 libxdamage1 libxcursor1 libxrandr2 libxcomposite1
```

**Fedora**

```bash
sudo dnf install pulseaudio-libs gtk3 glib2 libX11 libXext libXrender libXrandr libXdamage libXcursor libXcomposite libayatana-appindicator-gtk3
```

**Arch Linux**

```bash
sudo pacman -S libpulse gtk3 glib2 libx11 libxext libxrender libxrandr libxdamage libxcursor libxcomposite libayatana-appindicator
```

GNOME에서는 트레이 아이콘을 표시하려면 [AppIndicator and KStatusNotifierItem Support 확장](https://extensions.gnome.org/extension/615/appindicator-support/)이 필요합니다.

### 소스에서 빌드

1. 보안상 StandaloneFileBrowser 플러그인은 직접 컴파일합니다. 원문에서 안내하는 소스 경로는 `Plugins/Linux/StandaloneFileBrowser`입니다. 해당 경로에서 `make`를 실행한 뒤 생성된 `libStandaloneFileBrowser.so`를 `Assets/MATE ENGINE - Packages/StandaloneFileBrowser/Plugins/Linux/x86_64`에 복사합니다.
2. Unity Hub에서 Unity **6000.2.6f2**를 설치합니다. CLI 스크립트는 `~/Unity/Hub/Editor/6000.2.6f2/Editor/Unity`를 사용합니다.

#### 방법 1: Unity 에디터에서 빌드 (권장)

Unity Hub에서 프로젝트를 열고 Unity 6000.2.6f2로 실행합니다. Player를 빌드할 때 실행 파일 이름을 `MateEngineX.x86_64`로 지정합니다. 처음 열 때는 에셋을 불러오는 데 시간이 걸릴 수 있습니다.

#### 방법 2: 터미널에서 빌드 (권장하지 않음)

프로젝트 루트에서 `build.sh`에 출력 경로를 인수로 넘겨 실행합니다. 이 방법은 빠른 빌드나 디버깅용이며, 결과물이 예상과 다르게 동작할 수 있습니다.

### 주요 기능

- 모델 표시, 알람, 화면 보호기, 치비 모드(이 기능들은 별도 라이브러리 없이 사용 가능)
- 컷오프를 적용한 투명 배경 및 창 항상 위에 두기
- 춤추기(실험적 기능, 소리를 내는 앱을 감지하려면 PulseAudio 또는 `pipewire-pulse` 필요)
- AI 채팅: `llama-3.2-3b-instruct-q4_k_m.gguf`를 MateEngine 실행 파일과 같은 폴더에 둡니다. 파일 이름은 대소문자를 구분합니다.
- 마우스 추적(손 잡기 및 시선 추적)
- Discord RPC
- 사용자 지정 VRM 가져오기
- 중국어 간체 UI
- 이벤트에 따라 표시되는 메시지
- Windows 버전보다 적은 RAM 사용량(메모리 트리밍 적용)

![Windows 버전과 Linux 포트의 RAM 사용량 비교](https://raw.githubusercontent.com/Marksonthegamer/Mate-Engine-Linux-Port/refs/heads/main/RAMComparition.png)

### 알려진 문제

- XWayland에서는 창에 달라붙기와 독에 앉기 기능이 작동하지 않습니다.
- 모드가 정상적으로 로드되지 않습니다. 수정은 보류 중입니다.

### 제거된 기능과 라이브러리

- Steam API(Steam 창작마당 미지원)
- NAudio
- UniWindowController

아직 더 많은 환경에서 테스트가 필요합니다. PR을 통한 기여를 환영합니다!
