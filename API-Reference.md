# Provided URLs
## Summary
* GET /dashboard
* POST /dashboard
* GET /hosts/status/all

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

## GET /hosts/status/all
전체적인 호스트 정보 반환  
'전체 호스트 상태' 위젯이 사용
### parameter
### return value (json)
#### example
    {
      "all": 100,
      "up": "75",
      "warning": 15,
      "critical": 8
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