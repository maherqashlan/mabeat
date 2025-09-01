# 📁 Direct Upload Guide for Web Hosting

## 🎯 What You Need to Upload

After running `npm run build`, you'll get a `dist/` folder containing all the files ready for upload.

---

## 📂 Files Structure for Upload

```
dist/
├── index.html          # Main HTML file
├── assets/            # CSS, JS, and other assets
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── [other files]
└── vite.svg           # Favicon
```

---

## 🚀 FileZilla Upload Steps

### **Step 1: Build the Project**
```bash
npm run build
```
This creates the `dist/` folder with all static files.

### **Step 2: Upload via FileZilla**
1. **Connect to your hosting** via FileZilla
2. **Navigate to your domain's root folder** (usually `public_html/` or `www/`)
3. **Upload ALL contents of the `dist/` folder** (not the folder itself)
4. **Make sure `index.html` is in the root** of your domain

### **Step 3: File Structure on Server**
Your hosting should look like this:
```
public_html/
├── index.html
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── [other files]
└── vite.svg
```

---

## ✅ **Requirements for Your Hosting:**

### **Minimum Requirements:**
- ✅ **Static file hosting** (any shared hosting works)
- ✅ **HTML/CSS/JavaScript support** (standard)
- ✅ **No PHP, Node.js, or database required**

### **Recommended Settings:**
- ✅ **HTTPS enabled** (for better security)
- ✅ **Gzip compression** (for faster loading)
- ✅ **Browser caching** (for better performance)

---

## 🌐 **Compatible Hosting Providers:**

### **Free Options:**
- **Netlify** (drag & drop the `dist` folder)
- **Vercel** (drag & drop the `dist` folder)
- **GitHub Pages**
- **Firebase Hosting**

### **Paid Shared Hosting:**
- **cPanel hosting** (most common)
- **Hostinger**
- **Bluehost**
- **SiteGround**
- **Any hosting with file manager**

---

## 🔧 **Server Configuration (Optional)**

### **For Apache (.htaccess file):**
Create `.htaccess` in your root folder:
```apache
# Enable GZIP compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Browser caching
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>

# Handle client-side routing
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteRule ^index\.html$ - [L]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.html [L]
</IfModule>
```

### **For Nginx:**
```nginx
location / {
    try_files $uri $uri/ /index.html;
}

# Gzip compression
gzip on;
gzip_types text/css application/javascript application/json image/svg+xml;
gzip_comp_level 9;

# Browser caching
location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

---

## 🎯 **Testing Your Upload:**

1. **Visit your domain** in a browser
2. **Check if the app loads** properly
3. **Test all features** (data input, export, etc.)
4. **Check browser console** for any errors (F12)

---

## 📱 **Features That Work:**

✅ **All functionality works offline**
✅ **Data stored in browser localStorage**
✅ **Excel import/export**
✅ **PDF generation**
✅ **Multi-company support**
✅ **Monthly reports**
✅ **Print functionality**

---

## 🔄 **Updating Your Site:**

When you want to update:
1. Run `npm run build` again
2. Upload new `dist/` contents via FileZilla
3. Clear browser cache if needed

---

## 🆘 **Troubleshooting:**

### **Common Issues:**

#### **1. Blank page after upload:**
- Check if `index.html` is in the root folder
- Check browser console for errors
- Ensure all files uploaded correctly

#### **2. CSS/JS not loading:**
- Check if `assets/` folder uploaded properly
- Verify file permissions (755 for folders, 644 for files)

#### **3. Features not working:**
- Clear browser cache
- Check if all files are accessible via direct URL

---

## 💡 **Pro Tips:**

- **Always upload the contents of `dist/`, not the folder itself**
- **Keep a backup** of your `dist/` folder
- **Test on different browsers** after upload
- **Use HTTPS** for better security and features

---

**Your app will work perfectly on any standard web hosting!** 🚀