## Http Method
- C : Insert(Post)
- R : Select(Get)
- U : Update(Put)
- D : Delete(Delete)

## API URL
- 공통 : 마지막 id 컬럼이 없을 경우에는, 상위 resource 의 정보가 list 형태로 조회됨.
- User : /api/v1/user/{user_id}
- UserHero : /api/v1/user/{user_id}/hero/{hero_id}
- UserSquad : /api/v1/user/{user_id}/squad/{hero_id}
- Match : /api/v1/match/{match_id}


## Flow 
- Create User 
- Create Hero
- Create Squad 
- Select User ( hero, squad 가 셋팅되어있으면, 해당 정보가 맵핑되어 함께 조회됨)
...
- Create Match

## Postman
- http request tools by desktop application
- Sharing Easy, project rest-api
- Import / Export : 
