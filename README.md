# claude-switch

Claude Code 계정 전환 스크립트 - OAuth long-lived token만 지원

## 설치

```bash
curl -o ~/.local/bin/claude-switch https://github.com/GodofKim/claude-switch/releases/latest/download/claude-switch
chmod +x ~/.local/bin/claude-switch
```

## 설정

`~/.claude/accounts.json` 파일 생성:

```json
{
  "accounts": [
    {
      "name": "wayne",
      "label": "Wayne's Account",
      "token": "sk-ant-oat01-..."
    },
    {
      "name": "playtest",
      "label": "Playtest Account",
      "token": "sk-ant-oat01-..."
    }
  ]
}
```

## 사용법

```bash
claude-switch              # 다음 계정으로 순환 전환
claude-switch wayne        # 특정 계정으로 전환
claude-switch status       # 현재 계정 + 모든 계정 usage 확인
claude-switch auto         # 5h usage 95%+ 시 자동 전환
claude-switch usage        # 모든 계정 usage만 확인
```

## 특징

- OAuth long-lived token만 지원 (API Key 미지원)
- Keychain의 `Claude Code-credentials` 사용
- `expiresAt`을 2099년으로 설정하여 자동 refresh 방지
- `refreshToken` 제거하여 이중 안전장치
- UFO #claude-switch 채널에 뱃지로 현재 계정 표시

## 버전

v0.5.24 - OAuth-only 버전
