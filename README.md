# TVmaze Episode Finder

**[Open the website](https://lumimaki.github.io/tvmaze-episode-finder/)**

## Purpose

TVmaze Episode Finder is a static website for looking up TV series and browsing their episode titles, season numbers, and episode numbers.

## User interaction

1. Enter a series name and select **Search** or press Enter.
2. Choose **View episodes** on a matching show. The episode panel displays the selected show's episodes.
3. Choose another show or submit a new search to update the results. The page displays loading, empty, and error messages as appropriate.

## Data collection

The browser makes HTTPS GET requests to the public TVmaze API and parses the JSON responses.

| Endpoint | Data sent and used |
| --- | --- |
| `https://api.tvmaze.com/search/shows?q=<query>` | Sends the URL-encoded series search term. The app uses the returned show IDs, names, premiere years, network or web channel names, and poster URLs when available. |
| `https://api.tvmaze.com/shows/<id>/episodes` | Sends the selected show's TVmaze ID in the request path. The app displays episode titles, season numbers, and episode numbers from the JSON response. |

When a search result includes a medium-sized poster URL, the browser requests the image from that URL separately. The repository does not bundle poster files.

## Data persistence

Search and episode results are held temporarily in page memory while the page is open. Reloading starts a fresh app session. The project has no persistent database, saved search history, or accounts, and it does not use cookies or browser storage to save results.

## Local setup

1. Clone this repository or download and extract its ZIP archive.
2. Open `index.html` in a modern browser. Keep `style.css` and `script.js` in the same folder.
3. Connect to the internet so the browser can reach TVmaze. The app requires no API key, package installation, build step, or configuration file.

To serve the site over local HTTP, open a terminal in the project folder. If Python 3 is available, start the server with this command.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` in your browser. Press Ctrl+C in the terminal to stop the server.

## Learning

- **API requests.** Use `fetch` to issue HTTP requests, encode search terms, handle response statuses, and cancel requests when a newer action supersedes them.
- **JSON processing.** Parse show and episode responses, select fields for display, and account for missing values.
- **DOM rendering.** Build show and episode cards, update result counts, and display loading, empty, and error states.
- **Git integration.** Track the HTML, CSS, JavaScript, and documentation in Git. The README links to the project's GitHub Pages address.

## Limitations and assistance

- Searches and episode lists depend on TVmaze's availability and database coverage. Missing or unavailable posters use a fallback, and episodes without a number display `N/A`. TVmaze's default episode endpoint omits specials.
- TVmaze rate-limits requests. If it returns HTTP `429`, the app asks the user to wait a few seconds and try again. Retries are manual.
- The project supports lookup and browsing. Watch-progress tracking and saved lists are outside its current scope.
- ChatGPT and Codex were used as development assistants for this university project. Codex helped review publication readiness, update the documentation and attribution, and improve API error handling.

## Attribution and licensing

- **API data.** TVmaze supplies the show and episode data. Its public API documentation identifies CC BY-SA as the applicable license and describes attribution and ShareAlike requirements. [TVmaze API licensing](https://www.tvmaze.com/api#licensing)
- **Poster images.** The app displays posters from URLs supplied in TVmaze responses. Image rights were not independently verified. Review image-specific permissions before downloading or redistributing poster files.
- **Source code.** This repository does not declare a source-code license. The TVmaze API license describes the terms for TVmaze data.

## Demonstration

![Episode Finder home screen with the series search form and empty results and episodes panels](screenshots/demo.png)
