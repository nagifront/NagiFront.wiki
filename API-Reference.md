# Provided URLs
## Summary
* GET /dashboard
* POST /dashboard
* POST /login
* GET /hosts
* GET /hosts/overall
* GET /hosts/configurations
* GET /hosts/services
* GET /hosts/services/configurations
* GET /hosts/comments
* GET /hosts/groups
* GET /hosts/groups/configurations
* GET /hosts/groups/service-number-by-state
* GET /hosts/groups/hosts-state
* GET /hosts/groups/trouble-trend
* GET /hosts/groups/trouble-hosts
* GET /hosts/groups/check-schedules
* GET /hosts/groups/ids
* GET /hosts/:id/trend
* GET /hosts/status
* GET /hosts/state-change
* GET /hosts/parent-information
* GET /hosts/ids
* GET /configuration/scheduled-downtime
* GET /configuration/comments
* GET /configuration/contacts
* GET /configuration/contactgroups
* GET /configuration/timeperiods
* GET /configuration/commands

## GET /dashboard
shows dashboard page
### parameter
None
### return value (html)
render a dashboard page html file

## POST /dashboard
updates user's dashboard configuration
### parameter
| name | description | example |
|---|---|---|
| configuration | json string of user's configuration |
### return value (json)
| name | description | example |
|---|---|---|
| result | return a save result (`true`/`false`) | `true` |

## POST /login
Tries to login with given id and password
### parameter
| name | description | example |
|---|---|---|
| id | Provided user name | `myrmidon` |
| password | Provided user password | `11111` |
 
### return value (json)
| name | description | example |
|---|---|---|
| result | Boolean value representing login result | `true` |
| message | Additional message describing the reason why login has failed. | `"Username or password is invalid"` |

## GET /hosts/overall
전체적인 호스트 정보 반환  
등록된 호스트 개수, 상태가 up인 호스트 개수, warning을 포함한 호스트 개수, critical을 포함한 호스트 개수
'전체 호스트 상태' 위젯이 사용
### parameter
None
### return value (json)
| name | description | example |
|---|---|---|
| all | The number of hosts being monitored. | `100` |
| up | The number of hosts in 'up' state. | `75` |
| warning | The number of hosts which have at least one service in 'warning' state, and no 'critical' state. | `15` |
| critical | The number of hosts which have at least one service in 'critical' state. | `8` |

#### example
    {
      "all": 100,
      "up": 75,
      "warning": 15,
      "critical": 8
    }

