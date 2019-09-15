# 기본 개념
## 1. MongoDB
- JS문법 사용하는 DB
- 다른 DB와는 다르게 SQL 언어 사용하지 않는다(NoSQL, Not only SQL) => SQL 새로 공부할 필요 X
- 스키마가 없다(없어도 된다) => 형식에 구애받지 않고 자유롭게 데이터 넣을 수 있음 => 즉, 같은 Collection 안에 있을지라도 다른 스키마 갖고 있을 수 있음
> cf. JSON : JavaScript Object Notation. 여러 객체지향 언어에서 key와 value를 가진 객체를 표현하는 표기법.
> * 만약 줄바꿈(개행)이나 쌍따옴표, 슬래시 등의 표기가 필요한 경우 이스케이프 문법을 지원합니다. (ex. "여기서\n띄어쓰기")

## 2. 스키마 
- 데이터의 구조 (=SQL의 테이블)
- db의 구조, 데이터의 종류와 관계, 제약조건에 대한 명세를 기술한 것
- 자주 변경되지 않음

## 3. Document
- RDMS의 레코드와 비슷한 개념 (RDMS : 관계형 db 관리 시스템)
- Document의 데이터 구조 : 한개 이상의 key-value 쌍으로 이루어져 있음
- Document는 동적(Dynamic)의 스키마를 가지고 있음 => *즉, 같은 Collection안에 있는 Document들끼리 다른 스키마를 갖고 있을 수 있다* => **서로 다른 Key들을 가지고 있을 수 있다!**
```javascript
//MongoDB 샘플 Document
{
    "_id": ObjectId("5099803df3f4948bd2f98391"),
    "username": "velopert",
    "name": { first: "M.J.", last: "Kim" }
}
```
## 4. Collection
- MongoDB Document의 그룹
- Collection 내부에 Document들 있음
- RDMS와 달리 스키마를 따로 갖고 있지 않음 => "동적 스키마"
- RDMS의 테이블과 비슷한 개념
- **콜렉션 이름 : 소문자로 시작 & 뒤에 s를 붙인다. (ex. Place(X), place(X), places(O))**
> 왜냐면 document들의 집합이 collection이므로... / 예를들어, 개발할 때 객체이름(document)을 place라고 하면 collection이름은 자동으로 places라고 정해짐

## 5. Database 
- Collection들의 물리적인 컨테이너
- 각 DB는 여러파일들로 저장됨

![](https://velopert.com/wp-content/uploads/2016/02/ffff.png)
***

# 생성, 제거 명령어

## 1-1. Database 생성 : _`use`_
```javascript
> use mongodb_tutorial
switched to db mongodb_tutorial
```
- _`db`_ : 현재 사용중인 데이터베이스 확인
- _`show dbs`_ : 내가 만든 데이터베이스 리스트들 확인. 최소 한개 이상의 Document 추가해야 보임
```javascript
//document 추가. book은 Collection.
> db.book.insert({"name": "MongoDB Tutorial", "author": "velopert"}); 
```

## 1-2. Database 제거 : _`db.dropDatabase()`_
- 이 명령어 사용하기 전, _`use DB이름`_ 으로 삭제하고자 하는 db 선택해줘야함
```javascript
//db 선택
> use mongodb_tutorial
switched to db mongodb_tutorial

//db 제거
> db.dropDatabase();
{ "dropped" : "mongodb_tutorial", "ok" : 1 }
```

## 2-1. Collection 생성 : _`db.createCollection(name, [options])`_
- _name_ : 생성하려는 컬렉션 이름
- _option_ : document 타입으로 구성된 해당 컬렉션의 설정값
- _`show collections`_ : 내가 만든 collection 리스트 확인

## 2-2. Collection 제거 : _`db.COLLECTION_NAME.drop()`_
- db 제거와 마찬가지로, 사용할(제거할) db _`use`_ 를 통해 선택
```javascript
// 'test'라는 db의 'people'이라는 collection 제거
> use test
switched to db test

> show collections
articles
books
people

> db.people.drop()
true

> show collections
articles
books
```
## 3-1. Document 추가 : _`db.COLLECTION_NAME.insert(document)`_
- _`insert()`_ 메소드(명령어) 사용하기 전, 데이터를 추가 할 db 먼저 선택해줘야함
- 배열 형식을 이용해서 여러 document들 동시에 추가 가능
```javascript
//한 개의 document를 book이라는 collection에 추가
> db.books.insert({"name": "NodeJS Guide", "author": "Velopert"})
WriteResult({ "nInserted" : 1 })
```
```javascript
//두 개의 document를 book이라는 collection에 추가
> db.books.insert([
... {"name": "Book1", "author": "Velopert"},
... {"name": "Book2", "author": "Velopert"}
... ]);
```
- _`db.COLLECTION_NAME.find()`_ : collection의 document들 리스트 확인

## 3-2. Document 제거 : _`db.COLLECTION_NAME.remove(criteria, justOne)`_
- remove()는 두가지 매개변수ㅇ
- _criteria_ : 삭제할 데이터의 기준 값. (document 타입)
- _justOne_ : 선택적 매개변수. 이 값이 true면 1개의 document만 제거. 이 매개변수 생략시 기본값은 false로서, criteria에 해당되는 모든 다큐먼트 제거! (boolean 타입)

```javascript
//book이라는 collection에서 "name"이 "Book1"인 document 제거
> db.books.find({"name": "Book1"})
{ "_id" : ObjectId("56c097f94d6b67aafdeb88ac"), "name" : "Book1", "author" : "Velopert" }

> db.books.remove({"name": "Book1"})
WriteResult({ "nRemoved" : 1 })

> db.books.find()
{ "_id" : ObjectId("56c08f3a4d6b67aafdeb88a3"), "name" : "MongoDB Guide", "author" : "Velopert" }
{ "_id" : ObjectId("56c08f474d6b67aafdeb88a4"), "name" : "NodeJS Guide", "author" : "Velopert" }
{ "_id" : ObjectId("56c097f94d6b67aafdeb88ad"), "name" : "Book2", "author" : "Velopert" }
 ```
> document 제거하다가 실수하지 않으려면, `find()`를 늘 먼저 해서 **확인**하는 습관!!

***
# Index
- "_id" 는 직접 작성하는 key가 아님. document를 작성하고 저장하면 자동으로 생성됨