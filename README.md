# Signal Desk

Signal Desk is a browser-based demo for **semantic duplicate incident detection and complaint clustering**. It turns a stream of differently worded community complaints into a small set of incidents a service team can review.

## Run it

Open `index.html` in a modern browser. There is no build step or server. The included sample data and any complaints you add are kept in that browser's local storage.

## What you can do

- Review complaint and incident counts, grouped reports, and recent submissions.
- Expand an incident to read its summary and linked report IDs.
- Filter incidents by status and search the latest complaint list.
- Add a complaint and see it linked to a matching incident, or create a new incident when no match is strong enough.

## How matching works

The demo normalizes common phrases and synonyms, removes frequent filler words, and compares the remaining words with a cosine-style overlap score. A report joins the best matching incident when its score reaches `0.34`. This makes the behavior understandable and works offline, but it is a lightweight heuristic rather than a trained language model. Real deployments should validate thresholds against local complaint examples and account for privacy, abuse prevention, and staff review.

## Scope and assumptions

The source brief supplied a project title only. This implementation assumes a city-service operations dashboard and provides sample complaints for four common issue types. It is a front-end prototype. Reports are stored only in the current browser, and the response-time figure is illustrative. No account system, server, or shared database is included.

## Files

- `index.html` contains the dashboard and add-complaint form.
- `styles.css` contains responsive styling.
- `app.js` contains sample data, matching, local storage, and rendering.
