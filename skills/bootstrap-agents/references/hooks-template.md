# Hooks Template

Create `.claude/settings.json` with these generic hooks. These are the safety guardrails that protect any project.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "file=\"$CLAUDE_FILE_PATHS\"; ext=\"${file##*.}\"; if [ \"$ext\" = \"ts\" ] || [ \"$ext\" = \"tsx\" ] || [ \"$ext\" = \"js\" ] || [ \"$ext\" = \"jsx\" ]; then npx eslint --fix \"$file\" 2>/dev/null; fi; true",
            "timeout": 30
          },
          {
            "type": "prompt",
            "prompt": "Dashboard file changed. Run npm run dev and verify the UI renders correctly BEFORE docker build.",
            "if": "Edit(dashboard/src/**)",
            "statusMessage": "Guardian: test locally"
          },
          {
            "type": "prompt",
            "prompt": "Did you read the actual type definitions before writing this? If you created a type object, read the .d.ts or source file first. Do not guess types.",
            "if": "Edit(dashboard/src/**/*types*|dashboard/src/**/*config*)",
            "statusMessage": "Guardian: check type defs"
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Build done. Now run npm run dev, verify the output is correct before deploying.",
            "if": "Bash(npm run build:*)",
            "statusMessage": "Guardian: verify build"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "file=\"$CLAUDE_FILE_PATHS\"; case \"$file\" in *.env*|*credentials*|*secret*) echo 'BLOCKED: Cannot edit sensitive files directly' >&2; exit 1;; *) exit 0;; esac",
            "timeout": 5
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "STOP. Before docker build: 1) Did npm run build pass? 2) Did you verify locally? Block if not tested.",
            "if": "Bash(docker build:*)",
            "statusMessage": "Guardian: local test check"
          }
        ]
      }
    ]
  }
}
```
