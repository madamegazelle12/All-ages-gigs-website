# All Ages Gigs

A single-page site for finding all-ages live music in Australia, filterable by state and searchable by artist, venue or suburb.

Open `index.html` in a browser, or turn on GitHub Pages for this repo.

## Updating listings

All data lives in two arrays near the bottom of `index.html`:

- `GIGS`: dated shows. Set `status` to `"confirmed"` when the source says all ages, or `"check"` when it doesn't. Past dates hide automatically.
- `PROGRAMS`: recurring all-ages programs and venues.
