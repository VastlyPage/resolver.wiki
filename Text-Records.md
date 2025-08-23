## Tutorial: How to Add Text Records to Your .hl Domain
In this tutorial we will be covering how to setup your .hl domain so you can serve content on the Hyperliquid Internet. We need to own a .hl name before we proceed. In the meantime, you can read along to understand the system.

1. Go to https://app.hlnames.xyz/ and search for your domain
<img alt="image" src="https://github.com/user-attachments/assets/448a4e81-3606-4e17-8167-4c001f23732c" />
2. Then, expand the Text Records
<img alt="image" src="https://github.com/user-attachments/assets/9739a737-68e3-4b8d-a9fe-34997f769afa" />
3. Click the Edit button
<img alt="image" src="https://github.com/user-attachments/assets/f177ac9b-a2cc-44d4-9161-5f83450c911e" />
Here, you will be able to add or edit a key and its value.
<img alt="image" src="https://github.com/user-attachments/assets/67b560a2-e874-4488-9b8c-1b869d270f09" />
4. When you're done with editing your domain text records, you can click the Update Record button. This will prompt you to sign a new HyperEVM transaction.
<img alt="image" src="https://github.com/user-attachments/assets/35e1302e-ea9d-4a3e-ae6e-8ccf607d04a9" />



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