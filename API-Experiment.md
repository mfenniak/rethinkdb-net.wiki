Test test test.

Test test test.

Test test test.

Request:

<div class="http">
```http
POST /api/v1/users HTTP/1.1
Host: apislice.com
Content-Type: application/json

{
  "email_address": "jimbob@example.com",
  "password": "correct horse battery staple"
}
```
</div>

Response:

<div class="http">
```http
HTTP/1.0 201 Created
X-Bootstrap-APIKey: 58aacc51-585b-4e20-ab0c-1f88c34ee06b
Location: https://apislice.com/api/v1/users/3560526f-fb14-4169-ade4-67910aafd905
```
</div>
