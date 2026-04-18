# Notion "제안 DM" 버튼 웹훅 설정

Notion이 Claude Code Routine을 직접 호출합니다. GitHub Actions 없음.

---

## 버튼 설정값

크리에이터 DB → **제안 DM** 버튼 속성 편집 → **Send webhook**

### URL
```
https://api.anthropic.com/v1/claude_code/routines/trig_0158SJjavK5zJHs1uQTaBFwj/fire
```

### Method
```
POST
```

### Headers (4개 모두 입력)
```
Authorization: Bearer [루틴 Bearer Token]
anthropic-beta: experimental-cc-routine-2026-04-01
anthropic-version: 2023-06-01
Content-Type: application/json
```

> Bearer Token은 [claude.ai/code/routines](https://claude.ai/code/routines) → 해당 루틴 → API trigger 탭에서 확인.
> 토큰은 이 파일에 기록하지 마세요.

### Body (JSON)
```json
{"text": "page_id: {{page.id}}"}
```

> ⚠️ `{{page.id}}` 는 직접 타이핑하지 말고 Notion 에디터 `+` 아이콘 → **현재 페이지 ID** 선택으로 삽입하세요.

---

## 테스트용 curl

버튼 설정 전에 토큰과 엔드포인트가 정상인지 먼저 확인:

```bash
curl -X POST "https://api.anthropic.com/v1/claude_code/routines/trig_0158SJjavK5zJHs1uQTaBFwj/fire" \
  -H "Authorization: Bearer [루틴 Bearer Token]" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "page_id: 실제-크리에이터-DB-페이지-ID"}'
```

성공 응답 예시:
```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01XXXXX",
  "claude_code_session_url": "https://claude.ai/code/session_01XXXXX"
}
```

---

## 자주 하는 실수

| 실수 | 올바른 방법 |
|------|------------|
| `Authorization: sk-ant-oat01-xxx` | `Authorization: Bearer sk-ant-oat01-xxx` (`Bearer ` 필수) |
| `anthropic-beta` 헤더 누락 | 4개 헤더 모두 입력 |
| page.id 직접 타이핑 | `+` 아이콘으로 페이지 ID 삽입 |
| Body 필드명 `message` | `text` 사용 |
