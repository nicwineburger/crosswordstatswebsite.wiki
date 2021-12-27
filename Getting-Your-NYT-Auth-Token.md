Instructions on how to get your New York Times authorization token

- Go to https://www.nytimes.com/crosswords
- Open developer tools

[[https://github.com/nicwineburger/websiteimages/blob/main/open-dev-tools-nyt.gif]]


- Go to the Network tab
- Refresh the page

[[https://github.com/nicwineburger/websiteimages/blob/main/open-network-tab-nyt.gif]]

- Look for the requests starting with any of these: "progress.json?", "mini-stats.json?", "stats-and-streaks.json?"
- Click on that request, it'll open another pane
- Click on the Headers tab in that pane
- Scroll down to the "Request Headers" section
- Right click on the "nyt-s" field and select "Copy value"

[[https://github.com/nicwineburger/websiteimages/blob/main/open-request-header-nyt.gif]]

- Paste this into the text field on the crosswordstats website or save it somewhere else