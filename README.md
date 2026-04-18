# Notion → Claude Code Routine 브릿지

라툴 크리에이터 DB에서 "제안 DM" 버튼을 클릭하면 Claude Code Routine이 직접 호출되어 협업 제안 DM을 생성하고, 해당 Notion 페이지 본문에 기록하는 자동화입니다.

## 🔄 전체 플로우

```
Notion DB "제안 DM" 버튼 클릭
      ↓ POST (Bearer Token + Anthropic 헤더)
Claude Code Routine 엔드포인트
      ↓ (Notion MCP로 페이지 조회 + 상품 DB 릴레이션 조회)
DM 생성
      ↓ (Notion MCP로 페이지 본문 업데이트)
완료
```

GitHub Actions 없이 Notion이 루틴 엔드포인트를 직접 호출합니다.

## ✅ 사전 준비물

- [ ] Claude **Max 플랜 이상** (Claude Code on the web 활성화)
- [ ] Notion 워크스페이스 (라툴 크리에이터 DB 소유자)

## 📋 셋업 체크리스트

### 1. Claude Code Routine 확인

[claude.ai/code/routines](https://claude.ai/code/routines) 에서 `Creator Outreach DM Generator` 루틴이 존재하는지 확인.

없으면 새로 생성:

| 항목 | 값 |
|------|-----|
| Name | `Creator Outreach DM Generator` |
| Prompt | `prompts/creator-outreach.md` 파일 내용 전체 복사 붙여넣기 |
| Connectors | **Notion** 반드시 연결 |
| Trigger | **API** 선택 → 엔드포인트 URL과 Bearer Token 복사 |

현재 엔드포인트:
```
https://api.anthropic.com/v1/claude_code/routines/trig_0158SJjavK5zJHs1uQTaBFwj/fire
```

### 2. 상품 DB 제품 특성 입력 ⚠️

DM 생성 전 반드시 선행되어야 합니다.

상품 DB 각 제품 페이지의 `제품 특성` 속성에 DM에 삽입될 제품 소개 문구를 입력하세요.

- [ ] 필유어데이 다이어리
- [ ] 라툴 뽀모도로 타이머 PRO
- [ ] 라툴 카미노노트

### 3. Notion "제안 DM" 버튼 설정

크리에이터 DB의 **제안 DM** 버튼 속성 편집 → **Send webhook**:

자세한 설정값은 `docs/notion-button-setup.md` 참고.

### 4. 테스트

1. 크리에이터 DB에 테스트 행 추가 (닉네임, 제안 이유, 선택 제품 입력)
2. **제안 DM** 버튼 클릭
3. [claude.ai/code/routines](https://claude.ai/code/routines) 에서 세션 실행 확인
4. Notion 해당 페이지 본문에 DM이 기록되었는지 확인

## 📊 일일 한도

Claude Max 플랜: **15회/일**

## 🔧 트러블슈팅

### 버튼 클릭 시 즉시 오류

- `Authorization` 헤더에 `Bearer ` 접두어 포함 여부 확인
- 토큰이 만료됐다면 루틴 페이지에서 **Regenerate** 후 버튼 헤더 재설정

### Notion 페이지가 업데이트되지 않음

- 루틴의 **Notion 커넥터** 연결 상태 확인
- 프롬프트 내 속성명이 실제 Notion DB 속성명과 일치하는지 확인
- 제품 특성 필드 미입력 시 → 상품 DB 페이지에서 `제품 특성` 입력

### 생성된 DM 품질이 좋지 않음

`prompts/creator-outreach.md` 수정 후 → [claude.ai/code/routines](https://claude.ai/code/routines) 에서 해당 루틴 편집 → 프롬프트 재입력 (자동 동기화 안 됨).

## 📁 디렉토리 구조

```
.
├── prompts/
│   └── creator-outreach.md         # Claude Code Routine용 프롬프트
├── docs/
│   └── notion-button-setup.md      # Notion 버튼 웹훅 상세 설정값
├── .gitignore
└── README.md
```

## 🔒 보안 주의사항

- Routine Bearer Token은 Notion 버튼 설정에 저장됩니다.
- Notion 워크스페이스 접근 권한이 있는 사람에게 노출될 수 있습니다.
- 토큰 유출 시 루틴 페이지에서 즉시 **Regenerate** 하세요.
- 이 저장소에는 토큰을 절대 커밋하지 마세요.
