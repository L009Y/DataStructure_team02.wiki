각 ui파일과 ui파일과 기능을 연결한 코드에 대한 설명입니다.

# About ui 
* GUI/ui_module/ 에 모든 ui 파일 존재
### movie_selection_fixed2.ui
* 총 5가지의 영화에 대한 상영 시간표
* 원하는 영화와 시간을 선택할 수 있도록 구현
### Theater_X.ui (X = 1,2,3,4,5)
* 1관부터 5관까지 상영관 좌석 화면
* 좌석 선택을 할 수 있는 버튼을 구현
### login_fixed1.ui
* 비회원 로그인창
* 이름, 생년월일, 전화번호, 비밀번호를 입력 가능한 창 구현
### book_seat.ui
* 예매 중인 영화의 추천 자리가 매진 시, 다른 좌석의 예매 후 추천 좌석에 대한 예약을 진행 할 것인지 묻는 창.

# Pyqt5.py
```python
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()

        loadUi(path + 'movie_selection_fixed2.ui', self)
        
        scroll_area = QScrollArea()
        scroll_area.setWidget(self.groupBox)
        self.setCentralWidget(scroll_area)
        
        self.Event_Connect()
```

### MainWindow
기능 | 설명
---- | ----
loadUi | 초기 UI 파일 불러오기
scroll | 스크롤 기능 관련
Event_Connect | 버튼 클릭 이벤트 연결 함수 호출
***

 ```python
    # 영화, 관, 시간 선택 함수
    def Movie_Button(self):
        sender = self.sender()
        groupbox = sender.parent()
        time = sender.text()
        movie = Select_Movie.get(groupbox.objectName())
        jangre = Select_Jangre.get(movie)
    # ==========================================================================================
    # 좌석 선택 함수
    def Seat_Button(self):
        sender = self.sender()
        name = sender.objectName()
        seat_click_button(name)
        
        self.Full_recommend_seat(temp_Movie.Movie_num, temp_Movie.Jangre, temp_Movie.theater, temp_Movie.time)
        
        self.open_login()
        
    # ==========================================================================================
    # 고객 정보 입력 함수
    def User_Info_Button(self):
        name = self.dialog1.name.text()
        phone = self.dialog1.phone.text()
        passwd = self.dialog1.passwd.text()
```

### Movie_Button
변수명 | 내용
---- | ----
sender | 클릭시 신호를 보내는 용도
groupbox | sender의 부모 gui
time | 상영 시간
movie | 영화명
jangre | 영화 장르


### Seat_Button
변수명 | 내용
---- | ----
sender | 클릭시 신호를 보내는 용도
name | 이름

### User_Info_Button
변수명 | 내용
---- | ----
name | 이름
phone | 전화번호
passwd | 패스워드
***
### other functions
```python
    def paint_recommend_seat(self, jangre, theater):
        recommend_Seats = recommend_Seat_table.get((jangre, theater))
        for recommend_Seat in recommend_Seats:
            target_button = self.findChild(QPushButton, recommend_Seat)
            if target_button:
                target_button.setStyleSheet(recommend_Seat_Color[jangre])

    # ==========================================================================================
    def Exist_Seat(self, movie, jangre, theater, time):
        movie -= 1
        recommend_Seats = recommend_Seat_table.get((jangre, theater))
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]
        soldOut_Seats = []

    # ==========================================================================================
    def Full_recommend_seat(self, movie, jangre, theater, time):
        recommend_seats = recommend_Seat_table.get((jangre, theater))
        
        global count_recommend_seat
        count_recommend_seat = len(recommend_seats)
        
        global count_node
        count_node = 0

        movie -= 1
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]

                   
    # ==========================================================================================    
    def yes_or_no(self):
        sender = self.dialog2.sender()
        
        # 예약 여부 클래스 변수
        global Book_yes_or_no
        Book_yes_or_no = sender.text()
        
        self.dialog2.close()
```

함수명 | 기능
---- | ----
paint_recommend_seat | 좌석 gui를 열 때, 추천 자리를 색칠하는 함수
Exist_Seat | 좌석 gui를 열 때, 이미 예매된 좌석의 경우 클릭이 안되도록 비활성화하는 함수
Full_recommend_seat | 예약할 것 인지 질문
yes_or_no | 예, 아니오 버튼 클릭 시, 예약 여부 창 닫기
***
```python
    def change_window(self):
        # 기존 위젯 삭제
        self.centralWidget().setParent(None)
        
        # 관에 따른 새로운 UI 파일 로드
        t = temp_Movie.theater
        t = t[0]
        if t == '1':
            loadUi(path + 'Theater_1.ui', self)
            self.Event_Connect_1()
        elif t == '2':
            loadUi(path + 'Theater_2.ui', self)
            self.Event_Connect_2()
    # ==========================================================================================
    def change_window_reverse(self):
        # 새 창 닫기
        self.dialog1.close()
        
        # 기존 위젯 삭제
        self.centralWidget().setParent(None)
        
        # 새로운 UI 파일 로드
        loadUi(path + 'movie_selection_fixed2.ui', self)
        
        # 스크롤 기능
        scroll_area = QScrollArea()
        scroll_area.setWidget(self.groupBox)
        self.setCentralWidget(scroll_area)
        
        # 이벤트 연결 함수
        self.Event_Connect()

    # ==========================================================================================
    def open_login(self):
        self.dialog1 = QDialog(self)
        loadUi(path + 'login_fixed1.ui', self.dialog1)
        self.dialog1.user_button.clicked.connect(self.User_Info_Button)
        self.dialog1.exec_()    
        
    # ==========================================================================================
    def Back_widget(self):
        # 기존 위젯 삭제
        self.centralWidget().setParent(None)
        
        # 새로운 UI 파일 로드
        loadUi(path + 'movie_selection_fixed2.ui', self)
        
        # 스크롤 기능
        scroll_area = QScrollArea()
        scroll_area.setWidget(self.groupBox)
        self.setCentralWidget(scroll_area)
        
        # 이벤트 연결 함수
        self.Event_Connect()
        
    # ==========================================================================================
    def Manage_Node(self):
        # 기존 위젯 삭제
        self.centralWidget().setParent(None)
        
        # 새로운 UI 파일 로드
        loadUi(path + 'Admin.ui', self)
        self.Back.clicked.connect(self.Back_widget)
        self.Check.clicked.connect(self.delete_node)
        
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]
        
    # ==========================================================================================
    def delete_node(self):
        Input_name = self.delete_name.text()
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]
        linkedQueues = [Book_class1, Book_class2, Book_class3, Book_class4, Book_class5]
        
        # --------------------------------------------------------------------------------------
        # 노드 삭제 후, 예약
```
함수명 | 기능
---- | ----
change_window | 관에 따라 ui 창 변경
change_window_reverse | 다시 제일 처음 창으로 변경
open_login | 고객 정보 입력 창 열기
Back_widget | 뒤로가기 함수
Manage_Node | 노드 관리 GUI 관련 함수
delete_node | 노드의 고객 이름 정보 입력 받는 함수
***
```python
    # 이벤트 연결 함수 : 위젯 양이 많아 외관 상 밑으로 보냄.
    def Event_Connect(self):
    # 1관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_1(self):
    # ==========================================================================================
    # 2관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_2(self):
    # ==========================================================================================
    # 3관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_3(self):
    # ==========================================================================================
    # 4관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_4(self):
    # ==========================================================================================
    # 5관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_5(self):
```
함수명 | 기능
---- | ----
Event_Connect | 각 버튼에 이벤트 연결 함수
Event_Connect_n | n번 관의 이벤트 연결 함수
