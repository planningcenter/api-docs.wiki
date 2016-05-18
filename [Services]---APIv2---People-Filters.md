## Services APIv2

### People Query

******

The `/people` endpoint allows some complex queries to find people.  They are all passed on the `where` query param.

#### Options

- `folder_id`

  A `Folder#id`.  This filters all people who have been scheduled to any service type in the the specified folder.

  `?where[folder_id]=1`

  _note_: Passing both a `service_type_id` and a `folder_id` isn't supported at this time.

- `minimum_permissions`

  Limits all the result of people who's permissions level is >= the passed permissions.

  `?where[minimum_permissions]=Editor`

- `name_like`

  Fuzzy name search on `first_name` & `last_name`

  `?where[name_like]=Taylor%20S`


- `service_type_id`

  A `ServiceType#id`.  This filters all people who have been scheduled to any plan in the specified service type.

  `?where[service_type_id]=1`

  _note_: Passing both a `service_type_id` and a `folder_id` isn't supported at this time.

- `tag_group_ids`

  An array of `TagGroup#id`s.

  `?where[tag_group_ids][]=2&where[tag_group_ids][]=3`

  Passing the positive `id` will include any person with a tag in that group assigned to them. e.g. `where[tag_group_ids][]=2`

  Passing the negative `id` will excludes any person with a tag in the group assigned to them. e.g. `where=[tag_group_ids][]=-2`

- `tag_ids`

  An array of `Tag#id`s

  `?where[tag_ids][]=1&where[tag_ids][]=2`

- `team_ids`

  An array of `Team#id`s.

  `?where[team_ids][]=1&where[team_ids][]=2`

- `team_leader`

  Only show people who are team leaders.

  `?where[team_leader]=true`

- `team_position_ids`

  An array of `TeamPosition#id`s

  `?where[team_position_ids][]=1&where[team_position_ids][]=2`
