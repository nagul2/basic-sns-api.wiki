# ERD

- https://dbdiagram.io/d/newsfeed-67f346f84f7afba1848f77a0

![newsfeed (2)](https://github.com/user-attachments/assets/89f408c2-9705-456e-9a56-ee51abe9396e)

```
// TODO: 자동 생성 integer어ㅘ username 중 어떤 걸 기본키로 할지 정해야 함
// 회원
Table users {
  id bigint [primary key]
  email varchar [not null, unique]
  username varchar [not null]
  password varchar [not null]
  birthday datetime
  mbti enum

  is_deleted boolean [default: false]
  created_at timestamp [default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 게시물
Table posts {
  id bigint [primary key]
  created_by integer
  modified_by integer
  
  content varchar
  like_cnt integer

  is_deleted boolean [default: false]
  created_at timestamp [default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 댓글
Table comments {
  id bigint [primary key]
  created_by integer
  modified_by integer

  post_id integer
  content varchar [not null]
  like_cnt integer

  is_deleted boolean [default: false]
  created_at timestamp [default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 친구 관계
Table friends {
  id bigint [primary key]
  from_user_id integer    // 친구 요청을 받은 사람
  to_user_id ingeger      // 친구 요청을 보낸 사람

  status enum // 친구 요청 받았는지 여부

  created_at timestamp [default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 팔로워 - 팔로잉 관계
Table follows {
  id bigint [primary key]
  follower_id integer
  following_id integer

  created_at timestamp [default: `now()`]
}

Table likes {
  id bigint [primary key]
  created_by integer

  like_type enum [note: "LikeType enum을 통해 해당 좋아요가 게시글인지 댓글인지를 구분"]
  like_type_id bigint [note: "게시물 또는 댓글의 ID 저장"]

  created_at timestamp [default: `now()`]
}

// 게시물 - 회원
Ref: posts.created_by > users.id
Ref: posts.modified_by > users.id

// 댓글 - 게시물, 회원
Ref: comments.post_id > posts.id
Ref: comments.created_by > users.id
Ref: comments.modified_by > users.id

// 친구 관계 - 회원
Ref: friends.from_user_id > users.id
Ref: friends.to_user_id > users.id

// 팔로우 - 회원
Ref: follows.follower_id > users.id
Ref: follows.following_id > users.id

// 좋아요 - 회원, 게시물, 댓글
Ref: likes.created_
by > users.id
Ref: likes.like_type_id > posts.id
Ref: likes.like_type_id > comments.id
```