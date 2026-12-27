# Ask System

호텔 사이트에 넣을 문의 게시판을 만들어 본 Spring Boot 프로젝트입니다(2023년 1월).

`Java 17` `Spring Boot 2.7` `MyBatis` `Thymeleaf` `MySQL`

```mermaid
flowchart LR
    L[문의 목록] -->|글쓰기| W[문의 작성]
    W -->|등록| L
    L -->|선택| D[문의 상세]
    D -->|수정 · 삭제| L
```

| 메서드 | 경로 | 기능 |
|---|---|---|
| `GET` | `/openAskList.do` | 목록 |
| `GET` | `/openAskWrite.do` | 작성 화면 |
| `POST` | `/insertAsk.do` | 등록 |
| `GET` | `/openAskDetail.do` | 상세 |
| `POST` | `/updateAsk.do` | 수정 |
| `POST` | `/deleteAsk.do` | 삭제 |

코드는 [`AskProject`](AskProject)에 있습니다. 이 게시판은 [Hotel_Stie_Project](https://github.com/SoyunJu/Hotel_Stie_Project)의 문의 기능으로 이어졌습니다.
