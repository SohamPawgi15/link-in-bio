# Personal Link in Bio Website

A simple, clean, and fully responsive "link in bio" website to host all your important links in one place. This project is built with plain HTML and styled using Tailwind CSS for a modern, professional look.

## ✨ Features

- **Simple & Clean**: Minimalist design that focuses on your content
- **Responsive**: Looks great on all devices, from mobile phones to desktops
- **Easy to Customize**: Edit a single HTML file to change your picture, name, bio, and links
- **Fast & Lightweight**: No complicated frameworks, loads instantly
- **Free to Host**: Deploy for free using GitHub Pages

## 🚀 How to Set Up and Deploy

Follow these steps to customize this project and publish it as your own website.

### Step 1: Create a New GitHub Repository

1. Go to [GitHub](https://github.com) and sign in to your account
2. Click the **"New"** button to create a new repository
3. Name your repository `my-portfolio` or `links` (or any name you prefer)
4. Make sure it's set to **Public**
5. Click **"Create repository"**

### Step 2: Upload Your Files

1. In your new repository, click **"Add file"** > **"Upload files"**
2. Drag and drop both `index.html` and `README.md` files into the upload area
3. Scroll down and click **"Commit changes"**

### Step 3: Enable GitHub Pages

1. In your repository, go to **Settings** (found in the top menu bar)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **"Deploy from a branch"**
4. Choose **"main"** branch and **"/ (root)"** folder
5. Click **"Save"**

### Step 4: Access Your Live Website

- GitHub will provide you with a URL like: `https://yourusername.github.io/repository-name`
- It may take a few minutes for your site to go live
- Your website is now accessible to anyone on the internet!

## 🎨 How to Customize

### Update Your Profile Picture

1. Upload your photo to [Imgur](https://imgur.com) or another image hosting service
2. Get the direct link to your image
3. In `index.html`, replace the `src` attribute in the `<img>` tag with your image URL

### Update Your Information

1. **Name**: Replace "Soham Shashank Pawgi" with your actual name
2. **Bio**: Update the paragraph under your name with your title/description
3. **Footer**: Change "Your Name" in the footer to your actual name

### Add/Remove Links

To **add a new link**:
1. Copy any existing `<a>` block in the HTML
2. Paste it where you want the new link
3. Update the `href` with your URL
4. Change the text inside the `<a>` tag
5. Optionally change the background color classes

To **remove a link**:
1. Delete the entire `<a>...</a>` block

### Color Customization

The project uses Tailwind CSS classes for styling. You can change colors by modifying the class names:
- `bg-indigo-600` → `bg-blue-600`, `bg-green-600`, `bg-purple-600`, etc.
- `hover:bg-indigo-700` → `hover:bg-blue-700`, `hover:bg-green-700`, etc.

## 📁 Project Structure

```
link-in-bio/
├── index.html          # Main website file
└── README.md          # This documentation file
```

## 🛠️ Technologies Used

- **HTML5**: For the website structure
- **Tailwind CSS**: For modern, responsive styling
- **Google Fonts**: For the clean Inter font family

## 📝 License

This project is open source and available under the MIT License. Feel free to use it as a template for your own link in bio page!

## 🤝 Contributing

If you'd like to improve this template:
1. Fork the repository
2. Create a new branch for your feature
3. Make your changes
4. Submit a pull request

---

**Ready to make it yours?** Start by following the setup steps above and customize away! 🎉