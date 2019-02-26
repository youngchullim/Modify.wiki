```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bailey123@gmail.com",
        songIds: [1, 3],
        albumIds: [4, 5],
        artistIds: [7, 8],
        playlistIds: [10, 11]
      },
      2: {
        id: 2,
        email: "teddy321@gmail.com",
        songIds: [1, 2],
        albumIds: [4, 6],
        artistIds: [7, 9],
        playlistIds: [10, 12]
      },
      3: {
        id: 3,
        email: "huey21@gmail.com",
        songIds: [2, 3],
        albumIds: [5, 6],
        artistIds: [8, 9],
        playlistIds: [11, 12]
      }
    },
    playlists: {
      10: {
        id: 10,
        name: "study",
        songIds: [1, 2],
        userIds: [2, 3]
      },
      11: {
        id: 11,
        name: "Workout",
        songs_id: [2, 3],
        userIds: [1, 3]
      },
      12: {
        id: 12,
        name: "Commute",
        songIds: [1, 3],
        userIds: [1, 2]
      }
    },
    songs: {
      1: {
        id: 1,
        title: "Thugz Mansion",
        year: 2002,
        genre: "Acoustic hip-hop"
        artistIds: [7],
        albumIds: [4],
        userIds: [1,2],
        playlistIds: [11,12]
      },
      2: {
        id: 2,
        title: "When I'm Gone",
        year: 2005,
        genre: "Hip-hop"
        artistIds: [8],
        albumIds: [5],
        userIds: [1,3],
        playlistIds: [10,12]
      },
      3: {
        id: 3,
        title: "Kryptonite",
        year: 2000,
        genre: "Post-grunge"
        artistIds: [9],
        albumIds: [6],
        userIds: [2,3],
        playlistIds: [10,11]
      }
    },
    artists: {
      7: {
        id: 7,
        name: "Tupac",
        biography: "2Pac became the unlikely martyr of gangsta rap, and a tragic symbol of the toll its lifestyle exacted on urban black America. At the outset of his career, it didn't appear that he would emerge as one of the definitive rappers of the '90s -- he started out as a second-string rapper and dancer for Digital Underground, joining only after they had already landed their biggest hit. But in 1991, he delivered an acclaimed debut album, 2Pacalypse Now, and quickly followed with a star-making performance in the urban drama Juice. Over the course of one year, his profile rose substantially, based as much on his run-ins with the law as his music. By 1994, 2Pac rivaled Snoop Dogg as the most controversial figure in rap, spending as much time in prison as he did in the recording studio. His burgeoning outlaw mythology helped his 1995 album Me Against the World enter the charts at number one, and it also opened him up to charges of exploitation. Yet, as the single "Dear Mama" illustrated, he was capable of sensitivity as well as violence. Signing with Death Row Records in late 1995, 2Pac released the double-album All Eyez on Me in the spring of 1996, and the record, as well as its hit single "California Love," confirmed his superstar status. Unfortunately, the gangsta lifestyle he captured in his music soon overtook his own life. While his celebrity was at its peak, he publicly fought with his rival, the Notorious B.I.G., and there were tensions brewing at Death Row. Even with such conflicts, however, 2Pac's drive-by shooting in September 1996 came as an unexpected shock. On September 13, six days after the shooting, 2Pac passed away, leaving behind a legacy that was based as much on his lifestyle as it was his music.",
        songIds: [1],
        albumIds: [4],
        userIds: [1,2],
        playlistIds: [11,12]
      },
      8: {
        id: 8,
        name: "Eminem",
        biography: "To call Eminem hip-hop's Elvis is correct to a degree, but it's largely inaccurate. Certainly, Eminem was the first white rapper since the Beastie Boys to garner both sales and critical respect, but his impact exceeded this confining distinction. On sheer verbal skills, Eminem was one of the greatest MCs of his generation -- rapid, fluid, dexterous, and unpredictable, as capable of pulling off long-form narratives as he was delivering a withering aside -- and thanks to his mentor Dr. Dre, he had music to match: thick, muscular loops that evoked the terror and paranoia Em's music conjured. And, to be certain, a great deal of the controversy Eminem courted -- and during the turn of the millennium, there was no greater pop cultural bogeyman than Marshall Mathers -- came through in how his violent fantasias, often directed at his mother or his wife, intertwined with flights of absurdity that appealed to listeners too young to absorb the psychodramas Eminem explored on his hit albums, The Slim Shady LP and The Marshall Mathers LP. With hits "My Name Is" and "The Real Slim Shady," he ruled the airwaves, but it wasn't long before some detractors acknowledged his depth, helped in part by singles like the mournful "Stan," written from the perspective of an obsessed fan. Eminem capitalized on this forward momentum by crossing over onto the big screen with 8 Mile, earning acclaim for his performance and an Oscar for the film's anthem "Lose Yourself," but a number of demons led him to shut down for the second half of the decade, an absence that proved life was indeed empty without Em, before he returned in 2009 with Relapse.",
        songIds: [2],
        albumIds: [5],
        userIds: [1,3],
        playlistIds: [10,12]
      },
      9: {
        id: 9,
        name: "3 Doors Down",
        biography: "A subsidiary of Universal, Republic Records signed the musicians and issued their major-label debut, The Better Life, in early 2000.

The Better Life became one of the biggest-selling albums of 2000, going platinum four times during its first year of release and spawning several singles. The band furthered its success with 2002's Away from the Sun, which debuted at number eight on the Billboard Top 200 and, like its predecessor, climbed to multi-platinum status. 3 Doors Down toured steadily throughout 2003 and 2004 in support of Away from the Sun, and issued the live EP Another 700 Miles in November 2003 as a holdover between studio efforts. The group returned with a heavier album, Seventeen Days, in early 2005. It debuted at number one on the Billboard 200 and went platinum in its first week of release. A self-titled album, which followed in May 2008, repeated its predecessor's success when it too debuted at the top of the Billboard 200.",
        songIds: [3],
        albumIds: [6],
        userIds: [2,3],
        playlistIds: [10,11]
      }
    },
    albums: {
      4: {
        id: 4,
        title: "Better Dayz",
        year: 2002,
        artistIds: [7],
        songIds: [1]
        userIds: [1,2],
        playlistIds: [11,12]
      },
      5: {
        id: 5,
        title: "Curtain Call: The Hits",
        year: 2005,
        artistIds: [8],
        songIds: [2],
        userIds: [1,3],
        playlistIds: [10,12]
      },
      6: {
        id: 6,
        title: "The Better Life",
        year: 2000,
        artistIds: [9],
        songIds: [3],
        userIds: [2,3],
        playlistIds: [10,11]
      }
    }
  },
  ui: {
    loading: true/false,
    private: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    playlistName: ["Playlist name cannot be blank"],
  },
  session: { current_user_id: 1 }
} ```

-----------------------------------------------------------------------------
Ask about joins tables
--------------------------
Do I need playlistIds for Artists and Albums???