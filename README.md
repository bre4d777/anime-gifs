# anime-gifs

> anime reaction GIFs.

## 📊 Stats

| Stat | Value |
|------|-------|
| Total categories | **70** |
| Total GIFs | **1114** |

---

## Usage

```
https://raw.githubusercontent.com/bre4d777/anime-gifs/master/{category}/{number}.gif
```

Pick a category, then use a random integer from **1** to its **count**.

### Example

```js
async function randomAnimeGif(category) {
  const index = await fetch("https://raw.githubusercontent.com/bre4d777/anime-gifs/master/index.json").then((r) => r.json());
  const count = index.categories[category];
  if (!count) throw new Error(`Unknown category: ${category}`);
  const n = Math.floor(Math.random() * count) + 1;
  return `${index.base_url}/${category}/${n}.gif`;
}
```

---

## Categories

| Category | GIFs | URL pattern | Preview |
|----------|------|-------------|---------|
| `airkiss` | 6 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/airkiss/{1..6}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/airkiss/1.gif) |
| `angrystare` | 32 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/angrystare/{1..32}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/angrystare/1.gif) |
| `bite` | 20 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/bite/{1..20}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/bite/1.gif) |
| `bleh` | 7 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/bleh/{1..7}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/bleh/1.gif) |
| `blush` | 41 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/blush/{1..41}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/blush/1.gif) |
| `brofist` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/brofist/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/brofist/1.gif) |
| `celebrate` | 7 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/celebrate/{1..7}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/celebrate/1.gif) |
| `cheers` | 6 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cheers/{1..6}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cheers/1.gif) |
| `clap` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/clap/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/clap/1.gif) |
| `confused` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/confused/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/confused/1.gif) |
| `cool` | 4 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cool/{1..4}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cool/1.gif) |
| `cry` | 46 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cry/{1..46}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cry/1.gif) |
| `cuddle` | 29 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cuddle/{1..29}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/cuddle/1.gif) |
| `dance` | 33 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/dance/{1..33}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/dance/1.gif) |
| `drool` | 12 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/drool/{1..12}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/drool/1.gif) |
| `evillaugh` | 10 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/evillaugh/{1..10}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/evillaugh/1.gif) |
| `facepalm` | 5 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/facepalm/{1..5}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/facepalm/1.gif) |
| `handhold` | 10 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/handhold/{1..10}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/handhold/1.gif) |
| `happy` | 15 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/happy/{1..15}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/happy/1.gif) |
| `headbang` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/headbang/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/headbang/1.gif) |
| `hug` | 40 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/hug/{1..40}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/hug/1.gif) |
| `huh` | 6 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/huh/{1..6}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/huh/1.gif) |
| `kiss` | 36 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/kiss/{1..36}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/kiss/1.gif) |
| `laugh` | 17 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/laugh/{1..17}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/laugh/1.gif) |
| `lick` | 14 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/lick/{1..14}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/lick/1.gif) |
| `love` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/love/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/love/1.gif) |
| `mad` | 25 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/mad/{1..25}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/mad/1.gif) |
| `nervous` | 18 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nervous/{1..18}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nervous/1.gif) |
| `no` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/no/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/no/1.gif) |
| `nom` | 46 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nom/{1..46}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nom/1.gif) |
| `nosebleed` | 5 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nosebleed/{1..5}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nosebleed/1.gif) |
| `nuzzle` | 10 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nuzzle/{1..10}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nuzzle/1.gif) |
| `nyah` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nyah/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/nyah/1.gif) |
| `pat` | 27 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pat/{1..27}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pat/1.gif) |
| `peek` | 6 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/peek/{1..6}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/peek/1.gif) |
| `pinch` | 11 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pinch/{1..11}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pinch/1.gif) |
| `poke` | 17 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/poke/{1..17}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/poke/1.gif) |
| `pout` | 29 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pout/{1..29}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/pout/1.gif) |
| `punch` | 15 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/punch/{1..15}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/punch/1.gif) |
| `roll` | 7 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/roll/{1..7}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/roll/1.gif) |
| `run` | 26 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/run/{1..26}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/run/1.gif) |
| `sad` | 5 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sad/{1..5}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sad/1.gif) |
| `scared` | 43 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/scared/{1..43}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/scared/1.gif) |
| `shout` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shout/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shout/1.gif) |
| `shrug` | 3 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shrug/{1..3}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shrug/1.gif) |
| `shy` | 17 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shy/{1..17}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/shy/1.gif) |
| `sigh` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sigh/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sigh/1.gif) |
| `sing` | 19 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sing/{1..19}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sing/1.gif) |
| `sip` | 12 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sip/{1..12}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sip/1.gif) |
| `slap` | 25 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/slap/{1..25}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/slap/1.gif) |
| `sleep` | 34 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sleep/{1..34}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sleep/1.gif) |
| `slowclap` | 3 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/slowclap/{1..3}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/slowclap/1.gif) |
| `smack` | 18 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smack/{1..18}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smack/1.gif) |
| `smile` | 20 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smile/{1..20}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smile/1.gif) |
| `smug` | 21 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smug/{1..21}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/smug/1.gif) |
| `sneeze` | 4 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sneeze/{1..4}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sneeze/1.gif) |
| `sorry` | 4 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sorry/{1..4}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sorry/1.gif) |
| `stare` | 20 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/stare/{1..20}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/stare/1.gif) |
| `stop` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/stop/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/stop/1.gif) |
| `surprised` | 19 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/surprised/{1..19}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/surprised/1.gif) |
| `sweat` | 4 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sweat/{1..4}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/sweat/1.gif) |
| `thumbsup` | 6 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/thumbsup/{1..6}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/thumbsup/1.gif) |
| `tickle` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/tickle/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/tickle/1.gif) |
| `tired` | 15 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/tired/{1..15}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/tired/1.gif) |
| `wave` | 22 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/wave/{1..22}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/wave/1.gif) |
| `wink` | 32 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/wink/{1..32}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/wink/1.gif) |
| `woah` | 8 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/woah/{1..8}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/woah/1.gif) |
| `yawn` | 10 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yawn/{1..10}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yawn/1.gif) |
| `yay` | 10 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yay/{1..10}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yay/1.gif) |
| `yes` | 9 | `https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yes/{1..9}.gif` | ![](https://raw.githubusercontent.com/bre4d777/anime-gifs/master/yes/1.gif) |

---

## 📄 License

[OUSL v1.1](LICENSE) · © 2026 [bre4d777](https://github.com/bre4d777)
