
# Edoera-Kids Preschool Website

A lightweight, responsive preschool website built using HTML5, CSS3 and
vanilla JavaScript.

The website is hosted on Cloudflare Pages and uses GitHub for source
code management.

## Project Information

| Property | Details |
|---|---|
| Project | Edoera-Kids |
| Website | https://edoera.com |
| Domain Registrar | BigRock |
| Frontend | HTML5, CSS3, JavaScript |
| Version Control | Git / GitHub |
| Hosting | Cloudflare Pages |
| SSL | Cloudflare |
| Hosting Cost | Free plan |

## 1. Prerequisites

Install the following tools before starting development.

### Required Software

- Git
- Visual Studio Code
- Google Chrome or another modern browser
- GitHub account
- Cloudflare account

### Verify Installation

```bash
git --version
code --version
```

## 2. Project Structure

```text
edoera-kids/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── assets/
│   ├── images/
│   └── icons/
│
├── pages/
│
├── robots.txt
├── sitemap.xml
└── README.md
```

### Directory Description

| Directory/File | Purpose |
|---|---|
| index.html | Main website homepage |
| css/ | Website stylesheets |
| js/ | JavaScript functionality |
| assets/images/ | Website images and photographs |
| assets/icons/ | Icons and favicon |
| pages/ | Additional website pages |
| robots.txt | Search engine crawling instructions |
| sitemap.xml | Website sitemap |
| README.md | Project documentation |

## 3. Create the Project

Create the project directory:

```bash
mkdir -p ~/workspace/edoera-kids
cd ~/workspace/edoera-kids
```

Open the project in Visual Studio Code:

```bash
code .
```

Create the required directories:

```bash
mkdir -p assets/images
mkdir -p assets/icons
mkdir -p css
mkdir -p js
mkdir -p pages
```

Create the initial files:

```bash
touch index.html
touch css/style.css
touch js/script.js
touch README.md
```

## 4. Local Development

The website uses plain HTML, CSS and JavaScript.

No Node.js, npm, framework or build process is required.

### Option 1: VS Code Live Server

1. Open the project in VS Code.
2. Install the Live Server extension.
3. Open `index.html`.
4. Right-click and select Open with Live Server.

The website will normally be available at:

```text
http://127.0.0.1:5500
```

### Option 2: Python HTTP Server

If Python is installed:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

Stop the server using `Ctrl+C`.

## 5. Website Development Guidelines

Follow these guidelines when modifying the project:

- Use semantic HTML5 elements.
- Keep CSS separate from HTML.
- Keep JavaScript separate from HTML.
- Use responsive CSS for mobile devices.
- Optimize images before adding them.
- Prefer WebP images where supported.
- Avoid unnecessary JavaScript libraries.
- Use descriptive file and variable names.
- Test all changes locally before committing.

## 6. Git Initialization

Initialize Git in the project directory:

```bash
git init
```

Configure Git identity if not already configured:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Add project files:

```bash
git add .
```

Create the initial commit:

```bash
git commit -m "feat: initial Edoera-Kids website"
```

Set the main branch:

```bash
git branch -M main
```

## 7. GitHub Repository Setup

1. Log in to GitHub.
2. Create a new repository named `edoera-kids`.
3. Choose Public or Private visibility.
4. Do not initialize the repository with another README.
5. Create the repository.

Connect the local repository:

```bash
git remote add origin \
https://github.com/YOUR_USERNAME/edoera-kids.git
```

Push the source code:

```bash
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Subsequent Updates

After making website changes:

```bash
git status

git add .

git commit -m "feat: update website content"

