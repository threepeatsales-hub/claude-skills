---
name: hello-world
description: Example skill demonstrating the structure of a Claude Code skill. Use this as a template when creating a new skill in this repository.
---

# Hello World (예시 스킬)

이 파일은 스킬의 기본 구조를 보여주는 **예시 템플릿**입니다. 실제 스킬을 만들 때 이 구조를 복사해서 사용하세요.

## Frontmatter

- `name`: 스킬의 고유 이름 (kebab-case, 폴더명과 일치 권장)
- `description`: 이 스킬을 **언제** 써야 하는지 한두 문장으로. 트리거 판단에 사용되므로 구체적으로 작성합니다.

## 본문

Frontmatter 아래에는 스킬이 수행할 작업의 지침을 작성합니다. 예:

1. 어떤 상황에서 이 스킬이 적용되는지
2. 따라야 할 단계별 절차
3. 주의사항 / 하지 말아야 할 것

## 추가 파일

스킬 폴더 안에는 `SKILL.md` 외에도 스크립트, 참고 문서, 템플릿 등을 함께 둘 수 있습니다. 본문에서 상대경로로 참조하세요.
