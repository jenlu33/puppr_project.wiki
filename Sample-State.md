```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'potato4lyfe',
        email: 'pot8o@gmail.com'
      },
      2: {
        id: 2,
        username: 'battlecat',
        email: 'battlecats@gmail.com'
      }
    }

    albums: {
      1: {
        id: 1,
        user_id: 2,
        name: 'Summer Vacation 2020'
      }
    }

    photos: {
      1: {
        id: 1,
        user_id: 2,
        title: 'Yosemite!',
        caption: 'Funtimes w frands'
      },
      2: {
        id: 2,
        user_id: 2,
        title: 'Yosemite some more',
        caption: 'I am smol person staring at big rock'
      }
    }

    comments: {
      1: {
        id: 1,
        user_id: 1,
        photo_id: 1,
        body: 'I wonder if potato could visit Yosemite'
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ['Incorrect login information'],
    createAlbum: ['Name cannot be blank']
  },
  session: {currentUserId: 1}
}