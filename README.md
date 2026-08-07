# 경조 지명수배 (gyeongjo-app)

경조에게 스토리 마감을 재촉하기 위한 장난 협박장 웹페이지. Vue 3 + Vite로 만들었다.

## 구성

- **협박장** — 사건 파일, 요구사항, 불응 시 집행 절차, 마감 시한
- **머리카락 강제 징수기** — 클릭할 때마다 머리카락이 한 올씩 뽑히는 인터랙션. 남은 숱에 따라 문구가 바뀌고, 0이 되면 대머리가 완성된다

## 실행

```bash
npm install
npm run dev
```

`http://localhost:5173` 에서 확인.

## 빌드

```bash
npm run build
```

`dist/` 에 정적 파일이 생성된다.

## 파일 구조

```
src/
  App.vue                    레이아웃 셸
  style.css                  공유 톤(종이/테이프/도장) 및 색상 토큰
  components/
    UltimatumLetter.vue      협박장 본문
    HairPlucker.vue          머리카락 뽑기 인터랙션
```

## 내용 수정하기

- 요구사항 / 마감 / 불응 시 절차: `src/components/UltimatumLetter.vue` 상단의 `demands`, `escalation`, `caseFile` 배열 수정
- 머리카락 개수, 단계별 멘트: `src/components/HairPlucker.vue` 상단의 `TOTAL`, `MESSAGES` 수정
- 색상 톤: `src/style.css` 의 `:root` 변수 (`--paper`, `--stamp`, `--hair` 등)
