# Deployment Checklist for Jesse Okai Portfolio

## Before Deploying

- [ ] Replace placeholder images with your actual photos
  - [ ] Profile photo (`images/profile-placeholder.jpg`)
  - [ ] Gallery images (`images/gallery-*.jpg`)
  - [ ] Merchandise images (`images/merch-*.jpg`)
  - [ ] Social media preview image (`images/og-image.jpg`)

- [ ] Update personal information in `index.html`
  - [ ] Hero section name and tagline
  - [ ] About Me professional description
  - [ ] About Me personal description
  - [ ] All social media links (8 total)
  - [ ] Contact email address

- [ ] Update content files
  - [ ] `content/posts.json` - Add your blog posts
  - [ ] `content/gallery.json` - Update with your images
  - [ ] `content/merch.json` - Add your products

- [ ] Update meta tags in `index.html`
  - [ ] Line 6: Description
  - [ ] Line 11: URL (replace yourusername)
  - [ ] Line 13: OG description
  - [ ] Line 14: OG image URL

## Deployment Steps

1. [ ] Create GitHub repository: `yourusername.github.io`
2. [ ] Upload all files to repository
3. [ ] Enable GitHub Pages in Settings → Pages
4. [ ] Wait 2-5 minutes for deployment
5. [ ] Visit `https://yourusername.github.io`
6. [ ] Test all sections and links
7. [ ] Test on mobile device
8. [ ] Share with the world! 🎉

## Post-Deployment

- [ ] Test website on different browsers (Chrome, Firefox, Safari)
- [ ] Test on mobile devices
- [ ] Check all images load correctly
- [ ] Verify all links work (social media, projects, etc.)
- [ ] Test lightbox and modal functionality
- [ ] Test mobile navigation menu
- [ ] Share URL on social media

## Custom Domain (Optional)

If you want to use a custom domain (e.g., jesseokai.com):

1. [ ] Purchase domain from registrar (Namecheap, Google Domains, etc.)
2. [ ] Create `CNAME` file in root with your domain name
3. [ ] Update DNS settings at your registrar:
   - Add A records pointing to GitHub's IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - Add CNAME record: `www` → `yourusername.github.io`
4. [ ] In GitHub Settings → Pages, add custom domain
5. [ ] Enable "Enforce HTTPS" after DNS propagates (24-48 hours)

## Maintenance

- [ ] Update blog posts monthly
- [ ] Add new gallery images as you capture them
- [ ] Update merchandise offerings as needed
- [ ] Check analytics (optional: add Google Analytics)
- [ ] Keep social links current

---

## Need Help?

Refer to the main README.md for detailed instructions on:
- Editing content
- Customizing colors and fonts
- Troubleshooting common issues
- Image optimization tips

---

**Remember:** After any changes, commit and push to GitHub. 
Changes will appear live within 1-2 minutes.

Good luck with your portfolio! 🚀
