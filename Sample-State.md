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
        biography: "2Pac became the unlikely martyr of gangsta rap, and a tragic symbol of the toll its lifestyle exacted on urban black America. At the outset of his career, it didn't appear that he would emerge as one of the definitive rappers of the '90s -- he started out as a second-string rapper and dancer for Digital Underground, joining only after they had already landed their biggest hit. But in 1991, he delivered an acclaimed debut album, 2Pacalypse Now, and quickly followed with a star-making performance in the urban drama Juice. Over the course of one year, his profile rose substantially, based as much on his run-ins with the law as his music. By 1994, 2Pac rivaled Snoop Dogg as the most controversial figure in rap, spending as much time in prison as he did in the recording studio. His burgeoning outlaw mythology helped his 1995 album Me Against the World enter the charts at number one, and it also opened him up to charges of exploitation. Yet, as the single "Dear Mama" illustrated, he was capable of sensitivity as well as violence. Signing with Death Row Records in late 1995, 2Pac released the double-album All Eyez on Me in the spring of 1996, and the record, as well as its hit single "California Love," confirmed his superstar status. Unfortunately, the gangsta lifestyle he captured in his music soon overtook his own life. While his celebrity was at its peak, he publicly fought with his rival, the Notorious B.I.G., and there were tensions brewing at Death Row. Even with such conflicts, however, 2Pac's drive-by shooting in September 1996 came as an unexpected shock. On September 13, six days after the shooting, 2Pac passed away, leaving behind a legacy that was based as much on his lifestyle as it was his music.

The son of two Black Panther members, Tupac Amaru Shakur was born in New York City. His parents had separated before he was born, and his mother moved him and his sister around the country for much of their childhood. Frequently, the family was at the poverty level, but Shakur managed to gain acceptance to the prestigious Baltimore School of the Arts as a teenager. While he was at the school, his creative side flourished, as he began writing raps and acting. Before he could graduate, his family moved to Marin City, CA, when he was 17 years old. Over the next few years, he lived on the streets and began hustling. Eventually, he met Shock-G, the leader of Digital Underground. The Oakland-based crew decided to hire him as a dancer and roadie, and as he toured with the group, he worked on his own material. 2Pac made his first recorded appearance on the group's spring 1991 record, This Is an EP Release, and he also appeared on their second album, Sons of the P. The following year, he released his own debut, 2Pacalypse Now. The album became a word-of-mouth hit, as "Brenda's Got a Baby" reached the R&B Top 30 and the record went gold. However, its blunt and explicit lyrics earned criticisms for moral watchdogs, and Vice President Dan Quayle attacked the album while he was campaigning for re-election that year.

Shakur's profile was raised considerably by his acclaimed role in the Ernest Dickerson film Juice, which led to a lead role in John Singleton's Poetic Justice the following year. By the time the film hit theaters, 2Pac had released his second album, Strictly 4 My N.I.G.G.A.Z., which became a platinum album, peaking at number four on the R&B charts and launching the Top Ten R&B hit singles "I Get Around" and "Keep Ya Head Up," which peaked at number 11 and 12, respectively, on the pop charts. Late in 1993, he acted in the basketball movie Above the Rim. Although Shakur was selling records and earning praise for his music and acting, he began having serious altercations with the law; prior to becoming a recording artist, he had no police record. He was arrested in 1992 after he was involved in a fight that culminated with a stray bullet killing a six-year-old bystander; the charges were later dismissed. 2Pac was filming Menace II Society in the summer of 1993 when he assaulted director Allen Hughes; he was sentenced to 15 days in jail in early 1994. The sentence arrived after two other high-profile incidents. In October of 1993, when he was charged with shooting two off-duty police officers in Atlanta. The charges were dismissed, but the following month, he and two members of his entourage were charged with sexually abusing a female fan. In 1994, he was found guilty of sexual assault. The day after the verdict was announced, he was shot by a pair of muggers while he was in the lobby of a New York City recordings studio. Shakur was sentenced to four-and-a-half years in prison on February 7, 1995.

