## Services APIv2

### Song Query

******

The `/songs` endpoint allows some complex queries to find songs.  They are all passed on the `where` query param.

#### Options

- `arrangement_name`

  Any songs that have an arrangement with this name.

  `?where[arrangement_name]=Default%20Arrangement`

- `arrangement_tag_group_ids`

  An array of `TagGroup#id`s.

  Any song that has an arrangement that is assigned a tag in this.

  `?where[arrangement_tag_group_ids][]=1`

  Passing the positive `id` will include songs who's arrangements have tags in that group. e.g. `where[arrangement_tag_group_ids][]=2`

  Passing the negative `id` will exclude songs who's arrangements have tags in that group. e.g. `where=[arrangement_tag_group_ids][]=-2`

- `arrangement_tag_ids`

  An array of `Tag#id`s

  This will filter songs that have an arrangement with the assigned tag.

  `?where[arrangement_tag_ids][]=1&where[arrangement_tag_ids][]=2`

- `author`

  Fuzzy search for the author of a song.

  `?where[author]=Taylor`

- `bpm_max`

  The maximum BPM for a song.

  `?where[bpm_max]=89`

- `bpm_min`

  The minimum BPM for a song.

  `?where[bpm_min]=70`

- `ending_key_minor`

  If you have specified a `ending_key` and that ending key should be minor.

  `?where[ending_key]=C&where[ending_key_minor]=true`

- `ending_key`

  Any song that has a key that ends with this key.

  `?where[ending_key]=C`

- `folder_id`

  Any song that has been used in any Service Type belonging to this folder.

  `?where[folder_id]=1`

  _note_: Passing both a `service_type_id` and a `folder_id` isn't supported at this time.

- `hidden`

  Limit songs to hidden songs.

  `?where[hidden]=true`

- `key_name`

  Any song that contains a key with this name

  `?where[key_name]=Default`

- `lyrics`

  Any song that has lyrics that contain the passed value.

  `?where[lyrics]=now%20we%20got%20bad%20blood`

- `meter`

  The meter of the song.

  `?where[meter]=3%2F4`

- `service_type_id`

  A `ServiceType#id`.  This filters all songs that have been scheduled to any plan in the specified service type.

  `?where[service_type_id]=1`

  _note_: Passing both a `service_type_id` and a `folder_id` isn't supported at this time.

- `song_tag_group_ids`

  An array of `TagGroup#id`s.

  Any song that has an arrangement that is assigned a tag in this.

  `?where[song_tag_group_ids][]=1`

  Passing the positive `id` will include songs that have tags in that group. e.g. `where[song_tag_group_ids][]=2`

  Passing the negative `id` will exclude songs that have tags in that group. e.g. `where=[song_tag_group_ids][]=-2`

- `song_tag_ids`

  An array of `Tag#id`s

  This will filter songs that have the assigned tag.

  `?where[song_tag_ids][]=1&where[arrangement_tag_ids][]=2`

- `starting_key_minor`

  If you have specified a `starting_key` and that ending key should be minor.

  `?where[starting_key]=C&where[starting_key_minor]=true`

- `starting_key`

  Any song that has a key that starts with this key.

  `?where[starting_key]=C`

- `themes`

  Match an themes

  `?where=[themes]=Dance`

- `title`

  Match the title of a song

  `?where=[title]=Bad%20Blood`
