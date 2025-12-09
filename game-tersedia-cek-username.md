# Daftar Game & Slug untuk `/api/v1/cek-username`

Panduan cepat:

- Masukkan nilai pada kolom `Slug` ke field `game` saat memanggil endpoint.
- `user_id` selalu wajib.
- `zone_id` hanya dikirim untuk game pada tabel pertama (kolom bertanda Ya).

## Butuh `zone_id` (user_id + zone_id)

| No  | Game                         | Slug (`game`)       | Contoh `user_id` | Contoh `zone_id` |
| --- | ---------------------------- | ------------------- | ---------------- | ---------------- |
| 1   | Mobile Legends               | mobile-legends      | 1393323764       | 15748            |
| 2   | Tom and Jerry: Chase         | tom-and-jerry-chase | 10094763         | asia             |
| 3   | MU: Devils Awaken            | mu-devils-awaken    | 2760612          | A023             |
| 4   | One Punch Man: The Strongest | opm-the-strongest   | 3975976_310223   | 310223           |
| 5   | Valorant                     | valorant            | ucup             | 123              |
| 6   | Genshin Impact               | genshin             | 844335555        | asia             |
| 7   | Ace Racer                    | ace-racer           | 4976908          | asia             |
| 8   | LifeAfter                    | lifeafter           | 22512309         | milestone        |
| 9   | Eggy Party                   | eggy-party          | 0001511975       | global           |
| 10  | Goddess Of Victory: Nikke    | gov-nikke           | 00978062         | GLOBAL           |
| 11  | Magic Chess: Go Go           | mcgg                | 9108333          | 4075             |

## Tanpa `zone_id` (hanya user_id)

| No  | Game                        | Slug (`game`)    | Contoh `user_id`      |
| --- | --------------------------- | ---------------- | --------------------- |
| 1   | Call of Duty Mobile: Garena | cod-mobile       | 8370310025568788107   |
| 2   | BGMI                        | bgmi             | 5324177447            |
| 3   | Speed Drifters              | speed-drifters   | 11822383813845047     |
| 4   | Revelation                  | revelation       | 932618610006          |
| 5   | MU: Origin 3                | mu-origin-3      | 2815383085922574628   |
| 6   | Metal Slug                  | metal-slug       | 234750130578437473    |
| 7   | Honor of Kings              | honor-of-kings   | 17960996468644334037  |
| 8   | Jawaker                     | jawaker          | 1473084005            |
| 9   | PUBGM Global                | pubgm-global     | 5204837417            |
| 10  | Royal Dream                 | royal-dream      | 12341234              |
| 11  | Teen Patti Gold             | teen-patti-gold  | 100439992784          |
| 12  | Higgs Domino                | higgs-domino     | 55666                 |
| 13  | Point Blank                 | point-blank      | blackforster          |
| 14  | Arena of Valor              | arena-of-valor   | 195293573153949       |
| 15  | Dragon Raja                 | dragon-raja      | 1333896351            |
| 16  | Blood Strike                | blood-strike     | 586016075134          |
| 17  | Delta Force Garena          | dfm-garena       | 182200303107200135203 |
| 18  | Arena Breakout              | arena-breakout   | 1711660292            |
| 19  | Pokémon Unite               | pokemonunite     | 04200935111060702003  |
| 20  | Whiteout Survival           | whiteoutsurvival | 200379670             |
| 21  | Wesing                      | wesing           | 5e5g72                |
| 22  | Delta Force Mobile          | dfm              | 72756608339886738881  |
| 23  | PUBGM Lite                  | pubgm-lite       | 7228395002            |
| 24  | Free Fire Global            | ff-global        | 3108721457            |
| 25  | Free Fire Indonesia         | free-fire        | 1958604115            |
