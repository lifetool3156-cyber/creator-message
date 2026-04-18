# Notion → Claude Code Routine 브릿지

라툴 크리에이터 DB에서 "제안 DM" 버튼을 클릭하면 GitHub Actions를 거쳐 Claude Code Routine이 자동으로 협업 제안 DM을 생성하고, 해당 Notion 페이지 본문에 기록하는 자동화입니다.

## 🔄 전체 플로우

```
Notion DB "제안 DM" 버튼 클릭
      ↓ (repository_dispatch webhook)
GitHub Actions
      ↓ (Bearer Token + POST)
Claude Code Routine
      ↓ (Notion MCP로 페이지 조회 + 상품 DB 릴레이션 조회)
DM 생성
      ↓ (Notion MCP로 페이지 본문 업데이트)
완료
```

## ✅ 사전 준비물

- [ ] GitHub 계정 (이 저장소)
- [ ] Claude **Max 플랜 이상** (Claude Code on the web 활성화)
- [ ] Notion 워크스페이스 (라툴 크리에이터 DB 소유자)
- [ ] 크리에이터 DB와 상품 DB 접근 권한

## 📋 셋업 체크리스트

### 1. Claude Code Routine 생성

1. https://claude.ai/code/routines 접속
2. **New routine** 클릭
3. 아래 정보 입력:

| 항목 | 값 |
|------|-----|
| Name | `Creator Outreach DM Generator` |
| Prompt | `prompts/creator-outreach.md` 파일 내용 **전체 복사 붙여넣기** |
| Connectors | **Notion** 반드시 연결 |

4. **Select a trigger** → **Add trigger** → **API** 선택
5. 생성 후 나타나는 **Endpoint URL**과 **Bearer Token**을 안전한 곳에 복사

### 2. GitHub Secrets 등록

Repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret Name | Value |
|-------------|-------|
| `CLAUDE_ROUTINE_ENDPOINT` | 1단계에서 복사한 Endpoint URL |
| `CLAUDE_ROUTINE_TOKEN` | 1단계에서 복사한 Bearer Token |

### 3. GitHub Personal Access Token 생성 (Notion → GitHub 호출용)

GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**

| 항목 | 값 |
|------|-----|
| Token name | `Notion Webhook Dispatcher` |
| Expiration | 90일 (또는 원하는 만료일) |
| Repository access | Only select repositories → 이 저장소만 |
| Repository permissions | **Contents: Read and write**, **Metadata: Read-only** |

생성된 `ghp_xxxx...` 토큰을 Notion 버튼 설정에 사용합니다 (5단계).

### 4. 상품 DB의 제품 특성 입력 ⚠️

**DM 생성 전 반드시 선행되어야 합니다.**

상품 DB (https://www.notion.so/b9a3e64472838287976681d5e5592053) 의 각 제품 페이지에서 `제품 특성` 속성에 DM에 삽입될 제품 소개 문구를 입력하세요.

- [ ] 필유어데이 다이어리 - 제품 특성 입력
- [ ] 라툴 뽀모도로 타이머 PRO - 제품 특성 입력
- [ ] 라툴 카미노노트 - 제품 특성 입력

### 5. Notion "제안 DM" 버튼 설정

크리에이터 DB의 **제안 DM** 버튼 속성 편집:

- **Action**: Send webhook
- **URL**: `https://api.github.com/repos/{USERNAME}/{REPO_NAME}/dispatches`
- **Method**: POST
- **Headers**:
  ```
  Authorization: Bearer ghp_xxxxxxxxxxxxxxxxxxxx
  Accept: application/vnd.github.v3+json
  Content-Type: application/json
  ```
- **Body**:
  ```json
  {
    "event_type": "notion_creator_dm",
    "client_payload": {
      "page_id": "{{current page id}}"
    }
  }
  ```

> 💡 Notion 버튼에서 변수는 에디터의 "+" 아이콘으로 **페이지 ID 삽입**을 선택하세요. 수동 타이핑은 작동하지 않습니다.

### 6. 테스트

1. 크리에이터 DB에 테스트 행 추가 (닉네임, 제안 이유, 선택 제품 입력)
2. **제안 DM** 버튼 클릭
3. GitHub → **Actions** 탭에서 워크플로우 실행 성공 확인
4. claude.ai/code/routines에서 세션 실행 확인
5. Notion 해당 페이지 **본문**에 DM이 기록되었는지 확인

## 📊 일일 한도

Claude Max 플랜: **15회/일**

한도 초과 시 GitHub Actions 로그에 오류가 기록됩니다. 추가 실행은 Anthropic 설정에서 extra usage 활성화 시 가능합니다.

## 🔧 트러블슈팅

### Actions가 실행되지 않음
- Notion 웹훅 URL의 `{USERNAME}/{REPO_NAME}` 부분이 실제 값으로 교체되었는지 확인
- GitHub PAT의 권한에 `Contents: Write` 포함 여부 확인
- `event_type`이 워크플로우의 `types`와 일치하는지 확인 (`notion_creator_dm`)

### Routine 호출 실패 (401/403)
- `CLAUDE_ROUTINE_TOKEN`이 최신인지 확인 (루틴 삭제/재생성 시 토큰 변경됨)
- 엔드포인트 URL이 정확한지 확인

### Notion 페이지가 업데이트되지 않음
- Routine의 **Notion 커넥터** 연결 상태 확인
- 프롬프트 내 속성명이 실제 Notion DB 속성명과 일치하는지 확인
- 제품 특성 필드 미입력 시 → 상품 DB 페이지에서 `제품 특성` 입력

### 생성된 DM 품질이 좋지 않음
- `prompts/creator-outreach.md` 수정 후 → claude.ai/code/routines에서 **프롬프트 재입력**
- 이 파일을 수정해도 Routine은 자동 동기화되지 않음 (수동 복사 필요)

## 📁 디렉토리 구조

```
.
├── .github/
│   └── workflows/
│       └── creator-outreach.yml    # GitHub Actions 워크플로우
├── prompts/
│   └── creator-outreach.md         # Claude Code Routine용 프롬프트 (버전 관리)
├── docs/
│   └── notion-button-setup.md      # Notion 버튼 웹훅 상세 설정값
├── .gitignore
└── README.md
```

## 📝 프롬프트 수정 워크플로우

프롬프트를 개선하고 싶을 때:

1. `prompts/creator-outreach.md` 로컬에서 수정
2. Git commit & push (버전 관리)
3. claude.ai/code/routines에서 해당 Routine 편집 → 수정된 내용 **복사해서 다시 붙여넣기**
4. 테스트 행으로 검증

## 🔒 보안 주의사항

- `CLAUDE_ROUTINE_TOKEN`, GitHub PAT는 **절대 코드에 직접 포함하지 말 것**
- 이 저장소는 **Private 권장** (크리에이터 데이터 민감성)
- Actions 로그에 크리에이터 닉네임 일부가 남을 수 있음을 인지
