# Notion "제안 DM" 버튼 웹훅 설정

Notion이 Claude Code Routine을 직접 호출합니다. GitHub Actions 없음.

---

## 버튼 설정값

크리에이터 DB → **제안 DM** 버튼 속성 편집 → **Send webhook**

### URL
```
https://api.anthropic.com/v1/code/routines/{루틴-ID}/invocations
```
> 루틴 ID는 [claude.ai/code/routines](https://claude.ai/code/routines) → 해당 루틴 → Endpoint URL에서 확인.

### Method
```
POST
```

### Headers (2개 입력)
```
Authorization: Bearer [루틴 Bearer Token]
Content-Type: application/json
```

> Bearer Token은 [claude.ai/code/routines](https://claude.ai/code/routines) → 해당 루틴 → Endpoint 탭에서 확인.
> 토큰은 이 파일에 기록하지 마세요.

### Body (JSON)
```json
{"prompt": "page_id: {{page.id}}"}
```

> ⚠️ `{{page.id}}` 는 직접 타이핑하지 말고 Notion 에디터 `+` 아이콘 → **현재 페이지 ID** 선택으로 삽입하세요.

---

## 테스트용 curl

버튼 설정 전에 토큰과 엔드포인트가 정상인지 먼저 확인:

```bash
curl -X POST "https://api.anthropic.com/v1/code/routines/{루틴-ID}/invocations" \
  -H "Authorization: Bearer [루틴 Bearer Token]" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "page_id: 실제-크리에이터-DB-페이지-ID"}'
```

성공 응답 예시:
```json
{
  "id": "invocation_01XXXXX",
  "status": "running"
}
```

---

## 자주 하는 실수

| 실수 | 올바른 방법 |
|------|------------|
| `Authorization: sk-ant-oat01-xxx` | `Authorization: Bearer sk-ant-oat01-xxx` (`Bearer ` 필수) |
| 구 엔드포인트 `/claude_code/routines/.../fire` | 신 엔드포인트 `/code/routines/.../invocations` |
| page.id 직접 타이핑 | `+` 아이콘으로 페이지 ID 삽입 |
| Body 필드명 `text` | `prompt` 사용 |
