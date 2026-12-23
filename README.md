# Hi there! 👋 I'm Senura Waidyarathna

### Computer Science Undergraduate | Software Developer | Co-Founder of ORAYEN

[Featured projects](#go-featured-projects) · [Technical skills](#go-technical-skills) · [Education](#go-education) · [Connect with me](#go-connect-with-me)

I'm studying Computer Science and building web applications, from online storefronts to tools for managing projects. As a co-founder of **ORAYEN**, I work on software development, technical planning and deployment.

What interests me most is what happens after someone clicks a button. When a shopper adds a product to a cart, how does the site remember it on the next page? When a bakery changes a product, how can the owner update the catalogue without touching the code? Those questions have shaped two of my projects and drawn me further into backend development.

**I'm looking for a software engineering internship** where I can contribute to a team, learn through code reviews and build features that connect user interfaces to APIs and databases. [Let's connect on LinkedIn](https://www.linkedin.com/in/senura-waidyarathna).

---

## 🚀 What I'm Currently Working On

- Building ORAYEN alongside my co-founders.
- Developing modern, responsive web applications.
- Designing scalable software architectures.
- Exploring backend development and database systems.
- Planning the first internal prototype of ORAYEN FlexPay using fictional project data.
- Preparing for a career in software engineering.

### Questions I'm Exploring

| Topic | What I want to understand |
| --- | --- |
| TypeScript | How can I catch a missing product price or an invalid milestone status before the app runs? |
| PostgreSQL | How should I connect projects, milestones and documents so the team can find everything related to one milestone? |
| Application security | How can I make sure a team member can only view or edit the projects they're assigned to? |

---

## 🏢 ORAYEN — Technology & Digital Solutions

**Co-Founder | Development & Technology**

ORAYEN is an emerging Sri Lankan technology and digital solutions initiative focused on helping businesses establish their digital presence.

### Our Service Focus

- Web Development
- UI/UX Design
- Graphic Design
- Canva Design

### My Responsibilities

- Software development
- Technical architecture
- Technology research
- Website deployment
- Database integration
- Software quality and security
- Technical project planning

### How I Think About a Website Project

**Who will update the website after launch?** A business that changes its services twice a year has different needs from a bakery that changes its menu every morning.

That difference influences how I structure the site, what content belongs in a CMS and which parts of the interface need to handle missing or changing information. It also gives me a useful starting point for discussing technical decisions with my co-founders.

🌐 [Official Website](https://orayen.vercel.app)

💻 [GitHub Organization](https://github.com/Orayen-Tech)

---

<a name="go-technical-skills"></a>

## 💻 Technical Skills

| Area | Languages, tools and skills |
| --- | --- |
| **Programming Languages** | C, C++, Python, Java, JavaScript, SQL |
| **Frontend Development** | HTML5, CSS3, React.js, Tailwind CSS, responsive web design, web animations |
| **Backend & Database** | PHP, Supabase, Node.js, MySQL, Microsoft SQL Server, Sanity CMS, REST APIs |
| **Tools & Platforms** | Git, GitHub, Visual Studio Code, Vite, XAMPP, Android Studio, NetBeans, Vercel, Cloudflare, Figma, Canva |

### Currently Exploring

- **Full-stack development** with TypeScript, PostgreSQL and Supabase
- **Software architecture** and how to organise code as a project grows
- **Cloud computing** and application security
- **Artificial intelligence** and its potential uses in agriculture

---

<a name="go-featured-projects"></a>

## 📂 Featured Projects

### ORAYEN — Official Website

Our website introduces ORAYEN and the web development, UI/UX and graphic design services we offer. I worked on the responsive interface and deployment.

On mobile, the design challenge is to help first-time visitors understand what our team does and find a relevant service without having to read the whole page.

**Focus:** Responsive development, modern interfaces, branding and deployment.

[View Website](https://orayen.vercel.app)

### Bakery Website Concept

I built this concept around two people who use the same catalogue in different ways. A bakery owner needs to update products, while a customer needs to browse the menu, compare options and choose a variant.

I used Sanity CMS to manage the product content and React to display it. This lets the bakery update the catalogue independently of the storefront code.

**Features**

- Dynamic product catalogue
- Product variants
- Shopping cart interface
- Headless CMS integration
- Modern animations and transitions
- Skeleton loading
- Social sharing optimization

**Technologies:** React.js, JavaScript, Sanity CMS, Vite

**Status:** Portfolio concept

**An interesting test case** is what happens when a customer orders different sizes of the same product. A small chocolate cake and a large one should each keep their own price and quantity, even when they share a product name.

### ORAYEN FlexPay

**Which milestones are complete, and what still needs attention?** I'm designing FlexPay to help our team answer that question during project reviews.

Here's an example of the workflow I want to test with fictional data.

1. Create a sample website project with design, development and launch milestones.
2. Attach a design document to the first milestone and mark the work as complete.
3. Leave the simulated payment pending so the team can see that the work is finished while the payment is still outstanding.
4. Review the remaining milestones and documents in one place.

In this example, work and payment each have their own status. The prototype will use simulated records only and won't process real payments.

**Proposed technologies:** React, TypeScript, Supabase, PostgreSQL

**Status:** Planning and system design — fictional-data prototype

### AutoParts Hub

I built this multi-page storefront for my Web Application Development coursework. It includes a parts catalogue, search, interactive brand cards, a shopping cart and an admin dashboard interface.

**How the cart works**

- Adding a part that's already in the cart increases its quantity.
- JavaScript calculates the total from each item's price and quantity.
- The browser saves the cart in `localStorage` so it survives page changes and refreshes.

The current cart matches parts by name. If two manufacturers use the same name for different parts, the cart could combine them. I'd use a unique product ID in the next version. That same idea applies to the different cake sizes in my bakery project.

**Project technologies:** HTML, CSS, JavaScript, PHP, MySQL

**Public coursework demo:** HTML5, CSS3, Tailwind CSS and vanilla JavaScript

[View source and screenshots](https://github.com/SenuraWaidyarathna/Autoparts-hub) · [Explore the cart logic](https://github.com/SenuraWaidyarathna/Autoparts-hub/blob/main/script.js#L31-L95)

### LankaHarvest AI

My hackathon team and I explored how AI could support agriculture. One question I'd like to take further is how a farmer could tell whether an AI suggestion applies to their own crop and local conditions.

For a future prototype, I'd start with one decision a farmer needs to make, identify the data available and work out how to communicate uncertainty in the result.

**Focus:** Artificial intelligence, agriculture and technology-driven problem-solving.

---

<a name="go-education"></a>

## 🎓 Education

**BSc (Hons) Computer Science**

University of Bedfordshire  
SLIIT City Uni

### Academic Interests

- Data Structures & Algorithms
- Design & Analysis of Algorithms
- Object-Oriented Programming
- Database Management Systems
- Software Engineering
- Computer Security
- Computer Networks
- Operating Systems
- Artificial Intelligence
- Human-Computer Interaction

### Connecting Coursework to My Projects

- **Data structures and algorithms** — AutoParts Hub searches an array to find a matching cart item. I'm interested in how a map keyed by product ID would change that lookup.
- **Database management** — FlexPay gives me a concrete example for thinking about one-to-many relationships. A project can have several milestones, and each milestone can have several documents.
- **Human-computer interaction** — The bakery concept gives me a way to explore what customers see while a catalogue is loading and how they know which variant they've selected.

---

## 📜 Certifications

- AI Foundations — OpenAI Academy

---

## 🎯 Professional Goals

- [x] Build practical software projects
- [x] Establish a collaborative technology initiative
- [x] Develop and deploy modern web applications
- [x] Work with modern frontend frameworks
- [ ] Develop advanced full-stack applications
- [ ] Secure a software engineering internship
- [ ] Contribute to meaningful open-source projects
- [ ] Continue growing as a software engineer

### What I'd Like to Contribute

I'm particularly interested in projects involving React interfaces, API integration and database-backed applications. I'd be happy to start with a focused contribution, such as reproducing a cart bug, improving a mobile layout or documenting how to run a project locally.

---

<a name="go-connect-with-me"></a>

## 🤝 Connect With Me

- [LinkedIn](https://www.linkedin.com/in/senura-waidyarathna)
- [GitHub](https://github.com/SenuraWaidyarathna)
- [ORAYEN](https://orayen.vercel.app)
- [ORAYEN GitHub Organization](https://github.com/Orayen-Tech)

---

### My Philosophy

> Keep learning. Keep building. Turn ideas into reality.

⭐ Thank you for visiting my GitHub profile!
