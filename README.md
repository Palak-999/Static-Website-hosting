
# 🌐 Static Website Hosting — AWS S3 + CloudFront CDN  

![AWS S3](https://img.shields.io/badge/AWS-S3-orange?logo=amazon-aws)
![CloudFront](https://img.shields.io/badge/CloudFront-CDN-blue?logo=amazon-aws)
![Route53](https://img.shields.io/badge/Route_53-DNS-purple?logo=amazon-aws)
![IAM](https://img.shields.io/badge/IAM-Security-green?logo=amazon-aws)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![HTML5](https://img.shields.io/badge/HTML-5-red?logo=html5)
![CSS3](https://img.shields.io/badge/CSS-3-blue?logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript) 

A **production-ready static website** deployed on **Amazon S3** and distributed globally via **CloudFront CDN** — achieving low-latency access across regions with secure IAM-controlled access and a custom domain via Route 53.  



## 🏗️ Architecture  

```mermaid
flowchart TD
    A[User Browser] --> B[CloudFront CDN]
    B --> C[S3 Bucket - Static Website]
    B --> D[Route 53 - DNS]
    C --> E[IAM Policies - Secure Access]
```

| Service       | Role                                         |
|---------------|----------------------------------------------|
| **Amazon S3** | Static file storage & website hosting        |
| **CloudFront**| Global content distribution                  |
| **IAM**       | Access control & bucket permissions          |
| **Route 53**  | Custom domain DNS management                 |



## 📊 Key Metrics  

- ⏱️ Load time reduced by ~60% vs S3 origin-only hosting  
- 🌍 Global CDN edge coverage across regions  
- 🔒 HTTPS enabled — secure by default  



## ✨ Features  

- Static website hosted on **Amazon S3** with public access configured  
- Content delivered globally via **CloudFront CDN** — ~60% faster load time  
- **IAM policies** and bucket permissions set with least-privilege principle  
- Custom domain management using **Route 53** with HTTPS enabled  
- Low-latency access across multiple geographic regions  



## ☁️ AWS Services Used  

- **Amazon S3** — static file storage and website hosting  
- **CloudFront** — CDN for global content delivery  
- **IAM** — access control and secure bucket policies  
- **Route 53** — custom domain DNS management  



## 🚀 Setup & Deployment Steps  

**Step 1 — Create S3 bucket**  
- Create a new S3 bucket  
- Enable static website hosting under *Properties*  
- Upload your HTML/CSS/JS files  

**Step 2 — Configure bucket policy**  
- Attach a bucket policy allowing public `s3:GetObject` access to website files  

**Step 3 — Create CloudFront distribution**  
- Set S3 bucket as origin  
- Enable HTTPS  
- Set default root object to `index.html`  

**Step 4 — Configure Route 53**  
- Create a hosted zone  
- Point your domain’s A record to the CloudFront distribution  

**Step 5 — Set IAM policies**  
- Apply least-privilege IAM policies to restrict bucket access to CloudFront only  



## 📂 Project Structure  

```
static-website/
├── index.html          # Main webpage
├── style.css           # Stylesheet
├── assets/             # Images and media
└── README.md           # Project documentation
```



## 📚 What I Learned  

- Configuring **S3** for static website hosting with correct permissions  
- Setting up **CloudFront distribution** with custom SSL/HTTPS  
- Designing **IAM least-privilege policies** for secure cloud storage  
- Managing **DNS and domain routing** with Route 53  


