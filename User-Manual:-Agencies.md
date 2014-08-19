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

## Caching API Responses

*Note:* Caching is currently disabled on api.data.gov. We hope to have it re-enabled soon. Follow [this issue](https://github.com/18F/api.data.gov/issues/55) to find out when it will be re-enabled.

api.data.gov can serve as an HTTP caching layer to prevent repetitive requests from hitting your API backend. To enable caching, your API must return HTTP headers to control the cache duration. View the [HTTP header documentation](http://nrel.github.io/api-umbrella/docs/caching/) for details on which cache headers are supported.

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

![Downtime alert example](downtime_example.png)