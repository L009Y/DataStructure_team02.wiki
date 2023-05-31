# Library
## Linked_List
```python
from reservation import *

class Node:
    def __init__(self, data):
        self.data = data
        self.next = None 
        
class linked_list:
    def __init__(self):
        self.head = None

    def append(self, data):             # 노드 추가 함수 [뒤]
        if self.head is None:
            self.head = Node(data)
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = Node(data)

    def prepend(self, data):            # 노드 추가 함수 [앞]
        temp_node = Node(data)
        temp_node.next = self.head
        self.head = temp_node

    def delete(self, data):             # 노드 삭제 함수
        if self.head is None:
            return
        if self.head.data == data:
            self.head = self.head.next
            return
        current = self.head
        while current.next:
            if current.next.data == data:
                current.next = current.next.next
                return
            current = current.next

    def get(self, index):
        return self.__getitem__(index)

    def display(self):                  # 노드 상태 출력 함수
        elements = []
        current = self.head
        while current:
            elements.append(current.data)
            current = current.next
        print(elements)

    def count_nodes(self):              # 노드 갯수 세는 함수
        count = 0
        current = self.head
        while current:
            count += 1
            current = current.next
        return count

    def __getitem__(self, index):
        if index < 0:
            # 음수 인덱스 처리
            index = len(self) + index
        current = self.head
        for _ in range(index):
            if current is None:
                raise IndexError("Index out of range")
            current = current.next
        if current is None:
            raise IndexError("Index out of range")
        return current.data

    def __setitem__(self, index, data):
        if index < 0:
            # 음수 인덱스 처리
            index = len(self) + index
        current = self.head
        for _ in range(index):
            if current is None:
                raise IndexError("Index out of range")
            current = current.next
        if current is None:
            raise IndexError("Index out of range")
        current.data = data
```

## Queue_plus
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class List_Queue:
    def __init__(self):
        self.head = None    # 나가는 곳
        self.tail = None    # 들어오는 곳
        
    def IsEmpty(self):
        if self.head is None:
            return True
        return False
        
    def enqueue(self, data):        # tail에 data 삽입 함수
        temp_Node = Node(data)
        
        if self.head is None:       # 비어 있을 경우, head와 tail에 새 노드 추가
            self.head = temp_Node
            self.tail = temp_Node
        else:                       # 비어 있지 않을 경우 (데이터 존재), tail의 next에 새 노드 할당 -> tail에 next 할당
            self.tail.next = temp_Node
            self.tail = self.tail.next
            
    def dequeue(self):              # head에서 data 출력 함수
        d_value = None
        if self.IsEmpty is True:    # 비어 있을 경우, print
            print("Queue Empty")
        else:                       # 비어 있지 않을 경우, value에 head의 data 할당 -> head를 기존 head의 next로 변경
            d_value = self.head.data
            self.head = self.head.next
            
        if self.head is None:
            self.tail = None
        
        return d_value
    
    def peek(self):                 # head의 값을 꺼내지 않고 data 확인 함수
        p_value = None
        if self.IsEmpty is True:
            print("Queue Empty")
        else:
            p_value = self.head.data
        
        return p_value
    
    def find_None(self, data):      # 입력 data를 찾고, 찾으면 data를 -1 할당, 아니면 그대로 두는 함수
        temp_Node = self.head
        
        if self.IsEmpty is True:
            print("Queue Empty")
        else:
            while temp_Node.next is not None:
                if temp_Node.data == data:      # 찾고자 하는 data와 일치할 때, data를 -1로 할당
                    temp_Node.data = -1
                    break
                else:
                    temp_Node = temp_Node.next  # 다음 노드를 가리키도록 설정
            return
