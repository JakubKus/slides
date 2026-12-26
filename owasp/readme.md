See this presentation on: https://jakubkus.github.io/slides/owasp


OWASP in practice:
From a simple redirect to real-world hacks.

About me.
Hi, my name is `Jakub Kuś` 👋.
Fullstack Developer - most often I use React and Node (Express/Koa).
NOT a security specialist/pentester - just learned some basics.
First time on stage 🐣.

source: https://wiki.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf.

source: https://lubimyczytac.pl/ksiazka/4908204/bezpieczenstwo-aplikacji-webowych.
NOT SPONSORED!

source: https://top10.owasp.org/2025.

XSS - Cross-site scripting.
(OWASP Top 5 - Injection).

Types of xss attacks.
source: https://owasp.org/www-community/Types_of_Cross-Site_Scripting.

Stored Server XSS (1/4).
The code.
Attack result.
Fix - escape dangerous characters like `<, >, ', "`.

Stored Client XSS (2/4).
The code.
Attack result.
Fix - use `textContent` instead of `innerHTML`.

Stored Client XSS (2/4).

Reflected Server XSS (3/4).
The code.
Attack result.
Fix - escape dangerous characters like `<, >, ', "`.

Reflected Client XSS (4/4).
The code.
Attack result.
Fix - use `textContent` instead of `innerHTML`.

XSS prevention summary:
Escape dangerous characters like `<, >, ', "`.
Use `textContent` instead of `innerHTML`.

SQLI - SQL Injection.
(OWASP Top 5 - Injection).

The code.
Attack input - sign in as an admin.
Attack result.
Fix: use `parameterized queries` or `Query builder` or `ORM`.

Not obvious attack vector.

Open Redirect.
(OWASP Top 1 - Broken Access Control).

The code.
Fix - sanitize the url.
`createSafeNext` basic white list implementation.

Processing user urls - my recommendation.

Facebook case (2013).
source: https://web.archive.org/web/20160304013410/http://www.nirgoldshlager.com/2013/02/how-i-hacked-facebook-oauth-to-get-full.html.

Nostalgia alert 📢.

Step 1/4:
Facebook uses OAuth in their apps.

Step 2/4:
Fb app passes state but it doesn't allow redirecting it to any domain.

Step 3/4:
He finds he can pass fb sub-domain - `touch.facebook.com`
as `?next=` param with his own `testestestte` fb app.

So it’s possible to get `access token` of any user who clicks
the link and then submits the dialog.

Step 4/4: 💀.
So... basically you can skip the access modal and
get full account control by just single url click.

Uber case (2017).
source: https://hackerone.com/reports/202781.
(not a real photo).

Steps.
Attacker link → `Fb OAuth` → Uber login page → Uber logout page → Attacker (via referer).

CSRF - Cross-Site Request Forgery.
(OWASP Top 1 - Broken Access Control).

The code.
Form on attacker site with POST `simple request`.
Request as a user authenticated on the server.
Attack result.
Fix: use `CSRF tokens`.
(or teach users to not open scam sites 🙃).

Wordpress case (2019):
CSRF + XSS.
source: https://www.sonarsource.com/blog/wordpress-csrf-to-rce.

Step 1/6:
Lure - get a logged-in admin to visit the attacker's page.
source: tenor.com.
Step 2/6:
CSRF comment - The page (attacker.com) auto-posts
a comment to the website via form.

Step 3/6:
Sanitizer flaw - comment posted by attacker (as admin)
is routed through the weaker filter.
1 - check if user is admin (`true`).
2 - check if nonce is correct (`false`, attacker didn’t prepare one).
3 - Actual flaw, this filter is more permissive than (4) and accepts extra HTML.
4 - Less permissive filter, accepts only basic HTML.

Step 4/6:
Attribute breakout - The `<a>` tag SEO rewrite joins attributes unescaped.
It allows injecting a stored XSS.
So this.
Turns into this.

Step 5/6:
Invisible trigger - Iframes are not protected by `X-Frame-Options`.
It allows a hidden cursor-following iframe on attacker’s page
to fire the XSS in the admin's session.
← Just an example. In real attack
it would be invisible and pointing
on a comment with `onmouseover`.

Step 6/6:
RCE - The evil script edits theme’s public .php file
directly from a dashboard to insert a backdoor.

Summary:
Lure admin to attacker.com.
Post comment as admin.
Abuse weaker sanitization for admins.
Abuse attribute rewrite.
Trigger `onmouseover` via unprotected iframe.
Insert backdoor to theme via script.
You’ve got full code execution 🎉.

SSRF - Server-side request forgery.
(OWASP Top 1 - Broken Access Control).

Google has translate the page function.
source: google.com.
And it takes the page address as a subdomain.

The code.
Attack result - `ElasticSearch` query execution.
Url used: /api/translate?url=http://127.0.0.1:9200/users/_search.
Fixes:
Add auth in internal services.
Internal != trusted.
Isolated environment.
e.g containers, serverless.

Github case (2017):
SSRF + CR-LF Injection.
source: https://blog.orange.tw/posts/2017-07-how-i-chained-4-vulnerabilities-on.

Case context.
GitHub Enterprise Server (GHES) can be self-hosted.
You can create a webhook on:
`https://<host>/<user>/<repo>/settings/hooks/new`.
When creating a webhook, you can pass payload url
which will get called on specific GIT command.

Step 1/6:
GHES was using `faraday` lib (`Ruby`) which only blacklisted addresses.
In Linux address `0` is localhost, so `http://0/` worked.
Fun fact, you could use http://0:9200/_shutdown to disable `ElasticSearch`.

Step 2/6:
There was `Graphite` (real-time graphing system) running on port `:8000`.
If you pass url there, it would fetch it and process the result.

Step 3/6:
CR-LF injection: `%0D%0A` is URL encoded version of `\r\n` (newline characters).
← It may look like a not big deal, but it will
allow us to send any Memcached queries.

Step 4/6:
Smuggle Memcached protocol.
Memcached syntax for key-value pair:
`set <key> <flags> <expiry> <bytes_number>` \r\n.
`<value>`.
`set githubproductionsearch/queries/code_query:857b...6256:v3:count 0 60 ${marshal_code.length}` \r\n.
`${marshal_code}`.
source: tenor.com.

Step 5/6:
Marshal in Ruby is like `JSON.parse/stringify` in JS.

Step 6/6:
Full RCE url 🎉.
source: https://www.youtube.com/watch?v=GoO7_lCOfic.

Full url breakdown.
Summary.
`http://0/` → `Graphite` → CR-LF → Memcached → Insert Marshal → RCE.

If you were to remember just one thing from
this presentation, let it be this:
`NEVER TRUST USER INPUT`.

Thank you! 🙏
Questions? ❓
Sometimes I tweet at: `@jakubkus_`.
You can get slides here: slides.com/jakub_kus 🎞️.
More about me: jakubkus.com 👨‍💻.