git push origin main
```

## 8. Cloudflare Pages Deployment

Cloudflare Pages is used for static website hosting.

### Create a Cloudflare Project

1. Log in to Cloudflare.
2. Open Workers & Pages.
3. Select Create application.
4. Select Pages.
5. Choose Connect to Git.
6. Authorize your GitHub account.
7. Select the `edoera-kids` repository.

### Build Configuration

Configure the following settings:

| Setting | Value |
|---|---|
| Project Name | edoera-kids |
| Production Branch | main |
| Framework Preset | None |
| Build Command | Leave empty |
| Build Output Directory | . |
| Root Directory | / |

No build command is needed because the project uses plain HTML, CSS and JavaScript.

Click Save and Deploy.

### Temporary Website URL

After a successful deployment, Cloudflare provides a URL similar to:

```text
https://edoera-kids.pages.dev
```

Verify the website before configuring the custom domain.

## 9. Custom Domain Configuration

The registered domain is:

```text
edoera.com
```

Domain registrar:

```text
BigRock
```

DNS management:

```text
Cloudflare
```

### Step 1: Add Domain to Cloudflare

1. Open the Cloudflare dashboard.
2. Select Add a domain.
3. Enter `edoera.com`.
4. Select the Free plan.
5. Review imported DNS records.
6. Preserve any existing email-related DNS records.

### Step 2: Obtain Cloudflare Nameservers

Cloudflare assigns two nameservers.

Example:

```text
xxxx.ns.cloudflare.com
yyyy.ns.cloudflare.com
```

Use the actual nameservers displayed in your Cloudflare dashboard.

### Step 3: Update Nameservers in BigRock

1. Log in to BigRock.
2. Navigate to Orders.
3. Select `edoera.com`.
4. Open the Name Servers configuration.
5. Replace the existing nameservers with Cloudflare's assigned nameservers.
6. Save the changes.

Official BigRock documentation:

https://www.bigrock.in/help/article/Change-the-Name-Servers-of-a-Domain-Name-in-BigRock

### Step 4: Configure Cloudflare Pages Domain

After Cloudflare activates the domain:

1. Open Workers & Pages.
2. Select `edoera-kids`.
3. Navigate to Custom domains.
4. Add `edoera.com`.
5. Add `www.edoera.com`.

Configure one domain as the primary address and redirect the other to it.

Cloudflare manages the DNS records and provisions HTTPS once configuration is complete.

Documentation:

https://developers.cloudflare.com/pages/configuration/custom-domains/

## 10. Deployment Workflow

The production deployment process is automated through GitHub integration.

```text
Developer
    |
    v
Local Development
    |
    v
HTML / CSS / JavaScript Changes
    |
    v
Local Testing
    |
    v
Git Commit
    |
    v
GitHub Repository (main)
    |
    v
Cloudflare Pages Build & Deployment
    |
    v
Production Website
    |
    v
https://edoera.com
```

Every push to the configured production branch triggers a new deployment.

## 11. Website Verification

After deployment, verify the following:

### Functional Testing

- Homepage loads successfully.
- Navigation links work.
- Mobile menu works.
- All website sections are accessible.
- Images load correctly.
- WhatsApp enquiry links work once configured.

### Domain and SSL Testing

Verify:

```text
https://edoera.com
https://www.edoera.com
```

Check:

- DNS resolution.
- HTTPS certificate.
- Primary domain redirection.
- No browser security warnings.

### Performance Testing

Use Google PageSpeed Insights:

https://pagespeed.web.dev/

### Search Engine Setup

Register the website with Google Search Console:

https://search.google.com/search-console/

Submit the sitemap:

```text
https://edoera.com/sitemap.xml
```

## 12. Cost Breakdown

| Service | Plan | Cost |
|---|---|---:|
| HTML/CSS/JavaScript | Open source technologies | Free |
| Visual Studio Code | Free | Free |
| Git | Free | Free |
| GitHub | Free plan | Free |
| Cloudflare Pages | Free plan | Free |
| Cloudflare DNS | Free plan | Free |
| SSL Certificate | Cloudflare | Free |
| Domain | BigRock | Renewal charges apply |

Hosting costs target: ₹0/month.

Domain renewal and optional third-party services are excluded.

## 13. Useful Links

| Resource | URL |
|---|---|
| GitHub | https://github.com/ |
| Cloudflare Dashboard | https://dash.cloudflare.com/ |
| Cloudflare Pages | https://pages.cloudflare.com/ |
| BigRock | https://www.bigrock.in/ |
| VS Code | https://code.visualstudio.com/ |
| Google Search Console | https://search.google.com/search-console/ |
| PageSpeed Insights | https://pagespeed.web.dev/ |

## 14. Future Enhancements

Potential improvements:

- WhatsApp admission enquiry integration.
- Admission enquiry form.
- Real preschool photo gallery.
- Google Maps integration.
- SEO optimization.
- Social media integration.
- Privacy policy.
- Individual program pages.
- Online admission enquiry management.

Any backend or database requirements will be evaluated separately.

---

**Edoera-Kids**

A Happy Place to Learn, Play and Grow!

Website: https://edoera.com

