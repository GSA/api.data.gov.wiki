## Configuring your first API backend

As a quick example, let's step through how you might setup http://api.data.gov/google/whatever to route to http://maps.googleapis.com/whatever as an API backend (but for your own case, you can imagine your agency's API taking the place of this Google example):

1. Login to the api.data.gov admin. (Don't have access? If your agency is interested in using api.data.gov, [contact us](https://api.data.gov/contact/#contact)).
2. In the top menu, navigate to the "Configuration" menu and pick "API Backends".
3. Click the "Add API Backend" button.
4. Here's how you would fill out the form to proxy http://api.data.gov/google/whatever to http://maps.googleapis.com/whatever as an example API backend:
  ![API backend example configuration](images/api_backend_example.png)
  * *Note:* Be sure to add a server to the "Backend" section with the "Add Server" section, in addition to filling out the "Backend Host" field under the "Host" section. In most cases, these will be the same value, but they may differ depending on load balancing or virtual host configuration on your API backend.
5. Save your changes.
6. In order for your changes to go live, the must be published. Currently, publishing is restricted to the api.data.gov, so [contact us](https://api.data.gov/contact/#contact) and we'll get your API backend changes published.
  * *Note:* Allowing you to publish your own changes is on our roadmap. Follow [this ticket](https://github.com/18F/api.data.gov/issues/56) for updates.

## Securing your API backend

For production use, you likely don't want your actual API backend exposed to the public (doing so would allow users to bypass rate limits and API key requirements if they were to discover your backend's endpoint). It is therefore recommended that you restrict access to your API backend so that only api.data.gov's servers can access it.

There are a variety of ways to restrict access. One of the common approaches is to only allow api.data.gov's server IP addresses to access your API backend. Here's a few general examples of how to restrict access by IP addresses to get you started:

*Note:* These examples use `1.2.3.4` and `1.2.3.5` as example IPs. [Contact us](https://api.data.gov/contact/#contact) directly for the real api.data.gov IP addresses in use (and if we ever add or change IP addresses, we'll be sure to give you ample notification).

* Apache
  ```
  Order deny,allow
  Deny from all
  Allow from 1.2.3.4
  Allow from 1.2.3.5
  ```

* Nginx
  ```
  allow 1.2.3.4;
  allow 1.2.3.5;
  deny all;
  ```

* Firewall
  ```
  iptables -A INPUT -m state --state NEW -m tcp -p tcp --src 1.2.3.4 --dport 443 -j ACCEPT
  iptables -A INPUT -m state --state NEW -m tcp -p tcp --src 1.2.3.5 --dport 443 -j ACCEPT
  iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 443 -j DROP
  ```

* Application
  * You could also implement this type of access control in your API application. Just be sure you check the actual IP address of the connection, and do not use a function that parses the `X-Forwarded-For` header.

## Filtering analytics data for just your APIs

In the admin analytics, you can filter the results to only view API usage data you're interested in. The filtering mechanism uses [Lucene's query syntax](http://www.lucenetutorial.com/lucene-query-syntax.html). This syntax, while powerful, can be non-obvious. It's on our roadmap to improve this interface and experience, but in the meantime, here's a few quick tips to efficiently find what you're looking for:

- Use prefix wildcards: `request_path:\/nrel\/alt-fuel-stations*`
  - Using the `request_path` field will provide you faster query results than using `request_url`.
  - You can perform wildcard queries, but wildcards must **not** be in quotes. When not inside quotes, then forward-slashes need to be escaped with back-slashes. This means wildcard queries with paths will almost always use `\/` in place of the typical `/` (a forward-slash by itself gets interpreted as a regex).

## Caching API responses

*Note:* Caching is currently disabled on api.data.gov. We hope to have it re-enabled soon. Follow [this issue](https://github.com/18F/api.data.gov/issues/55) to find out when it will be re-enabled.

api.data.gov can serve as an HTTP caching layer to prevent repetitive requests from hitting your API backend. To enable caching, your API must return HTTP headers to control the cache duration. View the [HTTP header documentation](http://nrel.github.io/api-umbrella/docs/caching/) for details on which cache headers are supported.

## Setting up per-user rate limits

You can manage a specific API user's rate limits if you wish to grant an individual user higher limits than what your API provides by default.

1. In the top menu, navigate to the "Users" menu and choose "API Users".
2. Find the API user you wish grant higher rate limits to, and click to edit the account.
3. Under the "Rate Limiting" section choose "Custom rate limits" for the "Rate Limit" field.
4. Add your custom rate limits:
  ![User rate limits example](images/user_rate_limits.png)
  * *Note:* If you're allowing a user a higher hourly rate limit, we typically recommend also keeping a short duration rate limit in place too (for example, a per-second or per-15 second limit). This ensures that a user can't flood your server with all of their hourly requests every hour.
5. Save the user. Their higher rate limits should immediately be in place.

## Defining custom settings for specific URLs or specific types of requests

You may want to assign different rate limits, permission requirements, or other settings for only a specific part of your API. This could include treating `POST` requests differently from `GET` requests, or treating requests to `/foo` differently than requests to `/bar`.

Inside the API Backend configuration, this is under the "Sub-URL Request Settings" section. This allows you to override your default backend configuration settings for certain types of URLs. So you might define different API key requirements for POST requests, different rate limits for all your apis under a certain path (eg, `/whatever/*` get rate limited differently), and so on. Here's an example of how you might setup a role requirement for any POST requests under `/whatever*`:

![screen shot 2014-07-16 at 1 13 39 pm](https://cloud.githubusercontent.com/assets/12112/3604148/55bfcf6a-0d1d-11e4-9952-ad5e9d8bf19e.png)

## Embedding the API key signup form on your own documentation site

If you are using the api.data.gov service, but maintain your own developer hub for documentation, you can embed the API key signup form on your own website. You can view the necessary code snippet and an example of this in action on this [demo page](http://jsfiddle.net/nickblah/Vvk7P/3/).

*Note:* This is a new feature we're rolling out, so for now, please [contact us](https://api.data.gov/contact/#contact) if you would like to use it. We can help you setup the couple of necessary configuration options in the snippet for use on your own site.

## How to post an alert box on api.data.gov and on the individual documentation pages to notify users of upcoming status changes.

Edit the source of your documentation page (for example, [source/docs/nrel/index.md.erb](https://github.com/18F/api.data.gov/blob/master/source/docs/nrel/index.md.erb)). Add a snippet like this to the top of the page below the front-matter (below the last `---` line):

```html
<div class="alert alert-danger">
  <strong>Upcoming Downtime</strong> Agency X's APIs will be inaccessible Saturday, August 9th from 8AM - 9AM ET. We apologize for the inconvenience. <a href="mailto:contact@agency.gov">Contact us</a> with any questions.
</div>
```

If you need to repeat this downtime message across several different documentation pages, using a [Middleman partial](http://middlemanapp.com/basics/templates/#partials) is recommended.

This downtime alert will look like this:

![Downtime alert example](images/downtime_example.png)