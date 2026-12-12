# Design

## User Stories
1. As a visitor, I can register and log in so that I can use the platform.
2. As a user, I can browse and search communities by name so that I can find ones I care about.
3. As a user, I can view a community's details so that I can decide whether to join.
4. As a user, I can create a community so that I can gather people around a topic.
5. As a user, I can join and leave a community so that I control what I follow.
6. As a member, I can post in a community so that I can share with others.
7. As a member, I can comment on posts so that I can join discussions.
8. As a community moderator, I can remove posts and comments so that the community stays healthy.
9. As an admin, I can remove any community so that I can enforce platform rules.

## Roles
**Platform level**
- `admin`: manages all users and communities.
- `user`: default role; can create and join communities.

**Community level**
- `owner`: created the community; can edit/delete it and manage moderators.
- `moderator`: can remove posts/comments and members.
- `member`: can post, comment, and leave.

## Entities
**User**: id, username, email, passwordHash, role (admin | user), createdAt
**Community**: id, name, description, type (public | private), createdAt
**Membership**: id, userId, communityId, role (owner | moderator | member), joinedAt
**Post**: id, communityId, authorId, title, body, createdAt
**Comment**: id, postId, authorId, body, createdAt

## API
| Method | Path                       | Description                                   | Auth          | Status codes |
|--------|----------------------------|-----------------------------------------------|---------------|--------------|
| GET    | /api/communities           | List communities; optional `?search=` on name | Public        | 200          |
| GET    | /api/communities/:id       | Get one community                             | Public        | 200, 404     |
| POST   | /api/communities           | Create a community                            | User          | 201, 400     |
| POST   | /api/communities/:id/join  | Join a community                              | User          | 200, 404     |
| GET    | /api/communities/:id/posts | List posts in a community                     | Member/public | 200, 404     |
| POST   | /api/communities/:id/posts | Create a post                                 | Member        | 201, 403     |
| POST   | /api/posts/:id/comments    | Comment on a post                             | Member        | 201, 404     |
