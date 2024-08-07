# React Router URL 표기법에 대한 의견

## 케이스 종류
- camelCase
- kebab-case
- PascalCase
- snake_case

## 기업별 예시
| 기업명 | URL| 내용 |
|-----------|------------|------------|
| 인프런     | https://www.inflearn.com/courses/data-science    | 케밥케이스    |
| 카카오    | https://www.kakaocorp.com/page/about/subsidiaryCompany    | 주로 일반 명사는 카멜케이스, 고유명사는 파스칼케이스로 넣음(ex. KakaoBank).    |
| 카카오 개발자센터 | https://developers.kakao.com/docs/latest/ko/android/getting-started<br>https://developers.kakao.com/docs/latest/ko/kakaotalk-channel/prerequisite    | 두 단어가 별도의 표기 없이 이어져 있는 경우가 많고, 하이픈이 들어간 경우 케밥케이스를 사용함.    |
| 네이버 블로그     | https://section.blog.naver.com/ThisMonthDirectory.naver     | 파스칼 케이스    |
| 네이버 쇼핑    | https://shopping.naver.com/window/main/fashion-group    | 케밥 케이스    |
| 엘리스     | https://elice.io/ko/solutions/digital-training/k12-ai    | 케밥 케이스    |

## 본인 의견
- 케밥 케이스를 추천함.
- 이유 : about-us, user-profile 같이 두 단어로 이어진 엔드포인트의 경우, 단어 길이가 조금 길어지면 카멜케이스로 쓰면 가독성이 현저히 떨어짐.

### 케밥 케이스
- 장점 : 하이픈을 사용하므로 URL에서 단어를 쉽게 구분할 수 있음. SEO가 높음.
- 단점 : 아직 발견하지 못함.

### 카멜 케이스
- 정의 : 공백이나 하이픈 없이 각 단어의 첫 글자만 대문자로 표시
- 장점 : 변수명과 통일성 있음. 
- 단점 : 단어 길이가 조금만 길어져도 가독성이 떨어짐. SEO가 낮음.