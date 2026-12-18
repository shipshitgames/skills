# Reference frames

Use official store screenshots. Fetch them when you need them: pages change, and a stored copy
goes stale. Keep the images in a temporary folder. Do not commit them, ship them or feed them to
an image model as a style source. They are for comparison only.

## Fetch

PC games, from Steam (`data.<id>.data.screenshots[].path_full`):

```bash
curl -s "https://store.steampowered.com/api/appdetails?appids=857980" \
  | python3 -c 'import json,sys; [print(s["path_full"]) for v in json.load(sys.stdin).values() for s in v["data"]["screenshots"]]'
```

iPhone games, from the App Store (`screenshotUrls`):

```bash
curl -s "https://itunes.apple.com/lookup?id=6450176534&country=us" \
  | python3 -c 'import json,sys; print(*json.load(sys.stdin)["results"][0]["screenshotUrls"], sep="\n")'
```

Find an ID with `https://itunes.apple.com/search?term=<name>&entity=software&limit=3`, and
check that the returned name and seller are the game you meant.

Store frames are marketing. Skip ones that are mostly text or key art. They cannot show timing
or sound: for those, name the moment and ask the person to play it or watch a clip.

## Starting set

| To discuss | Game | Store ID |
|---|---|---|
| Flat ink, big impact | Void Bastards | Steam 857980 |
| Inked detail, boss scale | Borderlands 3 | Steam 397540 |
| Enemies that stand out | DOOM Eternal | Steam 782330 |
| Cold room, hot action | Deep Rock Galactic | Steam 548430 |
| Haze and depth | Titanfall 2 | Steam 1237970 |
| Attack warnings on the floor | Hades II | Steam 1145350 |
| Weak to unstoppable | Vampire Survivors | Steam 1794680 |
| Celebration that fills the board | Candy Crush Saga | App Store 553834731 |
| Calm, polished board | Royal Match | App Store 1482155847 |
| Relaxed, no clock | Block Blast | App Store 1617391485 |
| Dense planning puzzle | Bus Out | App Store 6736378756 |
| Visible danger when space runs out | Bus Jam | App Store 6450176534 |

Choose by the question, not from habit. A closer rival from the same genre is often better.
