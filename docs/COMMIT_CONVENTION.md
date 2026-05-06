# Commit Convention

## 커밋 메시지 구조

```
[<type>(<scope>)]: <subject>

<body>

<footer>
```

---

## Type

| 타입 | 설명 |
|------|------|
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 추가 및 수정 |
| `Style` | 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음) |
| `Refactor` | 코드 리팩토링 (기능 변경 없음) |
| `Test` | 테스트 코드 추가 및 수정 |
| `Chore` | 빌드 설정, 패키지 업데이트 등 기타 작업 |

---

## Rules

- **subject**: 50자 이내, 마침표 없이, 명령형으로 작성
- **body**: 선택 사항, 72자 줄바꿈, 변경 이유와 내용 설명
- **footer**: 선택 사항, 관련 이슈 번호 기재 (e.g. `Closes #123`)

---

## 예시

```
[feat(auth)]: 로그인 기능 추가

이메일과 비밀번호를 이용한 로그인 기능을 구현하였습니다.
JWT 토큰 방식으로 인증을 처리합니다.

Closes #42
```

```
[fix(api)]: 유저 조회 시 null 반환 오류 수정
```

```
[docs]: COMMIT_CONVENTION.md 초안 작성
```
