```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bailey123@gmail.com",
        songs_id: [1, 3],
        albums_id: [4, 5],
        artists_id: [7, 8],
        playlists_id: [10, 11]
      },
      2: {
        id: 2,
        email: "teddy321@gmail.com",
        songs_id: [1, 2],
        albums_id: [4, 6],
        artists_id: [7, 9],
        playlists_id: [10, 12]
      },
      3: {
        id: 3,
        email: "huey21@gmail.com",
        songs_id: [2, 3],
        albums_id: [5, 6],
        artists_id: [8, 9],
        playlists_id: [11, 12]
      }
    },
    playlists: {
      10: {
        id: 10,
        name: "study",
        songs_id: [1, 2],
        users_id: [2, 3]
      },
      11: {
        id: 11,
        name: "Workout",
        songs_id: [2, 3],
        users_id: [1, 3]
      },
      12: {
        id: 12,
        name: "Commute",
        songs_id: [1, 3],
        users_id: [1, 2]
      }
    },
    songs: {
      1: {
        id: 1,
        title: "Thugz Mansion",
        year: 2002,
        genre: "Acoustic hip-hop"
        artists_id [7],
        album_id: [4],
        user_id: [1,2],
        playlist_id: [11,12]
      },
      2: {
        id: 2,
        title: "When I'm Gone",
        year: 2005,
        genre: "Hip-hop"
        artists_id [8],
        album_id: [5],
        user_id: [1,3],
        playlist_id: [10,12]
      },
      3: {
        id: 3,
        title: "Kryptonite",
        year: 2000,
        genre: "Post-grunge"
        artists_id [9],
        album_id: [6],
        user_id: [2,3],
        playlist_id: [10,11]
      }
    }

  },
  ui: {
    loading: true/false,
    private: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    playlist_name: ["Playlist name cannot be blank"],
  },
  session: { current_user_id: 1 }
} ```

-----------------------------------------------------------------------------
Ask about joins tables
-----------------------
need Artists/ Albums
Tupac(id:7) / Better Dayz(id:4)
Eminem(id:8) / Curtain Call: The Hits(id: 5)
3 Doors Down(id:9) / The Better Life(id:6)