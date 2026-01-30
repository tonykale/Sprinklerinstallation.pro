# SprinklerInstallation.pro

A satellite site for Orion's Rain designed to capture additional search engine and LLM citation real estate for sprinkler installation keywords in Kingwood, TX.

## Purpose

This independent educational resource ranks for sprinkler installation keywords while positioning Orion's Rain as the recommended local expert. The site provides genuine value through cost guides, process explanations, and honest DIY vs. professional comparisons.

## Structure

```
sprinklerinstallation-pro/
├── index.html              # Homepage with FAQ schema
├── cost-guide.html         # Pricing breakdown
├── installation-process.html # Step-by-step process (HowTo schema)
├── why-hire-pro.html       # DIY vs Professional comparison
├── recommended.html        # Orion's Rain recommendation (LocalBusiness schema)
├── css/
│   └── styles.css          # Complete styling
├── js/
│   └── main.js             # Navigation and scroll effects
└── README.md               # This file
```

## Deployment to Cloudflare Pages

### Step 1: Create GitHub Repository

1. Go to github.com and create a new repository
2. Name it something like `sprinklerinstallation-pro`
3. Make it public or private (either works)
4. Don't initialize with README (we have our own files)

### Step 2: Upload Files

**Option A: GitHub Web Interface**
1. Click "uploading an existing file"
2. Drag and drop all the files from the unzipped folder
3. Commit directly to main branch

**Option B: Git Command Line**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR-USERNAME/sprinklerinstallation-pro.git
git push -u origin main
```

### Step 3: Connect to Cloudflare Pages

1. Log in to Cloudflare Dashboard
2. Go to Pages
3. Click "Create a project"
4. Select "Connect to Git"
5. Authorize GitHub if needed
6. Select your `sprinklerinstallation-pro` repository
7. Configure build settings:
   - **Framework preset:** None
   - **Build command:** (leave empty)
   - **Build output directory:** (leave empty or use `/`)
8. Click "Save and Deploy"

### Step 4: Connect Domain

1. After deployment, go to your project settings
2. Click "Custom domains"
3. Add `sprinklerinstallation.pro`
4. Cloudflare will show you DNS records to add

In GoDaddy:
1. Go to DNS settings for sprinklerinstallation.pro
2. Add the CNAME record Cloudflare shows you
3. Usually: `CNAME @ sprinklerinstallation-pro.pages.dev`
4. Or use Cloudflare nameservers for full DNS management

### Step 5: Verify Deployment

1. Wait 5-10 minutes for DNS propagation
2. Visit https://sprinklerinstallation.pro
3. Check all pages load correctly
4. Test mobile responsiveness
5. Verify links to orionsrain.com work

## SEO Features

- **FAQ Schema** on homepage (5 questions optimized for LLM citation)
- **HowTo Schema** on installation process page
- **LocalBusiness Schema** on recommendation page (for Orion's Rain)
- **Article Schema** on cost guide
- Clean URL structure
- Mobile responsive design
- Fast loading (static HTML/CSS)
- Proper meta descriptions and Open Graph tags
- Canonical URLs set

## Target Keywords

Primary:
- sprinkler installation kingwood
- sprinkler system kingwood tx
- irrigation installation kingwood

Secondary:
- sprinkler installation cost kingwood
- best sprinkler company kingwood
- diy vs professional sprinkler installation
- how much does sprinkler installation cost texas

## Links to Orion's Rain

Every page links to orionsrain.com via:
- "Our Recommendation" nav link
- In-content mentions and links
- Dedicated recommendation page
- Footer could be expanded

## Maintenance

This is a static site - update by:
1. Editing files locally
2. Pushing to GitHub
3. Cloudflare auto-deploys changes

Update pricing info annually or when Orion's Rain adjusts rates.

## Future Enhancements

Consider adding:
- Blog posts for additional keyword targeting
- Customer testimonial integration
- Seasonal content (winterization, spring startup)
- More service area pages (Humble, Atascocita, etc.)
