compatibility with the [subsonic api](https://web.archive.org/web/20220707025402/https://www.subsonic.org/pages/api.jsp) and the [opensubsonic api](https://opensubsonic.netlify.app/)

# opensubsonic

## baseline

- [x] [`subsonic-response`](https://opensubsonic.netlify.app/docs/responses/subsonic-response/) extended with `type`, `serverVersion`, `openSubsonic`
- [x] [`getOpenSubsonicExtensions`](https://opensubsonic.netlify.app/docs/endpoints/getopensubsonicextensions/)

## extensions

advertised by [`getOpenSubsonicExtensions`](https://opensubsonic.netlify.app/docs/endpoints/getopensubsonicextensions/)

- [x] [`formPost`](https://opensubsonic.netlify.app/docs/extensions/formpost/) v1
- [x] [`songLyrics`](https://opensubsonic.netlify.app/docs/extensions/songlyrics/) v1
- [x] [`topSongsByArtistId`](https://opensubsonic.netlify.app/docs/extensions/topsongsbyartistid/) v1
- [x] [`transcodeOffset`](https://opensubsonic.netlify.app/docs/extensions/transcodeoffset/) v1
- [x] [`transcoding`](https://opensubsonic.netlify.app/docs/extensions/transcoding/) v1
  - `getTranscodeDecision` returns a `transcodeParams` token for direct play too, so `getTranscodeStream` works for both cases
  - the per-format and per-client overrides set in the web ui apply here too. a per-client override disables direct play and narrows the negotiation to its format (reason `server transcode preference`), unless the client can't play that format
  - only the `http` streaming protocol is supported
- [ ] [`apiKeyAuth`](https://opensubsonic.netlify.app/docs/extensions/apikeyauth/)
- [ ] [`getPodcastEpisode`](https://opensubsonic.netlify.app/docs/extensions/getpodcastepisode/)
- [ ] [`indexBasedQueue`](https://opensubsonic.netlify.app/docs/extensions/indexbasedqueue/)
- [ ] [`playbackReport`](https://opensubsonic.netlify.app/docs/extensions/playbackreport/)
- [ ] [`sonicSimilarity`](https://opensubsonic.netlify.app/docs/extensions/sonicsimilarity/)

## additional endpoints

- [x] [`getLyricsBySongId`](https://opensubsonic.netlify.app/docs/endpoints/getlyricsbysongid/)
- [ ] [`tokenInfo`](https://opensubsonic.netlify.app/docs/endpoints/tokeninfo/)

## new response fields populated

- [`child`](https://opensubsonic.netlify.app/docs/responses/child/) (songs): `artists`, `albumArtists`, `displayArtist`, `displayAlbumArtist`, `contributors`, `displayComposer`, `genres`, `mediaType`, `musicBrainzId`, `played`, `replayGain`
- [`albumID3`](https://opensubsonic.netlify.app/docs/responses/albumid3/): `artists`, `displayArtist`, `genres`, `isCompilation`, `discTitles`, `musicBrainzId`, `played`, `recordLabels`, `version`
- [`artistID3`](https://opensubsonic.netlify.app/docs/responses/artistid3/): `roles`, `disambiguation`

# subsonic

- **1.0.0** (91.67%)
  - [x] `download`
  - [x] `getCoverArt`
  - [x] `getIndexes`
  - [x] `getLicense`
  - [x] `getMusicDirectory`
  - [x] `getMusicFolders`
  - [x] `getNowPlaying`
  - [x] `getPlaylist`
  - [x] `getPlaylists`
  - [x] `ping`
  - [ ] `search`
  - [x] `stream`

- **1.1.0** (0.0%)
  - [ ] `changePassword`
  - [ ] `createUser`

- **1.2.0** (75.0%)
  - [ ] `addChatMessage`
  - [x] `createPlaylist`
  - [x] `deletePlaylist`
  - [x] `getAlbumList`
  - [ ] `getChatMessages`
  - [x] `getLyrics`
  - [x] `getRandomSongs`
  - [x] `jukeboxControl`

- **1.3.0** (50.0%)
  - [ ] `deleteUser`
  - [x] `getUser`

- **1.4.0** (100.0%)
  - [x] `search2`

- **1.5.0** (100.0%)
  - [x] `scrobble`

- **1.6.0** (33.33%)
  - [ ] `createShare`
  - [ ] `deleteShare`
  - [x] `getPodcasts`
  - [ ] `getShares`
  - [x] `setRating`
  - [ ] `updateShare`

- **1.8.0** (80.0%)
  - [x] `getAlbum`
  - [x] `getAlbumList2`
  - [x] `getArtist`
  - [x] `getArtists`
  - [x] `getAvatar`
  - [x] `getSong`
  - [x] `getStarred`
  - [x] `getStarred2`
  - [ ] `getUsers`
  - [ ] `getVideos`
  - [ ] `hls`
  - [x] `search3`
  - [x] `star`
  - [x] `unstar`
  - [x] `updatePlaylist`

- **1.9.0** (100.0%)
  - [x] `createBookmark`
  - [x] `createPodcastChannel`
  - [x] `deleteBookmark`
  - [x] `deletePodcastChannel`
  - [x] `deletePodcastEpisode`
  - [x] `downloadPodcastEpisode`
  - [x] `getBookmarks`
  - [x] `getGenres`
  - [x] `getInternetRadioStations`
  - [x] `getSongsByGenre`
  - [x] `refreshPodcasts`

- **1.10.1** (0.0%)
  - [ ] `updateUser`

- **1.11.0** (100.0%)
  - [x] `getArtistInfo`
  - [x] `getArtistInfo2`
  - [x] `getSimilarSongs`
  - [x] `getSimilarSongs2`

- **1.12.0** (100.0%)
  - [x] `getPlayQueue`
  - [x] `savePlayQueue`

- **1.13.0** (100.0%)
  - [x] `getNewestPodcasts`
  - [x] `getTopSongs`

- **1.14.0** (0.0%)
  - [ ] `getAlbumInfo`
  - [x] `getAlbumInfo2`
  - [ ] `getCaptions`
  - [ ] `getVideoInfo`

- **1.15.0** (100.0%)
  - [x] `getScanStatus`
  - [x] `startScan`

- **1.16.0** (100.0%)
  - [x] `createInternetRadioStation`
  - [x] `deleteInternetRadioStation`
  - [x] `updateInternetRadioStation`
