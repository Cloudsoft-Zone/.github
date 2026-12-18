<a href="https://www.cloudsoftzone.com/?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/banner.jpg" alt="Cloudsoft Zone. Fix it. Choose it. Build it. Practical guides for developers, an independent directory of software and tools, and custom software services." width="100%"></a>

<p align="center">
  <a href="https://www.cloudsoftzone.com/blog?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/btn-guides.svg" alt="Read the guides" height="44"></a>
  <a href="https://www.cloudsoftzone.com/tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/btn-tools.svg" alt="Browse the tools directory" height="44"></a>
  <a href="https://www.cloudsoftzone.com/services?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/btn-services.svg" alt="Work with us" height="44"></a>
  <a href="https://www.cloudsoftzone.com/submit-listing?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/btn-listing.svg" alt="Submit a listing" height="44"></a>
</p>

## Start here

<table>
  <tr>
    <td width="72" align="center" valign="top"><a href="https://www.cloudsoftzone.com/blog?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/icon-guides.svg" alt="" width="48" height="48"></a></td>
    <td valign="top">
      <b><a href="https://www.cloudsoftzone.com/blog?utm_source=github&utm_medium=profile&utm_campaign=org-readme">Developer guides</a></b><br>
      Upgrades, version comparisons and fixes for PHP, Laravel, MySQL, Node.js and TypeScript, written against official documentation and release notes.<br>
      <a href="https://www.cloudsoftzone.com/blog?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><b>Browse the guides →</b></a>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top"><a href="https://www.cloudsoftzone.com/tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/icon-tools.svg" alt="" width="48" height="48"></a></td>
    <td valign="top">
      <b><a href="https://www.cloudsoftzone.com/tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme">Tools directory</a></b><br>
      AI tools, developer tools, SaaS, hosting, security products and agencies. Each listing gives the pricing model, platforms and whether there is a free plan.<br>
      <a href="https://www.cloudsoftzone.com/tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><b>Find a tool →</b></a>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top"><a href="https://www.cloudsoftzone.com/services?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="assets/icon-services.svg" alt="" width="48" height="48"></a></td>
    <td valign="top">
      <b><a href="https://www.cloudsoftzone.com/services?utm_source=github&utm_medium=profile&utm_campaign=org-readme">Software services</a></b><br>
      Custom software development, application modernisation, API integration and AI automation for founders and small businesses.<br>
      <a href="https://www.cloudsoftzone.com/services?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><b>See what we build →</b></a>
    </td>
  </tr>
</table>

## Need something built or fixed?

We build and repair software for founders and small businesses.

