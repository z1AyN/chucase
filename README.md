# chucase

a tiny firefox extension that shows every web page in lowercase.

it's one stylesheet and no javascript. it's purely cosmetic: the text underneath, what you type into forms and what you copy keep their real casing.

## try it

1. open `about:debugging#/runtime/this-firefox`
2. click **load temporary add-on** and pick `extension/manifest.json`

this lasts until firefox restarts.

## install it for good

firefox only keeps extensions that mozilla has signed. signing is free, and the extension doesn't have to be listed publicly:

1. zip the *contents* of `extension/` (`cd extension && zip -r ../chucase.zip .`)
2. upload it at <https://addons.mozilla.org/developers/> and choose **on your own** for distribution
3. download the signed `.xpi` and open it in firefox

needs firefox 142 or newer. to turn it off, use the switch in `about:addons`.

## what stays cased

- rich text editors (e.g. gmail's compose box). sites can read these back as displayed, so lowercasing them could change what you actually send.
- first letters or first lines that a site's own styling capitalises. covering these slowed busy pages down too much.
- text inside images, video and canvas (e.g. google docs)
- firefox itself: tab titles, menus, tooltips, and pages it blocks extensions on, such as `about:` pages and addons.mozilla.org

## known issue

a site's own code can read text as it's displayed (`innerText`), so it may see "buy now" where it expects "Buy Now". if something on a site stops responding, switch chucase off in `about:addons` and reload the page to check.
