# Web Frontend Practice

스파르타코딩클럽 웹 개발 종합반에서 진행한  
HTML/CSS/JavaScript/jQuery/Bootstrap 실습 코드를 정리한 레포입니다.

프론트엔드 기본기를 다지는 것을 목표로,  
기초 태그부터 DOM 조작, API 호출, 부트스트랩 레이아웃까지 단계적으로 연습했습니다.

## 폴더 구조

- `1주차/`
  - HTML 태그 연습
  - 간단한 소개 페이지, 로그인 페이지 마크업
- `2주차/`
  - `jsprac/` 폴더 안에서 JavaScript 기초 문법 연습
  - 배열/객체, 조건문/반복문, DOM 조작, jQuery 기초
- `3주차/`
  - Bootstrap 5 + jQuery를 사용한 영화 리스트 페이지
  - 외부 API(날씨, 영화 정보)를 `fetch`로 가져와 카드 형태로 렌더링

## 사용 기술 (Tech Stack)

- HTML5, CSS3
- JavaScript (ES6+)
- jQuery
- Bootstrap 5

## 실행 방법

별도의 빌드 도구 없이, 브라우저에서 바로 열어볼 수 있는 정적 페이지들입니다.

1. 이 레포를 클론하거나 다운로드합니다.
2. 각 폴더(`1주차`, `2주차/jsprac`, `3주차`) 안의 `.html` 파일을 브라우저로 직접 열면 됩니다.
   - 예: `3주차/index.html` 더블 클릭 → 기본 브라우저에서 바로 실행

일부 예제는 강의에서 제공한 API 서버(`spartacodingclub.shop` 등)를 사용하고 있어,  
현재 서버 상태에 따라 데이터가 보이지 않을 수 있습니다. (이 경우 기본 마크업만 표시됩니다.)

## 학습 내용 정리

- 시맨틱 태그, 기본 레이아웃 구성
- JavaScript 기본 문법 (변수, 배열, 객체, 조건문, 반복문)
- DOM 선택 및 조작 (`document.querySelector`, jQuery `$('#id')` 등)
- 이벤트 핸들링과 함수 정의
- `fetch`를 이용한 간단한 API 호출
- Bootstrap 카드 레이아웃과 그리드 시스템
