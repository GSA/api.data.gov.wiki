Here's some details on what's new in the upcoming update to the api.data.gov service.

## Per-Agency Admin Permissions
When you login, you should now only see your own APIs throughout the admin. This means only your team can modify your API backend configuration and view analytics for your API. You can also create new admin accounts that can only view analytics or accounts that can only manage api keys (while keeping the ability to modify API backend configuration more limited). Permissions can also be granted on a more granular basis within your API, so if you wanted other admins within your organization to only be able to manage only a subset of your APIs, that's now possible. There's a lot here with the new admin permissions that we think will deliver the flexibility you all need. We'll be sending out more details and writing up documentation on the ins-and-outs of this system.

## Self-Publishing of API Backend Configuration Changes
After making changes to your API backend configuration (for example, the routing details of where your API server actually lives), you can now publish these changes yourself. Publishing is still a distinct step that needs to be taken after adjusting your API backend, but now you no longer need to get in touch with one of us to do the publishing. There's also an improved interface for reviewing your pending changes so you can more easily double check things. Enjoy your newfound power!

## HTTP Caching Layer
HTTP caching is back in action (it had to be disabled earlier this year). This allows api.data.gov to offload identical requests to your API backend if you want it to. By default, we will not cache any responses, so your API must respond with one of the supported cache-control headers if you want to utilize the cache. See this doc for more details: http://nrel.github.io/api-umbrella/docs/caching/

## API "Drilldown" Analytics Report
This is a new type of analytics report available that's been requested. It offers an easy way to browse your API usage and compare relative popularity over time of your different API endpoints. This is probably the easiest, quickest way to find the API usage for a specific API without having to mess around with advanced queries (it's still very much on our radar t improve the analytics experience so you don't have to fool around with the weird advanced query syntax).

## Deprecated: API backends being passed API keys
We have been trying to move away from your API backends receiving the API key information during the request (for security reasons we prefer you rely on a separate user ID we also pass back instead of the API key itself). This is now more formally deprecated: all existing APIs will continue to be passed this information, but new APIs will not. At some point in the future, we'll want to fully remove the old behavior for the old APIs, but we'll be sure to coordinate that change in more detail before changing anything.


## Lots of under the hood improvements
Lots of other upgrades have been made behind the scenes. So while you may not see new functionality in certain areas yet, we've laid the groundwork in areas that will make it easier to get new functionality out. And as always, if you have anything on your wishlist get in touch or [file an issue](https://github.com/18F/api.data.gov/issues).