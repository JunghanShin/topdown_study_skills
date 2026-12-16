# topdown_study_skills

개인 Claude Code 스킬 모음. PC마다 `%USERPROFILE%\.claude\skills`에 clone해서 쓴다:

```powershell
git clone https://github.com/JunghanShin/topdown_study_skills.git "$HOME\.claude\skills"
```

| 스킬 | 쓰는 법 |
|---|---|
| `topdown-study` | `/topdown-study <주제 또는 경로> 목표: … 수준: …` — 큰 그림부터 강의로 쪼개 공부 |

갱신: `git -C "$HOME\.claude\skills" pull`

다른 AI(Gemini, ChatGPT 등)에서는 `topdown-study/gemini-instructions.md` 전체를 Gem·GPT 지침 칸이나 대화 첫 메시지에 붙여 쓴다. `SKILL.md`를 고치면 이 파일도 같이 고친다.
