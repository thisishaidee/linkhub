# HAIDEE Linkhub

One page for every HAIDEE link.

Live site: https://haidee-linkhub.vercel.app

## Status

Live. Built to match the portfolio: blush and rose ground, thin light type, HAIDEE in full capitals, avatar and sculpture artwork blended into the background.

## Links on the page

Portfolio, X, Telegram, Discord, GitHub, LinkedIn, email, TikTok and YouTube. Nine destinations in total. Labels only, no raw usernames shown. Discord copies the username on tap because a username alone cannot open a profile. Every other label opens its destination direct.

## Run it

One self contained `index.html`, artwork inlined. Open it in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Proof

The live page was verified returning 200 with the portfolio link present. The build check passed on mobile and desktop with no overflow and no console errors, all nine destinations confirmed, and the Discord tap switching to Copied feedback.

## Honest limits

Discord still needs a profile link or user ID from HAIDEE before it can open direct. Until then copy on tap is the honest behaviour. The avatar keeps the orientation of the supplied profile picture, matching the portfolio.
