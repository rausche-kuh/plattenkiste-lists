# Song lists for Plattenkiste

Lists of songs and TV shows by year of birth for [Plattenkiste](https://github.com/rausche-kuh/Plattenkiste), a music timeline party game.
`Jahrgang 1960-69` has songs that came out when somebody born in the middle of that decade was 10 to 25. Play one list
per generation at the table: every list gives the same number of cards, and a short one at most half of its songs.

`Serien Jg. 1995-99` has the children's TV somebody born in those years could watch in Germany, for the mode Theme Songs
(Themensongs). See [below](#which-shows-are-on-a-list) for how a show gets on it.

`Serien Allgemeinwissen` has 206 shows everybody in Germany should know, whatever their age: 135 series and 71
children's shows, chosen by a [score](#how-well-known-is-a-show). 14 more rows are [other intros](#several-intros-of-one-show)
of the same shows.

**In the app:** Songlisten → Jahrgangslisten laden. Later, "Listen von GitHub aktualisieren" fetches the changes.

**Changing them:** every CSV in `lists/` is a list, named after its file. The columns are `Artist;Title;Year;Genre;ISRC`;
the last two may stay empty. The ISRC says which recording is meant (not a remix or a live version, for example). Without
one, or without that recording in the library, the app goes by artist and title. A list of shows has
`Show,Also known as,Year,Genre` instead (other names separated by ` / `; the year is the one it first aired anywhere).
`URL` and `Youtube-Title` say which version of the theme song is meant; the app ignores them. `ISRC` is only filled in where
that same version has been released.

## Which songs are on a list

The lists are our own selection, made from open data (CC0) and then edited by hand:

- **Candidates** are songs in [Wikidata](https://www.wikidata.org) that have an article in the German Wikipedia.
- **How well known a song is in Germany** is estimated from how often that article is read (60 hours spread over January to
  November 2026, from the [public page view dumps](https://dumps.wikimedia.org/other/pageviews/)), and a little from how
  many other languages have one. The best known go first, and every list has 120 songs. Songs from 2025 and 2026 count half,
  because new songs are looked up more.
- **At least a third** of every list is by artists from Germany, Austria or Switzerland, or sung in German. At most three
  songs per main artist and four Eurovision entries.
- **By hand:** a song many have recorded is on the list in the version people here know best (*Tainted Love* by Soft Cell).
  Classical works, folk songs, Christmas songs and a few unsuitable titles are left out.
- **The year** is the one that version first came out, on an album or as a single. It was checked against the singles in
  [MusicBrainz](https://musicbrainz.org).

Which songs are well known is an estimate. Wrong years and missing songs are welcome as an issue.

## Which shows are on a list

Not when a show was made counts, but when it ran on German TV: *Digimon* is from 1999, but came to RTL II in August 2000;
*Mila Superstar* is from 1969, and children here watched it in the nineties.

- **Five years, not ten.** Children born five years apart share about half of their shows, ten years apart a quarter.
- **Air dates with reruns** come from the broadcast histories on [fernsehserien.de](https://www.fernsehserien.de), as of
  December 2026.
- **The channel counts by how many children could watch it.** Full: ARD, ZDF, KiKA, Super RTL, RTL, RTL II (with Pokito).
  A bit less: ProSieben, Sat.1, Nick since 2005, Disney Channel since it became free in 2014. Half: regional channels,
  Nickelodeon until 1998. Next to nothing: pay TV (Fox Kids, Jetix, Cartoon Network, Disney Channel before 2014).
- **The age counts.** Preschool shows at about 3 to 6, cartoons at 5 to 11, sitcoms and series for teenagers at 8 to 14.
  One or two good years in that age are enough to know a theme song.
- **Every birth year of a list has to have had a fair chance**, not only the average. A show can be on several lists;
  a game with more than one of them still deals it once.
- **Well-known shows go first**, and a list ends at 110.

`Serien für Kenner` has the shows that made it on none of these lists: little known, mostly on pay TV, or too recent.

This is an estimate of who *could* have seen a show, not a survey of who did. The weights are judgment calls. The shows
were collected for children born from 1995 on, so the lists for 1980-84 and 1985-89 lack some of their favourites.

## How well known is a show

`Serien Allgemeinwissen` is the top of a ranking of 948 shows, as of December 2026. Each show gets 0 to 100 points:

| Weight | What | Source |
|---|---|---|
| 40 % | **Do people in Germany look it up?** Views of its article in the German Wikipedia: seven months between 2017 and 2026, without the best and the worst, so one new season does not decide it | [Wikimedia dumps](https://dumps.wikimedia.org/other/pageview_complete/) |
| 25 % | **How long could people see it?** Years on German TV, with the channel counted by its reach as [above](#which-shows-are-on-a-list), plus weeks in the German Netflix top 10 since July 2021 (13 weeks = one year) | [fernsehserien.de](https://www.fernsehserien.de), [Netflix](https://www.netflix.com/tudum/top10) |
| 15 % | **Is it known at all?** Number of IMDb votes, compared only with shows of the same decade and the same origin (German or not) | [IMDb](https://developer.imdb.com/non-commercial-datasets/) |
| 20 % | **Is it worth watching?** IMDb rating, 6 = no points, 9 = all | IMDb |

- **TV counts less for newer shows**, down to half for those from 2015 on, because people stream them.
- **Children's shows are ranked among themselves.** Adults hardly look them up, so *Die Biene Maja* would lose to every
  crime series. Where a book or franchise has its own article (*Pippi Langstrumpf*, *Pokémon*), the more visited one counts.
- **Only series and children's programmes.** No quiz, casting, reality, talk or news shows.
- **The first 100 series and 50 children's shows are on the list by their score alone.** With all four weights changed at
  random by up to half, 1000 times, 84 of these 150 always stay among them, and on average 138 do.
- **The next ones also have to be known at the table**, not only well rated: series down to place 160 with at least 50 of
  100 points for TV and Netflix, children's shows down to place 73. Corrected by hand: *Mr. Bean*, *Der Tatortreiniger*,
  *Twin Peaks*, *M\*A\*S\*H* and *Narcos* are on it all the same; *Weissensee*, *Star Wars Rebels* and *Adventure Time* are not.

What the numbers cannot see: Netflix and other streaming before July 2021, streaming services without published charts,
and part of the TV schedules before 2001. The German Wikipedia is also read in Austria and Switzerland. The weights, the
cuts and the sorting into children's shows are judgment calls.

## Several intros of one show

Some shows had more than one theme song. Each gets its own row, at most three per show, and only if it is another song, not
a new recording of the same one:

```
Pokémon,Pocket Monsters,1997,Kids
Pokémon – Johto,Pokémon / Pocket Monsters,1997,Kids
```

- The title of the file has to be the whole name, `Pokémon – Johto`. Without that file the row plays the usual intro.
- The plain name belongs under `Also known as`, so that whoever types "Pokémon" is right.
- Not in brackets: the app ignores them, and `Pokémon (Johto)` would be the same show as `Pokémon`.
- The year is the one the show first aired, not the one of the intro.
