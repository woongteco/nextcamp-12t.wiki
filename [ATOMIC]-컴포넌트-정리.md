# common/

> 참고: [[Kakao FE 기술블로그] 아토믹 디자인을 활용한 디자인 시스템 도입기](https://fe-developers.kakaoent.com/2022/220505-how-page-part-use-atomic-design-system/)

각 컴포넌트가 어떤 기능을 가지고 있는지, 얼마나 반복되는지에 따라 구분합니다.

여기서 **기능**은 각 UI 요소가 가지고 있는 능력을 말합니다. **컨테스트(맥락)**는 UI 요소 또는 UI 요소로 이루어진 컴포넌트가 인터페이스에서 가지는 목적을 말합니다.
(예시)
- 기능: 이미지
- 컨텍스트: 이미지 배너, 썸네일

## Atoms/

input, button, label과 같이 분해할 수 없는 화면 요소로 가장 많이 재사용됩니다. 하지만 디자인에 따라 가상요소 혹은 다른 Atoms 요소가 이루어진 기본 컴포넌트가 되기도합니다. (예: checkbox 아이콘 대체)

HTML element 이외에 폰트나 `<head>` 내부의 메타데이터 태그와 같이 단일 컴포넌트로 사용하기는 힘든 추상적인 요소들도 포함됩니다.


- Link / anchor tag
- form
  - button
  - label
  - input : text, number, date-range, checkbox, radio, image-file, password, email, search
- image : 프로필 이미지, 로고 이미지, 썸네일, 아이콘
- text : 페이지 제목, 안내 메세지, 줄글 ...

## Molecules/

Atom들을 결합하여 주변 컨텍스트에서 독립적이거나 컨텍스트를 이루는 하나의 특정한 특징 혹은 기능을 가집니다. 기능 자체를 이름으로 가지기도 합니다. 단독으로 사용하기 어려운 Atom의 경우 Molecule 내 컴포넌트로 자주 재사용됩니다.

- form의 하나의 입력 요소 (label text + input
- nav의 메뉴 요소
- 아이콘 버튼, 프로필 버튼
- 알림 바 => alert content, close icon-button, 
- 모달 포탈 => dimmed backdrop, 모달 컨텐츠를 보여줄 영역 상자

## Organisms/

하나의 영역과 특정 컨텍스트를 가집니다. 하나 이상의 Molecule이나 Atom이 결합되어 만들어져 하나 이상의 기능을 가질 수 있습니다. 여러 페이지에서 사용하고 접근할 수 있습니다.

- 스터디 카드 => 썸네일, 스터디명, 스터디장 정보(프로필 이미지, 이름), 좋아요 버튼, 정보 태그(모집중, 모집 인원, 마감일)
- 검색창 => search input, 카테고리 선택창(select), 검색 아이콘 버튼
- 로그인 모달 => 이메일 로그인 폼, 이메일/비밀번호 찾기로 이동, 소셜 로그인 버튼

## Layout/

각각의 기능을 가진 Molecule이나 Atom이 결합되어 만들어진 Organism이지만 거의 모든 페이지, 혹은 특정 영역 내의 페이지에서 공통으로 사용되는 레이아웃 컴포넌트입니다. 각각이 단독으로 사용되는 경우 없이 하나의 레이아웃이 layout.tsx에서 사용됩니다.

- 기본 레이아웃 => 헤더(w/ GNB) + 컨테이너{컨텐츠 영역} + 푸터
  - 헤더 => 로고 링크, 네비게이션 메뉴, 프로필 버튼, 플로팅 마이 메뉴(프로필 버튼 클릭시)
  - 푸터 => 로고 이미지, 메뉴(메뉴 제목, 메뉴 링크)
  - 컨텐츠 컨테이너 => breakpoints에 따른 너비 설정 + mx-auto
- 사이드바 레이아웃 => 사이드바 네비게이션(Local Navigation) + 컨텐츠 영역

## templates/

page를 이루는 구분되는 요소입니다. page에서 구현되는 각 영역의 구성을 결정합니다.

- 리스트 => 스터디 카드 리스트
- 카테고리별 스터디 탐색 섹션 => 리스트
- 메인 배너 => 배너 이미지, 검색창

## page/

Layout과 Tamplate, Organism을 사용하여 실제 데이터를 표현합니다. 다른 곳에서 반복되지 않습니다.