```
***

# And so on
## Infotmation
```python
# -------------------------------
# Movie
# 영화 미정 : -1 (초기값)
# Suzume : 1
# Exorcist : 2
# Lala_Land : 3
# John_Wick_4 : 4
# Guardians_of_the_Galaxy3 : 5
# -------------------------------
# Jangre
# Suzume : 외국자막
# Exorcist : 공포
# Lala_Land : 음악
# John_Wick_4 : 액션
# Guardians_of_the_Galaxy3 : sf
# -------------------------------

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
        
    def display(self):
        print(self.Movie_num)
        print(self.Jangre)
        print(self.theater)
        print(self.time)
        print(self.Seat_name)
        print(self.Client_name)
        
    def reset(self):
        self.Movie_num = -1
        self.Jangre = ""
        self.theater = ""
        self.time = ""
        self.Seat_name = ""
        self.Client_name = ""
        self.Client_number = ""
        self.passwd = ""
```
## Reservation
```python
from data_structure.Linked_List import *
from data_structure.Linked_Queue import *
from information import *
import copy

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

# 임시 Movie class
temp_Movie = Movie()

# 영화 선택 button을 click 시, temp_Movie에 영화, 장르, 관, 시간 정보 저장
def movie_click_button(movie, jangre, theater, time):
    temp_Movie.Movie_num = movie
    temp_Movie.Jangre = jangre
    temp_Movie.theater = theater
    temp_Movie.time = time

