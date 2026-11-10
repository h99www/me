# 노트북 설치

외부망이 열려 있는 오늘 **1번 다운로드와 3번 명령 실행**을 끝냅니다. 나머지 설치는 나중에 해도 됩니다.

| 구분 | 항목 | 언제 |
|---|---|---|
| 오늘 다운로드 | 1번의 프로그램, 2번의 확장 묶음 | 오늘 받아 두고 설치는 나중에 해도 됨 |
| 오늘 설치 권장 | Go, JDK 21, Node 22, VS Code, 확장 묶음 | 오류가 나도 오늘은 다시 받을 수 있음 |
| 오늘 꼭 실행 | 3번의 Go 도구 받기 | 오늘만 가능. Go를 먼저 설치 |
| 별도 반입 | 4번의 라이브러리 | 소스를 받지 않으므로 노트북에서 받을 수 없음 |
| 받기 전 확인 | Gitea, GoLand | 목록의 뜻을 확인한 뒤 필요할 때만 받기 |

## 1. 프로그램 다운로드

링크를 누르면 파일을 받거나 받는 페이지가 열립니다. 버전은 전달받은 목록 기준이고, 목록에 버전이 없으면 현재 받을 수 있는 버전입니다.

| 프로그램 | 버전 | 링크 | 비고 |
|---|---|---|---|
| OpenJDK (Temurin) | 21.0.13 | [msi](https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13%2B9/OpenJDK21U-jdk_x64_windows_hotspot_21.0.13_9.msi) | 오늘 설치 권장 |
| Go | 1.26.7 | [msi](https://go.dev/dl/go1.26.7.windows-amd64.msi) | 오늘 설치 필요 (3번) |
| Node.js | 22.23.4 | [msi](https://nodejs.org/dist/v22.23.4/node-v22.23.4-x64.msi) | 오늘 설치 권장 |
| VS Code | 최신 | [exe](https://update.code.visualstudio.com/latest/win32-x64/stable) | 오늘 설치 권장 |
| Yarn | 1.22.22 | [msi](https://github.com/yarnpkg/yarn/releases/download/v1.22.22/yarn-1.22.22.msi) | Node 설치 후 설치 |
| Lombok | 1.18.46 | [jar](https://repo.maven.apache.org/maven2/org/projectlombok/lombok/1.18.46/lombok-1.18.46.jar) | 02 POM과 같은 버전 |
| TortoiseSVN | 1.15.0 | [msi](https://sourceforge.net/projects/tortoisesvn/files/1.15.0/Application/TortoiseSVN-1.15.0.29830-x64-svn-1.15.0.msi/download) | |
| VLC | 3.0.24 | [msi](https://download.videolan.org/pub/videolan/vlc/3.0.24/win64/vlc-3.0.24-win64.msi) | |
| Beyond Compare | 5.2.7 | [exe](https://www.scootersoftware.com/files/BCompare-kr-5.2.7.32913.exe) | 라이선스 필요 |
| Nginx | 1.28.0 | [zip](https://nginx.org/download/nginx-1.28.0.zip) | 압축 해제 |
| Postman | 최신 | [exe](https://dl.pstmn.io/download/latest/win64) | |

**목록에 없지만 빌드에 필요**

| 프로그램 | 버전 | 링크 | 비고 |
|---|---|---|---|
| Maven | 3.9.11 | [zip](https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.11/apache-maven-3.9.11-bin.zip) | 압축 해제 후 `bin`을 PATH에 추가 |
| Git | 2.53.0 | [exe](https://github.com/git-for-windows/git/releases/download/v2.53.0.windows.1/Git-2.53.0-64-bit.exe) | |

**받기 전 확인**

| 프로그램 | 링크 | 비고 |
|---|---|---|
| Gitea | [페이지](https://dl.gitea.com/gitea/) | 목록의 "git tea"를 Gitea로 추정 |
| GoLand | [페이지](https://www.jetbrains.com/go/download/) | 목록의 "goland"가 IDE일 때만 필요 |

## 2. VS Code 확장 일괄 설치

[vscode-extensions.zip 받기](https://github.com/h99www/02_HD_PrAnl/raw/main/_%EC%84%A4%EC%B9%98/vscode-extensions.zip) (약 192MB, 맨 아래 표의 18개 포함)

1. 압축을 풉니다.
2. `install-all.cmd`를 더블클릭합니다. 인터넷 없이 설치됩니다.
3. VS Code가 열려 있었다면 다시 시작합니다.

## 3. 오늘 꼭 실행할 명령어

Go를 설치하고 cmd를 새로 연 뒤 한 줄씩 실행합니다. 2번 단계에서 오류가 나면 4번 단계를 실행하지 않습니다.

**1) 오프라인 설정 해제**

```bat
go env -u GOPROXY GOSUMDB GOTOOLCHAIN
```

**2) Go 도구 받기**

```bat
go install golang.org/x/tools/gopls@latest
```
```bat
go install github.com/go-delve/delve/cmd/dlv@latest
```

**3) 받아졌는지 확인** (`gopls.exe`, `dlv.exe`가 보여야 합니다)

```bat
dir %USERPROFILE%\go\bin
```

**4) 오프라인 설정 다시 켜기**

```bat
go env -w GOTOOLCHAIN=local GOPROXY=off GOSUMDB=off
```

**5) 설치 확인** (`java`는 21, `node`는 22가 나와야 합니다)

```bat
java -version
```
```bat
node -v
```
```bat
go version
```

## 4. 별도 반입

| 모듈 | 들어와야 하는 것 | 위치 |
|---|---|---|
| Spring (02·06·07) | Maven 라이브러리 | `%USERPROFILE%\.m2\repository` |
| Vue (01·03) | `node_modules` | 각 모듈 폴더 |
| Go (신규 모듈) | Go 라이브러리. 목록의 "pkg"가 이것인지 확인 필요 | `%USERPROFILE%\go\pkg\mod` |

## 5. 외부망이 닫히기 전 확인

- [ ] 1번 파일을 모두 받았습니다.
- [ ] zip 파일의 압축이 풀립니다.
- [ ] `gopls.exe`, `dlv.exe`가 있습니다.
- [ ] 제품 인증이 필요한 프로그램을 등록했습니다.
- [ ] 4번 반입 방법을 담당자에게 물어봤습니다.

## 참고: VS Code 확장 개별 다운로드

일괄 설치가 안 될 때 씁니다. `.vsix`를 받은 뒤 확장 화면(`Ctrl+Shift+X`) 오른쪽 위 `...` → **VSIX에서 설치**를 누릅니다. 표 순서대로 설치합니다.

| 확장 | 링크 | 비고 |
|---|---|---|
| Language Support for Java by Red Hat | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/redhat/vsextensions/java/1.58.0/vspackage?targetPlatform=win32-x64) | Windows용 1.58.0 |
| Debugger for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-java-debug/latest/vspackage) | |
| Test Runner for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-java-test/latest/vspackage) | |
| Maven for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-maven/latest/vspackage) | |
| Gradle for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-gradle/latest/vspackage) | |
| Project Manager for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-java-dependency/latest/vspackage) | |
| Extension Pack for Java | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vscjava/vsextensions/vscode-java-pack/latest/vspackage) | 위 Java 확장을 설치한 뒤 설치 |
| Go | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/golang/vsextensions/go/latest/vspackage) | |
| Vue (Official) | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/vue/vsextensions/volar/latest/vspackage) | |
| IntelliJ IDEA Keybindings | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/k--kato/vsextensions/intellij-idea-keybindings/latest/vspackage) | |
| Markdown All in One | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/yzhang/vsextensions/markdown-all-in-one/latest/vspackage) | |
| Numbered Bookmarks | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/alefragnani/vsextensions/numbered-bookmarks/latest/vspackage) | |
| REST Client | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/humao/vsextensions/rest-client/latest/vspackage) | |
| Reveal | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/smulyono/vsextensions/reveal/latest/vspackage) | |
| SVN | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/johnstoncode/vsextensions/svn-scm/latest/vspackage) | |
| 한국어 언어 팩 | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/ms-ceintl/vsextensions/vscode-language-pack-ko/latest/vspackage) | 목록 외 요청 |
| Auto Close Tag | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/formulahendry/vsextensions/auto-close-tag/latest/vspackage) | 목록 외 요청 |
| Auto Rename Tag | [vsix](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/formulahendry/vsextensions/auto-rename-tag/latest/vspackage) | 목록 외 요청 |
