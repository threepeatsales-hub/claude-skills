# claude-skills

Claude Code / Claude 용 스킬(Skill) 모음 저장소입니다.

## 구조

```
.
├── README.md
└── skills/
    └── hello-world/
        └── SKILL.md
```

- `skills/<skill-name>/SKILL.md` — 각 스킬은 자신의 폴더를 가지며, 진입점은 `SKILL.md` 입니다.
- `SKILL.md`의 YAML frontmatter에 `name`과 `description`을 반드시 포함합니다. `description`은 이 스킬을 **언제 사용해야 하는지**를 명확히 적어야 트리거 정확도가 높아집니다.

## 설치 방법

이 저장소의 `skills/` 폴더 내용을 본인 환경의 스킬 디렉터리로 복사하면 됩니다.

```bash
git clone https://github.com/threepeatsales-hub/claude-skills.git
cp -r claude-skills/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/threepeatsales-hub/claude-skills.git
Copy-Item -Recurse claude-skills\skills\* $HOME\.claude\skills\
```

## 새 스킬 추가하기

1. `skills/` 아래에 새 폴더를 만듭니다: `skills/my-skill/`
2. 그 안에 `SKILL.md`를 만들고 frontmatter(`name`, `description`)와 지침을 작성합니다.
3. 필요하면 스크립트·참고 파일을 같은 폴더에 함께 둡니다.

`skills/hello-world/SKILL.md`를 템플릿으로 참고하세요.
