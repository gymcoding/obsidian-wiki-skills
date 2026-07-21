# obsidian-wiki-skills

`raw/`·`wiki/` 폴더 구조로 이뤄진 **학습 위키**를 만들고 굴리는 Claude Code 플러그인입니다.
자료 반입부터 노트 작성, 질의, 건강 점검까지 위키 한살이를 5개 스킬로 나눠 담았습니다.

## 스킬

| 스킬 | 언제 쓰나 |
|------|-----------|
| `/wiki:new` | 새 위키를 처음부터 차릴 때. `raw/`·`wiki/` 폴더와 `index.md`·`log.md`·`CLAUDE.md` 생성 |
| `/wiki:ingest` | URL이나 파일을 위키에 반입해 지식 노트로 정리할 때 |
| `/wiki:save` | 지금 대화에서 나온 내용을 노트로 남길 때 (status: seed) |
| `/wiki:query` | 쌓인 노트만 근거로 질문에 답할 때 (없으면 없다고 답함) |
| `/wiki:lint` | 깨진 위키링크·외톨이 노트·빠진 프로퍼티·index 불일치 점검 |

## 위키 구조

```
my-wiki/
├── CLAUDE.md     # 이 위키의 규칙
├── raw/          # 원문 보관 (반입한 아티클·문서 원본)
└── wiki/         # 지식 노트 (위키링크로 연결)
    ├── index.md  # 노트 목록·분류
    └── log.md    # 작업 기록
```

## 설치

Claude Code에서 마켓플레이스를 추가한 뒤 설치합니다.

```
/plugin marketplace add gymcoding/obsidian-wiki-skills
/plugin install wiki@obsidian-wiki-skills
```

로컬에서 바로 테스트하려면:

```bash
claude --plugin-dir /path/to/obsidian-wiki-skills
```

## 사용

스킬은 자연어로 자동 트리거됩니다.

```
"여기에 위키 하나 차려줘"                    → /wiki:new
"이 링크 위키에 넣어줘 https://..."          → /wiki:ingest
"방금 답 위키에 저장해줘"                     → /wiki:save
"위키에서 찾아줘: 트랜스포머 구조"             → /wiki:query
"위키 점검해줘"                              → /wiki:lint
```

슬래시 명령으로 직접 불러도 됩니다: `/wiki:lint`

## 준비물

`/wiki:ingest`가 URL을 반입할 때 **defuddle**로 본문만 추출합니다. 둘 중 하나가 필요합니다.

- `obsidian` 플러그인의 `defuddle` 스킬, 또는
- defuddle CLI 직접 설치:

```bash
npm install -g defuddle-cli
```

(URL이 `.md`로 끝나면 defuddle 없이 바로 받습니다.)

## 전형적인 흐름

1. `/wiki:new` 으로 뼈대를 세운다
2. `/wiki:ingest` 로 읽을 자료를 반입해 노트화한다
3. `/wiki:query` 로 쌓인 노트에 질문한다
4. 대화에서 얻은 통찰은 `/wiki:save` 로 남긴다
5. 가끔 `/wiki:lint` 로 링크·프로퍼티 상태를 점검한다

## 라이선스

MIT — [LICENSE](LICENSE) 참고
