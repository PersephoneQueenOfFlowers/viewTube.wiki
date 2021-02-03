```js{
 entities: {
    videos: {
      1: {
        id: 1,
        title: 'Sam Rivers: Beatrice',
        url: 'https://www.youtube.com/watch?v=HxMIiTW59Co&list=RDHxMIiTW59Co&start_radio=1',
        author_id: 34
      },
      2: {
        id: 2,
        title: 'Miles Davis Quartet: On Green Dolphin Street',
        url: 'https://www.youtube.com/watch?v=fsJ3JjpZyoA&list=RDHxMIiTW59Co&index=2',
        author_id: 35
      },
      3: {
        id: 3,
        title: 'John Coltrane: Giant Steps',
        url: 'https://www.youtube.com/watch?v=xGVdAlxlp18&list=RDHxMIiTW59Co&index=5',
        author_id: 36
      }
    },
    users: {
      34: {
        id: 34,
        username: 'Billy-Joe Jones'
      },
      35: {
        id: 35,
        username: 'Samuel Morris'
      },
      36: {
        id: 36,
        username: 'George DelJonglo'
      }
    },
    comments: {
      44: {
        id: 44,
        author_id: 34,
        video_id: 1,
        body: 'this video is too cool.'
      },
      45: {
        id: 45,
        author_id: 35,
        video_id: 2,
        body: 'this video is kinda ok.'
      },
      46: {
        id: 46,
        author_id: 36,
        video_id: 3,
        body: 'this video is not at all the typical mediocre type.'
      }
    },
    likes: {
      54: {
        id: 54,
        liker_id: 34,
        video_id: 1
      },
      55: {
        id: 55,
        liker_id: 35,
        video_id: 2
      },
      54: {
        id: 54,
        liker_id: 36,
        video_id: 3
      }
    }
  },
  ui: {
    loading: true/false, 
    modal: true/false
  },
  errors: {
    login: ["incorrect username / password combination"],
    videoForm: ["Video url and body cannot be blank"]
  },
  session: {
    currentUserId: 35
  }
}
```