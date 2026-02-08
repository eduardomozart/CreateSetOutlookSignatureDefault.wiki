Creating an email signature compatible with email clients is a very difficult challenge, often mirroring the difficulties faced in professional newsletter development. Most companies end up opting to create a static image rather than HTML signatures due to persistent template compatibility issues with email clients. Compatibility also varies significantly between different versions of the same software. Such discrepancies make it nearly impossible to achieve a truly "pixel-perfect" signature that looks identical for every recipient. 

The "simple" email signature is, in reality, a complex piece of web engineering constrained by outdated rendering engines and aggressive security filters. Given these hurdles, ranging from forced sanitization of code to unpredictable color inversions, the "[image-only](https://www.youtube.com/watch?app=desktop&v=9VagizlpHNc)" approach remains a popular, albeit imperfect, workaround to ensure visual consistency across the fragmented landscape of email clients.

## Sanitization

One of the primary hurdles is the aggressive sanitization performed by some email clients, such as the Outlook Web App (OWA). Modern email editors, such as those utilizing the RoosterJS library, implement [strict filtering rules](https://github.com/microsoft/roosterjs/blob/b373c89b1368b69ae1004624bad80f6100c05adb/packages/roosterjs-editor-dom/lib/htmlSanitizer/getAllowedValues.ts) to ensure security and interface consistency. In practice, this means OWA often disregards the ``background`` attribute within ``<table>`` elements and systematically removes CSS properties like ``background-image``, effectively breaking the intended design and functionality. For developers, this necessitates a return to "legacy" coding, where design elements must be simplified or flattened into static images to survive the sanitization process.

## Dark mode

The rise of Dark Mode has introduced a new layer of unpredictability. In these environments, HTML colors are often inverted automatically, and developers have minimal control over the transformation logic. For instance, Outlook Classic lacks robust CSS support to prevent these inversions. A template that renders perfectly in a light theme might become unreadable in Dark Mode as background and text colors shift in ways that clash with brand guidelines. In such cases, using an image for critical branding elements remains the most reliable solution to maintain visual integrity.

The complexity of Dark Mode extends far beyond simple color inversion. Email clients use three distinct rendering logic types: no change, partial inversion (only background), and full color inversion (swapping both text and backgrounds). The "Full Color Invert" method, used by clients like Outlook Classic and the Gmail iOS app, is particularly invasive because it can unintentionally turn a dark-themed design into a light one. Standard solutions like the ``@media (prefers-color-scheme: dark)`` query are not universally supported, leaving developers with little control over how their brand appears to a significant portion of their audience.

## Table layout

Beyond the fundamental rendering issues, developers face severe restrictions on the HTML structure itself. Unlike modern web development, email signatures often rely on archaic coding practices. For instance, layout stability is frequently only achievable using HTML ``<table>`` elements rather than modern ``<div>`` tags or Flexbox, as many clients strip out complex positioning styles.

## Fonts

Font consistency is notoriously difficult to maintain; clients like Outlook Classic are known to default to ``Times New Roman`` if a specific web-safe font stack is not meticulously defined in every table cell.

## Hyperlinks

A notable limitation exists within Outlook Classic: hyperlinks in signatures are frequently forced to be underlined by the client's internal rendering engine (the Word-based engine), regardless of the code's text-decoration settings. While a designer may wish for a clean, sleek aesthetic, major platforms like Gmail and Outlook often force underlines on links for security and usability reasons, ignoring inline CSS instructions such as ``text-decoration: none``. In some versions of Outlook, these enforced underlines may even appear in a bright blue color that clashes with the brand’s color palette, a behavior that is virtually impossible to override via code.

## Validation

The most efficient way to iterate on a signature design is to edit its source file directly in the local file system:

1. Create a placeholder signature in Outlook Classic and set it as the default for "New Messages".
2. Open Windows Explorer and navigate to: ``%AppData%\Microsoft\Signatures``
3. Find the ``.htm`` file corresponding to your signature. Open it with a code editor (like VS Code or Notepad++).
4. Once you save the file, simply open a "New Email" window in Outlook. Outlook pulls the HTML directly from that folder, allowing you to see exactly how the engine renders your code without needing to restart the application.

If you do not have Outlook Classic installed, you can still simulate its behavior. Because Outlook Classic uses Microsoft Word as its rendering engine rather than a modern web browser engine (like Chromium or WebKit), viewing your signature in Chrome or Edge is often misleading.

### Step-by-Step Validation

Validation doesn't end with a local preview. Because of the sanitization and inversion issues mentioned previously, a multi-environment test is mandatory before a company-wide rollout.

1. Send a message containing the signature to your own address.
2. Cross-Client Check:
  - Outlook Mobile (iOS/Android)
  - Gmail (Web and App)
  - Apple Mail
3. Switch your device and client between **Light Mode** and **Dark Mode**. Pay close attention to how the background colors of transparent PNGs behave and whether your text remains legible against the inverted text and background.

## Sources and further reading

- Litmus: [The Ultimate Guide to Dark Mode for Email Marketers](https://www.litmus.com/blog/the-ultimate-guide-to-dark-mode-for-email-marketers)
- Bybrand: [Why are my email signature links underlined?](https://www.bybrand.io/docs/article/underline-link/)
- Templafy: [Email Signatures - HTML Best Practices](https://support.templafy.com/hc/en-us/articles/360015097757-Email-Signatures-HTML-best-practices)
- Signature.email: [How to Remove Underlines from Email Signature Links](https://signature.email/guides/remove-underlines-from-email-signature-links)
- GitHub (Microsoft RoosterJS): [HTML Sanitizer Allowed Values](https://github.com/microsoft/roosterjs/blob/b373c89b1368b69ae1004624bad80f6100c05adb/packages/roosterjs-editor-dom/lib/htmlSanitizer/getAllowedValues.ts)
- Litmus: [A Guide to Rendering Differences in Microsoft Outlook Clients](https://www.litmus.com/blog/a-guide-to-rendering-differences-in-microsoft-outlook-clients)
- Ablebits: [How to Add an HTML Signature to Outlook](https://www.ablebits.com/office-addins-blog/add-html-signature-outlook/)