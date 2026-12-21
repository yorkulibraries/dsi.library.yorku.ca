# Configuring subscription settings

!!! info

    **Last updated:** December 20, 2026 for OJS 3.5.0-7

Instructions for configuring subscription settings and toggling Open Access for older issues are now covered in PKP's guide [Managing Subscriptions and Payments in OJS and OMP](https://docs.pkp.sfu.ca/payments-subscriptions/en/).

## IP ranges in institutional subscriptions

!!! info

    **Last updated:** December 20, 2026 for OJS 3.5.0-7

The most common reason for contacting YDJ for help with subscriptions is because you get an error message when inputting IP addresses for institutional subscriptions. Thankfully, you can deal with this yourself if you know the syntax required. You should use the information in this guide to make sure you input IP addresses correctly before escalating to YDJ.

OJS has very specific requirements for IP address syntax, and the on-page guidance in the subscription module isn’t adequate if you don’t know how IP addresses work. This guide explains the syntax of IP addresses and the specific ways OJS wants you to enter them. **Don’t worry**, you don’t need to understand how IP addresses work, only what they should look like.

In general, when inputting IP addresses for an institutional subscription, you should:

1. Make sure that you are using [valid entry format](#valid-entry-format), and
2. Look out for [hidden problems](#hidden-problems-and-their-solutions).

### OJS requirements for IP addresses 

In many cases, the syntax of the IP addresses provided by the subscribers doesn’t exactly match OJS’ input requirements. This means you must edit the syntax of the IP addresses for OJS to accept them. This is quite simple when you know what you’re looking for. 

!!! info

    Technically, there are two types of IP addresses, IPv4 and IPv6. An IPv4 address will look something like `172.16.254.1`. An IPv6 address will look something like `2001:0db8:85a3:0000:0000:8a2e:0370:7334`.

    OJS can only handle IPv4. IPv6 is relatively rare. If you do get an IPv6 address from a subscriber, see [Appendix: IPv4 and IPv6](#appendix-ipv4-and-ipv6), below. Otherwise, these instructions assume we’re talking about IPv4. 

#### Valid entry format

Here are the rules for valid entries:

- You can enter one or more of the following in the “IP ranges” field for institutional subscriptions (details on syntax provided below): 

    - Individual IP address (eg. `142.58.103.1`) 
    - IP range (eg. `142.58.103.1 - 142.58.103.4`) 
    - IP address with wildcard (eg. `142.58.*.*`) 
    - IP address with CIDR (eg. `142.58.103.1/24`) 

- Each entry should be entered on its own line 
- There should not be any extra characters that aren’t part of a valid entry, including extra spaces for punctuation at the end of a line 
- You may have multiple instances of each entry type 
- Entries may overlap without causing an error 

If you still have errors when submitting what looks like a valid input, you should see [hidden problems](#hidden-problems-and-their-solutions) below for two special cases that frequently cause problems. 

#### Syntax: individual IP address 

An **individual IP address** takes the format `x.x.x.x`, where x “must be a decimal value between 0 and 255” (IBM). There are four segments. There are no spaces before or after the periods. For example, `142.48.103.1`.

#### Syntax: IP range 

An **IP range** covers all addresses between the two bounds (inclusive). It is expressed as two IP addresses with a space, dash, and space between them. For example, `142.58.103.1 - 142.58.103.4`, which covers the addresses _between_ `142.58.103.1` and `142.58.103.4` (inclusive).

The range can span multiple segments of the IP address. For example, `142.58.103.0 - 142.58.104.255`. This example covers all addresses between `142.58.103.0` and `142.58.103.255`, _and_ between `142.58.104.0` and `142.58.104.255` (inclusive). 

OJS can only take ranges between two full IP addresses and not within an IP address. For example, `198.96.32 - 39.0` is _not_ valid input.

#### Syntax: wildcard 

A **wildcard** covers all values between 0 and 255 in that position. It is expressed as an IP address with an asterisk in one or more positions. For example, `142.58.*.*`. That wildcard covers everything from `142.58.0.0` and `142.58.255.255` (inclusive). 

#### Syntax: IP address with CIDR 

An **IP address** with CIDR takes a single IP address followed by a slash and some digits. For example, `192.75.18.0/24`.

### Synonyms 

IP ranges and wildcards _may_ be synonymous, and this may help you troubleshoot the best way to enter a subscriber’s information. For example, `142.58.103.0 - 142.58.103.255` is equivalent to `142.58.103.*`.

### Proxy addresses 

Subscribers will often identify a single IP address or range as being for their proxy server. In OJS, you do not need to enter the proxy address differently – just add it to the other entries. 

The IP address for the proxy will likely fall within one of the other IP ranges provided. You may choose to enter the individual proxy address even if it falls within a range, just to be on the safe side – this is fine and will not cause an error. For example:  
`142.58.103.0 - 142.58.103.255`  
`142.58.103.108`

## Hidden problems and their solutions

Most errors editors report to YDJ have to do with impercetible character inputs. These seem generally to be caused by automatic word processing and when information is copied and pasted into email (especially Outlook).

You can preempt both of these problems by retyping the IP addresses (in the proper format, as above) rather than copying and pasting them from an email.

### Wrong dash type 

This means the dash in an IP range is the wrong type. It may _look_ the same, but OJS reads it as an unexpected and invalid character type, so it will return a generic error. 

This is likely to happen when ranges are shared by email (especially Outlook), because Microsoft will often automatically reformat a dash surrounded by spaces between two character strings as an _em_ dash, whereas OJS wants to see an _en_ dash.

**Solution**: retype all IP addresses rather than copying and pasting, or copy and paste the ranges into OJS then delete and replace all dashes. 

### Invisible characters 

Again, this is usually a function of copying and pasting from Outlook and usually appears at the end of a line. In most editors (including the OJS input field for IP addresses), these just look like spaces. Once again, these unexpected characters trigger a generic and unhelpful error message. 

**Solution**: retype all IP addresses rather than copying and pasting, or delete any trailing spaces before a line break. 

## Appendix: IPv4 and IPv6 

There are two forms of IP address: IPv4 and IPv6. OJS can accept IPv4 addresses but will return an error if you try to input IPv6 addresses. 

Again, here is an example of an IPv4 address: `172.16.254.1`

And here is an example of an IPv6 address: `
2001:0db8:85a3:0000:0000:8a2e:0370:7334`

Note the difference in: 

- the number of sections (4 vs. 8), 
- the separation between the sections (period vs. colon), and 
- the number/type of characters in each section (up to 3 digits vs. up to 4 alphanumeric characters). 

Subscribers almost always supply their IP addresses in IPv4 format. YDJ has rarely seen IPv6 addresses, and only then to supplement to IPv4 addresses. Because IPv6 is less common, you probably don’t need to worry about them. 

If you do receive both IPv4 and IPv6, the IPv4 addresses should provide the same information as IPv6 so you should be fine with just using the IPv4 versions. This is how we handled the case in which we received IPv6 previously. However, you should notify the subscriber that you can only input IPv4 and that they should let you know if the IPv6 is required.

If a subscriber requires IPv6, contact [contact YDJ](ydj-contact) for help. 