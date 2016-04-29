# Provided URLs
## Summary
* GET /dashboard
* POST /dashboard
* GET /hosts/status/now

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

## GET /hosts/status/now
전체적인 호스트 정보 반환 
### parameter
| name | description | example |
|---|---|---|
| host_group_id | 호스트 그룹 아이디 | `189` |
### return value
#### example
    {
      "189"
    }

## Method URL
brief
### parameter
| name | description | example |
|---|---|---|
| | | |
### return value (type)
#### example

... WIP