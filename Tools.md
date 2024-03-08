The following is a list of useful free tools I've discovered implementing CSP.

The main tools for scoping the whitelist policy seem to function as browser extensions. You install these extension and manually browse your web application and they will identify all the scripts sources and build out the appropriate CSP policy to allow their use.

[Content Security Policy Generator](https://chromewebstore.google.com/detail/content-security-policy-c/ahlnecfloencbkpfnpljbojmjkfgnmdc) by csper.io

[Firefox Version](https://addons.mozilla.org/en-US/firefox/addon/csp-generator/)

Csper has 3 products to help with CSP.

1. Report Collector (this is a uri endpoint which collects all your CSP Report-only headers, classifies them and lets you allow/block them). This is the paid part of the product. The idea is you add CSP-Report headers to your server and all your end users will send any CSP errors to this server. This lets you slowly build out your CSP Policy. You review allow/block until you're confident CSP won't break your site, then swap from Report to the enforcement CSP headers.

2. Policy Generator. This is the free extensions listed above. It modifies the servers HTTP responses by inserting Report-Only CSP headers. This way it is able to see all the policy violations and build out the CSP policy. They recommend doing this to get an initial baseline so you can then rollout your CSP Report-only headers to your server to fully build the policy.

3. Policy Evaluator. Free and will scan your servers CSP policy and offer recommendations. 

Another notable variants:

[Report URI](https://report-uri.com/) Report URI has a free Report Collector which stores data for 90 days, 10,000 reports and 3 domains.

[Content Security Policy Generator by RapidSec firefox extension](https://addons.mozilla.org/en-US/firefox/addon/content-security-policy-gen/) Essentially does what the Csper extension does. They also have a paid collector service.


