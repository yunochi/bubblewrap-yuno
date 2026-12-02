# bubblewrap-yuno

Hermes Agent의 [공식 bubblewrap 플러그인 v1.5.6](UPSTREAM-README.md)를 바탕으로 만든 임베디드 개발용 포크다.

## 공식 플러그인과 다른 점

- 쓰기 가능한 `binds`에는 `--dev-bind`를 사용한다. 장치 노드 하나뿐 아니라 `/dev/bus/usb/` 같은 디렉터리도 통째로 넘길 수 있다.
- `auto_bind_globs`는 명령을 시작할 때마다 패턴에 맞는 경로를 검사해 `--dev-bind-try`로 마운트한다. 기본값은 빈 목록이다.
- `trust_operator`를 켜면 `binds`와 `home_allow`에 명시한 경로가 숨김 규칙보다 우선한다. 기본값은 `false`다.

## 설치

Linux에서 `bwrap`, `prlimit`, Hermes Agent 0.22.6 이상이 필요하다.

```bash
hermes plugins install yunochi/bubblewrap-yuno
hermes plugins enable bubblewrap-yuno
```

로컬 소스에서 설치하거나 갱신하려면 저장소 루트에서 `./install.sh`를 실행한다. 스크립트는 플러그인을 복사하고 활성화할 뿐, 현재 백엔드나 설정은 바꾸지 않는다.

## 설정

`$HERMES_HOME/config.yaml`의 펌웨어 개발용 예시다. 기존 설정에 필요한 항목만 합치고, `/home/user/work`는 실제 작업 폴더로 바꾼다.

```yaml
terminal:
  backend: bubblewrap-yuno
  cwd: /home/user/work

plugins:
  entries:
    bubblewrap-yuno:
      settings:
        profile: network
        trust_operator: true
        home_allow: [".espressif", ".hermes"]
        binds:
          - src: /home/user/work
            readonly: false
        auto_bind_globs: ["/dev/ttyACM*", "/dev/ttyUSB*"]

        # 펌웨어 빌드용 예시: 0은 해당 제한을 해제한다.
        memory_mb: 0
        cpu_seconds: 0
        max_procs: 0
```

시리얼 통신에는 위의 tty 패턴이면 충분하다. libusb로 USB 버스 전체를 써야 한다면 `auto_bind_globs`에 `/dev/bus/usb/`를 추가한다. 디렉터리째 마운트하므로 실행 중에 연결한 장치도 보인다. 패턴은 장치뿐 아니라 일반 파일과 디렉터리에도 적용된다.

## 보안 경고

- 기본 설정에서도 `$HERMES_HOME/skills`는 읽기 전용으로 보인다. 스킬 스크립트 실행만 필요하다면 `.hermes` 전체를 허용할 필요가 없다.
- `binds`에서 `readonly`를 생략하면 `true`다. bwrap의 `--ro-bind`는 `nodev`도 설정하므로 장치 노드가 보여도 열 수 없다. `readonly: false`로 USB 디렉터리를 넘기면 특정 보드뿐 아니라 그 아래에서 호스트 사용자가 열 수 있는 모든 장치가 노출된다.
- Unix 소켓은 읽기 전용으로 마운트해도 요청을 보낼 수 있다. 예를 들어 root 권한으로 실행되는 Docker 데몬의 소켓을 공유하면 호스트 관리자 권한에 해당하는 작업을 요청할 수 있다.
- `trust_operator: true`로 상위 경로를 허용하면 그 아래의 `hide` 항목도 숨겨지지 않는다. 특히 `$HERMES_HOME`을 쓰기 가능하게 바인드하면 샌드박스 안에서 Hermes 설정과 플러그인 코드를 바꿀 수 있다.
