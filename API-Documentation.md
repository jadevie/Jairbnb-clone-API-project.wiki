## User sessions

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Log in a user: <code>POST /api/session</code></summary><br>

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
    "email": "john.smith@gmail.com"
    "password": "secret password"
}
```

  ---

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "display_name": "John",
  "first_name": "John"
  "last_name": "Smith"
  "username": "JohnyS"
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

<details>
<summary>Errors</summary><br>
Invalid Credentials

```javascript
Status: 401,
Content-Type: "application/json",
Body:
{
  "message": "Invalid credentials",
  "statusCode": 401
}
```

Body validation errors

```javascript
Status: 400,
Content-type: "application/json",
Body:
{
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "credential": "Email is required",
    "password": "Password is required"
  }
}
```
</details>

</details>


<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get the current user: <code>GET /api/session</code></summary><br>

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "username": "JohnS",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Log out the current user: <code>DELETE /api/session</code></summary><br>

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

</details>

<br>

## Users


<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Sign up a user: <code>POST /api/users</code></summary><br>

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "first_name": "John"
  "last_name": "London"
  "username": "JohnyS"
  "email": "john.smith@gmail.com",
  "birthdate": 01/01/1990
  "gender": "Male"
  "profile_picture_url": "john.png"
}
```

  ---

Response:

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "username": "JohnS",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

  <details>
<summary>Errors</summary><br>
User already exists with the specified email or username

```javascript
Status: 403,
Content-Type: "application/json",
Body:
{
  "message": "User already exists",
  "statusCode": 403,
  "errors": {
    "email": "User with that email already exists",
    "username": "Username is already exists"
  }
}
```

Body validation errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "email": "Invalid email",
    "username": "username is required",
  }
}
```
</details>

</details>

<br>

## Posts

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create a post: <code>POST /api/posts</code></summary><br>
The user must be logged in to post.

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "body": "Today is a nice day for a walk."
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "user_id": 1,
  "body": "Today is a nice day for a walk."
}
```

<details>
<summary>Errors</summary><br>

Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "body": "Body is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You have to log in to post"
    }
}
```
</details>
</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get a post: <code>GET /api/posts/:post_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
    {
        "id": 1,
        "user_id": 1,
        "body": "Today is a nice day for a walk."
    }
}
```
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">UPDATE: Update a post: <code>PUT /api/posts/:post_id</code></summary><br>

The user must be logged in to update post.

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
   "body": "Today is a warm day."
}
```

---

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "user_id": 1,
  "body": "Today is a nice day for a walk."
}
```

<details>
<summary>Errors</summary><br>
Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "body": "Body is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You have to log in to update post"
    }
}
```
</details>
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a post: <code>DELETE /api/posts/:post_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

<details>
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You're not authorized to delete this post"
    }
}
```

```javascript
Status: 404,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "Post couldn't be found"
    }
}
```

</details>
</details>
---

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get all posts: <code>GET /api/posts</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "body": "Today is a nice day for a walk."
    },
    {
      "id": 1,
      "user_id": 2,
      "body": "Bumped into Santa today!"
    },
]
```

</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get posts by current user: <code>GET /api/posts/current</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "body": "Today is a nice day for a walk."
    },
    {
      "id": 2,
      "user_id": 1,
      "body": "I feel excited for my next journey!"
    },
]
```
</details>
<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get posts by post_id: <code>GET /api/posts/:post_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "body": "Today is a nice day for a walk."
    }
]
```

</details>

<br>

## Post images

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create an image for a post: <code>POST /api/posts/:post_id/images</code></summary><br>
The user must be logged in to add image.

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
    "post_id": 1,
    "image_url": "tree3.png",
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "post_id": 1,
  "image_url": "tree3.png",
}
```

<details>
<summary>Errors</summary><br>
Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "image_url": "url is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You have to log in to add images"
    }
}
```
</details>
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get images of a post: <code>GET /api/posts/:post_id/images</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "post_id": 1,
      "url": "tree.png"
    },
    {
      "id": 2,
      "post_id": 1,
      "url": "tree2.png"
    },
]
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a post's image: <code>DELETE /api/post_images/:post_image_id</code></summary><br>
The user must be logged in to delete image.

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

<details>
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You're not authorize to delete this image"
    }
}
```

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "Image couldn't be found"
    }
}
```
</details>
</details>

<br>


## Comments

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Leave a comment: <code>POST /api/posts/:post_id/comment</code></summary><br>
The user must be logged in to leave comment.

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "comment": "I agreed with you. Let's go for a walk!"
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 3,
  "post_id": 1,
  "comment": "I agreed with you. Let's go for a walk!"
}
```

<details>
<summary>Errors</summary><br>
Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "comment": "Comment is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You have to log in to leave a comment on this post"
    }
}
```
</details>
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">UPDATE: Edit a comment: <code>PUT /api/comments/:comment_id</code></summary><br>
The user must be logged in and owned the comment in order to edit it.

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "comment": "I agreed with you. Let's go for a walk!"
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 3,
  "post_id": 1,
  "comment": "I agreed with you. Let's go for a walk!"
}
```

<details>
<summary>Errors</summary><br>
Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "comment": "Comment is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You have to log in to leave a comment on this post"
    }
}
```

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You're not authorized to edit this comment"
    }
}
```

```javascript
Status: 404,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "Comment couldn't be found"
    }
}
```
</details>
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a comment: <code>DELETE /api/comments/:comment_id</code></summary><br>
The user must be logged in and owned the comment in order to to delete it.

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

<details>
<summary>Errors</summary><br>
Authentication errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "You're not authorize to delete this comment"
    }
}
```

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "Comment couldn't be found"
    }
}
```
</details>
</details>

---

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get comments by post_id: <code>GET /api/posts/:post_id/comments</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "post_id": 1,
      "body": "Yes. I love this season."
    },
    {
      "id": 2,
      "user_id": 2,
      "post_id": 1,
      "body": "Totally true!"
    },
]
```
</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get comments by user_id: <code>GET /api/posts/:post_id/comments</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "post_id": 1,
      "body": "Yes. I love this season."
    },
    {
      "id": 2,
      "user_id": 1,
      "post_id": 2,
      "body": "Isn't it so cool?"
    },
]
```
</details>
