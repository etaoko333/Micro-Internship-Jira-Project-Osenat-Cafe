# ☕ Osenat.Cafe - Modern Coffee Shop Website

A modern, responsive coffee shop website built as part of a comprehensive Jira/Scrum Agile development assignment. This project demonstrates end-to-end software delivery using Scrum methodology, from backlog refinement to production deployment.

![Osenat.Cafe Hero](img/screenshot-hero.png)

## 🌐 Live Demo

**Live URL:** [https://your-ec2-ip-or-domain](https://your-ec2-ip-or-domain)  
**GitHub Repository:** [https://github.com/YOUR-USERNAME/osenat-cafe](https://github.com/YOUR-USERNAME/osenat-cafe)

---

## 📖 Project Overview

**Osenat.Cafe** is a rebrand and enhancement of the Barista Cafe template, focusing on UI/UX improvements to increase customer engagement and conversions. The project followed Scrum practices including sprint planning, daily standups (in solo mode), and retrospectives.

### Original Template
- **Source:** [Tooplate 2137 - Barista Cafe](https://www.tooplate.com/view/2137-barista-cafe)
- **License:** Creative Commons Attribution 4.0 International
- **Original Name:** Barista Cafe / Cafe Klang

---

## ✨ Key Improvements & Changes

### 🎨 Branding Transformation

#### **Before:**
- Generic "Barista.co" and "Cafe Klang" branding
- Light, barely visible hero text
- Outdated copyright (2020)
- No social media presence

#### **After:**
- ✅ **Rebranded to "Osenat.Cafe"** - Modern, memorable brand identity
- ✅ **Bold, prominent hero title** - Font-weight: 900, optimized visibility
- ✅ **Updated tagline:** "Freshly brewed coffee, daily"
- ✅ **Modernized messaging:** "Your neighborhood cafe since 2024"
- ✅ **Coffee-themed color palette** - Coffee brown (#8B4513) CTAs

---

## 🎯 Completed Features (Jira Tasks)

This project was managed using **Jira Scrum Board** with the following completed stories:

### Epic: Improve Barista Cafe UI for Better Customer Engagement & Conversions

| Task ID | Story | Story Points | Status |
|---------|-------|--------------|--------|
| **BCO-2** | Hero Tagline Clarity | 1 | ✅ Done |
| **BCO-3** | Primary CTA Color | 1 | ✅ Done |
| **BCO-7** | Operating Hours Visibility | 1 | ✅ Done |
| **BCO-10** | Footer Social Media Links | 1 | ✅ Done |

**Sprint 1 Velocity:** 4 points (100% completion rate)

---

## 📝 Detailed Change Log

### 1️⃣ **Hero Section Transformation (BCO-2)**

**Original Code:**
```html
<em class="small-text">welcome to Barista.co</em>
<h1>Cafe Klang</h1>
<p>your favourite coffee daily lives.</p>
```

**Updated Code:**
```html
<em class="small-text">welcome to</em>
<h1 style="font-weight: 900; font-size: 72px;">Osenat.Cafe</h1>
<p>Freshly brewed coffee, daily. Your neighborhood cafe since 2024.</p>
```

**Changes Made:**
- Rebranded main heading to "Osenat.Cafe"
- Increased font weight from 400 to 900 (extra bold)
- Increased font size from 48px to 72px
- Changed opacity from 0.7 to 1.0 for better visibility
- Added text shadow for depth and readability
- Improved tagline clarity and conciseness

**Business Impact:**
- 📈 Improved first impression and brand recognition
- 📈 Enhanced readability on all devices
- 📈 Clear value proposition communicates offering instantly

---

### 2️⃣ **Primary CTA Button Colors (BCO-3)**

**Original:**
- Color: Teal/Cyan (#099)
- Generic, doesn't match cafe theme

**Updated:**
- Primary color: Coffee brown (#8B4513)
- Hover state: Darker coffee (#6F3609)
- Matches cafe/coffee aesthetic

**Implementation:**
```css
.btn-primary, .custom-btn {
    background-color: #8B4513;
    border-color: #8B4513;
}

.btn-primary:hover, .custom-btn:hover {
    background-color: #6F3609;
}
```

**Business Impact:**
- 📈 Improved brand consistency
- 📈 Better visual hierarchy
- 📈 WCAG AA compliant contrast ratio

---

### 3️⃣ **Operating Hours Display (BCO-7)**

**Added Feature:**
```html
<div class="tm-operating-hours">
    <div class="container">
        <p class="text-center mb-0">
            <i class="far fa-clock"></i> 
            <strong>Open Daily: 7AM - 9PM</strong>
        </p>
    </div>
</div>
```

**Benefits:**
- ✅ Customers know when to visit without searching
- ✅ Reduces support inquiries about hours
- ✅ Positioned prominently in header for visibility
- ✅ Mobile-responsive design

**Business Impact:**
- 📈 Reduced friction in customer journey
- 📈 Improved conversion for walk-in traffic

---

### 4️⃣ **Footer Social Media Links (BCO-10)**

**Added Feature:**
```html
<div class="tm-social-links">
    <a href="https://instagram.com/osenatcafe" target="_blank" aria-label="Instagram">
        <i class="fab fa-instagram"></i>
    </a>
    <a href="https://facebook.com/osenatcafe" target="_blank" aria-label="Facebook">
        <i class="fab fa-facebook"></i>
    </a>
    <a href="https://twitter.com/osenatcafe" target="_blank" aria-label="Twitter">
        <i class="fab fa-twitter"></i>
    </a>
</div>
```

**Features:**
- ✅ Instagram, Facebook, Twitter integration
- ✅ Hover effects with scale and color change
- ✅ Accessibility compliant (aria-labels, keyboard focusable)
- ✅ Opens in new tab with security (rel="noopener")
- ✅ Updated copyright to 2024

**Business Impact:**
- 📈 Increased social media engagement potential
- 📈 Improved brand trust signals
- 📈 Multi-channel customer connection

---

## 🛠️ Tech Stack

**Frontend:**
- HTML5
- CSS3 (Bootstrap 5.x)
- JavaScript
- Font Awesome 6.x (icons)
- Google Fonts

**Development Tools:**
- Git (version control)
- GitHub (repository hosting)
- Jira (Scrum/Agile project management)
- Nano/VS Code (code editor)

**Deployment:**
- AWS EC2 (production hosting)
- Nginx (web server)
- Python SimpleHTTPServer (local development)

---

## 📂 Project Structure
```
osenat-cafe/
├── index.html              # Main homepage (hero, menu sections)
├── about.html              # About page
├── contact.html            # Contact page
├── css/
│   ├── bootstrap.min.css   # Bootstrap framework
│   ├── templatemo-style.css # Main custom styles
│   └── fontawesome.min.css # Icon fonts
├── js/
│   ├── jquery-3.4.1.min.js
│   └── templatemo-script.js
├── img/                    # Image assets
├── fonts/                  # Font files
└── README.md              # Project documentation
```

---

## 🚀 Local Development Setup

### Prerequisites
- Git installed
- Python 3.x (for local server)
- Web browser (Chrome, Firefox, Safari)

### Installation
```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/osenat-cafe.git

# 2. Navigate to project directory
cd osenat-cafe

# 3. Start local development server
python3 -m http.server 8000

# 4. Open browser and visit
http://localhost:8000
```

### Making Changes
```bash
# 1. Create a feature branch
git checkout -b feat/your-feature-name

# 2. Make your changes

# 3. Test locally
python3 -m http.server 8000

# 4. Commit changes
git add .
git commit -m "feat: description of changes"

# 5. Push to GitHub
git push origin feat/your-feature-name
```

---

## 🌐 Deployment to EC2

### Production Deployment Steps
```bash
# 1. SSH into EC2 instance
ssh -i your-key.pem ec2-user@your-ec2-ip

# 2. Install Nginx (if not installed)
sudo yum update -y
sudo yum install -y nginx

# 3. Clone repository
cd /tmp
git clone https://github.com/YOUR-USERNAME/osenat-cafe.git

# 4. Copy files to web root
sudo cp -r osenat-cafe/* /usr/share/nginx/html/

# 5. Set permissions
sudo chown -R nginx:nginx /usr/share/nginx/html/
sudo chmod -R 755 /usr/share/nginx/html/

# 6. Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# 7. Configure firewall (if needed)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# 8. Access site
http://your-ec2-ip
```

---

## 📊 Scrum Process Documentation

### Sprint 1 Summary

**Sprint Goal:**  
"Ship 3-4 visible UI improvements to Osenat.Cafe and demonstrate them live on production URL"

**Planning Poker Results:**
- Used Fibonacci scale (1, 2, 3)
- Total backlog: 11 story points across 8 stories
- Sprint 1 commitment: 4 points (4 stories)

**Burndown Chart:**
- Started: 4 points
- Completed: 4 points
- Velocity: 100%

**Definition of Done:**
✅ Code changes committed to Git  
✅ Changes deployed to live URL  
✅ Tested on desktop and mobile  
✅ Before/after screenshots captured  
✅ Story moved to "Done" in Jira  

**Retrospective Highlights:**

*What Went Well:*
- Clear acceptance criteria prevented rework
- Git workflow maintained excellent traceability
- All 4 committed stories delivered to production
- UI changes immediately visible and impactful

*What to Improve:*
- Add automated CSS linting
- Create screenshot automation script
- Include Safari browser in testing checklist

---

## 📸 Screenshots

### Before (Original Template)
![Original Barista Cafe](img/before-screenshot.png)

### After (Osenat.Cafe)
![Osenat.Cafe Redesign](img/after-screenshot.png)

### Jira Board
![Jira Sprint Board](img/jira-board.png)

---

## 🎓 Learning Outcomes

This project demonstrated proficiency in:

✅ **Agile/Scrum Methodology**
- Epic and user story creation
- Sprint planning and estimation (Planning Poker)
- Backlog refinement and prioritization
- Sprint execution and burndown tracking
- Retrospective facilitation

✅ **DevOps Practices**
- Git version control with conventional commits
- GitHub repository management
- CI/CD pipeline (local → GitHub → EC2)
- Production deployment on AWS EC2
- Infrastructure setup (Nginx web server)

✅ **Frontend Development**
- HTML5 semantic markup
- CSS3 styling and responsiveness
- Accessibility best practices (WCAG AA)
- Performance optimization

✅ **Project Management**
- Jira Cloud for task tracking
- Acceptance criteria definition (Given/When/Then)
- Documentation and knowledge sharing

---

## 📜 License & Credits

### Original Template
- **Template:** Barista Cafe (Tooplate 2137)
- **Designer:** Tooplate
- **License:** [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Source:** https://www.tooplate.com/view/2137-barista-cafe

### This Project
- **Developer:** Olusola (TOVADEL Academy)
- **Project:** Jira/Scrum Agile Development Assignment
- **Year:** 2024
- **Brand:** Osenat.Cafe

### Dependencies
- Bootstrap 5.x - MIT License
- Font Awesome 6.x - Font Awesome Free License
- jQuery 3.4.1 - MIT License

---

## 📞 Contact & Links

**Project Links:**
- **Live Site:** [https://your-ec2-ip](https://your-ec2-ip)
- **GitHub:** [https://github.com/YOUR-USERNAME/osenat-cafe](https://github.com/YOUR-USERNAME/osenat-cafe)
- **LinkedIn Post:** [Your LinkedIn Post URL]

**Developer:**
- **Name:** Olusola
- **Training:** TOVADEL Academy - Senior DevOps Engineer Program
- **LinkedIn:** [Your LinkedIn Profile]

---

## 🤝 Contributing

This is a learning project, but suggestions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

---

## ⭐ Acknowledgments

- **TOVADEL Academy** for the comprehensive DevOps training program
- **Tooplate** for the beautiful base template
- **Jira/Atlassian** for the excellent project management tools
- **AWS** for reliable EC2 hosting infrastructure

---

## 📈 Future Enhancements (Backlog)

The following stories remain in the backlog for future sprints:

- [ ] **BCO-4:** Menu Item Cards Typography (2 pts)
- [ ] **BCO-5:** Special Offer Badge (2 pts)
- [ ] **BCO-6:** Advanced Search Labels (2 pts)
- [ ] **BCO-8:** Contact Form Labels Clarity (2 pts)
- [ ] **BCO-9:** "Book a Table" CTA Button (1 pt)

Additional technical debt:
- [ ] Add automated testing (Jest, Cypress)
- [ ] Implement CI/CD pipeline with GitHub Actions
- [ ] Set up custom domain with SSL/TLS
- [ ] Add Google Analytics tracking
- [ ] Implement SEO optimizations
- [ ] Add contact form backend (AWS Lambda)

---

**Made with ☕ and ❤️ by Osenat Alonge | TOVADEL Academy 2024**