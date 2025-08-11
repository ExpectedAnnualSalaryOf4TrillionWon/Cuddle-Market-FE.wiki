## 📘 Team Rules

### 🙆‍♂️ To Do
- 항상 존중과 배려를 기반으로 다른 팀원들의 말을 경청하며 원활하게 의사소통 하도록 노력합니다.
- 회의 진행 시, 최대한 솔직하게 자신의 의견을 전달하되 다른 팀원들을 존중하며 소통합니다.
- 개인적 차원을 넘어 팀 차원에서 함께 시너지를 내며 걸어갈 수 있는 방법을 고민합니다.
- 자신에게 맡겨진 임무를 책임감있고 성실하게 수행합니다.
- 진행 상황을 지속적으로 공유합니다.
- 건강 문제 등 부득이한 상황 발생 시 사전에 팀원들에게 사정을 알리고 양해를 구합니다.
- 프로젝트를 위해 정신과 육체를 건강하게 유지하도록 노력합니다. 컨디션 관리도 실력이라는 사실을 기억합니다.
- 프로젝트 진행 기간, 합의된 스케쥴을 최우선순위에 두고 전체 미팅 및 공동 작업에 참여합니다.
   - 주중 
      - 10:20 am - 스크럼(약 10 - 15분 소요) 미팅 → 하루 동안 각자 할 일을 팀과 나눕니다.
      - 11:00 am - 중간출석 
      - 15:00 pm - 오후 미팅 
      - 18:00 pm - 마무리 미팅 → 하루 동안의 작업한 결과물을 PR 과 merge 합니다.
      - 아래 일정은 참여가능 인원들에 해당합니다.
         - 주중 & 주말
           - 18:40 - 8:00 pm → 저녁 식사 및 자율시간(운동, 산책, 휴식 등)
           - 8:00 ~ → 작업

### 🙅‍♀️ Not To Do
- 기본적으로 위에 규정된 TO-DO와 반대되는 언행을 지양합니다.
- 문제가 생기면 너무 오래고민하거나 부끄러워하지말고 팀원들에게 공유하고 알립니다.
- 팀원들과 상의 없이 push나 merge를 하지 않습니다.
- 시간약속에 늦거나, 사전 알림 없이 정해진 미팅에 불참하지 않습니다.

## 🔩 Dev Rules

### Branch 컨벤션
| 종류 | 브랜치명 | 예시 | 설명 |
|------|----------|------|------|
| **Main** | `main` | `main` | 최종 배포용 브랜치 |
| **Develop** | `develop` | `develop` | 기능 통합 및 배포 전 작업 브랜치 |
| **Feature** | `feature/기능명` | `feature/signin` | 개별 기능 개발 브랜치. <br> develop 브랜치에서 따오는 브랜치.<br> 기능 범위가 넓을 경우, 범위-세부기능 형태로 작성.<br> 예) `feature/common-header`  |
| **Hotfix** | `hotfix-버전` | `hotfix-1.1.4` | 배포 이후 긴급 수정 브랜치 |
| **Release** | `release-버전` | `release-1.1` | 배포 준비를 위한 브랜치 |

각자 기능별로 **로컬에서 브랜치를 생성**하여 작업한 다음 github로 push한 내용은 **PR을 통해 Develop 브랜치로 merge**하게 됩니다.  
**(develop 브랜치에 직접 push 불가)**  
**merge를 한 후 로컬에서 git checkout develop으로 브랜치 이동을 한다음 git pull origin develop으로 다양한 변경사항을   
로컬의 develop 브랜치로 가져오게 됩니다.** 로컬 develop 브랜치에 pull을 한 다음에는 **반드시 새로운 브랜치부터 임의의   
명칭으로라도 생성한 후 이동**합니다.   
// **git branch 새브랜치명 / git checkout 새브랜치명**

현재 브랜치의 명칭을 기능에 맞게끔 변경하고 싶다면 다음의 명령어를 사용합니다.   
// git branch -m 새브랜치명