## GET /hosts/services   
호스트의 서비스들에 대한 정보를 받아온다.   
이 API는 반드시 파라미터로 host_id를 주어야만 그 호스트의 정보를 반환하고, 아니면 빈 dict를 반환한다.
서비스 상태 정보는 NagiosServicestatus 테이블의 행(row)들로 이루어져 있다.    
(예외적으로 display_name은 NagiosServices 테이블로부터 가져온다.)    
### parameter
| name | description | example |
|---|---|---|
| host_id | 호스트 오브젝트 아이디 | `192` |
### return value (json)
| name | description | example |
|---|---|---|
| services | 이 호스트의 체크되고 있는 서비스 상태 리스트 (state 오름차순으로 정렬)  | `[{서비스 정보 1}, {서비스 정보 2}, ...]|
| state_number | 이 호스트의 서비스들의 상태별 개수 | `{"Ok":10, "Warning":5, "Critical":2, "Unknown":3}` |
#### example
    {
      "services": [
        { 
          "service_object_id": 5,
          "current_state": 1,
          "current_check_attempt": 1,
          "max_check_attempts": 4,
          "last_state_change": "2016-04-28T21:24:49Z",
          "output": "OK - load average: 0.26, 0.33, 0.32",
          "display_name": "Current Load",
          ...
        },
        ...
      ],
      "state_number": {"Ok": 10,"Warning": 5, "Critical": 2, "Unknown": 3}
    }
## GET /hosts/comments   
※ TODO   
특정 호스트의 코멘트들에 대한 정보를 최신순으로 받아온다.   
host_id가 안 주어질 경우 모든 호스트의 코멘트들에 대한 정보를 받아온다.    
### parameter
| name | description | example |
|---|---|---|
| host_id | 호스트 오브젝트 아이디 | `192` |
### return value (json)
| name | description | example |
|---|---|---|
| comments | 이 호스트에 달린 코멘트들의 정보 리스트(state 오름차순으로 정렬)  | `[{코멘트 1}, {코멘트 2}, ...]`|
#### example
    {
      "comments": [
        { 
            "contents": "Notifications for ...", 
            "time": "2016-06-03T14:14:00Z", 
            "author": "(Nagios Process)", 
            "host_name": "uriel",
        },
        ...
      ]
    }

## GET /hosts/groups
그룹의 정보 반환  
그룹 이름, 속한 호스트들 (host_object_id) 반환  
아무 파라미터가 없으면 전체 그룹  
'호스트 트렌드' 위젯이 사용
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
### return value (json)
| name | description | example |
|---|---|---|
| host_group_id | 이 호스트 그룹의 오브젝트 아이디 | `189` |
| member | 이 호스트 그룹에 속한 호스트의 오브젝트 아이디 리스트 | `[4, 190, 193, 200]` |
| alias | 이 호스트 그룹의 이름 | `"WaffleStudio"` |
#### example
    {
      "185": {"members": [1, 2, 4, 190, 192, 193, 200], "alias": "All Servers" },
      "187": {"members": [1], "alias": "HTTP Servers" },
      "188": {"members": [1], "alias": "SSH Servers" },
      "189": {"members": [4, 190, 193, 200], "alias": "WaffleStudio" }
    }

## GET /hosts/groups/service-number-by-state
그룹 별 호스트에 속한 서비스들의 상태  
'그룹별 서비스 현황' 위젯이 사용
### parameter
None
### return value (json)
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `187` |
| alias | 이 호스트 그룹의 이름 | `"HTTP Servers"` |
| Ok | 이 호스트 그룹의 Ok 상태인 서비스 수 | `7` |
| Warning | 이 호스트 그룹의 Warning 상태인 서비스 수 | `0` |
| Critical | 이 호스트 그룹의 Critical 상태인 서비스 수 | `1` |
| Unknown | 이 호스트 그룹의 Unknown 상태인 서비스 수 | `0` |
#### example
    {
      "185": {"alias": "All Servers", "Ok": 23, "Warning": 1, "Critical": 1, "Unknown": 0},
      "187": {"alias": "HTTP Servers", "Ok": 7, "Warning": 0, "Critical": 1, "Unknown": 0},
      "188": {"alias": "SSH Servers", "Ok": 7, "Warning": 0, "Critical": 0, "Unknown": 0},
      "189": {"alias": "WaffleStudio", "Ok": 12, "Warning": 0, "Critical": 1, "Unknown": 0},
    }

## GET /hosts/groups/hosts-state
그룹 별 호스트의 상태 별 개수    
'호스트 현황' 위젯이 사용  
'호스트 목록' 위젯이 사용
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
### return value (json)
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
| alias | 호스트 그룹의 이름 | `WaffleStudio` |
| Up | 호스트 그룹에 속한 호스트 중 Up 상태인 호스트의 수 | `4` |
| Down | 호스트 그룹에 속한 호스트 중 Down 상태인 호스트의 수 | `0` |
| Unreachable | 호스트 그룹에 속한 호스트 중 Unreachable 상태인 호스트의 수 | `0` |
#### example
    {
      "189": { "alias": "WaffleStudio", "Up": 4, "Down": 0, "Unreachable": 0 }
    }

## GET /hosts/groups/trouble-trend
문제 발생 개수를 시간대 별로 보여준다  
'문제 발생 트렌드' 위젯이 사용
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
| time-scale | 과거 얼만큼을 볼 지 보내준다 | `week`, `day` |
### return value (json)
#### example
    {
      "time-scale": "week",
      "time": {
        "2016-04-29": { "Ok": 1440, "Warning": 0, "Critical": 0 },
        "2016-04-30": { "Ok": 1440, "Warning": 0, "Critical": 0 },
        "2016-05-01": { "Ok": 1440, "Warning": 0, "Critical": 0 },
        "2016-05-02": { "Ok": 1440, "Warning": 0, "Critical": 0 },
        "2016-05-03": { "Ok": 1377, "Warning": 69, "Critical": 2 },
        "2016-05-04": { "Ok": 1233, "Warning": 207, "Critical": 0 },
        "2016-05-05": { "Ok": 1440, "Warning": 0, "Critical": 0 },
      },
    }

## GET /hosts/groups/trouble-hosts
그룹 별로 (없으면 전체) 최근에 서비스에서 문제가 발생한 호스트와 문제 발생 시각을 최신순으로 보내준다.  
'문제 발생 호스트' 위젯 사용
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
### return value (type)
#### example
    {
      "trouble_hosts": [
        { "host_name": "WaffleStudio", "service_name": "Mem Load", "state": 2, "time": "2016-05-05 21:47:13" },
      ]
    }

## GET /hosts/groups/check-schedules
호스트 그룹 (없으면 전체)의 서비스들의 체크 스케줄을 반환  
'체크 스케쥴' 위젯이 사용
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 오브젝트 아이디 | `189` |
### return value (type)
#### example
    {
      "check_schedules": [
         { "host_name": "와플스튜디오 초코", "service_name": "Total Process", "next_check_time": "2016-05-05 21:54:20", "last_check_time": "2016-05-05 21:52:20" },
         ... (next check time 오름차순 순서로)
      ]
    }
## GET /hosts/:id/trend
호스트 별 트렌드를 가져온다
'호스트 트렌드' 위젯이 사용
### parameter
| name | description | example |
|---|---|---|
| host_id | 호스트 오브젝트 아이디 | |
### return value (json)
| name | description | example |
|---|---|---|
| trends | state가 변화하는 순간의 시간, state, 체크 방식을 담은 리스트 | `[{"end_time": "2016-04-28T21:24:49Z", "is_raw_check": 0, "state": 0}]` |
#### example
    {
      trends: [
        {"state": 0, "end_time": "2016-04-28T21:24:49Z", "is_raw_check": 0},
        {"state": 1, "end_time": "2016-04-28T21:24:49Z", "is_raw_check": 0}, 
        ...(시간 역순으로 정렬된 상태) ],
    }

## GET /hosts/groups/ids
호스트그룹 아이디 리스트 반환  
{그룹 이름: 그룹 아이디} 형식으로 반환  
'대시보드' 페이지가 설정 변경할 때 사용
### parameter
None
### return value (json)
#### example
    {
      "ids": {
        "WaffleStudio": 189,
        "SSH servers": 188,
        "HTTP servers": 187,
        "All Servers": 185
      }
    }

## GET /hosts/status
파라미터로 host_id를 줄 경우 해당하는 호스트의 상태를 반환  
파라미터가 없으면 전체 호스트의 상태를 반환  
'맵' 위젯이 사용  
호스트 id로 호스트의 이름을 갖고오기 위해 사용할 수도 있다.  
(id를 파라미터로 주고 리스트 안의 element에서 "alias" 키에 해당하는 값 가져오기)  

### parameter
| name | description | example |
|---|---|---|
| host_id | 호스트 오브젝트 아이디 | `193` |
### return value (json)
| name | description | example |
|---|---|---|
| hosts | 모든 호스트의 정보들이 담긴 리스트 | `[{"alias": "uriel", "event_handler_enabled": 1, ... , "no_more_notifications": 0}, ...]` 
#### example
    {
      hosts: [
        {
          "alias": "uriel", 
          "host_object_id": 2,
          "current_state": 0, 
          "output": "PING OK - Packet loss = 0%, RTA = 3.45 ms",
          "current_check_attempt": 1,
          "max_check_attempts": 4,
          "last_state_change": "2016-04-28T21:24:49Z",
          ...
        },
        ... 
      ]
    }

## GET /hosts/state-change
전체 호스트의 스테이트 변화 로그를 보내준다  
'호스트 상태 변화' 위젯이 사용
### parameter
None
### return value (type)
#### example
    {
      "hosts": [
        { "alias": "와플스튜디오 개발 서버", "state": 0, "last_state_change": "2016-05-03T22:57:39Z" },
        { "alias": "와플스튜디오 와이파이", "state": 0, "last_state_change": "2016-05-03T20:58:49Z" },
        { "alias": "와플스튜디오 초코", "state": 0, "last_state_change": "2016-05-03T20:58:39Z" },
        { "alias": "uriel", "state": 0, "last_state_change": "2016-05-03T20:58:09Z" },
        { "alias": "WaffleStudio Linode Server", "state": 0, "last_state_change": "2016-04-28T20:06:59Z" },
        { "alias": "localhost", "state": 0, "last_state_change": "2016-03-12T19:52:22Z" },
        { "alias": "레브레", "state": 0, "last_state_change": "1970-01-01T09:00:00Z" },
      ]
    }

## GET /hosts/parent-information
호스트 부모 자식 관계 반환  
'맵' 위젯이 사용
### parameter
None
### return value (json)
#### example
    {
      "host_dependency": [
        { "parent_host_object_id": 190, "host_object_id": 193, "alias": "와플스튜디오 초코" },
        { "parent_host_object_id": 190, "host_object_id": 200, "alias": "와플스튜디오 개발 서버" },
        { "parent_host_object_id": null, "host_object_id": 190, "alias": "Waffle Wifi" },
        ...
      ],
    }

## GET /hosts/ids
호스트 아이디 리스트 반환  
{호스트 이름: 호스트 아이디} 형식으로 반환  
'대시보드' 페이지가 설정 변경할 때 사용
### parameter
None
### return value (json)
#### example
    {
      "ids": {
        "WaffleStudio Linode": 4, 
        "uriel": 2, 
        "WaffleStudio Choco": 193, 
        "WaffleStudio Dev.": 200, 
        "RevreServeR": 192, 
        "localhost": 1, 
        "Waffle Wifi": 190
      }
    }

## GET /configuration/scheduled-downtime
다운타임 스케쥴을 start time이 빠른 순서대로 보내준다. (오름차순)

'다운타임 스케쥴' 위젯이 사용
### parameter
None
### return value (type)
#### example
    {
      "scheduled_downtime": [
        { "entry_time": "2016-05-03T20:58:49Z", "comment_data": "The General uses Shukuchi", "scheduled_start_time": "2016-05-03T21:58:49Z", "scheduled_end_time": "2016-05-03T22:58:49Z", "host_name": "uriel",},
        ...
      ]
    }

## GET /configuration/comments
모든 호스트 및 서비스에 달린 코멘트 정보를 최신 순서로 가져온다 (내림차순)

'코멘트 현황' 위젯이 사용
### parameter
None
### return value (type)
#### example
    {
        "comments": [
          {
            "comment_type": "host" 
            "contents": "Notifications for ...", 
            "time": "2016-06-03T14:14:00Z", 
            "author": "(Nagios Process)", 
            "host_name": "uriel",
            "service_name": null
          },
          {
            "comment_type": "service",
            "contents": "...", 
            "time": "2016-06-03T14:14:00Z", 
            "author": "nagiosadmin", 
            "host_name": "uriel",
            "service_name": "Disk Space"
          },
          ...
        ]
    }

## GET /hosts/configurations
모든 host들의 configuration 정보를 가져온다.  
각 configuration 정보의 구조는 아래 예시와 DB의 nagios_hosts 테이블을 참고할 것.
### parameter
| name | description | example |
|---|---|---|
### return value (type)
| name | description | example |
| configurations | 모든 호스트의 각 configuration들을 담은 리스트 | `[{host configuration 1}, {host configuration 2}, ...]`

#### example
    {
        "host_configurations": [
          {
            "alias": "RevreserveR",
            "display_name": "revre",
            "address": "175.197.23.22",
            "parent_host": null,
            "max_check_attempts": 10,
            "check_interval": 5.0,
            "retry_interval": 1.0,
            "check_period": "24 Hours A Day, 7 Days A Week",
            "notification_period": "24 Hours A Day, 7 Days A Week",
            "contact_group": "Nagios Administrators",
            ...
          },
          {
            ...
          },
          ...
        ]
    }

## Method URL
brief
### parameter
| name | description | example |
|---|---|---|
| | | |
### return value (type)
| name | description | example |
|---|---|---|
| | | |
or
#### example

... WIP