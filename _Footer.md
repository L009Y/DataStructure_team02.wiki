## Infotmation
```python
class Movie:
    def __init__(self):
        self.Movie_num = -1
        self.Jangre = ""
        self.theater = ""
        self.time = ""
        # ------------------------
        self.Seat_name = ""
        # ------------------------
        self.Client_name = ""
        self.Client_number = ""
        self.passwd = ""
```
### 영화(movie)
영화명 | 해당 값
---- | ----
영화 미정 | -1 (초기값)
Suzume | 1
Exorcist | 2
Lala_Land | 3
John_Wick_4 | 4
Guardians_of_the_Galaxy3 | 5

### 장르(jangre)
영화명 | 장르
---- | ----
Suzume | 외국자막
Exorcist | 공포
Lala_Land | 음악
John_Wick_4 | 액션
Guardians_of_the_Galaxy3 | sf

## Reservation
```python
Book_class1 = List_Queue()  # 스즈메
Book_class2 = List_Queue()  # 엑소시스트
Book_class3 = List_Queue()  # 라라랜드
Book_class4 = List_Queue()  # 존 윅 4
Book_class5 = List_Queue()  # 가오갤3
Book_yes_or_no = "아니오"
count_node = 0
count_recommend_seat = 0
                            
Suzume = linked_list()       # 외국자막
Exorcist = linked_list()     # 공포
Lala_Land = linked_list()    # 음악
John_Wick_4 = linked_list()  # 액션
Guardians_of_the_Galaxy3 = linked_list()     # sf

temp_Movie = Movie()

def movie_click_button(movie, jangre, theater, time):
    temp_Movie.Movie_num = movie
    temp_Movie.Jangre = jangre
    temp_Movie.theater = theater
    temp_Movie.time = time

def seat_click_button(seat):
    temp_Movie.Seat_name = seat
    
# 고객 정보 입력 button을 click 시, 마지막 정보까지 채우고, 영화 이름에 맞게 노드 추가 및 임시 class 리셋
def user_info_click_button(name, number, passwd):
    temp_Movie.Client_name = name
    temp_Movie.Client_number = number
    temp_Movie.passwd = passwd
    copy_Movie = copy.deepcopy(temp_Movie)      # 깊은 복사
    temp_name = temp_Movie.Movie_num
    
    # 임시 class를 실제 영화에 따른 노드로 추가
    if temp_name == 1:
        Suzume.append(copy_Movie)
    elif temp_name == 2:
        Exorcist.append(copy_Movie)
    elif temp_name == 3:
        Lala_Land.append(copy_Movie)
    elif temp_name == 4:
        John_Wick_4.append(copy_Movie)
    elif temp_name == 5:
        Guardians_of_the_Galaxy3.append(copy_Movie)
    else:
        print("영화 없음!")
```
클래스 | 영화명
---- | ----
Book_class1 | 스즈메
Book_class2 | 엑소시스트
Book_class3 | 라라랜드
Book_class4 | 존 윅 4
Book_class5 | 가오갤3

영화 | 장르
---- | ----
Suzume | 외국자막
Exorcist | 공포
Lala_Land | 음악
John_Wick_4 | 액션

* temp_Movie : 임시 movie 클래스

함수명 | 기능
---- | ----
movie_click_button | 영화, 장르, 관, 시간 정보 저장함수
seat_click_button | 좌석 정보 저장 함수
user_info_click_button | 고객 정보 저장 및 노드 추가 함수 


## Pyqt5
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

```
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
        if name == "":
            self.dialog1.close()
        else:
            user_info_click_button(name, phone, passwd)

        global Book_yes_or_no
        if Book_yes_or_no == "예":
            str_movie = repr(temp_Movie.Movie_num)
            name_str = str_movie + ", " + temp_Movie.theater + ", " + temp_Movie.time + ", " + \
            temp_Movie.Seat_name + ", " + temp_Movie.Client_name
            
        # 임시 class 초기화
        temp_Movie.reset()
        
        self.change_window_reverse()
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
```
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
```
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
        elif t == '3':
            loadUi(path + 'Theater_3.ui', self)
            self.Event_Connect_3()
        elif t == '4':
            loadUi(path + 'Theater_4.ui', self)
            self.Event_Connect_4()
        elif t == '5':
            loadUi(path + 'Theater_5.ui', self)
            self.Event_Connect_5()
            
        self.Back.clicked.connect(self.Back_widget)
            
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
        for linkedList in linkedLists:
            if linkedList.head == None:
                continue
            
            for k in range(linkedList.count_nodes()):
                node = linkedList.get(k)
                str_info = repr(node.Movie_num) + ", " + node.theater + ", " + node.time + ", " + node.Seat_name + ", " + node.Client_name
                self.show_node.append(str_info)
        
    # ==========================================================================================
    def delete_node(self):
        Input_name = self.delete_name.text()
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]
        linkedQueues = [Book_class1, Book_class2, Book_class3, Book_class4, Book_class5]
        
        for i in range(5):
            if linkedLists[i].head == None:
                continue

            for k in range(linkedLists[i].count_nodes()):
                node = linkedLists[i].get(k)
                str_node = repr(node.Movie_num) + ", " + node.theater + ", " + node.time + ", " + node.Seat_name + ", " + node.Client_name
                if Input_name == str_node:
                    pre_data = linkedQueues[i].peek()
                    
                    if linkedQueues[i].head != None and pre_data[0:12] == str_node[0:12]:
                        temp_node = copy.deepcopy(node)
                        temp_node.Client_name = pre_data[18:]
                        linkedLists[i].append(temp_node)
                        # 코드 보류
                        linkedQueues[i].dequeue()
                    
                    linkedLists[i].delete(node)

        self.show_node.clear()
        self.show_node.append('다시 나갔다 들어오세요.')
        
        # --------------------------------------------------------------------------------------
        # 노드 삭제 후, 예약
```
***
함수명 | 기능
---- | ----
change_window | 관에 따라 ui 창 변경
change_window_reverse | 다시 제일 처음 창으로 변경
open_login | 고객 정보 입력 창 열기
Back_widget | 뒤로가기 함수
Manage_Node | 노드 관리 GUI 관련 함수
delete_node | 노드의 고객 이름 정보 입력 받는 함수
***
```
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
***
함수명 | 기능
---- | ----
Event_Connect | 각 버튼에 이벤트 연결 함수
Event_Connect_n | n번 관의 이벤트 연결 함수
***
```
