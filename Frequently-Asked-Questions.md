*Note: This FAQ is intended for developers who've requested a key from api.data.gov.  Agencies interested in using the service can find [a separate FAQ here](https://github.com/18F/api.data.gov/wiki/User-Manual:-Agencies).*

**Is there an undocumented api rate limit?  What is it and how can I address it?**

...

**How is the website api.data.gov updated?** 

Master is the source code for the site, but we then use [Middleman](http://middlemanapp.com/) to compile the site into the raw HTML files that get hosted by GitHub (and that's what's on the gh-pages branch). We don't ever actually touch the gh-pages branch manually, it just gets populated by middleman when we run the deploy script.

So, for example, this [doc page](https://github.com/18F/api.data.gov/blob/master/source/docs/rate-limits.md) in master becomes this big [html page](https://github.com/18F/api.data.gov/blob/gh-pages/docs/rate-limits/index.html) on the gh-pages branch. We only want to be editing the master version that only contains the body and not all the layout HTML, etc.


**How can I receive updates about api.data.gov?**

Join the api.data.gov-updates@gsa.gov list.  Users of the service should receive an invitation but anyone can request to join by emailing api.data.gov-updates+subscribe@gsa.gov.
