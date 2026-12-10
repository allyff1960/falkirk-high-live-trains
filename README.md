# Falkirk High Live Trains

A lightweight installable iPhone web app for live arrivals and departures at Falkirk High (CRS: FKK).

## What it does
- Separate departures and arrivals boards
- Platform, expected time and service status where supplied by the feed
- Manual refresh and 30-second automatic refresh
- iPhone Home Screen / standalone PWA support
- Offline shell caching (live data still requires internet)

## Live data
The app requests JSON from `https://api.railinfo.uk/boards/FKK/departures` and `/arrivals`. The provider describes its API as keyless and says its data derives from Network Rail and National Rail Darwin open feeds. It is an independent service, not affiliated with National Rail, and carries no warranty. Check the provider's current terms and API documentation before public/commercial distribution:
https://railinfo.uk/developers
https://api.railinfo.uk/docs

National Rail's official Darwin data feeds are available through the Rail Data Marketplace; access requires registration/subscription and a token:
https://www.nationalrail.co.uk/developers/darwin-data-feeds/

## Put it on your iPhone
A PWA must be served from an HTTPS website to install reliably. This folder is the app source; it is not yet hosted on the internet.

1. Upload the contents of this folder to a static host such as GitHub Pages, Netlify, or Cloudflare Pages.
2. Open the resulting HTTPS website in Safari on your iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch **Falkirk Trains** from your Home Screen.

## Important implementation note
The UI includes tolerant field mapping because public API response schemas can evolve. Verify the live provider's current response shape and terms before relying on it. This app is an independent convenience display, not an official railway information service. Always check station displays before travel.
