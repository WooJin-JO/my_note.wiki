# 2017CSE2019 오픈소스 개발
## Project #01 2012048908 조우진
***
![memory](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/memory.png)
![monthly](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/monthly.png)
![write](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/write.png)
![timer](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/timer.png)
![weather](https://raw.githubusercontent.com/WooJin-JO/my_note/master/images/weather.png)


### 구현기능
1. 노트 쓰기
>* webcomponents에서 선택한 editor로 쓰기 구현
>* (참고:https://www.webcomponents.org/element/filipproch/medium-editor-element)
1. 노트 저장
>* SQLite를 이용 사용자의 id, 현재시간, 노트내용,이미지를 저장합니다.
1. * 저장 노트 불러오기
>* SQLite를 이용 사용자가 저장한 정보를 전부 가져옵니다
>* 카드의 형태로 자동으로 변환하여 줍니다
>* (참고:https://www.w3schools.com/w3css/w3css_cards.asp)
1. 탭 구현
>* 화면이 작아지면 탭이 사라지며 버튼으로 활성화 가능
1. 달력
>* webcomponents에서 찾았습니다
>* (참고:https://www.webcomponents.org/element/bendavis78/paper-date-picker)
1. 상단 header 색 변경(파랑 -> 분홍)
>* 남자는 핑크 my-app.html의 style에서 --app-primary-color를 변경
1. 노트 색 변경(노랑 -> 분홍)
>* memories-view.html의 style에서 paper-material.note의 background-color를 핑크로 변경 메모 가독성을 위해서 상단 header보다 밝은 분홍색
1. 노트 번호 나오도록 수정
>* memories-view.html에서 (#{{item.id}})으로 SQLite의 id 정보를 받아와서 메모의 번호가 보이도록 수정
1. 노트 저장 시간 나오도록 수정
>* memories-view.html에서 TIME : {{item.created}}으로 SQLite의 created(생성시간) 정보를 받아와서 메모의 번호가 보이도록 수정
1. 탭에 아이콘 추가
>* webcomponents에서 찾았습니다.
>* (참고:https://www.webcomponents.org/element/PolymerElements/iron-icons/demo/demo/index.html)
1. 노트 페이지 하단에 현재 시간 나오도록 시계 추가
>* webcomponents에서 찾았습니다.
>* (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 타이머 페이지 추가
>* polymer 폴더에 새로운 html 파일 생성후, main.js에서 express와 연동 & my-app.html에서 탭에 추가 및 생성한 파일 연동
>* main.js : noteapp.use('/timer', express.static(__dirname + '/'));
>* my-app.html : <timer-view name="timer"></timer-view>
1. 타이머페이지에 스탑워치 추가
>* webcomponents에서 찾았습니다.
>* (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 타이머페이지에 3분 카운트다운 추가
>* webcomponents에서 찾았습니다.
>* 기존 20분에서 3분으로 수정
>* (참고:https://www.webcomponents.org/element/Granze/flip-clock)
1. 날씨 페이지 추가
>* polymer 폴더에 새로운 html 파일 생성후, main.js에서 express와 연동 & my-app.html에서 탭에 추가 및 생성한 파일 연동
>* main.js : noteapp.use('/weather', express.static(__dirname + '/'));
>* my-app.html : <weather-view name="weather"></weather-view>
1. 날씨 페이지에 안산 추가
>* 현재 날씨 밑
1. 날씨 페이지에 창원(집) 추가
1. 탭 하단에 랜덤하게 명언이 나오도록 추가
1. 배경이미지 삽입(미니언즈!)