- **Laravel and PHP:** [repair, upgrades and modernisation](https://www.cloudsoftzone.com/services/laravel-php-development?utm_source=github&utm_medium=profile&utm_campaign=org-readme) of slow, outdated or unfinished applications
- **New applications:** [custom web applications](https://www.cloudsoftzone.com/services/custom-web-application-development?utm_source=github&utm_medium=profile&utm_campaign=org-readme), [SaaS and ERP systems](https://www.cloudsoftzone.com/services/saas-erp-development?utm_source=github&utm_medium=profile&utm_campaign=org-readme)
- **Frontend:** [React and Next.js](https://www.cloudsoftzone.com/services/react-nextjs-frontend-development?utm_source=github&utm_medium=profile&utm_campaign=org-readme) interfaces and public websites
- **Integrations:** [APIs](https://www.cloudsoftzone.com/services/api-development-integration?utm_source=github&utm_medium=profile&utm_campaign=org-readme) and [workflow automation](https://www.cloudsoftzone.com/services/ai-business-process-automation?utm_source=github&utm_medium=profile&utm_campaign=org-readme) between the systems you already use
- **WordPress:** [sites, themes, plugins and WooCommerce](https://www.cloudsoftzone.com/services/wordpress-woocommerce-development?utm_source=github&utm_medium=profile&utm_campaign=org-readme)
- **Servers and support:** [deployment](https://www.cloudsoftzone.com/services/server-deployment-cloud-setup?utm_source=github&utm_medium=profile&utm_campaign=org-readme) and [ongoing maintenance](https://www.cloudsoftzone.com/services/application-maintenance-support?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

**How it works:** talk it through, agree the scope, review the changes in your own repository as we build, then get the code and release notes.

**[Discuss your project →](https://www.cloudsoftzone.com/contact?topic=services&utm_source=github&utm_medium=profile&utm_campaign=org-readme#contact-form)**

## Quick answers

Short versions of the guides developers open most. Each links to the full walk-through.

### `DisposableStack is not defined`

The runtime does not support it yet: Safari on Mac, every browser on iOS, and Node.js before 24. Update the runtime or load a polyfill. After that, `using` cleans up for you, in reverse order:

```js
const res = (name) => ({ [Symbol.dispose]() { console.log(`dispose ${name}`); } });
{
  using a = res('a');
  using b = res('b');
  console.log('body');
}
// body
// dispose b
// dispose a
```

[Full guide: fix the error and use JavaScript `using` →](https://www.cloudsoftzone.com/blog/javascript-using-declarations-explicit-resource-management?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

### Which MySQL version should I run?

| You are on | Do this |
| --- | --- |
| A new project | Start on 9.7 LTS |
| 8.4 LTS | Plan the move to 9.7 LTS within the next year |
| 8.0 | Go to 8.4 LTS first: 8.0 cannot go straight to 9.7 |
| Looking at 26.7 | It is an Innovation release: keep it for development and test |

[Full guide: 8.4 LTS, 9.7 LTS or 26.7 Innovation, with the upgrade checklist →](https://www.cloudsoftzone.com/blog/mysql-8-4-vs-9-7-lts-vs-26-7-innovation-upgrade-checklist?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

### Run TypeScript in Node.js without a build step

```console
$ node src/main.ts
```

Node.js strips the types and runs the file. Enums, decorators and path aliases are where it breaks.

[Full guide: type stripping vs tsx vs tsc, and which to pick →](https://www.cloudsoftzone.com/blog/run-typescript-in-node-js-type-stripping-vs-tsx-vs-tsc?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

### Is my Laravel app ready for PHP 8.6?

```console
$ composer why-not php 8.6.0     # packages whose constraints exclude 8.6
$ composer outdated --direct     # direct dependencies with newer releases
```

[Full guide: compatibility, deprecations and tests →](https://www.cloudsoftzone.com/blog/upgrade-laravel-app-to-php-8-6-compatibility-test-plan?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

### Connect to MySQL from the command line

```console
$ mysql -h 127.0.0.1 -P 3306 -u app -p shop
mysql> SELECT DATABASE(), CURRENT_USER(), @@version;
```

[Full guide: socket versus TCP, TLS, option files and common errors →](https://www.cloudsoftzone.com/blog/connect-to-a-mysql-database-using-the-command-line?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

## Latest guides

<!-- latest:start -->
- [Fix MySQL ERROR 1785: 'Statement violates GTID consistency'](https://www.cloudsoftzone.com/blog/mysql-statement-violates-gtid-consistency-error-1785-fix?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · MySQL
- [9 new AI tools for small businesses, sellers and developers](https://www.cloudsoftzone.com/blog/9-ai-tools-from-independent-makers-new-in-our-directory?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · AI and Automation
- [CodeIgniter 4.7.7 security release: 13 fixes and how to upgrade](https://www.cloudsoftzone.com/blog/codeigniter-4-7-7-security-release-upgrade-guide?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · CodeIgniter
- [VS Code vs IntelliJ IDEA in 2026: plans, AI and languages](https://www.cloudsoftzone.com/blog/vs-code-vs-intellij-idea?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · Reviews
- [Managed MySQL vs self-hosted MySQL: cost, security and recovery ownership](https://www.cloudsoftzone.com/blog/managed-mysql-vs-self-hosted-mysql-saas-operations?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · DevOps
- [Running Next.js on Vite with Vinext: evaluation and migration guide](https://www.cloudsoftzone.com/blog/vinext-nextjs-on-vite-migration-guide?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · JavaScript
<!-- latest:end -->

<sub>This list updates itself every day.</sub> [All guides →](https://www.cloudsoftzone.com/blog?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

## Browse by topic

**Guides:** [Laravel](https://www.cloudsoftzone.com/blog/category/laravel?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [PHP](https://www.cloudsoftzone.com/blog/category/php?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [JavaScript](https://www.cloudsoftzone.com/blog/category/javascript?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Node.js](https://www.cloudsoftzone.com/blog/category/node-js?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [MySQL](https://www.cloudsoftzone.com/blog/category/mysql?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [DevOps](https://www.cloudsoftzone.com/blog/category/devops?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [WordPress](https://www.cloudsoftzone.com/blog/category/wordpress?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Magento](https://www.cloudsoftzone.com/blog/category/magento?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [CodeIgniter](https://www.cloudsoftzone.com/blog/category/codeigniter?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [CakePHP](https://www.cloudsoftzone.com/blog/category/cakephp?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [AI and automation](https://www.cloudsoftzone.com/blog/category/ai-and-automation?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [SaaS and cloud](https://www.cloudsoftzone.com/blog/category/saas-and-cloud?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Development](https://www.cloudsoftzone.com/blog/category/development?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Business technology](https://www.cloudsoftzone.com/blog/category/business-technology?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Reviews](https://www.cloudsoftzone.com/blog/category/reviews?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Interview questions](https://www.cloudsoftzone.com/blog/category/interview-questions?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Resources](https://www.cloudsoftzone.com/blog/category/resources?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

**Tools:** [AI tools](https://www.cloudsoftzone.com/tools/category/ai-tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Developer tools](https://www.cloudsoftzone.com/tools/category/developer-tools?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [SaaS](https://www.cloudsoftzone.com/tools/category/saas?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Hosting and cloud](https://www.cloudsoftzone.com/tools/category/hosting-and-cloud?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Security](https://www.cloudsoftzone.com/tools/category/security?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Productivity](https://www.cloudsoftzone.com/tools/category/productivity?utm_source=github&utm_medium=profile&utm_campaign=org-readme) · [Agencies](https://www.cloudsoftzone.com/tools/category/agencies?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

## Is your product missing?

We list software, tools and technology services that are useful to developers, founders and small businesses. Listings are written by our editors from your public website.

[Submit a listing →](https://www.cloudsoftzone.com/submit-listing?utm_source=github&utm_medium=profile&utm_campaign=org-readme)

<p align="center">
  <a href="https://linkedin.com/company/cloudsoftzone">LinkedIn</a> ·
  <a href="https://x.com/cloudsoftzone">X</a> ·
  <a href="https://www.facebook.com/cloudsoftzone">Facebook</a> ·
  <a href="https://www.instagram.com/cloudsoftzone">Instagram</a> ·
  <a href="https://in.pinterest.com/cloudsoftzone/">Pinterest</a> ·
  <a href="mailto:contact@cloudsoftzone.com">contact@cloudsoftzone.com</a>
</p>
