# Spotify Moodroom site

The page that shows off [Spotify Moodroom](https://github.com/subhankarshukla04/spotify-moodroom), my app that queues songs for a mood in one click. This repo is only the page. The app itself is in the other one.

It's built with Next.js 14 and Tailwind, and it runs on Vercel.

## Run it

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Still to do

The walkthrough video isn't recorded yet, so the page shows a placeholder. When it's ready, save it as `public/walkthrough.mp4` and put this in `components/Walkthrough.tsx` where the placeholder is:

```tsx
<video src="/walkthrough.mp4" controls className="w-full aspect-video" />
```
