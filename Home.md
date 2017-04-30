# 2017CSE2019 오픈소스 개발
## Project #01 2012048908 조우진
***
![memory](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/memory.png)
![monthly](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/monthly.png)
![write](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/write.png)
![timer](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/timer.png)
![weather](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/weather.png)


# 구현기능
### 기본구현
1. 노트쓰기
   1. webcomponents에서 선택한 editor로 쓰기 구현
   1. (참고:https://www.webcomponents.org/element/filipproch/medium-editor-element)
1. 노트 저장
   1. SQLite를 이용 사용자의 id, 현재시간, 노트내용,이미지를 저장합니다.
1. 저장 노트 불러오기
   1. SQLite를 이용 사용자가 저장한 정보를 전부 가져옵니다
   1. 카드의 형태로 자동으로 변환하여 줍니다
   1. (참고:https://www.w3schools.com/w3css/w3css_cards.asp)
***
### 추가구현
1. 상단 header 색 변경(파랑 -> 분홍)
   1. 남자는 핑크 my-app.html의 style에서 --app-primary-color를 변경
1. 배경이미지 삽입(미니언즈!)
   1. index.html의 style의 body를 수정하여 배경으로 미니언즈 이미지가 나옵니다.
1. 노트 색 변경(노랑 -> 분홍)
   1. memories-view.html의 style에서 paper-material.note의 background-color를 핑크로 변경 메모 가독성을 위해서 상단 header보다 밝은 분홍색
1. 노트 글자색 변경
   1. shared-styles.html에서 style .card부분을 수정하여 글자색 변경
   1. 기존 #757575(회색계열)에서 #000000(검정)으로 수정
1. 노트 번호 나오도록 수정
   1. memories-view.html에서 (#{{item.id}})으로 SQLite의 id 정보를 받아와서 메모의 번호가 보이도록 수정
1. 노트 저장 시간 나오도록 수정
   1. memories-view.html에서 TIME : {{item.created}}으로 SQLite의 created(생성시간) 정보를 받아와서 메모의 번호가 보이도록 수정
1. 탭 구현
   1. 화면이 작아지면 탭이 사라지며 버튼으로 활성화 가능
1. 탭에 아이콘 추가
   1. webcomponents에서 찾았습니다.
   1. (참고:https://www.webcomponents.org/element/PolymerElements/iron-icons/demo/demo/index.html)
1. 타이머 페이지 추가
   1. polymer 폴더에 새로운 html 파일 생성후, main.js에서 express와 연동 & my-app.html에서 탭에 추가 및 생성한 파일 연동
   1. main.js : noteapp.use('/timer', express.static(__dirname + '/'));
   1. my-app.html : <timer-view name="timer"></timer-view>
1. 날씨 페이지 추가
   1. polymer 폴더에 새로운 html 파일 생성후, main.js에서 express와 연동 & my-app.html에서 탭에 추가 및 생성한 파일 연동
   1. main.js : noteapp.use('/weather', express.static(__dirname + '/'));
   1. my-app.html : <weather-view name="weather"></weather-view>
1. 달력
   1. webcomponents에서 찾았습니다
   1. (참고:https://www.webcomponents.org/element/bendavis78/paper-date-picker)
1. 노트 페이지 하단에 현재 시간 나오도록 시계 추가
   1. webcomponents에서 찾았습니다.
   1. (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 타이머페이지에 스탑워치 추가
   1. webcomponents에서 찾았습니다.
   1. (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 타이머페이지에 3분 카운트다운 추가
   1. webcomponents에서 찾았습니다.
   1. 기존 20분에서 3분으로 수정
   1. (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 날씨 페이지에 안산 추가
   1. webcomponents에서 찾았습니다. 현재 날씨 및 일주일간의 날씨가 나옵니다.
   1. Yahoo api를 사용합니다. 따라서 Yahoo에서 사용하는 지명을 입력해야 날씨가 나옵니다.
   1. (참고:https://www.webcomponents.org/element/ryanburns23/paper-weather)
1. 날씨 페이지에 창원(집) 추가
   1. webcomponents에서 찾았습니다. 현재 날씨 및 일주일간의 날씨가 나옵니다.
   1. Yahoo api를 사용합니다. 따라서 Yahoo에서 사용하는 지명을 입력해야 날씨가 나옵니다.
   1. (참고:https://www.webcomponents.org/element/ryanburns23/paper-weather)
1. 탭 하단에 랜덤하게 명언이 나오도록 추가
   1. webcomponents에서 찾았습니다. 새로고침을 할 때 마다 랜덤하게 영어 명언이 나옵니다.
   1. (참고:https://www.webcomponents.org/element/itsMeBender/daily-quote)