각 주차 스프레드가 끝난 시점에 develop에서 main으로 PR을 진행합니다.



### Commit message 컨벤션
커밋 메시지는 현재까지의 수정사항을 **한눈에 파악 가능하게** 작성합니다.  <br>
한 줄만 작성해도 설명이 충분하다면 제목 한줄로도 괜찮습니다.<br> 하지만 어떤 변경 사항이 있는지 맥락과 설명이 필요하다면 본문을 작성할 수 있습니다. <br>
다음은 제목과 본문을 작성하는 규칙입니다.

1. 커밋 타입 외에는 한국어로 내용 작성해주세요.
2. 커밋 타입의 첫글자는 대문자로 적어주세요. 
3. 커밋타입과 커밋메세지 사이는 콜론`:` 과 한칸 띄어쓰기를 작성해주세요.
4. 제목은 50자 이내로 적어주세요.
5. 제목과 본문을 한 줄 띄워 분리해 주세요.
6. 본문은 50자마다 줄을 바꿔주세요.
7. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성하세요.
- 예시<br>
`Feat: 참여자 리뷰 작성 기능 추가`

#### Commit Type
커밋 유형 | 의미
-- | --
feat | 새로운 기능 추가, 컴포넌트 파일 생성
fix | 코드(버그) 또는 UI의 문제 해결
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 (엔터 쳐서 한줄 비우는 경우)
refactor | 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가, 더미 데이터 사용시
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경 (tailwind 사용시)
types | 타입 및 인터페이스 정의
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
revert | 원래의 코드로 되돌리는 경우
init | 초기화 관련 작업
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우

### 네이밍 컨벤션

타입 | 예시
-- | --
상수(Constant) | SCREAMING_SNAKE_CASE (MAX_VALUE, API_URL)
Boolean 변수 | is접두사 (isActive)
일반 변수, 함수 | camelCase 사용 (userName, itemList, heading1)
컴포넌트 | PascalCase (UserCard, LoginForm)
커스텀 훅 | use + PascalCase (useScroll, useAuth)
배열 | 복수형 사용 (users, items)
객체 | 단수형 사용 (user, item)
이벤트 핸들러 | handle 접두사 (handleSubmit)
비동기 함수 | fetch 접두사 (fetchDat)
타입스크립트 | type

### CSS 컨벤션

#### Tailwind CSS 사용 규칙

- 우리 프로젝트에서는 **Tailwind CSS**를 사용합니다.
- 가능한 한 Tailwind의 유틸리티 클래스를 우선 사용하며, 커스텀 스타일은 최소화합니다.


#### 속성 선언 순서 
- 속성들은 **레이아웃 관련 → 테두리/배경 → 타이포그래피 → 기타 순**으로 작성합니다.

순서 | 대표 속성(그룹) | 관련 속성 
-- | -- | --
1 | `display` | `block`, `flex`, `grid`, `visibility`
2 | `overflow` | - 
3 | `float` | `clear` 
4 | `position` | `top`, `right`, `bottom`, `left`, `z-index`
5 | `width`, `height` | - 
6 | `margin`, `padding` | - 
7 | `border` | - 
8 | `background` | -
9 | `font`, `color` | `letter-spacing`, `text-align`, `text-decoration`, `text-indent`, `vertical-align`, `white-space` 등 
10 | 기타 | 위 속성에 해당되지 않는 나머지 속성들 (순서 무관) 

> 📌 **정리**  
> 1 ~ 6:  레이아웃 관련 속성  
> 7 ~ 8: 테두리 및 배경  
> 9: 폰트 및 타이포그래피  
> 10: 기타 속성 (애니메이션, 커서, 트랜지션 등)

#### 속성값 축약

CSS 최적화를 위해 다음과 같이 속성값을 축약합니다.

|축약 전 |축약 후| 설명|
|-- | -- | --
|#555555| #555| 16 진수 컬러 코드값|

#### Tailwind 클래스 작성 팁

