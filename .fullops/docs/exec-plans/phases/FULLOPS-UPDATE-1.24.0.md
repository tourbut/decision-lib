---
title: FullOps 1.24.0 업데이트 적용 기록
status: draft
updated: 2026-12-03
owner: dev
summary: decision-lib 레포에 FullOps 1.8.1~1.24.0 릴리스를 적용한 판정·변경·검증 기록
---

# FullOps 1.24.0 업데이트 적용 기록

목적: `fullops migrate --from-python`(FullOps 2.4.2) 전환의 선행 조건인 레포 적용 버전 1.24.0을 맞춘다.

## 버전

| 항목 | 값 |
|---|---|
| 업데이트 전 레포 적용 버전(`plugin_version`) | 1.8.0 |
| 업데이트 전 실제 설치 버전 | 1.24.0(`plugins/cache/fullops-squad/fullops-squad/1.24.0/plugin.json`) |
| 대상 버전 | 1.24.0 |
| hook 런타임 | `~/.fullops-squad/runtime/fullops-squad/current.json` = 1.24.0 |

## 설치·의존성

- `scripts/deps.py --host claude-code`: 완료(공통 스킬 갱신, ponytail 5.3.3·mattpocock-skills 1.3.1·pstack 0.15.50 최신 확인).
- `scripts/deps.py --check --host claude-code`: 호스트 의존성 검증 완료.
- 설치 버전이 바뀌지 않아 `/reload-plugins`는 하지 않았다.
- `.fullops-squad/frontend.json` 없음. 선택 프런트 도구 설치 없음.
- `setup.py --repo . --dry-run`(기존 역할 dev): 생성 예정 1개(`docs/planning/intents/_TEMPLATE.md`). 실행해 추가했다.

## 필수 적용

`update.py --repo . --from 1.24.0 --verify`: 19/19 충족.

| 릴리스 | 항목 | 변경 |
|---|---|---|
| 1.8.3 | 테스트 규칙 0.3.5·지시서 `상위 의도`·`증명 방법`·intents 템플릿·cps 정리 | `rules/common/testing.md`·`handovers/_TEMPLATE.md` 교체, setup이 intents 템플릿 추가, `docs/planning/cps/.gitkeep` 삭제 |
| 1.8.6 | 작업 파일 위치·`local/` 제외·검증 하네스 | `rules/common/README.md`·`.gitignore` 교체 |
| 1.18.0 | `작업 검증`·`자주 틀리는 것`·verifier 절 | `project.md`에 두 절 추가, `rules/delegation.md`를 front matter 보존해 교체 |
| 1.20.0 | `주요 흐름`·세트 정본·`fullops-common-0.3.7` | `project.md`에 절 추가(표는 비움), 규칙 묶음 표기 갱신 |
| 1.24.0 | 상태 어휘·`위임 범위`·Jev 사본 제외 | `PLANS.md`에 안내와 절 추가, `.gitignore`에 두 줄 |

교체한 파일(`testing.md`·`rules/common/README.md`·`handovers/_TEMPLATE.md`·`.gitignore`·`review/_REPORT.md`)은 1.8.0 템플릿 원본 그대로여서 통합할 레포 수정이 없었다. `rules/delegation.md`·`lint/README.md`·`docs/evaluations/scenarios/README.md`는 레포가 더한 front matter만, `FULLOPS.md`는 front matter와 `fullops-mode` 블록만 보존했다.

## 릴리스별 판정(기존 레포 적용)

