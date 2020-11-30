The `merchdocs` and `devdocs` repositories evolved separately and have different levels of complexity. Although they are similar, sometimes there's a slight difference in syntax and rules.  We make note whenever the requirements differ between the two. 

## Contents
Step 1: Redirects
Step 2: Bulleted lists
Step 3: Relative links
Step 4: Absolute links
Step 5: Reference links
Step 6: Heading levels
Step 7: Anchors
Step 8: Linting rules
Step 9: Commit your changes

## Tutorial

### Step 1: [Redirects](#step-1-redirects)

1. In the Explorer pane on the left, find the marketing/dotdigital folder and open the engagement-cloud.md file.
1. Find the redirect in the metadata section at the top of the page.<br />This client-side redirect was added because the file was moved to a different folder.

```
---
title: dotdigital Engagement Cloud
redirect_from:
 /marketing/engagement-cloud.html
---
```

If you ever need help with redirects, don't hesitate to reach out to someone on our Documentation team for help.

### Step 2: [Bulleted lists](#step-2-bulleted-lists)

In the `merchdocs` implementation of Markdown, a hyphen followed by one space represents a bullet. However, when working in the `devdocs` repository, a bullet must be followed by two spaces. In fact, `merchdocs` also accepts a double space after a bullet, as long as the same spacing is used for all bullets in the topic. 

```
- [Chat with customers]({% link marketing/dotdigital/chat.md %})
- [Customize email campaigns][2]
- [Import contacts][3]
- [Add logic][4]
- [Automate campaigns][5]
- [Schedule campaigns][6]
- [Generate reports]({% link reports/customer-engagement.md %})

```

Another rule about bulleted (unordered) lists is that there must be a blank line before and after the list.  Each bullet at the root level starts at the beginning of the line. Thereafter, bulleted lists can be nested in any type of list. In the published topic, the bullet style changes from solid to open circle, and then to a square, depending on the indentation level. 

The “Changes in the latest release” section is included for every bundled extension and should be updated as needed for each release. This bulleted list has a special style that replaces the standard bullet with an inline image of a checkmark for "Features" and "Enhancements". You can keep the content "as is" if there’s nothing new to add for the upcoming release.

The `{:.fix}` directive references a CSS style in the user guide theme. The “Changes in the latest release” section is the only place where you will use this special format.

```
- {:.fix}Features
  - PageBuilder support: Engagement Cloud pages and forms can be embedded in any storefront page.
  - Diagnostic alerts: New diagnostic system alerts available through in-app system messages and email notifications.
- {:.fix}Enhancements
  - Newsletter subscription email captured server-side after submit to support PageBuilder forms integration.
  - Abandoned cart program listing includes those with a status of ‘Draft’ or ‘Deactivated’
  - Content security policy allowlist includes specific dotdigital domains.
```

### Step 3: [Relative links](#step-3-relative-links)

### Step 4: [Absolute links](#step-4-absolute-links)

### Step 5: [Reference links](#step-5-reference-links)

### Step 6: [Heading levels](#step-6-heading-levels)

### Step 7: [Anchors](#step-7-anchors)

### Step 8: [Linting rules](#step-8-linting-rules)

### Step 9: [Commit your changes](#step-9-commit-your-changes)