- 클래스 순서는 필수는 아니나, 다음과 같은 순서를 지향합니다:
  1. **레이아웃**: `flex`, `grid`, `w-*`, `h-*`, `p-*`, `m-*`, `gap-*` 등
  2. **정렬/위치**: `justify-*`, `items-*`, `text-*`, `place-*`, `absolute`, `top-*` 등
  3. **스타일링**: `bg-*`, `border-*`, `rounded-*`, `shadow-*` 등
  4. **타이포그래피**: `text-*`, `font-*`, `leading-*`, `tracking-*` 등
  5. **상호작용/기타**: `transition`, `hover:*`, `cursor-*`, `select-*` 등

예시:
```html
<!-- Good -->
<button class="flex items-center justify-center w-full h-12 px-4 bg-blue-500 text-white rounded-md hover:bg-blue-600">
  확인
</button>
```
#### 폰트 패밀리 규칙

- 우리 프로젝트의 기본 폰트는 **카페24 고운밤(Cafe24 Oneprettynight)** 입니다.
- 일부 브라우저 또는 환경에서 '고운밤' 폰트가 지원되지 않을 수 있으므로, 대체 폰트로 **Pretendard**, **Apple Gothic**을 사용합니다.
- 적용 순서는 다음과 같이 설정합니다:

```css
font-family: 'Cafe24 Oneprettynight', 'Pretendard', 'AppleGothic', sans-serif;
```

## PR 컨벤션
- PR 제목<br>
   - 커밋타입의 첫글자는 대문자로 작성합니다.<br>
`커밋타입: 커밋메세지`<br>
( 예시: Fix: 기본 CRUD 기능 작성 )
- PR 본문<br>
   - 아래 형식을 복사해 Github Pull Request 의 템플릿으로 지정 후 해당 본문은 삭제하시면 됩니다.
     ```text
     ### PR 타입(하나 이상의 PR 타입을 선택해주세요)
     -[] 기능 추가
     -[] 기능 삭제
     -[] 버그 수정
     -[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

     ### 반영 브랜치
     ex) feat/login -> dev

     ### 변경 사항
     ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.
## Issue 컨벤션
### Issue 제목
타입 | 내용
-- | --
[task] | 예시:마이페이지 API 요청
### Issue 본문
- 생성해놓은 Issue 템플릿을 사용해주시면 됩니다.


## 디렉토리 구조 컨벤션
```bash
/src
├── assets/               # 이미지, 폰트, 글로벌 스타일 등 정적 자원
├── components/           # 재사용 가능한 공통 컴포넌트들 (Button, Modal 등)
├── features/             # 각 기능(도메인)별 폴더 (중요!)
│   ├── auth/             # 로그인, 회원가입, 비밀번호 찾기 등
│   ├── user/             # 프로필 관리, 마이페이지, 회원 탈퇴 등
│   ├── products/         # 상품 등록/조회/수정/삭제, 이미지 업로드
│   ├── search/           # 검색, 필터, 정렬
│   ├── wishlist/         # 관심목록
│   ├── comments/         # 댓글 CRUD
│   └── chat/             # 채팅 기능
├── pages/                # 라우트 단위 페이지 컴포넌트
│   ├── Home.tsx
│   ├── Login.tsx
│   ├── ProductDetail.tsx
│   ├── MyPage.tsx
│   └── ...
├── routes/               # 라우터 설정 (React Router 등)
│   └── index.tsx
├── hooks/                # 커스텀 훅
├── utils/                # 유틸 함수들 (ex. 날짜 포맷팅, 지역 매핑 등)
├── constants/            # 고정 상수 (카테고리 목록, 거래 상태 등)
├── types/                # 타입 정의 (TypeScript 인터페이스 등)
├── services/             # API 호출 모듈 (ex. Axios 인스턴스 + 각 도메인 API)
├── store/                # 상태 관리 (Redux/Zustand/Recoil 등)
├── App.tsx
└── main.tsx
```

## node & npm 버전 통일
- Node v22.18.0
- NPM v10.9.3 