Later that month, Shakur began serving his sentence. He was in jail when his third album, Me Against the World, was released in March. The record entered the charts at number one, making 2Pac the first artist to enjoy a number one record while serving a prison sentence. While he was in prison, he accused the Notorious B.I.G., Puffy Combs, Andre Harrell, and his own close friend Randy "Stretch" Walker of orchestrating his New York shooting. Shakur only served eight months of his sentence, as Suge Knight, the president of Death Row Records, arranged for parole and posted a 1.4 million dollar bond for the rapper. By the end of the year, 2Pac was out of prison and working on his debut for Death Row. On November 30, 1995 -- the one-year anniversary of the New York shooting -- Walker was killed in a gangland-styled murder in Queens.

2Pac's Death Row debut, All Eyez on Me, was the first double disc of original material in hip-hop history. It debuted at number one upon its February release, and would be certified quintuple platinum by the fall. Although he had a hit record and, with the Dr. Dre duet "California Love," a massive single on his hands, Shakur was beginning to tire of hip-hop and started to concentrate on acting. During the summer of 1996, he completed two films, the thriller Bullet and the dark comedy Gridlock'd, which also starred Tim Roth. He also made some recordings for Death Row, which was quickly disintegrating without Dre as the house producer, and as Knight became heavily involved in illegal activities.

At the time of his murder in September 1996, there were indications that Shakur was considering leaving Death Row, and maybe even rap, behind. None of those theories can ever be confirmed, just as the reasons behind his shooting remain mysterious. Shakur was shot on the Las Vegas strip as he was riding in the passenger seat of Knight's car. They had just seen the Mike Tyson-Bruce Seldon fight at the MGM Grand, and as they were leaving the hotel, 2Pac got into a fight with an unnamed young black man. The case was never solved, but it has been suggested that this was the cause of the drive-by shooting, and it has also been suggested that Knight's ties to the mob and to gangs were the reason; another theory is that the Notorious B.I.G. arranged the shooting as retaliation for 2Pac's comments that he slept with Biggie's wife, Faith Evans. Either way, Shakur was shot four times and was admitted to University of Nevada Medical Center. Six days later, he died from his wounds.

