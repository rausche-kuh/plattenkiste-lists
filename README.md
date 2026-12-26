# Song lists for Plattenkiste

Lists of songs and TV shows by year of birth for [Plattenkiste](https://github.com/rausche-kuh/Plattenkiste), a music timeline party game.
`Jahrgang 1960-69` has songs that came out when somebody born in the middle of that decade was 10 to 25. Play one list
per generation at the table: every list gives the same number of cards, and a short one at most half of its songs.

`Serien Jg. 1995-99` has the children's TV somebody born in those years could watch in Germany, for the mode Theme Songs
(Themensongs). See [below](#which-shows-are-on-a-list) for how a show gets on it.

**In the app:** Songlisten → Jahrgangslisten laden. Later, "Listen von GitHub aktualisieren" fetches the changes.

**Changing them:** every CSV in `lists/` is a list, named after its file. The columns are `Artist;Title;Year;Genre;ISRC`;
the last two may stay empty. A list of shows has `Show,Also known as,Year,Genre` instead (other names separated by ` / `;
the year is the one it first aired anywhere). `URL` and `Youtube-Title` say which version of the theme song is meant; the
app ignores them.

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
