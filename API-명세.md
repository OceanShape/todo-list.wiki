# ToDo List API

|기능명|Method|URL|
|:---:|---|---|
|모든 카드 조회|GET|/api/cards|
|카드 생성|POST|/api/cards|
|카드 조회|GET|/api/cards/{id}|
|카드 삭제|DELETE|/api/cards/{id}|
|카드 수정|PATCH|/api/cards/{id}|
|카드 이동|PATCH|​/api​/cards​/move​/{movingCardId}|
|세션 & 카드 조회|GET|​/api​/cards​/section​/{sectionId}|

<details>
<summary> 모든 카드 조회 </summary></br>

## Response Parameters(JSON)

|Name|Type|Description|
|:---:|---|---|
|id|Long|unique identifier|
|author|String|작성자|
|sectionId|Integer|일의 상태값(`Todo`, `In progress`, `Done`)|
|subject|String|제목|
|contents|String|본문|
|createdAt|DateTime|​생성시간|

## 요청 데이터
~~~json
~~~

## 응답 데이터
~~~json
[
  {
    "section": {
      "id": 1,
      "name": "to do"
    },
    "cards": [
      {
        "id": 1,
        "author": "iOS",
        "sectionId": 1,
        "subject": "제목1-1",
        "contents": "본문1-1",
        "createdAt": [2022,4,13,0,41,42]
      }
    ]
  },
  {
    "section": {
      "id": 2,
      "name": "in progress"
    },
    "cards": [
      {
        "id": 2,
        "author": "iOS",
        "sectionId": 2,
        "subject": "제목2-1",
        "contents": "본문2-1",
        "createdAt": [2022,4,13,0,42,55]
      }
    ]
  },
  {
    "section": {
      "id": 3,
      "name": "done"
    },
    "cards": [
      {
        "id": 16,
        "author": "iOS",
        "sectionId": 3,
        "subject": "제목3-1",
        "contents": "본문3-1",
        "createdAt": [2022,4,13,0,43,4]
      }
    ]
  }
]
~~~

</details>

<details>
<summary> 카드 생성 </summary></br>

## Response Parameters(JSON)

|Name|Type|Description|
|:---:|---|---|
|id|Long|unique identifier|
|author|String|제목|
|sectionId|Integer|일의 상태값(`Todo`, `In progress`, `Done`)|
|subject|String|/api/cards/{id}|
|contents|String|/api/cards/{id}|
|createdAt|DateTime|​생성시간|

## 요청 데이터
~~~json
{
  "author": "iOS",
  "contents": "본문1-1",
  "sectionId": 1,
  "subject": "제목1-1"
}
~~~

## 응답 데이터
~~~json
{
  "id": 1,
  "author": "iOS",
  "sectionId": 1,
  "subject": "제목1-1",
  "contents": "본문1-1",
  "createdAt": [2022,4,13,0,43,4,71149000]
}
~~~

</details>

<details>
<summary> 카드 조회 </summary></br>

## Response Parameters(JSON)

|Name|Type|Description|
|:---:|---|---|
|id|Long|unique identifier|
|author|String|작성자|
|sectionId|Integer|일의 상태값(`Todo`, `In progress`, `Done`)|
|subject|String|제목|
|contents|String|본문|
|createdAt|DateTime|​생성시간|

## 요청 데이터
~~~json
{
  "id": 1
}
~~~

## 응답 데이터
~~~json
{
  "id": 1,
  "author": "iOS",
  "sectionId": 1,
  "subject": "제목1-1",
  "contents": "본문1-1",
  "createdAt": [2022,4,13,0,43,4]
}
~~~

</details>

<details>
<summary> 카드 삭제 </summary></br>

## 요청 데이터
~~~json
{
  "id": 1
}
~~~

## 응답 데이터
~~~json
true
~~~

</details>

<details>
<summary> 카드 수정(**수정필요**) </summary></br>

## Response Parameters(JSON)

|Name|Type|Description|
|:---:|---|---|
|id|Long|unique identifier|
|author|String|작성자|
|sectionId|Integer|일의 상태값(`Todo`, `In progress`, `Done`)|
|subject|String|제목|
|contents|String|본문|
|createdAt|DateTime|​생성시간|

## 요청 데이터
~~~json
{
  "author": "iOS",
  "contents": "본문변경1-1",
  "id": 1,
  "sectionId": 1,
  "subject": "제목1-1"
}
~~~

## 응답 데이터
~~~json
{
  "id": 1,
  "author": "iOS",
  "sectionId": 1,
  "subject": "제목1-1",
  "contents": "본문변경1-1",
  "createdAt": [2022,4,13,1,20,25,889066000]
}
~~~

</details>

<details>
<summary> 카드 이동 </summary></br>

## 요청 데이터
~~~json
{
  "sectionId": sectionId,
  "targetCardId": id
}
~~~

## 응답 데이터
~~~json
true
~~~

</details>

<details>
<summary> 세션 & 카드 조회 </summary></br>

## 요청 데이터
~~~json
~~~

## 응답 데이터
~~~json
{
  "section": {
    "id": 2,
    "name": "in progress"
  },
  "cards": [
    {
      "id": 3,
      "author": "iOS",
      "sectionId": 2,
      "subject": "제목1-1",
      "contents": "본문변경1-1",
      "createdAt": [2022,4,13,0,41,42]
    },
    {
      "id": 2,
      "author": "iOS",
      "sectionId": 2,
      "subject": "제목2-1",
      "contents": "본문2-1",
      "createdAt": [2022,4,13,0,42,55]
    }
  ]
}
~~~

</details>


