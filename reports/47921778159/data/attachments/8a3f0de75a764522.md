# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: login/login.spec.ts >> TC-LOGIN-04: Invalid username + password
- Location: tests/login/login.spec.ts:96:5

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator: locator('.error')
Timeout: 5000ms
- Expected  - 1
+ Received  + 3

- The username and password could not be verified.
+
+ 			An internal error has occurred and has been logged.
+ 		

Call log:
  - Expect "toHaveText" with timeout 5000ms
  - waiting for locator('.error')
    14 × locator resolved to <p class="error">↵⇆⇆⇆An internal error has occurred and has been l…</p>
       - unexpected value "
			An internal error has occurred and has been logged.
		"

```

```yaml
- link:
  - /url: admin.htm
  - img
- link "ParaBank":
  - /url: index.htm
  - img "ParaBank"
- paragraph: Experience the difference
- list:
  - listitem: Solutions
  - listitem:
    - link "About Us":
      - /url: about.htm
  - listitem:
    - link "Services":
      - /url: services.htm
  - listitem:
    - link "Products":
      - /url: http://www.parasoft.com/jsp/products.jsp
  - listitem:
    - link "Locations":
      - /url: http://www.parasoft.com/jsp/pr/contacts.jsp
  - listitem:
    - link "Admin Page":
      - /url: admin.htm
- list:
  - listitem:
    - link "home":
      - /url: index.htm
  - listitem:
    - link "about":
      - /url: about.htm
  - listitem:
    - link "contact":
      - /url: contact.htm
- paragraph: Welcome John Smith
- heading "Account Services" [level=2]
- list:
  - listitem:
    - link "Open New Account":
      - /url: openaccount.htm
  - listitem:
    - link "Accounts Overview":
      - /url: overview.htm
  - listitem:
    - link "Transfer Funds":
      - /url: transfer.htm
  - listitem:
    - link "Bill Pay":
      - /url: billpay.htm
  - listitem:
    - link "Find Transactions":
      - /url: findtrans.htm
  - listitem:
    - link "Update Contact Info":
      - /url: updateprofile.htm
  - listitem:
    - link "Request Loan":
      - /url: requestloan.htm
  - listitem:
    - link "Log Out":
      - /url: logout.htm
- heading "Accounts Overview" [level=1]
- table:
  - rowgroup:
    - row "Account Balance* Available Amount":
      - columnheader "Account"
      - columnheader "Balance*"
      - columnheader "Available Amount"
  - rowgroup:
    - row "12345 -$3130.00 $0.00":
      - cell "12345":
        - link "12345":
          - /url: activity.htm?id=12345
      - cell "-$3130.00"
      - cell "$0.00"
    - row "12456 $30.45 $30.45":
      - cell "12456":
        - link "12456":
          - /url: activity.htm?id=12456
      - cell "$30.45"
      - cell "$30.45"
    - row "12567 $100.00 $100.00":
      - cell "12567":
        - link "12567":
          - /url: activity.htm?id=12567
      - cell "$100.00"
      - cell "$100.00"
    - row "12678 -$100.00 $0.00":
      - cell "12678":
        - link "12678":
          - /url: activity.htm?id=12678
      - cell "-$100.00"
      - cell "$0.00"
    - row "12789 $100.00 $100.00":
      - cell "12789":
        - link "12789":
          - /url: activity.htm?id=12789
      - cell "$100.00"
      - cell "$100.00"
    - row "12900 $0.00 $0.00":
      - cell "12900":
        - link "12900":
          - /url: activity.htm?id=12900
      - cell "$0.00"
      - cell "$0.00"
    - row "13011 $100.00 $100.00":
      - cell "13011":
        - link "13011":
          - /url: activity.htm?id=13011
      - cell "$100.00"
      - cell "$100.00"
    - row "13122 $1100.00 $1100.00":
      - cell "13122":
        - link "13122":
          - /url: activity.htm?id=13122
      - cell "$1100.00"
      - cell "$1100.00"
    - row "13233 $0.00 $0.00":
      - cell "13233":
        - link "13233":
          - /url: activity.htm?id=13233
      - cell "$0.00"
      - cell "$0.00"
    - row "13344 $1231.10 $1231.10":
      - cell "13344":
        - link "13344":
          - /url: activity.htm?id=13344
      - cell "$1231.10"
      - cell "$1231.10"
    - row "22335 $100.00 $100.00":
      - cell "22335":
        - link "22335":
          - /url: activity.htm?id=22335
      - cell "$100.00"
      - cell "$100.00"
    - row "22446 $100.00 $100.00":
      - cell "22446":
        - link "22446":
          - /url: activity.htm?id=22446
      - cell "$100.00"
      - cell "$100.00"
    - row "22668 $100.00 $100.00":
      - cell "22668":
        - link "22668":
          - /url: activity.htm?id=22668
      - cell "$100.00"
      - cell "$100.00"
    - row "22890 $100.00 $100.00":
      - cell "22890":
        - link "22890":
          - /url: activity.htm?id=22890
      - cell "$100.00"
      - cell "$100.00"
    - row "23001 $100.00 $100.00":
      - cell "23001":
        - link "23001":
          - /url: activity.htm?id=23001
      - cell "$100.00"
      - cell "$100.00"
    - row "23112 $100.00 $100.00":
      - cell "23112":
        - link "23112":
          - /url: activity.htm?id=23112
      - cell "$100.00"
      - cell "$100.00"
    - row "25998 $0.00 $0.00":
      - cell "25998":
        - link "25998":
          - /url: activity.htm?id=25998
      - cell "$0.00"
      - cell "$0.00"
    - row "26442 $100.00 $100.00":
      - cell "26442":
        - link "26442":
          - /url: activity.htm?id=26442
      - cell "$100.00"
      - cell "$100.00"
    - row "26664 $110.00 $110.00":
      - cell "26664":
        - link "26664":
          - /url: activity.htm?id=26664
      - cell "$110.00"
      - cell "$110.00"
    - row "26775 $100.00 $100.00":
      - cell "26775":
        - link "26775":
          - /url: activity.htm?id=26775
      - cell "$100.00"
      - cell "$100.00"
    - row "54321 $1351.12 $1351.12":
      - cell "54321":
        - link "54321":
          - /url: activity.htm?id=54321
      - cell "$1351.12"
      - cell "$1351.12"
    - row "Total $1692.67":
      - cell "Total"
      - cell "$1692.67"
      - cell
  - rowgroup:
    - row "*Balance includes deposits that may be subject to holds":
      - cell "*Balance includes deposits that may be subject to holds"
