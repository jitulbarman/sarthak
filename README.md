# Sarthak NGO Website

## Project Documentation
This repository contains the source code and assets for the Sarthak NGO website. The website is designed to help promote the initiatives and activities of Sarthak NGO.

## Setup Instructions
1. **Clone the repository**  
   ```bash  
   git clone https://github.com/jitulbarman/sarthak.git  
   cd sarthak  
   ```  
2. **Install dependencies**  
   Ensure you have Node.js installed. Run:  
   ```bash  
   npm install  
   ```  

## Deployment Guide for GitHub Pages
1. **Build the project**:  
   ```bash  
   npm run build  
   ```  
2. **Push the build to the gh-pages branch**:  
   ```bash  
   git checkout -b gh-pages  
   git add dist/  
   git commit -m "Deploy to GitHub Pages"  
   git push origin gh-pages  
   ```  
3. **Enable GitHub Pages** in repository settings.

## Customization Tips
- To customize the website, edit the files in the `src` directory. You can change text, images, and styles as needed.  
- Refer to the documentation of the libraries used for further customization options.
- Always ensure to test your changes locally before deploying to the live site.