# 좌석 선택 button을 click 시, 좌석 정보 저장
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
## Pyqt5
```python
path = "C:\\Users\\admin\\Desktop\\파이썬\\ui_module\\"
import copy
from data_structure.Linked_Queue import *
from information import *
from reservation import *
from table import *
from PyQt5.uic import loadUi
from PyQt5.QtWidgets import *

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()

        # 초기 UI 파일 로드
        loadUi(path + 'movie_selection_fixed2.ui', self)
        
        # 스크롤 기능
        scroll_area = QScrollArea()
        scroll_area.setWidget(self.groupBox)
        self.setCentralWidget(scroll_area)
        
        # 버튼 클릭 이벤트 연결 함수 호출
        self.Event_Connect()


# ==============================================================================================
# ==============================================================================================
    # 영화, 관, 시간 선택 함수
    def Movie_Button(self):
        sender = self.sender()
        groupbox = sender.parent()
        time = sender.text()
        movie = Select_Movie.get(groupbox.objectName())
        jangre = Select_Jangre.get(movie)
        
        if isinstance(groupbox, QGroupBox):
            button_y = sender.geometry().y()            # 클릭한 버튼의 y 좌표
            label_theaters = groupbox.findChildren(QLabel)      # 클릭한 버튼의 부모 box
            theater = ""
            for label in label_theaters:
                label_theater_y = label.geometry().y()  # 부모box의 라벨들 중 y 좌표
                distance = abs(button_y - label_theater_y)      # y좌표의 거리 차에 따라 관 결정
                if distance <= 60:                              # Because, 같은 부모box라서 관 분리가 안됨
                    theater = label.text()
                    break

        if movie and theater:
            movie_click_button(movie, jangre, theater, time)    # 1. 영화 이름, 장르, 관, 시간 넣기
            self.change_window()
            self.paint_recommend_seat(jangre, theater)
            self.Exist_Seat(movie, jangre, theater, time)
        
        else:
            print("error")
            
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
            
            if int(str_movie) == 1:
                Book_class1.enqueue(name_str)
            elif int(str_movie) == 2:
                Book_class2.enqueue(name_str)
            elif int(str_movie) == 3:
                Book_class3.enqueue(name_str)
            elif int(str_movie) == 4:
                Book_class4.enqueue(name_str)
            elif int(str_movie) == 5:
                Book_class5.enqueue(name_str)
                
            Book_yes_or_no == "아니오"
            
        # 임시 class 초기화
        temp_Movie.reset()
        
        self.change_window_reverse()
    
# ==============================================================================================
# ==============================================================================================
    # 좌석 gui를 열 때, 추천 자리를 색칠하도록 하는 함수
    def paint_recommend_seat(self, jangre, theater):
        recommend_Seats = recommend_Seat_table.get((jangre, theater))
        for recommend_Seat in recommend_Seats:
            target_button = self.findChild(QPushButton, recommend_Seat)
            if target_button:
                target_button.setStyleSheet(recommend_Seat_Color[jangre])

    # ==========================================================================================
    # 좌석 gui를 열 때, 이미 예매된 좌석의 경우 클릭이 안되도록 비활성화하는 함수
    def Exist_Seat(self, movie, jangre, theater, time):
        movie -= 1
        recommend_Seats = recommend_Seat_table.get((jangre, theater))
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]
        soldOut_Seats = []

        if (linkedLists[movie].head == None):
            return False
            
        for i in range(linkedLists[movie].count_nodes()):
            node = linkedLists[movie].get(i)

            if (node.time == time and node.theater == theater):
                seatInfo = {
                    "seatName": node.Seat_name,
                    "seatTheater": node.theater,
                    "seatTime": node.time
                }
                soldOut_Seats.append(seatInfo)
            
        for soldOut_Seat in soldOut_Seats:
            target_button = self.findChild(QPushButton, soldOut_Seat['seatName'])
            if target_button:
                target_button.setEnabled(False)
            for recommend_Seat in recommend_Seats:
                temp_recommend_seat = self.findChild(QPushButton, recommend_Seat)
                if target_button == temp_recommend_seat:
                    target_button.setStyleSheet("background-color: rgb(188, 188, 188);" + recommend_Seat_Color[jangre])
                    break
                target_button.setStyleSheet("background-color: rgb(188, 188, 188);")
   
    # ==========================================================================================
    # 예약할 것 인지 질문
    def Full_recommend_seat(self, movie, jangre, theater, time):
        recommend_seats = recommend_Seat_table.get((jangre, theater))
        
        global count_recommend_seat
        count_recommend_seat = len(recommend_seats)
        
        global count_node
        count_node = 0

        movie -= 1
        linkedLists = [Suzume, Exorcist, Lala_Land, John_Wick_4, Guardians_of_the_Galaxy3]

        if (linkedLists[movie].head == None):
            return False
            
        for i in range(linkedLists[movie].count_nodes()):
            node = linkedLists[movie].get(i)
            if (node.time == time and node.theater == theater):
                count_node += 1
                if count_recommend_seat == count_node:
                    break
                
        if count_recommend_seat == count_node:
            self.dialog2 = QDialog(self)
            loadUi(path + 'book_seat.ui', self.dialog2)
            self.dialog2.button_yes.clicked.connect(self.yes_or_no)
            self.dialog2.button_no.clicked.connect(self.yes_or_no)
            self.dialog2.exec_()
            
    # ==========================================================================================    
    # 예, 아니오 버튼 클릭 시, 예약 여부 창 닫기
    def yes_or_no(self):
        sender = self.dialog2.sender()
        
        # 예약 여부 클래스 변수
        global Book_yes_or_no
        Book_yes_or_no = sender.text()
        
        self.dialog2.close()
    
# ==============================================================================================
# ==============================================================================================
    # 구글처럼 창 변경 - 관에 따라 ui 창 변경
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
    # 다시 제일 처음 창으로 변경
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
    # naver처럼 새로운 창 열기
    # 고객 정보 입력 창 열기
    def open_login(self):
        self.dialog1 = QDialog(self)
        loadUi(path + 'login_fixed1.ui', self.dialog1)
        self.dialog1.user_button.clicked.connect(self.User_Info_Button)
        self.dialog1.exec_()    
        
    # ==========================================================================================
    # 뒤로가기 함수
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
    # 노드 관리 gui 열기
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
    # 노드의 고객 이름 정보 입력 받는 함수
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
        

# ==============================================================================================
# ==============================================================================================
    # 이벤트 연결 함수 : 위젯 양이 많아 외관 상 밑으로 보냄.
    # 영화 선택 Gui에서, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect(self):
        time_buttons = [
            self.Time1, self.Time2, self.Time3, self.Time4, self.Time5, self.Time6,     \
            self.Time7, self.Time8, self.Time9, self.Time10, self.Time11, self.Time12 ]
        
        for button in time_buttons:
            button.clicked.connect(self.Movie_Button)
        self.Admin.clicked.connect(self.Manage_Node)

    # 1관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_1(self):
        seat_button1 = [
            self.A1, self.A2, self.A3, self.A4, self.A5, self.A6, self.A7, self.A8,             \
            self.A9, self.A10, self.A11, self.A12, self.A15, self.A16,                          \
            self.B1, self.B2, self.B3, self.B4, self.B5, self.B6, self.B7, self.B8,             \
            self.B9, self.B10, self.B11, self.B12, self.B13, self.B14, self.B15, self.B16,      \
            self.C1, self.C2, self.C3, self.C4, self.C5, self.C6, self.C7, self.C8,             \
            self.C9, self.C10, self.C11, self.C12, self.C13, self.C14, self.C15, self.C16,      \
            self.D1, self.D2, self.D3, self.D4, self.D5, self.D6, self.D7, self.D8,             \
            self.D9, self.D10, self.D11, self.D12, self.D13, self.D14, self.D15, self.D16,      \
            self.E3, self.E4, self.E5, self.E6, self.E7,                            \
            self.E8, self.E9, self.E10, self.E11, self.E12, self.E13, self.E14,     \
            self.F3, self.F4, self.F5, self.F6, self.F7,                            \
            self.F8, self.F9, self.F10, self.F11, self.F12, self.F13, self.F14,     \
            self.G3, self.G4, self.G5, self.G6, self.G7,                            \
            self.G8, self.G9, self.G10, self.G11, self.G12, self.G13, self.G14,     \
            self.H3, self.H4, self.H5, self.H6, self.H7,                            \
            self.H8, self.H9, self.H10, self.H11, self.H12, self.H13, self.H14,     \
            self.I3, self.I4, self.I5, self.I6, self.I7,                            \
            self.I8, self.I9, self.I10, self.I11, self.I12, self.I13, self.I14,     \
            self.J3, self.J4, self.J5, self.J6, self.J7,                            \
            self.J8, self.J9, self.J10, self.J11, self.J12, self.J13, self.J14 ]
    
        for seat in seat_button1:
            seat.clicked.connect(self.Seat_Button)
        
    # ==========================================================================================
    # 2관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_2(self):
        seat_button2 = [
            self.A1, self.A2, self.A3, self.A4, self.A5, self.A6, self.A7, self.A8, self.A9, self.A10, self.A11, self.A12,              \
            self.B1, self.B2, self.B3, self.B4, self.B5, self.B6, self.B7, self.B8, self.B9, self.B10, self.B11, self.B12, self.B13,    \
            self.C1, self.C2, self.C3, self.C4, self.C5, self.C6, self.C7, self.C8, self.C9, self.C10, self.C11, self.C12, self.C13,    \
            self.D1, self.D2, self.D3, self.D4, self.D5, self.D6, self.D7, self.D8, self.D9, self.D10, self.D11, self.D12, self.D13,    \
            self.E1, self.E2, self.E3, self.E4, self.E5, self.E6, self.E7, self.E8, self.E9, self.E10, self.E11, self.E12, self.E13,    \
            self.F1, self.F2, self.F3, self.F4, self.F5, self.F6, self.F7, self.F8, self.F9, self.F10, self.F11, self.F12, self.F13,    \
            self.G1, self.G2, self.G3, self.G4, self.G5, self.G6, self.G7, self.G8, self.G9, self.G10, self.G11, self.G12, self.G13,    \
            self.H1, self.H2, self.H3, self.H4, self.H5, self.H6, self.H7, self.H8, self.H9, self.H10, self.H11, self.H12, self.H13,    \
            self.I1, self.I2, self.I3, self.I4, self.I5, self.I6, self.I7, self.I8, self.I9, self.I10, self.I11, self.I12, self.I13 ]
        
        for seat in seat_button2:
            seat.clicked.connect(self.Seat_Button)
            
    # ==========================================================================================
    # 3관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_3(self):
        seat_button3 = [
            self.A1, self.A2, self.A3, self.A4, self.A5, self.A6, self.A7, self.A8, self.A9,    \
            self.A10, self.A11, self.A12, self.A13, self.A16, self.A17,                         \
            self.B1, self.B2, self.B3, self.B4, self.B5, self.B6, self.B7, self.B8, self.B9,    \
            self.B10, self.B11, self.B12, self.B13, self.B14, self.B15, self.B16, self.B17,     \
            self.C1, self.C2, self.C3, self.C4, self.C5, self.C6, self.C7, self.C8, self.C9,    \
            self.C10, self.C11, self.C12, self.C13, self.C14, self.C15, self.C16, self.C17,     \
            self.D3, self.D4, self.D5, self.D6, self.D7, self.D8, self.D9,                      \
            self.D10, self.D11, self.D12, self.D13, self.D14, self.D15, self.D16,               \
            self.E3, self.E4, self.E5, self.E6, self.E7, self.E8, self.E9,                      \
            self.E10, self.E11, self.E12, self.E13, self.E14, self.E15, self.E16,               \
            self.F3, self.F4, self.F5, self.F6, self.F7, self.F8, self.F9,                      \
            self.F10, self.F11, self.F12, self.F13, self.F14, self.F15, self.F16,               \
            self.G3, self.G4, self.G5, self.G6, self.G7, self.G8, self.G9,                      \
            self.G10, self.G11, self.G12, self.G13, self.G14, self.G15, self.G16 ]
        
        for seat in seat_button3:
            seat.clicked.connect(self.Seat_Button)

    # ==========================================================================================
    # 4관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_4(self):
        seat_button4 = [
            self.A1, self.A2, self.A3, self.A6, self.A7, self.A8, self.A9, self.A10, self.A11, self.A12, self.A13,  \
            self.B1, self.B2, self.B3, self.B4, self.B5, self.B6, self.B7, self.B8,     \
            self.B9, self.B10, self.B11, self.B12, self.B13, self.B14,                  \
            self.C1, self.C2, self.C3, self.C4, self.C5, self.C6, self.C7, self.C8,     \
            self.C9, self.C10, self.C11, self.C12, self.C13, self.C14, self.C15,        \
            self.D1, self.D2, self.D3, self.D4, self.D5, self.D6, self.D7, self.D8,     \
            self.D9, self.D10, self.D11, self.D12, self.D13, self.D14, self.D15,        \
            self.E1, self.E2, self.E3, self.E4, self.E5, self.E6, self.E7, self.E8,     \
            self.E9, self.E10, self.E11, self.E12, self.E13, self.E14, self.E15,        \
                
            self.F4, self.F5, self.F6, self.F7, self.F8, self.F9, self.F10, self.F11, self.F12, self.F13, self.F14, \
            self.G4, self.G5, self.G6, self.G7, self.G8, self.G9, self.G10, self.G11, self.G12, self.G13,           \
            self.H4, self.H5, self.H6, self.H7, self.H8, self.H9, self.H10, self.H11, self.H12, self.H13, self.H14, \
            self.I4, self.I5, self.I6, self.I7, self.I8, self.I9, self.I10, self.I11, self.I12, self.I13, self.I14, \
            self.J4, self.J5, self.J6, self.J7, self.J8, self.J9, self.J10, self.J11, self.J12, self.J13, self.J14, \
            
            self.K1, self.K2, self.K4, self.K5, self.K6, self.K7, self.K8,          \
            self.K9, self.K10, self.K11, self.K12, self.K13, self.K14, self.K15,    \
            self.L1, self.L2, self.L4, self.L5, self.L6, self.L7, self.L8,          \
            self.L9, self.L10, self.L11, self.L12, self.L13, self.L14, self.L15,    \
            self.M1, self.M2,self.M4, self.M5, self.M6, self.M7, self.M8,           \
            self.M9, self.M10, self.M11, self.M12, self.M13, self.M14,              \
            self.N1, self.N2,self.N4, self.N5, self.N6, self.N7, self.N8,           \
            self.N9, self.N10, self.N11, self.N12, self.N13, self.N14,              \
            self.O1, self.O2,self.O4, self.O5, self.O6, self.O7, self.O8,           \
            self.O9, self.O10, self.O11, self.O12, self.O13, self.O14,              \
            self.P1, self.P2,self.P4, self.P5, self.P6, self.P7, self.P8,           \
            self.P9, self.P10, self.P11, self.P12, self.P13, self.P14,              \
            self.Q1, self.Q2,self.Q4, self.Q5, self.Q6, self.Q7, self.Q8,           \
            self.Q9, self.Q10, self.Q11, self.Q12, self.Q13, self.Q14 ]
        
        for seat in seat_button4:
            seat.clicked.connect(self.Seat_Button)

    # ==========================================================================================
    # 5관 Gui를 열었을 때, 각 버튼에 이벤트를 연결하는 함수
    def Event_Connect_5(self):
        seat_button5 = [
            self.A1, self.A2, self.A3, self.A4, self.A5, self.A6, self.A7, self.A8, self.A9, self.A10, self.A11, self.A12,  \
            self.B1, self.B2, self.B3, self.B4, self.B5, self.B6, self.B7, self.B8, \
            self.B9, self.B10, self.B11, self.B12, self.B13, self.B14,              \
            self.C1, self.C2, self.C3, self.C4, self.C5, self.C6, self.C7, self.C8, \
            self.C9, self.C10, self.C11, self.C12, self.C13, self.C14,              \
            self.D2, self.D3, self.D4, self.D5, self.D6, self.D7, self.D8,  \
            self.D9, self.D10, self.D11, self.D12, self.D13, self.D14,      \
            self.E2, self.E3, self.E4, self.E5, self.E6, self.E7, self.E8,  \
            self.E9, self.E10, self.E11, self.E12, self.E13, self.E14,      \
            self.F1, self.F2, self.F3, self.F4, self.F5, self.F6, self.F7, self.F8, self.F9, self.F10, self.F11,    \
            self.G1, self.G2, self.G3, self.G4, self.G5, self.G6, self.G7, self.G8, self.G9, self.G10, self.G11,    \
            self.H1, self.H2, self.H3, self.H4, self.H5, self.H6, self.H7, self.H8, self.H9, self.H10, self.H11,    \
            self.I1, self.I2, self.I3, self.I4, self.I5, self.I6, self.I7, self.I8, self.I9, self.I10, self.I11,    \
            self.J1, self.J2, self.J3, self.J4, self.J5, self.J6, self.J7, self.J8, self.J9, self.J10, self.J11,    \
            self.K1, self.K2, self.K3, self.K4, self.K5, self.K6, self.K7,  \
            self.K8, self.K9, self.K10, self.K11, self.K13, self.K14,       \
            self.L1, self.L2, self.L3, self.L4, self.L5, self.L6, self.L7,  \
            self.L8, self.L9, self.L10, self.L11, self.L13, self.L14,       \
            self.M1, self.M2, self.M3, self.M4, self.M5, self.M6, self.M7,  \
            self.M8, self.M9, self.M10, self.M11, self.M13, self.M14,       \
            self.N1, self.N2, self.N3, self.N4, self.N5, self.N6, self.N7,  \
            self.N8, self.N9, self.N10, self.N11, self.N13, self.N14 ]
        
        for seat in seat_button5:
            seat.clicked.connect(self.Seat_Button)
            
# ==============================================================================================
# ==============================================================================================

if __name__ == "__main__":
    app = QApplication([])
    window = MainWindow()
    window.show()
    app.exec()
```
## Table
```python
Select_Movie = {            # 영화 종류를 정수 구분
    "Suzume": int(1),
    "Exorcist": int(2),
    "Lala_Land": int(3),
    "John_Wick_4": int(4),
    "Guardians_of_the_Galaxy3": int(5)
}

Select_Jangre = {           # 영화에 따른 장르 구분
    1: "외국자막",
    2: "공포",
    3: "음악",
    4: "액션",
    5: "sf"
}

recommend_Seat_table = {    # 장르, 관에 따른 추천 좌석 구분
    ("외국자막", "1관"): ["E3", "E4", "E5", "E6", "F3", "F4", "F5", "F6", "G3", "G4", "G5", "G6"],
    ("외국자막", "2관"): ["D2", "D3", "D4", "D5", "E2", "E3", "E4", "E5", "F2", "F3", "F4", "F5"],
    ("외국자막", "3관"): ["D3", "D4", "D5", "D6", "E3", "E4", "E5", "E6"],
    ("외국자막", "4관"): ["F4", "F5", "F6", "F7", "G4", "G5", "G6", "G7", "H4", "H5", "H6", "H7", "I4", "I5", "I6", "I7"],
    ("외국자막", "5관"): ["D2", "D3", "D4", "D5", "E2", "E3", "E4", "E5", "F2", "F3", "F4", "F5"],
    
    ("공포", "1관"): ["I3", "I4", "I13", "I14", "J3", "J4", "J13", "J14"],
    ("공포", "2관"): ["H1", "H2", "H12", "H13", "I1", "I2", "I12", "I13"],
    ("공포", "3관"): ["F3", "F4", "F15", "F16", "G3", "G4", "G15", "G16"],
    ("공포", "4관"): ["P1", "P2", "P13", "P14", "Q1", "Q2", "Q13", "Q14"],
    ("공포", "5관"): ["M1", "M2", "M13", "M14", "N1", "N2", "N13", "N14"],
    
    ("음악", "1관"): ["I6", "I7", "I8", "I9", "I10", "I11", "J6", "J7", "J8", "J9", "J10", "J11"],
    ("음악", "2관"): ["H5", "H6", "H7", "H8", "H9", "I5", "I6", "I7", "I8", "I9"],
    ("음악", "3관"): ["F7", "F8", "F9", "F10", "F11", "G7", "G8", "G9", "G10", "G11"],
    ("음악", "4관"): ["O6", "O7", "O8", "O9", "O10", "O11", "P6", "P7", "P8", "P9", "P10", "P11", "Q6", "Q7", "Q8", "Q9", "Q10", "Q11"],
    ("음악", "5관"): ["L4", "L5", "L6", "L7", "L8", "L9", "M4", "M5", "M6", "M7", "M8", "M9", "N4", "N5", "N6", "N7", "N8", "N9"],

    ("액션", "1관"): ["C4", "C5", "C6", "C7", "C8", "C9", "C10", "C11", "C12", "C13", "D4", "D5", "D6", "D7", "D8", "D9", "D10", "D11", "D12", "D13"],
    ("액션", "2관"): ["C4", "C5", "C6", "C7", "C8", "C9", "C10", "D4", "D5", "D6", "D7", "D8", "D9", "D10"],
    ("액션", "3관"): ["B6", "B7", "B8", "B9", "B10", "B11", "B12", "C6", "C7", "C8", "C9", "C10", "C11", "C12"],
    ("액션", "4관"): ["C4", "C5", "C6", "C7", "C8", "C9", "C10", "C11", "C12", "D4", "D5","D6", "D7", "D8", "D9", "D10", "D11", "D12", "E4", "E5", "E6", "E7", "E8", "E9", "E10", "E11", "E12"],
    ("액션", "5관"): ["C4", "C5", "C6", "C7", "C8", "C9", "C10", "C11", "D4", "D5", "D6", "D7", "D8", "D9", "D10", "D11", "E4", "E5", "E6", "E7", "E8", "E9", "E10", "E11"],
    
    ("sf", "1관"): ["G7", "G8", "G9", "G10", "H7", "H8", "H9", "H10", "I7", "I8", "I9", "I10"],
    ("sf", "2관"): ["F6", "F7", "F8", "G6", "G7", "G8", "H6", "H7", "H8"],
    ("sf", "3관"): ["E7", "E8", "E9", "E10", "F7", "F8", "F9", "F10"],
    ("sf", "4관"): ["K7", "K8", "K9", "L7", "L8", "L9", "M7", "M8", "M9"],
    ("sf", "5관"): ["J5", "J6", "J7", "J8", "K5", "K6", "K7", "K8", "L5", "L6", "L7", "L8"]
}

recommend_Seat_Color = {    # 장르, 관에 따른 추천 좌석 구분
    "외국자막": "border: 2.3px solid rgb(85, 170, 127);",
    "공포": "border: 2.3px solid rgb(85, 67, 22);",
    "음악": "border: 2.3px solid rgb(255, 170, 0);",
    "액션": "border: 2.3px solid rgb(0, 85, 127);",
    "sf": "border: 2.3px solid rgb(255, 105, 133);"
}
```