- list:
  - listitem:
    - link "Home":
      - /url: index.htm
    - text: "|"
  - listitem:
    - link "About Us":
      - /url: about.htm
    - text: "|"
  - listitem:
    - link "Services":
      - /url: services.htm
    - text: "|"
  - listitem:
    - link "Products":
      - /url: http://www.parasoft.com/jsp/products.jsp
    - text: "|"
  - listitem:
    - link "Locations":
      - /url: http://www.parasoft.com/jsp/pr/contacts.jsp
    - text: "|"
  - listitem:
    - link "Site Map":
      - /url: sitemap.htm
    - text: "|"
  - listitem:
    - link "Contact Us":
      - /url: contact.htm
- paragraph: © Parasoft. All rights reserved.
- list:
  - listitem: "Visit us at:"
  - listitem:
    - link "www.parasoft.com":
      - /url: http://www.parasoft.com/
```

# Test source

```ts
  1  | import { expect, Locator, Page } from "@playwright/test";
  2  | 
  3  | export class LoginPage {
  4  | 
  5  |     protected readonly page: Page;
  6  |     protected readonly usernameInput: Locator;
  7  |     protected readonly passwordInput: Locator;
  8  |     protected readonly loginButton: Locator;
  9  |     protected readonly loginValidation: Locator;
  10 | 
  11 |     constructor(page: Page) {
  12 | 
  13 |         this.page = page;
  14 | 
  15 |         this.usernameInput = page.locator('[name="username"]');
  16 |         this.passwordInput = page.locator('[name="password"]');
  17 |         this.loginButton = page.getByRole('button', { name: 'Log In' });
  18 |         this.loginValidation = page.locator('.error')
  19 |     }
  20 | 
  21 |     async verifyLoginButtonIsVisible() {
  22 |         await expect(this.loginButton).toBeVisible();
  23 |     }
  24 | 
  25 |     async login(username: string, password: string) {
  26 | 
  27 |         await this.usernameInput.fill(username);
  28 |         await this.passwordInput.fill(password);
  29 |         await this.loginButton.click();
  30 |     }
  31 | 
  32 |     async validateInvalidUserNameOrAndPassword(){
> 33 |         await expect(this.loginValidation).toHaveText('The username and password could not be verified.');
     |                                            ^ Error: expect(locator).toHaveText(expected) failed
  34 |     }
  35 | }
```