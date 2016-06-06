# Pages Overview
NagiFront 내에 필요한 페이지들과 그 페이지들에 들어가야 하는 API를 정리하는 문서

## Page list
- 대시보드
  - 호스트 검색
  - 호스트그룹 검색
- 대시보드 설정
- 로그인
- 개인 페이지
- 알림
- 호스트 보기
- 통계 보기
  - Alert
    - Histogram
    - History
    - Notifications
  - Availability
  - Summary
  - Trends
- 시스템
  - Comments
  - Configuration
  - Downtime
  - Performance Info
  - Scheduling Queue

## 로그인

## 대시보드
![대쉬보드_디자인](https://trello-attachments.s3.amazonaws.com/571c42b1a2a2025acd8a66a6/1322x818/5694da8e6cdfcfb4560f4cef870b6008/%EB%8C%80%EC%89%AC%EB%B3%B4%EB%93%9C.jpg)
### 정적 자원
페이지 뼈대, 위젯..?
### 동적 자원
위의 위젯들이 필요로 하는 거
### 동작
어딘가 현재 정보들이 언제적 거인지 표기했으면 좋겠음  
대시보드 설정을 누른다 -> 대시보드 설정

## 대시보드 설정
### 동적 자원
x
### 동작
리스트에서 끌어다 둘 수 있음 (개수가 뜸) -> user dashboard configuration이 바뀜  
위젯의 표기할 그룹 등 위젯 설정을 변경할 수 있음 (이 동안은 업데이트 안 받아옴? ㅇㅇ 안받아옴!)  
저장 버튼 -> user dashboard configuration 변경 요청, 성공하면 반영되었습니다  
위젯을 끌어서 쓰레기통 -> 대시보드에서 삭제  
리프래시 버튼 -> 마지막으로 저장된 상태로 돌아감  

## 개인 페이지
### 정적 자원
Contact 설정 정보, 알림 설정 정보, Contact 그룹 정보, 어느 그룹에 내가 속해있는지 정보?
### 동적 자원
없음
### 동작
위의 사람 모양을 누르면 들어올 수 있음  
비밀번호 변경 -> 변경  
Contact 정보 변경 -> 자기 정보 변경 (Contact 추가 / 변경 모듈에 요청)  
설정 파일에서의 변경 항목
* 이메일
* alias
* 예비 이메일
* 속한 콘택트 그룹 (Contact 설정 정보에서 변경해 아니면 Contact Group에서 변경해?  contact group에서 변경하는 게 나을듯)

알림 설정 변경 -> 알림 정보 변경 (Contact 추가 / 변경 모듈에 요청)
* 호스트 알림 시간대
* 서비스 알림 시간대
* 호스트 알림 옵션 (d,u,r,f,s)
* 서비스 알림 옵션 (w,u,c,r,f,s)

(각각 할 건지, 저장버튼이 있는지)

## 호스트그룹 검색
![호스트그룹 검색 디자인](https://trello-attachments.s3.amazonaws.com/571c42b1a2a2025acd8a66a6/1322x818/a12e5a3601aaf220714bd762630b205e/%ED%98%B8%EC%8A%A4%ED%8A%B8%EA%B7%B8%EB%A3%B9_%EA%B2%80%EC%83%89.jpg)
###동작
그 호스트 그룹에 해당하는 정보를 가진 위젯이 뜬다. 
그 위젯 위쪽에 있는 카테고리는 고정되어 변경할 수 없다. (아니면 아예 카테고리를 없애는 것도 괜찮을듯)
host status detail에서 호스트를 클릭해서 그 호스트를 검색했을 때 뜨는 페이지로 넘어갈 수 있다.
###위젯
host status detail: host, last check, duration, status information을 보여준다. 디자인에는 있지만 select X
host status total, 문제 발생 호스트 등 대쉬보드에서 볼 수 있는 위젯을 재활용한다. 그룹별로 볼 수 있던 위젯들 전부를 해당 그룹에 대해서 보여준다.
###Used API   
- GET /hosts/groups   
  - alias와 group id 사이의 관계를 얻기 위해 사용
- GET /hosts/groups/hosts-state
  - host status total에 사용
- GET /hosts/status
  - host status detail에 사용
  - host: 'alias', last check: 'last_check', status information: 'output'
  - duration: 'last_check' - 'last_state_change'를 계산해서 적절히 출력
- etc
  - 각 widget 재활용 할 거니까 위젯 스스로 잘 API 써서 보여주도록 하면 될 듯

## 호스트 검색
![호스트 검색 디자인](https://trello-attachments.s3.amazonaws.com/571c42b1a2a2025acd8a66a6/1322x818/060fc8a5ba45b95a2c364fe7ee14190e/%ED%98%B8%EC%8A%A4%ED%8A%B8_%EA%B2%80%EC%83%89.jpg)
###동작
커맨드 위젯: 각 호스트 커맨드 아이콘을 눌러서 설정 가능
###위젯
Service status Detail: service와 last check duration attempt status information에 대한 정보를 준다
host comments: 해당하는 호스트에 대한 코멘트만.
host status information: host status, status information, performance data 등 nagios의 host status information에 있는 정보를 그대로 보여준다.
host commands: nagios에 있는 커맨드들
###Used API   
- GET /hosts/comments
  - host comments에 사용
  - 파라메터로 host_id를 넘겨줘서 해당하는 호스트에 대한 comment들을 모두 받아온다.
- GET /hosts/services
  - service status detail에 사용
  - service: 'display_name', last check: 'last_check', status information: 'output'
  - attempt: 'current_check_attempt' / 'max_check_attempts'
  - duration: 'last_check' - 'last_state_change'를 계산해서 적절히 출력
- GET /hosts/status
  - host status inforamtion에 사용
  - 파라메터로 host_id를 넘겨줘서 해당하는 호스트의 host status information에 있는 정보를 전부 가져온다.
  - host status: 'current_state' (0: Up, 1: Down, 2: Unreachable)
  - status inforamation: 'output', perfomance data: 'perfdata'
  - 다른 정보에 대한 field명들은 NDOUtils_DB_Model.pdf 참고
- etc
  - 커맨드의 경우에는 어떻게 구현해야 할 지 모르겠음. 일단 보류?


## 호스트 보기
![호스트 보기 디자인](https://trello-attachments.s3.amazonaws.com/571c42b1a2a2025acd8a66a6/1322x818/4360e86528e04a85ebbb5e06c5cc8443/%ED%98%B8%EC%8A%A4%ED%8A%B8%EB%B3%B4%EA%B8%B0.jpg)
###동작
상단에 호스트 그룹 목록에서 호스트 그룹을 누르면 그 그룹에 속하는 호스트와 호스트 정보가 나온다.
위젯(?)의 제목(group 1 같은거)을 누르면 호스트그룹을 검색 했을 때 뜨는 페이지로 넘어 갈 수 있다.
각 호스트를 누르면 호스트 검색 했을 때 뜨는 페이지로 넘어 갈 수 있다.
아무것도 누르지 않았을 때의 상태는 전체보기이다.

위젯 오른쪽 상단의 편집 버튼을 누르면 호스트를 그룹에 추가 / 삭제하는게 가능하다
호스트 목록 전체가 아래 새로운 위젯으로 뜨고, 그 위젯에서 드래그 해오면 추가할 수 있다.
반대로 호스트 그룹 위젯에서 목록 전체로 드래그 해오면 삭제할 수 있다. 
###위젯
호스트 목록: 대쉬보드에 있는 것과 동일하나 호스트를 클릭하면 해당 호스트 검색으로 넘어간다.

###Used API   
- GET /hosts/services   
  - 각 host별 state당 service 수를 갖고오기 위해 사용
- GET /hosts/groups
  - 한 group에 속해있는 member host들의 id를 갖고 오기 위해 사용
  - host_group_id 파라미터를 안 주고 호출해서 전체 group들의 목록을 가져오는 데에도 사용 가능 (key만 list로 뽑아내면 된다)


## 통계보기
### 정적 자원
어떤 페이지
### 동적 자원
각각의 레포트가 원하는 정보를 받아와야 함
#### Trend
![통계-Trend 디자인](https://trello-attachments.s3.amazonaws.com/571c42b1a2a2025acd8a66a6/1322x818/73be011534d0a5885be1316e4853554d/trend.jpg)
##### 필요한 정보
시간 별 호스트의 상태
##### 동작
특정 호스트에 대해서 볼 수 있다. (특정 서비스에 대해서도 볼 수 있게 해야할까?)
레포트 기간은 하루 혹은 1주일 혹은 custom으로 정할 수 있다.
화면 크기에 맞게 그 기간을 일정 간격으로 잘라서 x축에 표기해주고, y축은 호스트 상태.
해당하는 상태에 따라서 막대의 색이 변한다.
#### summary
##### 필요한 정보
호스트에서 alert가 일어난 총 횟수 state(up down unreachable)와 soft alert 혹은 hard alert인지에 대한 정보도 줘야 함.
서비스의 경우도 마찬가지.
##### 동작
전체 혹은 특정 호스트 그룹에 대해서 볼 수 있다.
호스트와 서비스의 상태 alert 수(현재 상태가 아니라 alert 수)를 통계를 내서 보여준다.
(디자인을 보면 위젯 상단에 카테고리가 있는데 이건 없애자)
#### notification
##### 필요한 정보
state, 호스트 이름, 서비스 이름, 코멘트, 시간
##### 동작
전체/ 호스트 그룹/ 호스트의 특정 기간 동안의 notification을 볼 수 있다. 가장 최근의 notification이 제일 위에 뜬다.  
여기는 전체 notification이 다 뜨고 왼쪽 상단에 알림 오는거는 개인 페이지에서 설정한 것만.
(오른쪽 상단의 카테고리는 없애도 되지 않을까..?)
#### history
##### 필요한 정보
시간, alert 종류, 호스트, 서비스, 상태...? 등 상세 정보
##### 동작
전체/ 호스트 그룹 / 호스트의 특정 기간 동안의 history를 볼 수 있다. 
타임라인 형태로 뜨고 특정 시간 간격마다 ● 표시가 되어 있는데 클릭하면 해당 시간의 history를 볼 수 있다.
#### histogram
##### 필요한 정보
날짜 별(해당 기간 별) 이벤트(타입이 host면 up, down, unreachable이고 타입이 service면 ok, warning, critical) 수
##### 동작
전체 / 호스트 그룹 / 호스트의 특정 기간 동안의 history에 대해 histogram으로 보여준다.
up, down, unreachable 세가지 막대바가 있고 해당하는 날짜에 해당하는 상태 변화가 일어났으면 카운트해서 보여준다.
그래프 옆에 그 기간 동안의 통계도 보여준다.
#### availability
##### 필요한 정보
각 호스트의 time up time down time unreachable의 비율
##### 동작
전체 / 호스트그룹 / 호스트의 상태를 파이 그래프와 표로 보여준다.
파이 그래프의 중앙에는 up 이였던 시간의 비율을 표시한다. 
(상단의 카테고리는 없애자..)

## 시스템
#### configuration
##### 필요한 정보

##### 동작
host / host group / service / contact / contact group / time period / command에 대한  
configuration을 보여준다. 상단의 편집 버튼을 눌러서 configuration을 수정할 수 있다.

##### Used APIs
- GET /hosts/configurations
  - host들의 config 정보 반환
- GET /hosts/groups/configurations
- GET /hosts/services/configurations
- GET /configurations/contacts
- GET /configurations/contactgroups
- GET /configurations/timeperiods
- GET /configurations/commands

#### comments
##### 필요한 정보
대쉬보드 위젯 그대로
##### 동작
all / host group / host에 대해서 host comment와 service comment를 보여준다.
맨 위에 뜨는 코멘트가 가장 최근에 등록된 코멘트이다. 
#### scheduling queue
##### 필요한 정보
대쉬보드 위젯 그대로
##### 동작
체크 스케쥴을 볼 수 있다. 맨 위에 뜨는 스케쥴이 가장 최근에 일어날 스케쥴이다.
all / host group / host 에 대해 검색해서 볼 수 있다. 
#### performance info
##### 필요한 정보
나기오스에서 system->performance info에 들어가면 나오는 정보 그대로
##### 동작
nagios의 performance info에 들어가면 볼 수 있는 거 그대로 보여줌
그 외엔 할 수 있는거 아무것도 없음...
#### downtime
##### 필요한 정보
대쉬보드 위젯 그대로
##### 동작
전체 / 호스트 그룹 / 호스트의 예정된 downtime을 현재와 가까운 순으로 보여준다.