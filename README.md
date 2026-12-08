# 셀리드 Claude 플러그인

셀리드 프로그램 사용법을 Claude에게 물어볼 수 있게 해 주는 플러그인입니다.

## 설치 방법

1. claude.ai 또는 Claude 앱 왼쪽 메뉴에서 [Customize]를 누릅니다.
2. [Plugins]를 누릅니다.
3. 오른쪽 위 [추가]를 누르고 [Add marketplace](마켓플레이스 추가)를 고릅니다.
4. 이 저장소 주소 `haroo0513/sellide-plugins` 를 넣습니다.
5. 목록에 보이는 "셀리드 사용 안내"를 눌러 [Install]을 누릅니다.

설치한 뒤에는 새 대화에서 셀리드 사용법을 물어보시면 됩니다.
예: "셀리드에서 가격세트는 어디서 만들어요?"

## 업데이트

[Plugins]에서 이 목록의 [Check for updates]를 누르거나 [Sync automatically]를 켜 두시면 새 안내를 받습니다.

Claude Code에서는 아래 한 줄로 설치합니다.

```
/plugin install sellide-manual --marketplace haroo0513/sellide-plugins
```

## 들어 있는 플러그인

- [셀리드 사용 안내](plugins/sellide-manual/README.md)
