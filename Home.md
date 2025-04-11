# ERD

- https://dbdiagram.io/d/

![newsfeed (4)](https://github.com/user-attachments/assets/97621166-947b-4ba9-84dd-b460d8bcb945)
newsfeed-67f346f84f7afba1848f77a0

```
// 회원
Table users {
  id bigint [primary key]
  email varchar [not null, unique]
  username varchar [not null]
  password varchar [not null]
  birth date
  mbti enum

  is_deleted boolean [not null, default: false]
  created_at timestamp [not null, default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 게시물
Table posts {
  id bigint [primary key]
  
  content varchar [not null]

  is_deleted boolean [not null, default: false]
  
  created_by bigint [not null]
  modified_by bigint
  
  created_at timestamp [not null, default: `now()`]
  modified_at timestamp [default: `now()`]

  indexes {
    created_at
  }
}

// 댓글
Table comments {
  id bigint [primary key]
  post_id bigint [not null]

  content varchar [not null]

  is_deleted boolean [not null, default: false]
  
  created_by bigint [not null]
  modified_by bigint
  
  created_at timestamp [not null, default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 친구 관계
Table friends {
  id bigint [primary key]

  from_user_id bigint [not null, note: "친구 요청을 보낸 회원"]
  to_user_id bigint [not null, note: "친구 요청을 받는 회원"]

  status enum [not null, note: "친구 등록 수락, 대기 중 등 상태값"]

  created_at timestamp [not null, default: `now()`]
  modified_at timestamp [default: `now()`]
}

// 팔로워 - 팔로잉 관계
Table follows {
  id bigint [primary key]

  follower_id bigint [not null]
  following_id bigint [not null]

  created_at timestamp [not null, default: `now()`]

  indexes {
    (follower_id, following_id) [unique]
  }
}

Table likes {
  id bigint [primary key]

  like_type enum [not null, note: "LikeType enum을 통해 해당 좋아요가 게시글인지 댓글인지를 구분"]
  like_type_id bigint [not null, note: "게시물 또는 댓글의 ID 저장"]

  created_by bigint [not null]
  created_at timestamp [not null, default: `now()`]

  indexes {
    (like_type, like_type_id, created_by) [unique]
  }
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
Ref: likes.created_by > users.id
```