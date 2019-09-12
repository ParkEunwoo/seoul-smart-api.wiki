GraphQL
===
클라이언트와 서버가 데이터를 주고 받는 새로운 방법이다. 기존 방법은 서버에서 어떤 데이터를 제공할지 정해서 여러가지 url로 요청이 들어오면 각 url 별로 데이터를 응답해주었다. 여기서 두가지 문제점이 발생하는데 데이터의 성격이 다를경우 여러개의 url로 여러번 요청을 해야했고, 응답받은 데이터는 불필요한 정보까지 받아야했다. 

>x) 개설된 활동 목록보기
    필요한 정보 : 활동 목록들, 서울시에서 제공하는 프로그램
    2번의 요청이 필요
    응답받은 정보 : 활동 목록의 전체, 서울시에서 제공하는 프로그램의 전체
    목록에서는 디테일한 정보들이 필요없지만 전부 응답

**graphql은 한번의 요청으로 원하는 정보만을 얻어낼 수 있는 장점이 있다.**

클라이언트
---

클라이언트는 요청할 때 필요한 정보들을 골라서 요청할 수 있다. 이 때 사용되는 언어가 graphql이다.  

user 정보에서 name과 activity에서 title과 type을 가져오고 싶을 때
### field
```
{
    user {
        name
    }
    activity {
        title
        type
    }
}
```

```json
{
    "data": {
        "user": {
            "name": "박은우"
        },
        "activity": {
            "title": "그래프큐엘 스터디",
            "type": "스터디"
        }
    }
}
```

query를 보낼 때 인자를 전달할 수 있다.

```
{
    user(name:"박은우") {
        name
        activityLog {
            title
        }
    }
}
```
```json
{
    "data": {
        "user": {
            "name": "박은우",
            "activityLog": [
                {
                    "title": "그래프큐엘 스터디"
                },
                {
                    "title": "몽고디비 스터디"
                }
            ]
        }
    }
}
```
### Query
특정 query를 함수로 만들 수 있다.
```
query Login($token: "afdfqfw") {
    user(token: $token) {
        id
        name
        achievement
        activityLog {
            title
        }
    }
}
```
```json
{
    "data": {
        "user": {
            "id": "ejfijsifnon20",
            "name": "박은우",
            "achievement": 20,
            "activityLog": [
                {
                    "title": "그래프큐엘 스터디"
                },
                {
                    "title": "몽고디비 스터디"
                }
            ]
        }
    }
}
```
### Mutation
값을 전달해서 저장할 수 있다.
```
mutation Signup($token: "dfasklfd", $name: "박은우") {
    createUser(token: $token, name: $name) {
        name
    }
}
```

서버
---
그래프 큐엘을 서버에서 작동하게 하기 위해 express 서버를 이용했다.

```javascript=
import express from 'express';
import graphqlHTTP from 'express-graphql';

const app = express();

app.use('/graphql', graphqlHTTP({
  schema,
  rootValue,
  graphiql: true,
}));

app.listen(3000);
```
해당 서버주소의 3000번 포트에 /graphql이라는 곳으로 요청이 들어오면 graphql이 실행된다. 이를 위해서 2가지가 필요한데 **schema**와 **resolver(rootValue)** 이다.

### schema
```javascript=
import { buildSchema } from 'graphql';

export default buildSchema(`
    type Query {
        Users: [User]
        User(token: String): User
        }

    type User { 
        name: String!
        token: String!
        achievement: Int
        activityLog: [String]
        }

    type Mutation {
        createUser(name: String!, token: String!): User
    }
`);

```
스키마는 각각의 타입을 정의해 둔 것인데 스키마에는 query의 타입이 필수로 존재해야한다. 위의 경우 users와 token이라는 매개변수가 포함된 user 두가지 쿼리가 존재한다. 각각은 User의 배열과 User를 리턴하도록 타입을 정의해두었다. 밑에 User가 무엇인지도 타입을 정의해주어야한다. 뿐만아니라 mutation도 정의를 해줄 수 있다. *type옆에 !는 필수요소라는 의미*

### resolver
resolver는 클라이언트에서 실제로 요청이 들어왔을 때 어떻게 처리할지를 정하는 곳이다.
```javascript=
import User from '../model/user';

async function createUser({ name, token }) {
  const result = await User.create({ name, token });
  return result;
}

const rootValue = {
  createUser,
};

export default rootValue;
```
createUser라는 요청이 들어왔을 때 createUser라는 함수를 실행하도록 했다. 반드시 스키마에 정의한대로 name과 token을 String으로 입력받아야하고 User를 반환해야한다.