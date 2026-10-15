# 📝 **ONLYOFFICE**

Welcome to the official ONLYOFFICE GitHub repository! We’re here to make your document editing and collaboration experience seamless, secure, and powerful. Whether you’re a developer, business owner, or an enthusiast, ONLYOFFICE offers tools to fit all your needs.

## 🌟 **What is ONLYOFFICE?**

ONLYOFFICE is an open-source office suite that lets you **view, edit, and collaborate** on documents, spreadsheets, presentations, PDFs, and much more. Available for **web, desktop, and mobile**, it ensures you stay productive anywhere!

Learn more 👉 [Discover ONLYOFFICE](https://www.onlyoffice.com?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)

<!-- Image section -->
<picture>
  <source srcset="screenshots/feature@2x.png 2x, screenshots/feature@1x.png 1x" />
  <img src="screenshots/feature@1x.png" alt="ONLYOFFICE Feature Preview" />
</picture>

## ✨ **Key features**

* **Support for popular formats:** Work with DOCX, XLSX, PPTX, PDF, ODT, ODS, ODP, TXT, RTF, HTML, EPUB, CSV, etc.
* **Collaborative editing:** Edit documents in real-time with co-workers. Use character- or paragraph-level editing modes.
* **AI-powered assistants:** Generate text, rewrite content, translate documents, and more using AI.
* **Robust security:** End-to-end encryption, GDPR compliance, and advanced sharing features to keep your data safe.
* **Multi-platform:** Use it on the web, desktop (Windows, macOS, Linux), or mobile (iOS, Android).

👉 [Explore all features](https://www.onlyoffice.com/docs?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)

## 🛠 **Seamless integration**

ONLYOFFICE fits right into your favorite platforms:

* **[ONLYOFFICE Apps](https://www.onlyoffice.com/rooms?utm_source=github&utm_medium=cpc&utm_campaign=MainPage):** Extend the editors with modular apps you can mix and match: AI agents, Forms, Rooms, and Files.
* **Connectors:** Use ONLYOFFICE with WordPress, Moodle, Odoo, and more.
* **Open [API](https://api.onlyoffice.com?utm_source=github&utm_medium=cpc&utm_campaign=MainPage) and WOPI:** Easily embed ONLYOFFICE into your own apps.

👉 [Check out integrations](https://www.onlyoffice.com/all-connectors?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)

## 🔐 **Security done right**

We prioritize your privacy and security:

* Full control over your data: deploy on your own servers and keep documents within your infrastructure
* Open-source transparency
* End-to-end encryption
* Advanced document permissions

### 🛡 Security fixes in ONLYOFFICE Docs 10.0

Version 10.0 closes **43 security issues**. Highlights:

* **XSS protection:** fixed cross-site scripting in DOCX hyperlinks, the AI assistant name field, the spreadsheet function arguments window, font and style names in the Review panel, the HTML plugin paste flow, and a reflected XSS on the `/baseurl` page.
* **Safer document conversion:** fixed buffer overflows, out-of-bounds reads and writes, and a double free when processing DOC, DOCX, XLS, PPT, PDF, XPS, EMF+ and WMF files, preventing crashes and memory disclosure.
* **Macro and PDF sandboxing:** closed macro sandbox bypasses (including access to cookies) and blocked execution of embedded JavaScript and malicious file actions in PDF documents.
* **File system protection:** fixed path traversal, arbitrary file write during archive extraction, local file read during EPUB conversion, OS file access via the Document Builder API, unsafe `runtime.json` handling, and privilege escalation via the `documentserver-flush-cache` script.
* **Authentication and WOPI:** fixed an SSRF in WOPI endpoints, co-editing session hijacking, improper token issuing and reuse for the Document Builder API, an authorization bypass when printing PDF, and authentication of tenants without a configured secret in multitenant mode.
* **Dependencies:** patched CVE-2022-3602, CVE-2022-3786 (OpenSSL) and CVE-2022-23308, plus other vulnerabilities in the Docker image.

📋 [Full list of security fixes in the changelog](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#security)

👉 [Learn about security](https://www.onlyoffice.com/security?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)

## 🤖 **AI capabilities**

Connect any AI model, including local ones, right to the editors to boost productivity.

**Work faster on your documents with AI-powered assistants**

* Generate texts, images, and code
* Rewrite or simplify content
* Translate into multiple languages
* Make use of OCR
* Extract text from scanned PDFs
* Calculate with AI in sheets
* Create new macros and convert VBA macros
* And more

**Work smarter with AI agents**

* The Inline AI agent appears as a floating panel inside online editors for in-context commands.
* Desktop AI agents allow automating local document editing tasks, offering optional MCP integration.
* AI chat is available across all ONLYOFFICE Apps, making it faster to work with rooms, files, and forms.

👉 [Learn about AI tools](https://www.onlyoffice.com/ai-assistants?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)

## 🚀 **Get started**

Start using ONLYOFFICE now, your way:

1. **ONLYOFFICE Apps (cloud):** Combine AI agents, Forms, Rooms, and Files to fit the way you work. 👉 [Start for free](https://www.onlyoffice.com/signup?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
2. **Self-hosted (Enterprise):** Deploy Docs and Apps on your private server. 👉 [Download now](https://www.onlyoffice.com/download?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
3. **Self-hosted (Developer):** Deploy the developer builds of Docs and Apps. 👉 [Download now](https://www.onlyoffice.com/download-developer?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
4. **Desktop:** Work offline with FREE apps. 👉 [Get desktop apps](https://www.onlyoffice.com/download-desktop?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
5. **Mobile:** Edit documents on the go. 👉 [Download mobile apps](https://www.onlyoffice.com/download-desktop?utm_source=github&utm_medium=cpc&utm_campaign=MainPage#mobile)

## 💡 **Contributors welcome!**

Want to help make ONLYOFFICE even better? Here’s how you can contribute:

* Create your own macros, plugins, and connectors
* Submit bug reports and feature requests
* Fork the repo and share your improvements
* Translate, write documentation or suggest ideas

🤝 **[Start contributing](https://www.onlyoffice.com/contribute?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)**

## 📄 **License**

ONLYOFFICE is distributed under the **AGPL v3.0 license** with additional terms pursuant to Section 7, including the obligation to retain the original product logo and the denial of rights to use ONLYOFFICE trademarks. These terms apply to all copies and derivative works. See [LICENSE.txt](https://github.com/ONLYOFFICE/DocumentServer/blob/master/LICENSE.txt) for full details.

## 📞 **Stay in touch**

* 🌍 Official website: [onlyoffice.com](https://www.onlyoffice.com?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
* 📰 Blog for the latest updates and tips: [ONLYOFFICE Blog](https://www.onlyoffice.com/blog?utm_source=github&utm_medium=cpc&utm_campaign=MainPage)
* 🧑‍💻 ONLYOFFICE API: [Check out developer documentation](https://api.onlyoffice.com?utm_source=github&utm_medium=cpc&utm_campaign=MainPage) 
* 🛠 Community forum: [ONLYOFFICE Forum](https://community.onlyoffice.com/)
* 🚀 Our Discord community for connecting with fellow developers: [ONLYOFFICE on Discord](https://discord.gg/Hcgtf5n4uF)
* 💬 Social media channels: [X](https://x.com/only_office), [Fosstodon](https://fosstodon.org/@ONLYOFFICE), [Reddit](https://www.reddit.com/r/OnlyOffice/), [LinkedIn](https://www.linkedin.com/company/ascensio-system-sia/), [Facebook](https://www.facebook.com/ONLYOFFICE-833032526736775), [Instagram](https://www.instagram.com/the_onlyoffice/), [YouTube](https://www.youtube.com/user/onlyofficeTV)

Join millions of users worldwide and take your productivity to the next level with ONLYOFFICE. ✨ Let's make document collaboration smarter together! 💪
