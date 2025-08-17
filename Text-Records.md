## Tutorial: How to Add Text Records to Your .hl Domain

## A Record
In web2, you might be familiar with A record available in most Domain Name Servers. An A record inside a domain holds an IPv4 address, which is like a detailed home address of a server while your domain is its alias.

## AAAA Record
IPv4 depletion has been anticipated since 1980. Thus, the creation of IPv6. With A record, you can point a domain to an IPv4. However, with AAAA record, you can point a domain to an IPv6 address.

## CID Record
CID here means Content ID, which is a concept made popular by the IPFS project. Basically, instead of pointing a domain to an IP address you can directly point your domain into a content.

## CNAME Record
Canonical Name (also known as CNAME) is a way that we define alias from one domain to another.

## REDIRECT Record
A REDIRECT record allows you to temporarily redirect traffic coming onto your .hl domain to anywhere on the internet. Whether it is another domain or a completely new path, anything's possible.

## MIRROR Record
With CNAME, you can expand a hostname into another hostname. How about expanding a .hl domain into a full URL? Well, it is possible to do so by using the MIRROR record.

For example, visiting `https://docs.hl/` is equivalent to visiting `https://hyperliquid.gitbook.io/hyperliquid-docs/`.
This is still an experimental feature that we're working on, so stay tuned.

## ROUTES Record
With ROUTES record, you can divide which origin respond to a static/dynamic path while still maintaining a single .hl domain. For example:

`https://testooor.hl/pathA` becomes `https://example.com/pathA`
`https://testooor.hl/pathB` becomes `https://example2.com/pathB`

This feature is still in active development, please do NOT use it in production.