Hundreds of mourners appeared at the hospital upon news of his death, and the entire entertainment industry mourned his passing, especially since there were no leads in the case. Many believed his death would end the much-hyped East Coast/West Coast hip-hop rivalry and decrease black-on-black violence. Sadly, six months after his death, the Notorious B.I.G. was murdered under similar circumstances. As Shakur's notoriety only increased in the wake of his death, a series of posthumous releases followed, among them Don Killuminati: The 7 Day Theory (issued under the alias Makaveli in 1996), R U Still Down? (Remember Me) (1997), Still I Rise (1999), Until the End of Time (2001), and Better Dayz (2002). ~ Stephen Thomas Erlewine, Rovi",
        songIds: [1],
        albumIds: [4],
        userIds: [1,2],
        playlistIds: [11,12]
      },
      8: {
        id: 8,
        name: "Eminem",
        biography: "To call Eminem hip-hop's Elvis is correct to a degree, but it's largely inaccurate. Certainly, Eminem was the first white rapper since the Beastie Boys to garner both sales and critical respect, but his impact exceeded this confining distinction. On sheer verbal skills, Eminem was one of the greatest MCs of his generation -- rapid, fluid, dexterous, and unpredictable, as capable of pulling off long-form narratives as he was delivering a withering aside -- and thanks to his mentor Dr. Dre, he had music to match: thick, muscular loops that evoked the terror and paranoia Em's music conjured. And, to be certain, a great deal of the controversy Eminem courted -- and during the turn of the millennium, there was no greater pop cultural bogeyman than Marshall Mathers -- came through in how his violent fantasias, often directed at his mother or his wife, intertwined with flights of absurdity that appealed to listeners too young to absorb the psychodramas Eminem explored on his hit albums, The Slim Shady LP and The Marshall Mathers LP. With hits "My Name Is" and "The Real Slim Shady," he ruled the airwaves, but it wasn't long before some detractors acknowledged his depth, helped in part by singles like the mournful "Stan," written from the perspective of an obsessed fan. Eminem capitalized on this forward momentum by crossing over onto the big screen with 8 Mile, earning acclaim for his performance and an Oscar for the film's anthem "Lose Yourself," but a number of demons led him to shut down for the second half of the decade, an absence that proved life was indeed empty without Em, before he returned in 2009 with Relapse.

Born Marshall Mathers in the Kansas City, Missouri suburb of St. Joseph, Eminem spent his childhood between Missouri and Michigan, settling in Detroit by his teens. At the age of 14, he began rapping with a high-school friend, the two adopting the names "Manix" and "M&M," which soon morphed into Eminem. Under this name, Mathers entered battle rapping, a struggle dramatized in the fictionalized 8 Mile. Initially, the predominantly African-American audience didn't embrace Eminem, but soon his skills gained him a reputation, and he was recruited to join several rap groups. The first of these was the New Jacks, and after they disbanded, he joined Soul Intent, who released a single in 1995. This single also featured Proof, and the two rappers broke off on their own to form D-12, a six-member crew that functioned more as a Wu-Tang-styled collective than a regularly performing group.

As he was struggling to establish his career, he and his girlfriend Kim had a daughter, Hailey, forcing him to spend less time rapping and more time providing for his family. During this time, he assembled his first album, Infinite, which received some underground attention in 1996, not all of it positive. After its release, Eminem developed his Slim Shady alter ego, a persona that freed him to dig deep into his dark id, something he needed as he faced a number of personal upheavals, beginning with a bad split with Kim, which led him to move in with his mother and increase his use of drugs and alcohol, capped off with an unsuccessful suicide attempt. All this Sturm und Drang was channeled into The Slim Shady EP, which is where he first demonstrated many of the quirks that became his trademark, including his twitchy, nasal rhyming and disturbingly violent imagery.

The Slim Shady EP opened many doors, the most notable of them being a contract with Interscope Records. After Eminem came in second at the 1997 Rap Olympics MC Battle in Los Angeles, Interscope head Jimmy Iovine sought out the rapper, giving the EP to Dr. Dre, who proved eager to work with Eminem. They quickly cut Em's Interscope debut in the fall of 1998 -- during which time Marshall reconciled with Kim and married her -- and The Slim Shady LP appeared early in 1999, preceded by the single "My Name Is." Both were instant blockbusters and Eminem turned into a lightning rod for attention, earning praise and disdain for his violent, satirical fantasias.

Eminem quickly followed The Slim Shady LP with The Marshall Mathers LP in the summer of 2000. By this point, there was little doubt that Eminem was one of the biggest stars in pop music: the album sold by the truckload, selling almost two million copies within the first two weeks of release, but Mathers felt compelled to tweak other celebrities, provoking pop stars in his lyrics, and Insane Clown Posse's entourage in person, providing endless fodder for tabloids. This gossip blended with growing criticism about his violent and homophobic lyrics, and under this fire, he reunited his old crew, D-12, releasing an album in 2001, then touring with the group.

During this furor, he had his biggest hit in the form of the moody ballad "Stan." Performed at the Grammys as a duet with Elton John, thereby undercutting some accusations of homophobia, the song helped Eminem to cross over to a middlebrow audience, setting the stage for the ultimate crossover of 2001's 8 Mile. Directed by Curtis Hanson, best known as the Oscar-nominated director of L.A. Confidential, the gritty drama fictionalized Eminem's pre-fame Detroit days and earned considerable praise, culminating in one of his biggest hits with the theme "Lose Yourself," which won Mathers an Oscar.

After all this, he retreated from the spotlight to record his third album, The Eminem Show. Preceded by the single "Without Me," the album turned into another huge hit, albeit not quite as strong as its predecessor, and there were some criticisms suggesting that Eminem wasn't expanding his horizons much. Encore, released late in 2004, did reach into more mature territory, notably on the anti-George W. Bush "Mosh," but most of the controversy generated by the album was for behind-the-scenes events: a bus crash followed by canceled dates and a stint in rehab. Rumors of retirement flew, and the 2005 appearance of Curtain Call: The Hits did nothing to dampen them, nor did the turmoil of 2006, a year that saw Mathers remarrying and divorcing Kim within a matter of four months, as well as the shooting death of Proof at a Detroit club.

During all this, Em did some minor studio work, but soon he dropped off the radar completely, retreating to his Detroit home. He popped up here and there, most notably debuting the hip-hop channel Shade 45 for Sirius Satellite Radio in September 2008, but it wasn't until early 2009 that he mounted a comeback with Relapse, an album whose very title alluded to some of Mathers' struggles with prescription drugs, but it also announced that after an extended absence, Slim Shady was back. While not quite a blockbuster, the album went platinum, and Eminem followed it at the end of the year with an expanded version of Relapse (dubbed Relapse: Refill) that added outtakes and new recordings. Recovery, initially titled Relapse 2, was issued in June 2010. The album debuted on top of the Billboard 200 chart, where it remained for five consecutive weeks, while its leadoff single, "Not Afraid," debuted on top of the magazine's Hot 100 singles chart.

The year 2010 also brought Eminem back together with Royce da 5'9" under the Bad Meets Evil moniker. In turn, June 2011's Hell: The Sequel marked the release of their first EP as a duo and -- barring the previous month's release of key EP track "Fastlane" as a single -- was their first batch of new material since a 1999 double A-side. After an intense period of recording, Eminem announced in August 2013 that his next solo album would be a nostalgically themed set of new material entitled The Marshall Mathers LP 2, which landed in early November. The album featured the singles "Berzerk," "Rap God," and "Survival," plus the chart-topping hit "The Monster" with Rihanna. In 2014, new tracks landed on the double-disc set Shady XV, which celebrated the Shady label's 15th birthday. The singles "Phenomenal" and "Kings Never Die" featuring Gwen Stefani arrived a year later, both taken from the Southpaw soundtrack.

Eminem resurfaced in October 2017 with a freestyle anti-Trump rap. The track didn't appear on Revival, the December 2017 album that was filled with cameos, including appearances by Beyoncé ("Walk on Water"), Ed Sheeran ("River"), and P!nk ("Need Me"). His seventh straight chart-topper, it ultimately failed to match the sales heights of past efforts, despite the international success of the "River" single. The next year, without warning, Eminem issued his surprise tenth album, Kamikaze. The set featured appearances by Joyner Lucas, Royce da 5'9", and Jessie Reyez, as well as "Venom," from the film of the same name. ~ Stephen Thomas Erlewine, Rovi",
        songIds: [2],
        albumIds: [5],
        userIds: [1,3],
        playlistIds: [10,12]
      },
      9: {
        id: 9,
        name: "3 Doors Down",
        biography: "A subsidiary of Universal, Republic Records signed the musicians and issued their major-label debut, The Better Life, in early 2000.

The Better Life became one of the biggest-selling albums of 2000, going platinum four times during its first year of release and spawning several singles. The band furthered its success with 2002's Away from the Sun, which debuted at number eight on the Billboard Top 200 and, like its predecessor, climbed to multi-platinum status. 3 Doors Down toured steadily throughout 2003 and 2004 in support of Away from the Sun, and issued the live EP Another 700 Miles in November 2003 as a holdover between studio efforts. The group returned with a heavier album, Seventeen Days, in early 2005. It debuted at number one on the Billboard 200 and went platinum in its first week of release. A self-titled album, which followed in May 2008, repeated its predecessor's success when it too debuted at the top of the Billboard 200.

3 Doors Down toured throughout 2009, released a digital-only acoustic holiday album at the end of the year, and began to work on their next album in 2010. With Howard Benson serving as producer, the guys shuttled themselves between L.A. and Tokyo, recording the album in both cities and eventually emerging with 2011's Time of My Life.",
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