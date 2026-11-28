# CLAUDE.md

Claude Code가 이 저장소에서 작업할 때 따르는 규칙입니다.

## 프로젝트 개요

GoormAI 해커톤 프로젝트 문서 템플릿 저장소입니다.
코드가 아닌 문서(Markdown) 위주이므로, 편집 시 아래 규칙을 따릅니다.

## 문서 작성 규칙

- 언어: 한국어 기본, 기술 용어는 영어 허용
- 파일 인코딩: UTF-8
- 줄바꿈: LF
- 목차(TOC)가 있는 파일은 편집 후 TOC도 함께 업데이트

## 파일 구조

```
docs/           # 프로젝트 주요 문서
  ARCHITECTURE.md
  FEATURES.md
  ROADMAP.md
profile/        # 팀/조직 프로필 문서
CONTRIBUTING.md # 협업 가이드
TEMPLATE_GUIDE.md
```

## Git 규칙

커밋 메시지는 Conventional Commits를 따릅니다.

```
feat: 기능 추가
fix: 버그 수정
docs: 문서 수정
chore: 빌드/설정 변경
```

브랜치 전략은 `CONTRIBUTING.md`를 참고하세요.

## Claude 행동 지침

- 문서 편집 시 기존 스타일(Mermaid 다이어그램, 표 형식 등)을 유지
- 자리표시자(`팀원 1`, `YOUR_ORG` 등)는 실제 값으로 채우기 전에 사용자에게 확인
- 불필요한 파일 생성 금지 — 요청한 문서만 편집
- 커밋은 명시적으로 요청받았을 때만 생성