| 릴리스 | 항목 | 판정 | 근거·변경 |
|---|---|---|---|
| 1.8.1 | `reviewer` 모델 후보 | 해당 없음 | 독립 리뷰를 사용자 결정으로 생략하는 레포(`project.md`). 실제 후보 줄도 없다 |
| 1.8.2 | scenarios README의 ego 문구 | 적용 | 템플릿 교체로 반영 |
| 1.8.3 | `project.md` 규칙 묶음·지시서 문장·현황판 | 적용 | 0.3.7로 올림. `board/index.html`은 hook이 새 양식으로 다시 만든 것을 함께 커밋 |
| 1.8.4~1.8.5, 1.8.7~1.8.8 | 레포 파일 | 해당 없음 | 릴리스가 "할 일 없음"으로 명시 |
| 1.8.6 | 레포 밖 작업 폴더 | 해당 없음 | 레포 전용 외부 폴더 없음 |
| 1.8.9 | 지시서 `완료 보고` 형식 | 적용 | 지시서 템플릿 교체로 반영 |
| 1.9.0·1.14.0·1.15.0·1.16.0·1.18.0 | `lint/README.md` 통합 | 적용 | 템플릿 교체. `## 규칙 변경 기록`은 비어 있어 템플릿 위치로 옮김 |
| 1.9.0 | LINT-002 범위 조정 | 해당 없음 | `required: true` 시험 없음, 오래 걸리는 명령 기록 없음 |
| 1.10.0 | `orca-agents.md` 모델 후보 설명 | 적용 | 새 템플릿으로 병합. dev 배정 행과 라우팅 줄(`설계 역할: dev`)은 보존 |
| 1.11.0~1.13.0 | 이슈 자동 모드 | 해당 없음 | 이 레포는 이슈 자동 모드를 쓰지 않는다 |
| 1.14.0 | `lint_tune.py` | 적용 | 실행 결과: 리뷰 기록 0건, 조정 후보 없음 |
| 1.15.0 | `parallel_tests`·지시서 `--level` | 해당 없음 | 샘플 시험은 서로 자원을 공유하지 않는다. 진행 중 지시서 없음 |
| 1.16.0 | pnpm·Unity·CRLF·섀도 판정 | 해당 없음 | pnpm·Unity 없음. `.fullops-squad/`에 CRLF 파일 없음 |
| 1.17.0 | `.gitkeep`만 있는 템플릿 폴더 6개 | 적용 | 6개 모두 `.gitkeep`만 있어 삭제. hold 기록 없음 |
| 1.18.0 | `작업 검증` 채우기 | 적용 | `uv run --frozen pytest -q`(cwd `samples/<바꾼 샘플>`). 실행 결과 `6 passed in 0.06s`(citation-check) |
| 1.18.0 | `FULLOPS.md` 문서 안내 행 | 적용 | 템플릿 교체로 반영 |
| 1.19.0 | `review/_REPORT.md` | 적용 | 템플릿 원본이라 교체 |
| 1.20.0~1.21.0 | scenarios README·intents 템플릿 문장 | 적용 | 새 템플릿 사용 |
| 1.22.0~1.23.0 | `local/` 확인·없어진 옵션 | 해당 없음 | `local/` 있음. 레포 문서가 없어진 옵션을 쓰지 않음 |
| 1.24.0 | 살아 있는 행 상태 어휘 | 해당 없음 | 과제 표가 비어 있다 |
| 1.24.0 | 상시 위임 옮기기 | 적용 | 2026-10-20 사용자 지시를 `## 위임 범위`에 원문·끝 조건으로 기록 |
| 1.24.0 | 추적 중인 Jev 사본 | 해당 없음 | 추적 중인 `history/`·`*.prior-*.json` 없음 |
| 1.24.0 | `integration.py settle` | 적용 | `{"released": 0}` |

`project.md`의 `테스트·린트·빌드 명령` 행도 현재 `lint.json`(18개 명령)에 맞게 고쳤다. 이전 값은 "스택 없음"이었다.

## 검증

- `update.py --repo . --from 1.24.0 --verify`: 필수 적용 19/19 충족.
- lint 결과는 아래 커밋 뒤 현재 HEAD 기준으로 확인한다.

## 보류

- 없음.

## 다음 단계

- `main`에 반영한 뒤 lead 체크아웃(`/home/shin/workspace/decision-lib`)에서 `fullops migrate --from-python`으로 2.x 전환.
