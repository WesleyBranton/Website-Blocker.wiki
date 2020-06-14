The Website Blocker add-on allows you to block access to specific websites. Creating a new blocking rule can be done using the add-on options.

The add-on options can be accessed a variety of ways. If you see the Website Blocker icon button in your Firefox toolbar at the top of the browser, clicking on it should open the options. If you don't see that icon, you can press the menu button (three lines button) in the top-right corner of Firefox and select Add-ons. The add-on list should have Website Blocker on it. Press the three dotted button next to the Website Blocker and select Options.

To efficiently and correctly make a blocking rule, you should make sure that you fully understand the anatomy of a website URL. This will help you to ensure that you are making the correct rules. To learn more, please refer to the [Anatomy of a URL](https://github.com/WesleyBranton/Website-Blocker/wiki/Anatomy-of-a-URL) page on this wiki.

The Website Blocker add-on also supports to use of wildcards (`*`) to block multiple items matching a certain pattern. To learn more about wildcards and how to use them, please refer to the [Using wildcards](https://github.com/WesleyBranton/Website-Blocker/wiki/Using-wildcards) page on this wiki.

The add-on provides 4 different types of blocking rules, which are outlined in further detail below:

## Block domain
Blocking a domain is the default blocking rule. This allows you to block every page on a specific domain or subdomain. For example, you could block `example.com`. However, you could still access `www.example.com`.

## Block domain & all subdomains
This rule will block every page on a specific domain and all of the subdomains associated with it. To create this rule, you only need to supply the domain. For example, blocking `example.com` would also block access to `www.example.com`.

## Block a specific page
This rule allows you to block only a specific page on a specific website and any subpages. For example, blocking `example.com/help` would also prevent you from accessing `example.com/help/contact` but not `example.com/about`.

## Fully custom
This functionality is recommended for advanced users only. It allows you to create your own custom URL rule. Any page(s) or website(s) that match that rule will be blocked.

A fully custom rule must included the protocol and domain, both of which can be wildcards. It can also include subdomains, a path, parameters or fragment.