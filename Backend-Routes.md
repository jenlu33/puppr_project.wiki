## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### **`users`**
* `GET /api/users` - returns the user information of displayed photo
* `POST /api/users` - sign up user

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`photos`**
* `GET /api/photos` - returns relevant photos
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - uploads a photo
* `PATCH /api/photos/:id` - change photo to different photo
* `DELETE /api/photos/:id` - removes photo

### **`albums`**
* `GET /api/albums` - returns relevant albums
* `GET /api/albums/:id` - returns album
* `POST /api/albums` - creates an album
* `PATCH /api/albums/:id` - edits album
* `DELETE /api/albums/:id` - removes album

### **`comments`**
* `GET /api/comments` - returns relevant comments
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edits comment
* `DELETE /api/comments/:id` - removes comment

### **`tags`**
* `POST /api/tags` - creates a tag
* `PATCH /api/tags/:id` - edits a tag
* `DELETE /api/tags/:id` - deletes a tag
