Wildcards can be used to block any value, specified by using the asterisk character (`*`). They can be used in the creation of any type of blocking rule.

To better explain how to use a wildcard, below are a few examples of different use cases for wildcards.

## Example 1
Maggie wants to block access to any `.com` website. This would allow her to connect to `wikipedia.org` or `canada.ca`, but not `youtube.com` or `example.com`. To do this, she could create a new rule using the **Block domain** mode in Website Blocker and enter `*.com` as a rule.

## Example 2
Barry wants to block access to any subdomain of the `example.com` domain. This means that he wouldn't be able to connect to `www.example.com` or `help.example.com`, but could still access `example.com`. To do this, he could create a new rule using the **Block domain** mode in Website Blocker and enter `*.example.com` as a rule.

## Example 3
Sandra is using a digital telephone book website. Each telephone number has it's one page that has a URL that looks like `https://telephonebook.com/phone/PHONE_NUMBER`. For example, the page for 1-800-123-4567 would be `https://telephonebook.com/phone/18001234567`.

She wants to block access to any number that starts with `1-800`. To do this, she could create a new rule using the **Fully custom** mode in Website Blocker and enter `https://telephonebook.com/phone/1800*` as a rule.

## Example 4
Jack is using the same digital telephone book website as Sandra (see Example 3). He want's to block access to any number that has `123` in it. For example, 555-123-9876 and 555-456-1239 would be blocked, but 555-124-3569 would be accessible still.

To do this, he could create a new rule using the **Fully custom** mode in Website Blocker and enter `https://telephonebook.com/phone/*123*` as a rule.

## Example 5
Olivia is also using the same digital telephone book website as Sandra and Jack (see Example 3). The website also lists fax machine numbers. Each fax machine number has a URL that looks like `https://telephonebook.com/fax/FAX_NUMBER`. For example, the page for 1-800-123-4567 would be `https://telephonebook.com/fax/18001234567`.

She wants to block access to any fax or phone numbers that end with a 0. To do this, she could create a new rule using the **Fully custom** mode in Website Blocker and enter `https://telephonebook.com/*/*0` as a rule.