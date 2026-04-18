# Notion "제안 DM" 버튼 웹훅 설정

## 복사해서 붙여넣을 값

아래에서 `{USERNAME}`, `{REPO_NAME}`, `ghp_xxxxx...`는 본인 정보로 교체하세요.

---

### URL
```
https://api.github.com/repos/{USERNAME}/{REPO_NAME}/dispatches
```

### Method
```
POST
```

### Headers
```
Authorization: Bearer ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/vnd.github.v3+json
Content-Type: application/json
```

### Body (JSON)
```json
{
  "event_type": "notion_creator_dm",
  "client_payload": {
    "page_id": "{{page.id}}"
  }
}
```

> ⚠️ `{{page.id}}` 부분은 Notion 버튼 에디터에서 직접 타이핑하지 말고, **"+" 아이콘 → 페이지 ID 삽입**을 선택해서 자동으로 삽입하세요.

---

## 테스트용 curl 명령어

Notion 연결 전에 GitHub Actions가 제대로 작동하는지 먼저 확인할 수 있습니다.

```bash
curl -X POST "https://api.github.com/repos/{USERNAME}/{REPO_NAME}/dispatches" \
  -H "Authorization: Bearer ghp_xxxxxxxxxxxxxxxxxxxx" \
  -H "Accept: application/vnd.github.v3+json" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "notion_creator_dm",
    "client_payload": {
      "page_id": "실제-크리에이터-DB-페이지-ID"
    }
  }'
```

**페이지 ID 찾는 법:**
1. Notion 크리에이터 DB에서 테스트용 행 열기
2. 주소창 URL 복사: `https://www.notion.so/workspace/3073e6447283812a8b...`
3. URL 끝부분의 32자리 문자열이 page_id

**성공 시**: HTTP `204 No Content` 반환
**확인**: GitHub Repo → Actions 탭에서 워크플로우 실행 확인

---

## 자주 하는 실수

### 1. Header의 Bearer 누락
❌ `Authorization: ghp_xxxx`
✅ `Authorization: Bearer ghp_xxxx`

### 2. event_type 불일치
워크플로우 파일과 Body의 event_type이 정확히 일치해야 함:
- 워크플로우: `types: [notion_creator_dm]`
- Body: `"event_type": "notion_creator_dm"`

### 3. PAT 권한 부족
Fine-grained PAT 생성 시 반드시:
- Repository permissions → **Contents: Read and write**
- Metadata: Read-only (자동 포함)

### 4. page_id 형식
Notion 페이지 ID는 32자리 hex이며, 하이픈 포함/미포함 둘 다 허용:
- `3073e6447283812a8b1234567890abcd` ✅
- `3073e644-7283-812a-8b12-34567890abcd` ✅
