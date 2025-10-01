# Project-Title-Secure-Static-Website-Hosting-with-Amazon-S3-and-CloudFront

s3-static-website/
├── index.html
├── error.html
├── css/
│   └── styles.css
├── scripts/
│   └── app.js
├── s3-bucket-policy.json
├── cloudfront-config.md
├── deploy.sh
└── README.md


# 🌐 AWS S3 Static Website with CloudFront CDN & SSL

This project demonstrates how to host a secure, globally distributed static website using **Amazon S3**, **CloudFront**, and optionally **Route 53 + ACM** for custom domain and SSL. It includes automation using AWS CLI and Terraform (optional).

---

## 🚀 Live Demo

[👉 Visit the Website](https://your-cloudfront-url.cloudfront.net)

---

## 📁 Project Structure

```bash
s3-static-website/
├── index.html                # Main landing page
├── error.html                # Custom 404 page
├── css/
│   └── styles.css            # Simple styling
├── scripts/
│   └── app.js                # JS logic (optional)
├── s3-bucket-policy.json     # Bucket policy config
├── deploy.sh                 # AWS CLI automation script
├── terraform/
│   └── main.tf               # (Optional) Terraform provisioning
└── README.md
